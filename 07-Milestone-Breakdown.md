# Milestone & Task Breakdown

**Version:** 2.0
**Date:** March 2026
**Source:** All docs in `Documentation/` and `Documentation/360_Feedback_Module/`
**Context:** Solo developer. Each task = 1 visible deliverable (commit-level). Includes DB, API, UI, Test, and Doc tasks.

---

## How to Read This Document

- **Milestones** = major feature groups, done in order (dependencies flow top-down)
- **Tasks** = individual deliverables, each one produces a visible change
- **Type:** DB = migration/schema, API = backend endpoint/logic, UI = frontend screen/component, Test = test suite/cases, Doc = documentation
- **Depends On** = task IDs that must be done first (within same milestone, cross-milestone deps are implicit)
- Every task should be completable in a single work session and result in a testable commit

---

## Milestone Overview

| # | Milestone | Tasks | What You'll Have When Done |
| --- | --- | --- | --- |
| M0 | Project Setup | 8 | Running Go server + React app + PostgreSQL, CI pipeline |
| M1 | Authentication | 14 | Email OTP login, JWT tokens, session management |
| M2 | RBAC & Permissions | 13 | Dynamic roles, 30 permissions, role management UI |
| M3 | Employee Management | 18 | Employee CRUD, departments, locations, designations, groups |
| M4 | Bulk Import & HOD | 12 | CSV import wizard, department heads (multi-dept), org hierarchy |
| M5 | Master Modules | 16 | Competency, Rating Scale, Question Template, Mapping Template masters |
| M6 | Cycle Wizard | 18 | 6-step cycle creation wizard, state machine (DRAFT → LAUNCHED) |
| M7 | Form Filling | 16 | Form generation, self/colleague feedback, draft save, submission, notifications |
| M8 | Scoring & Overrides | 13 | Score calculation, Fill on Behalf, Reopen Form, recalculation |
| M9 | HR Review & Publish | 14 | HR Review dashboard, rating adjustments, publishing flow |
| M10 | IC & TM Dashboards | 12 | IC dashboard (own results), TM dashboard (team view) |
| M11 | HOD & Admin Dashboards | 14 | HOD dashboard (multi-dept), Admin dashboard (org-wide, reviewer type breakdown) |
| M12 | Reports & Comparisons | 14 | PDF reports, CSV export, comparison tool, historical trends |
| M13 | App Shell & Polish | 10 | Layout, error pages, accessibility, E2E tests, security audit |

**Total: ~182 tasks across 14 milestones**

---

## M0: Project Setup

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M0-01 | Initialize Go project | API | Go module with `cmd/server/main.go`, chi router, `/health` endpoint returning 200 | — |
| M0-02 | Initialize React project | UI | Vite + React 18 + TypeScript strict + Ant Design + TanStack Query + Zustand + Tailwind | — |
| M0-03 | PostgreSQL setup | DB | Docker Compose with PG 16, `.env.example` with DB connection vars | — |
| M0-04 | Migration tooling | DB | golang-migrate integrated, first migration (extensions: `uuid-ossp`, `pgcrypto`) | M0-03 |
| M0-05 | sqlc setup | API | sqlc config, first query file, generated Go types | M0-04 |
| M0-06 | CI pipeline | Doc | GitHub Actions: lint (golangci-lint + ESLint), test, build on every push | M0-01, M0-02 |
| M0-07 | API error response structure | API | Standard error handler: `{error: {code, message, details, traceId}}`, error codes enum | M0-01 |
| M0-08 | Middleware stack | API | Recovery → RequestID → Logging (slog JSON) → CORS → Timeout middleware chain | M0-01 |

---

## M1: Authentication

**Source:** `06-Auth-RBAC-Design.md` §1–4

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M1-01 | `otp_codes` table | DB | Migration: `otp_codes` (id, employee_id, email, otp_hash, expires_at, attempts, max_attempts, is_used, is_invalidated, created_at, ip_address, user_agent) | M0-04 |
| M1-02 | `refresh_tokens` table | DB | Migration: `refresh_tokens` (id, employee_id, token_hash, family_id, expires_at, revoked_at, created_at, ip_address, user_agent) | M0-04 |
| M1-03 | `auth_audit_log` table | DB | Migration: `auth_audit_log` (id, employee_id, event_type, ip_address, user_agent, metadata JSONB, created_at) | M0-04 |
| M1-04 | OTP request endpoint | API | `POST /api/v1/auth/otp/request` — validate email exists, generate 6-digit OTP (crypto/rand), bcrypt hash, store, send via SMTP, constant-time response | M1-01 |
| M1-05 | OTP verify endpoint | API | `POST /api/v1/auth/otp/verify` — validate OTP against hash, check expiry (5 min), check attempts (max 3), mark used, generate JWT access token (15 min) + refresh token (7 days), set httpOnly cookies | M1-01, M1-02 |
| M1-06 | Token refresh endpoint | API | `POST /api/v1/auth/refresh` — validate refresh token, rotate (new pair, revoke old), detect theft via family violation → revoke entire family | M1-02 |
| M1-07 | Logout endpoint | API | `POST /api/v1/auth/logout` — revoke refresh token, clear cookies | M1-02 |
| M1-08 | Rate limiting (auth) | API | Per-email: 5 OTP/hour, per-IP: 20/hour, per-OTP: 3 attempts. Return 429 with Retry-After. In-memory store. | M1-04 |
| M1-09 | Auth middleware | API | Extract JWT from httpOnly cookie, validate signature + expiry, populate request context (user ID, email, permissions). 401 on invalid. | M1-05 |
| M1-10 | Auth audit logging | API | Log all auth events: OTP_REQUESTED, OTP_VERIFIED, OTP_FAILED, LOGIN_SUCCESS, TOKEN_REFRESHED, LOGOUT | M1-03 |
| M1-11 | Login page (S01) | UI | Email input, `@company.com` validation, "Send OTP" button, loading state, error messages (not found, rate limited) | — |
| M1-12 | OTP verification page (S02) | UI | 6-digit input with auto-advance, paste support, countdown timer (5 min), "Resend Code", "Use different email" link, attempt counter, error states | M1-11 |
| M1-13 | Session expired page (S03) | UI | "Session expired" message, "Log in again" button → S01. Auto-redirect via 401 interceptor. | M1-11 |
| M1-14 | Auth tests | Test | Unit: OTP generation, hash verification, JWT claims, rate limiting. Integration: full login flow (request → verify → access → refresh → logout). Edge cases: expired OTP, max attempts, stolen refresh token. | M1-04 to M1-10 |

---

## M2: RBAC & Permissions

**Source:** `06-Auth-RBAC-Design.md` §5–9

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M2-01 | `permissions` table + seed | DB | Migration: `permissions` (id, module, action, description). Seed 30 permissions across 8 modules. | M0-04 |
| M2-02 | `roles` table + seed | DB | Migration: `roles` (id, name, description, is_system, is_active, created_at, updated_at). Seed: HR_ADMIN (all 30 perms), EMPLOYEE (3 base perms). | M0-04 |
| M2-03 | `role_permissions` table | DB | Migration: `role_permissions` (role_id, permission_id, PRIMARY KEY). Seed system role mappings. | M2-01, M2-02 |
| M2-04 | `employee_roles` table | DB | Migration: `employee_roles` (employee_id, role_id, assigned_at, assigned_by). | M2-02 |
| M2-05 | Permission list endpoint | API | `GET /api/v1/permissions` — return all 30 permissions grouped by module | M2-01 |
| M2-06 | Role CRUD endpoints | API | `GET/POST/PUT/DELETE /api/v1/roles` — list, create, update, deactivate roles. System roles (HR_ADMIN, EMPLOYEE) immutable. | M2-02 |
| M2-07 | Role-permission assignment | API | `PUT /api/v1/roles/:id/permissions` — set all permissions for a role (bulk replace). Validate: system roles immutable. | M2-03 |
| M2-08 | Employee-role assignment | API | `PUT /api/v1/employees/:id/roles` — assign/remove roles. EMPLOYEE role mandatory (cannot remove). Recompute permissions in JWT on next refresh. | M2-04 |
| M2-09 | RequirePermission middleware | API | `RequirePermission("cycles.launch")` — check JWT permissions claim, return 403 if missing. Support: RequireAnyPermission, RequireAllPermissions. | M1-09 |
| M2-10 | Role Management screen (S35) | UI | Table: role name, permission count, user count, status, actions. System roles read-only. "Create Role" button → modal. Edit/deactivate for custom roles. | — |
| M2-11 | Permission Assignment screen (S36) | UI | Permissions grouped by module. Per-permission checkboxes. "Select All" per module. Search. Counter ("8 of 30"). Impact warning (affected employees). Save/Cancel. | M2-10 |
| M2-12 | Frontend permission enforcement | UI | `<Can permission="x">` component, `<PermissionRoute>` guard, `useHasPermission()` hook, navigation menu visibility. 403 page for unauthorized access. | — |
| M2-13 | RBAC tests | Test | Unit: permission resolution (union of roles), RequirePermission middleware. Integration: create role → assign perms → assign to employee → verify access. Edge cases: system role immutability, EMPLOYEE role mandatory, permission propagation on refresh. | M2-05 to M2-09 |

---

## M3: Employee Management

**Source:** `02-User-Management-Module 1.md` §2–3

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M3-01 | `departments` table (hierarchical) | DB | Migration: `departments` (id, parent_id, name, code, level, path, path_codes, is_active, sort_order, created_at, updated_at, created_by, updated_by). Indexes: parent_id, path text_pattern_ops, (parent_id, sort_order). UNIQUE on code, path. CHECK: parent_id IS NULL ↔ level = 0. | M0-04 |
| M3-01b | `reviewer_types` table + seed | DB | Migration: `reviewer_types` (id, name, code, description, category, is_system, is_active, sort_order, ...). Seed: self, reporting_manager, peers, subordinates, cross_functional. UNIQUE on code, name. | M0-04 |
| M3-01c | `system_settings` table + seed | DB | Migration: `system_settings` (key TEXT PK, value JSONB, description, is_editable, updated_at, updated_by). Seed: org_timezone, org_name, otp_expiry, JWT TTLs, max_import_rows. | M0-04 |
| M3-02 | `locations` table | DB | Migration: `locations` (id, name, code, is_active, created_at, updated_at, created_by, updated_by). UNIQUE on name, code. | M0-04 |
| M3-03 | `designations` table | DB | Migration: `designations` (id, name, code, is_active, created_at, updated_at, created_by, updated_by). UNIQUE on name, code. | M0-04 |
| M3-04 | `groups` table + seed | DB | Migration: `groups` (id, name, code, is_system, is_active, sort_order). Seed: IC, TM, HOD, CXO. | M0-04 |
| M3-05 | `employees` table | DB | Migration: `employees` (id, full_name, email UNIQUE, employee_code UNIQUE, department_id, location_id, designation_id, group_id, reporting_manager_id, timezone DEFAULT 'Asia/Kolkata', date_of_joining, status, created_at, updated_at, created_by, updated_by, version, deleted_at). Indexes on email, department_id, group_id, status, reporting_manager_id, full_name text_pattern_ops, (created_at, id). | M3-01 to M3-04 |
| M3-06 | Department CRUD endpoints (tree) | API | `GET /api/v1/departments` (returns tree, supports `?flat=true`), `POST` (create with parent_id), `PUT /:id` (update, move to new parent — cascades path update), `PUT /:id/deactivate` (cascade to descendants, fails if active employees). Permission: `masters.departments`. | M3-01 |
| M3-06b | Reviewer types CRUD endpoints | API | `GET /api/v1/reviewer-types` (list all), `POST` (create custom type), `PUT /:id` (update), `PUT /:id/deactivate`. System types (self, reporting_manager) immutable. Permission: `masters.reviewer_types`. | M3-01b |
| M3-06c | System settings endpoints | API | `GET /api/v1/system-settings` (all settings), `PUT /api/v1/system-settings` (batch update). Permission: `settings.system_settings`. | M3-01c |
| M3-07 | Location CRUD endpoints | API | `GET/POST/PUT/DELETE /api/v1/locations` | M3-02 |
| M3-08 | Designation CRUD endpoints | API | `GET/POST/PUT/DELETE /api/v1/designations` | M3-03 |
| M3-09 | Group CRUD endpoints | API | `GET/POST/PUT/DELETE /api/v1/groups` — system groups immutable | M3-04 |
| M3-10 | Employee create endpoint | API | `POST /api/v1/employees` — validate email uniqueness, referential integrity (dept, group, reporting_manager exist). Permission: `employees.create`. Auto-assign EMPLOYEE role. | M3-05 |
| M3-11 | Employee read/list endpoint | API | `GET /api/v1/employees` — cursor pagination, search (name/email/code), filters (department, location, designation, group, status), sort. `GET /api/v1/employees/:id`. Permission: `employees.read`. | M3-05 |
| M3-12 | Employee update endpoint | API | `PUT /api/v1/employees/:id` — optimistic locking (version check). Permission: `employees.update`. | M3-05 |
| M3-13 | Employee deactivate/archive | API | `POST /api/v1/employees/:id/deactivate`, `POST /api/v1/employees/:id/archive` — safeguards: sole reviewer in active cycle, only HOD of dept. Permission: `employees.deactivate`/`employees.archive`. | M3-05 |
| M3-14 | Master Data screen (S08) | UI | Tabbed view: Groups (read-only), Departments (hierarchical tree CRUD — add sub-dept, edit, reorder, deactivate with cascade), Locations (CRUD table), Designations (CRUD table), Reviewer Types (CRUD table, system types immutable). System Settings tab (key-value editor). | — |
| M3-15 | Employee List screen (S04) | UI | Table: name, email, code, department, designation, group, status. Search bar, filter dropdowns, sort, cursor pagination. "Add Employee" button → S05. Row click → S06. | — |
| M3-16 | Create Employee screen (S05) | UI | Form: all fields with dropdowns for references, searchable reporting manager, date picker. Validation: email format + uniqueness, required fields. | M3-15 |
| M3-17 | Employee Detail screen (S06) | UI | View/edit profile (inline edit). Tabs: Profile, Roles (assign/remove), Activity. Status actions: Deactivate, Archive (confirmation + safeguard warnings). | M3-15 |
| M3-18 | Employee management tests | Test | Unit: validation rules, deactivation safeguards. Integration: CRUD flow, filter/search/pagination, deactivation with safeguard check. Edge cases: duplicate email, deactivate sole reviewer, circular reporting. | M3-06 to M3-13 |

---

## M4: Bulk Import, Department Heads & Org Hierarchy

**Source:** `02-User-Management-Module 1.md` §3.7, §3.9

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M4-01 | `department_heads` table | DB | Migration: `department_heads` (id, employee_id, department_id, assigned_at, assigned_by, UNIQUE(employee_id, department_id)). FK to employees and departments. | M3-05, M3-01 |
| M4-02 | CSV import endpoint | API | `POST /api/v1/employees/import` — multipart upload, parse CSV, validate per-row (required fields, email format, referential integrity), return validation report. Permission: `employees.import`. | M3-05 |
| M4-03 | CSV import confirm | API | `POST /api/v1/employees/import/confirm` — batch insert validated rows. Return success/fail counts. | M4-02 |
| M4-04 | CSV template download | API | `GET /api/v1/employees/import/template` — return CSV template with headers + sample rows | — |
| M4-05 | Employee CSV export | API | `GET /api/v1/employees/export` — export current filtered list as CSV. Permission: `employees.export`. | M3-11 |
| M4-06 | Department head CRUD | API | `GET/POST/DELETE /api/v1/department-heads` — assign/remove HOD-department mapping. Validate: employee must have HOD group. `GET /api/v1/department-heads/mine` for authenticated HOD. | M4-01 |
| M4-07 | Org hierarchy endpoint | API | `GET /api/v1/employees/hierarchy` — return tree structure (reporting relationships). Filter by department. | M3-05 |
| M4-08 | Bulk Import Wizard (S07) | UI | 5-step: (1) Download template, (2) Upload CSV + progress, (3) Column mapping preview, (4) Validation report (per-row errors), (5) Confirm & import with progress bar. | — |
| M4-09 | Department Heads tab (S08) | UI | New tab in Master Data: department → HOD(s) table. "Assign HOD" action (searchable dropdown, HOD-group filter). Remove HOD. Shows multi-dept HODs. | M3-14 |
| M4-10 | Org Hierarchy screen (S09) | UI | Interactive tree. Expand/collapse nodes. Node: name, designation, department. Search + highlight. Filter by department. | — |
| M4-11 | Export button on Employee List | UI | "Export CSV" button on S04. Exports current filtered view. | M3-15 |
| M4-12 | Bulk import & dept heads tests | Test | Unit: CSV parsing, row validation. Integration: upload → validate → confirm → verify employees created. Dept heads: assign HOD to multiple depts, verify scope. Edge cases: duplicate email in CSV, missing required fields, non-HOD employee as dept head. | M4-02 to M4-07 |

---

## M5: Master Modules

**Source:** `03-Cycle-Management-Design.md` §3

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M5-01 | `competencies` table | DB | Migration: `competencies` (id, name, description, applicable_groups JSONB, is_active, created_at, updated_at) | M0-04 |
| M5-02 | `rating_scales` + `rating_scale_options` tables | DB | Migration: `rating_scales` (id, name, is_default, is_active), `rating_scale_options` (id, scale_id, value, label, description, color, sort_order). Seed default 4-point Impact scale. | M0-04 |
| M5-03 | `question_templates` + `question_sets` + `questions` tables | DB | Migration: templates, sets (per group), questions (text, competency_id, sort_order, comment_enabled). | M5-01, M5-02 |
| M5-04 | `mapping_templates` + `mapping_template_entries` tables | DB | Migration: templates, entries (employee_id, reviewer_id, reviewer_type). | M3-05 |
| M5-05 | Competency CRUD endpoints | API | `GET/POST/PUT/DELETE /api/v1/competencies` — with applicable_groups filter. Cannot deactivate if in active cycle. | M5-01 |
| M5-06 | Rating Scale CRUD endpoints | API | `GET/POST/PUT/DELETE /api/v1/rating-scales` — min 2, max 10 options. Cannot modify if in active cycle. | M5-02 |
| M5-07 | Question Template CRUD endpoints | API | `GET/POST/PUT/DELETE /api/v1/question-templates` — includes question sets per group, questions with ordering. Clone endpoint: `POST /api/v1/question-templates/:id/clone`. | M5-03 |
| M5-08 | Default question auto-load | API | When competency added to a group's question set, auto-populate default questions for that competency. | M5-07 |
| M5-09 | Mapping Template CRUD endpoints | API | `GET/POST/PUT/DELETE /api/v1/mapping-templates` — with reviewer type labels. Clone endpoint. Import from previous cycle. | M5-04 |
| M5-10 | Competency Master screen (S13) | UI | Table: name, description, applicable groups (checkboxes), status. CRUD. Deactivation warning if in use. | — |
| M5-11 | Rating Scale Master screen (S14) | UI | Table of scales with "Default" badge. Detail: ordered options (value, label, color swatch, description). Add/remove/reorder. Color picker. Form preview. | — |
| M5-12 | Question Template Master (S15) | UI | Template builder. Tabs: IC, TM, HOD. Competencies as collapsible sections. Questions: drag-to-reorder, add/remove, toggle comment. Rating scale selector. Clone action. | — |
| M5-13 | Mapping Template Master (S16) | UI | Employee → reviewer assignment table. Reviewer type dropdown (Peer, RM, Subordinate, Cross-fn, CXO, Custom). Bulk import from CSV. Bidirectional view toggle. | — |
| M5-14 | Master module validation rules | API | Cannot deactivate competency/scale/template if used in active cycle (LAUNCHED/FORM_ACTIVE/FORM_CLOSED/HR_REVIEW). Error message includes cycle name. | M5-05 to M5-09 |
| M5-15 | Master module tests | Test | Unit: validation rules (min/max options, active cycle guard). Integration: CRUD for all 4 masters, clone, default question auto-load. Edge cases: deactivate in-use master, clone with modified questions, reorder questions. | M5-05 to M5-09 |
| M5-16 | Question template CSV import | API | Bulk import questions from CSV into a template. Headers: competency, question_text, comment_enabled. | M5-07 |

---

## M6: Cycle Wizard & State Machine

**Source:** `03-Cycle-Management-Design.md` §4–5

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M6-01 | `cycles` table | DB | Migration: `cycles` (id, name, description, type, state, created_at, updated_at, created_by, version) | M0-04 |
| M6-02 | `cycle_timelines` table | DB | Migration: `cycle_timelines` (cycle_id, form_open_date, form_close_date, form_days, auto_advance, reminder_schedule JSONB) | M6-01 |
| M6-03 | `cycle_question_sets` table | DB | Migration: links cycle → question template per group, with optional per-cycle overrides | M6-01, M5-03 |
| M6-04 | `cycle_reviewer_mappings` table | DB | Migration: `cycle_reviewer_mappings` (id, cycle_id, reviewee_id, reviewer_id, reviewer_type, is_self) | M6-01, M3-05 |
| M6-05 | `cycle_visibility_config` table | DB | Migration: per-role visibility settings (JSON or columns for each toggle) | M6-01 |
| M6-06 | `audit_log` table | DB | Migration: `audit_log` (id, cycle_id, action, performer_id, target_type, target_id, data JSONB, created_at). Indexes on cycle_id, action, created_at. | M0-04 |
| M6-07 | Cycle create + draft save | API | `POST /api/v1/cycles` — creates DRAFT cycle. `PUT /api/v1/cycles/:id` — update config (steps 1-5 data). Auto-save support. Permission: `cycles.create`. | M6-01 |
| M6-08 | Wizard Step 1-2 API | API | Save basic info (name, description, type) + timeline (dates, auto-advance, reminders). Validation: unique name, valid date range. | M6-07 |
| M6-09 | Wizard Step 3 API | API | Select question template per group. Store in `cycle_question_sets`. Support per-cycle question customization. | M6-03 |
| M6-10 | Wizard Step 4 API | API | Reviewer mappings: import from template or manual. Store in `cycle_reviewer_mappings` with reviewer type labels. Validation: every reviewee has ≥ 1 reviewer. | M6-04 |
| M6-11 | Wizard Step 5 API | API | Visibility configuration: per-role toggle settings. Store in `cycle_visibility_config`. | M6-05 |
| M6-12 | State machine engine | API | 6-state machine with transition validation. DRAFT → LAUNCHED (all steps valid). Overlap prevention: only 1 active cycle (LAUNCHED/FORM_ACTIVE/FORM_CLOSED/HR_REVIEW). `POST /api/v1/cycles/:id/launch`. Permission: `cycles.launch`. | M6-07, M6-06 |
| M6-13 | Cycle list endpoint | API | `GET /api/v1/cycles` — list with state badge, dates, participant count. Filter by state. Permission: `cycles.read`. | M6-01 |
| M6-14 | Cycle List screen (S10) | UI | Table: name, state badge, dates, participants, actions. Filter by state. "Create Cycle" button. Row click → S12. | — |
| M6-15 | Cycle Wizard screen (S11) | UI | 6-step wizard with step indicator, back/next, save-as-draft. Step 1: basic info form. Step 2: date pickers + auto-advance toggle. Step 3: template selector per group + preview. Step 4: reviewer mapping table + import. Step 5: visibility toggle matrix. Step 6: summary + validation checklist + "Complete Setup". | — |
| M6-16 | Cycle Detail screen (S12) | UI | View config (read-only after LAUNCHED). State badge. Action buttons per state (Open Forms, Close Forms, Begin Review, Publish). Tabs: Config, Progress, Audit Log. | — |
| M6-17 | Audit log viewer | API | `GET /api/v1/cycles/:id/audit` — paginated audit log. Filter by action, date range. | M6-06 |
| M6-18 | Cycle management tests | Test | Unit: state machine transitions (valid + invalid), overlap prevention, step validation. Integration: full wizard flow (create draft → fill steps → launch). Edge cases: launch with missing steps, overlap attempt, auto-advance config. | M6-07 to M6-12 |

---

## M7: Form Filling & Notifications

**Source:** `04-Post-Launch-Journey-Design.md` §2–3

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M7-01 | `form_instances` table | DB | Migration: `form_instances` (id, cycle_id, reviewer_id, reviewee_id, form_type (self/colleague), reviewer_type, status (not_started/in_progress/submitted/missed), submitted_at, created_at) | M6-01, M3-05 |
| M7-02 | `form_responses` table | DB | Migration: `form_responses` (id, form_instance_id, question_id, rating_value, comment_text, is_draft, created_at, updated_at) | M7-01 |
| M7-03 | `notification_queue` table | DB | Migration: `notification_queue` (id, type, recipient_id, recipient_email, cycle_id, subject, body, status, sent_at, created_at) | M0-04 |
| M7-04 | LAUNCHED → FORM_ACTIVE transition | API | `POST /api/v1/cycles/:id/open-forms` — validate launch_date ≤ today, generate form_instances for all reviewer-reviewee mappings, trigger notifications. Permission: `cycles.launch`. | M7-01, M6-12 |
| M7-05 | Form generation logic | API | Create form_instances from cycle_reviewer_mappings. Self-feedback forms (is_self=true) + colleague forms. Set status = not_started. | M7-01 |
| M7-06 | Pending forms endpoint | API | `GET /api/v1/feedback/pending` — return authenticated user's pending forms grouped by self/colleague. Status badges. Count. | M7-01 |
| M7-07 | Form data endpoint | API | `GET /api/v1/feedback/forms/:id` — return questions (from cycle's template for reviewee's group), rating options, existing draft data. Permission check: reviewer must match authenticated user. | M7-01, M7-02 |
| M7-08 | Draft save endpoint | API | `PUT /api/v1/feedback/forms/:id/draft` — save partial responses. Mark form as in_progress. Auto-save support. | M7-02 |
| M7-09 | Form submit endpoint | API | `POST /api/v1/feedback/forms/:id/submit` — validate all questions answered. Save final. Mark submitted. Immutable after submit. No-trace: disappears from reviewer's pending list. Permission: `feedback.submit`. | M7-02 |
| M7-10 | FORM_ACTIVE → FORM_CLOSED | API | Auto (if auto-advance + form days expired — cron job) OR manual `POST /api/v1/cycles/:id/close-forms`. Mark pending forms as "Missed". Permission: `cycles.close`. | M7-01, M6-12 |
| M7-11 | Email notification service | API | SMTP integration. Send emails for: forms open, reminders, form closed. Queue-based (write to notification_queue, process async). | M7-03 |
| M7-12 | Scheduled reminder cron | API | Cron job: send reminders at configured intervals to reviewers with pending forms during FORM_ACTIVE. | M7-11, M6-02 |
| M7-13 | Pending Work Overview (S17) | UI | Two sections: self-feedback card (status), colleague reviews list (reviewee names, status badges). Counter "3 of 7". Click → S18/S19. | — |
| M7-14 | Self-Feedback Form (S18) | UI | Questions by competency. Rating: clickable label buttons (NOT numeric). Optional comment. Auto-save indicator. "Save Draft" + "Submit". Confirmation dialog on submit. | — |
| M7-15 | Colleague Feedback Form (S19) | UI | Same as S18 but for colleague. Reviewee name at top. After submit: disappears from pending (no-trace). | — |
| M7-16 | Form filling tests | Test | Unit: form validation (all questions required), draft save. Integration: open forms → fill draft → submit → verify disappeared from pending. Edge cases: submit partial form (rejected), auto-save conflict, submit after FORM_CLOSED (rejected). | M7-04 to M7-10 |

---

## M8: Score Calculation & Admin Overrides

**Source:** `04-Post-Launch-Journey-Design.md` §4–5

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M8-01 | `calculated_scores` table | DB | Migration: `calculated_scores` (id, cycle_id, employee_id, score_type (final/competency/question/reviewer_type), dimension_id, score NUMERIC(5,2), reviewer_count, created_at, updated_at). Indexes on cycle_id + employee_id. | M0-04 |
| M8-02 | Vertical score calculation | API | Per-reviewer averages → weighted final score. Trigger on FORM_CLOSED. Insufficient data detection (< min reviewers). | M8-01, M7-02 |
| M8-03 | Horizontal score calculation | API | Per-competency averages across all reviewers. Per-question averages. Per-reviewer-type averages. Store all dimensions. | M8-01, M7-02 |
| M8-04 | Score-to-label mapping | API | Map numeric scores to labels using cycle's config (or default Rating Scale). Label + color returned alongside scores. | M8-02, M5-02 |
| M8-05 | Admin progress endpoint | API | `GET /api/v1/cycles/:id/progress` — org-wide: per-department, per-employee completion rates. Status only (no form content). Permission: `cycles.read`. | M7-01 |
| M8-06 | Fill on Behalf endpoint | API | `POST /api/v1/feedback/fill-on-behalf` — admin fills for absent reviewer. Required: reviewer_id, reviewee_id, reason, responses. Marked as admin-filled. Triggers recalculation. Permission: `feedback.fill_on_behalf`. | M7-02, M8-02 |
| M8-07 | Reopen Form endpoint | API | `POST /api/v1/feedback/:id/reopen` — old submission preserved in audit. New blank form created. New deadline. Triggers recalc on resubmission. Permission: `feedback.reopen`. | M7-01, M6-06 |
| M8-08 | Score recalculation | API | Recalculate affected employee's scores after Fill on Behalf or Reopen resubmission. Log previous vs new score in audit. | M8-02, M8-03 |
| M8-09 | Admin send reminder | API | `POST /api/v1/cycles/:id/reminders` — manual reminder to specific pending reviewers. Permission: `feedback.reopen`. | M7-11 |
| M8-10 | Admin Progress Monitor (S20) | UI | Completion by department (bar chart), by group, per-employee status table. "Send Reminder" button. "Fill on Behalf" + "Reopen" action buttons per row. Export progress CSV. | — |
| M8-11 | Fill on Behalf screen (S21) | UI | Select reviewer + reviewee. Fill form. Reason field (required). Confirmation: "Recorded as admin-filled." | — |
| M8-12 | Reopen Form modal (S22) | UI | Modal: select reviewer, set new deadline, enter reason. Warning about previous submission preserved. | — |
| M8-13 | Score calculation tests | Test | Unit: vertical scoring formula, horizontal scoring, insufficient data detection, score-to-label mapping. Integration: fill forms → close → verify scores calculated correctly. Recalculation after Fill on Behalf. Edge cases: all reviewers missed (insufficient data), single reviewer, score boundary for label mapping. | M8-02 to M8-08 |

---

## M9: HR Review & Publishing

**Source:** `04-Post-Launch-Journey-Design.md` §7.3, §8

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M9-01 | `rating_adjustments` table | DB | Migration: `rating_adjustments` (id, cycle_id, reviewee_id, reviewer_id, adjustment_type (EXCLUDE/OVERRIDE/DNC), question_id, original_value, new_value, reason, adjusted_by, adjusted_at, reverted_at, reverted_by) | M0-04 |
| M9-02 | FORM_CLOSED → HR_REVIEW | API | Auto after score calculation completes OR manual `POST /api/v1/cycles/:id/begin-review`. | M8-02, M6-12 |
| M9-03 | HR Review data endpoint | API | `GET /api/v1/cycles/:id/review` — all employees with scores, per-reviewer detail (with identities), auto-flags. Filters: department, flag type, search. Permission: `hr_review.view`. | M9-01, M8-01 |
| M9-04 | Auto-flagging engine | API | Flag anomalies: Low (score < threshold), High (score > threshold), Gap (self vs 360 > 1 label), Outlier (reviewer deviates > 1.5 from mean), Coverage (< min reviewers). Configurable thresholds. | M8-01 |
| M9-05 | Rating adjustment endpoint | API | `POST /api/v1/cycles/:id/review/adjustments` — type: EXCLUDE, OVERRIDE, DNC. Requires reason. Original preserved. Permission: `hr_review.adjust`. | M9-01 |
| M9-06 | Undo adjustment endpoint | API | `DELETE /api/v1/cycles/:id/review/adjustments/:id` — set reverted_at, reverted_by. | M9-05 |
| M9-07 | Score recalc with adjustments | API | Recalculate scores excluding EXCLUDE/DNC ratings, using OVERRIDE values. All scoring dimensions updated. | M9-05, M8-02 |
| M9-08 | Pre-publish checklist endpoint | API | `GET /api/v1/cycles/:id/publish/checklist` — checks: scores calculated, HR review done, no pending reopened forms. Return adjustment summary. | M9-07 |
| M9-09 | Publish endpoint | API | `POST /api/v1/cycles/:id/publish` — HR_REVIEW → PUBLISHED. Freeze visibility config. Send notification emails. Irreversible. Permission: `cycles.publish`. | M9-08, M6-12 |
| M9-10 | HR Review Dashboard (S37) | UI | Summary cards: total employees, flagged count by type, adjustment count. Employee table with flag badges, filters. Click employee → slide-out detail panel with per-reviewer breakdown, action buttons (Exclude, Override, DNC, Undo). Reason text field. | — |
| M9-11 | Adjustment history panel | UI | List of all adjustments: timestamp, action type, employee/reviewer, reason. Undo button per adjustment. | M9-10 |
| M9-12 | Pre-Publish Review (S23) | UI | Checklist UI (green/red per requirement). Adjustment summary. "Publish Results" button (enabled when all pass). Confirmation dialog with finality warning + checkbox. | — |
| M9-13 | HR Review audit events | API | Log: BEGIN_HR_REVIEW, RATING_EXCLUDED, RATING_OVERRIDDEN, RATING_DNC, ADJUSTMENT_UNDONE, PUBLISH_RESULTS in audit_log. | M6-06, M9-05 |
| M9-14 | HR Review & publish tests | Test | Unit: auto-flagging rules, score recalc with adjustments. Integration: full flow (FORM_CLOSED → HR_REVIEW → adjust ratings → recalculate → publish). Edge cases: publish without HR review (blocked), undo all adjustments, exclude all reviewers for one employee, publish with pending reopened forms (blocked). | M9-02 to M9-09 |

---

## M10: IC & TM Dashboards

**Source:** `05-Dashboard-Analytics-Design.md` §4–5

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M10-01 | IC dashboard data endpoint | API | `GET /api/v1/dashboard/own` — own final label, competency labels, self-vs-360 comparison, reviewer-category labels (anonymous), anonymized comments. Score-to-label mapped. Permission: `dashboard.view_own`. | M8-01, M8-04 |
| M10-02 | TM team data endpoint | API | `GET /api/v1/dashboard/team` — team members with labels, team aggregate, team competency labels, label distribution, per-member drill-down. Scope: direct reports only. Permission: `dashboard.view_team`. | M8-01 |
| M10-03 | Published cycles list | API | `GET /api/v1/cycles/published` — cycles where authenticated user was participant. Most recent first. | M6-01 |
| M10-04 | Visibility enforcement layer | API | Apply cycle's visibility config to dashboard responses. Filter out sections user shouldn't see. | M6-05 |
| M10-05 | Self-vs-360 gap calculation | API | Per-competency: self-assessment vs 360 label. Aggregate overall gap. Return for authenticated user's scope. | M8-01 |
| M10-06 | Chart components library | UI | Reusable: LabelBadge, CompetencyBarChart (label Y-axis), RadarChart, DonutDistribution, GapComparisonChart, CommentsList. | — |
| M10-07 | Cycle selector component | UI | Dropdown: all published cycles for user. Most recent default. On change: refresh all dashboard data. | — |
| M10-08 | IC Dashboard (S24) | UI | Cycle selector. Overall label badge. Competency bar chart (labels). Self-vs-360 grouped bars. Reviewer-category breakdown. Anonymous comments list. All labels, never numeric. | M10-06, M10-07 |
| M10-09 | TM Dashboard — My Results tab (S25) | UI | Same as IC dashboard. TM views own results with labels. | M10-08 |
| M10-10 | TM Dashboard — My Team tab (S25) | UI | Team table (name, designation, label badge). Team competency radar/bar. Team label distribution donut. Per-member self-vs-360. Click member → drill-down. All labels. | M10-06 |
| M10-11 | Empty states | UI | "No published cycles yet", "First cycle — no historical data", "Insufficient data" with friendly messaging. | — |
| M10-12 | IC & TM dashboard tests | Test | Unit: visibility enforcement, label-only filtering (no numeric leaks). Integration: publish cycle → verify IC sees own results (labels only), TM sees team (labels only). Edge cases: insufficient data employee, no published cycles, visibility config hides section. | M10-01 to M10-05 |

---

## M11: HOD & CXO/Admin Dashboards

**Source:** `05-Dashboard-Analytics-Design.md` §6–7

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M11-01 | HOD department data endpoint | API | `GET /api/v1/dashboard/department?department_id=` — department employees with labels, aggregate, per-team, competency analysis, distribution, gap. Multi-dept: filter by dept or all managed depts. Permission: `dashboard.view_department`. | M8-01, M4-01 |
| M11-02 | HOD managed depts endpoint | API | `GET /api/v1/department-heads/mine` — return departments authenticated HOD manages. | M4-06 |
| M11-03 | Admin org data endpoint | API | `GET /api/v1/dashboard/org` — org aggregate (numeric + label), department comparison, cross-dept competency heatmap, score distribution, top/bottom performers, self-vs-360 org-wide, participation stats. Permission: `dashboard.view_org`. | M8-01 |
| M11-04 | Reviewer type breakdown endpoint | API | `GET /api/v1/dashboard/org/reviewer-types` — org-wide avg score per reviewer type. Department × reviewer type heatmap data. | M8-01, M6-04 |
| M11-05 | Admin department drill-down | API | `GET /api/v1/dashboard/department/:id/admin` — same as HOD view but with numeric scores, reviewer identities, per-reviewer scores, comments with attribution. | M8-01 |
| M11-06 | Admin employee drill-down | API | `GET /api/v1/dashboard/employee/:id/admin` — full detail: numeric scores, all competencies, per-reviewer scores (names), per-question matrix, comments with attribution. | M8-01 |
| M11-07 | HOD Dashboard — Department tab (S26) | UI | Department selector (visible when multi-dept). "All My Departments" default. Department overview table, manager-wise accordion, competency bar + radar, label distribution donut, gap analysis, comparative view (2 teams), historical trend. All labels. | M10-06 |
| M11-08 | HOD cross-department summary (S26) | UI | When "All My Departments": department cards, cross-dept competency comparison, cross-dept distribution, combined employee list. | M11-07 |
| M11-09 | Admin Dashboard — Org Overview (S27) | UI | KPI cards. Department comparison bar chart. Cross-dept competency heatmap. Score distribution histogram. Top/bottom performers tables. Gap chart. Reviewer type breakdown bar chart. Reviewer type × department heatmap. Participation stats. Trends. Global numeric/label toggle. | — |
| M11-10 | Admin Department drill-down (S27) | UI | Click department → numeric scores + reviewer identities + per-reviewer breakdown + attributed comments. | M11-09 |
| M11-11 | Admin Employee drill-down (S28) | UI | Click employee → score card, competency bars, per-question scores, reviewer category scores, per-reviewer scores (names), per-reviewer per-question heatmap, self-vs-360, attributed comments. | M11-09 |
| M11-12 | Numeric/label toggle | UI | Global toggle in dashboard header. Switches all charts between numeric + label and label-only. Persists in session. | M11-09 |
| M11-13 | Dashboard scope enforcement | API | HOD cannot see departments they don't manage. Admin sees everything. IC/TM cannot access org/dept endpoints. Verify at API level. | M11-01 to M11-06 |
| M11-14 | HOD & Admin dashboard tests | Test | Unit: multi-dept scope filtering, reviewer type aggregation. Integration: HOD with 2 depts sees both, HOD cannot see unmanaged dept, admin sees everything. Edge cases: HOD removed from dept mid-cycle, reviewer type < 3 reviewers, all employees insufficient data. | M11-01 to M11-06 |

---

## M12: Reports, Comparisons & Historical Trends

**Source:** `05-Dashboard-Analytics-Design.md` §8–10

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M12-01 | Individual PDF report | API | `POST /api/v1/reports/individual/:id` — generate PDF: summary, competency chart, reviewer-category, self-vs-360, comments. Role-based format (labels for IC/TM/HOD, numeric for admin). Permission: `reports.generate`. | M8-01 |
| M12-02 | Admin Internal PDF | API | `POST /api/v1/reports/individual/:id?admin_internal=true` — PDF with reviewer attribution, watermarked "ADMIN INTERNAL — NOT FOR DISTRIBUTION". | M12-01 |
| M12-03 | Department PDF report | API | `POST /api/v1/reports/department/:id` — department overview, team breakdowns, competency analysis, distribution. | M8-01 |
| M12-04 | Organization PDF report | API | `POST /api/v1/reports/organization` — org summary, department comparison, competency heatmap, distribution. Admin-only. | M8-01 |
| M12-05 | CSV raw data export | API | `GET /api/v1/reports/csv/:cycleId` — all responses, scores, reviewer mappings. Admin-only. Permission: `reports.export_csv`. | M8-01 |
| M12-06 | Report access matrix | API | Enforce: IC = own (if configured), TM = direct reports, HOD = department, Admin = all. | M12-01 |
| M12-07 | Predefined comparison endpoint | API | `GET /api/v1/dashboard/compare?type=&entityA=&entityB=` — 8 predefined views (Individual vs Dept, Team vs Team, etc.). Return side-by-side: scores, competencies, distribution, reviewer-type breakdown, gap, participation. | M8-01 |
| M12-08 | Comparison Builder endpoint | API | `POST /api/v1/dashboard/compare/custom` — accept entity A (type + ID), entity B (type + ID), dimensions[]. Return comparison data for selected dimensions. All valid entity combinations. | M12-07 |
| M12-09 | Historical trend data endpoint | API | `GET /api/v1/dashboard/trends` — cross-cycle scores for employee/team/dept/org. Match by employee ID. | M8-01 |
| M12-10 | PDF download UI | UI | "Download Report" buttons on IC (own), TM (own + team), HOD (own + dept + dept summary), Admin (any + dept + org + admin internal). Loading state during generation. | — |
| M12-11 | Comparison Tool (S31) | UI | Tab 1: Predefined views (type selector → entity pickers → side-by-side display). Tab 2: Builder (entity A → entity B → dimension checkboxes → results). Charts: KPI cards, grouped bars, radar, donuts, gap charts. Export button. | — |
| M12-12 | Historical Trends screen (S30) | UI | Line charts: employee/team/dept/org trends across cycles. Numeric Y-axis for admin, label Y-axis for others. Label-range background bands. First cycle: single point with "First cycle" message. | — |
| M12-13 | CSV export button | UI | "Export CSV" on admin dashboard. Cycle selector. Background generation with notification. | — |
| M12-14 | Reports & comparison tests | Test | Unit: PDF content verification (labels for IC, numeric for admin), report access matrix. Integration: generate all PDF types, CSV export, all 8 predefined comparisons, custom comparison. Edge cases: compare insufficient data entities, export empty cycle, historical trend with 1 cycle. | M12-01 to M12-09 |

---

## M13: App Shell & Polish

| ID | Task | Type | Deliverable | Depends On |
| --- | --- | --- | --- | --- |
| M13-01 | App Layout / Shell (S32) | UI | Sidebar navigation (permission-aware menu items), header (user info, cycle selector), content area. Responsive. Collapsible sidebar. | M2-12 |
| M13-02 | 404 Not Found (S33) | UI | Friendly 404 page with "Go to Dashboard" button. | — |
| M13-03 | 500 Error page (S34) | UI | Friendly error page with "Try Again" + "Go to Dashboard". | — |
| M13-04 | Global error boundary | UI | React error boundary wrapping app. Catches rendering errors → S34. | M13-03 |
| M13-05 | Loading states audit | UI | Verify all API calls have skeleton/spinner loading states. No empty flashes. | — |
| M13-06 | Health endpoints | API | `GET /health/live` (always 200), `GET /health/ready` (checks DB connection). | — |
| M13-07 | Request logging middleware | API | Log: method, path, status, duration, user_id, request_id for every request. | M0-08 |
| M13-08 | Accessibility audit | Test | Keyboard navigation, ARIA labels, color contrast (≥ 4.5:1), screen reader test for key flows (login, form fill, dashboard). | — |
| M13-09 | E2E critical flow tests | Test | Playwright: login → fill form → submit → admin reviews → publish → view dashboard. Cover all 4 roles. | — |
| M13-10 | Security audit | Test | OWASP Top 10 review: parameterized queries (sqlc), XSS prevention (React), CSRF (httpOnly + SameSite), auth bypass attempts, privilege escalation tests. | — |

---

## Task Count Summary

| Milestone | DB | API | UI | Test | Total |
| --- | --- | --- | --- | --- | --- |
| M0: Project Setup | 2 | 4 | 1 | 0 | **8** |
| M1: Authentication | 3 | 7 | 3 | 1 | **14** |
| M2: RBAC | 4 | 5 | 3 | 1 | **13** |
| M3: Employee Mgmt | 5 | 8 | 4 | 1 | **18** |
| M4: Bulk Import & HOD | 1 | 5 | 4 | 1 | **12** |
| M5: Master Modules | 4 | 7 | 4 | 1 | **16** |
| M6: Cycle Wizard | 6 | 6 | 3 | 1 | **18** |
| M7: Form Filling | 3 | 9 | 3 | 1 | **16** |
| M8: Scoring & Overrides | 1 | 8 | 3 | 1 | **13** |
| M9: HR Review | 1 | 8 | 3 | 1 | **14** |
| M10: IC & TM Dashboards | 0 | 5 | 6 | 1 | **12** |
| M11: HOD & Admin | 0 | 7 | 6 | 1 | **14** |
| M12: Reports & Comparisons | 0 | 9 | 4 | 1 | **14** |
| M13: Polish | 0 | 2 | 5 | 3 | **10** |
| **TOTAL** | **30** | **90** | **52** | **15** | **182** |

---

## Document History

| Version | Date | Author | Changes |
| --- | --- | --- | --- |
| 1.0 | March 2026 | Product Management | Initial sprint-based breakdown (deprecated) |
| 2.0 | March 2026 | Product Management | Rewrite: solo developer milestones, granular tasks (1 deliverable each), includes testing tasks, removed sprint/team structure |

---

**End of Document**
