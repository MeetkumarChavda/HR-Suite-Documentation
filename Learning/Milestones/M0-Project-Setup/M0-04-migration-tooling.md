# Task M0-04: Migration Tooling

**Type:** DB
**Status:** NOT_STARTED
**Depends On:** M0-03 (PostgreSQL running)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Database migrations (versioned schema changes)
- [ ] Up vs Down migrations
- [ ] PostgreSQL extensions (`uuid-ossp`, `pgcrypto`)

### Resources
- [golang-migrate Tutorial](https://github.com/golang-migrate/migrate/blob/master/database/postgres/TUTORIAL.md) (10 min)
- Read `Concepts/02-PostgreSQL-Fundamentals.md` — Section 4 (Migrations)
- [PostgreSQL Extensions](https://www.postgresql.org/docs/16/sql-createextension.html) — Just the concept (3 min)

### Self-Check
1. What's the naming convention for migration files?
2. What should a "down" migration do?
3. Why do we need the `pgcrypto` extension?

---

## 2. Scope

### What This Task Produces
- `golang-migrate` CLI integrated
- Migration directory structure at `backend/migrations/`
- First migration: enable PostgreSQL extensions (`uuid-ossp`, `pgcrypto`)
- Makefile targets for migrate up/down/create
- Migration runs successfully against local PostgreSQL

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/migrations/000001_init_extensions.up.sql` | Enable required extensions |
| CREATE | `backend/migrations/000001_init_extensions.down.sql` | Remove extensions |
| CREATE or MODIFY | `Makefile` | Migration convenience commands |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M0-03 | Running PostgreSQL on localhost:5432 |

### Tools
| Tool | Install | Check |
|------|---------|-------|
| golang-migrate | `go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest` | `migrate -version` |

---

## 4. Implementation Flow

### Step-by-Step
1. **Install migrate CLI** (if not already)
2. **Create migrations directory** — `mkdir -p backend/migrations`
3. **Create first migration** — `migrate create -ext sql -dir backend/migrations -seq init_extensions`
4. **Write up migration** — Enable extensions
5. **Write down migration** — Drop extensions
6. **Add Makefile targets** — For convenience
7. **Run migration** — `migrate -path ... -database ... up`
8. **Verify** — Check extensions are installed

### Migration Files

**000001_init_extensions.up.sql:**
```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
```

**000001_init_extensions.down.sql:**
```sql
DROP EXTENSION IF EXISTS "pgcrypto";
DROP EXTENSION IF EXISTS "uuid-ossp";
```

### Makefile Targets
```makefile
DB_URL ?= postgres://hrsuite:hrsuite_local@localhost:5432/hrsuite?sslmode=disable

.PHONY: migrate-up migrate-down migrate-create

migrate-up:
	migrate -path backend/migrations -database "$(DB_URL)" up

migrate-down:
	migrate -path backend/migrations -database "$(DB_URL)" down 1

migrate-create:
	migrate create -ext sql -dir backend/migrations -seq $(name)
```

Usage: `make migrate-create name=create_employees`

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Migration already applied | `migrate up` is idempotent — skips | Normal behavior |
| Migration fails midway | Dirty state in `schema_migrations` | `migrate force VERSION` to fix |
| PostgreSQL not running | Connection error | Start Docker first |
| Extension already exists | `IF NOT EXISTS` handles it | Already in SQL |

---

## 6. Testing

### How to Verify It Works
- [ ] Migration files exist in `backend/migrations/`
- [ ] `make migrate-up` runs without errors
- [ ] Connect to psql and run: `SELECT extname FROM pg_extension;` — shows `uuid-ossp` and `pgcrypto`
- [ ] `make migrate-down` removes extensions
- [ ] `make migrate-up` again — works (idempotent)
- [ ] `SELECT gen_random_uuid();` works in psql (proves pgcrypto is active)

---

## 7. Done Checklist

- [ ] golang-migrate CLI installed and working
- [ ] Migration directory at `backend/migrations/`
- [ ] First migration enables uuid-ossp + pgcrypto
- [ ] Makefile has migrate-up, migrate-down, migrate-create
- [ ] Migrations run successfully against local PostgreSQL
- [ ] Committed: "M0-04: add golang-migrate tooling with initial extensions migration"
- [ ] Updated TRACKER.md
