# System Design Basics for This Project

Practical system design concepts used in HR-Suite.

---

## 1. Modular Monolith (Our Architecture)

**What:** Single deployable application, but code is organized into independent modules.
**Why not microservices?** For ~300 users, microservices add complexity with zero benefit.

```
One binary, multiple modules:
  auth/       → handles login, JWT
  user/       → handles employee CRUD
  cycle/      → handles feedback cycles
  feedback/   → handles form filling
  dashboard/  → handles analytics
```

**Key rule:** Modules communicate through Go interfaces, not HTTP calls.

**Resources:**
- [Modular Monolith Primer](https://www.kamilgrzybek.com/blog/posts/modular-monolith-primer) (15 min)

---

## 2. Layer Pattern (Handler → Service → Repository)

```
HTTP Request
    ↓
Handler (Parse + Validate + Respond)
    ↓
Service (Business Logic — WHERE THE RULES LIVE)
    ↓
Repository (Database Queries — sqlc generated)
    ↓
PostgreSQL
```

**Why layers?**
- Handler knows HTTP, not business rules
- Service knows rules, not SQL
- Repository knows SQL, not HTTP
- Easy to test each layer independently

---

## 3. Dependency Injection (Interfaces)

```go
// Repository defines WHAT, not HOW
type EmployeeRepository interface {
    GetByID(ctx context.Context, id string) (*Employee, error)
    Create(ctx context.Context, emp *Employee) error
}

// Service depends on the interface
type Service struct {
    repo EmployeeRepository  // could be real DB or mock
}

// In main.go, wire the real implementation
repo := postgres.NewEmployeeRepo(db)
svc := user.NewService(repo)
handler := user.NewHandler(svc)
```

**Why?** In tests, you pass a mock. In production, you pass the real database.

---

## 4. State Machine (Cycle Lifecycle)

```
DRAFT → LAUNCHED → FORM_ACTIVE → FORM_CLOSED → HR_REVIEW → PUBLISHED
```

**Key Rules:**
- Each state has valid transitions (DRAFT can only go to LAUNCHED)
- Transitions have preconditions (LAUNCH requires all steps completed)
- Only 1 active cycle at a time (overlap prevention)
- State changes are logged in audit_log

**Implementation:**
```go
var validTransitions = map[CycleState][]CycleState{
    DRAFT:       {LAUNCHED},
    LAUNCHED:    {FORM_ACTIVE},
    FORM_ACTIVE: {FORM_CLOSED},
    FORM_CLOSED: {HR_REVIEW},
    HR_REVIEW:   {PUBLISHED},
}

func (s *CycleService) Transition(ctx context.Context, cycleID string, newState CycleState) error {
    cycle, _ := s.repo.GetByID(ctx, cycleID)
    if !isValidTransition(cycle.State, newState) {
        return ErrInvalidTransition
    }
    // ... precondition checks, state update, audit log
}
```

---

## 5. Optimistic Locking

**Problem:** Two admins edit the same employee simultaneously. Second save overwrites first.

**Solution:** `version` column.
```sql
UPDATE employees SET name = $1, version = version + 1
WHERE id = $2 AND version = $3;
-- If 0 rows affected → someone else updated first → return 409 Conflict
```

---

## 6. In-Memory Caching

**What:** Store frequently-read, rarely-changed data in memory to avoid database hits.

**Our Cache Targets:**
| Data | TTL | Why |
|------|-----|-----|
| Departments (tree) | 15 min | Changes rarely, queried on every employee page |
| Permissions | 15 min | Read on every auth check |
| Rating scales | 15 min | Read during form fill |
| System settings | 5 min | Read for config values |

**Implementation:** Simple Go map with expiration. No Redis needed at 300 users.

---

## 7. Audit Logging

**What:** Record every important action for compliance and debugging.

**What to log:**
- Auth events (login, logout, failed attempts)
- State transitions (cycle launched, published)
- Data changes (employee updated, rating adjusted)
- Admin actions (fill on behalf, HR review adjustments)

**Pattern:** Write to `audit_log` table in the same transaction as the action.

---

## 8. Rate Limiting

**What:** Prevent abuse by limiting requests per time window.

**Our Limits:**
- OTP request: 5 per email per hour, 20 per IP per hour
- API: 100 requests per minute per user (general)

**Implementation:** In-memory counter map with sliding window. Reset after window expires.

---

## Resources
- [System Design Primer](https://github.com/donnemartin/system-design-primer) — Read "System Design Topics" section (30 min)
- [12 Factor App](https://12factor.net/) — Especially III (Config), VI (Processes), XI (Logs) (20 min)

---

## Self-Check
1. Why modular monolith instead of microservices for 300 users?
2. Why does the Service layer exist? Can't the Handler call the Repository directly?
3. How does optimistic locking detect concurrent edits?
4. Why in-memory cache instead of Redis?
5. What's the difference between authentication (401) and authorization (403)?
