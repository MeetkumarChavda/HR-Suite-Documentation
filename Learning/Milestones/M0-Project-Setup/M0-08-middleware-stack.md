# Task M0-08: Middleware Stack

**Type:** API
**Status:** NOT_STARTED
**Depends On:** M0-01 (Go project with chi router)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] What middleware is (functions that wrap HTTP handlers)
- [ ] Why order matters (outermost runs first on request, last on response)
- [ ] Recovery (panic catching), RequestID, Logging, CORS, Timeout

### Resources
- [Middleware in Go (Alex Edwards)](https://www.alexedwards.net/blog/making-and-using-middleware) — Best explanation (15 min)
- [chi Middleware](https://github.com/go-chi/chi/tree/master/middleware) — Built-in middleware list (5 min)
- Read `Concepts/01-Go-Fundamentals.md` — Section 8 (slog)
- Read `Concepts/03-REST-API-Design.md` — Middleware Stack section

### Self-Check
1. If middleware A wraps B wraps C, what order do they execute on a request? On the response?
2. Why must Recovery be the outermost middleware?
3. What does RequestID middleware add and why is it useful for debugging?
4. What's CORS and why is it needed when frontend and backend run on different ports?

---

## 2. Scope

### What This Task Produces
- Full middleware chain: Recovery → RequestID → Logging → CORS → Timeout
- Structured JSON logging (slog) with request ID, method, path, status, duration
- CORS configured for local development
- Panic recovery returns 500 JSON error (not stack trace)
- Every request gets a unique ID in `X-Request-Id` header

### What This Task Does NOT Do
- No Auth middleware (that's M1-09)
- No RateLimit middleware (that's M1-08)
- No Metrics middleware (future enhancement)

### Files You'll Create/Modify
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/internal/middleware/recovery.go` | Panic recovery |
| CREATE | `backend/internal/middleware/logging.go` | Request logging |
| CREATE | `backend/internal/middleware/cors.go` | CORS headers |
| CREATE | `backend/internal/middleware/timeout.go` | Request timeout |
| MODIFY | `backend/cmd/server/main.go` | Wire middleware into router |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M0-01 | Chi router in main.go |
| M0-07 | Error response helpers (optional — used by recovery) |

### Packages
| Package | Install | Purpose |
|---------|---------|---------|
| chi middleware | Already included with chi | RequestID, built-in helpers |
| cors | `go get github.com/go-chi/cors` | CORS handling |

---

## 4. Implementation Flow

### Step-by-Step
1. **Recovery middleware** — Catch panics, log stack trace (server-side), return 500 JSON to client
2. **Request logging** — slog JSON with method, path, status, duration, request_id
3. **CORS configuration** — Allow frontend origin (localhost:5173)
4. **Timeout** — 30-second request timeout
5. **Wire in main.go** — Apply in correct order

### Middleware Order (Critical!)
```go
// cmd/server/main.go
r := chi.NewRouter()

// Order matters! Outermost first.
r.Use(middleware.Recovery)    // 1. Catches panics
r.Use(chimiddleware.RequestID) // 2. Assigns request ID
r.Use(middleware.Logger)       // 3. Logs every request
r.Use(middleware.CORS)         // 4. CORS headers
r.Use(chimiddleware.Timeout(30 * time.Second)) // 5. Request timeout
```

### Logging Middleware Example
```go
func Logger(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        ww := chimiddleware.NewWrapResponseWriter(w, r.ProtoMajor)

        defer func() {
            slog.Info("request",
                "method", r.Method,
                "path", r.URL.Path,
                "status", ww.Status(),
                "duration_ms", time.Since(start).Milliseconds(),
                "request_id", chimiddleware.GetReqID(r.Context()),
                "remote_addr", r.RemoteAddr,
            )
        }()

        next.ServeHTTP(ww, r)
    })
}
```

### Recovery Middleware Example
```go
func Recovery(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        defer func() {
            if rvr := recover(); rvr != nil {
                slog.Error("panic recovered",
                    "error", rvr,
                    "stack", string(debug.Stack()),
                    "request_id", chimiddleware.GetReqID(r.Context()),
                )
                // Return clean JSON error to client (no stack trace!)
                common.RespondError(w, r, 500, common.ErrCodeInternal, "Internal server error")
            }
        }()
        next.ServeHTTP(w, r)
    })
}
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Handler panics | Client gets 500 JSON, server logs stack trace | Recovery middleware |
| Request takes 60 seconds | Context cancelled at 30s, handler should check ctx | Timeout middleware |
| Frontend CORS request from :5173 | Preflight OPTIONS returns CORS headers | CORS middleware |
| Request with no Accept header | Still returns JSON | Set Content-Type in response |

---

## 6. Testing

### How to Verify It Works
- [ ] **Recovery:** Add a test route `r.Get("/test-panic", func(...) { panic("test") })` → returns 500 JSON, no stack trace to client, stack trace in server logs
- [ ] **RequestID:** `curl -v http://localhost:8080/health` → response has `X-Request-Id` header
- [ ] **Logging:** Server logs JSON with method, path, status, duration for every request
- [ ] **CORS:** `curl -H "Origin: http://localhost:5173" -v http://localhost:8080/health` → has CORS headers
- [ ] **Timeout:** (hard to test manually, verify code is correct)

### Test Commands
```bash
# Check request ID header
curl -v http://localhost:8080/health 2>&1 | grep -i request-id

# Check CORS
curl -H "Origin: http://localhost:5173" \
     -H "Access-Control-Request-Method: GET" \
     -X OPTIONS \
     -v http://localhost:8080/health

# Check panic recovery (add test route first)
curl http://localhost:8080/test-panic
```

---

## 7. Done Checklist

- [ ] Recovery middleware catches panics, returns 500 JSON
- [ ] RequestID added to every request (chi built-in)
- [ ] Logging middleware outputs structured JSON (slog)
- [ ] CORS allows frontend origin
- [ ] Timeout set to 30 seconds
- [ ] Middleware wired in correct order in main.go
- [ ] Server logs show request_id, method, path, status, duration
- [ ] Committed: "M0-08: add middleware stack (recovery, request ID, logging, CORS, timeout)"
- [ ] Updated TRACKER.md
