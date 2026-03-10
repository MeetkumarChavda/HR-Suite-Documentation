# Task M0-07: API Error Response Structure

**Type:** API
**Status:** NOT_STARTED
**Depends On:** M0-01 (Go project initialized)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Standard API error response patterns
- [ ] Error codes vs HTTP status codes (they serve different purposes)
- [ ] Go custom error types
- [ ] How clients consume error responses

### Resources
- Read `Concepts/03-REST-API-Design.md` — Error response format section
- Read `Concepts/01-Go-Fundamentals.md` — Section 3 (Error Handling)
- [Go Blog: Working with Errors in Go 1.13](https://go.dev/blog/go1.13-errors) (10 min)

### Self-Check
1. Why have error codes (like `VAL_2001`) in addition to HTTP status codes (like 400)?
2. Why include `traceId` in every error response?
3. What's the difference between a validation error (400) and a business rule violation (also 400)?

---

## 2. Scope

### What This Task Produces
- Standard error response format: `{error: {code, message, details, traceId}}`
- Error code constants organized by range (AUTH_1xxx, VAL_2xxx, BIZ_3xxx, SYS_5xxx)
- Helper functions: `RespondJSON()`, `RespondError()`, `RespondValidationError()`
- Domain error types that map to HTTP status codes

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/internal/common/response.go` | JSON response helpers |
| CREATE | `backend/internal/common/errors.go` | Error types and codes |
| CREATE | `backend/internal/domain/errors.go` | Domain error sentinels |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M0-01 | Go project with chi router |

---

## 4. Implementation Flow

### Step-by-Step
1. **Define error response struct** — matches our API spec
2. **Define error code constants** — organized by range
3. **Create domain error sentinels** — `ErrNotFound`, `ErrDuplicate`, etc.
4. **Write response helpers** — `RespondJSON`, `RespondError`
5. **Map domain errors to HTTP codes** — `ErrNotFound` → 404, etc.
6. **Update health endpoint** to use `RespondJSON`
7. **Test** — verify error format matches spec

### Error Response Structure
```go
// internal/common/response.go

type ErrorResponse struct {
    Error ErrorBody `json:"error"`
}

type ErrorBody struct {
    Code    string        `json:"code"`
    Message string        `json:"message"`
    Details []FieldError  `json:"details,omitempty"`
    TraceID string        `json:"traceId"`
}

type FieldError struct {
    Field   string `json:"field"`
    Message string `json:"message"`
}
```

### Error Codes
```go
// internal/common/errors.go

// Auth errors (1xxx)
const ErrCodeUnauthorized    = "AUTH_1001"
const ErrCodeTokenExpired    = "AUTH_1002"
const ErrCodeInvalidOTP      = "AUTH_1003"
const ErrCodeRateLimited     = "AUTH_1004"

// Validation errors (2xxx)
const ErrCodeValidation      = "VAL_2001"
const ErrCodeRequiredField   = "VAL_2002"
const ErrCodeInvalidFormat   = "VAL_2003"

// Business rule errors (3xxx)
const ErrCodeNotFound        = "BIZ_3001"
const ErrCodeDuplicate       = "BIZ_3002"
const ErrCodeConflict        = "BIZ_3003"
const ErrCodeForbidden       = "BIZ_3004"

// System errors (5xxx)
const ErrCodeInternal        = "SYS_5001"
```

### Response Helpers
```go
func RespondJSON(w http.ResponseWriter, status int, data any) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(data)
}

func RespondError(w http.ResponseWriter, r *http.Request, status int, code, message string) {
    traceID := middleware.GetReqID(r.Context()) // from chi middleware (added in M0-08)
    RespondJSON(w, status, ErrorResponse{
        Error: ErrorBody{
            Code:    code,
            Message: message,
            TraceID: traceID,
        },
    })
}
```

### Functional Flow
```
Handler detects error → maps to domain error → RespondError(w, r, 404, "BIZ_3001", "Employee not found")
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Unexpected panic | 500 with generic message (no stack trace to client) | Recovery middleware (M0-08) |
| Multiple validation errors | All errors returned in `details` array | `RespondValidationError` helper |
| No request ID yet | TraceID is empty string | Fine for now, M0-08 adds RequestID middleware |
| Database error | 500, not the raw DB error message | Map to generic "Internal server error" |

---

## 6. Testing

### How to Verify It Works
- [ ] Code compiles: `go build ./...`
- [ ] Update `/health` to use `RespondJSON(w, 200, map[string]string{"status": "ok"})`
- [ ] Add a test route that returns an error — verify JSON structure matches spec
- [ ] Error response includes `code`, `message`, `traceId`
- [ ] Validation error includes `details` array

### Test Route (Temporary)
```go
r.Get("/test-error", func(w http.ResponseWriter, r *http.Request) {
    RespondError(w, r, 400, ErrCodeValidation, "Test validation error")
})
```

---

## 7. Done Checklist

- [ ] Error response struct matches API spec
- [ ] Error codes organized by range (AUTH, VAL, BIZ, SYS)
- [ ] Domain error sentinels in `internal/domain/errors.go`
- [ ] `RespondJSON` and `RespondError` helpers working
- [ ] Health endpoint updated to use `RespondJSON`
- [ ] Committed: "M0-07: add standard API error response structure with error codes"
- [ ] Updated TRACKER.md
