# Task M1-09: Auth Middleware for Protected Routes

**Type:** API
**Status:** NOT_STARTED
**Depends On:** M1-05 (OTP verify with JWT generation)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Go `context.Context` -- how to store and retrieve values from the request context
- [ ] `context.WithValue` -- setting user info in context so downstream handlers can access it
- [ ] JWT parsing and validation with `golang-jwt/jwt/v5`
- [ ] Chi middleware pattern -- a function that takes `http.Handler` and returns `http.Handler`
- [ ] Difference between authentication (who are you?) and authorization (what can you do?)

### Resources
- Read `Concepts/01-Go-Fundamentals.md` -- Section 6 (Context)
- Read `Concepts/04-Authentication-JWT.md` -- Middleware section
- [Go Context Package](https://pkg.go.dev/context) -- focus on `WithValue` (5 min)
- [Chi middleware examples](https://github.com/go-chi/chi/blob/master/middleware/logger.go) -- study one built-in middleware (5 min)
- Reference: `Documentation/360_Feedback_Module/06-Auth-RBAC-Design.md` -- Section 5 (Middleware)
- Reference: `Documentation/09-Go-Project-Structure.md` -- Middleware section

### Self-Check
1. Why do we use `context.WithValue` instead of global variables or request headers to pass user info?
2. What happens if a JWT signature is invalid? What if the token is expired?
3. Should the auth middleware return 401 or 403 when the token is missing? When it's expired?
4. Why do we define a custom context key type instead of using a plain string?

---

## 2. Scope

### What This Task Produces
- Auth middleware that extracts and validates the JWT access token from cookies
- Stores user claims (user_id, email, roles, permissions) in the request context
- Helper functions to retrieve user info from context in handlers
- 401 Unauthorized response for missing, invalid, or expired tokens
- `RequirePermission` middleware for authorization (checks specific permissions)

### What This Task Does NOT Do
- Does not handle refresh token rotation (that's M1-06, already done)
- Does not handle login/logout (those are public endpoints)
- Does not add RBAC role management (that's a later milestone)

### Files You'll Create/Modify
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/internal/auth/middleware.go` | Auth and permission middleware |
| CREATE | `backend/internal/auth/context.go` | Context key types and helper functions |
| MODIFY | `backend/internal/auth/routes.go` | Apply middleware to protected route groups |
| MODIFY | `backend/cmd/server/main.go` | Show how to use middleware on route groups |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M1-05 | JWT generation with `AccessTokenClaims`, `jwt.go` with signing key config |
| M0-07 | `RespondError` for 401/403 responses |
| M0-08 | Middleware stack pattern, chi middleware conventions |

### Packages
| Package | Install | Purpose |
|---------|---------|---------|
| `github.com/golang-jwt/jwt/v5` | Already installed (M1-05) | JWT parsing and validation |

---

## 4. Implementation Flow

### Step-by-Step
1. **Define context key type and helpers** -- type-safe context values
2. **Create auth middleware** -- extract cookie, parse JWT, validate, store in context
3. **Create permission middleware** -- check if user has required permission
4. **Create context helper functions** -- `UserFromContext`, `PermissionsFromContext`
5. **Apply to protected routes** -- show grouping of public vs protected routes
6. **Test** -- access protected route with and without valid token

### Context Keys and Helpers
```go
// internal/auth/context.go
package auth

import (
    "context"
)

// contextKey is a custom type for context keys.
// We use a custom type (not string) to avoid collisions with other packages
// that might also use string keys in context.
type contextKey string

const (
    // userContextKey stores the authenticated user's claims in the request context
    userContextKey contextKey = "auth_user"
)

// AuthUser represents the authenticated user extracted from the JWT.
// This is what handlers receive from the context -- NOT the raw JWT claims.
type AuthUser struct {
    ID           string
    Email        string
    FullName     string
    Group        string
    Roles        []string
    Permissions  []string
    DepartmentID string
}

// ContextWithUser stores the AuthUser in the context.
// Called by the auth middleware after JWT validation.
func ContextWithUser(ctx context.Context, user *AuthUser) context.Context {
    return context.WithValue(ctx, userContextKey, user)
}

// UserFromContext retrieves the AuthUser from the context.
// Returns nil if no user is in the context (unauthenticated request).
//
// Usage in any handler:
//
//	user := auth.UserFromContext(r.Context())
//	if user == nil { /* should not happen if auth middleware is applied */ }
//	fmt.Println(user.Email)
func UserFromContext(ctx context.Context) *AuthUser {
    user, ok := ctx.Value(userContextKey).(*AuthUser)
    if !ok {
        return nil
    }
    return user
}

// HasPermission checks if the AuthUser has a specific permission.
//
// Usage:
//
//	if auth.HasPermission(user, "employees.create") { ... }
func HasPermission(user *AuthUser, permission string) bool {
    for _, p := range user.Permissions {
        if p == permission {
            return true
        }
    }
    return false
}
```

### Auth Middleware (Authentication)
```go
// internal/auth/middleware.go
package auth

import (
    "log/slog"
    "net/http"
    "strings"

    "backend/internal/common"
    "github.com/golang-jwt/jwt/v5"
)

// Authenticate is middleware that validates the JWT access token from cookies.
// If valid, it stores the user's claims in the request context.
// If invalid or missing, it returns 401 Unauthorized.
//
// Apply this to any route group that requires authentication:
//
//	r.Group(func(r chi.Router) {
//	    r.Use(auth.Authenticate(jwtConfig))
//	    r.Get("/employees", employeeHandler.List)
//	})
func Authenticate(config JWTConfig) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // 1. Extract the access_token cookie
            cookie, err := r.Cookie("access_token")
            if err != nil {
                common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1001", "Authentication required")
                return
            }

            if cookie.Value == "" {
                common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1001", "Authentication required")
                return
            }

            // 2. Parse and validate the JWT
            //    jwt.Parse does three things:
            //    a) Decodes the base64 header and payload
            //    b) Verifies the signature using our signing key
            //    c) Checks the "exp" claim (token expiry)
            token, err := jwt.ParseWithClaims(cookie.Value, &AccessTokenClaims{},
                func(token *jwt.Token) (interface{}, error) {
                    // This function provides the key for signature verification.
                    // We check the signing method to prevent algorithm confusion attacks.
                    if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
                        return nil, fmt.Errorf("unexpected signing method: %v", token.Header["alg"])
                    }
                    return config.SigningKey, nil
                },
            )

            if err != nil {
                // Distinguish between expired and other errors for better UX
                if strings.Contains(err.Error(), "token is expired") {
                    common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1003",
                        "Token expired. Please refresh your session.")
                    return
                }
                slog.Warn("invalid JWT", "error", err)
                common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1001", "Invalid authentication token")
                return
            }

            // 3. Extract claims from the validated token
            claims, ok := token.Claims.(*AccessTokenClaims)
            if !ok || !token.Valid {
                common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1001", "Invalid token claims")
                return
            }

            // 4. Build the AuthUser from claims and store in context
            authUser := &AuthUser{
                ID:           claims.Subject,
                Email:        claims.Email,
                FullName:     claims.FullName,
                Group:        claims.Group,
                Roles:        claims.Roles,
                Permissions:  claims.Permissions,
                DepartmentID: claims.DepartmentID,
            }

            // 5. Store in context and continue to the next handler
            ctx := ContextWithUser(r.Context(), authUser)
            next.ServeHTTP(w, r.WithContext(ctx))
        })
    }
}
```

### Permission Middleware (Authorization)
```go
// Add to internal/auth/middleware.go

// RequirePermission is middleware that checks if the authenticated user
// has a specific permission. Must be used AFTER Authenticate middleware.
//
// Usage:
//
//	r.With(auth.RequirePermission("employees.create")).Post("/employees", handler.Create)
//	r.With(auth.RequirePermission("cycles.launch")).Post("/cycles/{id}/launch", handler.Launch)
func RequirePermission(permission string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Get the user from context (set by Authenticate middleware)
            user := UserFromContext(r.Context())
            if user == nil {
                // This should never happen if Authenticate middleware is applied first.
                // If it does, it's a developer error (forgot to add auth middleware).
                common.RespondError(w, r, http.StatusUnauthorized, "AUTH_1001", "Authentication required")
                return
            }

            // Check if the user has the required permission
            if !HasPermission(user, permission) {
                slog.Warn("permission denied",
                    "user_id", user.ID,
                    "email", user.Email,
                    "required", permission,
                    "has", user.Permissions,
                )
                common.RespondError(w, r, http.StatusForbidden, "AUTH_1007",
                    "You do not have permission to perform this action")
                return
            }

            next.ServeHTTP(w, r)
        })
    }
}
```

### Route Organization Example
```go
// In cmd/server/main.go or internal/auth/routes.go
// This shows how to organize public vs protected routes.

r.Route("/api/v1", func(r chi.Router) {
    // === PUBLIC ROUTES (no auth required) ===
    r.Group(func(r chi.Router) {
        r.Post("/auth/otp/request", authHandler.HandleOTPRequest)
        r.Post("/auth/otp/verify", authHandler.HandleOTPVerify)
        r.Post("/auth/refresh", authHandler.HandleRefresh)
    })

    // === PROTECTED ROUTES (auth required) ===
    r.Group(func(r chi.Router) {
        r.Use(auth.Authenticate(jwtConfig)) // <-- Every route below requires a valid JWT

        // Auth endpoints that need authentication
        r.Post("/auth/logout", authHandler.HandleLogout)

        // Employee endpoints (each has its own permission check)
        r.Route("/employees", func(r chi.Router) {
            r.With(auth.RequirePermission("employees.read")).Get("/", employeeHandler.List)
            r.With(auth.RequirePermission("employees.create")).Post("/", employeeHandler.Create)
            r.With(auth.RequirePermission("employees.read")).Get("/{id}", employeeHandler.GetByID)
            r.With(auth.RequirePermission("employees.update")).Put("/{id}", employeeHandler.Update)
        })
    })
})
```

### Using AuthUser in a Handler
```go
// Example: any handler behind the Authenticate middleware can do this

func (h *EmployeeHandler) List(w http.ResponseWriter, r *http.Request) {
    // Get the authenticated user from context
    user := auth.UserFromContext(r.Context())

    // user is guaranteed non-nil because Authenticate middleware runs first
    slog.Info("listing employees", "requested_by", user.ID, "email", user.Email)

    // Use user.ID for audit logging
    // Use user.DepartmentID for scoped queries (HOD sees only their department)
    // Use user.Group for conditional logic (IC vs HOD dashboard)
}
```

### Functional Flow
```
Client: GET /api/v1/employees  (access_token cookie auto-sent by browser)
  |
  v
Authenticate Middleware
  |-- r.Cookie("access_token") -> "eyJhbGci..."
  |-- jwt.ParseWithClaims("eyJhbGci...", signingKey)
  |     |-- Decode header + payload
  |     |-- Verify HMAC-SHA256 signature -> valid!
  |     |-- Check exp claim -> not expired!
  |     |-- Return claims: {sub: "uuid", email: "john@co.com", permissions: [...]}
  |
  |-- Build AuthUser{ID: "uuid", Email: "john@co.com", Permissions: [...]}
  |-- ctx = ContextWithUser(ctx, authUser)
  |-- next.ServeHTTP(w, r.WithContext(ctx))
        |
        v
      RequirePermission("employees.read") Middleware
        |-- user = UserFromContext(ctx) -> AuthUser
        |-- HasPermission(user, "employees.read") -> true!
        |-- next.ServeHTTP(w, r)
              |
              v
            EmployeeHandler.List
              |-- user := auth.UserFromContext(r.Context())
              |-- // do work with user.ID, user.DepartmentID, etc.
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| No access_token cookie | 401 AUTH_1001 "Authentication required" | `r.Cookie()` returns error |
| Token with invalid signature | 401 AUTH_1001 "Invalid authentication token" | `jwt.Parse` returns error |
| Token expired (<15 min TTL) | 401 AUTH_1003 "Token expired" | `jwt.Parse` detects expired `exp` claim |
| Token signed with wrong algorithm | 401 | Signing method check in key function |
| Token from a different application | 401 | Different signing key = invalid signature |
| User has auth but not specific permission | 403 AUTH_1007 "You do not have permission" | `RequirePermission` middleware |
| RequirePermission without Authenticate | 401 (user is nil in context) | Nil check on `UserFromContext` |
| JWT claims modified (tampered) | 401 (signature verification fails) | HMAC signature prevents tampering |
| Empty permissions array in JWT | 403 for any permission check | `HasPermission` iterates empty slice, returns false |
| Multiple roles with overlapping permissions | Works fine -- permissions is a flat deduplicated list | JWT contains merged permissions from all roles |

---

## 6. Testing

### How to Verify It Works
- [ ] Code compiles: `go build ./...`
- [ ] Login (M1-04 + M1-05) to get a valid access_token cookie
- [ ] Access a protected endpoint with the cookie -> 200 success
- [ ] Access the same endpoint without the cookie -> 401
- [ ] Wait 15 minutes (or set short TTL for testing) -> 401 AUTH_1003 (expired)
- [ ] Access an endpoint that requires a permission the user doesn't have -> 403
- [ ] Handler can read `auth.UserFromContext(r.Context())` and get the user

### Test Commands
```bash
# Step 1: Login to get cookies
curl -c cookies.txt -X POST http://localhost:8080/api/v1/auth/otp/verify \
  -H "Content-Type: application/json" \
  -d '{"email": "admin@company.com", "otp": "123456"}'

# Step 2: Access a protected endpoint (add a temporary test route)
curl -b cookies.txt http://localhost:8080/api/v1/me
# Should return user info from context

# Step 3: Access without cookie
curl http://localhost:8080/api/v1/me
# Should return 401

# Step 4: Access with tampered token
curl --cookie "access_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ0YW1wZXJlZCJ9.invalid" \
  http://localhost:8080/api/v1/me
# Should return 401
```

### Temporary Test Route (Add During Development)
```go
// Add to main.go for testing, remove later
r.Group(func(r chi.Router) {
    r.Use(auth.Authenticate(jwtConfig))
    r.Get("/api/v1/me", func(w http.ResponseWriter, r *http.Request) {
        user := auth.UserFromContext(r.Context())
        common.RespondJSON(w, 200, map[string]any{"data": user})
    })
})
```

---

## 7. Done Checklist

- [ ] `context.go` with custom key type, `AuthUser` struct, `ContextWithUser`, `UserFromContext`, `HasPermission`
- [ ] `middleware.go` with `Authenticate` and `RequirePermission` middleware
- [ ] `Authenticate` extracts JWT from cookie, validates signature + expiry, stores user in context
- [ ] `RequirePermission` checks for a specific permission string, returns 403 if missing
- [ ] Expired token returns 401 with AUTH_1003 (distinct from invalid token)
- [ ] Invalid/missing token returns 401 with AUTH_1001
- [ ] Missing permission returns 403 with AUTH_1007
- [ ] Route organization demonstrates public vs protected groups
- [ ] Temporary `/api/v1/me` test route works with cookie
- [ ] Committed: "M1-09: add auth middleware (JWT validation) and permission middleware"
- [ ] Updated TRACKER.md
