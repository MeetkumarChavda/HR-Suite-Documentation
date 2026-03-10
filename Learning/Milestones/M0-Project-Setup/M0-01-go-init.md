# Task M0-01: Initialize Go Project

**Type:** API
**Status:** NOT_STARTED
**Depends On:** None

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Go modules (`go.mod`, `go mod init`, `go mod tidy`)
- [ ] chi router (lightweight HTTP router for Go)
- [ ] `cmd/internal` project layout convention
- [ ] HTTP handler function signature

### Resources
- [Go Modules Tutorial](https://go.dev/doc/tutorial/getting-started) — Create a module, run it (10 min)
- [chi Router README](https://github.com/go-chi/chi) — Read "Features" and first example (10 min)
- [Standard Go Project Layout — cmd/](https://github.com/golang-standards/project-layout#cmd) (5 min)

### Self-Check (Answer Before Coding)
1. What does `go mod init github.com/yourorg/hr-suite` create?
2. What's the function signature for an HTTP handler in Go?
3. Why is `main.go` in `cmd/server/` instead of the project root?

---

## 2. Scope

### What This Task Produces
- Go module initialized with `go.mod`
- `cmd/server/main.go` with chi router
- `GET /health` endpoint returning `{"status": "ok"}`
- Server starts on port from env var (default 8080)

### What This Task Does NOT Do
- No database connection (that's M0-03/04)
- No middleware (that's M0-08)
- No error structure (that's M0-07)

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/go.mod` | Go module definition |
| CREATE | `backend/cmd/server/main.go` | Application entry point |
| CREATE | `backend/.gitignore` | Ignore build artifacts |

---

## 3. Dependencies

### Task Dependencies
None — this is the first task.

### Global Dependencies
| Dependency | Install Command | Why |
|------------|----------------|-----|
| Go 1.22+ | `go version` to check | Language runtime |
| chi router | `go get github.com/go-chi/chi/v5` | HTTP routing |

### Environment Prerequisites
- [ ] Go installed and `go version` works
- [ ] GOPATH configured (usually automatic)

---

## 4. Implementation Flow

### Step-by-Step
1. **Create project directory** — `mkdir -p backend/cmd/server`
2. **Initialize Go module** — `cd backend && go mod init github.com/yourorg/hr-suite`
3. **Write main.go** — Create router, add health endpoint, start server
4. **Add chi dependency** — `go get github.com/go-chi/chi/v5`
5. **Run and test** — `go run cmd/server/main.go` then `curl localhost:8080/health`

### Functional Flow
```
main() → load config (port from env) → create chi router → register /health route → start HTTP server
```

### Code Structure
```go
// cmd/server/main.go
package main

import (
    "encoding/json"
    "log/slog"
    "net/http"
    "os"

    "github.com/go-chi/chi/v5"
)

func main() {
    // 1. Config
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    // 2. Router
    r := chi.NewRouter()

    // 3. Health endpoint
    r.Get("/health", func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(map[string]string{"status": "ok"})
    })

    // 4. Start server
    slog.Info("server starting", "port", port)
    if err := http.ListenAndServe(":"+port, r); err != nil {
        slog.Error("server failed", "error", err)
        os.Exit(1)
    }
}
```

---

## 5. Edge Cases & Error Scenarios

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| PORT env not set | Use default 8080 | Default value in code |
| Port already in use | Server fails to start | Log error and exit |
| Invalid PORT value | Server fails to bind | Error from `ListenAndServe` |

---

## 6. Testing

### How to Verify It Works
- [ ] `go build ./cmd/server/` compiles without errors
- [ ] `go run ./cmd/server/` starts server and logs "server starting"
- [ ] `curl http://localhost:8080/health` returns `{"status":"ok"}`
- [ ] `curl http://localhost:8080/nonexistent` returns 404

### Test Commands
```bash
cd backend
go build ./cmd/server/
go run ./cmd/server/ &
curl -s http://localhost:8080/health | jq .
kill %1  # stop background server
```

---

## 7. Done Checklist

- [ ] Pre-work: understand Go modules, chi, cmd/internal layout
- [ ] `go.mod` created with correct module path
- [ ] `cmd/server/main.go` compiles and runs
- [ ] `/health` returns JSON `{"status": "ok"}`
- [ ] Port configurable via `PORT` env var
- [ ] Committed with message like "M0-01: initialize Go project with chi router and health endpoint"
- [ ] Updated TRACKER.md status → DONE
