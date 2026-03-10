# Go Fundamentals for This Project

You don't need to learn ALL of Go. Focus on what this project actually uses.

---

## What You Need to Know (Priority Order)

### 1. Go Modules & Project Structure
**What:** Go uses modules (`go.mod`) to manage dependencies. Our project follows the `cmd/internal` layout.

**Key Points:**
- `cmd/server/main.go` = entry point (thin — just wires things together)
- `internal/` = private code (can't be imported by other projects)
- `go mod init`, `go mod tidy` = your daily commands

**Resources:**
- [Go Modules Reference](https://go.dev/ref/mod) — Official, skim sections 1-3 (10 min)
- [Standard Go Project Layout](https://github.com/golang-standards/project-layout) — Look at `cmd/` and `internal/` sections (5 min)
- [Go by Example](https://gobyexample.com/) — Bookmark this, use as quick reference throughout

**Self-Check:**
1. What happens if you put code in `internal/` vs a top-level package?
2. What does `go mod tidy` do?
3. Why is `main.go` kept thin?

---

### 2. Structs, Interfaces & Methods
**What:** Go doesn't have classes. Structs hold data, interfaces define behavior, methods attach functions to types.

**Key Points:**
- Struct = data container: `type Employee struct { Name string; Email string }`
- Interface = contract: `type Repository interface { GetByID(id string) (*Employee, error) }`
- Method = function on a type: `func (s *Service) CreateEmployee(...) error`
- Implicit interface satisfaction — no `implements` keyword

**Resources:**
- [Go by Example: Structs](https://gobyexample.com/structs) (3 min)
- [Go by Example: Interfaces](https://gobyexample.com/interfaces) (5 min)
- [Effective Go: Interfaces](https://go.dev/doc/effective_go#interfaces) (10 min)

**Self-Check:**
1. How does a type "implement" an interface in Go?
2. Why do we use `*Service` (pointer receiver) in methods?
3. What's the difference between `Employee` and `*Employee`?

---

### 3. Error Handling
**What:** Go returns errors as values, no try/catch. EVERY function that can fail returns `error` as the last return value.

**Key Points:**
- Pattern: `result, err := doSomething(); if err != nil { return err }`
- Custom errors: `fmt.Errorf("failed to create employee: %w", err)` (wrapping)
- Error sentinels: `var ErrNotFound = errors.New("not found")`
- Check errors with `errors.Is(err, ErrNotFound)`

**Resources:**
- [Go by Example: Errors](https://gobyexample.com/errors) (3 min)
- [Go Blog: Error handling](https://go.dev/blog/error-handling-and-go) (10 min)
- [Go Blog: Errors are values](https://go.dev/blog/errors-are-values) (5 min)

**Self-Check:**
1. Why does Go use `if err != nil` instead of try/catch?
2. What does `%w` do in `fmt.Errorf`?
3. When would you use `errors.Is()` vs `errors.As()`?

---

### 4. HTTP Handlers with chi Router
**What:** chi is a lightweight HTTP router. Handlers are functions that take `(w http.ResponseWriter, r *http.Request)`.

**Key Points:**
- Router: `r := chi.NewRouter()`
- Routes: `r.Get("/employees", handler.List)`
- URL params: `chi.URLParam(r, "employeeID")`
- Middleware: `r.Use(middleware.Logger)`
- Group routes: `r.Route("/api/v1", func(r chi.Router) { ... })`

**Resources:**
- [chi GitHub README](https://github.com/go-chi/chi) — Read the "Features" and examples (10 min)
- [net/http package](https://pkg.go.dev/net/http) — Understand `Handler`, `ResponseWriter`, `Request` (10 min)

**Self-Check:**
1. What's the signature of an HTTP handler function in Go?
2. How do you extract a URL parameter like `/employees/{id}` using chi?
3. How does middleware wrapping work (what order do they execute)?

---

### 5. JSON Encoding/Decoding
**What:** REST APIs send/receive JSON. Go uses struct tags to map struct fields to JSON keys.

**Key Points:**
- Struct tag: `json:"full_name"` maps Go's `FullName` to JSON's `full_name`
- Decode request: `json.NewDecoder(r.Body).Decode(&input)`
- Encode response: `json.NewEncoder(w).Encode(response)`
- Omit empty: `json:"email,omitempty"`

**Resources:**
- [Go by Example: JSON](https://gobyexample.com/json) (5 min)
- [Go Blog: JSON and Go](https://go.dev/blog/json) (10 min)

**Self-Check:**
1. What happens if a struct field doesn't have a `json` tag?
2. How do you handle a field that should be excluded from JSON output?
3. What happens if the JSON request has extra fields not in your struct?

---

### 6. Context (`context.Context`)
**What:** Context carries deadlines, cancellation signals, and request-scoped values (like user ID from JWT).

**Key Points:**
- Every handler gets context via `r.Context()`
- Pass to service/repo: `func (s *Service) Get(ctx context.Context, id string)`
- Store user info: `context.WithValue(ctx, userKey, user)`
- Timeouts: `context.WithTimeout(ctx, 5*time.Second)`

**Resources:**
- [Go by Example: Context](https://gobyexample.com/context) (5 min)
- [Go Blog: Go Concurrency Patterns: Context](https://go.dev/blog/context) (15 min)

**Self-Check:**
1. Why do we pass `ctx` as the first parameter to almost every function?
2. How does request timeout work with context?
3. Where does the user ID get stored in our auth middleware?

---

### 7. Database with pgx
**What:** pgx is the PostgreSQL driver. sqlc generates type-safe Go code from SQL queries.

**Key Points:**
- Connection pool: `pgxpool.New(ctx, connString)`
- sqlc writes SQL → generates Go functions + types
- Transactions: `pool.Begin(ctx)` → do work → `tx.Commit(ctx)`
- Parameterized queries (prevents SQL injection): `WHERE id = $1`

**Resources:**
- [pgx GitHub](https://github.com/jackc/pgx) — Read README (10 min)
- [sqlc Quickstart](https://docs.sqlc.dev/en/latest/tutorials/getting-started-postgresql.html) — Follow this tutorial (20 min)
- [sqlc Playground](https://play.sqlc.dev/) — Test your queries online

**Self-Check:**
1. What's the difference between `pgx` and `database/sql`?
2. How does sqlc prevent SQL injection?
3. What does a sqlc query file look like?

---

### 8. Structured Logging with slog
**What:** slog is Go's built-in structured logger (Go 1.21+). Outputs JSON for production.

**Key Points:**
- `slog.Info("employee created", "id", emp.ID, "email", emp.Email)`
- JSON output: `{"level":"INFO","msg":"employee created","id":"...","email":"..."}`
- Log levels: Debug, Info, Warn, Error
- Request-scoped logger (with request ID, user ID)

**Resources:**
- [Go slog package](https://pkg.go.dev/log/slog) — Read overview (10 min)
- [Go Blog: Structured Logging with slog](https://go.dev/blog/slog) (10 min)

**Self-Check:**
1. Why structured logging instead of `fmt.Println`?
2. What key-value pairs should every log entry include in a web server?
3. How do you add request ID to every log within a request?

---

## Learning Path for This Project

| When | What to Learn | Depth |
|------|--------------|-------|
| M0 | Sections 1, 4, 5, 8 | Deep — you'll use these immediately |
| M1 | Sections 2, 3, 6, 7 | Deep — auth needs all of these |
| M2+ | Refine all above | You'll get faster with practice |

---

## Quick Reference Card

```go
// Struct with JSON tags
type Employee struct {
    ID    string `json:"id"`
    Name  string `json:"full_name"`
    Email string `json:"email"`
}

// Interface
type EmployeeRepository interface {
    GetByID(ctx context.Context, id string) (*Employee, error)
    Create(ctx context.Context, emp *Employee) error
}

// Handler
func (h *Handler) GetEmployee(w http.ResponseWriter, r *http.Request) {
    id := chi.URLParam(r, "employeeID")
    emp, err := h.service.GetByID(r.Context(), id)
    if err != nil {
        // handle error
        return
    }
    json.NewEncoder(w).Encode(emp)
}

// Error handling
result, err := doSomething()
if err != nil {
    return fmt.Errorf("context about what failed: %w", err)
}
```
