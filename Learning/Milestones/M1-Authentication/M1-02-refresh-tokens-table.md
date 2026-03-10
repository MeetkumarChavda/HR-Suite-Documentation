# Task M1-02: Create refresh_tokens Table Migration

**Type:** DB
**Status:** NOT_STARTED
**Depends On:** M0-04 (migration tooling ready)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] **JWT access vs refresh tokens** — Access tokens are short-lived (15 min) and sent with every API request. Refresh tokens are long-lived (7 days) and used only to get a new access token. We store refresh tokens in the database so we can revoke them; access tokens are stateless (not stored).
- [ ] **Token rotation** — Every time a refresh token is used, it is consumed (revoked) and a new one is issued. The old token can never be reused. This limits the damage window if a token is stolen.
- [ ] **Token families and theft detection** — A "family" is a chain of refresh tokens originating from a single login. All tokens in a family share the same `family_id`. If someone tries to reuse an already-rotated token, it means the token was stolen. When this happens, we revoke ALL tokens in that family, forcing everyone (including the thief) to re-login.
- [ ] **SHA-256 vs bcrypt for tokens** — Refresh tokens are long random strings (not short like OTPs), so brute-force is not practical. SHA-256 is fast and sufficient. Bcrypt would be unnecessarily slow for every token refresh operation.
- [ ] **Partial indexes** — Same concept as M1-01. Here we index only non-revoked tokens, since revoked tokens are never queried during normal operation.

### Resources
- [JWT Refresh Token Rotation (Auth0)](https://auth0.com/docs/secure/tokens/refresh-tokens/refresh-token-rotation) — How rotation and theft detection work (10 min)
- [Refresh Token Families Explained](https://auth0.com/blog/refresh-tokens-what-are-they-and-when-to-use-them/) — Visual diagram of family-based revocation (10 min)
- Read `Documentation/360_Feedback_Module/06-Auth-RBAC-Design.md` — Section on JWT strategy and token lifecycle
- Read `Documentation/08-Database-Schema-Design.md` — Section 3.1, Table 2 (refresh_tokens)

### Self-Check (Answer Before Coding)
1. Why do we store `token_hash` (SHA-256) instead of the raw refresh token?
2. What is `family_id` and when do two tokens share the same `family_id`?
3. A user logs in on Monday (gets token A). On Tuesday, token A is rotated to token B. On Wednesday, an attacker replays token A. What happens?
4. Why is `token_hash` a UNIQUE index? What would it mean if two rows had the same hash?
5. Why do we use SHA-256 for refresh tokens but bcrypt for OTPs?

---

## 2. Scope

### What This Task Produces
- Migration file that creates the `refresh_tokens` table with all columns, constraints, and indexes
- Migration file that cleanly drops the table
- A table ready for the auth service to store, rotate, and revoke refresh tokens

### What This Task Does NOT Do
- Does NOT write Go code for token generation, rotation, or verification (later task)
- Does NOT implement the JWT access token (access tokens are stateless — not stored in DB)
- Does NOT create the `employees` table (must already exist)

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/migrations/000006_create_refresh_tokens.up.sql` | Creates the refresh_tokens table |
| CREATE | `backend/migrations/000006_create_refresh_tokens.down.sql` | Drops the refresh_tokens table |

> **Note:** Adjust the migration sequence number to match your actual next available number. The number here (000006) assumes M1-01 used 000005.

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M0-04 | golang-migrate tooling, Makefile targets, migrations directory |
| M0-03 | Running PostgreSQL instance |
| Previous migrations | The `employees` table must exist (refresh_tokens references it via FK) |

### Global Dependencies
| Dependency | Version | Why Needed |
|------------|---------|------------|
| golang-migrate | latest | Runs the migration files |
| PostgreSQL | 16+ | Target database |
| pgcrypto extension | — | Provides `gen_random_uuid()` |

### Environment Prerequisites
- [ ] PostgreSQL running on localhost:5432
- [ ] Database `hrsuite` exists
- [ ] Previous migrations applied (extensions, employees table, otp_codes)
- [ ] `make migrate-up` works

---

## 4. Implementation Flow

### Step-by-Step
1. **Verify prerequisites** — Run `make migrate-up` to ensure all prior migrations (including M1-01) are applied.
2. **Create migration files** — Run `make migrate-create name=create_refresh_tokens`
3. **Write the UP migration** — Create table with columns, constraints, and indexes.
4. **Write the DOWN migration** — Drop the table.
5. **Run the migration** — `make migrate-up`
6. **Verify in psql** — Inspect table structure and indexes.
7. **Test rollback** — `make migrate-down` then `make migrate-up`

### UP Migration SQL

```sql
-- refresh_tokens: JWT refresh tokens with family-based rotation and theft detection.
--
-- How token families work:
--   1. User logs in → new refresh token created with a NEW family_id (UUID)
--   2. User refreshes → old token revoked, new token created with SAME family_id
--   3. If attacker replays old (already-revoked) token → theft detected
--      → ALL tokens in that family are revoked → user must re-login
--
-- No updated_at: tokens are created once and optionally revoked. No other updates.

CREATE TABLE refresh_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    token_hash      TEXT NOT NULL,                          -- SHA-256 hash of the refresh token
    family_id       UUID NOT NULL,                          -- groups tokens from the same login session
    expires_at      TIMESTAMPTZ NOT NULL,                   -- created_at + 7 days (configurable via system_settings)
    is_revoked      BOOLEAN NOT NULL DEFAULT FALSE,         -- TRUE when rotated or explicitly revoked
    revoked_at      TIMESTAMPTZ,                            -- when was it revoked (NULL if still active)
    ip_address      TEXT,                                   -- IP of the client that created this token
    user_agent      TEXT,                                   -- browser/device info
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
    -- No updated_at: tokens are immutable after creation (revoked_at is set once)
    -- No created_by/updated_by: system action
);

-- Index 1: Token lookup by hash (UNIQUE)
-- Used on every /api/v1/auth/refresh request to find the token.
-- UNIQUE because two different refresh tokens should never produce the same SHA-256 hash.
-- If they did, it would mean a hash collision (astronomically unlikely) or a bug.
CREATE UNIQUE INDEX idx_refresh_tokens_token_hash
    ON refresh_tokens (token_hash);

-- Index 2: Family-based theft detection
-- When theft is detected, we need to find ALL active (non-revoked) tokens in the family
-- to revoke them all. Partial index excludes already-revoked tokens.
CREATE INDEX idx_refresh_tokens_family
    ON refresh_tokens (family_id)
    WHERE is_revoked = FALSE;

-- Index 3: Per-employee token lookup
-- Used for: "revoke all tokens for this employee" (logout from all devices)
-- Also useful for cleanup jobs to remove expired tokens.
CREATE INDEX idx_refresh_tokens_employee
    ON refresh_tokens (employee_id, created_at DESC);
```

### DOWN Migration SQL

```sql
-- Reverse of create_refresh_tokens.up.sql
-- Indexes are automatically dropped with the table.
DROP TABLE IF EXISTS refresh_tokens;
```

### Token Family Lifecycle (Visual)

```
LOGIN (new session):
  family_id = aaaaaaaa-...  (new UUID)
  Token A created (is_revoked = FALSE)

REFRESH (normal rotation):
  Token A → is_revoked = TRUE, revoked_at = now()
  Token B created (same family_id = aaaaaaaa-..., is_revoked = FALSE)

REFRESH AGAIN (normal):
  Token B → is_revoked = TRUE, revoked_at = now()
  Token C created (same family_id = aaaaaaaa-..., is_revoked = FALSE)

THEFT DETECTED (attacker replays Token A, which is already revoked):
  Token A is found but is_revoked = TRUE → THEFT!
  → Query: SELECT * FROM refresh_tokens WHERE family_id = 'aaaaaaaa-...' AND is_revoked = FALSE
  → Revoke ALL remaining tokens in the family (Token C gets revoked)
  → Log 'family_revoked' event in auth_audit_log
  → Both real user and attacker must re-login
```

---

## 5. Edge Cases & Error Scenarios

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| `employees` table missing | Migration fails with FK error | Run prior migrations first |
| Employee deleted | All their refresh tokens cascade-deleted | `ON DELETE CASCADE` handles this automatically |
| Token hash collision | UNIQUE index prevents duplicate insert | Astronomically unlikely with SHA-256, but the constraint protects against bugs |
| Revoking an already-revoked token | Application should check `is_revoked` first | Not a DB concern — handle in Go service layer |
| Thousands of expired tokens accumulate | Table grows indefinitely | Schedule a cleanup job: `DELETE FROM refresh_tokens WHERE expires_at < now() - interval '30 days'` |
| User logs in from 5 devices | 5 separate families, each with their own token chain | Each device gets its own `family_id` — revoking one family does not affect others |

### Why SHA-256 and Not Bcrypt?
| Property | OTP (bcrypt) | Refresh Token (SHA-256) |
|----------|-------------|----------------------|
| Length | 6 digits (1M possibilities) | 256-bit random (2^256 possibilities) |
| Brute-force risk | High — only 1M combos | Zero — computationally infeasible |
| Operations per second | ~10/sec is fine (login only) | Must be fast (every API refresh) |
| Conclusion | Needs slow hash (bcrypt) | Fast hash (SHA-256) is safe |

---

## 6. Testing

### How to Verify It Works
- [ ] Run `make migrate-up` — no errors
- [ ] Connect to psql and run `\d refresh_tokens` — verify all 10 columns with correct types
- [ ] Verify `is_revoked` defaults to FALSE, `revoked_at` allows NULL
- [ ] Run `SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'refresh_tokens';` — verify 3 indexes + PK
- [ ] Verify `token_hash` index is UNIQUE: `INSERT INTO refresh_tokens (employee_id, token_hash, family_id, expires_at) VALUES ((SELECT id FROM employees LIMIT 1), 'hash1', gen_random_uuid(), now() + interval '7 days');` then try inserting with the same `token_hash` — should FAIL with unique violation
- [ ] Test FK constraint: insert with a random UUID for `employee_id` — should FAIL
- [ ] Run `make migrate-down` — table dropped
- [ ] Run `make migrate-up` — recreated cleanly

### Test Commands
```bash
# Apply migration
make migrate-up

# Connect to psql
psql -U hrsuite -d hrsuite -h localhost

# Inside psql:
\d refresh_tokens
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'refresh_tokens';

# Test unique constraint on token_hash
INSERT INTO refresh_tokens (employee_id, token_hash, family_id, expires_at)
VALUES ((SELECT id FROM employees LIMIT 1), 'test_hash_123', gen_random_uuid(), now() + interval '7 days');

-- This second insert should FAIL:
INSERT INTO refresh_tokens (employee_id, token_hash, family_id, expires_at)
VALUES ((SELECT id FROM employees LIMIT 1), 'test_hash_123', gen_random_uuid(), now() + interval '7 days');

# Rollback test
make migrate-down
make migrate-up
```

---

## 7. Done Checklist

- [ ] Pre-work concepts understood (token rotation, families, theft detection, SHA-256 vs bcrypt)
- [ ] Self-check questions answered
- [ ] Can explain the token family theft detection flow in your own words
- [ ] UP migration file created with correct SQL
- [ ] DOWN migration file created
- [ ] `make migrate-up` runs without errors
- [ ] Table verified in psql (columns, types, defaults, constraints)
- [ ] UNIQUE index on `token_hash` verified
- [ ] Partial index on `family_id` verified
- [ ] FK constraint tested
- [ ] Rollback tested (down then up)
- [ ] No linting errors
- [ ] Committed: `"M1-02: add refresh_tokens table migration"`
- [ ] Updated TRACKER.md status to DONE
