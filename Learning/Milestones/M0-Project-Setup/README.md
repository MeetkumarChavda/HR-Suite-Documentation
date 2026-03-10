# M0: Project Setup

**Goal:** Running Go server + React app + PostgreSQL + CI pipeline
**Tasks:** 8
**Estimated Learning Time:** Read concepts before starting (2-3 hours total)

---

## What You'll Have When Done
- Go backend serving `/health` with full middleware stack
- React frontend with all libraries configured
- PostgreSQL 16 running in Docker
- Database migration tooling working
- sqlc generating type-safe Go code from SQL
- GitHub Actions CI (lint + test + build)
- Standardized error response format
- Structured JSON logging

---

## Pre-Requisites (Install Before Starting)

- [ ] **Go 1.22+** — [Download](https://go.dev/dl/)
- [ ] **Node.js 20+** — [Download](https://nodejs.org/) (use nvm recommended)
- [ ] **Docker + Docker Compose** — [Install](https://docs.docker.com/get-docker/)
- [ ] **PostgreSQL client** (`psql`) — `sudo apt install postgresql-client`
- [ ] **golang-migrate CLI** — `go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest`
- [ ] **sqlc CLI** — `go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest`
- [ ] **golangci-lint** — `go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest`
- [ ] **Git** configured with your name and email

---

## Concept Files to Read First
1. `Concepts/01-Go-Fundamentals.md` — Sections 1 (Modules), 4 (chi Router), 5 (JSON), 8 (slog)
2. `Concepts/02-PostgreSQL-Fundamentals.md` — Sections 1 (Types), 4 (Migrations)
3. `Concepts/03-REST-API-Design.md` — Error response format, middleware stack

---

## Task Order (Follow This Sequence)

```
M0-01 (Go init) ──┐
M0-02 (React init) ├── M0-06 (CI pipeline)
M0-03 (PG Docker) ─┤
                    └── M0-04 (Migrations) → M0-05 (sqlc)
M0-01 → M0-07 (Error structure)
M0-01 → M0-08 (Middleware)
```

Tasks M0-01, M0-02, M0-03 can be done in parallel (no dependencies).

---

## Task Files
| File | Task |
|------|------|
| `M0-01-go-init.md` | Initialize Go project with chi router |
| `M0-02-react-init.md` | Initialize React project with full stack |
| `M0-03-postgres-setup.md` | PostgreSQL Docker Compose |
| `M0-04-migration-tooling.md` | golang-migrate setup |
| `M0-05-sqlc-setup.md` | sqlc configuration and first query |
| `M0-06-ci-pipeline.md` | GitHub Actions workflow |
| `M0-07-error-structure.md` | Standard API error response |
| `M0-08-middleware-stack.md` | Full middleware chain |
