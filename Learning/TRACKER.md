# HR-Suite Learning & Progress Tracker

**Developer:** Solo Developer (Learning Go, PostgreSQL, React, System Design)
**Started:** ____-__-__
**Approach:** Learn by building. Each task has a pre-execution analysis + concept learning before coding.

---

## How to Use This Tracker

1. **Before starting a task:** Open its task file in `Learning/Milestones/MX/` — read the Pre-Work, understand scope, dependencies, and flow
2. **Update status** as you progress: `NOT_STARTED` → `LEARNING` → `IN_PROGRESS` → `DONE`
3. **Log blockers** and notes — these become your debugging journal
4. **Date columns** help you track velocity over time

### Status Legend
| Status | Meaning |
|--------|---------|
| `NOT_STARTED` | Haven't touched it yet |
| `LEARNING` | Reading pre-work / concept material |
| `IN_PROGRESS` | Actively coding |
| `BLOCKED` | Stuck — see Blocker column |
| `REVIEW` | Code done, testing/reviewing |
| `DONE` | Tested, committed, working |

---

## Overall Progress

| Milestone | Total | Done | % | Status |
|-----------|-------|------|---|--------|
| M0: Project Setup | 8 | 0 | 0% | NOT_STARTED |
| M1: Authentication | 14 | 0 | 0% | NOT_STARTED |
| M2: RBAC & Permissions | 13 | 0 | 0% | NOT_STARTED |
| M3: Employee Management | 18 | 0 | 0% | NOT_STARTED |
| M4: Bulk Import & HOD | 12 | 0 | 0% | NOT_STARTED |
| M5: Master Modules | 16 | 0 | 0% | NOT_STARTED |
| M6: Cycle Wizard | 18 | 0 | 0% | NOT_STARTED |
| M7: Form Filling | 16 | 0 | 0% | NOT_STARTED |
| M8: Scoring & Overrides | 13 | 0 | 0% | NOT_STARTED |
| M9: HR Review & Publish | 14 | 0 | 0% | NOT_STARTED |
| M10: IC & TM Dashboards | 12 | 0 | 0% | NOT_STARTED |
| M11: HOD & Admin Dashboards | 14 | 0 | 0% | NOT_STARTED |
| M12: Reports & Comparisons | 14 | 0 | 0% | NOT_STARTED |
| M13: App Shell & Polish | 10 | 0 | 0% | NOT_STARTED |
| **TOTAL** | **182** | **0** | **0%** | |

---

## M0: Project Setup

**Learning Objectives:** Go modules, project structure, Docker, PostgreSQL setup, middleware concepts, error handling patterns, CI/CD basics
**Concept Files:** `Concepts/01-Go-Fundamentals.md`, `Concepts/02-PostgreSQL-Fundamentals.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M0-01 | Initialize Go project | API | NOT_STARTED | | | | |
| M0-02 | Initialize React project | UI | NOT_STARTED | | | | |
| M0-03 | PostgreSQL setup | DB | NOT_STARTED | | | | |
| M0-04 | Migration tooling | DB | NOT_STARTED | | | | |
| M0-05 | sqlc setup | API | NOT_STARTED | | | | |
| M0-06 | CI pipeline | Doc | NOT_STARTED | | | | |
| M0-07 | API error response structure | API | NOT_STARTED | | | | |
| M0-08 | Middleware stack | API | NOT_STARTED | | | | |

---

## M1: Authentication

**Learning Objectives:** OTP authentication, bcrypt hashing, JWT tokens, httpOnly cookies, rate limiting, SMTP, auth middleware
**Concept Files:** `Concepts/04-Authentication-JWT.md`, `Concepts/03-REST-API-Design.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M1-01 | `otp_codes` table | DB | NOT_STARTED | | | | |
| M1-02 | `refresh_tokens` table | DB | NOT_STARTED | | | | |
| M1-03 | `auth_audit_log` table | DB | NOT_STARTED | | | | |
| M1-04 | OTP request endpoint | API | NOT_STARTED | | | | |
| M1-05 | OTP verify endpoint | API | NOT_STARTED | | | | |
| M1-06 | Token refresh endpoint | API | NOT_STARTED | | | | |
| M1-07 | Logout endpoint | API | NOT_STARTED | | | | |
| M1-08 | Rate limiting (auth) | API | NOT_STARTED | | | | |
| M1-09 | Auth middleware | API | NOT_STARTED | | | | |
| M1-10 | Auth audit logging | API | NOT_STARTED | | | | |
| M1-11 | Login page (S01) | UI | NOT_STARTED | | | | |
| M1-12 | OTP verification page (S02) | UI | NOT_STARTED | | | | |
| M1-13 | Session expired page (S03) | UI | NOT_STARTED | | | | |
| M1-14 | Auth tests | Test | NOT_STARTED | | | | |

---

## M2: RBAC & Permissions

**Learning Objectives:** Role-based access control, permission models, middleware chaining, frontend permission guards
**Concept Files:** `Concepts/03-REST-API-Design.md`, `Concepts/05-React-TypeScript.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M2-01 | `permissions` table + seed | DB | NOT_STARTED | | | | |
| M2-02 | `roles` table + seed | DB | NOT_STARTED | | | | |
| M2-03 | `role_permissions` table | DB | NOT_STARTED | | | | |
| M2-04 | `employee_roles` table | DB | NOT_STARTED | | | | |
| M2-05 | Permission list endpoint | API | NOT_STARTED | | | | |
| M2-06 | Role CRUD endpoints | API | NOT_STARTED | | | | |
| M2-07 | Role-permission assignment | API | NOT_STARTED | | | | |
| M2-08 | Employee-role assignment | API | NOT_STARTED | | | | |
| M2-09 | RequirePermission middleware | API | NOT_STARTED | | | | |
| M2-10 | Role Management screen (S35) | UI | NOT_STARTED | | | | |
| M2-11 | Permission Assignment screen (S36) | UI | NOT_STARTED | | | | |
| M2-12 | Frontend permission enforcement | UI | NOT_STARTED | | | | |
| M2-13 | RBAC tests | Test | NOT_STARTED | | | | |

---

## M3: Employee Management

**Learning Objectives:** CRUD patterns, hierarchical data (tree), cursor pagination, optimistic locking, form validation, sqlc queries
**Concept Files:** `Concepts/02-PostgreSQL-Fundamentals.md`, `Concepts/07-System-Design-Basics.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M3-01 | `departments` table (hierarchical) | DB | NOT_STARTED | | | | |
| M3-01b | `reviewer_types` table + seed | DB | NOT_STARTED | | | | |
| M3-01c | `system_settings` table + seed | DB | NOT_STARTED | | | | |
| M3-02 | `locations` table | DB | NOT_STARTED | | | | |
| M3-03 | `designations` table | DB | NOT_STARTED | | | | |
| M3-04 | `groups` table + seed | DB | NOT_STARTED | | | | |
| M3-05 | `employees` table | DB | NOT_STARTED | | | | |
| M3-06 | Department CRUD endpoints (tree) | API | NOT_STARTED | | | | |
| M3-06b | Reviewer types CRUD endpoints | API | NOT_STARTED | | | | |
| M3-06c | System settings endpoints | API | NOT_STARTED | | | | |
| M3-07 | Location CRUD endpoints | API | NOT_STARTED | | | | |
| M3-08 | Designation CRUD endpoints | API | NOT_STARTED | | | | |
| M3-09 | Group CRUD endpoints | API | NOT_STARTED | | | | |
| M3-10 | Employee create endpoint | API | NOT_STARTED | | | | |
| M3-11 | Employee read/list endpoint | API | NOT_STARTED | | | | |
| M3-12 | Employee update endpoint | API | NOT_STARTED | | | | |
| M3-13 | Employee deactivate/archive | API | NOT_STARTED | | | | |
| M3-14 | Master Data screen (S08) | UI | NOT_STARTED | | | | |
| M3-15 | Employee List screen (S04) | UI | NOT_STARTED | | | | |
| M3-16 | Create Employee screen (S05) | UI | NOT_STARTED | | | | |
| M3-17 | Employee Detail screen (S06) | UI | NOT_STARTED | | | | |
| M3-18 | Employee management tests | Test | NOT_STARTED | | | | |

---

## M4: Bulk Import & HOD

**Learning Objectives:** File upload, CSV parsing, batch operations, many-to-many relationships, tree rendering
**Concept Files:** `Concepts/03-REST-API-Design.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M4-01 | `department_heads` table | DB | NOT_STARTED | | | | |
| M4-02 | CSV import endpoint | API | NOT_STARTED | | | | |
| M4-03 | CSV import confirm | API | NOT_STARTED | | | | |
| M4-04 | CSV template download | API | NOT_STARTED | | | | |
| M4-05 | Employee CSV export | API | NOT_STARTED | | | | |
| M4-06 | Department head CRUD | API | NOT_STARTED | | | | |
| M4-07 | Org hierarchy endpoint | API | NOT_STARTED | | | | |
| M4-08 | Bulk Import Wizard (S07) | UI | NOT_STARTED | | | | |
| M4-09 | Department Heads tab (S08) | UI | NOT_STARTED | | | | |
| M4-10 | Org Hierarchy screen (S09) | UI | NOT_STARTED | | | | |
| M4-11 | Export button on Employee List | UI | NOT_STARTED | | | | |
| M4-12 | Bulk import & dept heads tests | Test | NOT_STARTED | | | | |

---

## M5: Master Modules

**Learning Objectives:** Complex CRUD, JSONB columns, clone operations, drag-and-drop reorder, active-cycle guards
**Concept Files:** `Concepts/02-PostgreSQL-Fundamentals.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M5-01 | `competencies` table | DB | NOT_STARTED | | | | |
| M5-02 | `rating_scales` + options | DB | NOT_STARTED | | | | |
| M5-03 | `question_templates` + sets + questions | DB | NOT_STARTED | | | | |
| M5-04 | `mapping_templates` + entries | DB | NOT_STARTED | | | | |
| M5-05 | Competency CRUD endpoints | API | NOT_STARTED | | | | |
| M5-06 | Rating Scale CRUD endpoints | API | NOT_STARTED | | | | |
| M5-07 | Question Template CRUD endpoints | API | NOT_STARTED | | | | |
| M5-08 | Default question auto-load | API | NOT_STARTED | | | | |
| M5-09 | Mapping Template CRUD endpoints | API | NOT_STARTED | | | | |
| M5-10 | Competency Master screen (S13) | UI | NOT_STARTED | | | | |
| M5-11 | Rating Scale Master screen (S14) | UI | NOT_STARTED | | | | |
| M5-12 | Question Template Master (S15) | UI | NOT_STARTED | | | | |
| M5-13 | Mapping Template Master (S16) | UI | NOT_STARTED | | | | |
| M5-14 | Master module validation rules | API | NOT_STARTED | | | | |
| M5-15 | Master module tests | Test | NOT_STARTED | | | | |
| M5-16 | Question template CSV import | API | NOT_STARTED | | | | |

---

## M6: Cycle Wizard & State Machine

**Learning Objectives:** State machines, multi-step wizards, auto-save, JSONB config, audit logging, cron concepts
**Concept Files:** `Concepts/07-System-Design-Basics.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M6-01 | `cycles` table | DB | NOT_STARTED | | | | |
| M6-02 | `cycle_timelines` table | DB | NOT_STARTED | | | | |
| M6-03 | `cycle_question_sets` table | DB | NOT_STARTED | | | | |
| M6-04 | `cycle_reviewer_mappings` table | DB | NOT_STARTED | | | | |
| M6-05 | `cycle_visibility_config` table | DB | NOT_STARTED | | | | |
| M6-06 | `audit_log` table | DB | NOT_STARTED | | | | |
| M6-07 | Cycle create + draft save | API | NOT_STARTED | | | | |
| M6-08 | Wizard Step 1-2 API | API | NOT_STARTED | | | | |
| M6-09 | Wizard Step 3 API | API | NOT_STARTED | | | | |
| M6-10 | Wizard Step 4 API | API | NOT_STARTED | | | | |
| M6-11 | Wizard Step 5 API | API | NOT_STARTED | | | | |
| M6-12 | State machine engine | API | NOT_STARTED | | | | |
| M6-13 | Cycle list endpoint | API | NOT_STARTED | | | | |
| M6-14 | Cycle List screen (S10) | UI | NOT_STARTED | | | | |
| M6-15 | Cycle Wizard screen (S11) | UI | NOT_STARTED | | | | |
| M6-16 | Cycle Detail screen (S12) | UI | NOT_STARTED | | | | |
| M6-17 | Audit log viewer | API | NOT_STARTED | | | | |
| M6-18 | Cycle management tests | Test | NOT_STARTED | | | | |

---

## M7: Form Filling & Notifications

**Learning Objectives:** Form generation from config, draft/auto-save, immutability, SMTP/email, cron jobs, queue patterns
**Concept Files:** `Concepts/03-REST-API-Design.md`, `Concepts/07-System-Design-Basics.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M7-01 | `form_instances` table | DB | NOT_STARTED | | | | |
| M7-02 | `form_responses` table | DB | NOT_STARTED | | | | |
| M7-03 | `notification_queue` table | DB | NOT_STARTED | | | | |
| M7-04 | LAUNCHED → FORM_ACTIVE transition | API | NOT_STARTED | | | | |
| M7-05 | Form generation logic | API | NOT_STARTED | | | | |
| M7-06 | Pending forms endpoint | API | NOT_STARTED | | | | |
| M7-07 | Form data endpoint | API | NOT_STARTED | | | | |
| M7-08 | Draft save endpoint | API | NOT_STARTED | | | | |
| M7-09 | Form submit endpoint | API | NOT_STARTED | | | | |
| M7-10 | FORM_ACTIVE → FORM_CLOSED | API | NOT_STARTED | | | | |
| M7-11 | Email notification service | API | NOT_STARTED | | | | |
| M7-12 | Scheduled reminder cron | API | NOT_STARTED | | | | |
| M7-13 | Pending Work Overview (S17) | UI | NOT_STARTED | | | | |
| M7-14 | Self-Feedback Form (S18) | UI | NOT_STARTED | | | | |
| M7-15 | Colleague Feedback Form (S19) | UI | NOT_STARTED | | | | |
| M7-16 | Form filling tests | Test | NOT_STARTED | | | | |

---

## M8: Scoring & Overrides

**Learning Objectives:** Numerical computation, aggregation queries, admin override patterns, score recalculation triggers
**Concept Files:** `Concepts/02-PostgreSQL-Fundamentals.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M8-01 | `calculated_scores` table | DB | NOT_STARTED | | | | |
| M8-02 | Vertical score calculation | API | NOT_STARTED | | | | |
| M8-03 | Horizontal score calculation | API | NOT_STARTED | | | | |
| M8-04 | Score-to-label mapping | API | NOT_STARTED | | | | |
| M8-05 | Admin progress endpoint | API | NOT_STARTED | | | | |
| M8-06 | Fill on Behalf endpoint | API | NOT_STARTED | | | | |
| M8-07 | Reopen Form endpoint | API | NOT_STARTED | | | | |
| M8-08 | Score recalculation | API | NOT_STARTED | | | | |
| M8-09 | Admin send reminder | API | NOT_STARTED | | | | |
| M8-10 | Admin Progress Monitor (S20) | UI | NOT_STARTED | | | | |
| M8-11 | Fill on Behalf screen (S21) | UI | NOT_STARTED | | | | |
| M8-12 | Reopen Form modal (S22) | UI | NOT_STARTED | | | | |
| M8-13 | Score calculation tests | Test | NOT_STARTED | | | | |

---

## M9: HR Review & Publishing

**Learning Objectives:** Review workflows, adjustment/audit patterns, immutable records, checklist validation, irreversible actions
**Concept Files:** `Concepts/07-System-Design-Basics.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M9-01 | `rating_adjustments` table | DB | NOT_STARTED | | | | |
| M9-02 | FORM_CLOSED → HR_REVIEW | API | NOT_STARTED | | | | |
| M9-03 | HR Review data endpoint | API | NOT_STARTED | | | | |
| M9-04 | Auto-flagging engine | API | NOT_STARTED | | | | |
| M9-05 | Rating adjustment endpoint | API | NOT_STARTED | | | | |
| M9-06 | Undo adjustment endpoint | API | NOT_STARTED | | | | |
| M9-07 | Score recalc with adjustments | API | NOT_STARTED | | | | |
| M9-08 | Pre-publish checklist endpoint | API | NOT_STARTED | | | | |
| M9-09 | Publish endpoint | API | NOT_STARTED | | | | |
| M9-10 | HR Review Dashboard (S37) | UI | NOT_STARTED | | | | |
| M9-11 | Adjustment history panel | UI | NOT_STARTED | | | | |
| M9-12 | Pre-Publish Review (S23) | UI | NOT_STARTED | | | | |
| M9-13 | HR Review audit events | API | NOT_STARTED | | | | |
| M9-14 | HR Review & publish tests | Test | NOT_STARTED | | | | |

---

## M10: IC & TM Dashboards

**Learning Objectives:** Data visualization, chart libraries, visibility enforcement, role-scoped data, reusable chart components
**Concept Files:** `Concepts/05-React-TypeScript.md`, `Concepts/06-Testing-Strategy.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M10-01 | IC dashboard data endpoint | API | NOT_STARTED | | | | |
| M10-02 | TM team data endpoint | API | NOT_STARTED | | | | |
| M10-03 | Published cycles list | API | NOT_STARTED | | | | |
| M10-04 | Visibility enforcement layer | API | NOT_STARTED | | | | |
| M10-05 | Self-vs-360 gap calculation | API | NOT_STARTED | | | | |
| M10-06 | Chart components library | UI | NOT_STARTED | | | | |
| M10-07 | Cycle selector component | UI | NOT_STARTED | | | | |
| M10-08 | IC Dashboard (S24) | UI | NOT_STARTED | | | | |
| M10-09 | TM Dashboard — My Results (S25) | UI | NOT_STARTED | | | | |
| M10-10 | TM Dashboard — My Team (S25) | UI | NOT_STARTED | | | | |
| M10-11 | Empty states | UI | NOT_STARTED | | | | |
| M10-12 | IC & TM dashboard tests | Test | NOT_STARTED | | | | |

---

## M11: HOD & Admin Dashboards

**Learning Objectives:** Multi-scope data, heatmaps, drill-down UX, admin vs user views, numeric/label toggle
**Concept Files:** `Concepts/05-React-TypeScript.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M11-01 | HOD department data endpoint | API | NOT_STARTED | | | | |
| M11-02 | HOD managed depts endpoint | API | NOT_STARTED | | | | |
| M11-03 | Admin org data endpoint | API | NOT_STARTED | | | | |
| M11-04 | Reviewer type breakdown endpoint | API | NOT_STARTED | | | | |
| M11-05 | Admin department drill-down | API | NOT_STARTED | | | | |
| M11-06 | Admin employee drill-down | API | NOT_STARTED | | | | |
| M11-07 | HOD Dashboard — Department (S26) | UI | NOT_STARTED | | | | |
| M11-08 | HOD cross-department summary | UI | NOT_STARTED | | | | |
| M11-09 | Admin Dashboard — Org Overview (S27) | UI | NOT_STARTED | | | | |
| M11-10 | Admin Department drill-down (S27) | UI | NOT_STARTED | | | | |
| M11-11 | Admin Employee drill-down (S28) | UI | NOT_STARTED | | | | |
| M11-12 | Numeric/label toggle | UI | NOT_STARTED | | | | |
| M11-13 | Dashboard scope enforcement | API | NOT_STARTED | | | | |
| M11-14 | HOD & Admin dashboard tests | Test | NOT_STARTED | | | | |

---

## M12: Reports & Comparisons

**Learning Objectives:** PDF generation, CSV export, comparison algorithms, historical data queries, background jobs
**Concept Files:** `Concepts/07-System-Design-Basics.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M12-01 | Individual PDF report | API | NOT_STARTED | | | | |
| M12-02 | Admin Internal PDF | API | NOT_STARTED | | | | |
| M12-03 | Department PDF report | API | NOT_STARTED | | | | |
| M12-04 | Organization PDF report | API | NOT_STARTED | | | | |
| M12-05 | CSV raw data export | API | NOT_STARTED | | | | |
| M12-06 | Report access matrix | API | NOT_STARTED | | | | |
| M12-07 | Predefined comparison endpoint | API | NOT_STARTED | | | | |
| M12-08 | Comparison Builder endpoint | API | NOT_STARTED | | | | |
| M12-09 | Historical trend data endpoint | API | NOT_STARTED | | | | |
| M12-10 | PDF download UI | UI | NOT_STARTED | | | | |
| M12-11 | Comparison Tool (S31) | UI | NOT_STARTED | | | | |
| M12-12 | Historical Trends screen (S30) | UI | NOT_STARTED | | | | |
| M12-13 | CSV export button | UI | NOT_STARTED | | | | |
| M12-14 | Reports & comparison tests | Test | NOT_STARTED | | | | |

---

## M13: App Shell & Polish

**Learning Objectives:** Responsive layout, error boundaries, accessibility (a11y), E2E testing with Playwright, security audit
**Concept Files:** `Concepts/06-Testing-Strategy.md`, `Concepts/05-React-TypeScript.md`

| ID | Task | Type | Status | Started | Completed | Blocker | Notes |
|----|------|------|--------|---------|-----------|---------|-------|
| M13-01 | App Layout / Shell (S32) | UI | NOT_STARTED | | | | |
| M13-02 | 404 Not Found (S33) | UI | NOT_STARTED | | | | |
| M13-03 | 500 Error page (S34) | UI | NOT_STARTED | | | | |
| M13-04 | Global error boundary | UI | NOT_STARTED | | | | |
| M13-05 | Loading states audit | UI | NOT_STARTED | | | | |
| M13-06 | Health endpoints | API | NOT_STARTED | | | | |
| M13-07 | Request logging middleware | API | NOT_STARTED | | | | |
| M13-08 | Accessibility audit | Test | NOT_STARTED | | | | |
| M13-09 | E2E critical flow tests | Test | NOT_STARTED | | | | |
| M13-10 | Security audit | Test | NOT_STARTED | | | | |

---

## Retrospective Log

Use this section to capture learnings after completing each milestone.

### M0 Retrospective
- **What went well:**
- **What was hard:**
- **Key learnings:**
- **What I'd do differently:**

_(Copy this template for M1–M13 as you complete each)_
