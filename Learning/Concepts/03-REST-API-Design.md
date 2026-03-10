# REST API Design for This Project

How our API is structured and why.

---

## Core Principles

### URL Structure
```
Base: /api/v1
Resources are nouns, not verbs:
  GET    /api/v1/employees         → List
  POST   /api/v1/employees         → Create
  GET    /api/v1/employees/{id}    → Get one
  PUT    /api/v1/employees/{id}    → Update
  DELETE /api/v1/employees/{id}    → Delete (soft)
```

### HTTP Methods
| Method | Use | Idempotent? | Body? |
|--------|-----|-------------|-------|
| GET | Read data | Yes | No |
| POST | Create new | No | Yes |
| PUT | Full update | Yes | Yes |
| DELETE | Remove | Yes | No |

### Status Codes We Use
| Code | When |
|------|------|
| 200 | Success (GET, PUT) |
| 201 | Created (POST) |
| 400 | Bad request / validation failed |
| 401 | Not authenticated |
| 403 | Not authorized (missing permission) |
| 404 | Resource not found |
| 409 | Conflict (duplicate, version mismatch) |
| 429 | Rate limited |
| 500 | Server error |

### Standard Error Response
```json
{
  "error": {
    "code": "VAL_2001",
    "message": "Email already exists",
    "details": [
      { "field": "email", "message": "must be unique" }
    ],
    "traceId": "req_abc123"
  }
}
```

### Error Code Ranges
- `AUTH_1xxx` — Authentication errors
- `VAL_2xxx` — Validation errors
- `BIZ_3xxx` — Business rule violations
- `SYS_5xxx` — Internal server errors

---

## Handler Pattern (Every Endpoint Follows This)

```
Parse → Validate → Context → Service → Respond
```

1. **Parse** — Decode JSON body, extract URL params, query params
2. **Validate** — Check required fields, formats, ranges
3. **Context** — Get user from context (set by auth middleware)
4. **Service** — Call business logic (service layer)
5. **Respond** — Encode JSON response with proper status code

**Resources:**
- [REST API Design Best Practices](https://stackoverflow.blog/2020/03/02/best-practices-for-rest-api-design/) (15 min)
- [HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) — Reference (5 min)
- [chi Router Docs](https://github.com/go-chi/chi) (10 min)

---

## Pagination (Cursor-Based)

### Request
```
GET /api/v1/employees?limit=20&cursor=eyJjIjoiMjAyNi0wMS0wMVQwMDowMDowMFoiLCJpIjoiYWJjIn0=
```

### Response
```json
{
  "data": [...],
  "pagination": {
    "next_cursor": "eyJjIjoiMjAyNi0wMS0wMlQwMDowMDowMFoiLCJpIjoiZGVmIn0=",
    "has_more": true
  }
}
```

The cursor is a base64-encoded JSON with `created_at` + `id` of the last item.

---

## Middleware Stack (Order Matters)

```
Request → Recovery → RequestID → Logging → CORS → RateLimit → Auth → Timeout → Handler
```

Each middleware wraps the next. Recovery is outermost (catches panics). Auth is close to the handler (only authenticated routes need it).

**Resources:**
- [Middleware Pattern in Go](https://www.alexedwards.net/blog/making-and-using-middleware) (15 min)

---

## Self-Check
1. Why REST uses nouns (not verbs) in URLs?
2. Why is our error response structured (not just a string)?
3. What's the difference between 401 and 403?
4. Why cursor pagination instead of page numbers?
5. Why does middleware order matter? What happens if Auth runs before Recovery?
