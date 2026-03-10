# Task M0-05: sqlc Setup

**Type:** API
**Status:** NOT_STARTED
**Depends On:** M0-04 (Migrations working)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] What sqlc does (SQL → Go code generation)
- [ ] sqlc config file (`sqlc.yaml`)
- [ ] sqlc query annotations (`:one`, `:many`, `:exec`)
- [ ] Why sqlc over raw SQL or ORMs

### Resources
- [sqlc Getting Started with PostgreSQL](https://docs.sqlc.dev/en/latest/tutorials/getting-started-postgresql.html) — Follow this completely (20 min)
- [sqlc Playground](https://play.sqlc.dev/) — Try writing queries and see generated Go (10 min)
- Read `Concepts/01-Go-Fundamentals.md` — Section 7 (pgx + sqlc)

### Self-Check
1. What's the difference between `:one`, `:many`, `:exec`, and `:execresult`?
2. Why does sqlc generate code instead of using reflection at runtime?
3. What happens if your SQL query has a syntax error — when do you find out?

---

## 2. Scope

### What This Task Produces
- `sqlc.yaml` configuration file
- First query file (health check query)
- Generated Go code from sqlc
- Verified: `sqlc generate` produces valid Go code

### What This Task Does NOT Do
- No actual business tables (those start in M1)
- No database connection pool in the app (will add when needed)

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/sqlc.yaml` | sqlc configuration |
| CREATE | `backend/internal/database/queries/health.sql` | First query file |
| GENERATED | `backend/internal/database/sqlc/` | Auto-generated Go code |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M0-04 | Migrations working, extensions enabled |

### Tools
| Tool | Install | Check |
|------|---------|-------|
| sqlc | `go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest` | `sqlc version` |

---

## 4. Implementation Flow

### Step-by-Step
1. **Create sqlc.yaml** in `backend/`
2. **Create query directory** — `backend/internal/database/queries/`
3. **Write first query** — Simple health check query
4. **Run sqlc generate** — Generates Go types + functions
5. **Verify generated code** compiles
6. **Add Makefile target** — `make sqlc-generate`

### sqlc.yaml
```yaml
version: "2"
sql:
  - engine: "postgresql"
    queries: "internal/database/queries"
    schema: "migrations"
    gen:
      go:
        package: "sqlc"
        out: "internal/database/sqlc"
        sql_package: "pgx/v5"
        emit_json_tags: true
        emit_empty_slices: true
        emit_pointers_for_null_types: true
        overrides:
          - db_type: "uuid"
            go_type: "github.com/google/uuid.UUID"
          - db_type: "timestamptz"
            go_type: "time.Time"
```

### First Query (health.sql)
```sql
-- name: HealthCheck :one
SELECT 1 AS ok;
```

### Makefile Addition
```makefile
.PHONY: sqlc-generate
sqlc-generate:
	cd backend && sqlc generate
```

### Functional Flow
```
Write SQL query → sqlc reads query + schema → generates Go function + types → you call generated function in your code
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| SQL syntax error in query | `sqlc generate` fails with clear error | Fix the SQL, re-run |
| Migration schema out of sync | sqlc can't resolve column types | Run `make migrate-up` first |
| Generated code conflicts | Re-running `sqlc generate` overwrites | Always re-generate, never hand-edit |

---

## 6. Testing

### How to Verify It Works
- [ ] `sqlc.yaml` exists in `backend/`
- [ ] `cd backend && sqlc generate` runs without errors
- [ ] Generated files appear in `backend/internal/database/sqlc/`
- [ ] Generated Go code compiles: `cd backend && go build ./...`
- [ ] `sqlc vet` passes (validates queries against schema)

### Understanding the Generated Code
After running `sqlc generate`, open the generated files and understand:
- `models.go` — Struct types matching your DB tables
- `db.go` — Database connection wrapper
- `health.sql.go` — Generated function for your query
- `querier.go` — Interface with all query methods

---

## 7. Done Checklist

- [ ] sqlc installed and `sqlc version` works
- [ ] `sqlc.yaml` configured with pgx/v5, UUID overrides, JSON tags
- [ ] First query file written
- [ ] `sqlc generate` produces valid Go code
- [ ] Generated code compiles (`go build ./...`)
- [ ] Makefile has `sqlc-generate` target
- [ ] Committed: "M0-05: configure sqlc with first health check query"
- [ ] Updated TRACKER.md
