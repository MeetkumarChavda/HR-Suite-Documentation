# PostgreSQL Fundamentals for This Project

Focus on what this project uses. Not a full PostgreSQL course.

---

## What You Need to Know

### 1. Tables, Columns & Data Types
**What:** Tables store data in rows and columns. Choosing the right data type prevents bugs.

**Our Conventions:**
- `UUID` for primary keys (not auto-increment integers)
- `TEXT` for strings (not VARCHAR — PostgreSQL optimizes them the same)
- `TIMESTAMPTZ` for dates/times (always with timezone)
- `BOOLEAN` for true/false
- `INTEGER` for whole numbers
- `NUMERIC(5,2)` for decimal scores (never FLOAT — precision issues)
- `JSONB` for flexible structured data

**Resources:**
- [PostgreSQL Data Types](https://www.postgresql.org/docs/16/datatype.html) — Skim sections on text, numeric, uuid, timestamp, jsonb (15 min)
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/) — Sections 1-3 for basics (20 min)

**Self-Check:**
1. Why UUID instead of auto-increment integer for PKs?
2. Why TIMESTAMPTZ instead of TIMESTAMP?
3. Why NUMERIC instead of FLOAT for scores?

---

### 2. Constraints & Data Integrity
**What:** Constraints enforce rules at the database level. Even if your code has a bug, bad data can't get in.

**Key Constraints:**
- `PRIMARY KEY` — unique row identifier
- `NOT NULL` — field must have a value
- `UNIQUE` — no duplicates allowed
- `REFERENCES` (Foreign Key) — must point to existing row
- `CHECK` — custom validation rule
- `DEFAULT` — auto-fill if not provided

**Our Pattern:**
```sql
CREATE TABLE employees (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email       TEXT NOT NULL UNIQUE,
    status      TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active','inactive','archived')),
    department_id UUID NOT NULL REFERENCES departments(id),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**Resources:**
- [PostgreSQL Constraints](https://www.postgresql.org/docs/16/ddl-constraints.html) (15 min)

**Self-Check:**
1. Why use CHECK constraint instead of validating only in Go code?
2. What happens if you INSERT a row with a department_id that doesn't exist?
3. Why `NOT NULL DEFAULT` on almost every column?

---

### 3. Indexes
**What:** Indexes speed up queries. Without them, PostgreSQL scans every row (slow on large tables).

**Our Index Patterns:**
- Foreign keys: always index (`idx_employees_department_id`)
- Search columns: `text_pattern_ops` for LIKE queries
- Composite: `(created_at, id)` for cursor pagination
- Partial: `WHERE is_active = TRUE` (index only active rows)
- Tree paths: `text_pattern_ops` for department path LIKE queries

**Resources:**
- [Use The Index, Luke](https://use-the-index-luke.com/) — Chapters 1-3, best index tutorial ever (30 min)
- [PostgreSQL Indexes](https://www.postgresql.org/docs/16/indexes.html) — Sections on B-tree and partial indexes (15 min)

**Self-Check:**
1. When should you NOT add an index?
2. What's a partial index and when is it useful?
3. Why do we index `(created_at, id)` together for pagination?

---

### 4. Migrations
**What:** Migrations are versioned SQL files that evolve your schema over time. Never modify the database by hand.

**How It Works:**
- `golang-migrate` runs migration files in order
- Files: `000001_create_otp_codes.up.sql` and `000001_create_otp_codes.down.sql`
- Up = apply change, Down = undo change
- Migration state tracked in a `schema_migrations` table

**Resources:**
- [golang-migrate GitHub](https://github.com/golang-migrate/migrate) — README + CLI usage (10 min)
- [golang-migrate PostgreSQL tutorial](https://github.com/golang-migrate/migrate/blob/master/database/postgres/TUTORIAL.md) (10 min)

**Self-Check:**
1. Why use migration files instead of running SQL directly?
2. What does a "down" migration do?
3. What happens if a migration fails halfway?

---

### 5. Soft Delete & Audit Columns
**What:** We never truly delete data. We mark it as deleted (`deleted_at` timestamp). Every table tracks who created/modified it.

**Pattern:**
```sql
-- Every table has these:
created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
created_by  UUID REFERENCES employees(id),
updated_by  UUID REFERENCES employees(id),

-- Tables that support soft delete also have:
deleted_at  TIMESTAMPTZ,  -- NULL = not deleted

-- All queries filter:
WHERE deleted_at IS NULL
```

**Resources:**
- [Soft Delete Pattern](https://brandur.org/soft-deletion) — Great article on pros/cons (10 min)

**Self-Check:**
1. Why soft delete instead of actual DELETE?
2. What could go wrong if you forget `WHERE deleted_at IS NULL`?
3. How does optimistic locking (`version` column) prevent lost updates?

---

### 6. Cursor-Based Pagination
**What:** Instead of OFFSET/LIMIT (slow on large datasets), we use cursor pagination — "give me rows after this row."

**Pattern:**
```sql
-- First page
SELECT * FROM employees
WHERE deleted_at IS NULL
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Next page (cursor = last row's created_at + id)
SELECT * FROM employees
WHERE deleted_at IS NULL
  AND (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

**Why:** OFFSET 10000 means PostgreSQL reads and throws away 10000 rows. Cursor skips directly.

**Resources:**
- [Cursor Pagination Explained](https://slack.engineering/evolving-api-pagination-at-slack/) — Slack's explanation (10 min)

**Self-Check:**
1. Why is `OFFSET 10000` slow?
2. Why do we need TWO columns (created_at + id) for the cursor?
3. What does the API response look like for cursor pagination?

---

### 7. Hierarchical Data (Department Tree)
**What:** Our departments have sub-departments (tree structure). We use a materialized path pattern.

**Pattern:**
```sql
-- Department table
parent_id UUID REFERENCES departments(id),  -- self-referencing
path      TEXT NOT NULL,                       -- "Engineering/Backend"
level     INTEGER NOT NULL,                    -- 0 = root, 1 = child, etc.

-- Get all descendants of Engineering:
SELECT * FROM departments WHERE path LIKE 'Engineering/%';

-- Get direct children only:
SELECT * FROM departments WHERE parent_id = $1;
```

**Resources:**
- [Trees in SQL](https://www.slideshare.net/billkarwin/models-for-hierarchical-data) — Slides 1-30 on adjacency list + materialized path (15 min)

**Self-Check:**
1. What are the 4 main ways to store trees in SQL? (Adjacency list, materialized path, nested sets, closure table)
2. Why did we choose materialized path + adjacency list (parent_id)?
3. What needs to happen when a department is moved to a new parent?

---

### 8. JSONB
**What:** JSONB stores structured JSON data in a column. Used for flexible config that varies per row.

**Our Usage:**
- `cycles.reviewer_types_config` — different reviewer types per cycle
- `notification_log.metadata` — variable notification data
- `rating_scale_options` — could also be JSONB but we chose normalized tables

**Resources:**
- [PostgreSQL JSONB docs](https://www.postgresql.org/docs/16/datatype-json.html) (10 min)
- [JSONB tips](https://www.postgresql.org/docs/16/functions-json.html) — Operators and functions (10 min)

**Self-Check:**
1. When should you use JSONB vs a separate table?
2. How do you query inside a JSONB column?
3. Can you index JSONB fields?

---

## Quick Reference

```sql
-- Create table with our conventions
CREATE TABLE example (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        TEXT NOT NULL,
    status      TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active','inactive')),
    config      JSONB NOT NULL DEFAULT '{}',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by  UUID REFERENCES employees(id),
    updated_by  UUID REFERENCES employees(id),
    version     INTEGER NOT NULL DEFAULT 1,
    deleted_at  TIMESTAMPTZ
);

-- Useful commands
\dt                    -- list tables
\d employees           -- describe table structure
\di                    -- list indexes
EXPLAIN ANALYZE SELECT ...  -- see query plan + timing
```
