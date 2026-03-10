# Task M1-10: Auth Audit Logging Service

**Type:** API
**Status:** NOT_STARTED
**Depends On:** M1-03 (auth_audit_log table)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Audit logging vs application logging -- audit logs are for SECURITY (who did what, when), app logs are for debugging
- [ ] Why audit logs are stored in the database (queryable, tamper-evident) not just slog output
- [ ] Fire-and-forget pattern -- audit logging should NOT block or fail the main operation
- [ ] JSONB in PostgreSQL -- storing flexible metadata alongside structured fields

### Resources
- Reference: `Documentation/360_Feedback_Module/06-Auth-RBAC-Design.md` -- Section 3.6 (Auth Event Audit Trail)
- Read `Concepts/01-Go-Fundamentals.md` -- Section 7 (Interfaces) -- the audit logger will be an interface
- [PostgreSQL JSONB](https://www.postgresql.org/docs/16/datatype-json.html) -- Quick overview (5 min)

### Self-Check
1. Why should audit logging failures NOT cause the OTP request or login to fail?
2. Why store audit logs in the database instead of just writing to slog?
3. Why is `employee_id` nullable in the audit log? When would it be NULL?
4. What kinds of questions should the audit log answer? (e.g., "Who logged in from IP X in the last hour?")

---

## 2. Scope

### What This Task Produces
- `AuditLogger` interface and implementation that writes to `auth_audit_log` table
- Predefined event types: OTP_REQUESTED, OTP_VERIFIED, OTP_FAILED, LOGIN_SUCCESS, TOKEN_REFRESHED, TOKEN_THEFT_DETECTED, LOGOUT
- Integration points in existing service methods (non-blocking)
- JSONB metadata for flexible context per event

### What This Task Does NOT Do
- No audit log query API (that's a future admin feature)
- No audit log UI (future)
- No retention/cleanup policy (future)

### Files You'll Create/Modify
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/internal/auth/audit.go` | AuditLogger interface, implementation, event types |
| MODIFY | `backend/internal/auth/service.go` | Add audit logging calls after each auth action |
| MODIFY | `backend/cmd/server/main.go` | Wire audit logger into auth service |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M1-03 | `auth_audit_log` table with employee_id, email, event_type, ip_address, user_agent, metadata columns |
| M1-04 | OTP request service method (add audit call) |
| M1-05 | OTP verify service method (add audit call) |
| M1-06 | Token refresh service method (add audit call) |
| M1-07 | Logout service method (add audit call) |

---

## 4. Implementation Flow

### Step-by-Step
1. **Define event type constants** -- all auth events we want to track
2. **Define AuditLogger interface** -- single `Log` method
3. **Implement PostgreSQL audit logger** -- writes to `auth_audit_log` table
4. **Add audit calls to each service method** -- non-blocking, fire-and-forget
5. **Wire audit logger into service** -- dependency injection in main.go
6. **Test** -- trigger events, verify rows in DB

### Event Types
```go
// internal/auth/audit.go
package auth

// Auth event types -- these are the values stored in auth_audit_log.event_type
const (
    EventOTPRequested       = "OTP_REQUESTED"
    EventOTPSent            = "OTP_SENT"
    EventOTPSendFailed      = "OTP_SEND_FAILED"
    EventOTPVerified        = "OTP_VERIFIED"
    EventOTPFailed          = "OTP_FAILED"
    EventOTPExpired         = "OTP_EXPIRED"
    EventLoginSuccess       = "LOGIN_SUCCESS"
    EventTokenRefreshed     = "TOKEN_REFRESHED"
    EventTokenTheftDetected = "TOKEN_THEFT_DETECTED"
    EventLogout             = "LOGOUT"
    EventRateLimited        = "RATE_LIMITED"
    EventEmailNotFound      = "EMAIL_NOT_FOUND"
    EventAccountInactive    = "ACCOUNT_INACTIVE"
)
```

### AuditLogger Interface
```go
// internal/auth/audit.go

// AuditEvent represents a single auth event to be logged.
type AuditEvent struct {
    EmployeeID *string           // nullable -- NULL for failed lookups (unknown email)
    Email      string            // always present (even for unknown emails)
    EventType  string            // one of the Event* constants
    IPAddress  string            // client IP
    UserAgent  string            // browser user agent
    Metadata   map[string]any    // flexible context (JSONB in DB)
}

// AuditLogger writes auth events to persistent storage.
// Using an interface lets us:
//   - Swap implementations (PostgreSQL, in-memory for tests)
//   - Mock it in unit tests for the service layer
type AuditLogger interface {
    Log(ctx context.Context, event AuditEvent)
}
```

### PostgreSQL Implementation
```go
// internal/auth/audit.go

import (
    "context"
    "encoding/json"
    "log/slog"

    "github.com/jackc/pgx/v5/pgxpool"
)

// pgAuditLogger writes auth events to the auth_audit_log table.
type pgAuditLogger struct {
    db *pgxpool.Pool
}

func NewAuditLogger(db *pgxpool.Pool) AuditLogger {
    return &pgAuditLogger{db: db}
}

// Log writes an audit event to the database.
//
// IMPORTANT: This method does NOT return an error. Audit logging should
// NEVER cause the main operation (login, OTP request, etc.) to fail.
// If the DB write fails, we log it via slog and move on.
//
// This is the "fire-and-forget" pattern. The caller does not wait for
// or check the result of the audit log write.
func (a *pgAuditLogger) Log(ctx context.Context, event AuditEvent) {
    // Marshal metadata to JSON
    metadataJSON, err := json.Marshal(event.Metadata)
    if err != nil {
        slog.Error("failed to marshal audit metadata",
            "event_type", event.EventType,
            "error", err,
        )
        metadataJSON = []byte("{}") // fallback to empty JSON
    }

    _, err = a.db.Exec(ctx,
        `INSERT INTO auth_audit_log (employee_id, email, event_type, ip_address, user_agent, metadata)
         VALUES ($1, $2, $3, $4, $5, $6)`,
        event.EmployeeID,   // can be nil (NULL in DB)
        event.Email,
        event.EventType,
        event.IPAddress,
        event.UserAgent,
        metadataJSON,
    )

    if err != nil {
        // Log the failure but DO NOT return an error.
        // The main operation must not fail because of audit logging.
        slog.Error("failed to write audit log",
            "event_type", event.EventType,
            "email", event.Email,
            "error", err,
        )
    }
}
```

### Integrating with the Service Layer

Add the audit logger as a dependency of the Service:

```go
// Update internal/auth/service.go

type Service struct {
    repo      Repository
    audit     AuditLogger // <-- ADD THIS
    jwtConfig JWTConfig
    otpExpiry time.Duration
}

func NewService(repo Repository, audit AuditLogger, jwtConfig JWTConfig, otpExpiry time.Duration) *Service {
    return &Service{
        repo:      repo,
        audit:     audit,
        jwtConfig: jwtConfig,
        otpExpiry: otpExpiry,
    }
}
```

### Audit Calls in Each Method

#### In RequestOTP:
```go
func (s *Service) RequestOTP(ctx context.Context, email, ipAddress, userAgent string) error {
    emp, err := s.repo.FindActiveEmployeeByEmail(ctx, email)
    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            // Audit: unknown email attempted login
            s.audit.Log(ctx, AuditEvent{
                EmployeeID: nil, // unknown user
                Email:      email,
                EventType:  EventEmailNotFound,
                IPAddress:  ipAddress,
                UserAgent:  userAgent,
                Metadata:   map[string]any{},
            })
            return nil // constant-time response
        }
        return fmt.Errorf("finding employee: %w", err)
    }

    if !emp.IsActive {
        s.audit.Log(ctx, AuditEvent{
            EmployeeID: &emp.ID,
            Email:      email,
            EventType:  EventAccountInactive,
            IPAddress:  ipAddress,
            UserAgent:  userAgent,
            Metadata:   map[string]any{},
        })
        return nil
    }

    // ... (OTP generation and storage) ...

    // Audit: OTP requested successfully
    s.audit.Log(ctx, AuditEvent{
        EmployeeID: &emp.ID,
        Email:      emp.Email,
        EventType:  EventOTPRequested,
        IPAddress:  ipAddress,
        UserAgent:  userAgent,
        Metadata:   map[string]any{"otp_id": otpID},
    })

    return nil
}
```

#### In VerifyOTP:
```go
func (s *Service) VerifyOTP(ctx context.Context, email, otp, ipAddress, userAgent string) (*VerifyResult, error) {
    // ... (find OTP, validate) ...

    // If OTP is wrong:
    if err := bcrypt.CompareHashAndPassword([]byte(otpRecord.OTPHash), []byte(otp)); err != nil {
        _ = s.repo.IncrementOTPAttempts(ctx, otpRecord.ID)
        s.audit.Log(ctx, AuditEvent{
            EmployeeID: &otpRecord.EmployeeID,
            Email:      email,
            EventType:  EventOTPFailed,
            IPAddress:  ipAddress,
            UserAgent:  userAgent,
            Metadata:   map[string]any{
                "otp_id":   otpRecord.ID,
                "attempts": otpRecord.Attempts + 1,
            },
        })
        return nil, ErrOTPInvalid
    }

    // ... (mark used, generate tokens) ...

    // Audit: successful login
    s.audit.Log(ctx, AuditEvent{
        EmployeeID: &otpRecord.EmployeeID,
        Email:      email,
        EventType:  EventLoginSuccess,
        IPAddress:  ipAddress,
        UserAgent:  userAgent,
        Metadata:   map[string]any{
            "otp_id":     otpRecord.ID,
            "family_id":  familyID,
        },
    })

    return result, nil
}
```

#### In RefreshTokens:
```go
func (s *Service) RefreshTokens(ctx context.Context, rawRefreshToken, ipAddress, userAgent string) (*VerifyResult, error) {
    // ... (find token) ...

    // If token is revoked (theft detected):
    if tokenRecord.RevokedAt != nil {
        s.audit.Log(ctx, AuditEvent{
            EmployeeID: &tokenRecord.EmployeeID,
            Email:      "", // we don't have email here, could add it to token record
            EventType:  EventTokenTheftDetected,
            IPAddress:  ipAddress,
            UserAgent:  userAgent,
            Metadata:   map[string]any{
                "family_id": tokenRecord.FamilyID,
                "token_id":  tokenRecord.ID,
            },
        })
        _ = s.repo.RevokeTokenFamily(ctx, tokenRecord.FamilyID)
        return nil, ErrTokenFamilyRevoked
    }

    // ... (rotate tokens) ...

    // Audit: token refreshed
    s.audit.Log(ctx, AuditEvent{
        EmployeeID: &tokenRecord.EmployeeID,
        Email:      "",
        EventType:  EventTokenRefreshed,
        IPAddress:  ipAddress,
        UserAgent:  userAgent,
        Metadata:   map[string]any{"family_id": tokenRecord.FamilyID},
    })

    return result, nil
}
```

#### In Logout:
```go
func (s *Service) Logout(ctx context.Context, rawRefreshToken, ipAddress, userAgent string) error {
    // ... (find and revoke token) ...

    // Audit: logout
    if tokenRecord != nil {
        s.audit.Log(ctx, AuditEvent{
            EmployeeID: &tokenRecord.EmployeeID,
            Email:      "",
            EventType:  EventLogout,
            IPAddress:  ipAddress,
            UserAgent:  userAgent,
            Metadata:   map[string]any{"family_id": tokenRecord.FamilyID},
        })
    }

    return nil
}
```

### Wiring in main.go
```go
// In cmd/server/main.go

auditLogger := auth.NewAuditLogger(dbPool)
authService := auth.NewService(authRepo, auditLogger, jwtConfig, 5*time.Minute)
```

### Functional Flow
```
OTP Request:
  Service.RequestOTP
    |-- Find employee (or not)
    |-- Generate + store OTP
    |-- audit.Log({EventType: "OTP_REQUESTED", EmployeeID: "uuid", Email: "john@co.com"})
    |     |-- INSERT INTO auth_audit_log (employee_id, email, event_type, ...) VALUES (...)
    |     |-- If INSERT fails: slog.Error("failed to write audit log") -- does NOT fail the request
    |-- Return nil (success)

Token Theft Detection:
  Service.RefreshTokens
    |-- Find revoked token
    |-- audit.Log({EventType: "TOKEN_THEFT_DETECTED", FamilyID: "fam-1"})
    |     |-- INSERT INTO auth_audit_log with metadata: {"family_id": "fam-1"}
    |-- Revoke entire family
    |-- Return error
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Audit DB write fails | Main operation continues, slog logs the failure | `Log()` never returns error |
| Unknown email (no employee_id) | employee_id is NULL in audit log | `EmployeeID: nil` in AuditEvent |
| Metadata marshaling fails | Empty JSON `{}` used as fallback | Catch `json.Marshal` error, use `{}` |
| Very long user_agent string | Stored as-is (TEXT column has no limit) | DB handles it; consider truncating in future |
| High volume of events | Each event is a single INSERT, no batching | Acceptable at ~400 users; batch if needed later |
| Context cancelled (request timeout) | Audit log might not be written | Use `context.Background()` for audit writes if needed |
| IP address is IPv6 | Stored correctly -- `INET` type supports IPv6 | No special handling needed |

---

## 6. Testing

### How to Verify It Works
- [ ] Code compiles: `go build ./...`
- [ ] Request OTP -> check `auth_audit_log` for OTP_REQUESTED event
- [ ] Request OTP for unknown email -> check for EMAIL_NOT_FOUND event with NULL employee_id
- [ ] Verify with wrong OTP -> check for OTP_FAILED event with attempt count in metadata
- [ ] Verify with correct OTP -> check for LOGIN_SUCCESS event with family_id in metadata
- [ ] Refresh token -> check for TOKEN_REFRESHED event
- [ ] Logout -> check for LOGOUT event
- [ ] All events have ip_address and user_agent populated

### Test Commands
```bash
# Step 1: Trigger various auth events
curl -X POST http://localhost:8080/api/v1/auth/otp/request \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@company.com"}'

curl -X POST http://localhost:8080/api/v1/auth/otp/request \
  -H "Content-Type: application/json" \
  -d '{"email": "nobody@company.com"}'

# Step 2: Query the audit log
psql -d hr_suite -c "
  SELECT event_type, email, employee_id, ip_address, metadata, created_at
  FROM auth_audit_log
  ORDER BY created_at DESC
  LIMIT 20;
"

# Step 3: Query specific event types
psql -d hr_suite -c "
  SELECT * FROM auth_audit_log
  WHERE event_type = 'EMAIL_NOT_FOUND'
  ORDER BY created_at DESC;
"

# Step 4: Check security events
psql -d hr_suite -c "
  SELECT * FROM auth_audit_log
  WHERE event_type IN ('TOKEN_THEFT_DETECTED', 'RATE_LIMITED', 'OTP_FAILED')
  ORDER BY created_at DESC;
"
```

---

## 7. Done Checklist

- [ ] `audit.go` has event type constants, `AuditEvent` struct, `AuditLogger` interface
- [ ] `pgAuditLogger` implements the interface with `INSERT INTO auth_audit_log`
- [ ] `Log()` method is fire-and-forget (never returns error, never blocks caller)
- [ ] Failed audit writes are logged via slog (not silently swallowed)
- [ ] `Service` struct has `AuditLogger` dependency
- [ ] Audit calls added to: RequestOTP, VerifyOTP (success + failure), RefreshTokens, Logout
- [ ] TOKEN_THEFT_DETECTED event logged when revoked token is reused
- [ ] EMAIL_NOT_FOUND and ACCOUNT_INACTIVE events logged with NULL employee_id
- [ ] Metadata includes relevant context (otp_id, family_id, attempt count)
- [ ] Wired in main.go via dependency injection
- [ ] Committed: "M1-10: add auth audit logging service with event tracking for all auth actions"
- [ ] Updated TRACKER.md
