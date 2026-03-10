# Task Pre-Execution Template

Copy this template into each task file before starting work. Fill in every section — this is your blueprint before writing a single line of code.

---

```markdown
# Task [ID]: [Task Name]

**Type:** DB / API / UI / Test
**Status:** NOT_STARTED
**Depends On:** [Task IDs]

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] **Concept 1** — Brief description of what to understand
- [ ] **Concept 2** — Brief description

### Resources (Read/Watch These)
- [Resource title](URL) — What you'll learn from it (5-10 min)
- [Resource title](URL) — What you'll learn from it

### Self-Check (Answer Before Coding)
1. Question to verify you understood the concept?
2. Question about why we're doing it this way?
3. Question about what could go wrong?

---

## 2. Scope

### What This Task Produces
- Specific deliverable 1
- Specific deliverable 2

### What This Task Does NOT Do
- Out of scope item (will be done in Task X)

### Files You'll Touch/Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `path/to/file` | Purpose |
| MODIFY | `path/to/file` | What changes |

---

## 3. Dependencies

### Task Dependencies (Must Be Done First)
| Task | What It Provides |
|------|-----------------|
| MX-YY | What you need from it |

### Global Dependencies (Tools/Packages)
| Dependency | Version | Why Needed |
|------------|---------|------------|
| Package name | vX.Y | Purpose |

### Environment Prerequisites
- [ ] Docker running
- [ ] PostgreSQL accessible
- [ ] etc.

---

## 4. Implementation Flow

### Step-by-Step (Do In This Order)
1. **Step 1** — What to do and why
2. **Step 2** — What to do and why
3. **Step 3** — What to do and why

### Functional Flow
```
[Input] → [Process 1] → [Process 2] → [Output]
```

### Data Flow (if applicable)
```
Client → Handler → Service → Repository → Database
                                            ↓
Client ← Handler ← Service ← Repository ← Result
```

---

## 5. Edge Cases & Error Scenarios

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Edge case 1 | What should happen | Implementation approach |
| Edge case 2 | What should happen | Implementation approach |
| Error scenario | What should happen | Error code + message |

---

## 6. Testing

### How to Verify It Works
- [ ] Manual test 1: Description + expected result
- [ ] Manual test 2: Description + expected result

### Automated Tests to Write
| Test Name | Type | What It Verifies |
|-----------|------|-----------------|
| TestXxx | Unit | Specific behavior |
| TestYyy | Integration | End-to-end flow |

### Test Commands
```bash
# Run specific test
go test ./internal/module/... -run TestXxx -v

# Run all tests
go test ./...
```

---

## 7. Done Checklist

- [ ] Pre-work concepts understood
- [ ] Code written and compiles
- [ ] Manual testing passed
- [ ] Automated tests pass
- [ ] No linting errors
- [ ] Committed with descriptive message
- [ ] Updated TRACKER.md status → DONE
```
