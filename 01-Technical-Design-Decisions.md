# HR-Suite — Technical Design Decisions (Decide Once, Follow Everywhere)

**Version:** 1.1
**Date:** March 2026
**Status:** Approved
**Changelog:** v1.1 — Auth updated to Email OTP, dynamic permission-based RBAC, new routes/modules for RBAC + HR Review, updated JWT claims and config
**Purpose:** One-time foundational decisions. No re-debating. Every future PR follows these patterns.

---

## 1. Project Structure (Final)

Following GO_PROD.md §1.1 — domain-driven grouping since we have distinct bounded contexts.

```
HR-Suite-Backend/
├── cmd/
│   └── api-server/
│       └── main.go                        # Thin: config → deps → wire → start → shutdown
│
├── internal/
│   ├── domain/                            # Pure business types — ZERO external imports
│   │   ├── employee.go                    # Employee entity, value objects
│   │   ├── cycle.go                       # Cycle entity, state machine
│   │   ├── feedback.go                    # Form, response, score entities
│   │   ├── master.go                      # Role, Group, Department (hierarchical), Location, Designation, ReviewerType
│   │   └── errors.go                      # Domain error sentinels (ErrNotFound, ErrConflict, etc.)
│   │
│   ├── user/                              # User Management bounded context
│   │   ├── handler.go                     # HTTP handlers (transport layer)
│   │   ├── service.go                     # Business logic
│   │   ├── repository.go                  # Interface definition (consumed here)
│   │   └── dto.go                         # Request/Response DTOs (API-layer only)
│   │
│   ├── cycle/                             # Cycle Management bounded context
│   │   ├── handler.go
│   │   ├── service.go
│   │   ├── repository.go
│   │   └── dto.go
│   │
│   ├── feedback/                          # Post-Launch Journey bounded context
│   │   ├── handler.go
│   │   ├── service.go
│   │   ├── scoring.go                     # Score calculation engine (isolated, well-tested)
│   │   ├── repository.go
│   │   └── dto.go
│   │
│   ├── rbac/                              # RBAC bounded context (dynamic roles & permissions)
│   │   ├── handler.go                     # Role CRUD, permission assignment HTTP handlers
│   │   ├── service.go                     # Role/permission business logic
│   │   ├── repository.go                  # Interface definition
│   │   └── dto.go                         # Request/Response DTOs
│   │
│   ├── dashboard/                         # Dashboard & Analytics bounded context
│   │   ├── handler.go
│   │   ├── service.go
│   │   ├── repository.go
│   │   └── dto.go
│   │
│   ├── repository/                        # Repository implementations
│   │   └── postgres/                      # PostgreSQL implementations of all repo interfaces
│   │       ├── user_repo.go
│   │       ├── rbac_repo.go
│   │       ├── cycle_repo.go
│   │       ├── feedback_repo.go
│   │       ├── dashboard_repo.go
│   │       └── tx.go                      # Transaction helper (WithTx pattern)
│   │
│   ├── platform/                          # Cross-cutting infrastructure
│   │   ├── database/
│   │   │   ├── postgres.go                # Connection, pool config, health check
│   │   │   └── migrate.go                 # Migration runner
│   │   ├── auth/
│   │   │   ├── otp.go                     # OTP generation, validation, rate limiting (Phase 1)
│   │   │   ├── o365.go                    # O365 OAuth client (Phase 2)
│   │   │   ├── jwt.go                     # JWT creation, validation, claims
│   │   │   └── middleware.go              # Auth + permission-based RBAC middleware
│   │   ├── middleware/
│   │   │   ├── recovery.go                # Panic recovery
│   │   │   ├── requestid.go               # X-Request-ID
│   │   │   ├── logging.go                 # Structured request/response logging
│   │   │   ├── cors.go                    # CORS configuration
│   │   │   ├── timeout.go                 # Per-request timeout
│   │   │   └── ratelimit.go               # Rate limiting
│   │   ├── cache/
│   │   │   └── inmemory.go                # In-memory LRU cache for master data
│   │   ├── email/
│   │   │   └── smtp.go                    # Email sending (async via goroutine pool)
│   │   ├── response/
│   │   │   └── response.go               # Standard JSON response helpers
│   │   └── server/
│   │       └── server.go                  # HTTP server + graceful shutdown
│   │
│   └── config/
│       └── config.go                      # Strongly typed config from env vars
│
├── pkg/                                   # Genuinely reusable utilities
│   ├── pagination/
│   │   └── cursor.go                      # Cursor encode/decode, PageResult type
│   └── validator/
│       └── validator.go                   # go-playground/validator wrapper
│
├── migrations/                            # Sequential, numbered, immutable
│   ├── 000001_create_master_tables.up.sql
│   ├── 000001_create_master_tables.down.sql
│   └── ...
│
├── sqlc/
│   ├── sqlc.yaml                          # sqlc configuration
│   └── queries/                           # SQL query files
│       ├── master.sql
│       ├── employee.sql
│       ├── rbac.sql
│       ├── cycle.sql
│       ├── feedback.sql
│       └── dashboard.sql
│
├── api/
│   └── openapi/
│       └── v1.yaml                        # OpenAPI 3.0 spec (generated + maintained)
│
├── deployments/
│   ├── Dockerfile                         # Multi-stage build
│   └── docker-compose.yml                 # PostgreSQL for local dev
│
├── Makefile
├── .golangci.yml
├── go.mod
└── go.sum
```

### Key structural decisions:

| Decision | Rationale |
|----------|-----------|
| `internal/domain/` has ZERO imports | Core types never depend on infrastructure. Can test purely. |
| Repository interfaces defined in each module (user/repository.go) | Interfaces at consumer, not implementor (GO_PROD §2.2) |
| All Postgres implementations in `internal/repository/postgres/` | Single place for all DB code. Easy to find, easy to test. |
| Separate `dto.go` per module | API DTOs never leak into domain. Domain types have no json tags. |
| `pkg/` only for truly generic code | pagination, validator — nothing domain-specific |

---

## 2. Database Schema Conventions

**Every table follows these rules. No exceptions.**

### 2.1 Standard Columns (every table)

```sql
-- Template for EVERY table
CREATE TABLE table_name (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    -- ... domain columns ...
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by  UUID        NOT NULL REFERENCES employees(id),
    updated_by  UUID        REFERENCES employees(id)
);
```

### 2.2 Additional Columns (when applicable)

```sql
-- Tables with concurrent updates → optimistic locking
version     INTEGER     NOT NULL DEFAULT 1

-- Tables with soft delete
deleted_at  TIMESTAMPTZ          -- NULL = active

-- Tables with status
is_active   BOOLEAN     NOT NULL DEFAULT true
```

### 2.3 Column Type Rules

| Data Type | Use | Never Use |
|-----------|-----|-----------|
| `UUID` | All primary keys, all foreign keys | `SERIAL`, `BIGSERIAL` |
| `TEXT NOT NULL` with `CHECK` | All strings | `VARCHAR(n)`, `ENUM` |
| `TIMESTAMPTZ` | All timestamps | `TIMESTAMP` (without tz) |
| `BOOLEAN NOT NULL DEFAULT x` | All booleans | Nullable booleans |
| `SMALLINT` / `INTEGER` | Numeric values | `FLOAT` / `DOUBLE` for anything precise |
| `NUMERIC(p,s)` | Money, scores | `FLOAT` |
| `JSONB` | Flexible metadata | `JSON` |
| `TEXT[]` | Simple arrays | Separate tables for 1-3 values |
| `TEXT NOT NULL DEFAULT ''` | Optional text fields | Nullable text |
| `INTEGER NOT NULL DEFAULT 0` | Optional numeric fields | Nullable integers |

### 2.4 Naming Conventions

```
Tables:       snake_case, plural     → employees, review_cycles, feedback_forms
Columns:      snake_case             → employee_id, created_at, is_active
Indexes:      idx_{table}_{columns}  → idx_employees_email, idx_feedback_forms_cycle_reviewee
Constraints:  uq_{table}_{columns}  → uq_employees_email
              chk_{table}_{column}   → chk_employees_status
Foreign Keys: fk_{table}_{ref}      → fk_employees_department
Triggers:     trg_{table}_{action}  → trg_employees_updated_at
```

### 2.5 Auto-Updated Timestamps (DB trigger, not application code)

```sql
-- Create ONCE, reuse on every table
CREATE OR REPLACE FUNCTION fn_set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to each table
CREATE TRIGGER trg_employees_updated_at
    BEFORE UPDATE ON employees
    FOR EACH ROW EXECUTE FUNCTION fn_set_updated_at();
```

### 2.6 Optimistic Locking (DB trigger, consistent behavior)

```sql
-- For tables with version column, auto-increment on update
CREATE OR REPLACE FUNCTION fn_increment_version()
RETURNS TRIGGER AS $$
BEGIN
    NEW.version = OLD.version + 1;
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### 2.7 Soft Delete Pattern

```sql
-- Partial unique indexes for soft-deleted records
CREATE UNIQUE INDEX uq_employees_email_active
    ON employees(email)
    WHERE deleted_at IS NULL;

-- All queries MUST filter: WHERE deleted_at IS NULL
-- Consider creating views:
CREATE VIEW active_employees AS
    SELECT * FROM employees WHERE deleted_at IS NULL;
```

### 2.8 Index Strategy

```sql
-- Rule: Index ONLY for actual query patterns. Verify with EXPLAIN ANALYZE.

-- Always index:
-- 1. Foreign keys (Postgres doesn't auto-index these)
-- 2. Columns in WHERE clauses of frequent queries
-- 3. Columns in ORDER BY of frequent queries

-- Always use partial indexes to exclude soft-deleted rows:
CREATE INDEX idx_employees_department
    ON employees(department_id)
    WHERE deleted_at IS NULL;

-- Composite indexes: most selective column FIRST
CREATE INDEX idx_feedback_forms_cycle_reviewee
    ON feedback_forms(cycle_id, reviewee_id)
    WHERE deleted_at IS NULL;

-- NEVER index:
-- 1. Low-cardinality columns alone (boolean)
-- 2. Columns rarely used in WHERE/ORDER BY
-- 3. "Just in case" indexes (each index slows writes)
```

---

## 3. API Design Conventions

**Every endpoint follows these patterns. No exceptions.**

### 3.1 URL Structure

```
Base: /api/v1

Resources:
GET    /api/v1/{resource}              # List (with pagination, filters)
POST   /api/v1/{resource}              # Create
GET    /api/v1/{resource}/{id}         # Get single
PUT    /api/v1/{resource}/{id}         # Full update
DELETE /api/v1/{resource}/{id}         # Delete (soft)

Actions (non-CRUD operations):
POST   /api/v1/{resource}/{id}/{action}    # e.g., /employees/{id}/deactivate

Nested (max 2 levels):
GET    /api/v1/cycles/{id}/employees       # Employees in a cycle
GET    /api/v1/cycles/{id}/forms           # Forms in a cycle
```

### 3.2 Standard Success Responses

```json
// Single resource (GET /api/v1/employees/{id}, POST, PUT)
{
  "data": {
    "id": "uuid",
    "full_name": "John Doe",
    "email": "john@company.com",
    "created_at": "2026-03-01T10:00:00Z"
  }
}

// List (GET /api/v1/employees)
{
  "data": [
    { "id": "uuid", "full_name": "John Doe" },
    { "id": "uuid", "full_name": "Jane Smith" }
  ],
  "pagination": {
    "next_cursor": "base64-encoded-cursor-or-null",
    "has_more": true,
    "total": 245
  }
}

// Delete (DELETE /api/v1/employees/{id})
// HTTP 204 No Content, empty body
```

### 3.3 Standard Error Response

```json
// Every error follows this format
{
  "error": {
    "code": "VAL_2001",
    "message": "Validation failed",
    "details": {
      "email": "must be a valid email address",
      "full_name": "is required"
    },
    "trace_id": "req-abc123"
  }
}
```

### 3.4 Error Code System

```
AUTH_1001  Invalid or expired token
AUTH_1002  Insufficient permissions
AUTH_1003  Account deactivated
AUTH_1004  OTP expired
AUTH_1005  OTP invalid (wrong code)
AUTH_1006  OTP max attempts exceeded
AUTH_1007  OTP rate limit exceeded (too many requests)

VAL_2001   Required field missing
VAL_2002   Invalid format
VAL_2003   Value out of range
VAL_2004   Duplicate value (uniqueness violation)

BIZ_3001   Invalid state transition
BIZ_3002   Circular hierarchy detected
BIZ_3003   Cannot deactivate (has pending reviews)
BIZ_3004   Cannot delete last HR_ADMIN
BIZ_3005   Cycle already active
BIZ_3006   Form already submitted
BIZ_3007   Form filling deadline passed

SYS_5001   Internal server error
SYS_5002   Service temporarily unavailable
SYS_5003   Request timeout
```

### 3.5 Pagination — Cursor-Based (non-negotiable)

```
Request:
GET /api/v1/employees?limit=25&cursor=eyJjcmVhdGVkX2F0IjoiMjAyNi0wMS0xMCIsImlkIjoiYWJjIn0=

Query params:
  limit    — items per page (default: 25, max: 100)
  cursor   — opaque, base64-encoded cursor from previous response
  sort     — sort field (default: created_at)
  order    — asc/desc (default: desc)

Cursor encodes: { "created_at": "...", "id": "..." } — the last item's sort key + ID

Response pagination:
{
  "next_cursor": "base64...",   // null if no more pages
  "has_more": true,
  "total": 245                  // total count (optional, only when cheap to compute)
}
```

**Why not offset?** Per DATABASE_RULES.md: OFFSET scans and discards rows. At 1000 employees it's fine, but it's a bad habit. Cursor-based costs nothing extra.

### 3.6 Filtering Convention

```
Query params for filters:
GET /api/v1/employees?department_id=uuid&status=active&search=john

Rules:
- Filter params map to column names (snake_case)
- search param → ILIKE on name, email, employee_id
- Multiple values: comma-separated → department_id=uuid1,uuid2
- Status filter: active/inactive/all (default: active, which means deleted_at IS NULL)
```

### 3.7 HTTP Status Code Usage

```
200  Successful read or update
201  Successful creation (+ Location header with resource URL)
204  Successful delete (no body)
400  Malformed JSON, bad request syntax
401  Missing or invalid authentication token
403  Authenticated but not authorized for this action
404  Resource not found (or soft-deleted)
409  Conflict (duplicate email, version mismatch, concurrent modification)
422  Valid JSON but business rule violation (validation errors)
429  Rate limited (+ Retry-After header)
500  Unexpected internal error (log it, never expose details)
```

---

## 4. Caching Strategy

**I was wrong to say "no caching needed." Even at small scale, caching master data is both cheap and correct.**

### 4.1 What to Cache

| Data | Cache? | TTL | Why |
|------|--------|-----|-----|
| Master data (roles, groups, departments tree, locations, designations, reviewer_types, system_settings) | Yes — in-memory | 15 min | Queried on every page render. Departments cached as full tree. Cache invalidated on admin CRUD. |
| Employee list/details | No | — | Changes frequently, must be fresh |
| Active cycle config | Yes — in-memory | 5 min | Queried on every form render during active cycle, changes rarely |
| Rating scale options | Yes — in-memory | 15 min | Queried on every form render, changes never during active cycle |
| Question templates | Yes — in-memory | 15 min | Same as rating scales |
| Feedback form data | No | — | Must be fresh (drafts, submissions) |
| Calculated scores | No | — | Must be fresh (recalculated on form submission) |

### 4.2 Implementation — In-Memory Cache (Tier 1 Only)

```go
// No Redis. In-memory LRU cache is sufficient for our scale.
// Using sync.RWMutex + map with TTL, or a small library like github.com/hashicorp/golang-lru/v2

type Cache struct {
    mu    sync.RWMutex
    items map[string]cacheEntry
}

type cacheEntry struct {
    value     interface{}
    expiresAt time.Time
}
```

### 4.3 Cache Pattern — Cache-Aside (per GO_PROD §5.4)

```go
// Service layer (NEVER cache at repository layer)
func (s *Service) ListDepartments(ctx context.Context) ([]domain.Department, error) {
    // 1. Check cache
    if cached, ok := s.cache.Get("departments"); ok {
        return cached.([]domain.Department), nil
    }

    // 2. Cache miss → query DB
    deps, err := s.repo.ListDepartments(ctx)
    if err != nil {
        return nil, err
    }

    // 3. Populate cache
    s.cache.Set("departments", deps, 15*time.Minute)
    return deps, nil
}
```

### 4.4 Cache Invalidation

- **Short TTLs** (5-15 min) over manual invalidation
- **Invalidate on write**: when master data is seeded/changed via migration, restart the service (acceptable for data that changes < once/month)
- **No distributed cache** — single instance means no cache consistency issues

---

## 5. Validation Strategy (4 layers)

**Validation happens at 4 levels. Each catches different things.**

```
Layer 1: Frontend (Ant Design Form)
  → Immediate user feedback
  → Field-level: required, email format, min/max length
  → Not a security boundary (can be bypassed)

Layer 2: Handler (go-playground/validator struct tags)
  → HTTP request validation
  → Field format, required fields, enum values
  → First line of defense on backend

Layer 3: Service (business logic)
  → Business rules: circular hierarchy, last HR_ADMIN check
  → State transitions: can this cycle be launched?
  → Cross-entity validation: does this manager exist and is active?

Layer 4: Database (CHECK constraints, FK, UNIQUE)
  → Last line of defense — catches bugs in layers 1-3
  → Uniqueness, referential integrity, valid enum values
  → NEVER rely solely on this — it gives bad error messages
```

### 5.1 Validator Setup (Go)

```go
// Use go-playground/validator/v10
// Wrap it once, use everywhere
import "github.com/go-playground/validator/v10"

var validate = validator.New(validator.WithRequiredStructEnabled())

// Custom validators for domain rules:
validate.RegisterValidation("employee_id", validateEmployeeID)
validate.RegisterValidation("uuid", validateUUID)
```

### 5.2 DTO Validation Tags (Standard)

```go
type CreateEmployeeRequest struct {
    EmployeeID       string `json:"employee_id" validate:"required,min=1,max=20"`
    FullName         string `json:"full_name" validate:"required,min=1,max=200"`
    Email            string `json:"email" validate:"required,email,max=255"`
    DepartmentID     string `json:"department_id" validate:"required,uuid"`
    LocationID       string `json:"location_id" validate:"required,uuid"`
    DesignationID    string `json:"designation_id" validate:"required,uuid"`
    GroupID          string `json:"group_id" validate:"required,uuid"`
    RoleIDs          []string `json:"role_ids" validate:"required,min=1,dive,uuid"`
    ReportingManagerID *string `json:"reporting_manager_id" validate:"omitempty,uuid"`
    DateOfJoining    string `json:"date_of_joining" validate:"required,datetime=2006-01-02"`
}
```

---

## 6. Error Handling Pattern

### 6.1 Domain Errors (internal/domain/errors.go)

```go
package domain

import "errors"

// Sentinel errors — used with errors.Is()
var (
    ErrNotFound     = errors.New("not found")
    ErrConflict     = errors.New("conflict")
    ErrUnauthorized = errors.New("unauthorized")
    ErrForbidden    = errors.New("forbidden")
    ErrValidation   = errors.New("validation error")
)

// Rich validation error
type ValidationError struct {
    Field   string `json:"field"`
    Message string `json:"message"`
    Code    string `json:"code"`
}

type ValidationErrors struct {
    Errors []ValidationError
}

func (e *ValidationErrors) Error() string {
    return fmt.Sprintf("%d validation errors", len(e.Errors))
}

func (e *ValidationErrors) Unwrap() error {
    return ErrValidation
}
```

### 6.2 Error Flow

```
Repository:  return fmt.Errorf("get employee: %w", domain.ErrNotFound)
    ↓
Service:     return fmt.Errorf("get employee %s: %w", id, err)
    ↓
Handler:     maps domain error → HTTP status code + error response JSON
    ↓
Client:      receives structured error with code + message + trace_id
```

**Rules:**
- Repository and Service: RETURN errors, never log them
- Handler: LOG the error at the boundary, RETURN sanitized response
- Never log AND return (causes duplicate logs)

---

## 7. Authentication & Authorization Pattern

### 7.1 JWT Claims Structure

```json
{
  "sub": "employee-uuid",
  "email": "john@motadata.com",
  "name": "John Doe",
  "roles": ["HR_ADMIN", "EMPLOYEE"],
  "permissions": ["employees.create", "employees.read", "cycles.launch", "dashboard.view_org"],
  "group": "TM",
  "exp": 1709500800,
  "iat": 1709499900
}
```

### 7.2 Token Strategy

| Token | Lifetime | Storage | Purpose |
|-------|----------|---------|---------|
| Access Token (JWT) | 15 minutes | Frontend memory (not localStorage) | API authentication |
| Refresh Token | 7 days | httpOnly secure cookie | Silent refresh |

### 7.3 Auth Middleware Chain

```
Request
  → Recovery (catch panics)
  → Request ID (assign unique ID)
  → Logging (log every request/response)
  → CORS (before auth — preflight has no token)
  → Rate Limiting (before auth — protect auth endpoint)
  → Auth Middleware (validate JWT, extract claims, set context)
  → Timeout (per-request deadline: 30s default)
  → Handler
```

### 7.4 Permission-Based Access Control

```go
// RBAC checks granular permissions (not hardcoded role names)
func RequirePermission(permissions ...string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            claims := auth.GetClaims(r.Context())
            if !claims.HasAnyPermission(permissions...) {
                respondError(w, 403, "AUTH_1002", "insufficient permissions")
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}

// Usage in router:
r.With(RequirePermission("employees.create")).Post("/employees", handler.CreateEmployee)
r.With(RequirePermission("dashboard.view_org")).Get("/dashboard/org", handler.OrgDashboard)
r.With(RequirePermission("settings.manage_roles")).Post("/roles", handler.CreateRole)

// Group-based checks (for dashboard view selection) use claims.Group
func RequireGroup(groups ...string) func(http.Handler) http.Handler { ... }
```

### 7.5 Route → Permission Matrix

| Route Pattern | Required Permission | Notes |
|---------------|-------------------|-------|
| POST /employees | `employees.create` | Create new employee |
| PUT /employees/:id | `employees.update` | Edit employee |
| GET /employees | `employees.read` | List/filter employees |
| POST/PUT /cycles | `cycles.create` / `cycles.update` | Cycle creation/management |
| POST /cycles/:id/launch | `cycles.launch` | Launch cycle |
| GET /cycles/:id/review | `hr_review.view` | HR Review dashboard |
| POST /cycles/:id/review/adjustments | `hr_review.exclude_rating` / `hr_review.override_rating` | HR Review actions |
| GET/PUT /feedback/forms/* | (authenticated + assigned) | Access scoped to assigned forms |
| GET /roles | `settings.manage_roles` | Role management |
| POST/PUT/DELETE /roles | `settings.manage_roles` | CRUD roles |
| GET /dashboard (own) | `dashboard.view_own` | Own results |
| GET /dashboard (team) | `dashboard.view_team` | Team results |
| GET /dashboard (dept) | `dashboard.view_department` | Department results |
| GET /dashboard (org) | `dashboard.view_org` | Organization-wide |

---

## 8. Logging & Observability

### 8.1 Structured Logging (slog)

```go
// JSON output in production, text in development
// Every log line MUST include: request_id, employee_id (if authenticated)

logger.Info("employee created",
    "request_id", requestID,
    "employee_id", newEmp.ID,
    "created_by", claims.Sub,
    "method", "POST",
    "path", "/api/v1/employees",
)
```

### 8.2 What to Log

| Level | When | Example |
|-------|------|---------|
| INFO | Business events | Employee created, cycle launched, form submitted |
| WARN | Recoverable issues | Retry succeeded, deprecated endpoint called |
| ERROR | Failures requiring attention | DB connection failed, OTP send failure, SMTP error |
| DEBUG | Development only | Query parameters, request body (sanitized) |

### 8.3 What NEVER to Log

- Passwords, tokens, secrets
- Full email content
- Rating values or feedback content (privacy)
- JWT tokens (log claims.Sub instead)

### 8.4 Health Checks

```
GET /health/live   → Always 200 (process alive)
GET /health/ready  → 200 if DB reachable, 503 if not
```

### 8.5 Metrics (Phase 1 — basic, not Prometheus yet)

For Phase 1, we log request metrics via the logging middleware:
- Method, path, status code, duration_ms on every request
- This gives us everything we need to analyze performance from logs

When needed (Phase 2), we add Prometheus histograms and counters.

---

## 9. Rate Limiting

**Even single-tenant internal tools need rate limiting — to prevent accidental API abuse, runaway scripts, and brute-force on auth.**

### 9.1 Rate Limits

| Endpoint Category | Limit | Window |
|-------------------|-------|--------|
| Auth endpoints (/auth/*) | 10 requests | per minute per IP |
| Write endpoints (POST/PUT/DELETE) | 60 requests | per minute per user |
| Read endpoints (GET) | 200 requests | per minute per user |
| Bulk import | 5 requests | per minute per user |

### 9.2 Implementation

- In-memory token bucket (no Redis needed at this scale)
- Returns `429 Too Many Requests` with `Retry-After` header

---

## 10. Email Sending Pattern

### 10.1 Async via Goroutine Pool (not fire-and-forget)

```go
// Bounded goroutine pool with error logging
// Per GO_PROD §11.1: never naked goroutines

type EmailSender struct {
    smtp    SMTPClient
    logger  *slog.Logger
    sem     chan struct{}  // bounded concurrency (max 5 concurrent sends)
}

func (s *EmailSender) SendAsync(ctx context.Context, email Email) {
    s.sem <- struct{}{}
    go func() {
        defer func() { <-s.sem }()
        defer func() {
            if r := recover(); r != nil {
                s.logger.Error("email send panic", "error", r)
            }
        }()
        if err := s.smtp.Send(email); err != nil {
            s.logger.Error("email send failed",
                "to", email.To,
                "subject", email.Subject,
                "error", err,
            )
            // Failed email is logged, not retried in Phase 1
            // Phase 2: add to outbox table for retry
        }
    }()
}
```

### 10.2 Email Touchpoints (Phase 1)

| Event | Recipient | Template |
|-------|-----------|----------|
| Cycle launched | All cycle employees | "A new review cycle has started" |
| Form reminder | Employees with pending forms | "You have X pending reviews" |
| Deadline approaching (3 days) | Employees with pending forms | "Deadline in 3 days" |
| Cycle published | All cycle employees | "Your review results are available" |
| Form reopened (by admin) | The specific reviewer | "A form has been reopened for you" |

---

## 11. Frontend Technical Decisions

### 11.1 Project Structure (Feature-First)

```
HR-Suite-UI/
├── public/                           # Static assets (favicon, robots.txt)
├── src/
│   ├── app/                          # Route-level pages (Vite + React Router)
│   │   ├── login/
│   │   │   ├── LoginPage.tsx
│   │   │   └── OTPVerifyPage.tsx
│   │   ├── employees/
│   │   │   ├── EmployeeListPage.tsx
│   │   │   ├── EmployeeCreatePage.tsx
│   │   │   └── EmployeeDetailPage.tsx
│   │   ├── cycles/
│   │   │   ├── CycleListPage.tsx
│   │   │   ├── CycleCreatePage.tsx
│   │   │   └── CycleDetailPage.tsx
│   │   ├── feedback/
│   │   │   ├── FeedbackOverviewPage.tsx
│   │   │   ├── FormFillingPage.tsx
│   │   │   └── HRReviewPage.tsx
│   │   ├── settings/
│   │   │   ├── RoleListPage.tsx
│   │   │   └── RoleDetailPage.tsx
│   │   └── dashboard/
│   │       ├── DashboardPage.tsx
│   │       └── ReportPage.tsx
│   │
│   ├── features/                     # Feature modules (core business logic)
│   │   ├── employees/
│   │   │   ├── components/           # Feature-specific components
│   │   │   │   ├── EmployeeTable.tsx
│   │   │   │   ├── EmployeeForm.tsx
│   │   │   │   ├── BulkImportWizard.tsx
│   │   │   │   └── HierarchyTree.tsx
│   │   │   ├── hooks/               # Feature-specific hooks
│   │   │   │   ├── useEmployees.ts
│   │   │   │   └── useEmployeeMutations.ts
│   │   │   ├── api/                 # API layer (functions + query key factory)
│   │   │   │   └── employees.api.ts
│   │   │   ├── types/               # Feature-specific types
│   │   │   │   └── employee.types.ts
│   │   │   └── index.ts             # Barrel export (public API)
│   │   │
│   │   ├── cycles/
│   │   │   ├── components/
│   │   │   │   ├── CycleTable.tsx
│   │   │   │   ├── CycleWizard.tsx
│   │   │   │   ├── StepQuestionConfig.tsx
│   │   │   │   ├── StepMappingConfig.tsx
│   │   │   │   └── CycleStatusBadge.tsx
│   │   │   ├── hooks/
│   │   │   ├── api/
│   │   │   ├── types/
│   │   │   └── index.ts
│   │   │
│   │   ├── feedback/
│   │   │   ├── components/
│   │   │   │   ├── FeedbackFormRenderer.tsx
│   │   │   │   ├── RatingInput.tsx
│   │   │   │   ├── PendingWorkList.tsx
│   │   │   │   └── FormProgressBar.tsx
│   │   │   ├── hooks/
│   │   │   ├── api/
│   │   │   ├── types/
│   │   │   └── index.ts
│   │   │
│   │   ├── dashboard/
│   │   │   ├── components/
│   │   │   │   ├── ScoreCard.tsx
│   │   │   │   ├── CompetencyRadar.tsx
│   │   │   │   ├── TrendChart.tsx
│   │   │   │   └── TeamHeatmap.tsx
│   │   │   ├── hooks/
│   │   │   ├── api/
│   │   │   ├── types/
│   │   │   └── index.ts
│   │   │
│   │   ├── master-data/
│   │   │   ├── components/
│   │   │   │   ├── MasterDataTabs.tsx
│   │   │   │   └── MasterDataTable.tsx
│   │   │   ├── hooks/
│   │   │   ├── api/
│   │   │   ├── types/
│   │   │   └── index.ts
│   │   │
│   │   └── settings/                 # RBAC management (roles, permissions)
│   │       ├── components/
│   │       │   ├── RoleTable.tsx
│   │       │   ├── RoleForm.tsx
│   │       │   └── PermissionGrid.tsx
│   │       ├── hooks/
│   │       ├── api/
│   │       ├── types/
│   │       └── index.ts
│   │
│   ├── components/                   # Shared UI components (design system)
│   │   ├── ui/                       # Ant Design wrappers + custom primitives
│   │   │   └── index.ts              # Re-export configured antd components
│   │   ├── layout/                   # AppLayout, Sidebar, Header, PageLayout
│   │   │   ├── AppLayout.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Header.tsx
│   │   │   └── PageLayout.tsx
│   │   └── feedback/                 # ErrorBoundary, EmptyState, ConfirmDialog
│   │       ├── ErrorBoundary.tsx
│   │       ├── EmptyState.tsx
│   │       └── ConfirmDialog.tsx
│   │
│   ├── hooks/                        # Shared custom hooks
│   │   ├── useDebounce.ts
│   │   ├── useMediaQuery.ts
│   │   ├── useDisclosure.ts
│   │   ├── useUnsavedChanges.ts
│   │   ├── useKeyboardShortcut.ts
│   │   └── usePrevious.ts
│   │
│   ├── lib/                          # Core utilities & configurations
│   │   ├── api-client.ts             # Axios instance + interceptors
│   │   ├── auth.ts                   # Token management, refresh queue
│   │   ├── constants.ts              # App-wide constants
│   │   ├── env.ts                    # Zod-validated env vars
│   │   ├── query-client.ts           # TanStack Query client config
│   │   └── utils.ts                  # Pure utility functions
│   │
│   ├── stores/                       # Zustand stores (client state only)
│   │   ├── auth.store.ts             # Auth state, JWT, user info
│   │   └── ui.store.ts               # Sidebar, theme, preferences
│   │
│   ├── types/                        # Shared TypeScript types
│   │   ├── api.types.ts              # ApiResponse<T>, ApiError, PaginationMeta
│   │   ├── common.types.ts           # Shared domain types
│   │   └── env.d.ts                  # Vite env type declarations
│   │
│   ├── styles/                       # Global styles & Ant Design theme
│   │   └── global.css                # CSS resets, custom properties
│   │
│   ├── router.tsx                    # React Router config + route guards
│   └── main.tsx                      # App entry point
│
├── tests/                            # E2E tests (Playwright)
│   ├── auth.spec.ts
│   ├── employees.spec.ts
│   └── cycles.spec.ts
│
├── .eslintrc.cjs
├── .prettierrc
├── tsconfig.json
├── vite.config.ts
├── index.html
└── package.json
```

### Key structural rules:

| Rule | Rationale |
|------|-----------|
| Feature-first, not layer-first | Features are deletable without breaking others. Teams own features. |
| `features/` own their business logic | Each feature has components, hooks, API, types. Self-contained. |
| `components/` are shared, zero business logic | Reusable across any feature. Design-system level. |
| One component per file, named export | Consistent, searchable. No anonymous default exports. |
| Barrel exports at feature boundaries | `import { EmployeeTable } from '@/features/employees'` — no deep imports. |
| No circular dependencies between features | Features never import from each other directly. |
| `lib/` is for pure utilities | No React imports. No side effects. |
| Absolute imports always | `@/features/employees` not `../../../features/employees` |
| Co-locate tests with source, E2E in `/tests/` | Unit tests next to source, E2E tests separate. |

### 11.2 State Management

```
Where does this state live?

1. URL state       → Filters, pagination, sort, active tab     → useSearchParams()
2. Server state    → API data (employees, cycles, forms)       → TanStack Query
3. Form state      → User input in forms                       → Ant Design Form
4. Local UI state  → Open/closed, hover, expanded              → useState
5. Shared UI state → Sidebar, theme, auth                      → Zustand
6. Complex wizard  → Multi-step cycle creation                 → Zustand (transient store)

RULE: Most "state management" problems are server state → use TanStack Query.
RULE: Never store API data in Zustand. Never duplicate server state.
RULE: URL is state. Filters & pagination belong in the URL (shareable, bookmarkable).
```

| State Type | Solution | Why |
|-----------|----------|-----|
| Server state (API data) | TanStack Query v5 | Caching, dedup, background refresh, loading/error states for free |
| Client UI state (sidebar, theme) | Zustand (with devtools + persist) | Lightweight, selector-based re-renders, no provider boilerplate |
| Auth state (user, JWT) | Zustand (auth.store.ts) | Needs to be accessible outside React tree (interceptors) |
| Form state | Ant Design Form (built-in) | Integrated validation, field management, antd component compatibility |
| URL state (filters, pagination) | useSearchParams (React Router) | Shareable, bookmarkable, back-button works |

### 11.3 Zustand Stores

```typescript
// auth.store.ts — Auth state accessible from interceptors
import { create } from 'zustand';
import { devtools } from 'zustand/middleware';

type User = {
  id: string;
  email: string;
  fullName: string;
  roles: string[];
  permissions: string[];
  group: string;
};

type AuthState = {
  user: User | null;
  accessToken: string | null;
  setAuth: (user: User, token: string) => void;
  clearAuth: () => void;
};

export const useAuthStore = create<AuthState>()(
  devtools(
    (set) => ({
      user: null,
      accessToken: null,
      setAuth: (user, accessToken) => set({ user, accessToken }),
      clearAuth: () => set({ user: null, accessToken: null }),
    }),
    { name: 'auth-store' }
  )
);

// ui.store.ts — UI preferences (persisted to localStorage)
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

type UIState = {
  sidebarCollapsed: boolean;
  theme: 'light' | 'dark' | 'system';
  toggleSidebar: () => void;
  setTheme: (theme: UIState['theme']) => void;
};

export const useUIStore = create<UIState>()(
  devtools(
    persist(
      (set) => ({
        sidebarCollapsed: false,
        theme: 'light',
        toggleSidebar: () => set((s) => ({ sidebarCollapsed: !s.sidebarCollapsed })),
        setTheme: (theme) => set({ theme }),
      }),
      { name: 'ui-store' }
    ),
    { name: 'ui-store' }
  )
);

// ✅ Use selectors to prevent re-renders
const isCollapsed = useUIStore((s) => s.sidebarCollapsed);
// ❌ const { sidebarCollapsed } = useUIStore(); // causes re-renders on any store change
```

### 11.4 Ant Design Component Mapping

| UI Need | Ant Design Component | Notes |
|---------|---------------------|-------|
| Data tables | `<Table>` | `columns` config, server-side pagination via onChange |
| Forms | `<Form>` + `<Form.Item>` | `rules` prop for validation, `onFinish` for submit |
| Dropdowns | `<Select>` | `showSearch`, `mode="multiple"`, `options` from API |
| Wizard/Steps | `<Steps>` + custom step content | Cycle creation wizard (6 steps) |
| Layout | `<Layout>` + `<Layout.Sider>` + `<Layout.Content>` | Fixed sidebar, scrollable content |
| Modals | `<Modal>` | Confirmations (deactivate, archive, submit) |
| Toasts | `message.success()` / `message.error()` | Quick feedback for actions |
| Notifications | `notification.info()` | Persistent notifications with description |
| Upload | `<Upload>` | CSV bulk import with progress |
| Tree | `<Tree>` / `<TreeSelect>` | Org hierarchy, reporting manager picker |
| Tabs | `<Tabs>` | Dashboard sections, master data categories |
| Charts | `@ant-design/charts` | Dashboard analytics (bar, radar, line) |
| Date pickers | `<DatePicker>` / `<DatePicker.RangePicker>` | Date of joining, cycle dates |
| Tags | `<Tag>` | Role badges, status badges with color |
| Skeleton | `<Skeleton>` | Loading states matching content shape |
| Popconfirm | `<Popconfirm>` | Inline confirmations (quick delete, status change) |
| Descriptions | `<Descriptions>` | Employee detail view, cycle summary |
| Breadcrumb | `<Breadcrumb>` | Page navigation context |
| Spin | `<Spin>` | Button loading, section loading |
| Result | `<Result>` | 404/500 error pages, success confirmations |
| Empty | `<Empty>` | Empty table/list states |

### 11.5 Ant Design Theming (ConfigProvider)

```typescript
// Ant Design theme configuration — single source of truth
import { ConfigProvider, theme } from 'antd';

const HR_SUITE_THEME = {
  token: {
    // Brand colors
    colorPrimary: '#1677ff',
    colorSuccess: '#52c41a',
    colorWarning: '#faad14',
    colorError: '#ff4d4f',
    colorInfo: '#1677ff',

    // Typography
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, sans-serif",
    fontSize: 14,

    // Border & radius
    borderRadius: 6,
    wireframe: false,

    // Spacing (4px grid)
    marginXS: 8,
    marginSM: 12,
    margin: 16,
    marginMD: 20,
    marginLG: 24,
  },
  components: {
    Table: {
      headerBg: '#fafafa',
      rowHoverBg: '#f5f5f5',
    },
    Layout: {
      siderBg: '#001529',
      headerBg: '#ffffff',
    },
  },
};

// In App.tsx:
<ConfigProvider theme={HR_SUITE_THEME}>
  <App />
</ConfigProvider>
```

### 11.6 API Client & Auth Token Refresh Queue

```typescript
// lib/api-client.ts
import axios, { type AxiosError } from 'axios';
import { useAuthStore } from '@/stores/auth.store';
import { env } from '@/lib/env';

export const apiClient = axios.create({
  baseURL: env.VITE_API_URL,
  timeout: 30_000,
});

// Request: attach JWT + request ID
apiClient.interceptors.request.use((config) => {
  const token = useAuthStore.getState().accessToken;
  if (token) config.headers.Authorization = `Bearer ${token}`;
  config.headers['X-Request-ID'] = crypto.randomUUID();
  return config;
});

// Response: auto-refresh with queue (prevent multiple concurrent refreshes)
let isRefreshing = false;
let failedQueue: Array<{ resolve: (token: string) => void; reject: (err: unknown) => void }> = [];

apiClient.interceptors.response.use(
  (response) => response,
  async (error: AxiosError) => {
    const originalRequest = error.config;
    if (!originalRequest || error.response?.status !== 401 || (originalRequest as any)._retry) {
      return Promise.reject(error);
    }

    if (isRefreshing) {
      // Queue this request — it will retry when refresh completes
      return new Promise((resolve, reject) => {
        failedQueue.push({ resolve, reject });
      }).then((token) => {
        originalRequest.headers.Authorization = `Bearer ${token}`;
        return apiClient(originalRequest);
      });
    }

    (originalRequest as any)._retry = true;
    isRefreshing = true;

    try {
      const { data } = await axios.post(`${env.VITE_API_URL}/auth/refresh`, null, {
        withCredentials: true,  // sends httpOnly refresh cookie
      });
      const newToken = data.data.access_token;
      useAuthStore.getState().setAuth(data.data.user, newToken);
      failedQueue.forEach(({ resolve }) => resolve(newToken));
      failedQueue = [];
      originalRequest.headers.Authorization = `Bearer ${newToken}`;
      return apiClient(originalRequest);
    } catch (refreshError) {
      failedQueue.forEach(({ reject }) => reject(refreshError));
      failedQueue = [];
      useAuthStore.getState().clearAuth();
      window.location.href = '/login';
      return Promise.reject(refreshError);
    } finally {
      isRefreshing = false;
    }
  }
);
```

### 11.7 TanStack Query Conventions

```typescript
// lib/query-client.ts
import { QueryClient } from '@tanstack/react-query';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30_000,       // 30s default
      retry: 1,                // retry once on failure
      refetchOnWindowFocus: false,
    },
  },
});

// ========================
// Query Key Factory Pattern (per feature)
// ========================

// features/employees/api/employees.api.ts
export const employeeKeys = {
  all:     ['employees'] as const,
  lists:   () => [...employeeKeys.all, 'list'] as const,
  list:    (filters: EmployeeFilters) => [...employeeKeys.lists(), filters] as const,
  details: () => [...employeeKeys.all, 'detail'] as const,
  detail:  (id: string) => [...employeeKeys.details(), id] as const,
};

export const employeesApi = {
  list: (filters: EmployeeFilters) =>
    apiClient.get<ApiResponse<Employee[]>>('/employees', { params: filters }).then(r => r.data),
  get: (id: string) =>
    apiClient.get<ApiResponse<Employee>>(`/employees/${id}`).then(r => r.data),
  create: (data: CreateEmployeeInput) =>
    apiClient.post<ApiResponse<Employee>>('/employees', data).then(r => r.data),
  update: (id: string, data: UpdateEmployeeInput) =>
    apiClient.put<ApiResponse<Employee>>(`/employees/${id}`, data).then(r => r.data),
  deactivate: (id: string) =>
    apiClient.post(`/employees/${id}/deactivate`),
};

// ========================
// Custom Hooks (per feature)
// ========================

// features/employees/hooks/useEmployees.ts
export function useEmployees(filters: EmployeeFilters) {
  return useQuery({
    queryKey: employeeKeys.list(filters),
    queryFn: () => employeesApi.list(filters),
    staleTime: 30_000,
    placeholderData: keepPreviousData,  // smooth pagination transitions
  });
}

export function useEmployee(id: string) {
  return useQuery({
    queryKey: employeeKeys.detail(id),
    queryFn: () => employeesApi.get(id),
    enabled: !!id,
  });
}

// ========================
// Stale Time by Data Type
// ========================

const STALE_TIMES = {
  masterData:     15 * 60_000,   // 15 min (departments, roles, etc. — rarely changes)
  cycleConfig:     5 * 60_000,   // 5 min (active cycle config)
  ratingScales:   15 * 60_000,   // 15 min (never changes during active cycle)
  employeeList:       30_000,    // 30 sec (changes when HR adds/edits)
  employeeDetail:     30_000,    // 30 sec
  feedbackForms:           0,    // always fresh (drafts, submissions)
  dashboardScores:    60_000,    // 1 min (recalculated on submission)
};
```

### 11.8 Ant Design Form Conventions

```typescript
// ✅ Ant Design Form — our standard form pattern
import { Form, Input, Select, DatePicker, Button, message } from 'antd';

export function EmployeeForm({ employee, onSuccess }: EmployeeFormProps) {
  const [form] = Form.useForm<CreateEmployeeInput>();
  const { mutate: createEmployee, isPending } = useCreateEmployee();
  const { data: departments } = useMasterData('departments');

  const handleFinish = (values: CreateEmployeeInput) => {
    createEmployee(values, {
      onSuccess: () => {
        message.success('Employee created successfully');
        form.resetFields();
        onSuccess?.();
      },
      onError: (error) => {
        // If server returns field-level errors, set them on the form
        if (error.response?.data?.error?.details) {
          const fields = Object.entries(error.response.data.error.details).map(
            ([name, message]) => ({ name, errors: [message as string] })
          );
          form.setFields(fields);
        } else {
          message.error(error.response?.data?.error?.message || 'Failed to create employee');
        }
      },
    });
  };

  return (
    <Form
      form={form}
      layout="vertical"
      onFinish={handleFinish}
      initialValues={employee}
      scrollToFirstError
    >
      <Form.Item
        name="full_name"
        label="Full Name"
        rules={[
          { required: true, message: 'Full name is required' },
          { max: 200, message: 'Maximum 200 characters' },
        ]}
      >
        <Input placeholder="Enter full name" />
      </Form.Item>

      <Form.Item
        name="email"
        label="Email"
        rules={[
          { required: true, message: 'Email is required' },
          { type: 'email', message: 'Must be a valid email' },
        ]}
      >
        <Input placeholder="john@motadata.com" />
      </Form.Item>

      <Form.Item
        name="department_id"
        label="Department"
        rules={[{ required: true, message: 'Department is required' }]}
      >
        <Select
          showSearch
          placeholder="Select department"
          optionFilterProp="label"
          options={departments?.map(d => ({ value: d.id, label: d.name }))}
        />
      </Form.Item>

      <Form.Item>
        <Button type="primary" htmlType="submit" loading={isPending}>
          {employee ? 'Update Employee' : 'Create Employee'}
        </Button>
      </Form.Item>
    </Form>
  );
}

// Form validation rules:
// - Required, min/max, type (email, url) → antd Form.Item rules
// - Complex cross-field → Form.Item dependencies + validator function
// - Server-side validation errors → form.setFields() on API error
// - Zod is NOT used for form validation — only for API response validation
```

### 11.9 Zod — API Response Validation Only

```typescript
// types/api.types.ts — validate what the server sends us
import { z } from 'zod';

// API response wrapper
const apiResponseSchema = <T extends z.ZodType>(dataSchema: T) =>
  z.object({
    data: dataSchema,
    pagination: z.object({
      next_cursor: z.string().nullable(),
      has_more: z.boolean(),
      total: z.number().optional(),
    }).optional(),
  });

// Employee schema for runtime validation of API responses
const employeeSchema = z.object({
  id: z.string().uuid(),
  employee_id: z.string(),
  full_name: z.string(),
  email: z.string().email(),
  department: z.object({ id: z.string().uuid(), name: z.string() }),
  designation: z.object({ id: z.string().uuid(), name: z.string() }),
  roles: z.array(z.string()),
  is_active: z.boolean(),
  created_at: z.string().datetime(),
});

export type Employee = z.infer<typeof employeeSchema>;

// Usage in API layer:
// const response = await apiClient.get('/employees');
// const parsed = apiResponseSchema(z.array(employeeSchema)).parse(response.data);
// → If server sends unexpected shape, we catch it immediately
```

### 11.10 Permission-Based UI Rendering

```typescript
// Permission-based access control (dynamic RBAC)
// Group is used for dashboard view selection; permissions for capability checks

type Group = 'IC' | 'TM' | 'HOD' | 'CXO';

function useHasPermission(permission: string): boolean {
  const permissions = useAuthStore((s) => s.user?.permissions ?? []);
  return permissions.includes(permission);
}

function useHasAnyPermission(...required: string[]): boolean {
  const permissions = useAuthStore((s) => s.user?.permissions ?? []);
  return required.some((p) => permissions.includes(p));
}

function useGroup(): Group {
  return useAuthStore((s) => s.user?.group ?? 'IC') as Group;
}

// Permission gate component — hide UI elements based on permission
function Can({ permissions, children, fallback }: {
  permissions: string[];
  children: React.ReactNode;
  fallback?: React.ReactNode;
}) {
  const allowed = useHasAnyPermission(...permissions);
  if (!allowed) return fallback ?? null;
  return <>{children}</>;
}

// Usage:
<Can permissions={['employees.create']}>
  <Button onClick={handleCreateEmployee}>Add Employee</Button>
</Can>

<Can permissions={['dashboard.view_org']} fallback={<p>Insufficient permissions</p>}>
  <OrgDashboard />
</Can>
```

### 11.11 Error Boundaries Per Feature

```typescript
// components/feedback/ErrorBoundary.tsx
// Granular error boundaries — one widget crash ≠ whole page crash

// In page components:
<PageLayout title="Dashboard">
  <ErrorBoundary fallback={<WidgetError title="Score Overview" />}>
    <Suspense fallback={<Skeleton active paragraph={{ rows: 4 }} />}>
      <ScoreOverview />
    </Suspense>
  </ErrorBoundary>

  <ErrorBoundary fallback={<WidgetError title="Competency Radar" />}>
    <Suspense fallback={<Skeleton active paragraph={{ rows: 6 }} />}>
      <CompetencyRadar />
    </Suspense>
  </ErrorBoundary>
</PageLayout>

// Rules:
// - Error boundary at feature level (each dashboard widget, each page section)
// - Always show recovery action ("Try again" button that re-fetches)
// - Log errors (console.error in dev, future: Sentry in production)
// - Never let sidebar error crash main content
// - Show user-friendly message, never raw API errors
```

### 11.12 URL as State (Filters, Pagination, Sorting)

```typescript
// All table state lives in the URL → shareable, bookmarkable, back-button works

// Example URL: /employees?search=john&department_id=uuid&sort=full_name&order=asc&cursor=abc

export function useTableParams() {
  const [searchParams, setSearchParams] = useSearchParams();

  const params = useMemo(() => ({
    search:   searchParams.get('search') ?? '',
    sort:     searchParams.get('sort') ?? 'created_at',
    order:    (searchParams.get('order') ?? 'desc') as 'asc' | 'desc',
    cursor:   searchParams.get('cursor') ?? undefined,
    limit:    Number(searchParams.get('limit') ?? 25),
    // Collect all filter_* params
    ...Object.fromEntries(
      Array.from(searchParams.entries()).filter(([k]) => !['search','sort','order','cursor','limit'].includes(k))
    ),
  }), [searchParams]);

  const updateParams = useCallback((updates: Record<string, string | null>) => {
    setSearchParams((prev) => {
      const next = new URLSearchParams(prev);
      Object.entries(updates).forEach(([key, value]) => {
        if (value === null || value === '') next.delete(key);
        else next.set(key, value);
      });
      // Reset cursor when filters change
      if (Object.keys(updates).some(k => k !== 'cursor')) next.delete('cursor');
      return next;
    });
  }, [setSearchParams]);

  return { params, updateParams };
}
```

### 11.13 Shared Custom Hooks

```typescript
// hooks/useDebounce.ts — debounce search input (300ms default)
export function useDebounce<T>(value: T, delay = 300): T { ... }

// hooks/useDisclosure.ts — manage open/close state (modals, drawers)
export function useDisclosure(initial = false) {
  return { isOpen, open, close, toggle } as const;
}

// hooks/useUnsavedChanges.ts — warn before leaving dirty form
export function useUnsavedChanges(isDirty: boolean) {
  // Attaches beforeunload listener when isDirty is true
}

// hooks/useMediaQuery.ts — responsive logic in JS
export function useMediaQuery(query: string): boolean { ... }

// hooks/useKeyboardShortcut.ts — keyboard shortcuts
export function useKeyboardShortcut(combo: string, callback: () => void) { ... }

// hooks/usePrevious.ts — track previous value
export function usePrevious<T>(value: T): T | undefined { ... }

// Rules:
// - Hooks start with "use" — always
// - Custom hooks extract reusable logic, not JSX
// - Return objects for 3+ values, tuples for 1-2
// - Each hook has its own test file
// - Never create a hook for a single useState call
```

### 11.14 Confirmation Dialog Pattern

```typescript
// Reusable confirmation via Ant Design Modal.confirm()

import { Modal } from 'antd';

export function confirmAction(options: {
  title: string;
  content: string;
  okText?: string;
  danger?: boolean;
  onOk: () => Promise<void> | void;
}) {
  Modal.confirm({
    title: options.title,
    content: options.content,
    okText: options.okText ?? 'Confirm',
    okButtonProps: { danger: options.danger },
    cancelText: 'Cancel',
    onOk: options.onOk,
  });
}

// Usage:
const handleDeactivate = (id: string) => {
  confirmAction({
    title: 'Deactivate Employee?',
    content: 'This employee will lose access immediately. You can reactivate later.',
    okText: 'Deactivate',
    danger: true,
    onOk: () => deactivateEmployee(id),
  });
};
```

### 11.15 TypeScript Configuration (Strict)

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "forceConsistentCasingInFileNames": true,
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] },
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "skipLibCheck": true
  },
  "include": ["src"]
}

// Rules:
// - NEVER use `any` — use `unknown` and narrow
// - NEVER use @ts-ignore — fix the type issue
// - NEVER use `as Type` assertions — use type guards
// - NEVER use `!` non-null assertion — handle null properly
// - Use `type` for data shapes, `interface` for contracts
// - Use discriminated unions for state machines (CycleStatus)
// - Use const assertions for enum-like objects
```

### 11.16 Environment Config (Zod-Validated)

```typescript
// lib/env.ts — fail at startup if env vars missing
import { z } from 'zod';

const envSchema = z.object({
  VITE_API_URL: z.string().url(),
  VITE_APP_ENV: z.enum(['development', 'staging', 'production']),
});

export const env = envSchema.parse(import.meta.env);
// ❌ Never access import.meta.env directly — always use env.*
```

### 11.17 Frontend Routing

```
/login                          → Login page — email input (public)
/login/verify                   → OTP verification page (public)

/employees                      → Employee list (employees.read)
/employees/new                  → Create employee (employees.create)
/employees/:id                  → Employee detail/edit (employees.read / employees.update)
/employees/import               → Bulk import wizard (employees.import)

/master-data                    → Master data tabs (settings.manage_master_data)
/hierarchy                      → Org hierarchy tree (employees.read)

/settings/roles                 → Role management — CRUD roles (settings.manage_roles)
/settings/roles/:id             → Permission assignment for a role (settings.manage_permissions)

/cycles                         → Cycle list (cycles.read)
/cycles/new                     → Cycle creation wizard (cycles.create)
/cycles/:id                     → Cycle detail/management (cycles.read)
/cycles/:id/review              → HR Review dashboard (hr_review.view)

/masters/competencies           → Competency management (masters.competencies.manage)
/masters/rating-scales          → Rating scale management (masters.rating_scales.manage)
/masters/question-templates     → Question template management (masters.questions.manage)
/masters/mapping-templates      → Mapping template management (masters.mappings.manage)

/feedback                       → Pending work overview (ALL authenticated)
/feedback/forms/:id             → Form filling page (ALL authenticated)

/dashboard                      → Role-appropriate dashboard (dashboard.view_own + group-based)
/dashboard/reports/:employeeId  → Individual report view (scoped by permission + group)
```

Route guards via React Router loader/middleware — redirect to `/login` if no token, redirect to `/feedback` if no access to requested route.

### 11.18 Frontend Naming Conventions

```
Components:    PascalCase         → EmployeeTable, CycleWizard, ScoreCard
Hooks:         camelCase + "use"  → useEmployees, useDebounce, useMediaQuery
Event handlers: "handle" prefix   → handleSubmit, handleDelete, handleFilterChange
Props callbacks: "on" prefix      → onSubmit, onChange, onSelect
Boolean props:  "is/has/can"      → isLoading, hasError, canEdit
API functions:  verb + noun       → createEmployee, updateCycle, fetchFeedbackForms
Types:          PascalCase        → Employee, CreateEmployeeInput, CycleListResponse
Constants:     SCREAMING_SNAKE    → MAX_FILE_SIZE, DEFAULT_PAGE_SIZE, API_TIMEOUT
Files:         PascalCase (comp)  → EmployeeTable.tsx, useDebounce.ts, api-client.ts
Directories:   kebab-case         → master-data/, date-utils/
Test files:    .test suffix       → EmployeeTable.test.tsx, useDebounce.test.ts
```

### 11.19 Performance & Bundle Rules

```
First Load JS:     < 100KB gzipped
Per-route JS:      < 50KB
Total CSS:         < 50KB

Before adding ANY dependency:
1. bundlephobia.com — what's the gzipped size?
2. ESM exports? (tree-shakeable)
3. Can native APIs or antd do this?
4. Maintenance — last commit < 6 months?
5. Transitive dependency count?

Code splitting:
- Lazy-load route pages: const CycleCreatePage = lazy(() => import(...))
- Dynamic import heavy libraries: const { jsPDF } = await import('jspdf')
- Named imports only: import { debounce } from 'lodash-es' // not import _

Rendering:
- React.memo for expensive list items
- useMemo for expensive computations with many items
- Ant Design Table built-in virtualization for 100+ rows
- Debounce search inputs (300ms)
- Prefetch data on hover (queryClient.prefetchQuery)
```

### 11.20 Frontend Dependencies (Approved List)

| Package | Purpose | Why This One |
|---------|---------|-------------|
| `react` + `react-dom` (18.x) | UI framework | Standard |
| `typescript` (5.x) | Type safety | Strict mode, catches bugs at compile time |
| `vite` | Build tool | Fast dev server, efficient bundling |
| `react-router-dom` (6.x) | Client routing | Standard for Vite + React SPAs |
| `@tanstack/react-query` (5.x) | Server state | Caching, dedup, background refresh |
| `zustand` | Client state | Lightweight, selector-based, no boilerplate |
| `antd` (5.x) | Component library | Comprehensive, enterprise-grade, TypeScript-native |
| `@ant-design/charts` | Charts & analytics | Integrates with antd, G2-based |
| `axios` | HTTP client | Interceptors, request cancellation, progress |
| `zod` | Runtime type validation | API response validation, env validation |
| `dayjs` | Date handling | Ant Design's date library, lightweight |
| `lucide-react` | Icons (if antd icons insufficient) | Tree-shakeable, consistent |
| `@tanstack/react-virtual` | List virtualization | Virtual scrolling for 100+ items |

**No additional dependencies without justification.** Check bundlephobia first.

---

## 12. Transaction Pattern

### 12.1 WithTx Helper (per GO_PROD §4.5)

```go
func (r *Repo) WithTx(ctx context.Context, fn func(tx *sql.Tx) error) error {
    tx, err := r.db.BeginTx(ctx, nil)
    if err != nil {
        return fmt.Errorf("begin tx: %w", err)
    }
    defer func() {
        if p := recover(); p != nil {
            _ = tx.Rollback()
            panic(p)
        }
    }()
    if err := fn(tx); err != nil {
        if rbErr := tx.Rollback(); rbErr != nil {
            return fmt.Errorf("rollback failed: %v, original: %w", rbErr, err)
        }
        return err
    }
    return tx.Commit()
}
```

### 12.2 When to Use Transactions

| Operation | Transaction? | Why |
|-----------|-------------|-----|
| Single INSERT/UPDATE | No | Atomic by default |
| Create employee + assign roles | Yes | Must be atomic |
| Launch cycle (update state + create forms) | Yes | Must be atomic |
| Submit form + mark as submitted | Yes | Must be atomic |
| Score calculation (write multiple score rows) | Yes | Must be all-or-nothing |
| Bulk import (insert many employees) | Yes | All succeed or all fail |

---

## 13. Audit Trail

### 13.1 Audit Log Table

```sql
CREATE TABLE audit_log (
    id            UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    actor_id      UUID        NOT NULL REFERENCES employees(id),
    action        TEXT        NOT NULL,    -- 'employee.created', 'cycle.launched'
    resource_type TEXT        NOT NULL,    -- 'employee', 'cycle', 'feedback_form'
    resource_id   UUID        NOT NULL,
    changes       JSONB,                   -- { "field": { "old": "x", "new": "y" } }
    ip_address    TEXT,
    user_agent    TEXT,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Index for querying audit log
CREATE INDEX idx_audit_log_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_log_actor ON audit_log(actor_id);
CREATE INDEX idx_audit_log_created ON audit_log(created_at DESC);
```

### 13.2 What Gets Audited

| Action | Audit? |
|--------|--------|
| Employee create/update/deactivate/reactivate/archive | Yes |
| Role assignment change | Yes |
| Reporting manager change | Yes |
| Cycle create/launch/close/publish | Yes |
| Admin fill-on-behalf | Yes |
| Admin reopen form | Yes |
| Form submit | Yes (but NOT the content — privacy) |
| Login/logout | Yes |
| Master data view | No (read-only, not sensitive) |

### 13.3 Audit Write — Async (per PRODUCTION_READINESS_RULES §6.2)

Audit writes are async (goroutine) so they don't slow down the request. A failed audit write is logged but doesn't fail the request.

---

## 14. Connection Pool Configuration

```go
// For 50-100 concurrent users, these settings are appropriate
db.SetMaxOpenConns(25)                  // Total connections to DB
db.SetMaxIdleConns(10)                  // Keep 10 warm connections
db.SetConnMaxLifetime(30 * time.Minute) // Rotate connections
db.SetConnMaxIdleTime(5 * time.Minute)  // Release idle connections
```

---

## 15. Resilience Patterns

### 15.1 Circuit Breaker — On External Calls

Phase 1 external dependency is SMTP (for OTP emails and notifications). Circuit breaker prevents cascading failure if SMTP is down.

```go
smtpBreaker := gobreaker.NewCircuitBreaker(gobreaker.Settings{
    Name:        "smtp-email",
    MaxRequests: 3,
    Interval:    10 * time.Second,
    Timeout:     30 * time.Second,
    ReadyToTrip: func(counts gobreaker.Counts) bool {
        return counts.ConsecutiveFailures > 5
    },
})

// Phase 2: add o365Breaker for O365 OAuth calls
```

### 15.2 Timeouts

| Operation | Timeout |
|-----------|---------|
| HTTP request (overall) | 30 seconds |
| Database query | 10 seconds |
| O365 OAuth call (Phase 2) | 10 seconds |
| Email send (SMTP) | 15 seconds |

### 15.3 Graceful Shutdown

```go
// Per GO_PROD §6.4
// 1. Stop accepting new requests
// 2. Wait for in-flight requests (30s grace)
// 3. Close DB connections
// 4. Exit
```

---

## 16. Docker & Local Development

### 16.1 Docker Compose (local dev)

```yaml
services:
  postgres:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: hr_suite
      POSTGRES_USER: hr_suite
      POSTGRES_PASSWORD: hr_suite_dev
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

### 16.2 Dockerfile (Multi-Stage)

```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o /app/server ./cmd/api-server

FROM alpine:3.19
RUN apk --no-cache add ca-certificates tzdata
RUN adduser -D -g '' appuser
USER appuser
COPY --from=builder /app/server /server
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:8080/health/live || exit 1
ENTRYPOINT ["/server"]
```

### 16.3 Makefile

```makefile
.PHONY: dev test lint build migrate-up migrate-down gen

dev:              ## Start backend with hot reload
	docker compose up -d postgres
	air

test:             ## Run unit tests
	go test -race -count=1 ./...

test-integration: ## Run integration tests
	go test -race -tags=integration -count=1 ./...

lint:             ## Run linters
	golangci-lint run ./...
	govulncheck ./...

build:            ## Build binary
	CGO_ENABLED=0 go build -ldflags="-w -s" -o bin/server ./cmd/api-server

migrate-up:       ## Run all pending migrations
	migrate -path migrations -database "$(DATABASE_URL)" up

migrate-down:     ## Rollback last migration
	migrate -path migrations -database "$(DATABASE_URL)" down 1

migrate-create:   ## Create new migration: make migrate-create name=add_employees
	migrate create -ext sql -dir migrations -seq $(name)

gen:              ## Generate sqlc code
	sqlc generate

seed:             ## Seed master data
	psql "$(DATABASE_URL)" -f migrations/seed.sql
```

---

## 17. Testing Strategy

### 17.1 Backend Testing

| Layer | Tool | What | Coverage Target |
|-------|------|------|----------------|
| Domain logic | `go test` | Business rules, state machine, scoring engine | 90%+ |
| Service layer | `go test` + mocks | Business workflows, validation, authorization | 80%+ |
| Repository | testcontainers + real PostgreSQL | CRUD operations, complex queries, constraints | All methods |
| Handler | httptest + mocks | Request parsing, validation, response format, status codes | Key endpoints |

```go
// Table-driven tests — always (per GO_PROD §9.2)
// testify/assert for non-fatal, testify/require for fatal
// Each test creates its own data — no shared state
// Tests must be independent — no ordering dependencies

// File naming:
// user_service_test.go         — unit tests
// user_repo_integration_test.go — integration tests (build tag)
```

### 17.2 Frontend Testing

```
Testing pyramid:
  E2E (Playwright)      — 5-10 critical user flows (login, create employee, fill form, view dashboard)
  Integration (RTL)     — Feature-level with mocked API (MSW)
  Unit (Vitest)         — Hooks, utils, pure functions, component behavior
```

| Layer | Tool | What | Coverage |
|-------|------|------|----------|
| Unit tests | Vitest + React Testing Library | Hooks, utils, component behavior | All custom hooks, critical components |
| Integration tests | Vitest + RTL + MSW | Feature flows with mocked API | Critical user flows per feature |
| E2E tests | Playwright | Full user journeys, cross-browser | Login, CRUD, form filling, dashboard |
| Accessibility | axe-core (via vitest-axe) | WCAG 2.1 AA compliance | All page-level components |

```typescript
// Test behavior, not implementation:
// ✅ getByRole > getByLabelText > getByText > getByTestId
// ✅ Mock API with MSW (not axios mocks)
// ✅ Each test independent — no shared state
// ✅ Test error paths, loading states, empty states
// ❌ Never test antd internals or third-party library behavior

// CI pipeline (every PR):
// 1. tsc --noEmit            (type check)
// 2. eslint . --max-warnings 0  (lint)
// 3. prettier --check .      (format)
// 4. vitest run --coverage   (unit + integration)
// 5. vite build              (build succeeds)
// 6. playwright test         (E2E — on merge to main)
```

---

## 18. Go Dependencies (Approved List)

| Package | Purpose | Why This One |
|---------|---------|-------------|
| `github.com/go-chi/chi/v5` | HTTP router | Lightweight, stdlib-compatible, composable middleware |
| `github.com/go-playground/validator/v10` | Struct validation | De facto standard, struct tags |
| `github.com/golang-jwt/jwt/v5` | JWT handling | Well-maintained, standard |
| `github.com/golang-migrate/migrate/v4` | DB migrations | SQL-based, CLI + library |
| `github.com/jackc/pgx/v5` | PostgreSQL driver | Best Go Postgres driver, connection pooling |
| `github.com/sqlc-dev/sqlc` | SQL → Go codegen | Type-safe, maximum SQL control |
| `github.com/google/uuid` | UUID generation | Google's UUID library, v7 support |
| `github.com/sony/gobreaker` | Circuit breaker | Simple, well-tested |
| `github.com/stretchr/testify` | Test assertions | assert + require, widely used |
| `github.com/testcontainers/testcontainers-go` | Integration test DB | Real Postgres in Docker for tests |
| `log/slog` | Structured logging | Go stdlib (1.21+), zero dependency |
| `golang.org/x/sync/errgroup` | Concurrent operations | Managed goroutines with error propagation |

**No additional dependencies without justification.** Every import is a liability.

---

## 19. Configuration

```go
// Strongly typed, loaded from environment variables
// Fail fast at startup if invalid

type Config struct {
    Server   ServerConfig
    Database DatabaseConfig
    Auth     AuthConfig
    Email    EmailConfig
    App      AppConfig
}

type ServerConfig struct {
    Port            int           `env:"SERVER_PORT" default:"8080"`
    ReadTimeout     time.Duration `env:"SERVER_READ_TIMEOUT" default:"5s"`
    WriteTimeout    time.Duration `env:"SERVER_WRITE_TIMEOUT" default:"10s"`
    ShutdownTimeout time.Duration `env:"SERVER_SHUTDOWN_TIMEOUT" default:"30s"`
}

type DatabaseConfig struct {
    Host     string `env:"DB_HOST" default:"localhost"`
    Port     int    `env:"DB_PORT" default:"5432"`
    Name     string `env:"DB_NAME" default:"hr_suite"`
    User     string `env:"DB_USER" default:"hr_suite"`
    Password string `env:"DB_PASSWORD" required:"true"`
    SSLMode  string `env:"DB_SSL_MODE" default:"disable"`
}

type AuthConfig struct {
    // Phase 1: Email OTP
    OTPExpiry        time.Duration `env:"OTP_EXPIRY" default:"5m"`
    OTPMaxAttempts   int           `env:"OTP_MAX_ATTEMPTS" default:"3"`
    OTPMaxRequests   int           `env:"OTP_MAX_REQUESTS_PER_HOUR" default:"5"`
    OTPLength        int           `env:"OTP_LENGTH" default:"6"`
    // Phase 2: O365 OAuth (optional, falls back to OTP if not set)
    O365ClientID     string `env:"O365_CLIENT_ID"`
    O365ClientSecret string `env:"O365_CLIENT_SECRET"`
    O365TenantID     string `env:"O365_TENANT_ID"`
    O365RedirectURL  string `env:"O365_REDIRECT_URL"`
    // JWT
    JWTSecret        string `env:"JWT_SECRET" required:"true"`
    JWTAccessTTL     time.Duration `env:"JWT_ACCESS_TTL" default:"15m"`
    JWTRefreshTTL    time.Duration `env:"JWT_REFRESH_TTL" default:"168h"`
}

type EmailConfig struct {
    SMTPHost     string `env:"SMTP_HOST" required:"true"`
    SMTPPort     int    `env:"SMTP_PORT" default:"587"`
    SMTPUser     string `env:"SMTP_USER" required:"true"`
    SMTPPassword string `env:"SMTP_PASSWORD" required:"true"`
    FromAddress  string `env:"EMAIL_FROM" default:"noreply@motadata.com"`
}
```

---

**End of Technical Design Decisions Document**

This document is the reference for every line of code written in this project. When in doubt, check here first.
