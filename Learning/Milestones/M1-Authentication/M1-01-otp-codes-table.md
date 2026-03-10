# Task M1-01: Create otp_codes Table Migration

**Type:** DB
**Status:** NOT_STARTED
**Depends On:** M0-04 (migration tooling ready)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] **Database migrations** — Versioned schema change files (up = apply, down = revert). You set this up in M0-04; now you are writing your first real table migration.
- [ ] **Bcrypt hashing** — A one-way hash algorithm designed for passwords/secrets. OTPs are short (6 digits), so storing them in plain text would let anyone with DB access impersonate any user. Bcrypt adds a random salt and is intentionally slow, making brute-force attacks expensive.
- [ ] **OTP storage lifecycle** — An OTP is created, optionally superseded (when a newer one is requested), verified (consumed), or expires. Understanding this lifecycle determines which columns the table needs.
- [ ] **Partial indexes** — PostgreSQL indexes that only include rows matching a `WHERE` condition. Perfect for tables where most rows are "dead" (used/expired) and queries only care about "active" rows.
- [ ] **UUID primary keys** — Our convention uses `gen_random_uuid()` (from pgcrypto) instead of auto-increment IDs. This avoids enumeration attacks and works well in distributed systems.

### Resources
- [Bcrypt Explained (Plain English)](https://auth0.com/blog/hashing-in-action-understanding-bcrypt/) — Why bcrypt, how salting works (10 min)
- [PostgreSQL Partial Indexes](https://www.postgresql.org/docs/16/indexes-partial.html) — When and why to use them (5 min)
- Read `Documentation/08-Database-Schema-Design.md` — Section 3.1, Table 1 (otp_codes) for the exact schema
- Read `Documentation/360_Feedback_Module/06-Auth-RBAC-Design.md` — Section 2 (OTP flow) for how this table fits into the auth flow
- Read `Best_Practice/DATABASE_RULES.md` — Conventions for all tables

### Self-Check (Answer Before Coding)
1. Why do we store `otp_hash` (bcrypt hash) instead of the plain 6-digit OTP?
2. What is the purpose of the `is_superseded` column? When does it get set to TRUE?
3. Why does `otp_codes` have NO `updated_at` column, even though our convention says every table should have one?
4. If a user requests 3 OTPs in a row, how many rows exist in the table? Which ones are active?
5. What does the partial index `WHERE is_used = FALSE AND is_superseded = FALSE` accomplish?

---

## 2. Scope

### What This Task Produces
- Migration file `000005_create_otp_codes.up.sql` that creates the `otp_codes` table with all columns, constraints, and indexes
- Migration file `000005_create_otp_codes.down.sql` that cleanly drops the table
- A table that is ready for the auth service to insert/query OTP records

### What This Task Does NOT Do
- Does NOT write Go code to generate or verify OTPs (that is a later task)
- Does NOT implement rate limiting logic (that is application-level, uses this table's data)
- Does NOT create the `employees` table (that must already exist from M0 migrations)

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/migrations/000005_create_otp_codes.up.sql` | Creates the otp_codes table |
| CREATE | `backend/migrations/000005_create_otp_codes.down.sql` | Drops the otp_codes table |

> **Note on migration numbering:** The schema design doc defines `000005_create_auth_tables` as a single migration for all 3 auth tables. For learning purposes, we are splitting them into 3 separate migrations (M1-01, M1-02, M1-03). Adjust the sequence number if your migration directory already has files — the key rule is that migration numbers must be sequential with no gaps.

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M0-04 | golang-migrate tooling, Makefile targets, migrations directory |
| M0-03 | Running PostgreSQL instance |
| Previous migrations | The `employees` table must exist (otp_codes references it via FK) |

### Global Dependencies
| Dependency | Version | Why Needed |
|------------|---------|------------|
| golang-migrate | latest | Runs the migration files |
| PostgreSQL | 16+ | Target database |
| pgcrypto extension | — | Provides `gen_random_uuid()` (enabled in M0-04) |

### Environment Prerequisites
- [ ] PostgreSQL running on localhost:5432
- [ ] Database `hrsuite` exists
- [ ] Previous migrations (extensions, employees table) have been applied
- [ ] `make migrate-up` works

---

## 4. Implementation Flow

### Step-by-Step
1. **Verify prerequisites** — Run `make migrate-up` to ensure all prior migrations are applied. Connect to psql and confirm `employees` table exists.
2. **Create migration files** — Run `make migrate-create name=create_otp_codes` (this generates the up/down SQL files with the next sequence number).
3. **Write the UP migration** — Copy the SQL below into the `.up.sql` file.
4. **Write the DOWN migration** — Write the reverse operation in the `.down.sql` file.
5. **Run the migration** — `make migrate-up` and verify it succeeds.
6. **Verify in psql** — Check the table exists, columns are correct, indexes are present.
7. **Test the down migration** — `make migrate-down` to verify clean rollback, then `make migrate-up` again.

### UP Migration SQL

```sql
-- otp_codes: Stores hashed OTP codes for email-based authentication.
-- Lifecycle: created → (superseded OR verified OR expired)
-- No updated_at: rows are append-mostly, status flags are set once and never flipped back.

CREATE TABLE otp_codes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    email           TEXT NOT NULL,
    otp_hash        TEXT NOT NULL,                          -- bcrypt hash of 6-digit OTP
    expires_at      TIMESTAMPTZ NOT NULL,                   -- created_at + 5 minutes (configurable via system_settings)
    attempts        INTEGER NOT NULL DEFAULT 0,             -- incremented on each verify attempt
    max_attempts    INTEGER NOT NULL DEFAULT 3,             -- after this many failures, OTP is locked
    is_used         BOOLEAN NOT NULL DEFAULT FALSE,         -- TRUE after successful verification
    is_superseded   BOOLEAN NOT NULL DEFAULT FALSE,         -- TRUE when a newer OTP is issued for same email
    ip_address      TEXT,                                   -- IP of the requestor (for audit/rate limiting)
    user_agent      TEXT,                                   -- browser/device info
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
    -- No updated_at: system-managed, append-mostly table
    -- No created_by/updated_by: system action, not user action
    -- No version: no concurrent updates (flags set once)
);

-- Index 1: Active OTP lookup
-- Used when verifying an OTP: "find the latest unused, non-superseded OTP for this email"
-- Partial index excludes already-consumed rows (vast majority over time)
CREATE INDEX idx_otp_codes_email_active
    ON otp_codes (email, created_at DESC)
    WHERE is_used = FALSE AND is_superseded = FALSE;

-- Index 2: Cleanup job
-- Used by a scheduled job to delete expired OTPs in bulk
-- Only indexes unused OTPs (used ones might be kept for audit, but expired unused ones are garbage)
CREATE INDEX idx_otp_codes_expires_at
    ON otp_codes (expires_at)
    WHERE is_used = FALSE;

-- Index 3: Rate limiting
-- Used to count recent OTP requests per employee (e.g., "max 5 OTPs per hour")
-- Ordered by created_at DESC so LIMIT queries are efficient
CREATE INDEX idx_otp_codes_employee_created
    ON otp_codes (employee_id, created_at DESC);
```

### DOWN Migration SQL

```sql
-- Reverse of create_otp_codes.up.sql
-- Indexes are automatically dropped when the table is dropped.
DROP TABLE IF EXISTS otp_codes;
```

### Functional Flow
```
make migrate-create name=create_otp_codes
        ↓
Write UP SQL (CREATE TABLE + indexes)
        ↓
Write DOWN SQL (DROP TABLE)
        ↓
make migrate-up
        ↓
Verify in psql (\d otp_codes, \di to list indexes)
        ↓
make migrate-down → make migrate-up (test rollback cycle)
```

---

## 5. Edge Cases & Error Scenarios

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| `employees` table does not exist | Migration fails with FK violation | Run all prior migrations first (`make migrate-up` applies them in order) |
| Migration applied twice | `migrate up` skips already-applied migrations | Normal behavior — it is idempotent |
| Down migration when OTP data exists | `DROP TABLE` removes all data | This is expected. Down migrations are destructive. In production, you would never run down migrations casually. |
| Migration number conflicts | If someone else added migration 000005 | Rename your file to the next available number. Migration numbers must be unique and sequential. |
| pgcrypto extension not enabled | `gen_random_uuid()` function does not exist | Run the extensions migration from M0-04 first |
| `ON DELETE CASCADE` behavior | If an employee is deleted, their OTP rows are auto-deleted | This is intentional — orphaned OTPs for deleted employees serve no purpose |

### Why Bcrypt and Not Plain Text?
Even though OTPs are short-lived (5 minutes), storing them as plain text means:
- A database breach exposes all active OTPs
- Any DBA or developer with DB access could impersonate users
- Bcrypt makes each OTP verification take ~100ms (intentionally slow), but that is fine for a login flow

### Why `is_superseded` Instead of Deleting Old OTPs?
When a user requests a new OTP, we do not delete the old one. Instead, we mark it `is_superseded = TRUE`. This preserves the audit trail (you can see how many OTPs someone requested) while ensuring only the latest OTP is valid.

---

## 6. Testing

### How to Verify It Works
- [ ] Run `make migrate-up` — no errors
- [ ] Connect to psql and run `\d otp_codes` — verify all 12 columns are present with correct types
- [ ] Verify NOT NULL constraints: `employee_id`, `email`, `otp_hash`, `expires_at` are NOT NULL
- [ ] Verify DEFAULT values: `attempts = 0`, `max_attempts = 3`, `is_used = FALSE`, `is_superseded = FALSE`
- [ ] Run `\di` or `SELECT indexname FROM pg_indexes WHERE tablename = 'otp_codes';` — verify 3 indexes plus the PK index
- [ ] Test FK constraint: `INSERT INTO otp_codes (employee_id, email, otp_hash, expires_at) VALUES (gen_random_uuid(), 'test@example.com', 'fakehash', now() + interval '5 minutes');` — should FAIL (no matching employee)
- [ ] Run `make migrate-down` — table is dropped
- [ ] Run `make migrate-up` — table is recreated (full rollback cycle works)

### Test Commands
```bash
# Apply migration
make migrate-up

# Connect to psql
psql -U hrsuite -d hrsuite -h localhost

# Inside psql:
\d otp_codes                   -- show table structure
\di *otp*                      -- show indexes matching 'otp'
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'otp_codes';

# Rollback test
make migrate-down
make migrate-up
```

---

## 7. Done Checklist

- [ ] Pre-work concepts understood (bcrypt, partial indexes, OTP lifecycle)
- [ ] Self-check questions answered
- [ ] UP migration file created with correct SQL
- [ ] DOWN migration file created
- [ ] `make migrate-up` runs without errors
- [ ] Table verified in psql (columns, types, defaults, constraints)
- [ ] All 3 indexes verified in psql
- [ ] FK constraint tested (insert with fake employee_id fails)
- [ ] Rollback tested (down then up works cleanly)
- [ ] No linting errors
- [ ] Committed: `"M1-01: add otp_codes table migration"`
- [ ] Updated TRACKER.md status to DONE
