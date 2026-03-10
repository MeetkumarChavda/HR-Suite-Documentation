# Task M1-04: OTP Request Endpoint

**Type:** API
**Status:** NOT_STARTED
**Depends On:** M1-01 (otp_codes table)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Handler -> Service -> Repository layered pattern (handler parses HTTP, service holds logic, repository talks to DB)
- [ ] Bcrypt hashing (why we hash OTPs before storing them)
- [ ] Cryptographically secure random numbers (`crypto/rand` vs `math/rand`)
- [ ] Sending email via SMTP in Go (`net/smtp` or `gomail`)
- [ ] Constant-time responses (why timing attacks matter for email enumeration)

### Resources
- Read `Concepts/04-Authentication-JWT.md` -- OTP section
- Read `Concepts/01-Go-Fundamentals.md` -- Sections 2 (Structs), 3 (Error handling), 7 (Interfaces)
- [Go by Example: SHA256 Hashing](https://gobyexample.com/sha256-hashes) (5 min)
- [golang.org/x/crypto/bcrypt](https://pkg.go.dev/golang.org/x/crypto/bcrypt) -- Read the `GenerateFromPassword` docs (5 min)
- [Go net/smtp package](https://pkg.go.dev/net/smtp) (10 min)
- Reference: `Documentation/360_Feedback_Module/06-Auth-RBAC-Design.md` -- Section 2.2 (OTP Generation & Delivery)

### Self-Check
1. Why do we use `crypto/rand` instead of `math/rand` for OTP generation?
2. Why hash the OTP before storing it in the database? What attack does this prevent?
3. If someone requests an OTP for an email that does NOT exist, should the API return an error or success? Why?
4. What does the handler do vs the service vs the repository? Can you explain each layer's job?

---

## 2. Scope

### What This Task Produces
- `POST /api/v1/auth/otp/request` endpoint
- Full handler -> service -> repository chain for OTP generation
- 6-digit OTP generated with `crypto/rand`, bcrypt hashed, stored in `otp_codes`
- Previous unused OTPs for the same email are invalidated
- OTP sent via SMTP
- Constant-time response regardless of whether the email exists

### What This Task Does NOT Do
- No rate limiting (that's M1-08)
- No audit logging (that's M1-10)
- No OTP verification (that's M1-05)

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/internal/auth/dto.go` | Request/response structs for auth endpoints |
| CREATE | `backend/internal/auth/handler.go` | HTTP handler (parse request, call service, write response) |
| CREATE | `backend/internal/auth/service.go` | Business logic (validate, generate OTP, orchestrate) |
| CREATE | `backend/internal/auth/repository.go` | Database access (store OTP, find employee by email) |
| CREATE | `backend/internal/auth/routes.go` | Register auth routes with chi router |
| MODIFY | `backend/cmd/server/main.go` | Wire auth module into the router |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M1-01 | `otp_codes` table in PostgreSQL |
| M0-01 | Go project with chi router |
| M0-07 | `RespondJSON`, `RespondError` helpers |
| M0-08 | Middleware stack (RequestID, Logging) |

### Packages
| Package | Install | Purpose |
|---------|---------|---------|
| `golang.org/x/crypto/bcrypt` | `go get golang.org/x/crypto` | Hash OTP before storing |
| `github.com/jackc/pgx/v5` | Already installed (M0-01) | PostgreSQL driver |

---

## 4. Implementation Flow

### Step-by-Step
1. **Create DTOs** -- request and response structs
2. **Create repository interface + implementation** -- find employee by email, store OTP, invalidate old OTPs
3. **Create service** -- validate email, generate OTP, hash it, call repository, send email
4. **Create handler** -- parse JSON body, call service, write JSON response
5. **Create routes** -- register `POST /auth/otp/request`
6. **Wire into main.go** -- connect auth routes to the router
7. **Test manually** -- send a cURL request

### DTOs (Request/Response Structs)
```go
// internal/auth/dto.go
package auth

// OTPRequestInput is what the client sends
type OTPRequestInput struct {
    Email string `json:"email"`
}

// OTPRequestOutput is what we send back
type OTPRequestOutput struct {
    Message   string `json:"message"`
    ExpiresIn int    `json:"expires_in"` // seconds
}
```

### Repository Interface
```go
// internal/auth/repository.go
package auth

import (
    "context"

    "github.com/jackc/pgx/v5/pgxpool"
)

// Repository defines what database operations the auth service needs.
// The service depends on this INTERFACE, not the concrete implementation.
// This is important for testing -- you can swap in a mock.
type Repository interface {
    FindActiveEmployeeByEmail(ctx context.Context, email string) (*Employee, error)
    InvalidatePreviousOTPs(ctx context.Context, employeeID string) error
    StoreOTP(ctx context.Context, params StoreOTPParams) error
}

// Employee is a minimal struct -- only the fields auth needs
type Employee struct {
    ID       string
    Email    string
    FullName string
    IsActive bool
}

type StoreOTPParams struct {
    ID         string
    EmployeeID string
    Email      string
    OTPHash    string
    ExpiresAt  time.Time
    IPAddress  string
    UserAgent  string
}

// pgRepository implements Repository using PostgreSQL
type pgRepository struct {
    db *pgxpool.Pool
}

func NewRepository(db *pgxpool.Pool) Repository {
    return &pgRepository{db: db}
}

func (r *pgRepository) FindActiveEmployeeByEmail(ctx context.Context, email string) (*Employee, error) {
    var emp Employee
    err := r.db.QueryRow(ctx,
        `SELECT id, email, full_name, is_active
         FROM employees
         WHERE LOWER(email) = LOWER($1) AND deleted_at IS NULL`,
        email,
    ).Scan(&emp.ID, &emp.Email, &emp.FullName, &emp.IsActive)

    if err != nil {
        return nil, err // caller checks for pgx.ErrNoRows
    }
    return &emp, nil
}

func (r *pgRepository) InvalidatePreviousOTPs(ctx context.Context, employeeID string) error {
    _, err := r.db.Exec(ctx,
        `UPDATE otp_codes
         SET is_invalidated = true
         WHERE employee_id = $1 AND is_used = false AND is_invalidated = false`,
        employeeID,
    )
    return err
}

func (r *pgRepository) StoreOTP(ctx context.Context, params StoreOTPParams) error {
    _, err := r.db.Exec(ctx,
        `INSERT INTO otp_codes (id, employee_id, email, otp_hash, expires_at, ip_address, user_agent)
         VALUES ($1, $2, $3, $4, $5, $6, $7)`,
        params.ID, params.EmployeeID, params.Email, params.OTPHash,
        params.ExpiresAt, params.IPAddress, params.UserAgent,
    )
    return err
}
```

### Service (Business Logic)
```go
// internal/auth/service.go
package auth

import (
    "context"
    "crypto/rand"
    "errors"
    "fmt"
    "log/slog"
    "math/big"
    "time"

    "golang.org/x/crypto/bcrypt"
    "github.com/jackc/pgx/v5"
)

type Service struct {
    repo       Repository
    otpExpiry  time.Duration // 5 minutes, from config
    // emailSvc EmailSender  // SMTP sender (interface)
}

func NewService(repo Repository, otpExpiry time.Duration) *Service {
    return &Service{
        repo:      repo,
        otpExpiry: otpExpiry,
    }
}

func (s *Service) RequestOTP(ctx context.Context, email, ipAddress, userAgent string) error {
    // 1. Look up employee
    emp, err := s.repo.FindActiveEmployeeByEmail(ctx, email)
    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            // IMPORTANT: Don't return an error that reveals the email doesn't exist.
            // Log it server-side, but return nil to the handler so the response
            // looks the same as a successful request. This prevents email enumeration.
            slog.Warn("OTP requested for unknown email", "email", email)
            return nil // handler still responds with "OTP sent" message
        }
        return fmt.Errorf("finding employee: %w", err)
    }

    // 2. Check if employee is active
    if !emp.IsActive {
        slog.Warn("OTP requested for inactive employee", "email", email)
        return nil // same constant-time response
    }

    // 3. Generate 6-digit OTP using crypto/rand
    otp, err := generateOTP()
    if err != nil {
        return fmt.Errorf("generating OTP: %w", err)
    }

    // 4. Hash the OTP with bcrypt before storing
    otpHash, err := bcrypt.GenerateFromPassword([]byte(otp), bcrypt.DefaultCost)
    if err != nil {
        return fmt.Errorf("hashing OTP: %w", err)
    }

    // 5. Invalidate any previous unused OTPs for this employee
    if err := s.repo.InvalidatePreviousOTPs(ctx, emp.ID); err != nil {
        return fmt.Errorf("invalidating previous OTPs: %w", err)
    }

    // 6. Store the new OTP
    if err := s.repo.StoreOTP(ctx, StoreOTPParams{
        ID:         generateUUID(), // use google/uuid or similar
        EmployeeID: emp.ID,
        Email:      emp.Email,
        OTPHash:    string(otpHash),
        ExpiresAt:  time.Now().Add(s.otpExpiry),
        IPAddress:  ipAddress,
        UserAgent:  userAgent,
    }); err != nil {
        return fmt.Errorf("storing OTP: %w", err)
    }

    // 7. Send OTP via email
    // TODO: Call email service here
    // s.emailSvc.SendOTP(ctx, emp.Email, emp.FullName, otp)
    slog.Info("OTP generated", "email", emp.Email, "otp", otp) // TEMP: log OTP for dev only!

    return nil
}

// generateOTP creates a cryptographically random 6-digit string.
// Uses crypto/rand (secure) not math/rand (predictable).
func generateOTP() (string, error) {
    // Generate a random number between 0 and 999999
    max := big.NewInt(1000000)
    n, err := rand.Int(rand.Reader, max)
    if err != nil {
        return "", err
    }
    // Format with leading zeros: 7 -> "000007", 123456 -> "123456"
    return fmt.Sprintf("%06d", n.Int64()), nil
}
```

### Handler (HTTP Layer)
```go
// internal/auth/handler.go
package auth

import (
    "encoding/json"
    "net/http"
    "strings"

    "backend/internal/common"
)

type Handler struct {
    service *Service
}

func NewHandler(service *Service) *Handler {
    return &Handler{service: service}
}

// HandleOTPRequest handles POST /api/v1/auth/otp/request
// Pattern: Parse -> Validate -> Context -> Service -> Respond
func (h *Handler) HandleOTPRequest(w http.ResponseWriter, r *http.Request) {
    // 1. PARSE: Decode the JSON body into our DTO
    var input OTPRequestInput
    if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
        common.RespondError(w, r, http.StatusBadRequest, "VAL_2001", "Invalid request body")
        return
    }

    // 2. VALIDATE: Check required fields and format
    input.Email = strings.TrimSpace(strings.ToLower(input.Email))
    if input.Email == "" {
        common.RespondError(w, r, http.StatusBadRequest, "VAL_2001", "Email is required")
        return
    }
    if !isValidEmail(input.Email) {
        common.RespondError(w, r, http.StatusBadRequest, "VAL_2002", "Invalid email format")
        return
    }

    // 3. CONTEXT: Extract IP and User-Agent from request
    ipAddress := r.RemoteAddr
    userAgent := r.UserAgent()

    // 4. SERVICE: Call the business logic
    if err := h.service.RequestOTP(r.Context(), input.Email, ipAddress, userAgent); err != nil {
        // Log the real error server-side, return generic message to client
        common.RespondError(w, r, http.StatusInternalServerError, "SYS_5001", "Unable to process request")
        return
    }

    // 5. RESPOND: Always return success (constant-time, no email enumeration)
    common.RespondJSON(w, http.StatusOK, map[string]any{
        "data": OTPRequestOutput{
            Message:   "OTP sent successfully",
            ExpiresIn: 300, // 5 minutes in seconds
        },
    })
}

// isValidEmail is a basic email format check.
// For production, consider using net/mail.ParseAddress or a regex.
func isValidEmail(email string) bool {
    // Simple check: has exactly one @ with content on both sides
    parts := strings.Split(email, "@")
    return len(parts) == 2 && len(parts[0]) > 0 && strings.Contains(parts[1], ".")
}
```

### Routes
```go
// internal/auth/routes.go
package auth

import "github.com/go-chi/chi/v5"

// RegisterRoutes mounts all auth endpoints under /auth
func RegisterRoutes(r chi.Router, h *Handler) {
    r.Route("/auth", func(r chi.Router) {
        r.Post("/otp/request", h.HandleOTPRequest)
        // M1-05: r.Post("/otp/verify", h.HandleOTPVerify)
        // M1-06: r.Post("/refresh", h.HandleRefresh)
        // M1-07: r.Post("/logout", h.HandleLogout)
    })
}
```

### Wiring in main.go
```go
// In cmd/server/main.go, inside your setup function:

// Create dependencies (dependency injection)
authRepo := auth.NewRepository(dbPool)
authService := auth.NewService(authRepo, 5*time.Minute)
authHandler := auth.NewHandler(authService)

// Mount routes
r.Route("/api/v1", func(r chi.Router) {
    auth.RegisterRoutes(r, authHandler)
})
```

### Functional Flow
```
Client: POST /api/v1/auth/otp/request {"email": "john@company.com"}
  |
  v
Handler.HandleOTPRequest
  |-- Parse JSON body -> OTPRequestInput{Email: "john@company.com"}
  |-- Validate: trim, lowercase, check format
  |-- Extract IP + UserAgent from request
  |-- Call service.RequestOTP(ctx, email, ip, ua)
  |     |
  |     v
  |   Service.RequestOTP
  |     |-- repo.FindActiveEmployeeByEmail(ctx, email)
  |     |     |-- SQL: SELECT id, email, full_name, is_active FROM employees WHERE email = $1
  |     |     |-- Returns Employee{ID: "uuid", Email: "john@company.com", ...}
  |     |
  |     |-- generateOTP() -> "482910" (crypto/rand)
  |     |-- bcrypt.GenerateFromPassword("482910") -> "$2a$10$..."
  |     |-- repo.InvalidatePreviousOTPs(ctx, employeeID)
  |     |     |-- SQL: UPDATE otp_codes SET is_invalidated = true WHERE ...
  |     |
  |     |-- repo.StoreOTP(ctx, {Hash: "$2a$10$...", ExpiresAt: now+5min, ...})
  |     |     |-- SQL: INSERT INTO otp_codes (...)
  |     |
  |     |-- Send email with plain-text OTP "482910"
  |     |-- Return nil (success)
  |
  |-- Respond: 200 {"data": {"message": "OTP sent successfully", "expires_in": 300}}
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Email not in database | Return 200 with same "OTP sent" message | Service returns nil, handler responds normally (prevents email enumeration) |
| Employee exists but is inactive | Return 200 with same "OTP sent" message | Service checks `is_active`, returns nil if false |
| Employee exists but is soft-deleted | Return 200 with same message | SQL query filters `WHERE deleted_at IS NULL` |
| Invalid JSON body | 400 with VAL_2001 | Handler catches `json.Decode` error |
| Missing email field | 400 with VAL_2001 | Handler validates empty string |
| Invalid email format | 400 with VAL_2002 | Handler validates format |
| SMTP failure (email not sent) | 500 to client, log error | Service wraps and returns error from email sender |
| Database down | 500 to client, log error | Service wraps and returns DB error |
| Multiple rapid requests | OTP generated each time (rate limiting is M1-08) | Previous OTPs invalidated before new one stored |
| Email with uppercase | Normalized to lowercase | Handler does `strings.ToLower()` |

---

## 6. Testing

### How to Verify It Works
- [ ] Code compiles: `go build ./...`
- [ ] Server starts without errors
- [ ] Valid email returns 200 with `{"data": {"message": "OTP sent successfully", "expires_in": 300}}`
- [ ] Non-existent email returns the SAME 200 response (no enumeration)
- [ ] Missing email returns 400 with error code VAL_2001
- [ ] Invalid email format returns 400 with error code VAL_2002
- [ ] OTP is stored in `otp_codes` table (check with `psql`)
- [ ] OTP hash is bcrypt (starts with `$2a$` or `$2b$`)
- [ ] Previous OTPs for same employee are marked `is_invalidated = true`

### Test Commands
```bash
# Happy path -- valid email (employee must exist in DB)
curl -X POST http://localhost:8080/api/v1/auth/otp/request \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@company.com"}'

# Email not found (should return same 200!)
curl -X POST http://localhost:8080/api/v1/auth/otp/request \
  -H "Content-Type: application/json" \
  -d '{"email": "nobody@company.com"}'

# Missing email
curl -X POST http://localhost:8080/api/v1/auth/otp/request \
  -H "Content-Type: application/json" \
  -d '{}'

# Invalid email format
curl -X POST http://localhost:8080/api/v1/auth/otp/request \
  -H "Content-Type: application/json" \
  -d '{"email": "not-an-email"}'

# Check OTP was stored in database
psql -d hr_suite -c "SELECT id, email, LEFT(otp_hash, 20) as hash_prefix, expires_at, is_used, is_invalidated FROM otp_codes ORDER BY created_at DESC LIMIT 5;"
```

---

## 7. Done Checklist

- [ ] `dto.go` has `OTPRequestInput` and `OTPRequestOutput` structs
- [ ] `repository.go` has interface + pgRepository with `FindActiveEmployeeByEmail`, `InvalidatePreviousOTPs`, `StoreOTP`
- [ ] `service.go` has `RequestOTP` with OTP generation (crypto/rand) and bcrypt hashing
- [ ] `handler.go` follows Parse -> Validate -> Context -> Service -> Respond pattern
- [ ] `routes.go` registers `POST /auth/otp/request`
- [ ] Constant-time response: non-existent and inactive emails return the same 200
- [ ] Previous OTPs invalidated before new one is stored
- [ ] OTP logged to console for development (remove before production!)
- [ ] Wired into `main.go` with dependency injection
- [ ] Committed: "M1-04: add POST /auth/otp/request endpoint with OTP generation and bcrypt hashing"
- [ ] Updated TRACKER.md
