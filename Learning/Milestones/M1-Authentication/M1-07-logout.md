# Task M1-07: Logout Endpoint

**Type:** API
**Status:** NOT_STARTED
**Depends On:** M1-02 (refresh_tokens table)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Why logout needs to be a server-side action (not just deleting cookies client-side)
- [ ] Cookie clearing via `MaxAge: -1`
- [ ] Why we revoke the refresh token in the DB (not just clear the cookie)

### Resources
- Reference: `Documentation/360_Feedback_Module/06-Auth-RBAC-Design.md` -- Section 3.4 (Logout)
- Reference: `Documentation/10-API-Contracts.md` -- Section 2.4 (POST /auth/logout)

### Self-Check
1. If we only clear cookies on the client, why is the user NOT truly logged out? (Hint: what if someone copied the refresh token?)
2. Why do we revoke the refresh token in the DB AND clear the cookies?
3. Should logout return an error if the refresh token is already revoked/expired?

---

## 2. Scope

### What This Task Produces
- `POST /api/v1/auth/logout` endpoint
- Reads refresh token from cookie, revokes it in DB, clears both cookies
- This is the simplest auth endpoint -- good for reinforcing the handler -> service -> repository pattern

### What This Task Does NOT Do
- No audit logging (that's M1-10)
- Does not revoke ALL sessions (just the current one)

### Files You'll Modify
| Action | File Path | Why |
|--------|-----------|-----|
| MODIFY | `backend/internal/auth/service.go` | Add Logout method |
| MODIFY | `backend/internal/auth/handler.go` | Add HandleLogout |
| MODIFY | `backend/internal/auth/routes.go` | Register logout route |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M1-02 | `refresh_tokens` table |
| M1-05 | Cookie helpers (`ClearTokenCookies`), refresh token hashing |
| M1-06 | `FindRefreshTokenByHash`, `RevokeRefreshToken` repository methods, `HashRefreshToken` |

---

## 4. Implementation Flow

### Step-by-Step
1. **Add service method** -- Logout (find token, revoke it)
2. **Add handler** -- read cookie, call service, clear cookies, respond
3. **Register route** -- POST /auth/logout
4. **Test** -- verify cookies cleared and token revoked

### Service: Logout Method
```go
// Add to internal/auth/service.go

func (s *Service) Logout(ctx context.Context, rawRefreshToken string) error {
    // 1. Hash the token to find it in DB
    tokenHash := HashRefreshToken(rawRefreshToken)

    // 2. Find the token record
    tokenRecord, err := s.repo.FindRefreshTokenByHash(ctx, tokenHash)
    if err != nil {
        if errors.Is(err, pgx.ErrNoRows) {
            // Token not found -- maybe already revoked or expired.
            // This is fine. The user wants to log out, and they effectively are.
            // Don't return an error; just proceed to clear cookies.
            return nil
        }
        return fmt.Errorf("finding refresh token: %w", err)
    }

    // 3. Revoke the token (if not already revoked)
    if tokenRecord.RevokedAt == nil {
        if err := s.repo.RevokeRefreshToken(ctx, tokenRecord.ID); err != nil {
            return fmt.Errorf("revoking refresh token: %w", err)
        }
    }

    return nil
}
```

### Handler: HandleLogout
```go
// Add to internal/auth/handler.go

func (h *Handler) HandleLogout(w http.ResponseWriter, r *http.Request) {
    // 1. Read the refresh token cookie
    cookie, err := r.Cookie("refresh_token")
    if err == nil && cookie.Value != "" {
        // 2. Revoke the token in the database
        //    We don't fail the logout if this errors -- the user still gets logged out
        //    on the client side (cookies cleared). We just log the error.
        if err := h.service.Logout(r.Context(), cookie.Value); err != nil {
            slog.Error("failed to revoke refresh token during logout", "error", err)
            // Don't return an error to the client -- still clear cookies
        }
    }

    // 3. ALWAYS clear cookies, even if there was no token or revocation failed.
    //    This ensures the browser stops sending stale tokens.
    ClearTokenCookies(w, h.jwtConfig)

    // 4. Respond
    common.RespondJSON(w, http.StatusOK, map[string]any{
        "data": map[string]string{
            "message": "Logged out successfully",
        },
    })
}
```

### Route Registration
```go
// Update internal/auth/routes.go

func RegisterRoutes(r chi.Router, h *Handler) {
    r.Route("/auth", func(r chi.Router) {
        r.Post("/otp/request", h.HandleOTPRequest)
        r.Post("/otp/verify", h.HandleOTPVerify)
        r.Post("/refresh", h.HandleRefresh)
        r.Post("/logout", h.HandleLogout) // <-- NEW
    })
}
```

### Functional Flow
```
Client: POST /api/v1/auth/logout  (no body, cookies auto-sent by browser)
  |
  v
Handler.HandleLogout
  |-- r.Cookie("refresh_token") -> "a3f9c2..."
  |-- service.Logout(ctx, "a3f9c2...")
  |     |
  |     v
  |   Service.Logout
  |     |-- HashRefreshToken("a3f9c2...") -> "sha256hash..."
  |     |-- repo.FindRefreshTokenByHash("sha256hash...")
  |     |     -> {ID: "tok-123", RevokedAt: nil}
  |     |-- repo.RevokeRefreshToken("tok-123")
  |     |     -> UPDATE refresh_tokens SET revoked_at = NOW() WHERE id = 'tok-123'
  |     |-- Return nil
  |
  |-- ClearTokenCookies(w)
  |     -> Set-Cookie: access_token=; MaxAge=-1; HttpOnly; ...
  |     -> Set-Cookie: refresh_token=; MaxAge=-1; HttpOnly; ...
  |
  |-- Respond: 200 {"data": {"message": "Logged out successfully"}}
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| No refresh_token cookie | Still return 200, clear cookies anyway | Skip revocation, still clear cookies |
| Token already revoked | Still return 200 | Service checks `RevokedAt`, skips if already revoked |
| Token expired | Still return 200 | Service finds token, revokes it (doesn't matter if expired) |
| Token not found in DB | Still return 200 | Service returns nil on ErrNoRows |
| Database error during revocation | Still return 200, log error server-side | Handler logs error but still clears cookies |
| User calls logout twice | Second call: token not found (already revoked), still 200 | Idempotent -- multiple logouts are fine |
| Access token still valid after logout | It will expire in <15 min naturally | Access tokens are stateless JWTs; we can't revoke them. This is acceptable for 15-min tokens. |

---

## 6. Testing

### How to Verify It Works
- [ ] Code compiles: `go build ./...`
- [ ] Login first (M1-04 + M1-05) to get cookies
- [ ] Call logout -> 200 response
- [ ] Response has `Set-Cookie` headers with `MaxAge=-1` for both cookies
- [ ] Refresh token marked `revoked_at` in DB
- [ ] Calling logout again -> still 200 (idempotent)
- [ ] After logout, calling refresh -> 401 (token revoked)

### Test Commands
```bash
# Step 1: Login to get cookies
curl -c cookies.txt -X POST http://localhost:8080/api/v1/auth/otp/verify \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@company.com", "otp": "123456"}'

# Step 2: Logout
curl -v -b cookies.txt -c cookies.txt -X POST http://localhost:8080/api/v1/auth/logout
# Check for Set-Cookie headers with MaxAge=0 or expires in the past

# Step 3: Try to refresh after logout (should fail)
curl -b cookies.txt -X POST http://localhost:8080/api/v1/auth/refresh
# Should return 401

# Step 4: Verify token is revoked in DB
psql -d hr_suite -c "SELECT id, revoked_at FROM refresh_tokens ORDER BY created_at DESC LIMIT 5;"

# Step 5: Logout again (should still work -- idempotent)
curl -v -X POST http://localhost:8080/api/v1/auth/logout
# Should return 200 even without cookies
```

---

## 7. Done Checklist

- [ ] Service.Logout finds and revokes the refresh token
- [ ] Logout never returns an error to the client (always 200)
- [ ] Cookies always cleared, even if token revocation fails
- [ ] Idempotent: multiple logouts don't cause errors
- [ ] DB errors logged server-side but don't affect the response
- [ ] Route registered: `POST /auth/logout`
- [ ] After logout, refresh endpoint returns 401
- [ ] Committed: "M1-07: add POST /auth/logout with token revocation and cookie clearing"
- [ ] Updated TRACKER.md
