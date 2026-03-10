# HR-Suite Platform — Architecture Decision Record & First-Order Thinking

**Version:** 1.1
**Date:** March 2026
**Status:** Approved for Development
**Changelog:** v1.1 — Auth updated to Email OTP (Phase 1), dynamic RBAC, HR_REVIEW state, department_heads + rating_adjustments tables, updated task breakdown

---

## 1. What Are We Building?

An internal 360-degree feedback platform for Motadata (~300-400 employees, scalable to 1,000+). The platform enables multi-stakeholder anonymous feedback collection for employee performance evaluation.

### 1.1 The Core Loop

```
Employees exist in the system
  → HR Admin creates a review cycle
    → Reviewers fill anonymous feedback forms
      → System calculates scores
        → Results are shown to the right people based on role
```

Every feature in this platform serves this loop.

### 1.2 Phase 1 Scope (This Build)

| Module                | Doc Reference | What It Does                                                                            |
| --------------------- | ------------- | --------------------------------------------------------------------------------------- |
| User Management       | Doc 02        | Employee CRUD, master data, hierarchy, bulk import/export                               |
| Cycle Management      | Doc 03        | Review cycle wizard, question templates, competencies, rating scales, reviewer mappings |
| Post-Launch Journey   | Doc 04        | Form filling, score calculation, admin overrides, publishing                            |
| Dashboard & Analytics | Doc 05        | Role-specific dashboards, reports, comparisons                                          |

### 1.3 What's NOT in Phase 1

| Excluded                  | Reason                                             |
| ------------------------- | -------------------------------------------------- |
| OKR Module                | Separate module, Phase 2                           |
| Organization Pulse        | Phase 2                                            |
| AI Analytics Engine       | Phase 2                                            |
| MS Teams Notifications    | Phase 2 (email only in Phase 1)                    |
| Multi-tenancy             | Single-tenant for now (Motadata internal use only) |
| Mid-Cycle Manager Reviews | Phase 2                                            |

---

## 2. Architecture Decisions

### ADR-001: Modular Monolith

**Decision:** Build as a modular monolith, not microservices.

**Rationale:**

- 1,000 users / 50-100 concurrent requests is trivially handled by a single Go binary
- Team is small — microservices add operational overhead without benefit
- Modules have clean boundaries via Go interfaces — can extract later if needed
- Single deployment, single database, simple operations

### ADR-002: Single-Tenant Architecture

**Decision:** No multi-tenancy. No tenant_id columns. Built for Motadata only.

**Rationale:**

- This is an internal tool, not a SaaS product
- Removes complexity from every query, every migration, every API
- If multi-tenancy is needed later, it can be added (but likely won't be)

### ADR-003: Tech Stack

| Layer            | Technology                     | Rationale                                                               |
| ---------------- | ------------------------------ | ----------------------------------------------------------------------- |
| Backend Language | Go 1.22+                       | Per best practices docs, production-grade, excellent concurrency        |
| Web Framework    | chi (lightweight router)       | Minimal, composable, follows stdlib patterns                            |
| Database         | PostgreSQL 16                  | ACID, JSONB, rich ecosystem, proven at this scale                       |
| DB Migrations    | golang-migrate                 | SQL-based migrations, version controlled, reversible                    |
| DB Query Layer   | sqlc                           | Type-safe Go code generated from SQL, maximum control                   |
| Frontend         | React 18 + TypeScript          | Component-based, large ecosystem                                        |
| Frontend Build   | Vite                           | Fast HMR, simple config                                                 |
| UI Components    | Ant Design (antd)              | Enterprise-grade tables, forms, layouts — perfect for admin dashboards |
| Authentication   | Email OTP (Phase 1), O365 SSO (Phase 2) | Phase 1: simple OTP via company email. Phase 2: O365 OAuth when ready |
| Email            | SMTP (configurable)            | Phase 1 notifications are email-only                                    |
| Containerization | Docker + Docker Compose        | Local dev environment                                                   |

### ADR-004: API Design

**Decision:** RESTful JSON API with versioned endpoints (`/api/v1/...`)

**Conventions:**

- Cursor-based pagination (per DB_RULES.md)
- Standard error response format with error codes
- Request validation via struct tags
- Separate DTOs for API layer (never expose domain types)

### ADR-005: Authentication Flow

**Phase 1: Email OTP**

```
User enters company email → Backend validates employee exists + active
  → Backend generates 6-digit OTP, sends via SMTP
  → User enters OTP → Backend validates (5min expiry, 3 attempts max)
  → Backend issues JWT (short-lived access + refresh token)
  → JWT contains: employee_id, email, permissions[], group
  → Frontend stores JWT, sends in Authorization header
  → Backend middleware extracts claims, sets context
```

**Phase 2: O365 OAuth SSO** (future enhancement, falls back to OTP if not configured)

**Key Rule:** No self-registration — HR Admin creates employees first. Employee must exist in DB before they can request an OTP.

### ADR-006: No Multi-Tenancy Simplifications

Since we're single-tenant, these are intentionally omitted:

- No `tenant_id` on any table
- No Row-Level Security policies
- No tenant context middleware
- No per-tenant rate limiting or quotas
- Connection pool can be simpler (no per-tenant isolation needed)

---

## 3. Project Structure

### 3.1 Backend (Go)

```
HR-Suite-Backend/
├── cmd/
│   └── api-server/
│       └── main.go                    # Entry point, DI wiring, graceful shutdown
├── internal/
│   ├── platform/                      # Shared infrastructure
│   │   ├── database/                  # DB connection, pool, transaction helper
│   │   ├── auth/                      # Email OTP (Phase 1), O365 OAuth (Phase 2), JWT
│   │   ├── middleware/                # Recovery, logging, CORS, auth, timeout, request-id
│   │   ├── email/                     # Email sending (SMTP)
│   │   ├── validator/                 # Request validation helpers
│   │   └── server/                    # HTTP server setup, graceful shutdown
│   ├── user/                          # User Management Module
│   │   ├── handler.go                 # HTTP handlers (API layer)
│   │   ├── service.go                 # Business logic
│   │   ├── repository.go             # Database queries
│   │   ├── model.go                   # Domain types
│   │   └── dto.go                     # Request/Response DTOs
│   ├── cycle/                         # Cycle Management Module
│   │   ├── handler.go
│   │   ├── service.go
│   │   ├── repository.go
│   │   ├── model.go
│   │   └── dto.go
│   ├── feedback/                      # Post-Launch Journey Module
│   │   ├── handler.go                 # Form filling + admin override handlers
│   │   ├── service.go                 # Form logic + score calculation
│   │   ├── scoring.go                 # Score calculation engine (isolated)
│   │   ├── repository.go
│   │   ├── model.go
│   │   └── dto.go
│   └── dashboard/                     # Dashboard & Analytics Module
│       ├── handler.go
│       ├── service.go
│       ├── repository.go
│       ├── model.go
│       └── dto.go
├── migrations/                        # SQL migration files (golang-migrate)
│   ├── 000001_create_master_data.up.sql
│   ├── 000001_create_master_data.down.sql
│   └── ...
├── sqlc/                              # sqlc configuration and generated code
│   ├── sqlc.yaml
│   ├── queries/                       # SQL query files for sqlc
│   │   ├── user.sql
│   │   ├── cycle.sql
│   │   ├── feedback.sql
│   │   └── dashboard.sql
│   └── generated/                     # Auto-generated Go code (DO NOT EDIT)
├── config/
│   └── config.go                      # Configuration loading (env vars)
├── docker-compose.yml                 # PostgreSQL + any local services
├── Makefile                           # dev, test, lint, build, migrate commands
├── go.mod
└── go.sum
```

### 3.2 Frontend (React)

```
HR-Suite-UI/
├── public/
├── src/
│   ├── main.tsx                       # Entry point
│   ├── App.tsx                        # Root component, routing
│   ├── api/                           # API client, request helpers
│   │   ├── client.ts                  # Axios/fetch wrapper with JWT
│   │   ├── user.ts                    # User management API calls
│   │   ├── cycle.ts                   # Cycle management API calls
│   │   ├── feedback.ts                # Feedback API calls
│   │   └── dashboard.ts              # Dashboard API calls
│   ├── components/                    # Shared components
│   │   ├── Layout/                    # App shell, sidebar, header
│   │   └── common/                    # Reusable components
│   ├── pages/                         # Route-level components
│   │   ├── auth/                      # Login, OAuth callback
│   │   ├── user-management/           # Employee list, create, edit, bulk import
│   │   ├── cycle-management/          # Cycle wizard, masters
│   │   ├── feedback/                  # Form filling, pending work
│   │   └── dashboard/                 # Role-specific dashboards
│   ├── hooks/                         # Custom React hooks
│   ├── store/                         # State management (React Query or Zustand)
│   ├── types/                         # TypeScript type definitions
│   └── utils/                         # Utility functions
├── index.html
├── vite.config.ts
├── tsconfig.json
├── package.json
└── .eslintrc.cjs
```

---

## 4. Database Schema Overview

### 4.1 Design Principles (from DATABASE_RULES.md)

- UUIDs for all primary keys (v7 preferred for sort order)
- `TIMESTAMPTZ` for all timestamps
- Soft delete via `deleted_at TIMESTAMPTZ` where needed
- `created_at`, `updated_at`, `created_by`, `updated_by` on every table
- `version` column for optimistic locking where concurrent updates are possible
- TEXT + CHECK constraints (no ENUMs)
- NOT NULL by default, NULL only when semantically meaningful
- Cursor-based pagination (no OFFSET)
- Indexes only for actual query patterns

### 4.2 Table Groups

**Master Data (seeded, read-only via app):**

- `groups` — IC, TM, HOD, CXO (cycle-level classification, system-defined, immutable)

**Master Data (seeded, admin-editable via UI):**

- `departments` — Hierarchical tree (parent_id, level, path, path_codes). Supports unlimited nesting (dept → sub-dept → team). Admin creates/edits/reorders/deactivates via UI.
- `locations` — Ahmedabad, Bangalore, etc. Admin CRUD via UI.
- `designations` — Software Engineer, Tech Lead, etc. Admin CRUD via UI.
- `reviewer_types` — Self, Reporting Manager, Peers, Subordinates, Cross-Functional. Code-based FK target referenced by 4+ tables.

**RBAC (Dynamic, managed via UI):**

- `roles` — Dynamic roles created by HR Admin (system-seeded: HR_ADMIN, EMPLOYEE)
- `permissions` — Granular permission registry (`module.action` format)
- `role_permissions` — Many-to-many (role ↔ permission)
- `employee_roles` — Many-to-many (employee ↔ role)

**User Management:**

- `employees` — Core employee data (includes `timezone` column for per-employee timezone)
- `department_heads` — Many-to-many (employee ↔ department) for HOD multi-department support. Cascading visibility: HOD of parent dept sees all descendant sub-depts.
- `otp_codes` — OTP records for email authentication (code, email, expires_at, attempts)
- `audit_log` — All state changes

**System Configuration:**

- `system_settings` — Key-value store for org-level config (org_timezone, org_name, OTP expiry, JWT TTLs, import limits). Admin-editable via settings UI.

**Cycle Management:**

- `competencies` — Competency definitions
- `question_templates` — Template containers
- `question_template_items` — Individual questions within templates
- `rating_scales` — Rating scale definitions
- `rating_scale_options` — Options within a rating scale (labels + values)
- `mapping_templates` — Reviewer mapping template definitions
- `mapping_template_rules` — Rules within a mapping template
- `cycles` — Review cycle instances
- `cycle_employees` — Employees included in a cycle
- `cycle_reviewer_assignments` — Who reviews whom
- `cycle_question_assignments` — Which template applies to which group
- `cycle_visibility_config` — Per-role visibility settings

**Feedback:**

- `feedback_forms` — Form instances (one per reviewer-reviewee pair per cycle)
- `feedback_responses` — Individual question responses within a form
- `feedback_scores` — Calculated scores (per-employee, per-competency, per-question)
- `rating_adjustments` — HR Review phase adjustments (type: EXCLUDE/OVERRIDE/DNC, reason, original preserved)

**Dashboard/Reports:**

- No separate tables needed — dashboard reads from feedback_scores + employees + cycles

---

## 5. Scale & Performance Considerations

### 5.1 Numbers

| Metric                 | Value                                          |
| ---------------------- | ---------------------------------------------- |
| Total employees        | 300-400 (current), 1000 (target)               |
| Concurrent users       | 50-100 (worst case)                            |
| Review cycles per year | 2-4                                            |
| Reviewers per employee | 8-15                                           |
| Questions per template | 10-20                                          |
| Total forms per cycle  | ~3000-8000 (1000 employees x 3-8 reviews each) |

### 5.2 What This Means

This is a **small scale** system. A single PostgreSQL instance and a single Go binary on modest hardware can handle this easily — but we still follow best practices because they're cheap to do upfront and expensive to add later.

- **In-memory caching:** Yes — for master data (roles, departments, etc.) and active cycle config. Cache-aside pattern with 5-15 min TTL. No Redis needed.
- **Rate limiting:** Yes — in-memory token bucket. Protects auth endpoints and prevents accidental API abuse.
- **Circuit breaker:** Yes — on SMTP email sends (Phase 1 external dependency). Phase 2: also on O365 OAuth.
- **No message queue needed** (email sending via bounded goroutine pool)
- **No read replicas needed**
- **No CDN needed** (Vite build serves static files)
- **Connection pool:** 25 max open, 10 idle

### 5.3 Best Practices We Follow Regardless of Scale

- Cursor-based pagination (per DATABASE_RULES.md)
- Proper indexes on query patterns
- Structured JSON logging with request IDs (slog)
- Graceful shutdown with connection draining
- 4-layer input validation (frontend → handler → service → DB constraints)
- SQL injection prevention (parameterized queries via sqlc)
- Error codes system (AUTH_1xxx, VAL_2xxx, BIZ_3xxx, SYS_5xxx)
- Optimistic locking (version column) on tables with concurrent updates
- Auto-updated timestamps via DB triggers
- Audit trail on all state-changing operations
- Timeouts on every external call (DB: 10s, HTTP: 30s, SMTP: 15s)
- Health check endpoints (/health/live, /health/ready)

> **Full technical specifications:** See `01-Technical-Design-Decisions.md` for exhaustive details on every pattern, convention, and component choice.

---

## 6. Module Dependency Graph

```
                    ┌─────────────────┐
                    │    Platform      │
                    │ (DB, Auth, Email │
                    │  Middleware)     │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
     ┌────────────┐  ┌─────────────┐  ┌──────────┐
     │    User     │  │   Cycle     │  │ Dashboard│
     │ Management  │  │ Management  │  │ Analytics│
     └──────┬─────┘  └──────┬──────┘  └────┬─────┘
            │               │               │
            │         ┌─────┴─────┐         │
            │         │           │         │
            └────────►│ Feedback  │◄────────┘
                      │ (Forms +  │
                      │  Scoring) │
                      └───────────┘

Dependencies:
- User ← standalone (foundation)
- Cycle ← depends on User (employees, groups)
- Feedback ← depends on User + Cycle
- Dashboard ← depends on User + Cycle + Feedback (read-only)
- Platform ← depended on by ALL modules
```

This dependency graph determines our build order.

---

## 7. Task Breakdown — Build Order

Each task is designed to be:

- **Small:** Completable in 1-3 focused sessions
- **Testable:** You can validate it works before moving on
- **Visible:** Has a demonstrable output (API endpoint, UI screen, or passing tests)
- **Independent:** Minimal coupling to unfinished tasks

### Phase 0: Project Foundation

| Task | What                                                                                | Validation                                     |
| ---- | ----------------------------------------------------------------------------------- | ---------------------------------------------- |
| 0.1  | Initialize Go backend: go.mod, project structure, Makefile                          | `make build` succeeds                        |
| 0.2  | Docker Compose: PostgreSQL 16                                                       | `docker compose up` → can connect to DB     |
| 0.3  | Database connection + migration setup (golang-migrate)                              | `make migrate-up` runs first empty migration |
| 0.4  | HTTP server + middleware stack (chi + recovery, logging, CORS, request-id, timeout) | `curl localhost:8080/health` returns 200     |
| 0.5  | sqlc setup + first generated code                                                   | `make gen` generates Go code from SQL        |
| 0.6  | Initialize React frontend: Vite + TypeScript + Ant Design + React Router            | `npm run dev` shows app shell with sidebar   |
| 0.7  | API client setup (Axios + interceptors for JWT)                                     | Frontend can call backend health endpoint      |

### Phase 1: User Management — Backend

| Task | What                                                                                               | Validation                                                     |
| ---- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 1.1  | Master data schema: roles, groups, departments (hierarchical), locations, designations, reviewer_types + seed data | Migration runs, tables seeded with predefined data             |
| 1.1b | System settings schema + seed (org_timezone, OTP/JWT config, import limits)                        | system_settings table seeded with defaults                     |
| 1.2  | Master data APIs: GET /groups (read-only). CRUD for /departments (tree), /locations, /designations, /reviewer-types. GET/PUT /system-settings. | curl returns seeded data, CRUD works for admin-editable masters |
| 1.3  | Employee table schema + migration                                                                  | Migration runs, table created                                  |
| 1.4  | Employee CREATE API: POST /api/v1/employees                                                        | Can create employee with all required fields, validations work |
| 1.5  | Employee READ APIs: GET /api/v1/employees (list + filters + pagination), GET /api/v1/employees/:id | List with filters returns correct data, pagination works       |
| 1.6  | Employee UPDATE API: PUT /api/v1/employees/:id                                                     | Can update editable fields, audit trail recorded               |
| 1.7  | Employee status APIs: POST /employees/:id/deactivate, /reactivate, /archive                        | Status changes work, business rules enforced                   |
| 1.8  | Reporting hierarchy: validation (no circular refs, manager must be active)                         | Creating circular hierarchy returns error                      |
| 1.9  | Audit log table + automatic logging of all employee changes                                        | Changes appear in audit_log table                              |
| 1.10 | Bulk import: POST /api/v1/employees/import (CSV upload, validate, preview, execute)                | Upload CSV, see validation errors, import succeeds             |
| 1.11 | Bulk export: GET /api/v1/employees/export (CSV download with filters)                              | Download CSV with correct data                                 |

### Phase 2: User Management — Frontend

| Task | What                                                                                             | Validation                            |
| ---- | ------------------------------------------------------------------------------------------------ | ------------------------------------- |
| 2.1  | Employee list page: table with columns, pagination, search                                       | See employee table with data from API |
| 2.2  | Employee list: filters (department tree dropdown, location, designation, group, role, status)    | Filters work correctly, dept tree with auto-select children |
| 2.3  | Employee create form: all fields, dropdowns from master data, validation                         | Can create employee via UI            |
| 2.4  | Employee edit form: pre-filled data, same validation                                             | Can edit employee via UI              |
| 2.5  | Employee status actions: deactivate/reactivate/archive with confirmation dialogs                 | Status changes via UI work            |
| 2.6  | Bulk import wizard: upload, validation preview, confirm, results                                 | Full import flow via UI               |
| 2.7  | Bulk export button: filtered CSV download                                                        | Download works                        |
| 2.8  | Master data screens: groups (read-only table). Departments (hierarchical tree CRUD — add sub-dept, edit, reorder, deactivate). Locations, designations, reviewer types (CRUD tables). System settings (key-value editor). | All master data screens accessible, dept tree editable |
| 2.9  | Organization hierarchy tree view                                                                 | Visual tree of reporting structure    |

### Phase 3: Authentication & RBAC

| Task | What                                                                                     | Validation                                        |
| ---- | ---------------------------------------------------------------------------------------- | ------------------------------------------------- |
| 3.1  | OTP auth backend: POST /api/v1/auth/request-otp (send OTP), POST /api/v1/auth/verify-otp (validate) | OTP sent to email, verified correctly, rate limited |
| 3.2  | OTP table schema + generation (6-digit, 5min expiry, 3 attempts, 5 requests/hour/email) | OTP rules enforced                                |
| 3.3  | JWT creation: access token (15min) + refresh token (7d httpOnly cookie)                  | Verified OTP returns JWT tokens                   |
| 3.4  | Auth middleware: validate JWT on protected routes, extract employee context              | Unauthenticated requests return 401               |
| 3.5  | Dynamic RBAC: permissions table, role_permissions table, permission-check middleware      | Permission-based access control works             |
| 3.6  | RBAC API: CRUD roles, assign/revoke permissions, list permissions                        | HR_ADMIN can create custom roles                  |
| 3.7  | Frontend: login page (email input), OTP verify page, token storage, protected routes     | Can log in via Email OTP and access the app       |
| 3.8  | Frontend: auto-refresh token, logout                                                     | Token refresh works, logout clears session        |
| 3.9  | Frontend: Role management screen (S35), Permission assignment screen (S36)               | HR_ADMIN can manage roles and permissions via UI  |

### Phase 4: Cycle Management — Backend (Masters)

| Task | What                                                                                    | Validation                                            |
| ---- | --------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| 4.1  | Competency master: schema + CRUD API                                                    | Create, list, update, delete competencies             |
| 4.2  | Rating scale master: schema + CRUD API (scale + options)                                | Create rating scale with options, list, update        |
| 4.3  | Question template master: schema + CRUD API (template + questions + competency mapping) | Create template with questions mapped to competencies |
| 4.4  | Mapping template master: schema + CRUD API (template + rules)                           | Create mapping template with reviewer type rules      |

### Phase 5: Cycle Management — Backend (Cycle Wizard)

| Task | What                                                                                       | Validation                                  |
| ---- | ------------------------------------------------------------------------------------------ | ------------------------------------------- |
| 5.1  | Cycle table schema + state machine (DRAFT→LAUNCHED→FORM_ACTIVE→FORM_CLOSED→HR_REVIEW→PUBLISHED) | Migration runs, state transitions validated |
| 5.2  | Wizard Step 1 API: Create cycle (name, dates, basic info)                                  | POST creates cycle in DRAFT state           |
| 5.3  | Wizard Step 2 API: Select employees for cycle                                              | Add/remove employees to cycle               |
| 5.4  | Wizard Step 3 API: Assign question templates to groups                                     | Map templates to employee groups            |
| 5.5  | Wizard Step 4 API: Configure reviewer mappings (auto-assign from template + manual adjust) | Reviewer assignments generated correctly    |
| 5.6  | Wizard Step 5 API: Set visibility config per role                                          | Save visibility settings                    |
| 5.7  | Wizard Step 6 API: Review summary + launch cycle                                           | Launch transitions to LAUNCHED state        |
| 5.8  | Cycle CRUD: list cycles, get cycle details, cancel/delete draft cycle                      | Manage cycles from API                      |

### Phase 6: Cycle Management — Frontend

| Task | What                                                                                          | Validation                     |
| ---- | --------------------------------------------------------------------------------------------- | ------------------------------ |
| 6.1  | Master management screens: competencies, rating scales, question templates, mapping templates | All CRUD screens work          |
| 6.2  | Cycle list page: table with status badges, actions                                            | See all cycles                 |
| 6.3  | Cycle wizard UI: Step 1 (basic info form)                                                     | Create cycle step 1            |
| 6.4  | Cycle wizard UI: Step 2 (employee selection with filters)                                     | Select employees for cycle     |
| 6.5  | Cycle wizard UI: Step 3 (template assignment per group)                                       | Assign question templates      |
| 6.6  | Cycle wizard UI: Step 4 (reviewer mapping - auto + manual)                                    | Configure reviewer assignments |
| 6.7  | Cycle wizard UI: Step 5 (visibility configuration)                                            | Set visibility rules           |
| 6.8  | Cycle wizard UI: Step 6 (review summary + launch)                                             | Review and launch cycle        |

### Phase 7: Post-Launch Journey — Backend

| Task | What                                                                        | Validation                                                                   |
| ---- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| 7.1  | Feedback form schema + form generation on cycle launch                      | Forms auto-created for all reviewer-reviewee pairs                           |
| 7.2  | Pending work API: GET /api/v1/feedback/pending (user's pending forms)       | Returns correct pending forms with privacy rules                             |
| 7.3  | Form data API: GET /api/v1/feedback/forms/:id (load form with questions)    | Returns form with questions, rating options, no numeric values for IC/TM/HOD |
| 7.4  | Save draft API: PUT /api/v1/feedback/forms/:id/draft                        | Partial save works, status changes to IN_PROGRESS                            |
| 7.5  | Submit form API: POST /api/v1/feedback/forms/:id/submit                     | Form submitted, locked, disappears from pending list                         |
| 7.6  | Cycle state transition: FORM_ACTIVE → FORM_CLOSED (auto on deadline)       | Non-submitted forms marked appropriately                                     |
| 7.7  | Score calculation engine: vertical scoring (final score per employee)       | Scores calculated correctly per formula                                      |
| 7.8  | Score calculation engine: horizontal scoring (per-competency, per-question) | Competency and question averages correct                                     |
| 7.9  | Score-to-label mapping                                                      | Numeric scores map to correct text labels                                    |
| 7.10 | Admin override: Fill-on-Behalf API                                          | Admin can fill form for a reviewer                                           |
| 7.11 | Admin override: Reopen Form API                                             | Reopen discards old, creates fresh form                                      |
| 7.12 | HR Review phase: rating_adjustments schema, FORM_CLOSED→HR_REVIEW transition | HR_REVIEW state active, adjustments table ready                              |
| 7.13 | HR Review API: exclude rating, override rating, mark DNC (with reason)      | Adjustments saved, original ratings preserved (immutable), scores recalculated |
| 7.14 | Publish flow: pre-publish checklist + publish action (from HR_REVIEW state) | Cycle transitions to PUBLISHED, scores visible                               |
| 7.15 | Email notifications: cycle launched, form reminders, OTP, published         | Emails sent at key touchpoints                                               |

### Phase 8: Post-Launch Journey — Frontend

| Task | What                                                                                 | Validation                             |
| ---- | ------------------------------------------------------------------------------------ | -------------------------------------- |
| 8.1  | Pending work overview page (self-feedback status + pending reviews list)             | Correct forms shown with privacy rules |
| 8.2  | Self-feedback form page (questions, rating selector with labels only, comments)      | Can fill and submit self-feedback      |
| 8.3  | Colleague feedback form page (same layout, anonymity notice)                         | Can fill and submit colleague feedback |
| 8.4  | Admin monitoring: cycle progress dashboard (per-employee, per-department completion) | Real-time progress visibility          |
| 8.5  | Admin override screens: fill-on-behalf, reopen form                                  | Admin override flows work              |
| 8.6  | HR Review dashboard (S37): review ratings, exclude/override/DNC with reasons         | HR Admin can adjust ratings before publish |
| 8.7  | Publish screen: pre-publish checklist + publish button (from HR_REVIEW state)        | Can publish cycle results              |

### Phase 9: Dashboard & Analytics

| Task | What                                                              | Validation                                   |
| ---- | ----------------------------------------------------------------- | -------------------------------------------- |
| 9.1  | IC dashboard: own results (labels only), self vs 360 comparison   | IC sees correct results                      |
| 9.2  | TM dashboard: own results + team member results (labels only)     | TM sees team data correctly                  |
| 9.3  | HOD dashboard: department-wide results                            | HOD sees department data                     |
| 9.4  | CXO/Admin dashboard: full org results with numeric + label toggle | Admin sees all data with numbers             |
| 9.5  | Competency drill-down views (per role visibility rules)           | Drill from overall → competency → question |
| 9.6  | PDF report generation                                             | Download PDF report per employee             |
| 9.7  | Historical trends (cross-cycle comparison)                        | Compare results across cycles                |

---

## 8. Cross-Cutting Concerns

### 8.1 Applied Throughout (Not Separate Tasks)

| Concern          | Approach                                                              |
| ---------------- | --------------------------------------------------------------------- |
| Input validation | Struct tags + validator library (every endpoint)                      |
| Error handling   | Domain errors → HTTP status mapping (per PRODUCTION_READINESS_RULES) |
| Logging          | Structured JSON logging with request_id on every request              |
| Audit trail      | All state-changing operations logged to audit_log table               |
| Authorization    | Middleware checks role before handler executes                        |
| SQL injection    | Prevented by sqlc (parameterized queries)                             |
| CORS             | Configured for frontend origin only                                   |

### 8.2 Testing Strategy

| Level             | What                                                      | When                               |
| ----------------- | --------------------------------------------------------- | ---------------------------------- |
| Unit tests        | Service layer business logic, scoring engine              | Written with each backend task     |
| Integration tests | Repository layer against real PostgreSQL (testcontainers) | Written with each backend task     |
| API tests         | HTTP endpoint testing (handler layer)                     | Written with each backend task     |
| Frontend tests    | Component tests for critical flows (form submission)      | Written with complex UI components |

---

## 9. Local Development Setup

```
Prerequisites:
- Go 1.22+
- Node.js 20+ (with npm)
- Docker + Docker Compose
- golang-migrate CLI
- sqlc CLI

Quick Start:
1. docker compose up -d          # Start PostgreSQL
2. make migrate-up               # Run migrations
3. make seed                     # Seed master data
4. make dev                      # Start Go server (hot reload with air)
5. cd ../HR-Suite-UI && npm run dev  # Start React frontend
```

---

**End of Document**

This document is the single source of truth for architecture decisions. All implementation tasks reference this document. Any changes to architecture must be documented here first.
