# Task M1-03: Create auth_audit_log Table Migration

**Type:** DB
**Status:** NOT_STARTED
**Depends On:** M0-04 (migration tooling ready)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] **Audit logging** — Recording who did what, when, and from where. Auth audit logs are critical for security investigations ("Was this account compromised?"), compliance, and debugging. Unlike application logs (written to files/stdout), audit logs go into the database because they need to be queried, filtered, and retained for a defined period.
- [ ] **Immutable tables** — An append-only table where rows are inserted but never updated or deleted (in normal operation). The `auth_audit_log` table has no `updated_at`, no `version`, no soft delete. Once an event is recorded, it is permanent. This guarantees the audit trail cannot be tampered with.
- [ ] **CHECK constraints** — A PostgreSQL constraint that validates column values at insert/update time. We use `CHECK (event_type IN (...))` to restrict `event_type` to a known set of values. This is our convention instead of ENUM types (ENUMs are hard to modify in PostgreSQL).
- [ ] **JSONB columns** — PostgreSQL's binary JSON type. The `metadata` column stores event-specific data that varies by event type (e.g., failure reason, old/new values). JSONB is flexible (no schema) but still queryable and indexable.
- [ ] **Nullable foreign keys** — `employee_id` is nullable here because some events (like a failed login with an unknown email) have no associated employee. This is different from `otp_codes` and `refresh_tokens` where `employee_id` is always required.

### Resources
- [PostgreSQL CHECK Constraints](https://www.postgresql.org/docs/16/ddl-constraints.html#DDL-CONSTRAINTS-CHECK-CONSTRAINTS) — Syntax and behavior (5 min)
- [PostgreSQL JSONB Guide](https://www.postgresql.org/docs/16/datatype-json.html) — When to use JSON vs JSONB, basic operators (10 min)
- Read `Documentation/08-Database-Schema-Design.md` — Section 3.1, Table 3 (auth_audit_log)
- Read `Documentation/360_Feedback_Module/06-Auth-RBAC-Design.md` — Look for audit/logging sections to understand which events are tracked

### Self-Check (Answer Before Coding)
1. Why is `employee_id` nullable in this table but NOT NULL in `otp_codes` and `refresh_tokens`?
2. Why do we use `CHECK (event_type IN (...))` instead of a PostgreSQL ENUM type?
3. What kind of data would go in the `metadata` JSONB column for an `otp_failed` event?
4. Why does this table have no `updated_at` or `deleted_at` column?
5. If you needed to find all failed login attempts from a specific IP in the last hour, which index would help?

---

## 2. Scope

### What This Task Produces
- Migration file that creates the `auth_audit_log` table with columns, CHECK constraint, and indexes
- Migration file that cleanly drops the table
- A table ready for the auth service to log every authentication event

### What This Task Does NOT Do
- Does NOT write Go code to insert audit events (later task)
- Does NOT implement audit log querying/dashboard UI (much later)
- Does NOT create a general-purpose `audit_log` table (that is a separate table for non-auth changes)

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/migrations/000007_create_auth_audit_log.up.sql` | Creates the auth_audit_log table |
| CREATE | `backend/migrations/000007_create_auth_audit_log.down.sql` | Drops the auth_audit_log table |

> **Note:** Adjust the migration sequence number to match your actual next available number. The number here (000007) assumes M1-01 used 000005 and M1-02 used 000006.

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M0-04 | golang-migrate tooling, Makefile targets, migrations directory |
| M0-03 | Running PostgreSQL instance |
| Previous migrations | The `employees` table must exist (auth_audit_log has an optional FK to it) |

### Global Dependencies
| Dependency | Version | Why Needed |
|------------|---------|------------|
| golang-migrate | latest | Runs the migration files |
| PostgreSQL | 16+ | Target database (JSONB, CHECK constraints) |
| pgcrypto extension | — | Provides `gen_random_uuid()` |

### Environment Prerequisites
- [ ] PostgreSQL running on localhost:5432
- [ ] Database `hrsuite` exists
- [ ] Previous migrations applied (extensions, employees, otp_codes, refresh_tokens)
- [ ] `make migrate-up` works

---

## 4. Implementation Flow

### Step-by-Step
1. **Verify prerequisites** — Run `make migrate-up` to ensure all prior migrations are applied.
2. **Create migration files** — Run `make migrate-create name=create_auth_audit_log`
3. **Write the UP migration** — Create table with the CHECK constraint and all indexes.
4. **Write the DOWN migration** — Drop the table.
5. **Run the migration** — `make migrate-up`
6. **Verify in psql** — Inspect table, constraint, and indexes.
7. **Test the CHECK constraint** — Try inserting an invalid event_type (should fail).
8. **Test rollback** — `make migrate-down` then `make migrate-up`

### UP Migration SQL

```sql
-- auth_audit_log: Immutable log of all authentication events.
--
-- This is an append-only table. Rows are never updated or deleted during normal operation.
-- Every auth action (OTP request, login, token refresh, logout, theft detection) creates a row.
--
-- employee_id is NULLABLE because some events occur before we identify the user
-- (e.g., someone types a wrong email — there is no employee to link to).

CREATE TABLE auth_audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID REFERENCES employees(id),          -- NULL for unknown-email attempts
    event_type      TEXT NOT NULL CHECK (event_type IN (
                        'otp_requested',                    -- user requested a new OTP
                        'otp_verified',                     -- OTP verified successfully
                        'otp_failed',                       -- wrong OTP or too many attempts
                        'login_success',                    -- JWT issued after OTP verification
                        'login_failed',                     -- login denied (inactive account, etc.)
                        'token_refreshed',                  -- refresh token rotated successfully
                        'token_refresh_failed',             -- refresh token invalid/expired/revoked
                        'logout',                           -- user explicitly logged out
                        'session_expired',                  -- session ended due to token expiry
                        'family_revoked'                    -- theft detection: entire token family revoked
                    )),
    ip_address      TEXT,                                   -- client IP address
    user_agent      TEXT,                                   -- browser/device info
    metadata        JSONB NOT NULL DEFAULT '{}',            -- event-specific data (flexible schema)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
    -- IMMUTABLE: no updated_at, no version, no deleted_at
    -- This table is append-only by design
);

-- Index 1: Employee event history
-- Used for: "Show me all auth events for this employee" (security review, admin dashboard)
-- Ordered by created_at DESC for "most recent first" queries
CREATE INDEX idx_auth_audit_log_employee
    ON auth_audit_log (employee_id, created_at DESC);

-- Index 2: Event type filtering
-- Used for: "Show me all theft detection events" or "all failed logins in the last hour"
-- Useful for anomaly detection and security monitoring
CREATE INDEX idx_auth_audit_log_event_type
    ON auth_audit_log (event_type, created_at DESC);

-- Index 3: IP-based queries
-- Used for: "Show me all auth events from this IP" (rate limiting, abuse detection)
-- Helps answer: "Is this IP trying to brute-force OTPs across multiple accounts?"
CREATE INDEX idx_auth_audit_log_ip
    ON auth_audit_log (ip_address, created_at DESC);
```

### DOWN Migration SQL

```sql
-- Reverse of create_auth_audit_log.up.sql
-- Indexes are automatically dropped with the table.
DROP TABLE IF EXISTS auth_audit_log;
```

### Event Types Reference

This table shows what each event type means and what data goes in `metadata`:

| Event Type | When It Fires | Example `metadata` |
|------------|---------------|-------------------|
| `otp_requested` | User submits email on login form | `{"email": "john@company.com"}` |
| `otp_verified` | Correct OTP entered | `{"email": "john@company.com"}` |
| `otp_failed` | Wrong OTP or max attempts reached | `{"email": "john@company.com", "reason": "max_attempts_exceeded", "attempts": 3}` |
| `login_success` | JWT tokens issued after OTP verification | `{"email": "john@company.com", "family_id": "uuid..."}` |
| `login_failed` | Email not found or account inactive | `{"email": "unknown@example.com", "reason": "employee_not_found"}` |
| `token_refreshed` | Refresh token rotated successfully | `{"family_id": "uuid..."}` |
| `token_refresh_failed` | Refresh token invalid, expired, or revoked | `{"reason": "token_expired"}` |
| `logout` | User clicks logout | `{"family_id": "uuid..."}` |
| `session_expired` | Token TTL elapsed without refresh | `{"family_id": "uuid..."}` |
| `family_revoked` | Reuse of revoked token detected (theft) | `{"family_id": "uuid...", "reused_token_id": "uuid..."}` |

---

## 5. Edge Cases & Error Scenarios

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Invalid event_type inserted | `CHECK` constraint rejects the INSERT | Fix the application code to use a valid event type. If you need a new event type, create a new migration to alter the CHECK constraint. |
| `employee_id` is NULL | Allowed — some events have no associated employee | The FK constraint only applies when `employee_id` is not NULL |
| Employee deleted after audit log entry | FK has no `ON DELETE CASCADE` here (default is RESTRICT) | The employee cannot be deleted if audit rows reference them. This is intentional — audit trail must not be silently destroyed. Use soft delete on employees instead. |
| Table grows very large over time | Millions of rows accumulate | Implement a retention policy: archive or delete rows older than N months. Add a partitioning strategy if needed (future optimization). |
| Need to add a new event_type | Cannot just insert it — CHECK constraint blocks it | Create a new migration that alters the CHECK constraint using `ALTER TABLE auth_audit_log DROP CONSTRAINT ...; ALTER TABLE auth_audit_log ADD CONSTRAINT ...;` |
| JSONB metadata is empty | `DEFAULT '{}'` ensures it is never NULL | Application can safely query metadata without NULL checks |

### Important: ON DELETE behavior
Notice that `employee_id` has **no** `ON DELETE CASCADE` (unlike `otp_codes` and `refresh_tokens`). This is deliberate:
- OTP codes and refresh tokens are operational data — if the employee is gone, they serve no purpose.
- Audit logs are historical records — they must survive employee deactivation/deletion for compliance and security investigations.
- If you try to hard-delete an employee who has audit entries, PostgreSQL will block it with a FK violation. This is correct behavior — use soft delete (`deleted_at`) for employees.

---

## 6. Testing

### How to Verify It Works
- [ ] Run `make migrate-up` — no errors
- [ ] Connect to psql and run `\d auth_audit_log` — verify all 7 columns with correct types
- [ ] Verify `employee_id` allows NULL
- [ ] Verify `metadata` has default `'{}'`
- [ ] Verify CHECK constraint exists: `SELECT conname, consrc FROM pg_constraint WHERE conrelid = 'auth_audit_log'::regclass AND contype = 'c';`
- [ ] Test CHECK constraint — insert with valid event_type (should succeed):
  ```sql
  INSERT INTO auth_audit_log (event_type, ip_address)
  VALUES ('otp_requested', '127.0.0.1');
  ```
- [ ] Test CHECK constraint — insert with INVALID event_type (should FAIL):
  ```sql
  INSERT INTO auth_audit_log (event_type, ip_address)
  VALUES ('invalid_event', '127.0.0.1');
  ```
- [ ] Test nullable employee_id — insert with NULL employee_id (should succeed, as shown above)
- [ ] Test JSONB metadata:
  ```sql
  INSERT INTO auth_audit_log (event_type, ip_address, metadata)
  VALUES ('otp_failed', '127.0.0.1', '{"reason": "max_attempts_exceeded", "attempts": 3}');
  ```
- [ ] Verify 3 indexes: `SELECT indexname FROM pg_indexes WHERE tablename = 'auth_audit_log';`
- [ ] Run `make migrate-down` — table dropped
- [ ] Run `make migrate-up` — recreated cleanly

### Test Commands
```bash
# Apply migration
make migrate-up

# Connect to psql
psql -U hrsuite -d hrsuite -h localhost

# Inside psql:
\d auth_audit_log
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'auth_audit_log';

# Test CHECK constraint (should succeed):
INSERT INTO auth_audit_log (event_type, ip_address)
VALUES ('otp_requested', '127.0.0.1');

# Test CHECK constraint (should FAIL with check violation):
INSERT INTO auth_audit_log (event_type, ip_address)
VALUES ('bogus_event', '127.0.0.1');

# Test JSONB:
INSERT INTO auth_audit_log (event_type, ip_address, metadata)
VALUES ('login_failed', '10.0.0.1', '{"email": "unknown@test.com", "reason": "employee_not_found"}');

# Verify inserted rows:
SELECT id, event_type, ip_address, metadata, created_at FROM auth_audit_log;

# Clean up test data:
DELETE FROM auth_audit_log;

# Rollback test
make migrate-down
make migrate-up
```

---

## 7. Done Checklist

- [ ] Pre-work concepts understood (immutable tables, CHECK constraints, JSONB, nullable FKs)
- [ ] Self-check questions answered
- [ ] Can explain why `employee_id` is nullable and why there is no `ON DELETE CASCADE`
- [ ] UP migration file created with correct SQL
- [ ] DOWN migration file created
- [ ] `make migrate-up` runs without errors
- [ ] Table verified in psql (columns, types, defaults, constraints)
- [ ] CHECK constraint tested (valid event_type accepted, invalid rejected)
- [ ] NULL employee_id insert tested
- [ ] JSONB metadata insert tested
- [ ] All 3 indexes verified
- [ ] Rollback tested (down then up)
- [ ] No linting errors
- [ ] Committed: `"M1-03: add auth_audit_log table migration"`
- [ ] Updated TRACKER.md status to DONE
