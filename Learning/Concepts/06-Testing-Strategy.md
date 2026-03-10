# Testing Strategy for This Project

What to test, how to test, and when.

---

## Test Types We Use

### 1. Unit Tests
**What:** Test a single function/method in isolation. Mock dependencies.
**When:** Service layer business logic, validation functions, utility functions.

```go
func TestCreateEmployee_DuplicateEmail(t *testing.T) {
    mockRepo := &MockEmployeeRepo{
        GetByEmailFn: func(ctx context.Context, email string) (*Employee, error) {
            return &Employee{Email: email}, nil // email exists
        },
    }
    svc := NewService(mockRepo)
    err := svc.Create(context.Background(), &CreateEmployeeInput{Email: "dup@co.com"})
    assert.ErrorIs(t, err, ErrDuplicateEmail)
}
```

### 2. Integration Tests
**What:** Test with a real database. Verify SQL queries, constraints, migrations.
**When:** Repository layer, full create→read→update flows.

```go
func TestEmployeeRepo_Create(t *testing.T) {
    db := setupTestDB(t)  // real PostgreSQL (Docker)
    repo := NewEmployeeRepo(db)

    emp := &Employee{FullName: "Test User", Email: "test@co.com", ...}
    err := repo.Create(context.Background(), emp)
    assert.NoError(t, err)
    assert.NotEmpty(t, emp.ID)

    // Verify it's in the database
    found, err := repo.GetByID(context.Background(), emp.ID)
    assert.NoError(t, err)
    assert.Equal(t, "test@co.com", found.Email)
}
```

### 3. API Tests (Handler Tests)
**What:** Test HTTP endpoints end-to-end (HTTP request → response).
**When:** Every API endpoint.

```go
func TestGetEmployee_NotFound(t *testing.T) {
    router := setupTestRouter()
    req := httptest.NewRequest("GET", "/api/v1/employees/nonexistent-id", nil)
    w := httptest.NewRecorder()
    router.ServeHTTP(w, req)

    assert.Equal(t, 404, w.Code)
}
```

### 4. E2E Tests (Playwright)
**What:** Automate a real browser. Click buttons, fill forms, verify screens.
**When:** Critical user flows (login → fill form → submit → view dashboard).

---

## Test File Convention

```
internal/
  user/
    service.go           # Business logic
    service_test.go      # Unit tests for service
    repository.go        # Data access
    repository_test.go   # Integration tests (real DB)
    handler.go           # HTTP handler
    handler_test.go      # API tests
```

Go convention: test file is `*_test.go` in the same package.

---

## What to Test Per Task Type

| Task Type | What to Test |
|-----------|-------------|
| DB Migration | Migration up/down works, constraints enforced, indexes created |
| API Endpoint | Happy path, validation errors, auth required, permission check, not found |
| Service Logic | Business rules, edge cases, error paths |
| UI Component | Renders correctly, user interactions, loading/error states |

---

## Running Tests

```bash
# Run all Go tests
go test ./...

# Run specific package
go test ./internal/user/... -v

# Run specific test
go test ./internal/user/... -run TestCreateEmployee -v

# Run with race detector
go test ./... -race

# Run with coverage
go test ./... -coverprofile=coverage.out
go tool cover -html=coverage.out
```

---

## Resources
- [Go Testing](https://go.dev/doc/tutorial/add-a-test) — Official tutorial (15 min)
- [testify](https://github.com/stretchr/testify) — Assertion library we use (5 min)
- [Testing with real PostgreSQL](https://www.calhoun.io/connecting-to-a-postgresql-database-with-gos-database-sql-package/) (10 min)
- [Playwright Docs](https://playwright.dev/docs/intro) — For E2E tests later (15 min)

---

## Self-Check
1. What's the difference between unit test and integration test?
2. Why use a real database for integration tests instead of mocking?
3. What does the `-race` flag detect?
4. Why test the "not found" case for every GET endpoint?
5. When should you write the test BEFORE the code?
