# 🏗️ Backend Engineering Rules — Go / Production-Grade Systems

> These rules encode 10–20 years of battle-tested backend engineering wisdom from
> organizations like Google, Uber, Meta, Stripe, and Cloudflare.
> Follow them religiously. Deviate only with written justification in a design doc.

---

## Table of Contents

1. [Project Structure &amp; Code Organization](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#1-project-structure--code-organization)
2. [Go Language Best Practices](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#2-go-language-best-practices)
3. [API Design](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#3-api-design)
4. [Database Design &amp; Data Layer](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#4-database-design--data-layer)
5. [System Design Principles](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#5-system-design-principles)
6. [Error Handling &amp; Resilience](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#6-error-handling--resilience)
7. [Observability — Logging, Metrics, Tracing](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#7-observability--logging-metrics-tracing)
8. [Security](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#8-security)
9. [Testing](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#9-testing)
10. [Performance &amp; Scalability](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#10-performance--scalability)
11. [Concurrency &amp; Goroutine Management](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#11-concurrency--goroutine-management)
12. [Configuration &amp; Secrets Management](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#12-configuration--secrets-management)
13. [CI/CD &amp; Deployment](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#13-cicd--deployment)
14. [Dependency Management](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#14-dependency-management)
15. [Documentation](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#15-documentation)
16. [Code Review Standards](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#16-code-review-standards)

---

## 1. Project Structure & Code Organization

### 1.1 Standard Layout (Domain-Driven)

```
/
├── cmd/                        # Application entrypoints
│   ├── api-server/
│   │   └── main.go             # Only wiring — no business logic
│   ├── worker/
│   │   └── main.go
│   └── migrate/
│       └── main.go
├── internal/                   # Private application code (Go enforces this)
│   ├── domain/                 # Core business entities & interfaces (NO external deps)
│   │   ├── user.go
│   │   ├── ticket.go
│   │   └── errors.go
│   ├── service/                # Business logic / use cases
│   │   ├── user_service.go
│   │   └── ticket_service.go
│   ├── repository/             # Data access implementations
│   │   ├── postgres/
│   │   │   ├── user_repo.go
│   │   │   └── ticket_repo.go
│   │   └── redis/
│   │       └── cache_repo.go
│   ├── handler/                # HTTP/gRPC handlers (transport layer)
│   │   ├── http/
│   │   │   ├── user_handler.go
│   │   │   ├── middleware/
│   │   │   └── router.go
│   │   └── grpc/
│   │       └── user_handler.go
│   ├── worker/                 # Background job processors
│   ├── config/                 # Configuration structs & loading
│   └── platform/               # Cross-cutting infra: db, cache, queue clients
│       ├── postgres.go
│       ├── redis.go
│       └── kafka.go
├── pkg/                        # Public reusable libraries (think before adding here)
│   ├── httputil/
│   ├── pagination/
│   └── validator/
├── api/                        # API contracts
│   ├── openapi/
│   │   └── v1.yaml
│   └── proto/
│       └── v1/
├── migrations/                 # Database migrations (sequential, numbered)
│   ├── 000001_create_users.up.sql
│   └── 000001_create_users.down.sql
├── scripts/                    # Build, deploy, dev helper scripts
├── deployments/                # Docker, K8s, Terraform
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── k8s/
├── docs/                       # Architecture Decision Records, design docs
│   └── adr/
├── go.mod
├── go.sum
├── Makefile
└── .golangci.yml               # Linter config
```

### 1.2 Rules

* **`cmd/` is thin.** `main.go` only does: parse config → init dependencies → wire services → start server. Zero business logic.
* **`internal/domain/` has ZERO external imports.** No database drivers, no HTTP frameworks. Pure Go types and interfaces.
* **Dependency flows inward.** `handler → service → repository`. Never the reverse. Repository implements domain interfaces.
* **One package = one responsibility.** If you can't name it in one word, split it.
* **No `utils/`, `helpers/`, `common/` packages.** These become dumping grounds. Be specific: `httputil`, `timeutil`, `stringconv`.
* **`pkg/` is for genuinely reusable code** that could be a separate module. Default to `internal/`.
* **No circular imports.** If you hit one, your abstraction boundaries are wrong. Introduce an interface.
* **Group by domain, not by technical layer** when the project grows. E.g., `internal/billing/` contains its own handler, service, repo.

---

## 2. Go Language Best Practices

### 2.1 Naming

```go
// ✅ Good — exported names are clear without package prefix
user.New()          // not user.NewUser()
user.Service        // not user.UserService
config.Load()       // not config.LoadConfig()

// ✅ Good — short variable names in small scopes
for i, v := range items { ... }
func (s *Service) Get(ctx context.Context, id string) (*User, error)

// ✅ Good — descriptive names in large scopes
var defaultRequestTimeout = 30 * time.Second

// ❌ Bad
var DRTimeout = 30  // Unclear abbreviation, raw number
```

### 2.2 Interfaces

```go
// ✅ Define interfaces where they are CONSUMED, not where implemented
// internal/service/user_service.go
type UserRepository interface {
    Get(ctx context.Context, id string) (*domain.User, error)
    Create(ctx context.Context, user *domain.User) error
}

type Service struct {
    repo UserRepository  // depend on interface, not concrete
}

// ❌ Never define interfaces alongside the implementation
// ❌ Never create interfaces with 10+ methods — split them
```

* **Accept interfaces, return structs.** Functions should take narrow interfaces and return concrete types.
* **Small interfaces.** 1-3 methods max. `io.Reader` is the gold standard.
* **No premature interfaces.** Don't create an interface until you have 2+ implementations or need it for testing.

### 2.3 Struct Initialization

```go
// ✅ Use functional options for complex constructors
type Server struct {
    addr         string
    readTimeout  time.Duration
    writeTimeout time.Duration
    logger       *slog.Logger
}

type Option func(*Server)

func WithReadTimeout(d time.Duration) Option {
    return func(s *Server) { s.readTimeout = d }
}

func New(addr string, opts ...Option) *Server {
    s := &Server{
        addr:         addr,
        readTimeout:  5 * time.Second,   // sensible defaults
        writeTimeout: 10 * time.Second,
    }
    for _, opt := range opts {
        opt(s)
    }
    return s
}

// ✅ Use constructor functions, not bare struct literals
srv := server.New(":8080", server.WithReadTimeout(10*time.Second))

// ❌ Don't expose struct fields if they shouldn't be mutated after creation
```

### 2.4 Context

```go
// ✅ context.Context is ALWAYS the first parameter
func (s *Service) GetUser(ctx context.Context, id string) (*User, error)

// ✅ Use context for cancellation, deadlines, and request-scoped values
ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
defer cancel()

// ✅ Pass context down the entire call chain — never discard it
result, err := s.repo.Get(ctx, id)

// ❌ Never store context in a struct
// ❌ Never use context.Background() in request handlers — use the request's ctx
// ❌ Never put business logic data in context — only request-scoped metadata
//    (request ID, auth claims, trace ID)
```

### 2.5 Zero Values & Nil

```go
// ✅ Design types so zero value is useful
type Config struct {
    MaxRetries int  // zero = no retries (valid default)
}

// ✅ Return pointer + error for "might not exist"
func (r *Repo) FindByEmail(ctx context.Context, email string) (*User, error)
// Returns (nil, nil) = not found, (nil, err) = error, (user, nil) = found

// ✅ Prefer returning domain-specific sentinel errors over (nil, nil)
var ErrNotFound = errors.New("not found")
// Then: return nil, ErrNotFound
```

---

## 3. API Design

### 3.1 REST API Rules

```
# URL structure
GET    /api/v1/tickets              # List (with pagination)
POST   /api/v1/tickets              # Create
GET    /api/v1/tickets/{id}         # Read
PUT    /api/v1/tickets/{id}         # Full update
PATCH  /api/v1/tickets/{id}         # Partial update
DELETE /api/v1/tickets/{id}         # Delete

# Nested resources (max 2 levels deep)
GET    /api/v1/users/{id}/tickets

# Filtering, sorting, pagination via query params
GET    /api/v1/tickets?status=open&sort=-created_at&page=2&per_page=25
```

### 3.2 Request/Response Conventions

```go
// ✅ Always use a dedicated request/response struct per endpoint
type CreateTicketRequest struct {
    Title       string   `json:"title" validate:"required,min=1,max=500"`
    Description string   `json:"description" validate:"max=10000"`
    Priority    string   `json:"priority" validate:"required,oneof=low medium high critical"`
    Tags        []string `json:"tags" validate:"max=10,dive,max=50"`
}

type CreateTicketResponse struct {
    ID        string    `json:"id"`
    Title     string    `json:"title"`
    Status    string    `json:"status"`
    CreatedAt time.Time `json:"created_at"`
}

// ✅ Standard error response
type ErrorResponse struct {
    Error struct {
        Code    string            `json:"code"`              // machine-readable
        Message string            `json:"message"`           // human-readable
        Details map[string]string `json:"details,omitempty"` // field-level errors
        TraceID string            `json:"trace_id"`          // for debugging
    } `json:"error"`
}

// ✅ Standard list response with pagination
type ListResponse[T any] struct {
    Data       []T              `json:"data"`
    Pagination PaginationMeta   `json:"pagination"`
}

type PaginationMeta struct {
    Page       int  `json:"page"`
    PerPage    int  `json:"per_page"`
    Total      int  `json:"total"`
    TotalPages int  `json:"total_pages"`
    HasMore    bool `json:"has_more"`
}
```

### 3.3 HTTP Status Codes — Use Correctly

```
200 OK              — Successful read/update
201 Created         — Successful creation (include Location header)
204 No Content      — Successful delete
400 Bad Request     — Validation error, malformed JSON
401 Unauthorized    — Missing/invalid authentication
403 Forbidden       — Authenticated but not authorized
404 Not Found       — Resource doesn't exist
409 Conflict        — Duplicate resource, version conflict
422 Unprocessable   — Semantically invalid (valid JSON, bad business logic)
429 Too Many Reqs   — Rate limited (include Retry-After header)
500 Internal Error  — Unexpected server error (log it, alert on it)
503 Service Unavail — Dependency down, maintenance mode
```

### 3.4 API Versioning

* **URL path versioning:** `/api/v1/`, `/api/v2/`
* Never break backward compatibility within a version.
* Deprecate with `Sunset` header and minimum 6-month notice.
* New fields are additive (non-breaking). Removing/renaming fields = new version.

### 3.5 Idempotency

```go
// ✅ All mutating endpoints accept an Idempotency-Key header
// Store the key + response in Redis with TTL
func (h *Handler) CreatePayment(w http.ResponseWriter, r *http.Request) {
    idempotencyKey := r.Header.Get("Idempotency-Key")
    if idempotencyKey != "" {
        if cached, err := h.cache.Get(ctx, "idempotency:"+idempotencyKey); err == nil {
            // Return cached response
            return
        }
    }
    // Process request...
    // Cache response with idempotency key (TTL 24h)
}
```

---

## 4. Database Design & Data Layer

### 4.1 Schema Design Rules

```sql
-- ✅ Every table MUST have:
CREATE TABLE tickets (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),   -- UUID, not serial
    tenant_id   UUID NOT NULL,                                -- Multi-tenancy from day 1
    title       TEXT NOT NULL CHECK (char_length(title) <= 500),
    status      TEXT NOT NULL DEFAULT 'open'
                CHECK (status IN ('open','in_progress','resolved','closed')),
    priority    SMALLINT NOT NULL DEFAULT 0,
    assigned_to UUID REFERENCES users(id),
  
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),           -- Always TIMESTAMPTZ
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at  TIMESTAMPTZ,                                  -- Soft delete
    created_by  UUID NOT NULL REFERENCES users(id),
    version     INTEGER NOT NULL DEFAULT 1,                   -- Optimistic locking
  
    -- ✅ Composite index for most common query pattern
    CONSTRAINT uq_tenant_ticket UNIQUE (tenant_id, id)
);

-- ✅ Indexes for actual query patterns (not every column!)
CREATE INDEX idx_tickets_tenant_status ON tickets(tenant_id, status) 
    WHERE deleted_at IS NULL;
CREATE INDEX idx_tickets_tenant_assigned ON tickets(tenant_id, assigned_to) 
    WHERE deleted_at IS NULL;
CREATE INDEX idx_tickets_created_at ON tickets(created_at DESC);

-- ✅ Updated_at trigger
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    NEW.version = OLD.version + 1;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_updated_at BEFORE UPDATE ON tickets
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

### 4.2 Data Layer Rules

```go
// ✅ Repository pattern — one repo per aggregate root
type TicketRepository interface {
    Get(ctx context.Context, tenantID, ticketID string) (*domain.Ticket, error)
    List(ctx context.Context, tenantID string, filter TicketFilter) ([]domain.Ticket, int, error)
    Create(ctx context.Context, ticket *domain.Ticket) error
    Update(ctx context.Context, ticket *domain.Ticket) error  // Uses optimistic locking
    Delete(ctx context.Context, tenantID, ticketID string) error // Soft delete
}

// ✅ Always use parameterized queries — NEVER string concatenation
func (r *repo) Get(ctx context.Context, tenantID, id string) (*domain.Ticket, error) {
    query := `SELECT id, title, status, priority, created_at, updated_at, version
              FROM tickets
              WHERE tenant_id = $1 AND id = $2 AND deleted_at IS NULL`
  
    var t domain.Ticket
    err := r.db.QueryRowContext(ctx, query, tenantID, id).Scan(
        &t.ID, &t.Title, &t.Status, &t.Priority, 
        &t.CreatedAt, &t.UpdatedAt, &t.Version,
    )
    if errors.Is(err, sql.ErrNoRows) {
        return nil, domain.ErrNotFound
    }
    return &t, err
}

// ✅ Optimistic locking on updates
func (r *repo) Update(ctx context.Context, t *domain.Ticket) error {
    query := `UPDATE tickets 
              SET title = $1, status = $2, priority = $3
              WHERE id = $4 AND tenant_id = $5 AND version = $6 AND deleted_at IS NULL`
  
    result, err := r.db.ExecContext(ctx, query, 
        t.Title, t.Status, t.Priority, t.ID, t.TenantID, t.Version)
    if err != nil {
        return fmt.Errorf("update ticket: %w", err)
    }
    rows, _ := result.RowsAffected()
    if rows == 0 {
        return domain.ErrConflict // Someone else modified it
    }
    return nil
}
```

### 4.3 Migration Rules

* Migrations are **sequential, numbered, and immutable** once merged to main.
* Every migration has an **up** and a  **down** .
* **Never** modify a migration that has been applied to any environment.
* Large data migrations run as  **background jobs** , not in the migration itself.
* Every DDL change must be **backward compatible** with the previous app version (for zero-downtime deploys).
  * Add column → deploy code → backfill → add constraint (multi-step)
  * Never rename a column in one step.

### 4.4 Connection Pool Management

```go
// ✅ Configure pool settings explicitly
db.SetMaxOpenConns(25)                  // Match your expected concurrency
db.SetMaxIdleConns(10)                  // ~40% of max open
db.SetConnMaxLifetime(30 * time.Minute) // Prevent stale connections
db.SetConnMaxIdleTime(5 * time.Minute)  // Release idle connections

// ✅ Always check connection health at startup
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()
if err := db.PingContext(ctx); err != nil {
    log.Fatal("database unreachable", "error", err)
}
```

### 4.5 Transaction Management

```go
// ✅ Use a transaction helper to ensure proper commit/rollback
func (r *repo) WithTx(ctx context.Context, fn func(tx *sql.Tx) error) error {
    tx, err := r.db.BeginTx(ctx, nil)
    if err != nil {
        return fmt.Errorf("begin tx: %w", err)
    }
  
    defer func() {
        if p := recover(); p != nil {
            _ = tx.Rollback()
            panic(p) // re-throw after rollback
        }
    }()
  
    if err := fn(tx); err != nil {
        if rbErr := tx.Rollback(); rbErr != nil {
            return fmt.Errorf("tx rollback failed: %v, original error: %w", rbErr, err)
        }
        return err
    }
  
    return tx.Commit()
}

// ✅ Keep transactions SHORT — no external API calls inside a transaction
// ❌ Never hold a transaction open across an HTTP call or message queue publish
```

### 4.6 Query Performance Rules

* **Every query must use an index.** Run `EXPLAIN ANALYZE` before shipping.
* **No SELECT *.** Explicitly list columns.
* **N+1 queries are banned.** Use JOINs or batch queries.
* **LIMIT everything.** No unbounded queries. Default page size ≤ 100, hard max ≤ 1000.
* **Use cursor-based pagination** for large datasets (not OFFSET).
* **Read replicas** for read-heavy queries. Write to primary only.

---

## 5. System Design Principles

### 5.1 The Fundamentals

1. **Design for failure.** Every external call will fail. Every dependency will go down. Plan for it.
2. **Stateless services.** All state lives in the database/cache/queue — never in the process.
3. **Horizontal scaling by default.** If your service can't run N copies behind a load balancer, fix it.
4. **Async by default for side effects.** Sending an email after signup? That's a queue job, not a synchronous call.
5. **Data locality.** Keep data close to the compute. Co-locate services that talk frequently.

### 5.2 Service Boundaries

```
// ✅ Service boundary checklist:
// - Does it own its data? (own database/schema)
// - Can it deploy independently?
// - Does it have a clear bounded context?
// - Can a single team own it?

// ❌ Don't create a microservice for every CRUD entity
// ❌ Don't share databases between services
// ✅ Start with a well-structured monolith, extract when pain justifies it
```

### 5.3 Communication Patterns

```
Synchronous (HTTP/gRPC):
  ✅ Use for: queries, real-time user-facing operations
  ❌ Avoid for: fire-and-forget operations, long-running tasks

Asynchronous (Message Queue):
  ✅ Use for: events, notifications, cross-service side effects
  ✅ Use for: anything that can tolerate seconds of delay
  Pattern: Transactional Outbox — write event to DB in same transaction,
           then publish from outbox table (prevents dual-write problems)

gRPC:
  ✅ Use for: internal service-to-service communication
  ✅ Use for: streaming, high-throughput scenarios
  ❌ Don't use for: public APIs (use REST + OpenAPI)
```

### 5.4 Caching Strategy

```go
// ✅ Cache-Aside Pattern (most common, safest)
func (s *Service) GetUser(ctx context.Context, id string) (*User, error) {
    // 1. Check cache
    cacheKey := fmt.Sprintf("user:%s", id)
    if cached, err := s.cache.Get(ctx, cacheKey); err == nil {
        return cached.(*User), nil
    }
  
    // 2. Miss → query DB
    user, err := s.repo.Get(ctx, id)
    if err != nil {
        return nil, err
    }
  
    // 3. Populate cache (async-safe, short TTL)
    _ = s.cache.Set(ctx, cacheKey, user, 5*time.Minute)
  
    return user, nil
}

// ✅ Cache invalidation rules:
// - Use short TTLs (5-15 min) over manual invalidation
// - Invalidate on write (delete cache key after DB update)
// - Use cache-aside, NOT write-through (too complex, consistency issues)
// - Cache at the service layer, never at the repository layer
// - Prefix all keys with service name: "ticketsvc:ticket:{id}"
```

### 5.5 Rate Limiting

```go
// ✅ Implement at multiple layers:
// 1. API Gateway: Global rate limit (e.g., 1000 req/min per tenant)
// 2. Service level: Per-endpoint limits (e.g., 10 creates/min per user)
// 3. Dependency level: Circuit breakers on outgoing calls

// ✅ Use Token Bucket or Sliding Window Counter (Redis-backed for distributed)
// ✅ Return 429 with Retry-After header
// ✅ Different limits for different tiers (free vs paid)
```

---

## 6. Error Handling & Resilience

### 6.1 Error Design

```go
// ✅ Define domain-specific error types
package domain

import "errors"

var (
    ErrNotFound     = errors.New("not found")
    ErrConflict     = errors.New("conflict")
    ErrUnauthorized = errors.New("unauthorized")
    ErrForbidden    = errors.New("forbidden")
    ErrValidation   = errors.New("validation error")
)

// ✅ Rich error type for validation errors
type ValidationError struct {
    Field   string `json:"field"`
    Message string `json:"message"`
}

type ValidationErrors struct {
    Errors []ValidationError
}

func (e *ValidationErrors) Error() string {
    return fmt.Sprintf("%d validation errors", len(e.Errors))
}

// ✅ Wrap errors with context at every layer boundary
func (s *Service) GetTicket(ctx context.Context, id string) (*Ticket, error) {
    ticket, err := s.repo.Get(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("get ticket %s: %w", id, err) // wrap, don't replace
    }
    return ticket, nil
}

// ✅ Map domain errors to HTTP status in the handler layer ONLY
func mapError(err error) int {
    switch {
    case errors.Is(err, domain.ErrNotFound):
        return http.StatusNotFound
    case errors.Is(err, domain.ErrConflict):
        return http.StatusConflict
    case errors.Is(err, domain.ErrValidation):
        return http.StatusUnprocessableEntity
    case errors.Is(err, domain.ErrUnauthorized):
        return http.StatusUnauthorized
    case errors.Is(err, domain.ErrForbidden):
        return http.StatusForbidden
    default:
        return http.StatusInternalServerError
    }
}
```

### 6.2 Error Rules

* **NEVER ignore errors.** Every `err` must be checked. Configure linter to enforce.
* **Wrap with context.** `fmt.Errorf("doing X: %w", err)` — always use `%w` for wrapping.
* **Don't log AND return.** Either handle the error (log + decide) or return it. Never both.
* **Sentinel errors for expected cases** (`ErrNotFound`). Wrapped errors for unexpected ones.
* **Never expose internal errors to the API.** Log the full error server-side, return a sanitized message to the client.
* **Panics are for programmer errors only** (nil pointer that should never happen). Never panic for runtime errors.

### 6.3 Resilience Patterns

```go
// ✅ Circuit Breaker — on all external service calls
breaker := gobreaker.NewCircuitBreaker(gobreaker.Settings{
    Name:        "payment-service",
    MaxRequests: 3,                      // requests in half-open state
    Interval:    10 * time.Second,       // reset failure count interval
    Timeout:     30 * time.Second,       // time before half-open
    ReadyToTrip: func(counts gobreaker.Counts) bool {
        return counts.ConsecutiveFailures > 5
    },
})

// ✅ Retry with exponential backoff + jitter
func retryWithBackoff(ctx context.Context, maxRetries int, fn func() error) error {
    var err error
    for i := 0; i < maxRetries; i++ {
        if err = fn(); err == nil {
            return nil
        }
        if !isRetryable(err) {
            return err
        }
        backoff := time.Duration(math.Pow(2, float64(i))) * 100 * time.Millisecond
        jitter := time.Duration(rand.Int63n(int64(backoff / 2)))
        select {
        case <-time.After(backoff + jitter):
        case <-ctx.Done():
            return ctx.Err()
        }
    }
    return err
}

// ✅ Timeouts on EVERYTHING
// - HTTP client calls: 5-30s
// - Database queries: 5-10s
// - Cache operations: 1-2s
// - gRPC calls: set deadline in context

// ✅ Bulkhead pattern — isolate failure domains
// Use separate connection pools / goroutine pools per dependency
```

### 6.4 Graceful Shutdown

```go
func main() {
    srv := &http.Server{Addr: ":8080", Handler: router}
  
    // Start server
    go func() {
        if err := srv.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatal("server error", "error", err)
        }
    }()
  
    // Wait for interrupt
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit
  
    log.Info("shutting down gracefully...")
  
    // Grace period for in-flight requests
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
  
    // Stop accepting new requests, finish existing ones
    if err := srv.Shutdown(ctx); err != nil {
        log.Error("forced shutdown", "error", err)
    }
  
    // Close other resources
    db.Close()
    cache.Close()
  
    log.Info("shutdown complete")
}
```

---

## 7. Observability — Logging, Metrics, Tracing

### 7.1 Structured Logging

```go
// ✅ Use slog (Go 1.21+ stdlib) or zerolog
import "log/slog"

// ✅ Initialize with JSON handler for production
logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
    Level: slog.LevelInfo,
}))
slog.SetDefault(logger)

// ✅ Always include context — request_id, tenant_id, user_id
func (h *Handler) GetTicket(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    logger := slog.With(
        "request_id", middleware.GetRequestID(ctx),
        "tenant_id",  middleware.GetTenantID(ctx),
        "method",     r.Method,
        "path",       r.URL.Path,
    )
  
    logger.Info("handling request")
  
    ticket, err := h.service.Get(ctx, ticketID)
    if err != nil {
        logger.Error("failed to get ticket",
            "ticket_id", ticketID,
            "error", err,
        )
        // respond with error...
        return
    }
  
    logger.Info("ticket retrieved", "ticket_id", ticket.ID)
}
```

### 7.2 Logging Rules

* **Log at service boundaries** — incoming request, outgoing response, external calls.
* **Never log sensitive data** — passwords, tokens, PII, credit cards. Redact or mask.
* **Structured only** — no `fmt.Sprintf("user %s did %s", ...)`. Use key-value pairs.
* **Log levels matter:**
  * `DEBUG` — development only, verbose
  * `INFO` — business events (user created, order placed)
  * `WARN` — recoverable issues (retry succeeded, deprecated usage)
  * `ERROR` — failures requiring attention (DB down, unhandled error)
* **Don't log in hot loops.** Sample if needed.
* **Include trace_id / request_id in every log line.**

### 7.3 Metrics

```go
// ✅ The Four Golden Signals (Google SRE)
// 1. Latency    — histogram of request duration
// 2. Traffic    — request rate (QPS)
// 3. Errors     — error rate (5xx count)
// 4. Saturation — resource utilization (CPU, memory, connections, goroutines)

// ✅ RED method for services
requestDuration := prometheus.NewHistogramVec(prometheus.HistogramOpts{
    Name:    "http_request_duration_seconds",
    Help:    "HTTP request latency",
    Buckets: prometheus.DefBuckets,
}, []string{"method", "path", "status"})

requestTotal := prometheus.NewCounterVec(prometheus.CounterOpts{
    Name: "http_requests_total",
    Help: "Total HTTP requests",
}, []string{"method", "path", "status"})

// ✅ USE method for resources
dbPoolActive := prometheus.NewGauge(prometheus.GaugeOpts{
    Name: "db_pool_active_connections",
})

// ✅ Business metrics too!
ticketsCreated := prometheus.NewCounterVec(prometheus.CounterOpts{
    Name: "tickets_created_total",
}, []string{"tenant_id", "priority"})
```

### 7.4 Distributed Tracing

```go
// ✅ Use OpenTelemetry — it's the standard
// Every incoming request gets a trace ID
// Every outgoing call (DB, cache, HTTP, gRPC) gets a child span

// ✅ Propagate trace context across service boundaries
// HTTP: via W3C traceparent header
// gRPC: via metadata
// Kafka: via message headers
```

---

## 8. Security

### 8.1 Authentication & Authorization

```go
// ✅ JWT validation middleware
func AuthMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        token := extractBearerToken(r)
        if token == "" {
            respondError(w, http.StatusUnauthorized, "missing token")
            return
        }
      
        claims, err := validateJWT(token)
        if err != nil {
            respondError(w, http.StatusUnauthorized, "invalid token")
            return
        }
      
        // Store claims in context for downstream use
        ctx := context.WithValue(r.Context(), claimsKey, claims)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// ✅ Tenant isolation — EVERY query must be scoped
// NEVER trust the user to send the correct tenant_id
func getTenantID(ctx context.Context) string {
    return ctx.Value(claimsKey).(*Claims).TenantID // derived from JWT, not request body
}
```

### 8.2 Security Rules

* **NEVER trust client input.** Validate and sanitize everything.
* **Parameterized queries only.** SQL injection is still the #1 vulnerability.
* **Hash passwords with bcrypt/argon2** — never MD5/SHA.
* **Secrets NEVER in code.** Use environment variables or a vault.
* **HTTPS only.** Redirect HTTP to HTTPS. Set HSTS header.
* **CORS configured strictly.** Never `Access-Control-Allow-Origin: *` in production.
* **Rate limit authentication endpoints** aggressively (5 attempts / minute).
* **Audit log all sensitive operations** — who did what, when, from where.
* **Principle of least privilege** — service accounts get minimum required permissions.
* **Dependency scanning** — run `govulncheck` and Snyk/Trivy in CI.

### 8.3 Input Validation

```go
// ✅ Validate at the handler layer BEFORE it reaches the service
func (h *Handler) CreateTicket(w http.ResponseWriter, r *http.Request) {
    var req CreateTicketRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        respondError(w, http.StatusBadRequest, "invalid JSON")
        return
    }
  
    if err := h.validator.Struct(req); err != nil {
        respondValidationError(w, err)
        return
    }
  
    // sanitize
    req.Title = strings.TrimSpace(req.Title)
    req.Description = bluemonday.StrictPolicy().Sanitize(req.Description)
  
    // proceed to service layer...
}

// ✅ Use struct tags for declarative validation
type Request struct {
    Email    string `validate:"required,email,max=255"`
    Age      int    `validate:"gte=0,lte=150"`
    URL      string `validate:"omitempty,url"`
}
```

---

## 9. Testing

### 9.1 Test Structure

```
internal/service/
├── user_service.go
├── user_service_test.go        # Unit tests (same package)
└── user_service_integration_test.go  # Integration tests

// File naming:
// *_test.go        — unit tests (mocked dependencies)
// *_integration_test.go — needs real DB/cache (use build tag)
```

### 9.2 Unit Testing Rules

```go
// ✅ Table-driven tests — the Go standard
func TestService_CreateTicket(t *testing.T) {
    tests := []struct {
        name    string
        input   CreateTicketInput
        setup   func(*MockRepo)
        want    *Ticket
        wantErr error
    }{
        {
            name:  "success",
            input: CreateTicketInput{Title: "Bug", Priority: "high"},
            setup: func(m *MockRepo) {
                m.On("Create", mock.Anything, mock.Anything).Return(nil)
            },
            want: &Ticket{Title: "Bug", Status: "open"},
        },
        {
            name:  "validation error - empty title",
            input: CreateTicketInput{Title: "", Priority: "high"},
            wantErr: domain.ErrValidation,
        },
        {
            name:  "repo error propagated",
            input: CreateTicketInput{Title: "Bug", Priority: "high"},
            setup: func(m *MockRepo) {
                m.On("Create", mock.Anything, mock.Anything).
                    Return(errors.New("connection refused"))
            },
            wantErr: errors.New("connection refused"),
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            repo := new(MockRepo)
            if tt.setup != nil {
                tt.setup(repo)
            }
            svc := NewService(repo)
          
            got, err := svc.Create(context.Background(), tt.input)
          
            if tt.wantErr != nil {
                require.Error(t, err)
                assert.ErrorIs(t, err, tt.wantErr)
                return
            }
            require.NoError(t, err)
            assert.Equal(t, tt.want.Title, got.Title)
        })
    }
}

// ✅ Use testify for assertions (assert for non-fatal, require for fatal)
// ✅ Use interfaces + mocks for dependencies (mockery or hand-written)
// ✅ Test behavior, not implementation details
```

### 9.3 Integration Testing

```go
// ✅ Use testcontainers for real databases
//go:build integration

func TestTicketRepo_Integration(t *testing.T) {
    ctx := context.Background()
  
    // Spin up Postgres in Docker
    pgContainer, err := postgres.RunContainer(ctx,
        testcontainers.WithImage("postgres:16-alpine"),
        postgres.WithDatabase("testdb"),
    )
    require.NoError(t, err)
    defer pgContainer.Terminate(ctx)
  
    connStr, _ := pgContainer.ConnectionString(ctx)
    db, _ := sql.Open("postgres", connStr)
  
    // Run migrations
    runMigrations(db)
  
    repo := NewTicketRepo(db)
  
    t.Run("create and get", func(t *testing.T) {
        ticket := &domain.Ticket{Title: "Test", TenantID: "t1"}
        err := repo.Create(ctx, ticket)
        require.NoError(t, err)
      
        got, err := repo.Get(ctx, "t1", ticket.ID)
        require.NoError(t, err)
        assert.Equal(t, "Test", got.Title)
    })
}
```

### 9.4 Testing Rules

* **Unit test coverage ≥ 80%** for service/business logic. Don't chase 100% — test behavior.
* **Integration tests for every repository method.**
* **No test sleeps.** Use polling/channels/conditions instead of `time.Sleep`.
* **Tests must be independent.** No shared state. No ordering dependencies.
* **Each test creates its own data.** Clean up or use transactions that rollback.
* **Test the error paths.** Happy path testing is not enough.
* **Benchmark hot paths.** Use `b.Run` for critical functions.
* **Fuzz test** input parsing, validation, and serialization.

---

## 10. Performance & Scalability

### 10.1 General Rules

```go
// ✅ Preallocate slices when size is known
users := make([]User, 0, expectedCount)

// ✅ Use sync.Pool for frequently allocated objects
var bufPool = sync.Pool{
    New: func() interface{} {
        return new(bytes.Buffer)
    },
}

buf := bufPool.Get().(*bytes.Buffer)
buf.Reset()
defer bufPool.Put(buf)

// ✅ Avoid unnecessary allocations in hot paths
// Use strings.Builder instead of string concatenation
// Use []byte instead of string for mutable data
// Use pointer receivers for large structs

// ✅ Profile before optimizing
// go tool pprof http://localhost:6060/debug/pprof/profile
// go tool pprof http://localhost:6060/debug/pprof/heap
```

### 10.2 HTTP Performance

```go
// ✅ Configure HTTP server properly
srv := &http.Server{
    Addr:              ":8080",
    ReadTimeout:       5 * time.Second,    // Time to read full request
    ReadHeaderTimeout: 2 * time.Second,    // Time to read headers
    WriteTimeout:      10 * time.Second,   // Time to write response
    IdleTimeout:       120 * time.Second,  // Keep-alive timeout
    MaxHeaderBytes:    1 << 20,            // 1MB max headers
}

// ✅ Reuse HTTP clients — NEVER create per-request
var httpClient = &http.Client{
    Timeout: 10 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        IdleConnTimeout:     90 * time.Second,
    },
}
```

### 10.3 Database Performance

* **Connection pooling** — configure max open, max idle, max lifetime.
* **Prepared statements** for queries executed > 100 times/second.
* **Batch inserts** — use `COPY` or multi-row `INSERT` for bulk data.
* **Read replicas** — route reads to replicas, writes to primary.
* **Denormalize for reads** when justified. Normalize for writes.
* **Partition large tables** — by tenant_id, date, or hash.

---

## 11. Concurrency & Goroutine Management

### 11.1 Rules

```go
// ✅ Always use errgroup for concurrent operations
func (s *Service) GetDashboard(ctx context.Context, tenantID string) (*Dashboard, error) {
    g, ctx := errgroup.WithContext(ctx)
  
    var tickets []Ticket
    var users []User
    var metrics Metrics
  
    g.Go(func() error {
        var err error
        tickets, err = s.ticketRepo.List(ctx, tenantID)
        return err
    })
    g.Go(func() error {
        var err error
        users, err = s.userRepo.List(ctx, tenantID)
        return err
    })
    g.Go(func() error {
        var err error
        metrics, err = s.metricsRepo.Get(ctx, tenantID)
        return err
    })
  
    if err := g.Wait(); err != nil {
        return nil, fmt.Errorf("get dashboard: %w", err)
    }
  
    return &Dashboard{Tickets: tickets, Users: users, Metrics: metrics}, nil
}

// ✅ Bound goroutine creation with semaphores
sem := make(chan struct{}, 10) // max 10 concurrent
for _, item := range items {
    sem <- struct{}{}
    go func(item Item) {
        defer func() { <-sem }()
        process(item)
    }(item)
}

// ✅ NEVER launch goroutines without lifecycle management
// Every goroutine must have:
// 1. A way to be signaled to stop (context cancellation or done channel)
// 2. A way to report it has stopped (WaitGroup or errgroup)
// 3. Panic recovery (defer recover in the goroutine)

// ❌ NEVER do this:
go doSomething() // fire and forget — leaked goroutine
```

### 11.2 Channel Rules

```go
// ✅ Channel ownership: creator closes, receivers only read
ch := make(chan Result, bufferSize)
go func() {
    defer close(ch)  // producer closes
    for _, item := range items {
        ch <- process(item)
    }
}()

for result := range ch {  // consumer ranges until closed
    handle(result)
}

// ✅ Always use select with context for channel operations
select {
case result := <-ch:
    process(result)
case <-ctx.Done():
    return ctx.Err()
}

// ✅ Buffer sizes: 0 for synchronization, small (1-100) for smoothing, never unbounded
// ❌ Never use unbounded channels (they're a memory leak waiting to happen)
```

### 11.3 Mutex Rules

```go
// ✅ Keep critical sections small
type Cache struct {
    mu    sync.RWMutex
    items map[string]*Item
}

func (c *Cache) Get(key string) (*Item, bool) {
    c.mu.RLock()
    defer c.mu.RUnlock()
    item, ok := c.items[key]
    return item, ok
}

// ✅ Use RWMutex when reads >> writes
// ✅ Declare mutex immediately above the field(s) it protects
// ✅ Never hold a mutex while calling an external function (deadlock risk)
// ❌ Never copy a mutex — use pointer receiver if struct contains one
```

---

## 12. Configuration & Secrets Management

### 12.1 Configuration

```go
// ✅ Strongly typed configuration struct
type Config struct {
    Server   ServerConfig   `yaml:"server"`
    Database DatabaseConfig `yaml:"database"`
    Redis    RedisConfig    `yaml:"redis"`
    Auth     AuthConfig     `yaml:"auth"`
}

type ServerConfig struct {
    Host            string        `yaml:"host" env:"SERVER_HOST" default:"0.0.0.0"`
    Port            int           `yaml:"port" env:"SERVER_PORT" default:"8080"`
    ReadTimeout     time.Duration `yaml:"read_timeout" default:"5s"`
    WriteTimeout    time.Duration `yaml:"write_timeout" default:"10s"`
    ShutdownTimeout time.Duration `yaml:"shutdown_timeout" default:"30s"`
}

// ✅ Loading priority: env vars > config file > defaults
// ✅ Validate configuration at startup — fail fast if invalid
func Load() (*Config, error) {
    cfg := &Config{}
    // load from file, overlay env vars, apply defaults
    if err := validate(cfg); err != nil {
        return nil, fmt.Errorf("invalid config: %w", err)
    }
    return cfg, nil
}
```

### 12.2 Secrets Rules

* **NEVER commit secrets.** Use `.gitignore` for `.env` files.
* **Use a vault** (HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager) in production.
* **Rotate secrets regularly.** Design for rotation without downtime.
* **Different secrets per environment.** Dev/staging/prod must have separate credentials.
* **Audit secret access.** Log who accessed what secret and when.

---

## 13. CI/CD & Deployment

### 13.1 CI Pipeline (Must-Have Steps)

```yaml
# Every PR must pass ALL of these:
1. go vet ./...                      # Static analysis
2. golangci-lint run                 # Comprehensive linting
3. go test -race -count=1 ./...     # Unit tests with race detector
4. go test -tags=integration ./...  # Integration tests
5. govulncheck ./...                # Vulnerability scan
6. go build -o /dev/null ./...      # Verify it compiles
7. migration lint                    # Schema migration safety check
```

### 13.2 Deployment Rules

* **Zero-downtime deployments.** Rolling updates with health checks.
* **Database migrations run BEFORE app deployment.** Always backward compatible.
* **Feature flags** for risky changes. Deploy dark, enable gradually.
* **Canary deployments** for major changes. Route 5% traffic first, monitor, then roll out.
* **Rollback plan for every deployment.** If you can't roll back in 5 minutes, don't deploy.
* **Never deploy on Fridays** (or whatever your low-coverage day is).

### 13.3 Docker Best Practices

```dockerfile
# ✅ Multi-stage build
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download                 # Cache dependencies
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o /app/server ./cmd/api-server

FROM alpine:3.19
RUN apk --no-cache add ca-certificates tzdata
RUN adduser -D -g '' appuser
USER appuser
COPY --from=builder /app/server /server
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:8080/health || exit 1
ENTRYPOINT ["/server"]
```

---

## 14. Dependency Management

* **Minimal dependencies.** Every import is a liability. Prefer stdlib.
* **Vet every new dependency:**
  * Is it actively maintained?
  * How many transitive deps does it pull in?
  * What's the license?
  * Does it have known vulnerabilities?
* **Pin versions.** `go.sum` ensures reproducible builds.
* **Update dependencies monthly.** Automate with Dependabot/Renovate.
* **Prefer well-known libraries:** `sqlx`, `chi`/`echo`, `zerolog`/`slog`, `testify`, `validator`, `otel`.

---

## 15. Documentation

### 15.1 Required Documentation

1. **README.md** — How to run locally, architecture overview, key decisions.
2. **API docs** — OpenAPI spec, auto-generated and always current.
3. **ADRs** (Architecture Decision Records) — Why we chose X over Y.
4. **Runbook** — How to debug common production issues.
5. **Onboarding guide** — New developer can ship code in < 1 day.

### 15.2 Code Documentation

```go
// ✅ Package-level doc comment explaining purpose
// Package ticket provides the core business logic for ticket management
// including creation, assignment, escalation, and lifecycle transitions.
package ticket

// ✅ Exported function/type docs explain WHAT and WHY, not HOW
// CreateTicket validates the input, assigns default values, and persists
// a new ticket. It returns ErrValidation if required fields are missing
// or ErrConflict if a ticket with the same external ID already exists.
func (s *Service) CreateTicket(ctx context.Context, input CreateInput) (*Ticket, error)

// ❌ Don't document the obvious
// GetByID gets a ticket by ID   ← useless, adds noise
```

---

## 16. Code Review Standards

### 16.1 PR Requirements

* **Small PRs.** < 400 lines of logic changes. Split larger changes.
* **One concern per PR.** Don't mix refactoring with feature work.
* **Descriptive PR title and body.** What, why, how to test.
* **All CI checks green** before review.
* **At least 1 approval** from a code owner.

### 16.2 Review Checklist

```
□ Does it solve the stated problem?
□ Are error cases handled?
□ Are there tests for happy path AND error paths?
□ Is there any N+1 query problem?
□ Are database queries indexed?
□ Are there any goroutine leaks?
□ Is context propagated correctly?
□ Are there any security concerns? (SQL injection, XSS, auth bypass)
□ Is logging appropriate? (not too much, not too little, no PII)
□ Would I understand this code in 6 months?
□ Are public APIs backward compatible?
```

---

## Quick Reference: The Non-Negotiables

| Rule                              | Why                                          |
| --------------------------------- | -------------------------------------------- |
| Every error is handled            | Silent failures are production outages       |
| Every query uses an index         | One full table scan kills your database      |
| Every external call has a timeout | One slow dependency takes down your service  |
| Every goroutine has a lifecycle   | Leaked goroutines are memory leaks           |
| Every secret is in a vault        | One leaked credential is a breach            |
| Every migration is reversible     | You will need to rollback                    |
| Every deploy is zero-downtime     | Users don't care about your release schedule |
| Every service is stateless        | Horizontal scaling requires it               |
| Every API change is versioned     | Breaking clients breaks trust                |
| Every log line has a trace ID     | You will need to debug in production         |

---

> **"Make it work. Make it right. Make it fast."** — Kent Beck
>
> But in production systems: **Make it observable. Make it resilient. Make it secure.**

---

*Last updated: 2025 | Version: 1.0*
*Based on practices from Google SRE, Uber Engineering, Meta Infrastructure, Stripe Engineering, and Cloudflare.*
