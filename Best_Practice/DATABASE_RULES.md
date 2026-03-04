# 🗄️ DATABASE_RULES.md — Production Database Design & Operations

> Database mistakes are the most expensive to fix. Get it right from day one.

---

## 1. Schema Design Commandments

### 1.1 Primary Keys

```sql
-- ✅ Use UUIDs (v7 preferred — time-ordered for index performance)
id UUID PRIMARY KEY DEFAULT gen_random_uuid()

-- ✅ For high-throughput tables, use UUIDv7 (sortable, no index fragmentation)
-- Generate in app layer: github.com/google/uuid v7

-- ❌ NEVER use auto-increment IDs in distributed systems
--    - Leaks business info (competitor can guess your user count)
--    - Breaks during DB sharding
--    - Causes insert hotspots on clustered indexes

-- ❌ NEVER use natural keys as primary key (email, phone)
--    - They change. Your entire FK chain breaks.
```

### 1.2 Multi-Tenancy (Non-Negotiable for B2B SaaS)

```sql
-- ✅ Tenant column on EVERY table, part of EVERY query
CREATE TABLE assets (
    id         UUID PRIMARY KEY,
    tenant_id  UUID NOT NULL REFERENCES tenants(id),
    -- ... other columns
  
    -- ✅ Composite index with tenant_id FIRST
    CONSTRAINT idx_assets_tenant UNIQUE (tenant_id, id)
);

-- ✅ Row-Level Security (Postgres) as defense-in-depth
ALTER TABLE assets ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON assets
    USING (tenant_id = current_setting('app.current_tenant')::uuid);

-- ✅ Set tenant context at connection level
SET LOCAL app.current_tenant = 'tenant-uuid-here';

-- ❌ NEVER rely solely on application-level filtering
-- ❌ NEVER have a query without WHERE tenant_id = $1
```

### 1.3 Column Design

```sql
-- ✅ Use the most specific type
email       TEXT NOT NULL CHECK (email ~* '^[^@]+@[^@]+$'),     -- TEXT + constraint
status      TEXT NOT NULL CHECK (status IN ('open','closed')),   -- CHECK over enum
priority    SMALLINT NOT NULL DEFAULT 0,                         -- SMALLINT not INT
price       NUMERIC(12,2) NOT NULL,                              -- NUMERIC for money, NEVER float
ip_address  INET,                                                -- Native IP type
metadata    JSONB,                                               -- JSONB, never JSON
tags        TEXT[] DEFAULT '{}',                                  -- Arrays when appropriate

-- ✅ Timestamps are ALWAYS TIMESTAMPTZ (timezone-aware)
created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),

-- ✅ Soft delete with index filter
deleted_at  TIMESTAMPTZ,  -- NULL = active

-- ✅ Every table needs an audit trail
created_by  UUID NOT NULL REFERENCES users(id),
updated_by  UUID REFERENCES users(id),
version     INTEGER NOT NULL DEFAULT 1,  -- optimistic locking

-- ❌ NEVER use:
--    FLOAT/DOUBLE for money (precision loss)
--    VARCHAR(255) "just because" (use TEXT with CHECK)
--    ENUM type (painful to modify in Postgres, use TEXT + CHECK)
--    TIMESTAMP without timezone
```

### 1.4 Nullable Column Rules

```sql
-- ✅ Default to NOT NULL. Null is a third state that complicates every query.
-- Only use NULL when "absence of value" is semantically different from "empty/zero"

-- ✅ Good use of NULL:
deleted_at    TIMESTAMPTZ,       -- NULL = not deleted (meaningful absence)
assigned_to   UUID,              -- NULL = unassigned
resolved_at   TIMESTAMPTZ,       -- NULL = not yet resolved

-- ❌ Bad use of NULL:
description   TEXT,              -- Use TEXT NOT NULL DEFAULT '' instead
count         INTEGER,           -- Use INTEGER NOT NULL DEFAULT 0 instead
is_active     BOOLEAN,           -- Use BOOLEAN NOT NULL DEFAULT true instead
```

---

## 2. Index Strategy

### 2.1 Index Rules

```sql
-- ✅ Index ONLY for actual query patterns (check with EXPLAIN ANALYZE)
-- ✅ Composite indexes: most selective column FIRST

-- For the query: WHERE tenant_id = $1 AND status = 'open' ORDER BY created_at DESC
CREATE INDEX idx_tickets_tenant_status_created 
    ON tickets(tenant_id, status, created_at DESC)
    WHERE deleted_at IS NULL;  -- Partial index (smaller, faster)

-- ✅ Covering index (index-only scan — avoids heap lookup)
CREATE INDEX idx_tickets_list 
    ON tickets(tenant_id, status, created_at DESC)
    INCLUDE (id, title, priority);  -- Include columns you SELECT

-- ✅ Partial indexes for common filters
CREATE INDEX idx_tickets_open 
    ON tickets(tenant_id, assigned_to) 
    WHERE status = 'open' AND deleted_at IS NULL;

-- ✅ GIN index for JSONB and full-text search
CREATE INDEX idx_tickets_metadata ON tickets USING GIN (metadata);
CREATE INDEX idx_tickets_search ON tickets USING GIN (
    to_tsvector('english', title || ' ' || description)
);

-- ❌ Don't index:
--    - Columns with low cardinality (boolean) unless combined
--    - Columns rarely used in WHERE/ORDER BY/JOIN
--    - Every column "just in case" (each index slows writes)
```

### 2.2 Index Monitoring

```sql
-- ✅ Find unused indexes (run periodically)
SELECT schemaname, relname, indexrelname, idx_scan, pg_size_pretty(pg_relation_size(i.indexrelid))
FROM pg_stat_user_indexes i
JOIN pg_index USING (indexrelid)
WHERE idx_scan = 0 AND NOT indisunique
ORDER BY pg_relation_size(i.indexrelid) DESC;

-- ✅ Find missing indexes (queries doing sequential scans)
SELECT relname, seq_scan, seq_tup_read, idx_scan, idx_tup_fetch
FROM pg_stat_user_tables
WHERE seq_scan > 1000
ORDER BY seq_tup_read DESC;

-- ✅ Find slow queries
SELECT query, calls, mean_exec_time, total_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 20;
```

---

## 3. Query Patterns

### 3.1 Pagination

```sql
-- ❌ NEVER use OFFSET for large datasets (scans and discards rows)
SELECT * FROM tickets WHERE tenant_id = $1 ORDER BY id LIMIT 25 OFFSET 10000;
-- ^ This reads 10025 rows and throws away 10000

-- ✅ Cursor-based pagination (keyset pagination)
-- First page:
SELECT id, title, created_at FROM tickets
WHERE tenant_id = $1 AND deleted_at IS NULL
ORDER BY created_at DESC, id DESC
LIMIT 26;  -- Fetch N+1 to determine if there's a next page

-- Next page (using last item's values as cursor):
SELECT id, title, created_at FROM tickets
WHERE tenant_id = $1 AND deleted_at IS NULL
  AND (created_at, id) < ($2, $3)  -- cursor values
ORDER BY created_at DESC, id DESC
LIMIT 26;
```

```go
// ✅ Go implementation
type Cursor struct {
    CreatedAt time.Time `json:"created_at"`
    ID        string    `json:"id"`
}

type PageResult[T any] struct {
    Items      []T     `json:"items"`
    NextCursor *string `json:"next_cursor,omitempty"` // base64-encoded cursor
    HasMore    bool    `json:"has_more"`
}

func (r *repo) List(ctx context.Context, tenantID string, cursor *Cursor, limit int) (*PageResult[Ticket], error) {
    if limit <= 0 || limit > 100 {
        limit = 25 // default and max
    }
  
    fetchLimit := limit + 1 // fetch one extra to detect "has more"
  
    var rows []Ticket
    var err error
  
    if cursor == nil {
        rows, err = r.queryFirstPage(ctx, tenantID, fetchLimit)
    } else {
        rows, err = r.queryWithCursor(ctx, tenantID, cursor, fetchLimit)
    }
  
    if err != nil {
        return nil, err
    }
  
    hasMore := len(rows) > limit
    if hasMore {
        rows = rows[:limit] // trim the extra
    }
  
    result := &PageResult[Ticket]{
        Items:   rows,
        HasMore: hasMore,
    }
  
    if hasMore && len(rows) > 0 {
        last := rows[len(rows)-1]
        nextCursor := encodeCursor(Cursor{CreatedAt: last.CreatedAt, ID: last.ID})
        result.NextCursor = &nextCursor
    }
  
    return result, nil
}
```

### 3.2 Batch Operations

```sql
-- ✅ Bulk insert (use UNNEST for Postgres)
INSERT INTO tags (ticket_id, name, tenant_id)
SELECT t.ticket_id, t.name, t.tenant_id
FROM UNNEST($1::uuid[], $2::text[], $3::uuid[]) AS t(ticket_id, name, tenant_id);

-- ✅ Batch update with VALUES
UPDATE tickets AS t
SET status = v.status, updated_at = now()
FROM (VALUES 
    ('id-1'::uuid, 'closed'),
    ('id-2'::uuid, 'closed')
) AS v(id, status)
WHERE t.id = v.id AND t.tenant_id = $1;

-- ✅ UPSERT (insert or update)
INSERT INTO settings (tenant_id, key, value)
VALUES ($1, $2, $3)
ON CONFLICT (tenant_id, key) 
DO UPDATE SET value = EXCLUDED.value, updated_at = now();
```

### 3.3 Locking Strategies

```sql
-- ✅ Optimistic locking (preferred — no lock contention)
UPDATE tickets 
SET status = 'resolved', version = version + 1
WHERE id = $1 AND tenant_id = $2 AND version = $3;
-- If 0 rows affected → concurrent modification → return 409 Conflict

-- ✅ Advisory locks for long-running operations
SELECT pg_advisory_xact_lock(hashtext($1));  -- Lock within transaction

-- ✅ SELECT FOR UPDATE only when you MUST prevent concurrent reads
SELECT * FROM accounts WHERE id = $1 FOR UPDATE;
-- Use SKIP LOCKED for queue-like patterns:
SELECT * FROM jobs WHERE status = 'pending' 
ORDER BY created_at LIMIT 1 FOR UPDATE SKIP LOCKED;

-- ❌ NEVER hold locks across network calls
-- ❌ NEVER use table-level locks in application code
```

---

## 4. Migration Rules

### 4.1 Safe Migration Patterns

```sql
-- ✅ Adding a column (safe, instant in Postgres 11+)
ALTER TABLE tickets ADD COLUMN severity TEXT;
-- Later, after code deploys:
ALTER TABLE tickets ALTER COLUMN severity SET NOT NULL;
ALTER TABLE tickets ALTER COLUMN severity SET DEFAULT 'medium';

-- ✅ Adding an index CONCURRENTLY (doesn't block writes)
CREATE INDEX CONCURRENTLY idx_tickets_severity ON tickets(severity);
-- Note: CONCURRENTLY cannot run inside a transaction

-- ✅ Renaming a column (multi-step, zero-downtime)
-- Step 1: Add new column
ALTER TABLE tickets ADD COLUMN severity TEXT;
-- Step 2: Dual-write (app writes to both columns)
-- Step 3: Backfill old rows
UPDATE tickets SET severity = priority_text WHERE severity IS NULL;
-- Step 4: Deploy code reading from new column only
-- Step 5: Drop old column
ALTER TABLE tickets DROP COLUMN priority_text;

-- ❌ NEVER in a single migration:
--    - DROP COLUMN on a large table without checking code first
--    - ALTER COLUMN TYPE on a large table (rewrites entire table)
--    - ADD COLUMN with NOT NULL + no DEFAULT on existing table
--    - CREATE INDEX without CONCURRENTLY on tables > 10k rows
```

### 4.2 Data Backfill Pattern

```go
// ✅ Backfill in batches with progress tracking
func backfillSeverity(ctx context.Context, db *sql.DB) error {
    batchSize := 1000
    var lastID string
  
    for {
        result, err := db.ExecContext(ctx, `
            UPDATE tickets 
            SET severity = CASE priority 
                WHEN 1 THEN 'low' 
                WHEN 2 THEN 'medium'
                WHEN 3 THEN 'high'
            END
            WHERE id IN (
                SELECT id FROM tickets 
                WHERE severity IS NULL AND id > $1
                ORDER BY id LIMIT $2
            )
            RETURNING id
        `, lastID, batchSize)
      
        if err != nil {
            return err
        }
      
        rows, _ := result.RowsAffected()
        if rows == 0 {
            break // done
        }
      
        log.Info("backfill progress", "processed", rows, "last_id", lastID)
      
        // Sleep to reduce DB load
        time.Sleep(100 * time.Millisecond)
    }
  
    return nil
}
```

---

## 5. Connection & Pool Management

### 5.1 Connection Pool Sizing

```go
// ✅ Formula: max_connections = (core_count * 2) + effective_spindle_count
// For a 4-core machine with SSD: ~10 connections is often optimal
// Don't blindly set to 100+ — more connections ≠ better performance

db.SetMaxOpenConns(25)                  // Total connections
db.SetMaxIdleConns(10)                  // Keep warm connections
db.SetConnMaxLifetime(30 * time.Minute) // Rotate to pick up DNS changes
db.SetConnMaxIdleTime(5 * time.Minute)  // Release idle connections

// ✅ Monitor pool stats
go func() {
    ticker := time.NewTicker(15 * time.Second)
    for range ticker.C {
        stats := db.Stats()
        metrics.SetGauge("db_open_connections", float64(stats.OpenConnections))
        metrics.SetGauge("db_in_use", float64(stats.InUse))
        metrics.SetGauge("db_idle", float64(stats.Idle))
        metrics.SetGauge("db_wait_count", float64(stats.WaitCount))
        metrics.SetGauge("db_wait_duration_ms", float64(stats.WaitDuration.Milliseconds()))
    }
}()
```

### 5.2 Read/Write Splitting

```go
// ✅ Separate pools for primary and replica
type DB struct {
    primary *sql.DB  // writes + critical reads
    replica *sql.DB  // non-critical reads
}

func (db *DB) ReadOnly() *sql.DB  { return db.replica }
func (db *DB) ReadWrite() *sql.DB { return db.primary }

// Usage in repository:
func (r *repo) List(ctx context.Context, filter Filter) ([]Ticket, error) {
    return r.queryMany(ctx, r.db.ReadOnly(), query, args...) // replica
}

func (r *repo) Create(ctx context.Context, t *Ticket) error {
    _, err := r.db.ReadWrite().ExecContext(ctx, query, args...) // primary
    return err
}
```

---

## 6. Data Integrity & Safety

### 6.1 Constraints Are Your Friends

```sql
-- ✅ Use database constraints as the LAST line of defense
-- Application validates first, DB constraints catch bugs

-- Foreign keys (with appropriate action)
REFERENCES users(id) ON DELETE RESTRICT  -- prevent orphans
REFERENCES users(id) ON DELETE CASCADE   -- only for owned sub-resources
REFERENCES users(id) ON DELETE SET NULL  -- for optional relationships

-- Check constraints
CHECK (price >= 0)
CHECK (start_date < end_date)
CHECK (status IN ('draft', 'active', 'archived'))
CHECK (char_length(name) BETWEEN 1 AND 200)

-- Unique constraints
UNIQUE (tenant_id, email)           -- unique per tenant
UNIQUE (tenant_id, external_id)     -- dedup external imports

-- Exclusion constraints (advanced — prevents overlapping ranges)
EXCLUDE USING GIST (room_id WITH =, booking_range WITH &&)
```

### 6.2 Soft Delete Implementation

```sql
-- ✅ Soft delete with partial unique index
CREATE UNIQUE INDEX uq_users_email_active 
    ON users(tenant_id, email) 
    WHERE deleted_at IS NULL;
-- This allows re-creation of "deleted" email addresses

-- ✅ All queries filter by deleted_at
-- Consider creating a VIEW for convenience:
CREATE VIEW active_tickets AS
    SELECT * FROM tickets WHERE deleted_at IS NULL;
```

---

## 7. Performance Checklist

```
Before every query goes to production:

□ Run EXPLAIN ANALYZE — is it using the expected index?
□ Is there a sequential scan on a table > 10k rows?
□ Are there any nested loops on large datasets?
□ Is the estimated vs actual row count wildly different? (stale statistics)
□ Does it have a LIMIT? (no unbounded result sets)
□ Is tenant_id in the WHERE clause?
□ Are you selecting only needed columns? (no SELECT *)
□ Is it N+1? (one query per item in a list)
□ Would it benefit from a covering index?
□ Under load, what's the connection wait time?
```

---

## 8. Monitoring Queries

```sql
-- ✅ Essential Postgres monitoring queries

-- Table sizes
SELECT relname, pg_size_pretty(pg_total_relation_size(relid))
FROM pg_catalog.pg_statio_user_tables ORDER BY pg_total_relation_size(relid) DESC;

-- Cache hit ratio (should be > 99%)
SELECT sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read)) AS ratio
FROM pg_statio_user_tables;

-- Active queries
SELECT pid, now() - pg_stat_activity.query_start AS duration, query, state
FROM pg_stat_activity
WHERE state != 'idle' AND query NOT ILIKE '%pg_stat%'
ORDER BY duration DESC;

-- Lock monitoring
SELECT blocked_locks.pid AS blocked_pid, blocking_locks.pid AS blocking_pid,
       blocked_activity.query AS blocked_query
FROM pg_catalog.pg_locks blocked_locks
JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid
JOIN pg_catalog.pg_locks blocking_locks ON blocking_locks.locktype = blocked_locks.locktype
WHERE NOT blocked_locks.granted;

-- Dead tuples (need VACUUM)
SELECT relname, n_dead_tup, last_autovacuum
FROM pg_stat_user_tables
WHERE n_dead_tup > 10000
ORDER BY n_dead_tup DESC;
```

---

> **"The database is the truth. Application code comes and goes, but your data lives forever."**

*Treat your schema design with the same care as a building's foundation.*
