# HR-Suite — Technical Design Decisions (Decide Once, Follow Everywhere)

**Version:** 1.0
**Date:** March 2026
**Status:** Approved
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
│   │   ├── master.go                      # Role, Group, Department, Location, Designation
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
│   ├── dashboard/                         # Dashboard & Analytics bounded context
│   │   ├── handler.go
│   │   ├── service.go
│   │   ├── repository.go
│   │   └── dto.go
│   │
│   ├── repository/                        # Repository implementations
│   │   └── postgres/                      # PostgreSQL implementations of all repo interfaces
│   │       ├── user_repo.go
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
│   │   │   ├── o365.go                    # O365 OAuth client
│   │   │   ├── jwt.go                     # JWT creation, validation, claims
│   │   │   └── middleware.go              # Auth + RBAC middleware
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
| Master data (roles, groups, departments, locations, designations) | Yes — in-memory | 15 min | Queried on every page render, changes < once/month |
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
  "roles": ["TM", "HR_ADMIN"],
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

### 7.4 Role-Based Access Control

```go
// RBAC is a simple middleware wrapper
func RequireRole(roles ...string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            claims := auth.GetClaims(r.Context())
            if !claims.HasAnyRole(roles...) {
                respondError(w, 403, "AUTH_1002", "insufficient permissions")
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}

// Usage in router:
r.With(RequireRole("HR_ADMIN")).Post("/employees", handler.CreateEmployee)
r.With(RequireRole("HR_ADMIN", "CXO")).Get("/dashboard/org", handler.OrgDashboard)
```

### 7.5 Route → Role Matrix

| Route Pattern | Allowed Roles | Notes |
|---------------|---------------|-------|
| POST/PUT/DELETE /employees | HR_ADMIN | Full user management |
| GET /employees | HR_ADMIN, CXO, HOD, TM | HOD sees department, TM sees team |
| POST/PUT /cycles | HR_ADMIN | Cycle creation/management |
| GET /cycles | HR_ADMIN, CXO | Only admin/CXO sees cycle config |
| GET/PUT /feedback/forms/* | ALL (authenticated) | Access scoped to assigned forms |
| GET /dashboard/ic | IC, TM, HOD, CXO, HR_ADMIN | Own results |
| GET /dashboard/team | TM, HOD, CXO, HR_ADMIN | Team/dept results |
| GET /dashboard/org | CXO, HR_ADMIN | Organization-wide |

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
| ERROR | Failures requiring attention | DB connection failed, O365 auth error |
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

### 11.1 State Management

| State Type | Solution | Why |
|-----------|----------|-----|
| Server state (API data) | TanStack Query (React Query v5) | Automatic caching, refetching, loading states, error handling |
| UI state (modals, sidebar) | React Context / local state | Simple, no library needed |
| Form state | Ant Design Form (built-in) | Integrated validation, field management |
| Auth state | React Context + localStorage | JWT storage, refresh logic |

**No Redux, no Zustand.** TanStack Query handles 90% of state management needs for data-driven apps.

### 11.2 Ant Design Component Mapping

| UI Need | Component | Notes |
|---------|-----------|-------|
| Data tables | `<Table>` with built-in pagination, sort, filters | Use `columns` config, server-side pagination |
| Forms | `<Form>` with `<Form.Item>` validation | Rules prop for validation, onFinish for submit |
| Dropdowns (master data) | `<Select>` with `options` from API | showSearch for searchable, mode="multiple" for multi-select |
| Wizard/Steps | `<Steps>` + custom step content | Cycle creation wizard |
| Layout | `<Layout>` with `<Sider>` + `<Content>` | Fixed sidebar, scrollable content |
| Modals | `<Modal>` for confirmations | Deactivate, archive, submit confirmations |
| Notifications | `message.success()`, `notification.error()` | Toast for actions, notification for async results |
| Upload | `<Upload>` | CSV file upload for bulk import |
| Tree | `<Tree>` | Organization hierarchy view |
| Tabs | `<Tabs>` | Dashboard sections, master data views |
| Charts | Ant Design Charts (@ant-design/charts) | Dashboard analytics |
| Date picker | `<DatePicker>` | Date of joining, cycle dates |
| Tags | `<Tag>` | Role badges, status badges |

### 11.3 API Client Setup

```typescript
// Axios instance with interceptors
const api = axios.create({
  baseURL: '/api/v1',
  timeout: 30000,
});

// Request interceptor: attach JWT
api.interceptors.request.use((config) => {
  const token = getAccessToken();
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// Response interceptor: handle 401 (refresh token), error formatting
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // Try refresh token, retry request
    }
    return Promise.reject(error);
  }
);
```

### 11.4 TanStack Query Conventions

```typescript
// Query key convention: [resource, ...params]
// e.g., ['employees', { department: 'uuid', status: 'active' }]
// e.g., ['employees', employeeId]
// e.g., ['departments']

// Stale time for master data: 15 minutes (matches backend cache TTL)
const { data: departments } = useQuery({
  queryKey: ['departments'],
  queryFn: api.getDepartments,
  staleTime: 15 * 60 * 1000,
});

// Employee data: short stale time (30s)
const { data: employees } = useQuery({
  queryKey: ['employees', filters],
  queryFn: () => api.getEmployees(filters),
  staleTime: 30 * 1000,
});
```

### 11.5 Frontend Routing

```
/login                          → Login page
/auth/callback                  → O365 OAuth callback

/employees                      → Employee list
/employees/new                  → Create employee
/employees/:id                  → Employee detail/edit
/employees/import               → Bulk import wizard

/master-data                    → Master data tabs (departments, locations, etc.)
/hierarchy                      → Org hierarchy tree

/cycles                         → Cycle list
/cycles/new                     → Cycle creation wizard
/cycles/:id                     → Cycle detail/management

/masters/competencies           → Competency management
/masters/rating-scales          → Rating scale management
/masters/question-templates     → Question template management
/masters/mapping-templates      → Mapping template management

/feedback                       → Pending work overview
/feedback/forms/:id             → Form filling page

/dashboard                      → Role-appropriate dashboard (auto-detect role)
/dashboard/reports/:employeeId  → Individual report view
```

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

### 15.1 Circuit Breaker — On O365 Auth Calls

The only external dependency is O365 OAuth. Circuit breaker prevents cascading failure if Microsoft is down.

```go
breaker := gobreaker.NewCircuitBreaker(gobreaker.Settings{
    Name:        "o365-auth",
    MaxRequests: 3,
    Interval:    10 * time.Second,
    Timeout:     30 * time.Second,
    ReadyToTrip: func(counts gobreaker.Counts) bool {
        return counts.ConsecutiveFailures > 5
    },
})
```

### 15.2 Timeouts

| Operation | Timeout |
|-----------|---------|
| HTTP request (overall) | 30 seconds |
| Database query | 10 seconds |
| O365 OAuth call | 10 seconds |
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

### 17.1 What Gets Tested and How

| Layer | Tool | What | Coverage Target |
|-------|------|------|----------------|
| Domain logic | `go test` | Business rules, state machine, scoring engine | 90%+ |
| Service layer | `go test` + mocks | Business workflows, validation, authorization | 80%+ |
| Repository | testcontainers + real PostgreSQL | CRUD operations, complex queries, constraints | All methods |
| Handler | httptest + mocks | Request parsing, validation, response format, status codes | Key endpoints |
| Frontend components | Vitest + React Testing Library | Form submission, data display, error states | Critical flows |

### 17.2 Testing Conventions

```go
// Table-driven tests — always (per GO_PROD §9.2)
// testify/assert for non-fatal, testify/require for fatal
// Each test creates its own data — no shared state
// Tests must be independent — no ordering dependencies

// File naming:
// user_service_test.go         — unit tests
// user_repo_integration_test.go — integration tests (build tag)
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
    O365ClientID     string `env:"O365_CLIENT_ID" required:"true"`
    O365ClientSecret string `env:"O365_CLIENT_SECRET" required:"true"`
    O365TenantID     string `env:"O365_TENANT_ID" required:"true"`
    O365RedirectURL  string `env:"O365_REDIRECT_URL" required:"true"`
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
