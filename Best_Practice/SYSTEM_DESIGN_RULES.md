# 🏛️ SYSTEM_DESIGN_RULES.md — Architecture & Distributed Systems

> Good architecture enables change. Bad architecture fights it at every turn.

---

## 1. Architecture Decision Framework

### 1.1 Before You Build Anything

```
STEP 1: Define the requirements
  - What are the MUST-HAVE functional requirements?
  - What are the non-functional requirements?
    □ Expected QPS (queries per second)?
    □ Latency requirements (p50, p95, p99)?
    □ Data volume (storage, growth rate)?
    □ Availability target (99.9%? 99.99%)?
    □ Consistency requirements (strong? eventual?)?
    □ Compliance requirements (GDPR, SOC2, HIPAA)?

STEP 2: Start with the simplest thing that works
  - Monolith > Microservices (until you have 30+ engineers)
  - PostgreSQL > distributed DB (until you have 10TB+)
  - REST > gRPC (until you need streaming or 10x throughput)
  - Cron job > Message queue (until you need exactly-once processing)

STEP 3: Document WHY in an ADR (Architecture Decision Record)
```

### 1.2 ADR Template

```markdown
# ADR-001: Use PostgreSQL for Primary Datastore

## Status: Accepted
## Date: 2025-01-15

## Context
We need a primary datastore for our ITSM platform supporting 500-5000 endpoints
per tenant with ~100 concurrent users per tenant.

## Decision
Use PostgreSQL 16 with logical replication for read scaling.

## Consequences
- ✅ Strong consistency, ACID transactions
- ✅ JSONB for flexible metadata
- ✅ Rich ecosystem, well understood
- ❌ Single-node write bottleneck (acceptable for our scale)
- ❌ Schema migrations require careful planning

## Alternatives Considered
- MongoDB: rejected due to lack of transactions across collections
- CockroachDB: premature for our scale, operational complexity
```

---

## 2. Monolith-First Architecture

### 2.1 Well-Structured Monolith

```
The biggest mistake in system design is premature microservices.

✅ Start with a modular monolith:
┌─────────────────────────────────────────────────────┐
│                    API Gateway                       │
│                  (single binary)                     │
├──────────┬──────────┬──────────┬───────────────────┤
│  Ticket  │  Asset   │   User   │    Endpoint       │
│  Module  │  Module  │  Module  │    Module          │
├──────────┴──────────┴──────────┴───────────────────┤
│              Shared Infrastructure                   │
│      (DB pool, cache, queue, auth, logging)         │
├─────────────────────────────────────────────────────┤
│                  PostgreSQL                          │
│           (separate schemas per module)              │
└─────────────────────────────────────────────────────┘

Rules for the modular monolith:
1. Each module has its own package under internal/
2. Modules communicate through Go interfaces, NOT direct DB queries
3. Each module owns its database schema/tables
4. Module A never queries Module B's tables directly
5. Cross-module calls go through the service interface
6. When a module needs to be extracted → it already has clean boundaries
```

### 2.2 When to Extract a Service

```
Extract a microservice ONLY when:
□ A module needs to scale independently (10x more load than others)
□ A module needs different deployment cadence (daily vs weekly)
□ A module needs different tech stack (ML in Python, rest in Go)
□ Team size exceeds 8-10 engineers working on the monolith
□ Deployment takes > 30 minutes due to size
□ A module has different availability requirements

DO NOT extract because:
✗ "Microservices are best practice" (they're not, at your scale)
✗ "It would be cleaner" (a well-structured monolith is cleaner)
✗ "We might need to scale someday" (YAGNI)
```

---

## 3. Service Communication

### 3.1 Synchronous (Request-Response)

```
REST (HTTP/JSON):
  ✅ Public APIs, external integrations
  ✅ Simple CRUD operations
  ✅ Browser-friendly
  ⚠️ Overhead for internal high-throughput communication

gRPC (HTTP/2 + Protobuf):
  ✅ Internal service-to-service
  ✅ Strong typing via proto definitions
  ✅ Streaming (bidirectional)
  ✅ 2-10x faster than REST for internal calls
  ⚠️ More complex debugging (not human-readable)
```

```go
// ✅ Internal HTTP client with sensible defaults
func newServiceClient(baseURL string) *ServiceClient {
    return &ServiceClient{
        client: &http.Client{
            Timeout: 10 * time.Second,
            Transport: &http.Transport{
                MaxIdleConns:        100,
                MaxIdleConnsPerHost: 20,
                IdleConnTimeout:     90 * time.Second,
                TLSHandshakeTimeout: 5 * time.Second,
            },
        },
        baseURL:    baseURL,
        retrier:    newRetrier(3, 100*time.Millisecond), // 3 retries, 100ms base
        breaker:    newCircuitBreaker("service-name"),
    }
}
```

### 3.2 Asynchronous (Event-Driven)

```
When to use async:
  ✅ Side effects (send email after ticket creation)
  ✅ Cross-service data propagation
  ✅ Long-running operations (report generation)
  ✅ Decoupling services (producer doesn't care who consumes)
  ✅ Handling traffic spikes (queue absorbs burst)

Message Broker Selection:
  - Kafka:   High throughput, ordered, replayable. Use for event streaming.
  - RabbitMQ: Traditional queuing, routing flexibility. Use for task queues.
  - Redis Streams: Lightweight, good for simple pub/sub within a service.
  - NATS:    Ultra-low latency, simple. Good for microservice messaging.
```

### 3.3 Transactional Outbox Pattern (Critical!)

```
Problem: You need to update DB AND publish an event atomically.
         If you do them separately, one can fail without the other.

❌ WRONG (dual-write problem):
   1. Update database ← succeeds
   2. Publish to Kafka ← FAILS → data inconsistency

✅ CORRECT (Outbox pattern):
   1. In ONE transaction:
      - Update the business table
      - Insert event into outbox table
   2. Separate worker reads outbox table and publishes to Kafka
   3. Mark outbox event as published
```

```sql
-- Outbox table
CREATE TABLE outbox_events (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type TEXT NOT NULL,       -- 'ticket', 'asset'
    aggregate_id   UUID NOT NULL,
    event_type     TEXT NOT NULL,       -- 'ticket.created', 'ticket.resolved'
    payload        JSONB NOT NULL,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at   TIMESTAMPTZ,        -- NULL = not yet published
  
    -- Index for the poller
    INDEX idx_outbox_unpublished (created_at) WHERE published_at IS NULL
);
```

```go
// ✅ Write business data + event in one transaction
func (s *Service) ResolveTicket(ctx context.Context, id string) error {
    return s.repo.WithTx(ctx, func(tx *sql.Tx) error {
        // 1. Update ticket
        if err := s.ticketRepo.UpdateStatusTx(tx, id, "resolved"); err != nil {
            return err
        }
      
        // 2. Write event to outbox (same transaction!)
        event := OutboxEvent{
            AggregateType: "ticket",
            AggregateID:   id,
            EventType:     "ticket.resolved",
            Payload:       json.Marshal(TicketResolvedEvent{ID: id, ResolvedAt: time.Now()}),
        }
        return s.outboxRepo.InsertTx(tx, event)
    })
}
```

---

## 4. Event Design

### 4.1 Event Schema

```go
// ✅ Standard event envelope
type Event struct {
    ID            string          `json:"id"`              // Unique event ID (UUID)
    Type          string          `json:"type"`            // "ticket.created"
    Source        string          `json:"source"`          // "ticket-service"
    SpecVersion   string          `json:"specversion"`     // "1.0" (CloudEvents)
    Time          time.Time       `json:"time"`
    TenantID      string          `json:"tenant_id"`
    AggregateID   string          `json:"aggregate_id"`
    AggregateType string          `json:"aggregate_type"`
    Data          json.RawMessage `json:"data"`
    Metadata      EventMetadata   `json:"metadata"`
}

type EventMetadata struct {
    CorrelationID string `json:"correlation_id"` // Trace across events
    CausationID   string `json:"causation_id"`   // What caused this event
    UserID        string `json:"user_id"`         // Who triggered it
    Version       int    `json:"version"`         // Schema version
}

// ✅ Events are IMMUTABLE facts — things that happened
// ✅ Events carry the data needed by consumers (not just IDs)
// ✅ Events are versioned — V1, V2 can coexist
// ❌ Events are NOT commands — "TicketCreated" not "CreateTicket"
```

### 4.2 Event Naming Convention

```
<aggregate>.<past_tense_verb>

✅ ticket.created
✅ ticket.assigned
✅ ticket.resolved
✅ ticket.escalated
✅ asset.discovered
✅ user.activated

❌ create_ticket        (command, not event)
❌ ticket_update        (too vague)
❌ TICKET_CREATED       (inconsistent casing)
```

### 4.3 Consumer Design

```go
// ✅ Idempotent consumers — processing the same event twice is safe
func (c *Consumer) HandleTicketCreated(ctx context.Context, event Event) error {
    // Check if already processed
    if c.eventStore.IsProcessed(ctx, event.ID) {
        return nil // Already handled, skip
    }
  
    // Process the event
    if err := c.doWork(ctx, event); err != nil {
        return err
    }
  
    // Mark as processed
    return c.eventStore.MarkProcessed(ctx, event.ID)
}

// ✅ Dead letter queue for failed events
// After N retries → move to DLQ → alert → manual investigation
```

---

## 5. Data Architecture Patterns

### 5.1 CQRS (Command Query Responsibility Segregation)

```
Use CQRS when:
  ✅ Read and write patterns are very different
  ✅ Complex queries that don't map well to normalized schema
  ✅ Need to scale reads independently of writes
  ✅ Dashboard/reporting queries are slow on the write model

Architecture:
  ┌──────────┐     ┌────────────┐     ┌──────────────┐
  │ Commands  │────▶│  Write DB  │────▶│  Event Bus   │
  │ (writes)  │     │ (normalized│     │              │
  └──────────┘     │  Postgres) │     └──────┬───────┘
                    └────────────┘            │
                                              ▼
  ┌──────────┐     ┌────────────┐     ┌──────────────┐
  │ Queries   │◀────│  Read DB   │◀────│  Projector   │
  │ (reads)   │     │(denormalized│    │ (builds read │
  └──────────┘     │ /optimized) │     │  models)     │
                    └────────────┘     └──────────────┘

Simple CQRS (same DB, different models):
  - Write model: normalized tables with business rules
  - Read model: materialized views or denormalized tables
  - Sync: triggers, CDC, or application-level projection
```

### 5.2 Multi-Tier Caching

```
Tier 1: Application-level cache (in-process, sync.Map or groupcache)
  - TTL: 30s-5min
  - Size: bounded (LRU eviction)
  - Use for: frequently accessed, rarely changed data (config, feature flags)
  
Tier 2: Distributed cache (Redis)
  - TTL: 5-60 min
  - Use for: session data, computed aggregations, hot entity lookups
  - Pattern: Cache-aside with stale-while-revalidate

Tier 3: CDN / Edge cache
  - TTL: minutes to hours
  - Use for: static assets, public API responses
  - Invalidation: via purge API or versioned URLs
```

```go
// ✅ Multi-tier cache implementation
type TieredCache struct {
    local  *lru.Cache      // Tier 1: in-process
    redis  *redis.Client   // Tier 2: distributed
}

func (c *TieredCache) Get(ctx context.Context, key string) ([]byte, error) {
    // Tier 1: local cache
    if val, ok := c.local.Get(key); ok {
        return val.([]byte), nil
    }
  
    // Tier 2: Redis
    val, err := c.redis.Get(ctx, key).Bytes()
    if err == nil {
        c.local.Add(key, val) // Promote to local cache
        return val, nil
    }
  
    return nil, ErrCacheMiss
}
```

---

## 6. API Gateway Pattern

```
┌──────────────────────────────────────────────────┐
│                  API Gateway                      │
│                                                    │
│  ┌─────────────┐  ┌──────────┐  ┌─────────────┐ │
│  │   Auth &     │  │  Rate    │  │  Request    │ │
│  │   JWT        │  │  Limit   │  │  Routing    │ │
│  │   Validation │  │          │  │             │ │
│  └─────────────┘  └──────────┘  └─────────────┘ │
│  ┌─────────────┐  ┌──────────┐  ┌─────────────┐ │
│  │   Request   │  │  Circuit │  │  Response   │ │
│  │   Logging   │  │  Breaker │  │  Transform  │ │
│  │   & Tracing │  │          │  │             │ │
│  └─────────────┘  └──────────┘  └─────────────┘ │
└──────────────────────────────────────────────────┘
          │              │              │
    ┌─────┴─────┐ ┌─────┴─────┐ ┌─────┴─────┐
    │  Ticket   │ │   Asset   │ │  Endpoint │
    │  Service  │ │  Service  │ │  Service  │
    └───────────┘ └───────────┘ └───────────┘

Gateway Responsibilities:
  ✅ Authentication & JWT validation
  ✅ Rate limiting (per tenant, per user, per endpoint)
  ✅ Request/response logging
  ✅ Distributed tracing (inject trace ID)
  ✅ Request routing to backend services
  ✅ Response aggregation (BFF pattern)
  ✅ Circuit breaking for downstream services
  ✅ API versioning
  
  ❌ No business logic in the gateway
  ❌ No data transformation beyond simple mapping
```

---

## 7. Background Job Processing

### 7.1 Job Queue Design

```go
// ✅ Job definition
type Job struct {
    ID          string          `json:"id"`
    Type        string          `json:"type"`          // "generate_report", "sync_assets"
    TenantID    string          `json:"tenant_id"`
    Payload     json.RawMessage `json:"payload"`
    Priority    int             `json:"priority"`      // 0=low, 10=critical
    MaxRetries  int             `json:"max_retries"`
    Attempts    int             `json:"attempts"`
    ScheduledAt time.Time       `json:"scheduled_at"`
    CreatedAt   time.Time       `json:"created_at"`
    LockedAt    *time.Time      `json:"locked_at"`
    LockedBy    *string         `json:"locked_by"`
}

// ✅ Postgres-based job queue (for moderate throughput)
// Using SELECT FOR UPDATE SKIP LOCKED for work stealing

func (w *Worker) FetchJob(ctx context.Context) (*Job, error) {
    tx, _ := w.db.BeginTx(ctx, nil)
  
    var job Job
    err := tx.QueryRowContext(ctx, `
        SELECT id, type, tenant_id, payload, priority, attempts, max_retries
        FROM jobs
        WHERE status = 'pending' 
          AND scheduled_at <= now()
          AND (locked_at IS NULL OR locked_at < now() - INTERVAL '5 minutes')
        ORDER BY priority DESC, scheduled_at ASC
        LIMIT 1
        FOR UPDATE SKIP LOCKED
    `).Scan(&job.ID, &job.Type, &job.TenantID, &job.Payload, 
            &job.Priority, &job.Attempts, &job.MaxRetries)
  
    if err != nil {
        tx.Rollback()
        return nil, err
    }
  
    // Lock the job
    _, err = tx.ExecContext(ctx, `
        UPDATE jobs SET status = 'processing', locked_at = now(), 
        locked_by = $1, attempts = attempts + 1 WHERE id = $2
    `, w.workerID, job.ID)
  
    tx.Commit()
    return &job, err
}
```

### 7.2 Job Processing Rules

```
1. Every job is IDEMPOTENT — running it twice produces the same result
2. Every job has a MAX RETRIES with exponential backoff
3. Every job has a TIMEOUT — no infinite processing
4. Failed jobs go to a DEAD LETTER QUEUE after max retries
5. Job progress is tracked (0%, 25%, 50%, 75%, 100%)
6. Long-running jobs checkpoint their progress for resume
7. Jobs are processed in priority order
8. Each tenant's jobs are rate-limited to prevent noisy neighbor
9. Job results are stored for debugging (last N results)
10. Alert on DLQ depth > threshold
```

---

## 8. Health Checks & Readiness

```go
// ✅ Two separate health endpoints

// /health/live — "is the process alive?"
// Used by: Kubernetes liveness probe
// Checks: process is running (always returns 200 unless deadlocked)
func (h *Handler) LivenessCheck(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
    json.NewEncoder(w).Encode(map[string]string{"status": "alive"})
}

// /health/ready — "can this instance handle traffic?"
// Used by: Kubernetes readiness probe, load balancer
// Checks: all critical dependencies are reachable
func (h *Handler) ReadinessCheck(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 3*time.Second)
    defer cancel()
  
    checks := map[string]error{
        "postgres": h.db.PingContext(ctx),
        "redis":    h.cache.Ping(ctx).Err(),
    }
  
    allHealthy := true
    results := make(map[string]string)
    for name, err := range checks {
        if err != nil {
            results[name] = fmt.Sprintf("unhealthy: %v", err)
            allHealthy = false
        } else {
            results[name] = "healthy"
        }
    }
  
    if !allHealthy {
        w.WriteHeader(http.StatusServiceUnavailable)
    }
    json.NewEncoder(w).Encode(results)
}
```

---

## 9. Feature Flags

```go
// ✅ Feature flags for safe rollouts
type FeatureFlag struct {
    Name       string
    Enabled    bool                // Global kill switch
    Percentage int                 // Percentage rollout (0-100)
    Tenants    map[string]bool     // Per-tenant override
    Users      map[string]bool     // Per-user override
}

func (ff *FeatureFlag) IsEnabled(tenantID, userID string) bool {
    if !ff.Enabled {
        return false
    }
  
    // Check user-level override
    if enabled, ok := ff.Users[userID]; ok {
        return enabled
    }
  
    // Check tenant-level override
    if enabled, ok := ff.Tenants[tenantID]; ok {
        return enabled
    }
  
    // Percentage rollout (deterministic based on user ID)
    hash := fnv.New32()
    hash.Write([]byte(userID))
    return int(hash.Sum32()%100) < ff.Percentage
}

// ✅ Usage
if s.flags.Get("new_ticket_workflow").IsEnabled(tenantID, userID) {
    return s.newWorkflow(ctx, ticket)
}
return s.legacyWorkflow(ctx, ticket)

// ✅ Rules:
// - Clean up old flags within 2 weeks of 100% rollout
// - Feature flags are NOT configuration — don't abuse them
// - Every flag has an owner and an expiry date
```

---

## 10. Scalability Patterns Cheatsheet

```
Pattern              | When to Use                          | Complexity
---------------------|--------------------------------------|----------
Read Replicas        | Read-heavy workloads                 | Low
Caching              | Repeated reads of same data          | Low
Connection Pooling   | Always                               | Low
Async Processing     | Non-critical side effects            | Medium
CQRS                 | Different read/write patterns        | Medium
Horizontal Scaling   | Stateless services under load        | Medium
Database Partitioning| Tables > 100M rows                   | Medium
Event Sourcing       | Need full audit trail + replay       | High
Database Sharding    | Single DB can't handle write volume  | Very High
```

---

## 11. Capacity Planning Template

```
For any new feature, estimate:

1. STORAGE
   - Row size × expected count × retention period
   - Index overhead (~30-50% of table size)
   - Example: 1KB/ticket × 100K tickets/month × 24 months = ~2.4 GB + indexes

2. THROUGHPUT
   - Peak QPS (usually 10x average)
   - Read:Write ratio
   - Example: 100 QPS avg → 1000 QPS peak, 90:10 read:write

3. LATENCY
   - p50 target (50th percentile)
   - p99 target (99th percentile)
   - Example: p50 < 50ms, p99 < 500ms

4. AVAILABILITY
   - Uptime target
   - Maximum acceptable downtime/month
   - Example: 99.9% = 8.7 hours downtime/year

5. COMPUTE
   - CPU per request × QPS = required cores
   - Memory per connection × max connections = required RAM
```

---

> **"Premature optimization is the root of all evil, but premature architecture is the root of all cost."**
>
> Build the simplest thing that meets your requirements. Scale when data tells you to, not when fear tells you to.
>
