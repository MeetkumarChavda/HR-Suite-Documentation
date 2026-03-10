# Task M0-06: CI Pipeline

**Type:** Doc
**Status:** NOT_STARTED
**Depends On:** M0-01 (Go project), M0-02 (React project)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] GitHub Actions (CI/CD in your repo)
- [ ] Workflow YAML syntax
- [ ] Linting (automated code quality checks)
- [ ] What CI runs: lint → test → build

### Resources
- [GitHub Actions Quickstart](https://docs.github.com/en/actions/quickstart) (10 min)
- [golangci-lint in CI](https://golangci-lint.run/usage/install/#ci-installation) (5 min)

### Self-Check
1. What triggers a GitHub Actions workflow?
2. What's the difference between a "job" and a "step"?
3. Why lint before test, and test before build?

---

## 2. Scope

### What This Task Produces
- GitHub Actions workflow file
- Runs on every push: lint (Go + TypeScript), test, build
- golangci-lint config for Go
- ESLint config for TypeScript (usually comes with Vite)

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `.github/workflows/ci.yml` | CI workflow |
| CREATE | `backend/.golangci.yml` | Go linter configuration |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M0-01 | Go project to lint/build |
| M0-02 | React project to lint/build |

---

## 4. Implementation Flow

### Step-by-Step
1. **Create workflow directory** — `.github/workflows/`
2. **Write ci.yml** — Three jobs: backend-lint, frontend-lint, backend-build
3. **Create golangci-lint config** — Enable useful linters
4. **Push to GitHub** — Verify workflow runs

### ci.yml Structure
```yaml
name: CI
on: [push, pull_request]

jobs:
  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - name: Lint
        uses: golangci/golangci-lint-action@v4
        with:
          working-directory: backend
      - name: Test
        run: cd backend && go test ./...
      - name: Build
        run: cd backend && go build ./cmd/server/

  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - name: Install
        run: cd frontend && npm ci
      - name: Lint
        run: cd frontend && npm run lint
      - name: Build
        run: cd frontend && npm run build
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Lint fails | CI fails, push not blocked (unless branch protection) | Fix lint errors locally first |
| Test fails | CI fails | Run tests locally before push |
| Dependency install slow | CI takes long | Use caching (setup-go and setup-node handle this) |

---

## 6. Testing

### How to Verify It Works
- [ ] Push to GitHub — Actions tab shows workflow running
- [ ] All three stages pass (lint, test, build) for both backend and frontend
- [ ] Intentionally break lint (e.g., unused variable) — verify CI catches it
- [ ] Fix and push again — CI passes

---

## 7. Done Checklist

- [ ] `.github/workflows/ci.yml` created
- [ ] `backend/.golangci.yml` configured
- [ ] CI runs on push
- [ ] Backend: lint + test + build pass
- [ ] Frontend: lint + build pass
- [ ] Committed: "M0-06: add GitHub Actions CI pipeline for Go and React"
- [ ] Updated TRACKER.md
