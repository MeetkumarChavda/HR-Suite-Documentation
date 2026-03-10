# Task M1-06: Token Refresh Endpoint

**Type:** API
**Status:** NOT_STARTED
**Depends On:** M1-02 (refresh_tokens table)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Token rotation -- why the old refresh token is revoked every time a new one is issued
- [ ] Token families -- how `family_id` groups all tokens from one login session
- [ ] Theft detection -- if a revoked token is reused, someone stole it; revoke the ENTIRE family
- [ ] Reading cookies from HTTP requests in Go (`r.Cookie("name")`)
- [ ] SHA-256 hashing for fast token lookup (bcrypt is too slow for this)

### Resources
- Read `Concepts/04-Authentication-JWT.md` -- Token rotation section
- [Auth0: What Are Refresh Tokens](https://auth0.com/blog/refresh-tokens-what-are-they-and-when-to-use-them/) (10 min)
- Reference: `Documentation/360_Feedback_Module/06-Auth-RBAC-Design.md` -- Section 3.2-3.3 (Token Lifecycle, Token Refresh)
- Reference: `Documentation/10-API-Contracts.md` -- Section 2.3 (POST /auth/refresh)

### Self-Check
1. Why do we rotate refresh tokens (issue a new one on every refresh) instead of reusing the same one?
2. What is a token family? Draw the chain: Login -> Token A -> Refresh -> Token B -> Refresh -> Token C. What is the family_id?
3. If Token A (already revoked) is used again, what should happen? Why is this important?
4. Why use SHA-256 (fast hash) for refresh token lookup instead of bcrypt (slow hash)?

---

## 2. Scope

### What This Task Produces
- `POST /api/v1/auth/refresh` endpoint
- Reads refresh token from httpOnly cookie
- Validates token: exists in DB, not revoked, not expired
- Theft detection: if a revoked token is reused, revoke ALL tokens in that family
- Issues new access + refresh token pair
- Revokes the old refresh token

### What This Task Does NOT Do
- No audit logging (that's M1-10)
- No rate limiting on refresh (not needed -- it's cookie-based, not user-input)

### Files You'll Create/Modify
| Action | File Path | Why |
|--------|-----------|-----|
| MODIFY | `backend/internal/auth/repository.go` | Add FindRefreshTokenByHash, RevokeRefreshToken, RevokeTokenFamily |
| MODIFY | `backend/internal/auth/service.go` | Add RefreshTokens method |
| MODIFY | `backend/internal/auth/handler.go` | Add HandleRefresh |
| MODIFY | `backend/internal/auth/routes.go` | Register refresh route |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M1-02 | `refresh_tokens` table with family_id column |
| M1-05 | JWT generation, cookie helpers, refresh token storage |
| M0-07 | Error response helpers |

---

## 4. Implementation Flow

### Step-by-Step
1. **Add repository methods** -- find refresh token by hash, revoke single token, revoke entire family
2. **Add service method** -- RefreshTokens with theft detection logic
3. **Add handler** -- read cookie, call service, set new cookies
4. **Register route** -- POST /auth/refresh
5. **Test** -- use cookies from M1-05 verify response

### Important Design Decision: SHA-256 vs Bcrypt for Refresh Tokens

In M1-05, we used bcrypt to hash refresh tokens before storing. However, bcrypt is intentionally slow (~100ms per comparison), which makes it impractical for token lookup. For refresh tokens, we need to:

1. Hash the token from the cookie
2. Look it up in the DB by hash

So we should use SHA-256 (fast, deterministic) for refresh tokens, not bcrypt. Update M1-05 to use SHA-256 for refresh token hashing if you used bcrypt there.

```go
// internal/auth/jwt.go -- add this helper
import "crypto/sha256"

func HashRefreshToken(token string) string {
    hash := sha256.Sum256([]byte(token))
    return hex.EncodeToString(hash[:])
}
```

### Repository Additions
```go
// Add to internal/auth/repository.go

type RefreshTokenRecord struct {
    ID         string
    EmployeeID string
    TokenHash  string
    ExpiresAt  time.Time
    RevokedAt  *time.Time // nil if not revoked
    FamilyID   string
    IPAddress  string
    UserAgent  string
}

// Add to Repository interface:
//   FindRefreshTokenByHash(ctx context.Context, tokenHash string) (*RefreshTokenRecord, error)
//   RevokeRefreshToken(ctx context.Context, tokenID string) error
//   RevokeTokenFamily(ctx context.Context, familyID string) error

func (r *pgRepository) FindRefreshTokenByHash(ctx context.Context, tokenHash string) (*RefreshTokenRecord, error) {
    var rt RefreshTokenRecord
    err := r.db.QueryRow(ctx,
        `SELECT id, employee_id, token_hash, expires_at, revoked_at, family_id, ip_address, user_agent
         FROM refresh_tokens
         WHERE token_hash = $1`,
        tokenHash,
    ).Scan(&rt.ID, &rt.EmployeeID, &rt.TokenHash, &rt.ExpiresAt,
        &rt.RevokedAt, &rt.FamilyID, &rt.IPAddress, &rt.UserAgent)
    if err != nil {
        return nil, err
    }
    return &rt, nil
}

func (r *pgRepository) RevokeRefreshToken(ctx context.Context, tokenID string) error {
    _, err := r.db.Exec(ctx,
        `UPDATE refresh_tokens SET revoked_at = NOW() WHERE id = $1`,
        tokenID,
    )
    return err
}

// RevokeTokenFamily revokes ALL tokens in a family.
// This is the nuclear option -- used when theft is detected.
func (r *pgRepository) RevokeTokenFamily(ctx context.Context, familyID string) error {
    _, err := r.db.Exec(ctx,
        `UPDATE refresh_tokens SET revoked_at = NOW()
         WHERE family_id = $1 AND revoked_at IS NULL`,
        familyID,
    )
    return err
}
```

### Service: RefreshTokens Method
```go
// Add to internal/auth/service.go

var (
    ErrRefreshTokenNotFound = errors.New("refresh token not found")
    ErrRefreshTokenRevoked  = errors.New("refresh token has been revoked")
    ErrRefreshTokenExpired  = errors.New("refresh token has expired")
    ErrTokenFamilyRevoked   = errors.New("token family revoked due to theft detection")
)

func (s *Service) RefreshTokens(ctx context.Context, rawRefreshToken, ipAddress, userAgent string) (*VerifyResult, error) {
    // 1. Hash the raw token to look it up in the DB
    tokenHash := HashRefreshToken(rawRefreshToken)

    // 2. Find the token record
    tokenRecord, err := s.repo.FindRefreshTokenByHash(ctx, tokenHash)
    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            return nil, ErrRefreshTokenNotFound
        }
        return nil, fmt.Errorf("finding refresh token: %w", err)
    }

    // 3. THEFT DETECTION: If the token was already revoked, someone is reusing a stolen token!
    //    Revoke the ENTIRE family to protect the user.
    if tokenRecord.RevokedAt != nil {
        slog.Warn("SECURITY: Reuse of revoked refresh token detected!",
            "family_id", tokenRecord.FamilyID,
            "employee_id", tokenRecord.EmployeeID,
            "ip", ipAddress,
        )
        // Revoke ALL tokens in this family -- the real user will be logged out too,
        // but that's better than letting the attacker stay logged in.
        _ = s.repo.RevokeTokenFamily(ctx, tokenRecord.FamilyID)
        return nil, ErrTokenFamilyRevoked
    }

    // 4. Check expiry
    if time.Now().After(tokenRecord.ExpiresAt) {
        return nil, ErrRefreshTokenExpired
    }

    // 5. Revoke the current token (it's been used, issue a new one)
    if err := s.repo.RevokeRefreshToken(ctx, tokenRecord.ID); err != nil {
        return nil, fmt.Errorf("revoking old token: %w", err)
    }

    // 6. Get employee profile (roles/permissions may have changed since login)
    profile, err := s.repo.GetEmployeeWithRolesAndPermissions(ctx, tokenRecord.EmployeeID)
    if err != nil {
        return nil, fmt.Errorf("getting employee profile: %w", err)
    }

    // 7. Generate new access token (with fresh permissions from DB)
    accessToken, err := GenerateAccessToken(s.jwtConfig, *profile)
    if err != nil {
        return nil, fmt.Errorf("generating access token: %w", err)
    }

    // 8. Generate new refresh token
    newRefreshToken, err := GenerateRefreshToken()
    if err != nil {
        return nil, fmt.Errorf("generating refresh token: %w", err)
    }

    // 9. Store the new refresh token with the SAME family_id
    //    This maintains the chain: Login -> Token1 -> Token2 -> Token3
    //    All share the same family_id.
    newTokenHash := HashRefreshToken(newRefreshToken)
    if err := s.repo.StoreRefreshToken(ctx, StoreRefreshTokenParams{
        ID:         uuid.New().String(),
        EmployeeID: tokenRecord.EmployeeID,
        TokenHash:  newTokenHash,
        ExpiresAt:  time.Now().Add(s.jwtConfig.RefreshTokenTTL),
        IPAddress:  ipAddress,
        UserAgent:  userAgent,
        FamilyID:   tokenRecord.FamilyID, // SAME family!
    }); err != nil {
        return nil, fmt.Errorf("storing new refresh token: %w", err)
    }

    return &VerifyResult{
        AccessToken:  accessToken,
        RefreshToken: newRefreshToken,
        Profile:      *profile,
    }, nil
}
```

### Handler: HandleRefresh
```go
// Add to internal/auth/handler.go

func (h *Handler) HandleRefresh(w http.ResponseWriter, r *http.Request) {
    // 1. Read the refresh token from the cookie
    //    Remember: the cookie is httpOnly, so JavaScript can't read it.
    //    The browser sends it automatically on requests to /api/v1/auth/*.
    cookie, err := r.Cookie("refresh_token")
    if err != nil {
        common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1005", "No refresh token provided")
        return
    }

    if cookie.Value == "" {
        common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1005", "Empty refresh token")
        return
    }

    // 2. Call the service
    result, err := h.service.RefreshTokens(r.Context(), cookie.Value, r.RemoteAddr, r.UserAgent())
    if err != nil {
        switch {
        case errors.Is(err, ErrRefreshTokenNotFound):
            common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1005", "Invalid refresh token")
        case errors.Is(err, ErrRefreshTokenExpired):
            // Clear the stale cookies so the browser stops sending them
            ClearTokenCookies(w, h.jwtConfig)
            common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1005", "Session expired. Please log in again.")
        case errors.Is(err, ErrTokenFamilyRevoked):
            ClearTokenCookies(w, h.jwtConfig)
            common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1006", "Session invalidated for security. Please log in again.")
        default:
            slog.Error("token refresh failed", "error", err)
            common.RespondError(w, r, http.StatusInternalServerError, "SYS_5001", "Unable to process request")
        }
        return
    }

    // 3. Set new cookies
    SetTokenCookies(w, h.jwtConfig, result.AccessToken, result.RefreshToken)

    // 4. Respond
    common.RespondJSON(w, http.StatusOK, map[string]any{
        "data": map[string]string{
            "message": "Tokens refreshed",
        },
    })
}
```

### Cookie Clearing Helper
```go
// Add to internal/auth/jwt.go

// ClearTokenCookies removes both auth cookies by setting MaxAge to -1.
// The browser will delete cookies with a negative MaxAge.
func ClearTokenCookies(w http.ResponseWriter, config JWTConfig) {
    http.SetCookie(w, &http.Cookie{
        Name:     "access_token",
        Value:    "",
        Path:     "/",
        Domain:   config.CookieDomain,
        MaxAge:   -1, // tells the browser to delete this cookie
        HttpOnly: true,
        Secure:   config.CookieSecure,
        SameSite: http.SameSiteStrictMode,
    })
    http.SetCookie(w, &http.Cookie{
        Name:     "refresh_token",
        Value:    "",
        Path:     "/api/v1/auth",
        Domain:   config.CookieDomain,
        MaxAge:   -1,
        HttpOnly: true,
        Secure:   config.CookieSecure,
        SameSite: http.SameSiteStrictMode,
    })
}
```

### Functional Flow
```
Client: POST /api/v1/auth/refresh  (no body, refresh_token cookie auto-sent by browser)
  |
  v
Handler.HandleRefresh
  |-- r.Cookie("refresh_token") -> "a3f9c2..."
  |-- service.RefreshTokens(ctx, "a3f9c2...", ip, ua)
  |     |
  |     v
  |   Service.RefreshTokens
  |     |-- HashRefreshToken("a3f9c2...") -> "sha256hash..."
  |     |-- repo.FindRefreshTokenByHash("sha256hash...")
  |     |     -> {ID, EmployeeID, FamilyID: "fam-123", RevokedAt: nil, ExpiresAt: +7days}
  |     |
  |     |-- Is it revoked? NO -> continue
  |     |   (If YES -> THEFT! Revoke entire family fam-123, return error)
  |     |
  |     |-- Is it expired? NO -> continue
  |     |
  |     |-- repo.RevokeRefreshToken(tokenID)  // mark old token as used
  |     |-- repo.GetEmployeeWithRolesAndPermissions(employeeID)
  |     |     -> Fresh profile with current roles/permissions
  |     |
  |     |-- GenerateAccessToken(config, profile) -> new JWT
  |     |-- GenerateRefreshToken() -> new opaque token
  |     |-- repo.StoreRefreshToken({FamilyID: "fam-123", ...})  // SAME family
  |     |
  |     |-- Return VerifyResult{newAccessToken, newRefreshToken, profile}
  |
  |-- SetTokenCookies(w, newAccessToken, newRefreshToken)
  |-- Respond: 200 {"data": {"message": "Tokens refreshed"}}
```

### Theft Detection Scenario
```
Normal flow:
  Login -> Token A (family: fam-1)
  Refresh with Token A -> Token A revoked, Token B issued (family: fam-1)
  Refresh with Token B -> Token B revoked, Token C issued (family: fam-1)

Theft scenario:
  Attacker steals Token A (before user refreshes)
  User refreshes with Token A -> Token A revoked, Token B issued
  Attacker tries Token A -> Token A is REVOKED!
    -> THEFT DETECTED
    -> Revoke ALL tokens in family fam-1 (including Token B)
    -> Both user and attacker are logged out
    -> User must re-login (safe), attacker is blocked
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| No refresh_token cookie | 401 AUTH_1005 | `r.Cookie()` returns `http.ErrNoCookie` |
| Token not found in DB | 401 AUTH_1005 | `pgx.ErrNoRows` from FindRefreshTokenByHash |
| Token already revoked (theft!) | 401 AUTH_1006, entire family revoked | Check `RevokedAt != nil`, call `RevokeTokenFamily` |
| Token expired (>7 days) | 401 AUTH_1005, cookies cleared | Check `time.Now().After(expiresAt)` |
| Employee deactivated since login | Error from GetEmployeeWithRolesAndPermissions | Service returns error, handler returns 401 |
| Employee's roles changed since login | New access token has UPDATED permissions | Fresh profile loaded from DB on every refresh |
| Concurrent refresh requests | Race condition: both try to use same token | Second request finds token revoked -> theft detection fires. This is a known edge case. Mitigation: frontend should use a mutex to ensure only one refresh at a time. |
| DB error during revocation | 500 | Service wraps and returns error |

---

## 6. Testing

### How to Verify It Works
- [ ] Code compiles: `go build ./...`
- [ ] Login (M1-04 + M1-05) to get initial cookies
- [ ] Call refresh endpoint -> get new cookies
- [ ] Old refresh token is marked `revoked_at` in DB
- [ ] New refresh token stored with same `family_id`
- [ ] New access token has fresh permissions from DB
- [ ] Using revoked token returns 401 AUTH_1006 and revokes entire family
- [ ] Expired token returns 401 AUTH_1005 and clears cookies
- [ ] No cookie returns 401

### Test Commands
```bash
# Step 1: Login to get cookies (save them to a cookie jar)
curl -c cookies.txt -X POST http://localhost:8080/api/v1/auth/otp/request \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@company.com"}'

# (get OTP from server logs)
curl -c cookies.txt -X POST http://localhost:8080/api/v1/auth/otp/verify \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@company.com", "otp": "123456"}'

# Step 2: Refresh (browser sends cookies automatically; curl needs -b flag)
curl -b cookies.txt -c cookies.txt -X POST http://localhost:8080/api/v1/auth/refresh

# Step 3: Try the OLD refresh token again (should trigger theft detection)
# (save the old refresh token value before step 2)
curl -v --cookie "refresh_token=OLD_TOKEN_VALUE" \
  -X POST http://localhost:8080/api/v1/auth/refresh

# Check token family in DB
psql -d hr_suite -c "SELECT id, family_id, LEFT(token_hash, 15), revoked_at FROM refresh_tokens ORDER BY created_at DESC LIMIT 10;"
```

---

## 7. Done Checklist

- [ ] `HashRefreshToken` uses SHA-256 (not bcrypt) for fast lookup
- [ ] `ClearTokenCookies` helper added to jwt.go
- [ ] FindRefreshTokenByHash, RevokeRefreshToken, RevokeTokenFamily in repository
- [ ] Theft detection: revoked token reuse -> revoke entire family + log security warning
- [ ] New refresh token uses SAME family_id as the old one
- [ ] Fresh employee profile loaded from DB on every refresh (picks up role changes)
- [ ] Expired/invalid tokens -> cookies cleared from browser
- [ ] Handler reads refresh_token from cookie (not request body)
- [ ] Committed: "M1-06: add POST /auth/refresh with token rotation and theft detection"
- [ ] Updated TRACKER.md
