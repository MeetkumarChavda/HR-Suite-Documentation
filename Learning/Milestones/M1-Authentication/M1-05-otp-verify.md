# Task M1-05: OTP Verify Endpoint

**Type:** API
**Status:** NOT_STARTED
**Depends On:** M1-01 (otp_codes table), M1-02 (refresh_tokens table)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] JWT (JSON Web Tokens) -- what they are, how they work (header.payload.signature)
- [ ] `golang-jwt/jwt/v5` library -- creating and signing JWTs in Go
- [ ] httpOnly cookies -- why tokens go in cookies, not localStorage
- [ ] `http.Cookie` in Go -- setting cookies on HTTP responses
- [ ] Bcrypt compare -- `bcrypt.CompareHashAndPassword` for verifying OTPs
- [ ] Token families -- grouping refresh tokens from the same login session

### Resources
- Read `Concepts/04-Authentication-JWT.md` -- JWT section
- [JWT.io Introduction](https://jwt.io/introduction) -- Visual explanation of JWT structure (10 min)
- [golang-jwt README](https://github.com/golang-jwt/jwt) -- Quick start (10 min)
- [MDN: Using HTTP cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) -- httpOnly, Secure, SameSite (10 min)
- Reference: `Documentation/360_Feedback_Module/06-Auth-RBAC-Design.md` -- Section 3.1 (Token Design)
- Reference: `Documentation/10-API-Contracts.md` -- Section 2.2 (POST /auth/otp/verify)

### Self-Check
1. What are the three parts of a JWT? What does each contain?
2. Why use `HS256` (HMAC-SHA256) for signing? What is the signing key?
3. Why put tokens in httpOnly cookies instead of returning them in the JSON body?
4. What is a "token family" and why does each login session get a unique family_id?
5. What happens if someone tries to verify an already-used OTP?

---

## 2. Scope

### What This Task Produces
- `POST /api/v1/auth/otp/verify` endpoint
- OTP verification: find latest OTP, bcrypt compare, check expiry, check attempts
- JWT access token generation (15 min) with user claims
- Refresh token generation (opaque, 7 days), stored hashed in DB
- Both tokens set as httpOnly, Secure, SameSite=Strict cookies
- Employee profile returned in response body

### What This Task Does NOT Do
- No rate limiting on failed attempts (that's M1-08)
- No audit logging (that's M1-10)
- No token refresh (that's M1-06)

### Files You'll Create/Modify
| Action | File Path | Why |
|--------|-----------|-----|
| MODIFY | `backend/internal/auth/dto.go` | Add OTPVerifyInput, OTPVerifyOutput, EmployeeProfile |
| MODIFY | `backend/internal/auth/repository.go` | Add FindLatestOTP, MarkOTPUsed, IncrementOTPAttempts, StoreRefreshToken, GetEmployeePermissions |
| MODIFY | `backend/internal/auth/service.go` | Add VerifyOTP method with JWT generation |
| MODIFY | `backend/internal/auth/handler.go` | Add HandleOTPVerify |
| MODIFY | `backend/internal/auth/routes.go` | Register verify route |
| CREATE | `backend/internal/auth/jwt.go` | JWT creation and cookie helpers |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M1-01 | `otp_codes` table for OTP lookup |
| M1-02 | `refresh_tokens` table for storing refresh tokens |
| M1-04 | Handler/service/repository structure, DTOs |
| M0-07 | Error response helpers |

### Packages
| Package | Install | Purpose |
|---------|---------|---------|
| `github.com/golang-jwt/jwt/v5` | `go get github.com/golang-jwt/jwt/v5` | JWT creation and signing |
| `golang.org/x/crypto/bcrypt` | Already installed (M1-04) | OTP hash comparison |
| `github.com/google/uuid` | `go get github.com/google/uuid` | UUID generation for token family |

---

## 4. Implementation Flow

### Step-by-Step
1. **Add DTOs** -- verify input (email + otp), verify output (employee profile)
2. **Add repository methods** -- find OTP, mark used, increment attempts, store refresh token, get permissions
3. **Create JWT helper** -- generate access token with claims, generate opaque refresh token
4. **Create cookie helper** -- set httpOnly cookies on response
5. **Add service method** -- VerifyOTP with full validation chain
6. **Add handler** -- HandleOTPVerify
7. **Register route** -- POST /auth/otp/verify
8. **Test** -- verify with cURL, check cookies in response

### New DTOs
```go
// Add to internal/auth/dto.go

type OTPVerifyInput struct {
    Email string `json:"email"`
    OTP   string `json:"otp"`
}

type OTPVerifyOutput struct {
    Employee EmployeeProfile `json:"employee"`
}

type EmployeeProfile struct {
    ID          string   `json:"id"`
    EmployeeCode string  `json:"employee_code"`
    FullName    string   `json:"full_name"`
    Email       string   `json:"email"`
    Group       string   `json:"group"`
    Roles       []string `json:"roles"`
    Permissions []string `json:"permissions"`
}
```

### JWT Helper
```go
// internal/auth/jwt.go
package auth

import (
    "crypto/rand"
    "encoding/hex"
    "net/http"
    "time"

    "github.com/golang-jwt/jwt/v5"
)

// JWTConfig holds the settings for token creation
type JWTConfig struct {
    SigningKey        []byte        // HMAC secret (at least 32 bytes)
    AccessTokenTTL   time.Duration // 15 minutes
    RefreshTokenTTL  time.Duration // 7 days
    CookieDomain     string        // e.g., "localhost"
    CookieSecure     bool          // true in production (HTTPS only)
}

// AccessTokenClaims are the claims embedded in the JWT access token.
// These are available to every handler via the auth middleware (M1-09).
type AccessTokenClaims struct {
    jwt.RegisteredClaims
    Email        string   `json:"email"`
    FullName     string   `json:"full_name"`
    Group        string   `json:"group"`
    Roles        []string `json:"roles"`
    Permissions  []string `json:"permissions"`
    DepartmentID string   `json:"department_id,omitempty"`
}

// GenerateAccessToken creates a signed JWT with the employee's claims.
func GenerateAccessToken(config JWTConfig, emp EmployeeProfile) (string, error) {
    now := time.Now()
    claims := AccessTokenClaims{
        RegisteredClaims: jwt.RegisteredClaims{
            Subject:   emp.ID,
            IssuedAt:  jwt.NewNumericDate(now),
            ExpiresAt: jwt.NewNumericDate(now.Add(config.AccessTokenTTL)),
            ID:        generateTokenID(), // unique jti for each token
        },
        Email:       emp.Email,
        FullName:    emp.FullName,
        Group:       emp.Group,
        Roles:       emp.Roles,
        Permissions: emp.Permissions,
    }

    token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
    return token.SignedString(config.SigningKey)
}

// GenerateRefreshToken creates a cryptographically random opaque token.
// This is NOT a JWT -- just a random string. We store its hash in the DB.
func GenerateRefreshToken() (string, error) {
    bytes := make([]byte, 32) // 256 bits of randomness
    if _, err := rand.Read(bytes); err != nil {
        return "", err
    }
    return hex.EncodeToString(bytes), nil // 64-char hex string
}

// generateTokenID creates a unique ID for the JWT "jti" claim.
func generateTokenID() string {
    bytes := make([]byte, 16)
    rand.Read(bytes)
    return hex.EncodeToString(bytes)
}

// SetTokenCookies sets both access and refresh tokens as httpOnly cookies.
func SetTokenCookies(w http.ResponseWriter, config JWTConfig, accessToken, refreshToken string) {
    // Access token cookie
    http.SetCookie(w, &http.Cookie{
        Name:     "access_token",
        Value:    accessToken,
        Path:     "/",
        Domain:   config.CookieDomain,
        MaxAge:   int(config.AccessTokenTTL.Seconds()),
        HttpOnly: true,                // JavaScript CANNOT read this cookie
        Secure:   config.CookieSecure, // true = HTTPS only
        SameSite: http.SameSiteStrictMode,
    })

    // Refresh token cookie -- only sent to the refresh endpoint
    http.SetCookie(w, &http.Cookie{
        Name:     "refresh_token",
        Value:    refreshToken,
        Path:     "/api/v1/auth", // ONLY sent to auth endpoints (not every API call)
        Domain:   config.CookieDomain,
        MaxAge:   int(config.RefreshTokenTTL.Seconds()),
        HttpOnly: true,
        Secure:   config.CookieSecure,
        SameSite: http.SameSiteStrictMode,
    })
}
```

### Repository Additions
```go
// Add to internal/auth/repository.go

// OTPRecord represents a row from otp_codes
type OTPRecord struct {
    ID            string
    EmployeeID    string
    Email         string
    OTPHash       string
    ExpiresAt     time.Time
    Attempts      int
    MaxAttempts   int
    IsUsed        bool
    IsInvalidated bool
}

// Add to Repository interface:
//   FindLatestValidOTP(ctx context.Context, email string) (*OTPRecord, error)
//   IncrementOTPAttempts(ctx context.Context, otpID string) error
//   MarkOTPUsed(ctx context.Context, otpID string) error
//   InvalidateOlderOTPs(ctx context.Context, employeeID string, currentOTPID string) error
//   StoreRefreshToken(ctx context.Context, params StoreRefreshTokenParams) error
//   GetEmployeeWithRolesAndPermissions(ctx context.Context, employeeID string) (*EmployeeProfile, error)

func (r *pgRepository) FindLatestValidOTP(ctx context.Context, email string) (*OTPRecord, error) {
    var otp OTPRecord
    err := r.db.QueryRow(ctx,
        `SELECT id, employee_id, email, otp_hash, expires_at, attempts, max_attempts, is_used, is_invalidated
         FROM otp_codes
         WHERE LOWER(email) = LOWER($1)
           AND is_used = false
           AND is_invalidated = false
         ORDER BY created_at DESC
         LIMIT 1`,
        email,
    ).Scan(&otp.ID, &otp.EmployeeID, &otp.Email, &otp.OTPHash,
        &otp.ExpiresAt, &otp.Attempts, &otp.MaxAttempts, &otp.IsUsed, &otp.IsInvalidated)
    if err != nil {
        return nil, err
    }
    return &otp, nil
}

func (r *pgRepository) MarkOTPUsed(ctx context.Context, otpID string) error {
    _, err := r.db.Exec(ctx,
        `UPDATE otp_codes SET is_used = true WHERE id = $1`,
        otpID,
    )
    return err
}

func (r *pgRepository) IncrementOTPAttempts(ctx context.Context, otpID string) error {
    _, err := r.db.Exec(ctx,
        `UPDATE otp_codes SET attempts = attempts + 1 WHERE id = $1`,
        otpID,
    )
    return err
}

type StoreRefreshTokenParams struct {
    ID         string
    EmployeeID string
    TokenHash  string
    ExpiresAt  time.Time
    IPAddress  string
    UserAgent  string
    FamilyID   string
}

func (r *pgRepository) StoreRefreshToken(ctx context.Context, params StoreRefreshTokenParams) error {
    _, err := r.db.Exec(ctx,
        `INSERT INTO refresh_tokens (id, employee_id, token_hash, expires_at, ip_address, user_agent, family_id)
         VALUES ($1, $2, $3, $4, $5, $6, $7)`,
        params.ID, params.EmployeeID, params.TokenHash,
        params.ExpiresAt, params.IPAddress, params.UserAgent, params.FamilyID,
    )
    return err
}
```

### Service: VerifyOTP Method
```go
// Add to internal/auth/service.go

// Custom error types so the handler knows what HTTP status to return
var (
    ErrOTPNotFound    = errors.New("no valid OTP found")
    ErrOTPExpired     = errors.New("OTP has expired")
    ErrOTPMaxAttempts = errors.New("max OTP attempts exceeded")
    ErrOTPInvalid     = errors.New("invalid OTP")
)

func (s *Service) VerifyOTP(ctx context.Context, email, otp, ipAddress, userAgent string) (*VerifyResult, error) {
    // 1. Find the latest valid (unused, not invalidated) OTP for this email
    otpRecord, err := s.repo.FindLatestValidOTP(ctx, email)
    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            return nil, ErrOTPNotFound
        }
        return nil, fmt.Errorf("finding OTP: %w", err)
    }

    // 2. Check if max attempts exceeded BEFORE comparing
    if otpRecord.Attempts >= otpRecord.MaxAttempts {
        return nil, ErrOTPMaxAttempts
    }

    // 3. Check if OTP has expired
    if time.Now().After(otpRecord.ExpiresAt) {
        return nil, ErrOTPExpired
    }

    // 4. Compare the provided OTP with the stored hash
    //    bcrypt.CompareHashAndPassword does the work -- it hashes the input
    //    and checks if it matches the stored hash.
    if err := bcrypt.CompareHashAndPassword([]byte(otpRecord.OTPHash), []byte(otp)); err != nil {
        // Wrong OTP -- increment attempts counter
        _ = s.repo.IncrementOTPAttempts(ctx, otpRecord.ID)
        return nil, ErrOTPInvalid
    }

    // 5. OTP is correct! Mark it as used
    if err := s.repo.MarkOTPUsed(ctx, otpRecord.ID); err != nil {
        return nil, fmt.Errorf("marking OTP used: %w", err)
    }

    // 6. Invalidate any older OTPs for this employee
    if err := s.repo.InvalidateOlderOTPs(ctx, otpRecord.EmployeeID, otpRecord.ID); err != nil {
        return nil, fmt.Errorf("invalidating older OTPs: %w", err)
    }

    // 7. Get the full employee profile with roles and permissions
    profile, err := s.repo.GetEmployeeWithRolesAndPermissions(ctx, otpRecord.EmployeeID)
    if err != nil {
        return nil, fmt.Errorf("getting employee profile: %w", err)
    }

    // 8. Generate JWT access token
    accessToken, err := GenerateAccessToken(s.jwtConfig, *profile)
    if err != nil {
        return nil, fmt.Errorf("generating access token: %w", err)
    }

    // 9. Generate opaque refresh token
    refreshToken, err := GenerateRefreshToken()
    if err != nil {
        return nil, fmt.Errorf("generating refresh token: %w", err)
    }

    // 10. Hash the refresh token before storing (same idea as OTP -- never store plaintext)
    refreshHash, err := bcrypt.GenerateFromPassword([]byte(refreshToken), bcrypt.DefaultCost)
    if err != nil {
        return nil, fmt.Errorf("hashing refresh token: %w", err)
    }

    // 11. Store the refresh token in DB with a family_id
    //     Family ID groups all tokens from this login session.
    //     Used for theft detection in M1-06.
    familyID := uuid.New().String()
    if err := s.repo.StoreRefreshToken(ctx, StoreRefreshTokenParams{
        ID:         uuid.New().String(),
        EmployeeID: otpRecord.EmployeeID,
        TokenHash:  string(refreshHash),
        ExpiresAt:  time.Now().Add(s.jwtConfig.RefreshTokenTTL),
        IPAddress:  ipAddress,
        UserAgent:  userAgent,
        FamilyID:   familyID,
    }); err != nil {
        return nil, fmt.Errorf("storing refresh token: %w", err)
    }

    return &VerifyResult{
        AccessToken:  accessToken,
        RefreshToken: refreshToken,
        Profile:      *profile,
    }, nil
}

type VerifyResult struct {
    AccessToken  string
    RefreshToken string
    Profile      EmployeeProfile
}
```

### Handler: HandleOTPVerify
```go
// Add to internal/auth/handler.go

func (h *Handler) HandleOTPVerify(w http.ResponseWriter, r *http.Request) {
    // 1. PARSE
    var input OTPVerifyInput
    if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
        common.RespondError(w, r, http.StatusBadRequest, "VAL_2001", "Invalid request body")
        return
    }

    // 2. VALIDATE
    input.Email = strings.TrimSpace(strings.ToLower(input.Email))
    if input.Email == "" || input.OTP == "" {
        common.RespondError(w, r, http.StatusBadRequest, "VAL_2001", "Email and OTP are required")
        return
    }
    if len(input.OTP) != 6 {
        common.RespondError(w, r, http.StatusBadRequest, "VAL_2002", "OTP must be 6 digits")
        return
    }

    // 3. SERVICE
    result, err := h.service.VerifyOTP(r.Context(), input.Email, input.OTP, r.RemoteAddr, r.UserAgent())
    if err != nil {
        switch {
        case errors.Is(err, ErrOTPNotFound):
            common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1001", "Invalid credentials")
        case errors.Is(err, ErrOTPExpired):
            common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1003", "OTP has expired. Please request a new one.")
        case errors.Is(err, ErrOTPMaxAttempts):
            common.RespondError(w, r, http.StatusTooManyRequests, "AUTH_1004", "Too many failed attempts. Please request a new OTP.")
        case errors.Is(err, ErrOTPInvalid):
            common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1001", "Invalid OTP")
        default:
            slog.Error("OTP verification failed", "error", err)
            common.RespondError(w, r, http.StatusInternalServerError, "SYS_5001", "Unable to process request")
        }
        return
    }

    // 4. SET COOKIES (tokens go in httpOnly cookies, NOT in the response body)
    SetTokenCookies(w, h.jwtConfig, result.AccessToken, result.RefreshToken)

    // 5. RESPOND with employee profile (no tokens in body!)
    common.RespondJSON(w, http.StatusOK, map[string]any{
        "data": OTPVerifyOutput{
            Employee: result.Profile,
        },
    })
}
```

### Functional Flow
```
Client: POST /api/v1/auth/otp/verify {"email": "john@co.com", "otp": "482910"}
  |
  v
Handler.HandleOTPVerify
  |-- Parse JSON -> OTPVerifyInput{Email, OTP}
  |-- Validate: email not empty, OTP is 6 digits
  |-- service.VerifyOTP(ctx, email, otp, ip, ua)
  |     |
  |     v
  |   Service.VerifyOTP
  |     |-- repo.FindLatestValidOTP(email)
  |     |     -> OTPRecord{Hash: "$2a$...", Attempts: 0, MaxAttempts: 3, ExpiresAt: +5min}
  |     |
  |     |-- Check attempts < max (0 < 3 -> OK)
  |     |-- Check not expired (now < expiresAt -> OK)
  |     |-- bcrypt.CompareHashAndPassword(hash, "482910") -> match!
  |     |-- repo.MarkOTPUsed(otpID)
  |     |-- repo.GetEmployeeWithRolesAndPermissions(employeeID)
  |     |     -> EmployeeProfile{ID, FullName, Email, Group, Roles, Permissions}
  |     |
  |     |-- GenerateAccessToken(config, profile) -> "eyJhbG..." (JWT, 15 min)
  |     |-- GenerateRefreshToken() -> "a3f9c2..." (opaque, 64 hex chars)
  |     |-- bcrypt hash refresh token
  |     |-- repo.StoreRefreshToken({Hash, FamilyID, ExpiresAt})
  |     |
  |     |-- Return VerifyResult{AccessToken, RefreshToken, Profile}
  |
  |-- SetTokenCookies(w, accessToken, refreshToken)
  |     -> Set-Cookie: access_token=eyJ...; HttpOnly; Secure; SameSite=Strict; Path=/
  |     -> Set-Cookie: refresh_token=a3f...; HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth
  |
  |-- Respond: 200 {"data": {"employee": {id, full_name, email, group, roles, permissions}}}
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| No OTP exists for email | 401 AUTH_1001 "Invalid credentials" | `pgx.ErrNoRows` -> `ErrOTPNotFound` |
| OTP is expired (>5 min old) | 401 AUTH_1003 "OTP has expired" | Check `time.Now().After(otp.ExpiresAt)` |
| Wrong OTP code entered | 401 AUTH_1001, attempts incremented | `bcrypt.CompareHashAndPassword` returns error |
| 3rd failed attempt | 429 AUTH_1004, OTP permanently dead | Check `attempts >= maxAttempts` before compare |
| OTP already used | 401 AUTH_1001 (not found because query filters is_used=false) | SQL `WHERE is_used = false` |
| OTP was invalidated (superseded) | 401 AUTH_1001 (not found) | SQL `WHERE is_invalidated = false` |
| Employee deactivated between OTP request and verify | Should fail gracefully | GetEmployeeWithRolesAndPermissions checks is_active |
| Very long OTP input (attack) | 400 VAL_2002 | Handler validates `len(input.OTP) != 6` |
| Concurrent verify requests with same OTP | First one wins, second gets "already used" | `MarkOTPUsed` is atomic |

---

## 6. Testing

### How to Verify It Works
- [ ] Code compiles: `go build ./...`
- [ ] Request OTP first (M1-04), note the OTP from server logs
- [ ] Verify with correct OTP -> 200 response with employee profile
- [ ] Response has `Set-Cookie` headers for both `access_token` and `refresh_token`
- [ ] Cookies have `HttpOnly` flag set
- [ ] Access token is a valid JWT (paste at jwt.io to inspect)
- [ ] Refresh token is stored in `refresh_tokens` table (hashed)
- [ ] Wrong OTP -> 401, attempts incremented in DB
- [ ] Expired OTP -> 401 AUTH_1003
- [ ] 3 wrong attempts -> 429 AUTH_1004
- [ ] Used OTP -> cannot be used again

### Test Commands
```bash
# Step 1: Request OTP (check server logs for the OTP code)
curl -X POST http://localhost:8080/api/v1/auth/otp/request \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@company.com"}'

# Step 2: Verify OTP (replace 123456 with actual OTP from logs)
curl -v -X POST http://localhost:8080/api/v1/auth/otp/verify \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@company.com", "otp": "123456"}'
# Look for Set-Cookie headers in the response!

# Step 3: Try wrong OTP
curl -X POST http://localhost:8080/api/v1/auth/otp/verify \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@company.com", "otp": "000000"}'

# Check refresh_tokens table
psql -d hr_suite -c "SELECT id, employee_id, LEFT(token_hash, 20), expires_at, family_id FROM refresh_tokens ORDER BY created_at DESC LIMIT 5;"

# Decode the access token (paste the JWT value from Set-Cookie header)
# Go to https://jwt.io and paste it -- you should see the claims
```

---

## 7. Done Checklist

- [ ] `jwt.go` created with `GenerateAccessToken`, `GenerateRefreshToken`, `SetTokenCookies`
- [ ] Access token contains claims: sub, email, full_name, group, roles, permissions, exp, iat, jti
- [ ] Refresh token is opaque (random hex), NOT a JWT
- [ ] Refresh token stored as bcrypt hash in `refresh_tokens` table with `family_id`
- [ ] Cookies are httpOnly, Secure (configurable), SameSite=Strict
- [ ] Refresh token cookie path is `/api/v1/auth` (not `/`)
- [ ] OTP verification checks: exists -> attempts -> expiry -> bcrypt compare
- [ ] Failed attempts increment the counter in DB
- [ ] Handler maps service errors to correct HTTP status codes and error codes
- [ ] Employee profile with roles and permissions returned in response body
- [ ] Committed: "M1-05: add POST /auth/otp/verify with JWT generation and httpOnly cookies"
- [ ] Updated TRACKER.md
