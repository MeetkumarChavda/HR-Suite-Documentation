# 09 — Go Project Structure

> Authoritative backend project structure for the HR-Suite 360 Feedback Platform.
> Follows conventions from `GO_PROD.md` and `PRODUCTION_READINESS_RULES.md`.

---

## 1. Folder Structure

```
backend/
├── cmd/
│   └── server/
│       └── main.go                    # Thin: config → deps → wire → start → shutdown
│
├── internal/
│   ├── domain/                        # Pure business entities — ZERO external imports
│   │   ├── employee.go                # Employee, Department (hierarchical tree), Location, Designation, Group
│   │   ├── auth.go                    # OTP, RefreshToken, AuthEvent
│   │   ├── rbac.go                    # Permission, Role
│   │   ├── cycle.go                   # Cycle, CycleState, Timeline, CycleParticipant
│   │   ├── master.go                  # Competency, RatingScale, QuestionTemplate, MappingTemplate, ReviewerType
│   │   ├── feedback.go                # FormInstance, FormResponse, Score
│   │   ├── review.go                  # RatingAdjustment
│   │   ├── notification.go            # NotificationTemplate, NotificationLog
│   │   ├── settings.go               # SystemSettings (key-value org config)
│   │   └── errors.go                  # Domain error sentinels
│   │
│   ├── auth/                          # Auth bounded context
│   │   ├── handler.go                 # POST /auth/otp/request, /auth/otp/verify, /auth/refresh, /auth/logout
│   │   ├── service.go                 # OTP generation, JWT issuance, rate limiting, token rotation
│   │   ├── repository.go             # Interface: OTPRepo, RefreshTokenRepo, AuthAuditRepo
│   │   └── dto.go                     # OTPRequestDTO, OTPVerifyDTO, TokenResponseDTO
│   │
│   ├── user/                          # User Management bounded context
│   │   ├── handler.go                 # Employee CRUD, bulk import, department tree CRUD, dept heads, reviewer types
│   │   ├── service.go                 # Employee business logic, CSV validation, hierarchy checks, dept path management
│   │   ├── repository.go             # Interface: EmployeeRepo, DepartmentRepo (tree ops), LocationRepo, ReviewerTypeRepo, etc.
│   │   └── dto.go                     # CreateEmployeeDTO, UpdateEmployeeDTO, BulkImportDTO, CreateDepartmentDTO
│   │
│   ├── rbac/                          # RBAC bounded context
│   │   ├── handler.go                 # Role CRUD, permission assignment, employee-role management
│   │   ├── service.go                 # Role validation, permission checks, system role protection
│   │   ├── repository.go             # Interface: RoleRepo, PermissionRepo, EmployeeRoleRepo
│   │   └── dto.go                     # CreateRoleDTO, AssignPermissionsDTO
│   │
│   ├── master/                        # Master Modules bounded context
│   │   ├── handler.go                 # Competency, Rating Scale, Question Template, Mapping Template CRUD
│   │   ├── service.go                 # Master data validation, in-use checks, template management
│   │   ├── repository.go             # Interface: CompetencyRepo, RatingScaleRepo, QuestionTemplateRepo, MappingTemplateRepo
│   │   └── dto.go                     # CompetencyDTO, RatingScaleDTO, QuestionTemplateDTO, etc.
│   │
│   ├── cycle/                         # Cycle Management bounded context
│   │   ├── handler.go                 # Cycle CRUD, wizard steps, state transitions, launch
│   │   ├── service.go                 # State machine, wizard validation, form generation on launch
│   │   ├── repository.go             # Interface: CycleRepo, TimelineRepo, ParticipantRepo, etc.
│   │   └── dto.go                     # CreateCycleDTO, WizardStepDTO, LaunchCycleDTO
│   │
│   ├── feedback/                      # Feedback & Scoring bounded context
│   │   ├── handler.go                 # Form fill, draft save, submit, Fill on Behalf, Reopen
│   │   ├── service.go                 # Form validation, submission logic, auto-save
│   │   ├── scoring.go                 # Score calculation engine (isolated, pure logic)
│   │   ├── repository.go             # Interface: FormInstanceRepo, FormResponseRepo, ScoreRepo
│   │   └── dto.go                     # FormResponseDTO, SubmitFormDTO, ScoreDTO
│   │
│   ├── review/                        # HR Review bounded context
│   │   ├── handler.go                 # Review dashboard, exclude/override/DNC, revert, publish
│   │   ├── service.go                 # Auto-flagging, adjustment logic, score recalculation trigger
│   │   ├── repository.go             # Interface: AdjustmentRepo
│   │   └── dto.go                     # AdjustmentDTO, PublishDTO
│   │
│   ├── dashboard/                     # Dashboard & Analytics bounded context
│   │   ├── handler.go                 # IC/TM/HOD/Admin dashboards, comparisons, trends, reports
│   │   ├── service.go                 # Data aggregation, scope enforcement, label mapping, PDF generation
│   │   ├── repository.go             # Interface: DashboardRepo
│   │   └── dto.go                     # DashboardDTO, ComparisonDTO, TrendDTO, ReportDTO
│   │
│   ├── notification/                  # Notification bounded context
│   │   ├── service.go                 # Template rendering, send orchestration, throttling
│   │   ├── repository.go             # Interface: NotificationTemplateRepo, NotificationLogRepo
│   │   └── dto.go                     # SendNotificationDTO
│   │
│   ├── platform/                      # Shared infrastructure (no business logic)
│   │   ├── database/
│   │   │   ├── postgres.go            # Connection pool setup, ping, close
│   │   │   └── tx.go                  # Transaction helper (WithTx pattern)
│   │   ├── middleware/
│   │   │   ├── recovery.go            # Panic recovery → 500 + stack trace log
│   │   │   ├── request_id.go          # X-Request-ID extraction/generation
│   │   │   ├── logger.go             # Request logging (slog: method, path, status, duration)
│   │   │   ├── cors.go               # CORS headers (strict, not wildcard)
│   │   │   ├── ratelimit.go          # In-memory token bucket rate limiter
│   │   │   ├── auth.go               # JWT extraction → context population (employee_id, permissions, group)
│   │   │   ├── permission.go         # RequirePermission("module.action") middleware
│   │   │   └── timeout.go            # Per-request timeout (default 30s)
│   │   ├── jwt/
│   │   │   └── jwt.go                 # JWT sign, verify, claims extraction
│   │   ├── email/
│   │   │   └── smtp.go               # SMTP email sender with timeout
│   │   ├── response/
│   │   │   └── json.go               # respondJSON, respondError, respondPaginated helpers
│   │   ├── validator/
│   │   │   └── validator.go           # Struct validation helpers
│   │   ├── cache/
│   │   │   └── memory.go             # In-memory cache with TTL (master data: 5-15min)
│   │   └── server/
│   │       └── http.go                # HTTP server with graceful shutdown
│   │
│   └── config/
│       └── config.go                  # Typed config struct from environment variables
│
├── migrations/                        # Sequential SQL migrations (golang-migrate)
│   ├── 000001_create_extensions.up.sql
│   ├── 000001_create_extensions.down.sql
│   ├── 000002_create_functions.up.sql
│   ├── 000002_create_functions.down.sql
│   ├── 000003_create_lookup_tables.up.sql
│   ├── 000003_create_lookup_tables.down.sql
│   ├── 000004_create_employees.up.sql
│   ├── 000004_create_employees.down.sql
│   ├── 000005_create_auth_tables.up.sql
│   ├── 000005_create_auth_tables.down.sql
│   ├── 000006_create_rbac_tables.up.sql
│   ├── 000006_create_rbac_tables.down.sql
│   ├── 000007_create_master_tables.up.sql
│   ├── 000007_create_master_tables.down.sql
│   ├── 000008_create_cycle_tables.up.sql
│   ├── 000008_create_cycle_tables.down.sql
│   ├── 000009_create_feedback_tables.up.sql
│   ├── 000009_create_feedback_tables.down.sql
│   ├── 000010_create_review_tables.up.sql
│   ├── 000010_create_review_tables.down.sql
│   ├── 000011_create_notification_tables.up.sql
│   ├── 000011_create_notification_tables.down.sql
│   ├── 000012_create_audit_table.up.sql
│   ├── 000012_create_audit_table.down.sql
│   ├── 000013_seed_data.up.sql
│   └── 000013_seed_data.down.sql
│
├── sqlc/
│   ├── sqlc.yaml                      # sqlc configuration
│   ├── queries/                       # SQL query files (one per module)
│   │   ├── auth.sql
│   │   ├── user.sql
│   │   ├── rbac.sql
│   │   ├── master.sql
│   │   ├── cycle.sql
│   │   ├── feedback.sql
│   │   ├── review.sql
│   │   ├── dashboard.sql
│   │   └── notification.sql
│   └── generated/                     # Auto-generated Go code (DO NOT EDIT)
│       ├── db.go
│       ├── models.go
│       ├── auth.sql.go
│       ├── user.sql.go
│       ├── rbac.sql.go
│       ├── master.sql.go
│       ├── cycle.sql.go
│       ├── feedback.sql.go
│       ├── review.sql.go
│       ├── dashboard.sql.go
│       └── notification.sql.go
│
├── docker-compose.yml                 # PostgreSQL 16 for local dev
├── Makefile                           # dev, test, lint, build, migrate, sqlc
├── .env.example                       # All env vars with defaults
├── .golangci.yml                      # Linter config
├── go.mod
└── go.sum
```

---

## 2. Layer Responsibilities

### 2.1 Domain Layer (`internal/domain/`)

**Purpose:** Pure business entities and error definitions. Zero external imports.

- Define structs for all business entities (Employee, Cycle, FormInstance, etc.)
- Define value objects (CycleState, FormStatus, AdjustmentType, etc.)
- Define domain error sentinels (ErrNotFound, ErrConflict, ErrInvalidState, etc.)
- NO database tags, NO JSON tags, NO framework imports

```go
// internal/domain/employee.go
package domain

import "time"

type Employee struct {
    ID                 string
    EmployeeCode       string
    FullName           string
    Email              string
    DepartmentID       string
    LocationID         string
    DesignationID      string
    GroupID            string
    ReportingManagerID *string  // nil for CXO
    Timezone           string   // IANA timezone, default "Asia/Kolkata"
    DateOfJoining      time.Time
    Status             EmployeeStatus
    Version            int
    CreatedAt          time.Time
    UpdatedAt          time.Time
}

type EmployeeStatus string

const (
    EmployeeStatusActive   EmployeeStatus = "active"
    EmployeeStatusInactive EmployeeStatus = "inactive"
    EmployeeStatusArchived EmployeeStatus = "archived"
)
```

### 2.2 Repository Layer (`internal/{module}/repository.go`)

**Purpose:** Define interfaces for data access. Interfaces live where they are consumed (in each module), not where they are implemented.

```go
// internal/user/repository.go
package user

import (
    "context"
    "hr-suite/internal/domain"
)

type EmployeeRepo interface {
    Create(ctx context.Context, emp *domain.Employee) error
    GetByID(ctx context.Context, id string) (*domain.Employee, error)
    GetByEmail(ctx context.Context, email string) (*domain.Employee, error)
    List(ctx context.Context, filter EmployeeFilter) ([]domain.Employee, string, error) // returns cursor
    Update(ctx context.Context, emp *domain.Employee) error  // checks version for optimistic lock
    Count(ctx context.Context, filter EmployeeFilter) (int64, error)
}

type DepartmentRepo interface {
    ListTree(ctx context.Context) ([]domain.Department, error)          // returns full tree (with Children populated)
    ListFlat(ctx context.Context) ([]domain.Department, error)          // returns flat list (for dropdowns)
    GetByID(ctx context.Context, id string) (*domain.Department, error)
    GetByPath(ctx context.Context, path string) (*domain.Department, error)  // for CSV import resolution
    GetDescendants(ctx context.Context, path string) ([]domain.Department, error)  // WHERE path LIKE 'path/%'
    Create(ctx context.Context, dept *domain.Department) error
    Update(ctx context.Context, dept *domain.Department) error
    UpdatePathCascade(ctx context.Context, oldPath, newPath string) error  // update path for all descendants
    Deactivate(ctx context.Context, id string) error  // cascade to descendants
}

type ReviewerTypeRepo interface {
    List(ctx context.Context) ([]domain.ReviewerType, error)
    GetByCode(ctx context.Context, code string) (*domain.ReviewerType, error)
    Create(ctx context.Context, rt *domain.ReviewerType) error
    Update(ctx context.Context, rt *domain.ReviewerType) error
}

// ... LocationRepo, DesignationRepo, GroupRepo, DepartmentHeadRepo, SystemSettingsRepo
```

**Implementation:** Repository interfaces are implemented using sqlc-generated code in the service layer or a thin adapter. The sqlc `generated/` package provides type-safe query methods; each module's service wraps these as needed.

### 2.3 Service Layer (`internal/{module}/service.go`)

**Purpose:** Business logic, validation, authorization, state transitions. Orchestrates repositories and other services.

```go
// internal/user/service.go
package user

import (
    "context"
    "fmt"
    "log/slog"

    "hr-suite/internal/domain"
)

type Service struct {
    employeeRepo EmployeeRepo
    deptRepo     DepartmentRepo
    locationRepo LocationRepo
    desigRepo    DesignationRepo
    groupRepo    GroupRepo
    deptHeadRepo DepartmentHeadRepo
    logger       *slog.Logger
}

func NewService(
    employeeRepo EmployeeRepo,
    deptRepo DepartmentRepo,
    locationRepo LocationRepo,
    desigRepo DesignationRepo,
    groupRepo GroupRepo,
    deptHeadRepo DepartmentHeadRepo,
    logger *slog.Logger,
) *Service {
    return &Service{
        employeeRepo: employeeRepo,
        deptRepo:     deptRepo,
        locationRepo: locationRepo,
        desigRepo:    desigRepo,
        groupRepo:    groupRepo,
        deptHeadRepo: deptHeadRepo,
        logger:       logger,
    }
}

func (s *Service) CreateEmployee(ctx context.Context, dto CreateEmployeeDTO) (*domain.Employee, error) {
    // 1. Validate DTO
    if err := dto.Validate(); err != nil {
        return nil, fmt.Errorf("%w: %v", domain.ErrValidation, err)
    }

    // 2. Check email uniqueness
    existing, _ := s.employeeRepo.GetByEmail(ctx, dto.Email)
    if existing != nil {
        return nil, fmt.Errorf("%w: email already exists", domain.ErrConflict)
    }

    // 3. Validate FKs exist (department, location, etc.)
    // 4. Validate reporting manager hierarchy (no circular refs)
    // 5. Create employee
    // 6. Return created employee
    return nil, nil // placeholder
}
```

**Service Rules:**
- Accept DTOs, return domain types
- All business validation happens here
- Wrap errors with domain error sentinels
- Log at business-event level (employee created, cycle launched)
- Use transactions for multi-table operations

### 2.4 Handler Layer (`internal/{module}/handler.go`)

**Purpose:** HTTP request handling. Follows the 5-step pattern: Parse → Validate → Context → Service → Respond.

```go
// internal/user/handler.go
package user

import (
    "encoding/json"
    "net/http"

    "hr-suite/internal/platform/response"
)

type Handler struct {
    service *Service
}

func NewHandler(service *Service) *Handler {
    return &Handler{service: service}
}

func (h *Handler) CreateEmployee(w http.ResponseWriter, r *http.Request) {
    // 1. Parse: Decode JSON body
    var req CreateEmployeeRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        response.Error(w, r, err, http.StatusBadRequest)
        return
    }

    // 2. Validate: Check required fields, formats
    if err := req.Validate(); err != nil {
        response.ValidationError(w, r, err)
        return
    }

    // 3. Context: Extract actor from middleware-populated context
    actorID := r.Context().Value("employee_id").(string)

    // 4. Service: Call business logic
    dto := req.ToDTO(actorID)
    emp, err := h.service.CreateEmployee(r.Context(), dto)
    if err != nil {
        response.DomainError(w, r, err)
        return
    }

    // 5. Respond: Map domain → response DTO → JSON
    response.JSON(w, http.StatusCreated, EmployeeResponse{}.FromDomain(emp))
}
```

### 2.5 DTO Layer (`internal/{module}/dto.go`)

**Purpose:** Request/Response DTOs. Never expose domain types directly in the API.

```go
// internal/user/dto.go
package user

type CreateEmployeeRequest struct {
    EmployeeCode       string `json:"employee_code"`
    FullName           string `json:"full_name"`
    Email              string `json:"email"`
    DepartmentID       string `json:"department_id"`       // UUID — can be any level (top-level, sub-dept, team)
    LocationID         string `json:"location_id"`
    DesignationID      string `json:"designation_id"`
    GroupID            string `json:"group_id"`
    ReportingManagerID string `json:"reporting_manager_id,omitempty"`
    Timezone           string `json:"timezone,omitempty"`  // IANA timezone, defaults to org_timezone from system_settings
    DateOfJoining      string `json:"date_of_joining"`
}

func (r *CreateEmployeeRequest) Validate() error { /* ... */ return nil }
func (r *CreateEmployeeRequest) ToDTO(actorID string) CreateEmployeeDTO { /* ... */ return CreateEmployeeDTO{} }

type EmployeeResponse struct {
    ID           string `json:"id"`
    EmployeeCode string `json:"employee_code"`
    FullName     string `json:"full_name"`
    Email        string `json:"email"`
    // ... other fields
}
```

---

## 3. Dependency Injection (main.go wiring)

All dependencies are wired in `main.go` using constructor injection. No DI framework.

```go
// cmd/server/main.go
package main

import (
    "context"
    "log/slog"
    "os"
    "os/signal"
    "syscall"

    "hr-suite/internal/auth"
    "hr-suite/internal/config"
    "hr-suite/internal/cycle"
    "hr-suite/internal/dashboard"
    "hr-suite/internal/feedback"
    "hr-suite/internal/master"
    "hr-suite/internal/notification"
    "hr-suite/internal/platform/database"
    "hr-suite/internal/platform/email"
    "hr-suite/internal/platform/jwt"
    "hr-suite/internal/platform/middleware"
    "hr-suite/internal/platform/server"
    "hr-suite/internal/rbac"
    "hr-suite/internal/review"
    "hr-suite/internal/user"

    "github.com/go-chi/chi/v5"
)

func main() {
    // 1. Load config
    cfg := config.Load()

    // 2. Setup logger
    logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
        Level: cfg.LogLevel,
    }))
    slog.SetDefault(logger)

    // 3. Connect database
    db, err := database.NewPool(cfg.Database)
    if err != nil {
        logger.Error("failed to connect database", "error", err)
        os.Exit(1)
    }
    defer db.Close()

    // 4. Initialize infrastructure
    jwtManager := jwt.New(cfg.JWT)
    emailSender := email.NewSMTPSender(cfg.SMTP)

    // 5. Initialize repositories (sqlc-backed)
    // Each module creates its own repo implementations wrapping sqlc generated code

    // 6. Initialize services
    authService := auth.NewService(/* repos */)
    userService := user.NewService(/* repos, logger */)
    rbacService := rbac.NewService(/* repos, logger */)
    masterService := master.NewService(/* repos, logger */)
    cycleService := cycle.NewService(/* repos, logger */)
    feedbackService := feedback.NewService(/* repos, logger */)
    reviewService := review.NewService(/* repos, feedbackService, logger */)
    dashboardService := dashboard.NewService(/* repos, logger */)
    notificationService := notification.NewService(/* repos, emailSender, logger */)
    _ = notificationService // used by cycle and feedback services

    // 7. Initialize handlers
    authHandler := auth.NewHandler(authService, jwtManager)
    userHandler := user.NewHandler(userService)
    rbacHandler := rbac.NewHandler(rbacService)
    masterHandler := master.NewHandler(masterService)
    cycleHandler := cycle.NewHandler(cycleService)
    feedbackHandler := feedback.NewHandler(feedbackService)
    reviewHandler := review.NewHandler(reviewService)
    dashboardHandler := dashboard.NewHandler(dashboardService)

    // 8. Setup router
    r := chi.NewRouter()

    // Global middleware stack (ORDER MATTERS)
    r.Use(middleware.Recovery(logger))
    r.Use(middleware.RequestID)
    r.Use(middleware.Logger(logger))
    r.Use(middleware.CORS(cfg.CORS))
    r.Use(middleware.RateLimit(cfg.RateLimit))
    r.Use(middleware.Timeout(cfg.RequestTimeout))

    // Health endpoints (no auth required)
    r.Get("/health/live", server.LiveHandler)
    r.Get("/health/ready", server.ReadyHandler(db))

    // API v1 routes
    r.Route("/api/v1", func(r chi.Router) {
        // Public: Auth endpoints
        r.Route("/auth", func(r chi.Router) {
            r.Post("/otp/request", authHandler.RequestOTP)
            r.Post("/otp/verify", authHandler.VerifyOTP)
            r.Post("/refresh", authHandler.RefreshToken)
            r.Post("/logout", authHandler.Logout)
        })

        // Protected: All other endpoints require authentication
        r.Group(func(r chi.Router) {
            r.Use(middleware.Auth(jwtManager))

            // Employees
            r.Route("/employees", func(r chi.Router) {
                r.With(middleware.RequirePermission("employees.read")).Get("/", userHandler.ListEmployees)
                r.With(middleware.RequirePermission("employees.create")).Post("/", userHandler.CreateEmployee)
                r.With(middleware.RequirePermission("employees.import")).Post("/import", userHandler.BulkImport)
                r.With(middleware.RequirePermission("employees.export")).Get("/export", userHandler.Export)
                r.Route("/{employeeID}", func(r chi.Router) {
                    r.With(middleware.RequirePermission("employees.read")).Get("/", userHandler.GetEmployee)
                    r.With(middleware.RequirePermission("employees.update")).Put("/", userHandler.UpdateEmployee)
                    r.With(middleware.RequirePermission("employees.deactivate")).Post("/deactivate", userHandler.DeactivateEmployee)
                    r.With(middleware.RequirePermission("employees.deactivate")).Post("/reactivate", userHandler.ReactivateEmployee)
                    r.With(middleware.RequirePermission("employees.archive")).Post("/archive", userHandler.ArchiveEmployee)
                    r.With(middleware.RequirePermission("settings.roles")).Put("/roles", userHandler.AssignRoles)
                })
            })

            // Departments, Locations, Designations, Groups (master data)
            r.With(middleware.RequirePermission("employees.read")).Get("/departments", userHandler.ListDepartments)
            r.With(middleware.RequirePermission("employees.read")).Get("/locations", userHandler.ListLocations)
            r.With(middleware.RequirePermission("employees.read")).Get("/designations", userHandler.ListDesignations)
            r.With(middleware.RequirePermission("employees.read")).Get("/groups", userHandler.ListGroups)
            r.With(middleware.RequirePermission("employees.read")).Get("/org-hierarchy", userHandler.GetOrgHierarchy)

            // Department Heads
            r.With(middleware.RequirePermission("employees.update")).Put("/departments/{deptID}/heads", userHandler.AssignDepartmentHeads)

            // RBAC
            r.Route("/roles", func(r chi.Router) {
                r.With(middleware.RequirePermission("settings.roles")).Get("/", rbacHandler.ListRoles)
                r.With(middleware.RequirePermission("settings.roles")).Post("/", rbacHandler.CreateRole)
                r.With(middleware.RequirePermission("settings.roles")).Put("/{roleID}", rbacHandler.UpdateRole)
                r.With(middleware.RequirePermission("settings.roles")).Delete("/{roleID}", rbacHandler.DeleteRole)
                r.With(middleware.RequirePermission("settings.permissions")).Put("/{roleID}/permissions", rbacHandler.AssignPermissions)
            })
            r.With(middleware.RequirePermission("settings.permissions")).Get("/permissions", rbacHandler.ListPermissions)

            // Master Modules
            r.Route("/competencies", func(r chi.Router) {
                r.With(middleware.RequirePermission("masters.create")).Post("/", masterHandler.CreateCompetency)
                r.With(middleware.RequirePermission("employees.read")).Get("/", masterHandler.ListCompetencies)
                r.With(middleware.RequirePermission("masters.update")).Put("/{competencyID}", masterHandler.UpdateCompetency)
                r.With(middleware.RequirePermission("masters.delete")).Delete("/{competencyID}", masterHandler.DeleteCompetency)
            })
            r.Route("/rating-scales", func(r chi.Router) {
                r.With(middleware.RequirePermission("masters.create")).Post("/", masterHandler.CreateRatingScale)
                r.With(middleware.RequirePermission("employees.read")).Get("/", masterHandler.ListRatingScales)
                r.With(middleware.RequirePermission("masters.update")).Put("/{scaleID}", masterHandler.UpdateRatingScale)
                r.With(middleware.RequirePermission("masters.delete")).Delete("/{scaleID}", masterHandler.DeleteRatingScale)
            })
            r.Route("/question-templates", func(r chi.Router) {
                r.With(middleware.RequirePermission("masters.create")).Post("/", masterHandler.CreateQuestionTemplate)
                r.With(middleware.RequirePermission("employees.read")).Get("/", masterHandler.ListQuestionTemplates)
                r.With(middleware.RequirePermission("employees.read")).Get("/{templateID}", masterHandler.GetQuestionTemplate)
                r.With(middleware.RequirePermission("masters.update")).Put("/{templateID}", masterHandler.UpdateQuestionTemplate)
                r.With(middleware.RequirePermission("masters.delete")).Delete("/{templateID}", masterHandler.DeleteQuestionTemplate)
            })
            r.Route("/mapping-templates", func(r chi.Router) {
                r.With(middleware.RequirePermission("masters.create")).Post("/", masterHandler.CreateMappingTemplate)
                r.With(middleware.RequirePermission("employees.read")).Get("/", masterHandler.ListMappingTemplates)
                r.With(middleware.RequirePermission("employees.read")).Get("/{templateID}", masterHandler.GetMappingTemplate)
                r.With(middleware.RequirePermission("masters.update")).Put("/{templateID}", masterHandler.UpdateMappingTemplate)
                r.With(middleware.RequirePermission("masters.delete")).Delete("/{templateID}", masterHandler.DeleteMappingTemplate)
            })

            // Cycles
            r.Route("/cycles", func(r chi.Router) {
                r.With(middleware.RequirePermission("cycles.read")).Get("/", cycleHandler.ListCycles)
                r.With(middleware.RequirePermission("cycles.create")).Post("/", cycleHandler.CreateCycle)
                r.Route("/{cycleID}", func(r chi.Router) {
                    r.With(middleware.RequirePermission("cycles.read")).Get("/", cycleHandler.GetCycle)
                    r.With(middleware.RequirePermission("cycles.update")).Put("/", cycleHandler.UpdateCycle)
                    r.With(middleware.RequirePermission("cycles.update")).Delete("/", cycleHandler.DeleteCycle)

                    // Wizard steps
                    r.With(middleware.RequirePermission("cycles.update")).Put("/reviewers", cycleHandler.UpdateReviewers)
                    r.With(middleware.RequirePermission("cycles.update")).Put("/questions", cycleHandler.UpdateQuestions)
                    r.With(middleware.RequirePermission("cycles.update")).Put("/timelines", cycleHandler.UpdateTimelines)
                    r.With(middleware.RequirePermission("cycles.update")).Put("/visibility", cycleHandler.UpdateVisibility)
                    r.With(middleware.RequirePermission("cycles.update")).Put("/participants", cycleHandler.UpdateParticipants)
                    r.With(middleware.RequirePermission("cycles.update")).Put("/reviewer-mappings", cycleHandler.UpdateReviewerMappings)

                    // State transitions
                    r.With(middleware.RequirePermission("cycles.launch")).Post("/launch", cycleHandler.LaunchCycle)
                    r.With(middleware.RequirePermission("cycles.close")).Post("/close-forms", cycleHandler.CloseForms)

                    // HR Review
                    r.With(middleware.RequirePermission("hr_review.view")).Get("/review", reviewHandler.GetReviewDashboard)
                    r.With(middleware.RequirePermission("hr_review.adjust")).Post("/review/adjustments", reviewHandler.CreateAdjustment)
                    r.With(middleware.RequirePermission("hr_review.adjust")).Post("/review/adjustments/{adjustmentID}/revert", reviewHandler.RevertAdjustment)
                    r.With(middleware.RequirePermission("cycles.publish")).Post("/publish", reviewHandler.PublishResults)

                    // Progress (admin)
                    r.With(middleware.RequirePermission("cycles.read")).Get("/progress", cycleHandler.GetProgress)
                })
            })

            // Feedback
            r.Route("/feedback", func(r chi.Router) {
                r.With(middleware.RequirePermission("feedback.submit")).Get("/pending", feedbackHandler.GetPendingWork)
                r.Route("/forms/{formID}", func(r chi.Router) {
                    r.With(middleware.RequirePermission("feedback.submit")).Get("/", feedbackHandler.GetForm)
                    r.With(middleware.RequirePermission("feedback.submit")).Put("/draft", feedbackHandler.SaveDraft)
                    r.With(middleware.RequirePermission("feedback.submit")).Post("/submit", feedbackHandler.SubmitForm)
                    r.With(middleware.RequirePermission("feedback.fill_on_behalf")).Post("/fill-on-behalf", feedbackHandler.FillOnBehalf)
                    r.With(middleware.RequirePermission("feedback.reopen")).Post("/reopen", feedbackHandler.ReopenForm)
                })
            })

            // Dashboard
            r.Route("/dashboard", func(r chi.Router) {
                r.With(middleware.RequirePermission("dashboard.view_own")).Get("/own", dashboardHandler.GetOwnDashboard)
                r.With(middleware.RequirePermission("dashboard.view_team")).Get("/team", dashboardHandler.GetTeamDashboard)
                r.With(middleware.RequirePermission("dashboard.view_department")).Get("/department", dashboardHandler.GetDepartmentDashboard)
                r.With(middleware.RequirePermission("dashboard.view_org")).Get("/org", dashboardHandler.GetOrgDashboard)
                r.With(middleware.RequirePermission("dashboard.view_own")).Get("/trends", dashboardHandler.GetTrends)
                r.With(middleware.RequirePermission("dashboard.view_team")).Get("/compare", dashboardHandler.GetComparison)
            })

            // Reports
            r.Route("/reports", func(r chi.Router) {
                r.With(middleware.RequirePermission("reports.generate")).Post("/pdf/{employeeID}", dashboardHandler.GeneratePDF)
                r.With(middleware.RequirePermission("reports.export_csv")).Get("/csv/{cycleID}", dashboardHandler.ExportCSV)
            })
        })
    })

    // 9. Start server with graceful shutdown
    srv := server.New(cfg.Server, r, logger)

    ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGINT, syscall.SIGTERM)
    defer stop()

    if err := srv.Start(ctx); err != nil {
        logger.Error("server error", "error", err)
        os.Exit(1)
    }
}
```

---

## 4. Handler Pattern (5 Steps)

Every handler follows the same structure:

```
┌─────────────────┐
│ 1. Parse        │  Decode JSON body / path params / query params
├─────────────────┤
│ 2. Validate     │  Check required fields, formats, ranges
├─────────────────┤
│ 3. Context      │  Extract actor (employee_id, permissions) from ctx
├─────────────────┤
│ 4. Service      │  Call service method with DTO
├─────────────────┤
│ 5. Respond      │  Map domain result → response DTO → JSON
└─────────────────┘
```

**Key rules:**
- Handlers contain ZERO business logic
- All domain errors are mapped to HTTP status in the response layer, not in handlers
- Request validation (format, types) happens in handler; business validation (uniqueness, state) in service
- Never return domain types directly — always map through response DTOs

---

## 5. Error Mapping

### 5.1 Domain Error Sentinels

```go
// internal/domain/errors.go
package domain

import "errors"

// Sentinel errors — used with errors.Is() for mapping
var (
    // AUTH_1xxx
    ErrUnauthorized     = errors.New("unauthorized")
    ErrTokenExpired     = errors.New("token expired")
    ErrInvalidOTP       = errors.New("invalid OTP")
    ErrOTPExpired       = errors.New("OTP expired")
    ErrOTPMaxAttempts   = errors.New("OTP max attempts exceeded")
    ErrRateLimited      = errors.New("rate limited")
    ErrForbidden        = errors.New("forbidden")
    ErrTokenRevoked     = errors.New("token revoked")

    // VAL_2xxx
    ErrValidation       = errors.New("validation error")
    ErrInvalidInput     = errors.New("invalid input")

    // BIZ_3xxx
    ErrNotFound         = errors.New("not found")
    ErrConflict         = errors.New("conflict")
    ErrInvalidState     = errors.New("invalid state transition")
    ErrOptimisticLock   = errors.New("concurrent modification")
    ErrBusinessRule     = errors.New("business rule violation")
    ErrCycleInUse       = errors.New("resource in use by active cycle")

    // SYS_5xxx
    ErrInternal         = errors.New("internal error")
)
```

### 5.2 Error → HTTP Status Mapping

```go
// internal/platform/response/json.go
package response

func DomainError(w http.ResponseWriter, r *http.Request, err error) {
    switch {
    // AUTH_1xxx → 401/403/429
    case errors.Is(err, domain.ErrUnauthorized),
         errors.Is(err, domain.ErrTokenExpired),
         errors.Is(err, domain.ErrInvalidOTP),
         errors.Is(err, domain.ErrOTPExpired),
         errors.Is(err, domain.ErrOTPMaxAttempts),
         errors.Is(err, domain.ErrTokenRevoked):
        Error(w, r, err, http.StatusUnauthorized)

    case errors.Is(err, domain.ErrForbidden):
        Error(w, r, err, http.StatusForbidden)

    case errors.Is(err, domain.ErrRateLimited):
        Error(w, r, err, http.StatusTooManyRequests)

    // VAL_2xxx → 400
    case errors.Is(err, domain.ErrValidation),
         errors.Is(err, domain.ErrInvalidInput):
        Error(w, r, err, http.StatusBadRequest)

    // BIZ_3xxx → 404/409/422
    case errors.Is(err, domain.ErrNotFound):
        Error(w, r, err, http.StatusNotFound)

    case errors.Is(err, domain.ErrConflict),
         errors.Is(err, domain.ErrOptimisticLock):
        Error(w, r, err, http.StatusConflict)

    case errors.Is(err, domain.ErrInvalidState),
         errors.Is(err, domain.ErrBusinessRule),
         errors.Is(err, domain.ErrCycleInUse):
        Error(w, r, err, http.StatusUnprocessableEntity)

    // SYS_5xxx → 500
    default:
        Error(w, r, err, http.StatusInternalServerError)
    }
}
```

### 5.3 Standard Error Response

```go
func Error(w http.ResponseWriter, r *http.Request, err error, status int) {
    requestID, _ := r.Context().Value("request_id").(string)
    code := mapErrorCode(err, status)

    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(map[string]any{
        "error": map[string]any{
            "code":     code,          // "AUTH_1001", "VAL_2001", "BIZ_3001", "SYS_5001"
            "message":  err.Error(),
            "trace_id": requestID,
        },
    })
}
```

---

## 6. Middleware Stack

**Order is critical** — each middleware wraps the next:

```
Request
  → Recovery        (1) catch panics, return 500
  → RequestID       (2) extract/generate X-Request-ID
  → Logger          (3) log method, path, status, duration_ms
  → CORS            (4) handle preflight, set headers
  → RateLimit       (5) in-memory token bucket
  → Timeout         (6) per-request deadline (30s default)
  → Auth            (7) JWT validation, populate context    [protected routes only]
  → Permission      (8) check required permission           [per-route]
  → Handler
Response
```

### Middleware Signatures

```go
// Recovery: catch panics
func Recovery(logger *slog.Logger) func(http.Handler) http.Handler

// RequestID: add/extract X-Request-ID
func RequestID(next http.Handler) http.Handler

// Logger: structured request logging
func Logger(logger *slog.Logger) func(http.Handler) http.Handler

// CORS: configurable origins
func CORS(cfg config.CORSConfig) func(http.Handler) http.Handler

// RateLimit: in-memory token bucket
func RateLimit(cfg config.RateLimitConfig) func(http.Handler) http.Handler

// Timeout: per-request deadline
func Timeout(d time.Duration) func(http.Handler) http.Handler

// Auth: JWT extraction → context
func Auth(jwtManager *jwt.Manager) func(http.Handler) http.Handler

// RequirePermission: check permission from context
func RequirePermission(permission string) func(http.Handler) http.Handler
```

### Auth Context Population

The Auth middleware extracts JWT claims and populates context:

```go
type AuthContext struct {
    EmployeeID  string
    Email       string
    Roles       []string
    Permissions []string
    Group       string   // IC, TM, HOD, CXO
}

// Usage in handlers:
authCtx := middleware.GetAuthContext(r.Context())
```

---

## 7. Transaction Helper

```go
// internal/platform/database/tx.go
package database

import (
    "context"
    "fmt"

    "github.com/jackc/pgx/v5"
    "github.com/jackc/pgx/v5/pgxpool"
)

func WithTx(ctx context.Context, pool *pgxpool.Pool, fn func(tx pgx.Tx) error) error {
    tx, err := pool.Begin(ctx)
    if err != nil {
        return fmt.Errorf("begin tx: %w", err)
    }

    defer func() {
        if p := recover(); p != nil {
            _ = tx.Rollback(ctx)
            panic(p) // re-throw after rollback
        }
    }()

    if err := fn(tx); err != nil {
        if rbErr := tx.Rollback(ctx); rbErr != nil {
            return fmt.Errorf("rollback failed: %v (original: %w)", rbErr, err)
        }
        return err
    }

    return tx.Commit(ctx)
}
```

---

## 8. Configuration

```go
// internal/config/config.go
package config

import (
    "log/slog"
    "os"
    "strconv"
    "time"
)

type Config struct {
    Server    ServerConfig
    Database  DatabaseConfig
    JWT       JWTConfig
    SMTP      SMTPConfig
    CORS      CORSConfig
    RateLimit RateLimitConfig
    LogLevel  slog.Level
    RequestTimeout time.Duration
}

type ServerConfig struct {
    Host         string
    Port         int
    ReadTimeout  time.Duration
    WriteTimeout time.Duration
    IdleTimeout  time.Duration
}

type DatabaseConfig struct {
    Host            string
    Port            int
    User            string
    Password        string
    DBName          string
    SSLMode         string
    MaxOpenConns    int
    MaxIdleConns    int
    ConnMaxLifetime time.Duration
    ConnMaxIdleTime time.Duration
}

type JWTConfig struct {
    AccessSecret      string
    RefreshSecret     string
    AccessExpiry      time.Duration
    RefreshExpiry     time.Duration
    Issuer            string
}

type SMTPConfig struct {
    Host     string
    Port     int
    Username string
    Password string
    From     string
    Timeout  time.Duration
}

type CORSConfig struct {
    AllowedOrigins []string
    AllowedMethods []string
    AllowedHeaders []string
    MaxAge         int
}

type RateLimitConfig struct {
    AuthRPM    int   // requests per minute for /auth/*
    WriteRPM   int   // requests per minute for POST/PUT/DELETE
    ReadRPM    int   // requests per minute for GET
}

func Load() Config {
    return Config{
        Server: ServerConfig{
            Host:         getEnv("SERVER_HOST", "0.0.0.0"),
            Port:         getEnvInt("SERVER_PORT", 8080),
            ReadTimeout:  getEnvDuration("SERVER_READ_TIMEOUT", 15*time.Second),
            WriteTimeout: getEnvDuration("SERVER_WRITE_TIMEOUT", 15*time.Second),
            IdleTimeout:  getEnvDuration("SERVER_IDLE_TIMEOUT", 60*time.Second),
        },
        Database: DatabaseConfig{
            Host:            getEnv("DB_HOST", "localhost"),
            Port:            getEnvInt("DB_PORT", 5432),
            User:            getEnv("DB_USER", "hrsuite"),
            Password:        getEnv("DB_PASSWORD", ""),
            DBName:          getEnv("DB_NAME", "hrsuite"),
            SSLMode:         getEnv("DB_SSLMODE", "disable"),
            MaxOpenConns:    getEnvInt("DB_MAX_OPEN_CONNS", 25),
            MaxIdleConns:    getEnvInt("DB_MAX_IDLE_CONNS", 10),
            ConnMaxLifetime: getEnvDuration("DB_CONN_MAX_LIFETIME", 30*time.Minute),
            ConnMaxIdleTime: getEnvDuration("DB_CONN_MAX_IDLE_TIME", 10*time.Minute),
        },
        JWT: JWTConfig{
            AccessSecret:  getEnv("JWT_ACCESS_SECRET", ""),
            RefreshSecret: getEnv("JWT_REFRESH_SECRET", ""),
            AccessExpiry:  getEnvDuration("JWT_ACCESS_EXPIRY", 15*time.Minute),
            RefreshExpiry: getEnvDuration("JWT_REFRESH_EXPIRY", 7*24*time.Hour),
            Issuer:        getEnv("JWT_ISSUER", "hr-suite"),
        },
        SMTP: SMTPConfig{
            Host:     getEnv("SMTP_HOST", "localhost"),
            Port:     getEnvInt("SMTP_PORT", 587),
            Username: getEnv("SMTP_USERNAME", ""),
            Password: getEnv("SMTP_PASSWORD", ""),
            From:     getEnv("SMTP_FROM", "noreply@company.com"),
            Timeout:  getEnvDuration("SMTP_TIMEOUT", 15*time.Second),
        },
        CORS: CORSConfig{
            AllowedOrigins: getEnvSlice("CORS_ALLOWED_ORIGINS", []string{"http://localhost:5173"}),
            AllowedMethods: []string{"GET", "POST", "PUT", "DELETE", "OPTIONS"},
            AllowedHeaders: []string{"Content-Type", "Authorization", "X-Request-ID"},
            MaxAge:         getEnvInt("CORS_MAX_AGE", 3600),
        },
        RateLimit: RateLimitConfig{
            AuthRPM:  getEnvInt("RATE_LIMIT_AUTH_RPM", 10),
            WriteRPM: getEnvInt("RATE_LIMIT_WRITE_RPM", 60),
            ReadRPM:  getEnvInt("RATE_LIMIT_READ_RPM", 200),
        },
        LogLevel:       parseLogLevel(getEnv("LOG_LEVEL", "info")),
        RequestTimeout: getEnvDuration("REQUEST_TIMEOUT", 30*time.Second),
    }
}

func getEnv(key, fallback string) string {
    if v := os.Getenv(key); v != "" {
        return v
    }
    return fallback
}

func getEnvInt(key string, fallback int) int {
    if v := os.Getenv(key); v != "" {
        if i, err := strconv.Atoi(v); err == nil {
            return i
        }
    }
    return fallback
}

func getEnvDuration(key string, fallback time.Duration) time.Duration {
    if v := os.Getenv(key); v != "" {
        if d, err := time.ParseDuration(v); err == nil {
            return d
        }
    }
    return fallback
}

func getEnvSlice(key string, fallback []string) []string {
    if v := os.Getenv(key); v != "" {
        return splitAndTrim(v, ",")
    }
    return fallback
}

func splitAndTrim(s, sep string) []string { /* ... */ return nil }

func parseLogLevel(s string) slog.Level {
    switch s {
    case "debug": return slog.LevelDebug
    case "warn":  return slog.LevelWarn
    case "error": return slog.LevelError
    default:      return slog.LevelInfo
    }
}
```

---

## 9. Makefile

```makefile
.PHONY: dev build test lint migrate-up migrate-down migrate-create sqlc-generate clean

# Variables
BINARY_NAME=hr-suite
MIGRATIONS_DIR=migrations
DB_URL=postgres://$(DB_USER):$(DB_PASSWORD)@$(DB_HOST):$(DB_PORT)/$(DB_NAME)?sslmode=$(DB_SSLMODE)

# Include .env if it exists
-include .env
export

## Development
dev: ## Run with hot reload (using air)
	air

run: ## Run the server
	go run cmd/server/main.go

## Build
build: ## Build the binary
	CGO_ENABLED=0 go build -o bin/$(BINARY_NAME) cmd/server/main.go

## Testing
test: ## Run all tests
	go test ./... -v -count=1

test-coverage: ## Run tests with coverage
	go test ./... -coverprofile=coverage.out -count=1
	go tool cover -html=coverage.out -o coverage.html

test-integration: ## Run integration tests (requires running DB)
	go test ./... -v -count=1 -tags=integration -run TestIntegration

## Linting
lint: ## Run linter
	golangci-lint run ./...

## Database Migrations (golang-migrate)
migrate-up: ## Run all pending migrations
	migrate -path $(MIGRATIONS_DIR) -database "$(DB_URL)" up

migrate-down: ## Rollback last migration
	migrate -path $(MIGRATIONS_DIR) -database "$(DB_URL)" down 1

migrate-down-all: ## Rollback all migrations
	migrate -path $(MIGRATIONS_DIR) -database "$(DB_URL)" down

migrate-create: ## Create a new migration (usage: make migrate-create NAME=create_users)
	migrate create -ext sql -dir $(MIGRATIONS_DIR) -seq $(NAME)

migrate-version: ## Show current migration version
	migrate -path $(MIGRATIONS_DIR) -database "$(DB_URL)" version

migrate-force: ## Force set migration version (usage: make migrate-force VERSION=1)
	migrate -path $(MIGRATIONS_DIR) -database "$(DB_URL)" force $(VERSION)

## sqlc
sqlc-generate: ## Generate Go code from SQL queries
	cd sqlc && sqlc generate

sqlc-verify: ## Verify sqlc queries are valid
	cd sqlc && sqlc vet

## Docker
docker-up: ## Start PostgreSQL via docker-compose
	docker compose up -d

docker-down: ## Stop PostgreSQL
	docker compose down

docker-reset: ## Reset database (destroy and recreate)
	docker compose down -v && docker compose up -d

## Setup
setup: docker-up migrate-up sqlc-generate ## Full setup: start DB, run migrations, generate sqlc

## Clean
clean: ## Remove build artifacts
	rm -rf bin/ coverage.out coverage.html

## Help
help: ## Show this help
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-20s\033[0m %s\n", $$1, $$2}'

.DEFAULT_GOAL := help
```

---

## 10. docker-compose.yml

```yaml
services:
  postgres:
    image: postgres:16-alpine
    container_name: hrsuite-db
    environment:
      POSTGRES_USER: hrsuite
      POSTGRES_PASSWORD: hrsuite_dev
      POSTGRES_DB: hrsuite
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U hrsuite"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
```

---

## 11. .env.example

```bash
# Server
SERVER_HOST=0.0.0.0
SERVER_PORT=8080
SERVER_READ_TIMEOUT=15s
SERVER_WRITE_TIMEOUT=15s
SERVER_IDLE_TIMEOUT=60s
REQUEST_TIMEOUT=30s

# Database (PostgreSQL 16)
DB_HOST=localhost
DB_PORT=5432
DB_USER=hrsuite
DB_PASSWORD=hrsuite_dev
DB_NAME=hrsuite
DB_SSLMODE=disable
DB_MAX_OPEN_CONNS=25
DB_MAX_IDLE_CONNS=10
DB_CONN_MAX_LIFETIME=30m
DB_CONN_MAX_IDLE_TIME=10m

# JWT
JWT_ACCESS_SECRET=change-me-to-a-secure-random-string
JWT_REFRESH_SECRET=change-me-to-another-secure-random-string
JWT_ACCESS_EXPIRY=15m
JWT_REFRESH_EXPIRY=168h
JWT_ISSUER=hr-suite

# SMTP (Email)
SMTP_HOST=smtp.company.com
SMTP_PORT=587
SMTP_USERNAME=noreply@company.com
SMTP_PASSWORD=change-me
SMTP_FROM=noreply@company.com
SMTP_TIMEOUT=15s

# CORS
CORS_ALLOWED_ORIGINS=http://localhost:5173
CORS_MAX_AGE=3600

# Rate Limiting (requests per minute)
RATE_LIMIT_AUTH_RPM=10
RATE_LIMIT_WRITE_RPM=60
RATE_LIMIT_READ_RPM=200

# Logging
LOG_LEVEL=info
```

---

## 12. sqlc Configuration

```yaml
# sqlc/sqlc.yaml
version: "2"
sql:
  - engine: "postgresql"
    queries: "queries/"
    schema: "../migrations/"
    gen:
      go:
        package: "generated"
        out: "generated"
        sql_package: "pgx/v5"
        emit_json_tags: true
        emit_prepared_queries: false
        emit_interface: true
        emit_exact_table_names: false
        emit_empty_slices: true
        emit_pointers_for_null_types: true
        overrides:
          - db_type: "uuid"
            go_type: "github.com/google/uuid.UUID"
          - db_type: "timestamptz"
            go_type: "time.Time"
          - db_type: "numeric"
            go_type: "github.com/shopspring/decimal.Decimal"
          - db_type: "jsonb"
            go_type: "json.RawMessage"
            go_type_package: "encoding/json"
```

---

## 13. .golangci.yml

```yaml
run:
  timeout: 5m
  go: "1.22"

linters:
  enable:
    - errcheck
    - govet
    - staticcheck
    - unused
    - gosimple
    - ineffassign
    - typecheck
    - gocritic
    - revive
    - gofmt
    - goimports
    - misspell
    - unconvert
    - unparam
    - prealloc

linters-settings:
  gocritic:
    enabled-tags:
      - diagnostic
      - style
      - performance
  revive:
    rules:
      - name: unexported-return
        disabled: true

issues:
  exclude-dirs:
    - sqlc/generated
```

---

## 14. Go Module Dependencies

```
# Core
github.com/go-chi/chi/v5          # HTTP router
github.com/jackc/pgx/v5           # PostgreSQL driver (pgxpool)
github.com/golang-jwt/jwt/v5      # JWT signing/verification
golang.org/x/crypto               # bcrypt for OTP hashing

# Data
github.com/google/uuid            # UUID generation/parsing
github.com/shopspring/decimal      # Decimal type for NUMERIC columns

# Tooling
github.com/golang-migrate/migrate/v4  # Database migrations

# Testing
github.com/stretchr/testify       # Test assertions
```

---

## 15. Key Patterns Reference

| Pattern | Location | Description |
|---|---|---|
| Handler 5-step | `internal/{module}/handler.go` | Parse → Validate → Context → Service → Respond |
| Repository interface | `internal/{module}/repository.go` | Defined where consumed, not where implemented |
| Domain entities | `internal/domain/*.go` | Zero external imports, pure business types |
| Error sentinels | `internal/domain/errors.go` | `errors.Is()` for mapping to HTTP status |
| Constructor injection | `cmd/server/main.go` | All deps wired via `New*()` constructors |
| Transaction wrapper | `internal/platform/database/tx.go` | `WithTx(ctx, pool, fn)` pattern |
| Middleware chain | `cmd/server/main.go` | Recovery → RequestID → Logger → CORS → RateLimit → Timeout → Auth → Permission |
| Optimistic locking | Service layer | Check `version` on UPDATE, return `ErrOptimisticLock` if 0 rows affected |
| Cursor pagination | Repository layer | Return `(items, nextCursor, error)` — cursor is base64-encoded `(created_at, id)` |
| Structured logging | Everywhere | `slog.With("request_id", id).Info("message")` |
| In-memory cache | `internal/platform/cache/memory.go` | Cache-aside for master data (groups, departments, etc.) with 5-15min TTL |
