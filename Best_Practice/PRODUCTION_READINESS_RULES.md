# 🔧 PRODUCTION_READINESS_RULES.md — Middleware, Operations & Go Patterns

> A service isn't production-ready when it works. It's ready when it fails gracefully.

---

## 1. HTTP Middleware Stack (Order Matters!)

```go
// ✅ Middleware applied in this exact order (outermost → innermost)
func SetupRouter(svc *Service, logger *slog.Logger) http.Handler {
    r := chi.NewRouter()  // or your framework of choice
  
    // 1. Recovery (catch panics — outermost so it catches everything)
    r.Use(RecoveryMiddleware(logger))
  
    // 2. Request ID (assign unique ID for tracing)
    r.Use(RequestIDMiddleware)
  
    // 3. Structured Logging (log every request/response)
    r.Use(LoggingMiddleware(logger))
  
    // 4. Metrics (record latency, status codes)
    r.Use(MetricsMiddleware)
  
    // 5. CORS (before auth — preflight requests have no auth)
    r.Use(CORSMiddleware)
  
    // 6. Rate Limiting (before auth to protect auth endpoint)
    r.Use(RateLimitMiddleware)
  
    // 7. Authentication (validate JWT, extract claims)
    r.Use(AuthMiddleware)
  
    // 8. Tenant Context (extract and set tenant_id from claims)
    r.Use(TenantMiddleware)
  
    // 9. Request Timeout (per-request deadline)
    r.Use(TimeoutMiddleware(30 * time.Second))
  
    // Routes
    r.Route("/api/v1", func(r chi.Router) {
        r.Route("/tickets", func(r chi.Router) {
            r.Get("/", svc.ListTickets)
            r.Post("/", svc.CreateTicket)
            r.Route("/{ticketID}", func(r chi.Router) {
                r.Get("/", svc.GetTicket)
                r.Put("/", svc.UpdateTicket)
                r.Delete("/", svc.DeleteTicket)
            })
        })
    })
  
    return r
}
```

### 1.1 Essential Middleware Implementations

```go
// Recovery — never let a panic crash the server
func RecoveryMiddleware(logger *slog.Logger) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            defer func() {
                if err := recover(); err != nil {
                    stack := debug.Stack()
                    logger.Error("panic recovered",
                        "error", err,
                        "stack", string(stack),
                        "path", r.URL.Path,
                        "request_id", GetRequestID(r.Context()),
                    )
                    http.Error(w, `{"error":{"code":"internal_error","message":"internal server error"}}`, 
                        http.StatusInternalServerError)
                }
            }()
            next.ServeHTTP(w, r)
        })
    }
}

// Request ID — traceable request identification
func RequestIDMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        id := r.Header.Get("X-Request-ID")
        if id == "" {
            id = uuid.NewString()
        }
        ctx := context.WithValue(r.Context(), requestIDKey, id)
        w.Header().Set("X-Request-ID", id)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// Logging — structured request/response logging
func LoggingMiddleware(logger *slog.Logger) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            start := time.Now()
          
            // Wrap response writer to capture status code
            ww := &responseWriter{ResponseWriter: w, status: http.StatusOK}
          
            next.ServeHTTP(ww, r)
          
            duration := time.Since(start)
          
            logger.Info("http request",
                "method", r.Method,
                "path", r.URL.Path,
                "status", ww.status,
                "duration_ms", duration.Milliseconds(),
                "bytes", ww.bytesWritten,
                "request_id", GetRequestID(r.Context()),
                "tenant_id", GetTenantID(r.Context()),
                "user_agent", r.UserAgent(),
                "remote_addr", r.RemoteAddr,
            )
        })
    }
}

// Timeout — prevent requests from running forever
func TimeoutMiddleware(timeout time.Duration) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            ctx, cancel := context.WithTimeout(r.Context(), timeout)
            defer cancel()
          
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}

// Tenant isolation — extract tenant from JWT, make it available everywhere
func TenantMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        claims := GetClaims(r.Context())
        if claims == nil || claims.TenantID == "" {
            respondError(w, http.StatusForbidden, "tenant context required")
            return
        }
        ctx := context.WithValue(r.Context(), tenantIDKey, claims.TenantID)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

---

## 2. Handler Patterns

### 2.1 Standard Handler Structure

```go
// ✅ Every handler follows this exact pattern
func (h *Handler) CreateTicket(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
  
    // 1. Parse & Decode
    var req CreateTicketRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        h.respondError(w, http.StatusBadRequest, "INVALID_JSON", "malformed request body")
        return
    }
  
    // 2. Validate
    if err := h.validator.Struct(req); err != nil {
        h.respondValidationError(w, err)
        return
    }
  
    // 3. Extract context (tenant, user from middleware)
    tenantID := middleware.GetTenantID(ctx)
    userID := middleware.GetUserID(ctx)
  
    // 4. Call service (business logic)
    ticket, err := h.service.CreateTicket(ctx, tenantID, userID, req.toDomain())
    if err != nil {
        h.handleServiceError(w, err)
        return
    }
  
    // 5. Respond
    h.respondJSON(w, http.StatusCreated, toResponse(ticket))
}

// ✅ Standard response helpers
func (h *Handler) respondJSON(w http.ResponseWriter, status int, data interface{}) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    if err := json.NewEncoder(w).Encode(data); err != nil {
        h.logger.Error("failed to encode response", "error", err)
    }
}

func (h *Handler) respondError(w http.ResponseWriter, status int, code, message string) {
    h.respondJSON(w, status, ErrorResponse{
        Error: ErrorDetail{
            Code:    code,
            Message: message,
            TraceID: middleware.GetRequestID(w),
        },
    })
}

func (h *Handler) handleServiceError(w http.ResponseWriter, err error) {
    switch {
    case errors.Is(err, domain.ErrNotFound):
        h.respondError(w, 404, "NOT_FOUND", "resource not found")
    case errors.Is(err, domain.ErrConflict):
        h.respondError(w, 409, "CONFLICT", "resource already exists or was modified")
    case errors.Is(err, domain.ErrValidation):
        var ve *domain.ValidationErrors
        if errors.As(err, &ve) {
            h.respondJSON(w, 422, ErrorResponse{
                Error: ErrorDetail{Code: "VALIDATION_ERROR", Details: ve.Errors},
            })
            return
        }
        h.respondError(w, 422, "VALIDATION_ERROR", err.Error())
    case errors.Is(err, domain.ErrForbidden):
        h.respondError(w, 403, "FORBIDDEN", "insufficient permissions")
    default:
        // Log internal error but don't expose details
        h.logger.Error("unhandled service error", "error", err)
        h.respondError(w, 500, "INTERNAL_ERROR", "an unexpected error occurred")
    }
}
```

### 2.2 Request/Response Mapping Rules

```go
// ✅ NEVER use domain types as API request/response
// Always have separate DTOs for API layer

// API DTO (handler layer)
type CreateTicketRequest struct {
    Title       string `json:"title" validate:"required,max=500"`
    Description string `json:"description" validate:"max=10000"`
    Priority    string `json:"priority" validate:"oneof=low medium high"`
}

// Mapping function (handler layer)
func (r *CreateTicketRequest) toDomain() domain.CreateTicketInput {
    return domain.CreateTicketInput{
        Title:       strings.TrimSpace(r.Title),
        Description: strings.TrimSpace(r.Description),
        Priority:    domain.Priority(r.Priority),
    }
}

// Domain type (domain layer — no json tags!)
type CreateTicketInput struct {
    Title       string
    Description string
    Priority    Priority
}

// Response mapping
func toTicketResponse(t *domain.Ticket) TicketResponse {
    return TicketResponse{
        ID:        t.ID,
        Title:     t.Title,
        Status:    string(t.Status),
        CreatedAt: t.CreatedAt.Format(time.RFC3339),
    }
}
```

---

## 3. Service Layer Patterns

### 3.1 Service Structure

```go
// ✅ Service struct with injected dependencies
type TicketService struct {
    repo       TicketRepository    // interface, not concrete
    cache      Cache               // interface
    events     EventPublisher      // interface
    logger     *slog.Logger
    clock      func() time.Time   // injectable clock for testing
}

func NewTicketService(
    repo TicketRepository,
    cache Cache,
    events EventPublisher,
    logger *slog.Logger,
) *TicketService {
    return &TicketService{
        repo:   repo,
        cache:  cache,
        events: events,
        logger: logger,
        clock:  time.Now,
    }
}

// ✅ Service methods handle:
// 1. Business validation (beyond input format validation)
// 2. Authorization checks
// 3. Business logic / state transitions
// 4. Orchestrating repository calls
// 5. Publishing domain events

func (s *TicketService) Resolve(ctx context.Context, tenantID, ticketID, userID string) (*domain.Ticket, error) {
    // 1. Fetch current state
    ticket, err := s.repo.Get(ctx, tenantID, ticketID)
    if err != nil {
        return nil, fmt.Errorf("get ticket: %w", err)
    }
  
    // 2. Business rule validation
    if !ticket.CanResolve() {
        return nil, fmt.Errorf("ticket in state %s: %w", ticket.Status, domain.ErrValidation)
    }
  
    // 3. Authorization
    if ticket.AssignedTo != userID && !isAdmin(ctx) {
        return nil, domain.ErrForbidden
    }
  
    // 4. Apply state change
    ticket.Resolve(userID, s.clock())
  
    // 5. Persist (with optimistic locking)
    if err := s.repo.Update(ctx, ticket); err != nil {
        return nil, fmt.Errorf("update ticket: %w", err)
    }
  
    // 6. Invalidate cache
    s.cache.Delete(ctx, fmt.Sprintf("ticket:%s:%s", tenantID, ticketID))
  
    // 7. Publish event (async — don't fail if event publish fails)
    s.events.Publish(ctx, domain.TicketResolvedEvent{
        TicketID:   ticketID,
        TenantID:   tenantID,
        ResolvedBy: userID,
        ResolvedAt: ticket.ResolvedAt,
    })
  
    return ticket, nil
}
```

---

## 4. Dependency Injection (Wire It Simply)

```go
// ✅ Manual DI in main.go — no framework needed for most Go projects
func main() {
    // Load config
    cfg, err := config.Load()
    if err != nil {
        log.Fatal("failed to load config", "error", err)
    }
  
    // Initialize logger
    logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
  
    // Initialize infrastructure
    db, err := platform.NewPostgres(cfg.Database)
    handleFatal(err, "postgres connection")
    defer db.Close()
  
    cache, err := platform.NewRedis(cfg.Redis)
    handleFatal(err, "redis connection")
    defer cache.Close()
  
    // Initialize repositories
    ticketRepo := postgres.NewTicketRepository(db)
    userRepo := postgres.NewUserRepository(db)
  
    // Initialize services (inject deps)
    ticketSvc := service.NewTicketService(ticketRepo, cache, logger)
    userSvc := service.NewUserService(userRepo, cache, logger)
  
    // Initialize handlers (inject services)
    ticketHandler := handler.NewTicketHandler(ticketSvc, logger)
    userHandler := handler.NewUserHandler(userSvc, logger)
  
    // Setup router
    router := handler.SetupRouter(ticketHandler, userHandler, logger)
  
    // Start server with graceful shutdown
    startServer(cfg.Server, router, logger)
}

// ✅ For larger projects, use google/wire (compile-time DI)
// ❌ Avoid runtime DI containers (uber/dig, facebook/inject)
//    — they hide dependencies and make debugging harder
```

---

## 5. Production Readiness Checklist

### Before going to production, verify ALL of these:

```
## Infrastructure
□ Health check endpoints (/health/live, /health/ready)
□ Graceful shutdown (drain connections, finish in-flight requests)
□ Configured resource limits (CPU, memory) in K8s
□ Horizontal Pod Autoscaler configured
□ Pod Disruption Budget set (minAvailable)
□ Anti-affinity rules (pods spread across nodes)

## Observability
□ Structured JSON logging with request_id, tenant_id
□ Request latency histogram (p50, p95, p99)
□ Error rate counter (by endpoint, by status code)
□ Dependency health metrics (DB latency, cache hit rate)
□ Business metrics (entities created, events processed)
□ Distributed tracing enabled (OpenTelemetry)
□ Dashboard in Grafana/Datadog for golden signals
□ Alerts configured for: error rate > 1%, p99 > 2s, 5xx spike

## Security
□ No secrets in code or config files
□ HTTPS/TLS only
□ JWT validation on every authenticated endpoint
□ Tenant isolation verified (no cross-tenant data access)
□ Input validation on every endpoint
□ SQL injection prevention (parameterized queries)
□ Rate limiting enabled
□ CORS configured (not wildcard)
□ Security headers set (HSTS, X-Content-Type-Options, etc.)
□ Dependency vulnerability scan passing

## Data
□ Database backups configured and tested
□ Point-in-time recovery tested
□ Migrations tested (up AND down)
□ Connection pool sized correctly
□ Slow query logging enabled
□ Index coverage for all query patterns

## Reliability
□ Circuit breakers on all external dependencies
□ Timeouts configured on all outgoing calls
□ Retry logic with exponential backoff
□ Dead letter queue for failed async processing
□ Idempotency keys for mutating operations
□ Graceful degradation plan (what happens when Redis is down?)

## Deployment
□ CI pipeline green (lint, test, security scan)
□ Rollback procedure documented and tested
□ Feature flags for risky changes
□ Canary deployment configured
□ Database migration runs before app deployment
□ Zero-downtime deployment verified

## Documentation
□ API documentation (OpenAPI spec)
□ Architecture diagram
□ Runbook for common incidents
□ On-call escalation path defined
```

---

## 6. Operational Patterns

### 6.1 Structured Error Codes

```go
// ✅ Machine-readable error codes for API consumers
const (
    // Auth errors (1xxx)
    ErrCodeInvalidToken    = "AUTH_1001"
    ErrCodeTokenExpired    = "AUTH_1002"
    ErrCodeInsufficientPerm = "AUTH_1003"
  
    // Validation errors (2xxx)
    ErrCodeRequiredField   = "VAL_2001"
    ErrCodeInvalidFormat   = "VAL_2002"
    ErrCodeOutOfRange      = "VAL_2003"
  
    // Business logic errors (3xxx)
    ErrCodeInvalidTransition = "BIZ_3001"
    ErrCodeQuotaExceeded     = "BIZ_3002"
    ErrCodeDuplicateEntry    = "BIZ_3003"
  
    // System errors (5xxx)
    ErrCodeInternal        = "SYS_5001"
    ErrCodeServiceUnavail  = "SYS_5002"
    ErrCodeTimeout         = "SYS_5003"
)
```

### 6.2 Audit Logging

```go
// ✅ Audit log for every state-changing operation
type AuditEntry struct {
    ID         string          `json:"id"`
    TenantID   string          `json:"tenant_id"`
    ActorID    string          `json:"actor_id"`
    ActorType  string          `json:"actor_type"`  // "user", "system", "api_key"
    Action     string          `json:"action"`      // "ticket.created", "user.deleted"
    Resource   string          `json:"resource"`    // "ticket"
    ResourceID string          `json:"resource_id"`
    Changes    json.RawMessage `json:"changes"`     // diff of what changed
    IPAddress  string          `json:"ip_address"`
    UserAgent  string          `json:"user_agent"`
    Timestamp  time.Time       `json:"timestamp"`
}

// ✅ Write audit logs asynchronously (don't slow down the request)
func (s *Service) auditLog(ctx context.Context, entry AuditEntry) {
    entry.Timestamp = time.Now()
    entry.IPAddress = middleware.GetClientIP(ctx)
    entry.UserAgent = middleware.GetUserAgent(ctx)
  
    // Fire and forget — audit failure shouldn't fail the request
    go func() {
        if err := s.auditRepo.Insert(context.Background(), entry); err != nil {
            s.logger.Error("failed to write audit log", "error", err, "entry", entry)
        }
    }()
}
```

### 6.3 Tenant Quota Management

```go
// ✅ Enforce limits per tenant to prevent noisy neighbor
type TenantQuota struct {
    MaxTickets       int
    MaxUsers         int
    MaxAPICallsPerMin int
    MaxStorageGB     int
}

func (s *Service) checkQuota(ctx context.Context, tenantID string, resource string) error {
    quota, err := s.quotaRepo.Get(ctx, tenantID)
    if err != nil {
        return fmt.Errorf("get quota: %w", err)
    }
  
    current, err := s.usageRepo.GetCurrent(ctx, tenantID, resource)
    if err != nil {
        return fmt.Errorf("get usage: %w", err)
    }
  
    limit := quota.GetLimit(resource)
    if current >= limit {
        return fmt.Errorf("quota exceeded for %s (current: %d, limit: %d): %w",
            resource, current, limit, domain.ErrQuotaExceeded)
    }
  
    return nil
}
```

---

## 7. Go Anti-Patterns to Avoid

```go
// ❌ Anti-Pattern 1: God struct
type App struct {
    db     *sql.DB
    cache  *redis.Client
    logger *slog.Logger
    // ... 50 more fields
    // This gets passed everywhere
}

// ✅ Instead: inject only what each service needs

// ❌ Anti-Pattern 2: Init functions with side effects
func init() {
    db, _ = sql.Open("postgres", os.Getenv("DB_URL"))  // error ignored, global state
}

// ✅ Instead: explicit initialization in main()

// ❌ Anti-Pattern 3: Interface pollution
type UserService interface {
    Get(ctx context.Context, id string) (*User, error)
    Create(ctx context.Context, u *User) error
    Update(ctx context.Context, u *User) error
    Delete(ctx context.Context, id string) error
    List(ctx context.Context, f Filter) ([]User, error)
    GetByEmail(ctx context.Context, email string) (*User, error)
    GetByPhone(ctx context.Context, phone string) (*User, error)
    Activate(ctx context.Context, id string) error
    Deactivate(ctx context.Context, id string) error
    ResetPassword(ctx context.Context, id string) error
    // 15 more methods...
}

// ✅ Instead: small, focused interfaces at the consumer

// ❌ Anti-Pattern 4: Naked goroutines
go processItem(item)  // No error handling, no lifecycle, no recovery

// ✅ Instead: use errgroup, worker pools, or managed goroutines

// ❌ Anti-Pattern 5: Using string for everything
type Ticket struct {
    Status   string  // "open", "closed", or was it "Open"?
    Priority string  // "1", "high", or "H"?
}

// ✅ Instead: type-safe enums
type Status string
const (
    StatusOpen     Status = "open"
    StatusClosed   Status = "closed"
    StatusResolved Status = "resolved"
)

func (s Status) IsValid() bool {
    switch s {
    case StatusOpen, StatusClosed, StatusResolved:
        return true
    }
    return false
}

// ❌ Anti-Pattern 6: Returning errors AND logging them
func (s *Service) DoThing(ctx context.Context) error {
    result, err := s.repo.Get(ctx, id)
    if err != nil {
        s.logger.Error("failed to get thing", "error", err)  // logged here
        return fmt.Errorf("get thing: %w", err)                // AND returned
    }
    // The caller will ALSO log it → duplicate logs
}

// ✅ Instead: return errors up, log at the boundary (handler)
```

---

## 8. Makefile (Developer Experience)

```makefile
.PHONY: help dev test lint build migrate

help: ## Show this help
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-20s\033[0m %s\n", $$1, $$2}'

dev: ## Start local development
	docker compose up -d postgres redis
	air  # hot reload (github.com/cosmtrek/air)

test: ## Run unit tests
	go test -race -count=1 -coverprofile=coverage.out ./...
	go tool cover -func=coverage.out | tail -1

test-integration: ## Run integration tests
	go test -race -tags=integration -count=1 ./...

lint: ## Run linters
	golangci-lint run ./...
	govulncheck ./...

build: ## Build binary
	CGO_ENABLED=0 go build -ldflags="-w -s -X main.version=$(VERSION)" -o bin/server ./cmd/api-server

migrate-up: ## Run database migrations
	migrate -path migrations -database "$(DATABASE_URL)" up

migrate-down: ## Rollback last migration
	migrate -path migrations -database "$(DATABASE_URL)" down 1

migrate-create: ## Create new migration (usage: make migrate-create name=add_users)
	migrate create -ext sql -dir migrations -seq $(name)

gen: ## Generate code (mocks, proto, openapi)
	go generate ./...
	mockery --all --output internal/mocks

docker-build: ## Build Docker image
	docker build -t myapp:$(VERSION) .

ci: lint test build ## Run full CI pipeline locally
```

---

> **"Boring technology is good technology."**
>
> Use Postgres. Use Redis. Use Go's stdlib. Use proven patterns.
> Save your innovation budget for the product, not the infrastructure.
>
