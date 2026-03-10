# Task M1-08: Rate Limiting for Auth Endpoints

**Type:** API
**Status:** NOT_STARTED
**Depends On:** M1-04 (OTP request endpoint)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Rate limiting algorithms: fixed window, sliding window, token bucket -- understand the tradeoffs
- [ ] Sliding window counter -- what we'll implement (good balance of accuracy and simplicity)
- [ ] Go concurrency primitives: `sync.Mutex` (protects shared data from concurrent access)
- [ ] Go maps for in-memory storage (no Redis needed at our scale of ~400 users)
- [ ] HTTP 429 Too Many Requests status code and `Retry-After` header
- [ ] Why rate limiting is per-email AND per-IP (different attack vectors)

### Resources
- Read `Concepts/07-System-Design-Basics.md` -- Section 8 (Rate Limiting)
- [Rate Limiting Fundamentals](https://blog.bytebytego.com/p/rate-limiting-fundamentals) -- ByteByteGo (10 min)
- [Go sync.Mutex tutorial](https://gobyexample.com/mutexes) -- Go by Example (5 min)
- Reference: `Documentation/360_Feedback_Module/06-Auth-RBAC-Design.md` -- Section 2.3 (Rate Limiting)

### Self-Check
1. What's the difference between fixed window and sliding window rate limiting? Why is sliding window better?
2. Why do we need per-email AND per-IP limits? What attack does each prevent?
3. Why use `sync.Mutex` instead of just a regular map? What happens without it?
4. Why is in-memory rate limiting acceptable for this project? When would you need Redis?
5. What should the `Retry-After` header contain?

---

## 2. Scope

### What This Task Produces
- In-memory sliding window rate limiter
- Three rate limit rules:
  - **5 OTP requests per email per hour** (prevents spamming one user)
  - **20 OTP requests per IP per hour** (prevents distributed attacks from one IP)
  - **3 verification attempts per OTP** (already handled in M1-05 via DB, but we add IP-level limits here)
- Rate limiter middleware for auth endpoints
- Proper 429 response with `Retry-After` header
- Automatic cleanup of expired entries (prevents memory leak)

### What This Task Does NOT Do
- No Redis or distributed rate limiting (not needed for ~400 users)
- No global circuit breaker (future enhancement)
- No persistence across server restarts (acceptable for Phase 1)

### Files You'll Create/Modify
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/internal/auth/ratelimit.go` | Sliding window rate limiter implementation |
| MODIFY | `backend/internal/auth/handler.go` | Check rate limits before processing OTP request |
| MODIFY | `backend/internal/auth/routes.go` | Apply rate limit middleware |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M1-04 | OTP request handler to protect |
| M0-07 | Error response helpers (RespondError) |
| M0-08 | Middleware pattern (Recovery, Logger) |

---

## 4. Implementation Flow

### Step-by-Step
1. **Implement sliding window counter** -- in-memory with sync.Mutex
2. **Create rate limiter struct** -- configurable limits, time windows
3. **Add cleanup goroutine** -- periodically remove expired entries
4. **Integrate with OTP request handler** -- check limits before processing
5. **Add 429 response with Retry-After** -- tell client when to try again
6. **Test** -- rapid-fire requests, verify 429 after limit

### Sliding Window Rate Limiter
```go
// internal/auth/ratelimit.go
package auth

import (
    "sync"
    "time"
)

// RateLimiter tracks request counts per key (email or IP) using sliding windows.
//
// How sliding window works:
//   - Window = 1 hour
//   - Each request records its timestamp
//   - To check: count requests in the last [window] duration
//   - Expired timestamps are cleaned up periodically
type RateLimiter struct {
    mu       sync.Mutex
    requests map[string][]time.Time // key -> list of request timestamps
    limit    int                     // max requests allowed in the window
    window   time.Duration           // time window (e.g., 1 hour)
}

// NewRateLimiter creates a rate limiter with the given limit and window.
// Example: NewRateLimiter(5, time.Hour) = 5 requests per hour
func NewRateLimiter(limit int, window time.Duration) *RateLimiter {
    rl := &RateLimiter{
        requests: make(map[string][]time.Time),
        limit:    limit,
        window:   window,
    }

    // Start a background goroutine to clean up expired entries every 10 minutes.
    // Without this, the map grows forever as new keys (emails/IPs) are added.
    go rl.cleanup()

    return rl
}

// Allow checks if the key (email or IP) is within the rate limit.
// Returns (allowed bool, retryAfter time.Duration).
// If not allowed, retryAfter tells the caller when the oldest request will expire.
func (rl *RateLimiter) Allow(key string) (bool, time.Duration) {
    rl.mu.Lock()
    defer rl.mu.Unlock()

    now := time.Now()
    windowStart := now.Add(-rl.window)

    // Get existing timestamps for this key
    timestamps := rl.requests[key]

    // Filter out expired timestamps (outside the current window)
    // This is the "sliding" part -- we only count recent requests.
    valid := make([]time.Time, 0, len(timestamps))
    for _, t := range timestamps {
        if t.After(windowStart) {
            valid = append(valid, t)
        }
    }

    // Check if we're at the limit
    if len(valid) >= rl.limit {
        // Calculate when the oldest request in the window will expire
        oldestInWindow := valid[0]
        retryAfter := oldestInWindow.Add(rl.window).Sub(now)
        rl.requests[key] = valid // save filtered list
        return false, retryAfter
    }

    // Under the limit -- record this request
    valid = append(valid, now)
    rl.requests[key] = valid
    return true, 0
}

// cleanup runs every 10 minutes to remove keys that have no recent requests.
// This prevents the map from growing unboundedly as different emails/IPs make requests.
func (rl *RateLimiter) cleanup() {
    ticker := time.NewTicker(10 * time.Minute)
    defer ticker.Stop()

    for range ticker.C {
        rl.mu.Lock()
        now := time.Now()
        windowStart := now.Add(-rl.window)

        for key, timestamps := range rl.requests {
            // Keep only timestamps within the current window
            valid := make([]time.Time, 0)
            for _, t := range timestamps {
                if t.After(windowStart) {
                    valid = append(valid, t)
                }
            }
            if len(valid) == 0 {
                delete(rl.requests, key) // remove empty keys
            } else {
                rl.requests[key] = valid
            }
        }
        rl.mu.Unlock()
    }
}

// Reset removes all entries for a key. Call this on successful login
// so the user isn't penalized for legitimate use after logging in.
func (rl *RateLimiter) Reset(key string) {
    rl.mu.Lock()
    defer rl.mu.Unlock()
    delete(rl.requests, key)
}
```

### Rate Limit Configuration
```go
// Add to internal/auth/service.go (or a separate config)

// AuthRateLimiters holds all rate limiters for auth endpoints
type AuthRateLimiters struct {
    OTPPerEmail *RateLimiter // 5 requests / email / hour
    OTPPerIP    *RateLimiter // 20 requests / IP / hour
}

func NewAuthRateLimiters() *AuthRateLimiters {
    return &AuthRateLimiters{
        OTPPerEmail: NewRateLimiter(5, time.Hour),
        OTPPerIP:    NewRateLimiter(20, time.Hour),
    }
}
```

### Integrating with the OTP Request Handler
```go
// Update internal/auth/handler.go -- modify HandleOTPRequest

type Handler struct {
    service      *Service
    jwtConfig    JWTConfig
    rateLimiters *AuthRateLimiters // <-- ADD THIS
}

func NewHandler(service *Service, jwtConfig JWTConfig, rateLimiters *AuthRateLimiters) *Handler {
    return &Handler{
        service:      service,
        jwtConfig:    jwtConfig,
        rateLimiters: rateLimiters,
    }
}

func (h *Handler) HandleOTPRequest(w http.ResponseWriter, r *http.Request) {
    // 1. PARSE
    var input OTPRequestInput
    if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
        common.RespondError(w, r, http.StatusBadRequest, "VAL_2001", "Invalid request body")
        return
    }

    // 2. VALIDATE
    input.Email = strings.TrimSpace(strings.ToLower(input.Email))
    if input.Email == "" {
        common.RespondError(w, r, http.StatusBadRequest, "VAL_2001", "Email is required")
        return
    }
    if !isValidEmail(input.Email) {
        common.RespondError(w, r, http.StatusBadRequest, "VAL_2002", "Invalid email format")
        return
    }

    // 3. RATE LIMIT CHECK (before doing any DB work)
    //    Check per-IP first (cheaper), then per-email
    ipAddress := extractIP(r) // helper to get real IP

    if allowed, retryAfter := h.rateLimiters.OTPPerIP.Allow(ipAddress); !allowed {
        w.Header().Set("Retry-After", fmt.Sprintf("%d", int(retryAfter.Seconds())))
        common.RespondError(w, r, http.StatusTooManyRequests, "AUTH_1002",
            "Too many requests from this location. Please try again later.")
        return
    }

    if allowed, retryAfter := h.rateLimiters.OTPPerEmail.Allow(input.Email); !allowed {
        w.Header().Set("Retry-After", fmt.Sprintf("%d", int(retryAfter.Seconds())))
        common.RespondError(w, r, http.StatusTooManyRequests, "AUTH_1002",
            "Too many OTP requests. Please try again later.")
        return
    }

    // 4. SERVICE (unchanged from M1-04)
    if err := h.service.RequestOTP(r.Context(), input.Email, ipAddress, r.UserAgent()); err != nil {
        slog.Error("OTP request failed", "error", err)
        common.RespondError(w, r, http.StatusInternalServerError, "SYS_5001", "Unable to process request")
        return
    }

    // 5. RESPOND
    common.RespondJSON(w, http.StatusOK, map[string]any{
        "data": OTPRequestOutput{
            Message:   "OTP sent successfully",
            ExpiresIn: 300,
        },
    })
}

// extractIP gets the client IP, checking X-Forwarded-For for proxied requests.
func extractIP(r *http.Request) string {
    // If behind a reverse proxy, the real IP is in X-Forwarded-For
    forwarded := r.Header.Get("X-Forwarded-For")
    if forwarded != "" {
        // X-Forwarded-For can contain multiple IPs: "client, proxy1, proxy2"
        // The first one is the original client IP.
        parts := strings.Split(forwarded, ",")
        return strings.TrimSpace(parts[0])
    }
    // Otherwise use RemoteAddr (includes port, so strip it)
    ip := r.RemoteAddr
    if colonIdx := strings.LastIndex(ip, ":"); colonIdx != -1 {
        ip = ip[:colonIdx]
    }
    return ip
}
```

### Reset on Successful Login
```go
// In the VerifyOTP method (service.go), after successful verification:

// Reset rate limits for this email on successful login
// so the user starts fresh for their next session.
h.rateLimiters.OTPPerEmail.Reset(email)
```

### Wiring in main.go
```go
// In cmd/server/main.go

rateLimiters := auth.NewAuthRateLimiters()
authHandler := auth.NewHandler(authService, jwtConfig, rateLimiters)
```

### Functional Flow
```
Client: POST /api/v1/auth/otp/request {"email": "john@co.com"}
  |
  v
Handler.HandleOTPRequest
  |-- Parse + Validate email
  |
  |-- Rate Limit Check (per-IP):
  |     rateLimiters.OTPPerIP.Allow("10.0.0.1")
  |     |-- Lock mutex
  |     |-- Filter timestamps in last hour: [09:00, 09:15, 09:20] (3 of 20)
  |     |-- 3 < 20 -> ALLOWED, add 09:25
  |     |-- Unlock mutex
  |
  |-- Rate Limit Check (per-email):
  |     rateLimiters.OTPPerEmail.Allow("john@co.com")
  |     |-- Filter timestamps in last hour: [09:00, 09:15, 09:20, 09:22, 09:25] (5 of 5)
  |     |-- 5 >= 5 -> DENIED!
  |     |-- Oldest (09:00) expires at 10:00 -> retryAfter = 35 min
  |     |-- Return (false, 35min)
  |
  |-- Set Retry-After: 2100  (35 min in seconds)
  |-- Respond: 429 {"error": {"code": "AUTH_1002", "message": "Too many OTP requests..."}}
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| 5th OTP request for same email in 1 hour | 429 with Retry-After header | `OTPPerEmail.Allow()` returns false |
| 20th OTP request from same IP in 1 hour | 429 with Retry-After header | `OTPPerIP.Allow()` returns false |
| Server restarts | Rate limit counters reset to zero | Acceptable for Phase 1 (in-memory) |
| Thousands of unique emails (attack) | Memory grows, cleanup runs every 10 min | cleanup() goroutine removes expired keys |
| IP behind NAT (many users share IP) | All users share the 20/hour IP limit | IP limit is generous (20/hr) to account for shared IPs |
| X-Forwarded-For header spoofing | Attacker changes their apparent IP | Only trust X-Forwarded-For if behind a trusted proxy. For Phase 1, accept the risk. |
| Successful login | Rate limit counters reset for that email | Call `Reset(email)` after successful OTP verify |
| Rate limit check and then slow handler | Could exceed actual limit slightly | Acceptable -- rate limiting is approximate, not a security boundary |

---

## 6. Testing

### How to Verify It Works
- [ ] Code compiles: `go build ./...`
- [ ] 5 OTP requests for same email -> all succeed
- [ ] 6th request for same email -> 429 with Retry-After header
- [ ] 20 requests from same IP (different emails) -> all succeed
- [ ] 21st request from same IP -> 429
- [ ] After Retry-After period, requests work again
- [ ] After successful login, email rate limit resets
- [ ] Retry-After header value is in seconds

### Test Commands
```bash
# Rapid-fire 6 requests to the same email (5 should succeed, 6th should get 429)
for i in {1..6}; do
  echo "--- Request $i ---"
  curl -s -o /dev/null -w "HTTP %{http_code}\n" \
    -X POST http://localhost:8080/api/v1/auth/otp/request \
    -H "Content-Type: application/json" \
    -d '{"email": "test@company.com"}'
done

# Check the 429 response details
curl -v -X POST http://localhost:8080/api/v1/auth/otp/request \
  -H "Content-Type: application/json" \
  -d '{"email": "test@company.com"}'
# Look for: HTTP/1.1 429 Too Many Requests
# Look for: Retry-After: <seconds>

# Test IP-based limiting (20 different emails from same IP)
for i in {1..21}; do
  echo "--- Request $i ---"
  curl -s -o /dev/null -w "HTTP %{http_code}\n" \
    -X POST http://localhost:8080/api/v1/auth/otp/request \
    -H "Content-Type: application/json" \
    -d "{\"email\": \"user${i}@company.com\"}"
done
```

---

## 7. Done Checklist

- [ ] `RateLimiter` struct with `Allow(key)`, `Reset(key)`, `cleanup()` methods
- [ ] Sliding window algorithm: counts requests in the last N duration
- [ ] `sync.Mutex` protects the map from concurrent access
- [ ] Background cleanup goroutine prevents memory leaks
- [ ] `AuthRateLimiters` with `OTPPerEmail` (5/hour) and `OTPPerIP` (20/hour)
- [ ] Rate limit checked BEFORE any database work in handler
- [ ] 429 response includes `Retry-After` header (in seconds)
- [ ] Uses correct error code `AUTH_1002`
- [ ] `extractIP` helper handles X-Forwarded-For and bare RemoteAddr
- [ ] Rate limits reset on successful login
- [ ] Committed: "M1-08: add in-memory sliding window rate limiting for OTP endpoints"
- [ ] Updated TRACKER.md
