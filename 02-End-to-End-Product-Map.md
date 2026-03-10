# HR-Suite 360 Feedback — End-to-End Product Map

**Version:** 1.1
**Date:** March 2026
**Changelog:** v1.1 — Role vs Group clarification, Email OTP auth (Phase 1), Dynamic RBAC, HOD multi-department, HR Review phase, Reviewer type labels, updated open questions
**Purpose:** Complete product blueprint. Every screen, every flow, every decision — mapped before a single line of code.
**Rule:** This document is the single source of truth. Code, docs, and tasks all derive from this map.

---

## 1. Product Vision & Context

### 1.1 What We're Building

A 360-degree feedback platform for Motadata (~300-1000 employees). Employees rate each other anonymously, scores are calculated, and results are published with strict privacy controls.

### 1.2 Who We're Competing Against

Our users already use **Keka** and **Rippling**. The bar is enterprise-grade UX, not an internal tool that "works." Every interaction must feel polished, fast, and intuitive.

### 1.3 Core Product Loop

```
HR Admin seeds employees → Creates review cycle → Maps reviewers to reviewees
→ Launches cycle → Employees fill anonymous feedback forms
→ System calculates scores → Admin reviews & publishes results
→ Employees view their results on role-specific dashboards
```

### 1.4 Roles vs Groups (Critical Distinction)

**Role** = Platform-level RBAC. Defines what a user CAN DO (permissions, capabilities). Roles are collections of granular permissions (e.g., `employees.create`, `cycles.launch`, `dashboard.view_org`). HR Admin can create custom roles via UI.

**Group** = Cycle-level classification. Determines which question templates an employee receives, which dashboard view they see, and what score visibility rules apply. Groups are: IC, TM, HOD, CXO.

| Group                  | Code  | Count | What They See / Do                          |
| ---------------------- | ----- | ----- | ------------------------------------------- |
| Individual Contributor | IC    | ~250  | Fill forms, view own results (labels only)  |
| Team Manager           | TM    | ~40   | Fill forms, view team results (labels only) |
| Head of Department     | HOD   | ~15   | Fill forms, view department results (labels)|
| CXO                    | CXO   | ~5    | Fill forms, view org results (numeric)      |

**Group hierarchy (for dashboard scope):** CXO → HOD → TM → IC
**Multi-group:** Employee has exactly ONE group assignment per cycle.
**Roles:** Assigned independently. An employee can have any combination of permissions via their role(s). The system ships with default roles (HR_ADMIN, EMPLOYEE) but HR Admin can create additional custom roles.
**Example:** An employee in the IC group can also have the HR_ADMIN role, giving them admin permissions while still receiving IC question templates.

---

## 2. Module Map (High Level)

```
┌─────────────────────────────────────────────────────────────────────┐
│                        360 FEEDBACK PLATFORM                        │
├──────────────┬──────────────┬──────────────────┬────────────────────┤
│  MODULE 1    │  MODULE 2    │   MODULE 3       │   MODULE 4         │
│  Auth &      │  Cycle       │   Feedback       │   Dashboard        │
│  User Mgmt   │  Management  │   Journey        │   & Analytics      │
├──────────────┼──────────────┼──────────────────┼────────────────────┤
│ • Email OTP  │ • Master     │ • Pending work   │ • IC dashboard     │
│   Login (P1) │   data CRUD  │ • Self-feedback   │ • TM dashboard     │
│ • O365 SSO   │   (competency│   form           │ • HOD dashboard    │
│   (P2)       │   rating     │ • Colleague       │ • Admin dashboard  │
│ • Employee   │   scale      │   feedback form   │ • PDF reports      │
│   CRUD       │   questions  │ • Draft/submit    │ • Trend analysis   │
│ • Bulk       │   mapping    │ • Privacy rules   │ • Comparison tools │
│   import/    │   templates) │ • Score calc      │ • CSV export       │
│   export     │ • Cycle      │ • Admin overrides │                    │
│ • Master     │   wizard     │   (fill-on-behalf │                    │
│   data view  │   (6 steps)  │   reopen form)    │                    │
│ • Hierarchy  │ • Cycle      │ • HR Review phase │                    │
│   tree       │   lifecycle  │ • Publish flow    │                    │
│ • Dynamic    │              │                    │                    │
│   RBAC       │              │                    │                    │
├──────────────┼──────────────┼──────────────────┼────────────────────┤
│ Depends on:  │ Depends on:  │ Depends on:      │ Depends on:        │
│ Nothing      │ Module 1     │ Module 1 + 2     │ Module 1 + 2 + 3   │
└──────────────┴──────────────┴──────────────────┴────────────────────┘
```

---

## 3. Complete Screen Inventory

Every screen in the application, who sees it, and what it does.

### 3.1 Auth Screens

| #   | Screen          | Route                   | Roles  | Purpose                                            |
| --- | --------------- | ----------------------- | ------ | -------------------------------------------------- |
| S01 | Login Page      | `/login`              | Public | Email input → request OTP (Phase 1)               |
| S02 | OTP Verify      | `/login/verify`       | Public | Enter OTP → validate → create JWT                |
| S03 | Session Expired | `/login?expired=true` | Public | Shown when refresh token fails                     |

### 3.2 User Management Screens (Module 1)

| #   | Screen          | Route                 | Roles                  | Purpose                                                            |
| --- | --------------- | --------------------- | ---------------------- | ------------------------------------------------------------------ |
| S04 | Employee List   | `/employees`        | HR_ADMIN, CXO, HOD, TM | Table of employees with filters, search, sort, pagination          |
| S05 | Create Employee | `/employees/new`    | HR_ADMIN               | Form to add new employee                                           |
| S06 | Employee Detail | `/employees/:id`    | HR_ADMIN               | View/edit employee profile                                         |
| S07 | Bulk Import     | `/employees/import` | HR_ADMIN               | 5-step CSV import wizard                                           |
| S08 | Master Data     | `/master-data`      | HR_ADMIN               | Tabbed view of groups, departments, locations, designations        |
| S09 | Org Hierarchy   | `/hierarchy`        | HR_ADMIN, CXO, HOD, TM | Interactive tree of reporting structure                            |

### 3.3 Cycle Management Screens (Module 2)

| #   | Screen                   | Route                           | Roles         | Purpose                                        |
| --- | ------------------------ | ------------------------------- | ------------- | ---------------------------------------------- |
| S10 | Cycle List               | `/cycles`                     | HR_ADMIN, CXO | Table of all cycles with status                |
| S11 | Create Cycle Wizard      | `/cycles/new`                 | HR_ADMIN      | 6-step wizard to create a review cycle         |
| S12 | Cycle Detail             | `/cycles/:id`                 | HR_ADMIN      | View cycle config, status, progress, actions   |
| S13 | Competency Master        | `/masters/competencies`       | HR_ADMIN      | CRUD competency categories                     |
| S14 | Rating Scale Master      | `/masters/rating-scales`      | HR_ADMIN      | CRUD rating scales with label-to-score mapping |
| S15 | Question Template Master | `/masters/question-templates` | HR_ADMIN      | CRUD question templates (per group)            |
| S16 | Mapping Template Master  | `/masters/mapping-templates`  | HR_ADMIN      | CRUD reviewer mapping templates                |

### 3.4 Feedback Journey Screens (Module 3)

| #   | Screen                         | Route                          | Roles             | Purpose                                                       |
| --- | ------------------------------ | ------------------------------ | ----------------- | ------------------------------------------------------------- |
| S17 | Pending Work Overview          | `/feedback`                  | ALL authenticated | Shows self-feedback status + pending colleague reviews        |
| S18 | Self-Feedback Form             | `/feedback/forms/:id`        | ALL (assigned)    | Fill self-assessment form (rating labels + optional comments) |
| S19 | Colleague Feedback Form        | `/feedback/forms/:id`        | ALL (assigned)    | Fill colleague review form (anonymous, rating labels only)    |
| S20 | Admin Progress Monitor         | `/cycles/:id/progress`       | HR_ADMIN          | Per-employee, per-dept completion rates during FORM_ACTIVE    |
| S21 | Admin Override: Fill on Behalf | `/cycles/:id/fill-on-behalf` | HR_ADMIN          | Admin fills form for absent reviewer                          |
| S22 | Admin Override: Reopen Form    | (modal on S20)                 | HR_ADMIN          | Reopen a submitted form for re-submission                     |
| S23 | Pre-Publish Review             | `/cycles/:id/publish`        | HR_ADMIN          | Review scores, checklist, publish action                      |

### 3.5 Dashboard & Analytics Screens (Module 4)

| #   | Screen                 | Route                              | Roles          | Purpose                                                               |
| --- | ---------------------- | ---------------------------------- | -------------- | --------------------------------------------------------------------- |
| S24 | IC Dashboard           | `/dashboard`                     | IC             | Own results: overall label, competency labels, self-vs-360 comparison |
| S25 | TM Dashboard           | `/dashboard`                     | TM             | Own results + team member results (labels only)                       |
| S26 | HOD Dashboard          | `/dashboard`                     | HOD            | Own results + department overview (labels only)                       |
| S27 | Admin Dashboard        | `/dashboard`                     | HR_ADMIN, CXO  | Org-wide numeric scores, department comparison, heatmaps              |
| S28 | Individual Report      | `/dashboard/reports/:employeeId` | Scoped by role | Detailed single-employee results with drill-down                      |
| S29 | PDF Report (generated) | —                                 | HR_ADMIN, CXO  | Downloadable PDF per employee                                         |
| S30 | Historical Trends      | `/dashboard/trends`              | HR_ADMIN, CXO  | Cross-cycle trend analysis                                            |
| S31 | Comparison Tool        | `/dashboard/compare`             | HR_ADMIN, CXO  | Compare employees, departments, cycles side-by-side                   |

### 3.6 RBAC Management Screens (Module 1)

| #   | Screen                | Route                     | Roles    | Purpose                                               |
| --- | --------------------- | ------------------------- | -------- | ----------------------------------------------------- |
| S35 | Role Management       | `/settings/roles`       | HR_ADMIN | CRUD roles, view/assign permissions per role           |
| S36 | Permission Assignment | `/settings/roles/:id`   | HR_ADMIN | Granular permission grant/revoke UI for a specific role|

### 3.7 HR Review Screen (Module 3)

| #   | Screen              | Route                       | Roles    | Purpose                                                  |
| --- | ------------------- | --------------------------- | -------- | -------------------------------------------------------- |
| S37 | HR Review Dashboard | `/cycles/:id/review`      | HR_ADMIN | Review/adjust ratings before publish (excludes, overrides)|

### 3.8 Common Screens

| #   | Screen             | Route     | Roles | Purpose                         |
| --- | ------------------ | --------- | ----- | ------------------------------- |
| S32 | App Layout / Shell | (wrapper) | ALL   | Sidebar + header + content area |
| S33 | 404 Not Found      | `/404`  | ALL   | Friendly 404 page               |
| S34 | 500 Error          | `/500`  | ALL   | Friendly error page             |

**Total: 37 screens**

---

## 4. User Journey Maps (Per Role)

### 4.1 HR Admin Journey (Primary Power User)

```
Login via Email OTP (Phase 1) / O365 SSO (Phase 2)
    │
    ├── SETUP PHASE (one-time, before first cycle)
    │   ├── Configure roles & permissions (S35, S36) — create custom roles, assign granular permissions
    │   ├── View master data (S08) — verify departments, locations, designations, groups
    │   ├── Create employees (S05) or bulk import (S07)
    │   ├── Assign HODs to departments (S08) — one person can be HOD of multiple departments
    │   ├── Build org hierarchy (S09) — set reporting managers
    │   ├── Create competencies (S13)
    │   ├── Create rating scales (S14)
    │   ├── Create question templates (S15) — one per group (IC, TM, HOD, CXO)
    │   └── Create mapping templates (S16) — define reviewer relationships
    │
    ├── CYCLE CREATION
    │   ├── Create cycle via 6-step wizard (S11)
    │   │   ├── Step 1: Basic info (name, description, dates)
    │   │   ├── Step 2: Select employees to include
    │   │   ├── Step 3: Assign question templates per group
    │   │   ├── Step 4: Configure reviewer mappings with labeled relationship types
    │   │   │           (Peer, Cross-Peer, Reporting Manager, Direct Report, Subordinate, CXO, Custom)
    │   │   ├── Step 5: Set visibility rules (who sees what level of detail)
    │   │   └── Step 6: Review & launch (or save as draft)
    │   └── Launch cycle → triggers emails to all participants
    │
    ├── DURING ACTIVE CYCLE
    │   ├── Monitor progress (S20) — who submitted, who hasn't
    │   ├── Send reminders (manual trigger or scheduled)
    │   ├── Fill on behalf (S21) — for absent reviewers
    │   ├── Reopen submitted forms (S22) — if errors found
    │   └── Own forms: fill self-feedback + colleague reviews (S17-S19)
    │
    ├── AFTER FORM CLOSING → HR REVIEW PHASE
    │   ├── HR Review Dashboard (S37):
    │   │   ├── Review all ratings with anomaly detection
    │   │   ├── Exclude a specific reviewer's rating for a reviewee (with documented reason)
    │   │   ├── Override a specific rating value (with documented reason)
    │   │   ├── Mark ratings as "do not consider" (with documented reason)
    │   │   └── Scores recalculated using adjusted data (originals preserved)
    │   ├── Publish results (after HR review complete)
    │   └── View org-wide dashboard (S27)
    │
    └── ONGOING
        ├── View historical trends (S30)
        ├── Compare employees/departments (S31)
        ├── Download PDF reports (S29)
        └── Export data to CSV
```

### 4.2 IC (Individual Contributor) Journey

```
Login via Email OTP
    │
    ├── NO ACTIVE CYCLE
    │   └── Dashboard shows: "No active review cycle" or past results (if any)
    │
    ├── CYCLE LAUNCHED (FORM_ACTIVE)
    │   ├── Email notification: "A new review cycle has started"
    │   ├── Pending work overview (S17)
    │   │   ├── Self-feedback: Not Started / In Progress / Submitted
    │   │   ├── Colleague reviews: list of pending names
    │   │   └── Progress: "X of Y completed" (counter only, no names of completed)
    │   ├── Fill self-feedback (S18) — labels only, no numeric values
    │   │   ├── Questions grouped by competency
    │   │   ├── Save draft → come back later
    │   │   └── Submit → form disappears permanently
    │   └── Fill colleague feedback (S19) — anonymous, labels only
    │       ├── One form per assigned reviewee
    │       ├── Save draft → come back later
    │       └── Submit → form disappears permanently
    │
    ├── FORM_CLOSED
    │   └── "Form filling has ended. Results will be published soon."
    │       No trace of what you reviewed or who you reviewed.
    │
    └── PUBLISHED
        ├── Dashboard (S24) shows own results:
        │   ├── Overall label (e.g., "Significant Impact")
        │   ├── Per-competency labels (e.g., Communication: "Outstanding")
        │   ├── Self vs 360 comparison (labels, not numbers)
        │   └── Per-question labels (if visibility configured)
        └── No trace of outbound reviews. Ever.
```

### 4.3 TM (Team Manager) Journey

```
Same as IC journey PLUS:
    │
    ├── DURING FORM_ACTIVE (if visibility configured):
    │   └── Can see team members' completion STATUS only
    │       (submitted/pending counts — NOT actual ratings)
    │
    └── AFTER PUBLISHED:
        ├── Own results (same as IC)
        └── Team dashboard (S25):
            ├── Each direct report's overall label
            ├── Each direct report's competency labels
            └── Team-level competency overview (labels only)
            NO NUMERIC SCORES. Labels only for TM.
```

### 4.4 HOD (Head of Department) Journey

**Multi-department support:** One person can be HOD of multiple departments (e.g., Akshay = HOD of Pre-Sales AND Sales). HOD department assignment is separate from their employee department — managed via `department_heads` mapping (employee_id → department_id, many-to-many).

```
Same as TM journey but scope = ALL departments they manage:
    │
    ├── DURING FORM_ACTIVE (if visibility configured):
    │   └── Department-wide completion STATUS for EACH managed department (per-team breakdown)
    │       If HOD of multiple departments: department selector/tabs to switch between views
    │
    └── AFTER PUBLISHED:
        ├── Own results (same as IC)
        └── Department dashboard (S26):
            ├── Department selector (if managing multiple departments)
            ├── Per-team overview labels (for selected department)
            ├── Department competency overview (labels only)
            ├── Individual report per employee in dept (labels)
            └── Cross-department comparison view (if managing multiple)
```

### 4.5 CXO / Admin Journey

```
Same as HOD but scope = entire organization + NUMERIC SCORES:
    │
    └── AFTER PUBLISHED:
        ├── Own results (numeric + labels, togglable)
        └── Admin dashboard (S27):
            ├── Org-wide score distribution
            ├── Department comparison (numeric)
            ├── Top/bottom performers
            ├── Competency heatmap (numeric)
            ├── Score breakdown BY REVIEWER TYPE (Peer vs Manager vs Subordinate vs CXO etc.)
            ├── Individual drill-down to per-question per-reviewer level
            ├── PDF report generation
            ├── Historical trends across cycles
            └── CSV data export
```

---

## 5. Module Deep-Dive: Auth & User Management (Module 1)

### 5.1 Authentication Flow

#### Phase 1: Email OTP Authentication

```
User enters company email on Login Page (S01)
    → Backend checks: employee exists in DB? active?
    → If not found: "Your account is not registered. Contact HR."
    → If inactive: "Your account is deactivated. Contact HR."
    → If found + active: generate OTP, send to email
    → User enters OTP on Verify Page (S02)
    → Backend validates OTP
    → If valid: create JWT (15min access + 7d refresh httpOnly cookie)
    → If expired: "OTP expired. Request a new one."
    → If invalid: "Incorrect OTP. X attempts remaining."
    → Redirect to /dashboard (or original requested URL)
```

**OTP rules:**
- OTP is 6-digit numeric
- OTP valid for 5 minutes (see Q9 in Open Questions)
- Max 3 attempts per OTP; after 3 failures, OTP is invalidated → must request new one
- Max 5 OTP requests per email per hour (rate limiting)
- Employee MUST be pre-registered in DB by HR Admin before they can log in
- OTP sent via company email (SMTP integration required)

#### Phase 2: O365 OAuth SSO (Future Enhancement)

```
User clicks "Sign in with Microsoft" on Login Page
    → Standard OAuth flow: redirect → consent → callback → JWT
    → Falls back to Email OTP if O365 not configured
```

**Edge cases:**

- First-time login: employee must exist in our DB first (HR imports them)
- Token refresh: silent, automatic, queue-based (see TDD doc §11.6)
- Logout: clear JWT, clear query cache, redirect to /login
- Multiple tabs: all share the same auth state (Zustand)

### 5.2 Dynamic RBAC System (Role-Based Access Control)

HR Admin can create and manage roles via UI (S35, S36). Roles are NOT predefined-only.

#### Permission Model

Permissions are granular at `module.action` level:

| Module       | Permissions                                                                      |
| ------------ | -------------------------------------------------------------------------------- |
| `employees`  | `create`, `read`, `update`, `deactivate`, `archive`, `import`, `export`          |
| `cycles`     | `create`, `read`, `update`, `launch`, `close`, `publish`                         |
| `masters`    | `competencies.manage`, `rating_scales.manage`, `questions.manage`, `mappings.manage` |
| `feedback`   | `fill_on_behalf`, `reopen_form`, `view_progress`                                 |
| `hr_review`  | `view`, `exclude_rating`, `override_rating`, `mark_dnc`                          |
| `dashboard`  | `view_own`, `view_team`, `view_department`, `view_org`, `view_numeric`           |
| `reports`    | `generate_pdf`, `export_csv`, `view_trends`, `view_comparison`                   |
| `settings`   | `manage_roles`, `manage_permissions`, `manage_master_data`                        |

#### Default Roles (System-Seeded)

| Role       | Type   | Description                              | Key Permissions                              |
| ---------- | ------ | ---------------------------------------- | -------------------------------------------- |
| HR_ADMIN   | System | Full platform access                     | All permissions                              |
| EMPLOYEE   | System | Basic employee access                    | `dashboard.view_own`, `feedback.*` (own)     |

HR Admin can create additional roles (e.g., "Department Lead", "HR Coordinator") and assign any combination of permissions.

#### Role Management Screen (S35)

```
┌──────────────────────────────────────────────────────────────────────┐
│ Roles & Permissions                                     [+ New Role] │
├──────────────────────────────────────────────────────────────────────┤
│ Role Name    │ Type    │ Users │ Description          │ Actions      │
│ HR_ADMIN     │ System  │ 3     │ Full platform access │ View         │
│ EMPLOYEE     │ System  │ 297   │ Basic employee access│ View         │
│ HR Coord     │ Custom  │ 5     │ Can manage employees │ Edit │ Delete│
│ Dept Lead    │ Custom  │ 12    │ Dept-level dashboards│ Edit │ Delete│
├──────────────────────────────────────────────────────────────────────┤
│ System roles cannot be edited or deleted. Custom roles are fully    │
│ configurable.                                                        │
└──────────────────────────────────────────────────────────────────────┘
```

#### Permission Assignment Screen (S36)

```
┌──────────────────────────────────────────────────────────────────────┐
│ ← Back to Roles                                                      │
│                                                                      │
│ Role: HR Coordinator                                    [Save] [Cancel]│
├──────────────────────────────────────────────────────────────────────┤
│ MODULE: Employees                                                    │
│ ☑ employees.create   ☑ employees.read   ☑ employees.update          │
│ ☐ employees.deactivate   ☐ employees.archive                        │
│ ☑ employees.import   ☑ employees.export                              │
│                                                                      │
│ MODULE: Cycles                                                       │
│ ☐ cycles.create   ☑ cycles.read   ☐ cycles.update                   │
│ ☐ cycles.launch   ☐ cycles.close  ☐ cycles.publish                  │
│                                                                      │
│ MODULE: Dashboard                                                    │
│ ☑ dashboard.view_own   ☐ dashboard.view_team                        │
│ ☐ dashboard.view_department   ☐ dashboard.view_org                   │
│ ...                                                                  │
└──────────────────────────────────────────────────────────────────────┘
```

**Future-proofing:** When new modules are added, new permissions are registered in the permission registry and automatically appear in the assignment UI. No code changes needed to expose new permissions to existing roles.

**API:** `GET/POST/PUT/DELETE /api/v1/roles`, `GET /api/v1/permissions`, `PUT /api/v1/roles/:id/permissions`

### 5.3 Employee Management — Screen by Screen

#### S04: Employee List

```
┌──────────────────────────────────────────────────────────────────────┐
│ Employees                                            [+ Add Employee]│
├──────────────────────────────────────────────────────────────────────┤
│ [🔍 Search by name, email, ID...]                                    │
│                                                                      │
│ Filters: [Department ▾] [Location ▾] [Designation ▾] [Group ▾]      │
│          [Role ▾] [Status: Active ▾]                                 │
│                                                                      │
│ [Import CSV] [Export CSV]                                            │
├──────────────────────────────────────────────────────────────────────┤
│ ID    │ Name        │ Email         │ Dept    │ Location │ Status   │⋮│
│ EMP001│ John Doe    │ john@...      │ Engg    │ AHM      │ 🟢Active │⋮│
│ EMP002│ Alice Smith │ alice@...     │ Product │ BLR      │ 🟢Active │⋮│
│ ...                                                                  │
├──────────────────────────────────────────────────────────────────────┤
│ Showing 1-25 of 312                                     [< 1 2 3 >] │
└──────────────────────────────────────────────────────────────────────┘

Row actions (⋮ menu):
  - View Details → navigates to S06
  - Edit → navigates to S06 in edit mode
  - Deactivate → confirmation dialog
  - Reactivate (if inactive) → confirmation dialog
  - Archive → confirmation dialog (irreversible warning)
```

**Data requirements:**

- API: `GET /api/v1/employees?search=&department_id=&location_id=&designation_id=&group_id=&role=&status=active&sort=full_name&order=asc&cursor=&limit=25`
- Master data for filter dropdowns: `GET /api/v1/departments`, `/locations`, `/designations`, `/groups`, `/roles`
- Debounced search (300ms)
- All filter state in URL (shareable, bookmarkable)
- Sortable columns: Name, Department, Location, Designation, DOJ
- Empty state: "No employees found. Add your first employee or import via CSV."

**UX decisions:**

- Ant Design `<Table>` with server-side pagination
- Search input with clear button, debounced 300ms
- Filter dropdowns with `showSearch` for large lists
- Status filter defaults to "Active" (most common view)
- Row click → navigate to detail (not edit — read-first pattern)
- Actions via antd `<Dropdown>` menu on each row
- Bulk actions bar appears when rows selected (future: bulk deactivate, bulk role change)

#### S05: Create Employee

```
┌──────────────────────────────────────────────────────────────────────┐
│ ← Back to Employees                                                  │
│                                                                      │
│ Create New Employee                                                  │
├──────────────────────────────────────────────────────────────────────┤
│ BASIC INFORMATION                                                    │
│ Employee ID *    [____________]     Full Name *     [____________]   │
│ Email *          [____________]     Date of Joining [📅 ________]   │
│                                                                      │
│ ORGANIZATION                                                         │
│ Department *     [▾ Select...]      Location *      [▾ Select...]   │
│ Designation *    [▾ Select...]      Group *         [▾ Select...]   │
│                                                                      │
│ GROUP & ROLE                                                         │
│ Group *        [▾ IC / TM / HOD / CXO]                              │
│ Role *         [▾ Select role(s)...] (from roles defined in S35)    │
│ (exactly one group + one or more roles)                              │
│                                                                      │
│ REPORTING                                                            │
│ Reporting Manager [🔍 Search employee...  ▾]                         │
│ (disabled if Group = CXO)                                            │
│                                                                      │
│                                          [Cancel]  [Create Employee] │
└──────────────────────────────────────────────────────────────────────┘
```

**Validation (antd Form rules):**

- Employee ID: required, 1-20 chars, unique (server-side check)
- Full Name: required, 1-200 chars
- Email: required, valid email format, unique (server-side check)
- Department/Location/Designation: required, must be valid ID
- Group: required, exactly 1 (IC/TM/HOD/CXO)
- Role: required, at least 1 role from role registry
- Reporting Manager: required unless Group = CXO
- Date of Joining: required, valid date, not in future

**Server-side validation errors mapped to form fields via `form.setFields()`**

**API:** `POST /api/v1/employees`

#### S06: Employee Detail

```
┌──────────────────────────────────────────────────────────────────────┐
│ ← Back to Employees                                    [Edit] [⋮]   │
│                                                                      │
│ John Doe                                           🟢 Active         │
│ EMP001 · john.doe@motadata.com                                       │
├──────────────────────────────────────────────────────────────────────┤
│ [Profile]  [Activity Log]  [Review History]                          │
├──────────────────────────────────────────────────────────────────────┤
│ Department      Engineering          Location       Ahmedabad        │
│ Designation     Software Engineer    Group          IC               │
│ Roles           IC, HR_ADMIN         DOJ            Jan 15, 2024     │
│ Reporting To    Michael Roberts                                      │
│ Direct Reports  5 employees          Created By     Admin            │
│ Created At      Mar 1, 2026          Updated At     Mar 3, 2026      │
└──────────────────────────────────────────────────────────────────────┘
```

**Tabs:**

- **Profile:** All employee fields (view mode by default, edit mode via Edit button)
- **Activity Log:** Audit trail for this employee (role changes, dept changes, etc.)
- **Review History:** Past cycle participation and result labels (if published)

**Actions (⋮ menu):** Deactivate, Reactivate, Archive

**API:** `GET /api/v1/employees/:id`

#### S07: Bulk Import Wizard

5-step wizard using antd `<Steps>`:

1. **Upload:** Drag-drop or browse CSV, download template link
2. **Validation:** System parses CSV, shows row-by-row validation errors
3. **Preview:** Shows what will be created vs updated, with counts
4. **Confirm:** "Import X new employees, update Y existing" → Import button
5. **Results:** Summary with error log download

**API:** `POST /api/v1/employees/import` (multipart form data)

#### S08: Master Data View

Tabbed view (antd `<Tabs>`) with 5 tabs:

- **Departments:** Table with name, code, employee count, HOD(s) assigned
- **Locations:** Table with name, code, employee count
- **Designations:** Table with name, code, employee count
- **Groups:** Table with name (IC/TM/HOD/CXO), code, employee count — these determine cycle-level question templates and dashboard views
- **Department Heads:** Table showing HOD → department mappings (many-to-many). Admin can assign/remove HOD-department relationships here.

Groups are **read-only** (system-defined: IC/TM/HOD/CXO).
Departments are **admin-editable** — supports hierarchical tree CRUD (add sub-department, edit, reorder, deactivate with cascade). Uses materialized `path` for fast descendant queries.
Locations, Designations are **admin-editable** — CRUD via UI.
Reviewer Types are **admin-editable** — system types (self, reporting_manager) immutable; admin can add custom types.
Department Head assignments are **editable** by HR Admin. Cascading visibility: HOD of a parent department sees all descendant sub-departments.
Each tab has search and links "X employees" → filtered employee list.

**Note:** Roles are managed separately in S35/S36 (RBAC Management), not in Master Data.

#### S09: Org Hierarchy Tree

Interactive tree view (antd `<Tree>`) showing reporting structure.

- Root nodes: CXO-level employees (no reporting manager)
- Expand/collapse branches
- Search to find and highlight an employee
- Click employee → shows info card with quick actions
- Quick action: "Change Manager" → opens modal to reassign

**API:** `GET /api/v1/employees/hierarchy` (returns tree structure)

---

## 6. Module Deep-Dive: Cycle Management (Module 2)

### 6.1 Master Data CRUD (Setup Before Cycles)

Before creating a cycle, HR Admin must set up:

#### S13: Competency Master

| What       | Detail                                                                               |
| ---------- | ------------------------------------------------------------------------------------ |
| Purpose    | Define competency categories (Communication, Leadership, Technical Excellence, etc.) |
| CRUD       | Full: Create, Read, Update, Deactivate                                               |
| Fields     | Name, description, is_active                                                         |
| Constraint | Cannot deactivate if used in active cycle                                            |
| API        | `GET/POST/PUT/DELETE /api/v1/competencies`                                         |

#### S14: Rating Scale Master

| What         | Detail                                                                                                         |
| ------------ | -------------------------------------------------------------------------------------------------------------- |
| Purpose      | Define rating options with label-to-score mapping                                                              |
| Example      | "Not Enough Impact" = 1, "Moderate Impact" = 2, "Significant Impact" = 3, "Outstanding Impact" = 4             |
| Also defines | Score-to-label ranges for calculated averages (e.g., 0.00-1.49 → "Not Enough", 1.50-2.49 → "Moderate", etc.) |
| CRUD         | Full: Create, Read, Update, Deactivate                                                                         |
| Constraint   | Cannot modify if used in active cycle                                                                          |
| API          | `GET/POST/PUT/DELETE /api/v1/rating-scales`                                                                  |

#### S15: Question Template Master

| What                | Detail                                                                |
| ------------------- | --------------------------------------------------------------------- |
| Purpose             | Define sets of questions per group (IC questions, TM questions, etc.) |
| Structure           | Template → has questions → each question maps to a competency       |
| Fields per template | Name, target group, description                                       |
| Fields per question | Text, competency (FK), display_order, is_comment_enabled              |
| CRUD                | Full CRUD on templates and their questions                            |
| Constraint          | Cannot modify if used in active cycle                                 |
| API                 | `GET/POST/PUT/DELETE /api/v1/question-templates`                    |

#### S16: Mapping Template Master

| What            | Detail                                                                  |
| --------------- | ----------------------------------------------------------------------- |
| Purpose         | Define reviewer relationship rules (who reviews whom)                   |
| Example rules   | "Each IC reviewed by: reporting manager + 2 peers + 1 cross-functional" |
| Structure       | Template → has mapping rules per group                                 |
| Fields per rule | Source group, reviewer types with counts                                |
| CRUD            | Full CRUD                                                               |
| API             | `GET/POST/PUT/DELETE /api/v1/mapping-templates`                       |

### 6.2 Cycle Creation Wizard (S11)

6-step wizard. Each step must be completed before next. Can save as DRAFT at any point.

#### Step 1: Basic Information

| Field                  | Type     | Required | Detail                        |
| ---------------------- | -------- | -------- | ----------------------------- |
| Cycle Name             | Text     | Yes      | e.g., "Q1 2026 360 Feedback"  |
| Description            | Textarea | No       | Purpose, context              |
| Form Active Start Date | Date     | Yes      | When forms become available   |
| Form Active End Date   | Date     | Yes      | Deadline for form submission  |
| Rating Scale           | Select   | Yes      | Pick from Rating Scale Master |

#### Step 2: Select Employees

| What       | Detail                                                          |
| ---------- | --------------------------------------------------------------- |
| Input      | Select which employees participate in this cycle                |
| Options    | All active employees, by department, by group, manual selection |
| Display    | Table of selected employees with name, dept, group, designation |
| Validation | At least 1 employee required                                    |
| Constraint | Only one active cycle at a time (system-wide)                   |

#### Step 3: Assign Question Templates

| What       | Detail                                                     |
| ---------- | ---------------------------------------------------------- |
| Input      | Assign a question template to each group in the cycle      |
| Example    | IC employees → "IC 360 Template", TM → "TM 360 Template" |
| Display    | Group → Template mapping table                            |
| Validation | Every group with employees in cycle must have a template   |

#### Step 4: Configure Reviewer Mappings (with Relationship Type Labels)

| What               | Detail                                                                            |
| ------------------ | --------------------------------------------------------------------------------- |
| Input              | Define who reviews whom, with a labeled relationship type for each pair           |
| Options            | Use mapping template (auto-generate) or manual assignment                         |
| Auto-generate      | System applies template rules using org hierarchy                                 |
| Manual override    | Admin can add/remove specific reviewer-reviewee pairs                             |
| Display            | Per-employee table: reviewee → list of assigned reviewers with relationship type |
| Relationship types | Self, Reporting Manager, Direct Report, Peer, Cross-Peer, Subordinate, CXO, Custom |
| Label assignment   | Each reviewer-reviewee pair gets exactly one relationship type label              |
| Why labels matter  | Analytics/dashboards can break down scores BY reviewer type (e.g., "What did peers say vs what did the reporting manager say?") |
| Constraint         | Each employee should have 8-15 reviewers (configurable, warning if outside range) |

#### Step 5: Visibility & Privacy Configuration

| Setting                                           | Options                             | Default        |
| ------------------------------------------------- | ----------------------------------- | -------------- |
| TM sees team completion during FORM_ACTIVE        | Yes / No                            | Yes            |
| HOD sees department completion during FORM_ACTIVE | Yes / No                            | Yes            |
| IC sees per-competency breakdown after PUBLISHED  | Yes / No                            | Yes            |
| IC sees per-question breakdown after PUBLISHED    | Yes / No                            | No             |
| TM sees team per-competency breakdown             | Yes / No                            | Yes            |
| TM sees team per-question breakdown               | Yes / No                            | No             |
| Score-to-label range overrides                    | Custom ranges or use scale defaults | Scale defaults |

#### Step 6: Review & Launch

| What              | Detail                                                                        |
| ----------------- | ----------------------------------------------------------------------------- |
| Display           | Summary of all config: dates, employee count, templates, mappings, visibility |
| Actions           | Save as Draft, Launch Cycle                                                   |
| Launch validation | All steps complete, no conflicts, no active cycle already running             |
| On Launch         | Cycle status → LAUNCHED, email notifications sent to all participants        |

### 6.3 Cycle State Machine

```
DRAFT → LAUNCHED → FORM_ACTIVE → FORM_CLOSED → HR_REVIEW → PUBLISHED
  │         │          │              │              │
  │         │          │              │              └── Admin reviews/adjusts ratings
  │         │          │              │                  Exclude, override, mark-DNC (with reasons)
  │         │          │              │                  Original ratings PRESERVED (immutable)
  │         │          │              │                  Scores recalculated with adjustments
  │         │          │              └── Admin can reopen forms, fill-on-behalf
  │         │          │                  Score recalculation on changes
  │         │          └── Forms live, employees fill them
  │         └── Employees notified, waiting for form start date
  └── Being configured via wizard
```

| Transition                   | Trigger                                        | What Happens                                        |
| ---------------------------- | ---------------------------------------------- | --------------------------------------------------- |
| DRAFT → LAUNCHED            | Admin clicks "Launch"                          | Validation, email notifications sent                |
| LAUNCHED → FORM_ACTIVE      | Form start date reached                        | Forms become accessible to employees                |
| FORM_ACTIVE → FORM_CLOSED   | Form end date reached OR admin manually closes | All non-submitted forms frozen, scores calculated   |
| FORM_CLOSED → HR_REVIEW     | Admin clicks "Begin Review" (or automatic)     | HR Review Dashboard (S37) becomes active            |
| HR_REVIEW → PUBLISHED       | Admin clicks "Publish" (after review complete) | Results visible to employees per visibility config  |

**Constraint:** Only ONE cycle can be in LAUNCHED/FORM_ACTIVE/FORM_CLOSED/HR_REVIEW state at a time. Multiple DRAFT and PUBLISHED cycles can coexist.

---

## 7. Module Deep-Dive: Feedback Journey (Module 3)

### 7.1 Pending Work Overview (S17)

What each role sees when they log in during FORM_ACTIVE:

```
┌──────────────────────────────────────────────────────────────────────┐
│ Q1 2026 360 Feedback                                                 │
│ Deadline: March 31, 2026 (14 days remaining)                        │
├──────────────────────────────────────────────────────────────────────┤
│ YOUR PROGRESS: 3 of 8 completed                                     │
│ ████████████░░░░░░░░ 37.5%                                          │
├──────────────────────────────────────────────────────────────────────┤
│ PENDING WORK                                                         │
│ ┌────────────────────────────────────────────────────────────────┐   │
│ │ ⭐ Self-Feedback                           [Not Started →]     │   │
│ │ Ravi Mehta (Peer)                          [Not Started →]     │   │
│ │ Priya Shah (Reporting Manager)             [In Progress →]     │   │
│ │ Amit Patel (Cross-functional)              [Not Started →]     │   │
│ │ Neha Gupta (Peer)                          [Not Started →]     │   │
│ └────────────────────────────────────────────────────────────────┘   │
│                                                                      │
│ ℹ️ Submitted reviews are removed from this list for confidentiality. │
└──────────────────────────────────────────────────────────────────────┘
```

**Privacy rules (critical, non-negotiable):**

- PV-01: No "completed" section. Submitted forms vanish from the list.
- PV-02: Progress counter only ("3 of 8"). No names of completed reviews.
- PV-03: After all done: "You have completed all assigned reviews. Thank you!"
- PV-04: After FORM_CLOSED: "Form filling has ended." Zero details.
- PV-05: After PUBLISHED: No record of who you reviewed. Only own results.
- PV-06: These rules apply to ALL roles (IC, TM, HOD). Even managers.

### 7.2 Self-Feedback Form (S18)

- Questions from the question template assigned to the employee's group
- Grouped by competency with section headers
- **Rating selector: TEXT LABELS ONLY.** Never show numeric values (1, 2, 3, 4)
- Each option shows: label text + color indicator
- Per-question optional comment field (if enabled in template)
- Save as Draft → come back later (all saved)
- Submit → confirmation dialog → form disappears permanently
- Admin can reopen → creates FRESH empty form (old responses discarded)

### 7.3 Colleague Feedback Form (S19)

Same as self-feedback but:

- Header shows: reviewee name, designation, department, your relationship type
- Confidentiality notice: "Your feedback is confidential and anonymous."
- Post-submit reminder: "Please do not discuss your ratings with the person reviewed."
- One form per assigned reviewee per cycle

### 7.4 Score Calculation

Triggered automatically on FORM_ACTIVE → FORM_CLOSED transition.

**Two-dimensional scoring:**

- **Vertical (per-reviewer):** Each reviewer's average across all questions → Final score = average of all reviewer averages
- **Horizontal (per-competency):** Average of all reviewers' ratings on questions in that competency
- **Horizontal (per-question):** Average of all reviewers' ratings on that question

**Rules:**

- Self-feedback EXCLUDED from 360 score (used only for self-vs-360 comparison)
- Only SUBMITTED forms counted
- Equal weight per reviewer (no type-based weighting in Phase 1)
- Score → label mapping via rating scale ranges
- Scores also calculated per reviewer type (Peer, Manager, etc.) for analytics breakdown
- HR Review adjustments (excludes, overrides, DNC) applied before final score calculation

### 7.5 Admin Overrides

**Fill on Behalf (S21):**

- Admin fills a form as a specific reviewer (e.g., reviewer on leave)
- Audit trail: "Filled by Admin on behalf of [reviewer]"
- Triggers score recalculation

**Reopen Form (S22):**

- Admin reopens a submitted form for re-submission
- Previous responses DISCARDED. Reviewer gets fresh empty form.
- Can reopen during FORM_ACTIVE and FORM_CLOSED
- No hardcoded limit on reopens. Full audit trail.
- Triggers score recalculation on re-submission

### 7.6 HR Review Phase (S37) — NEW

After FORM_CLOSED, the cycle enters HR_REVIEW state. This is a mandatory step before publishing.

#### Purpose

Allow HR Admin to review all ratings, identify anomalies, and make justified adjustments before results are visible to employees. Ensures fairness, removes bias, and documents all decisions.

#### HR Review Dashboard (S37)

```
┌──────────────────────────────────────────────────────────────────────┐
│ HR Review: Q1 2026 360 Feedback                     [Publish Results]│
│ Status: HR_REVIEW │ Adjustments: 3 │ Pending: 0                     │
├──────────────────────────────────────────────────────────────────────┤
│ [🔍 Search employee...]  Filters: [Department ▾] [Group ▾] [Flags ▾]│
├──────────────────────────────────────────────────────────────────────┤
│ Employee    │ Dept    │ Score │ Reviewers │ Flags   │ Actions        │
│ John Doe    │ Engg    │ 3.42  │ 12/12     │ —       │ [Review]       │
│ Alice Smith │ Product │ 1.20  │ 10/10     │ ⚠ Low   │ [Review]       │
│ Bob Jones   │ Sales   │ 3.98  │ 8/9       │ ⚠ Gap   │ [Review]       │
├──────────────────────────────────────────────────────────────────────┤
│ Click [Review] to see per-reviewer breakdown and make adjustments   │
└──────────────────────────────────────────────────────────────────────┘

Per-Employee Review Detail (expandable or modal):
┌──────────────────────────────────────────────────────────────────────┐
│ Review: Alice Smith (Product, IC)              Original Score: 1.20  │
├──────────────────────────────────────────────────────────────────────┤
│ Reviewer        │ Type     │ Avg Score │ Status   │ Action           │
│ Ravi Mehta      │ Peer     │ 1.00      │ Active   │ [Exclude] [Edit] │
│ Priya Shah      │ Manager  │ 2.50      │ Active   │ [Exclude] [Edit] │
│ Amit Patel      │ Cross    │ 1.10      │ Excluded │ Reason: "..."    │
│ Self            │ Self     │ 3.00      │ N/A      │ (not in 360)     │
├──────────────────────────────────────────────────────────────────────┤
│ Adjusted Score: 1.75 (recalculated without excluded ratings)        │
│ Original Score: 1.20 (preserved for audit)                          │
└──────────────────────────────────────────────────────────────────────┘
```

#### Available Actions (all require documented reason)

| Action              | What It Does                                                              | Data Model                                        |
| ------------------- | ------------------------------------------------------------------------- | ------------------------------------------------- |
| Exclude rating      | Remove a specific reviewer's rating for a specific reviewee              | `rating_adjustments` record: type=EXCLUDE          |
| Override rating     | Change a specific rating value to a different value                       | `rating_adjustments` record: type=OVERRIDE, new_value |
| Mark DNC            | "Do Not Consider" — similar to exclude but with distinct semantic meaning | `rating_adjustments` record: type=DNC              |
| Undo adjustment     | Revert a previous adjustment (restores original)                         | Soft-delete the adjustment record                  |

#### Data Integrity Rules

- **Immutable originals:** Original ratings are NEVER modified. All adjustments are stored as separate records in `rating_adjustments` table.
- **Reason required:** Every adjustment must include a text reason (min 10 chars). No silent changes.
- **Full audit trail:** Who made the adjustment, when, what was changed, why.
- **Score recalculation:** Scores are recalculated in real-time as adjustments are made, using only non-excluded/non-DNC ratings.
- **Transparency:** After publish, the fact that HR review occurred is visible to CXO (not the specific adjustments to individual employees).

**API:** `GET /api/v1/cycles/:id/review`, `POST /api/v1/cycles/:id/review/adjustments`, `DELETE /api/v1/cycles/:id/review/adjustments/:id`

### 7.7 Publish Flow

Pre-publish checklist (enforced in HR_REVIEW state):

- [ ] All expected forms submitted (or marked as missed)
- [ ] HR review completed (all flagged items addressed or acknowledged)
- [ ] Scores calculated and reviewed (including adjustments)
- [ ] Visibility settings confirmed
- [ ] No pending admin actions

Admin clicks "Publish" → Cycle status → PUBLISHED → Email notifications → Results visible per role.

---

## 8. Module Deep-Dive: Dashboard & Analytics (Module 4)

### 8.1 Score Display Rules (Universal)

| Role     | Sees Numeric Scores? | Sees Labels? | Toggle?                    |
| -------- | -------------------- | ------------ | -------------------------- |
| IC       | Never                | Always       | No                         |
| TM       | Never                | Always       | No                         |
| HOD      | Never                | Always       | No                         |
| CXO      | Yes                  | Yes          | Yes (toggle between views) |
| HR_ADMIN | Yes                  | Yes          | Yes                        |

### 8.2 IC Dashboard (S24)

After PUBLISHED, IC sees:

| Section                      | Content                                                                      | Visual                                     |
| ---------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------ |
| Overall Result               | Label + color (e.g., "Significant Impact" in green)                          | Large centered card                        |
| Competency Breakdown         | Per-competency labels                                                        | Horizontal bar chart (labels, not numbers) |
| Self vs 360                  | Side-by-side comparison of self-assessment label vs 360 label per competency | Grouped bar chart                          |
| Per-Question (if configured) | Per-question labels                                                          | Expandable accordion per competency        |
| Reviewer Count               | "Based on feedback from X reviewers" — number only, no names                | Text                                       |

### 8.3 TM Dashboard (S25)

Everything IC sees for own results, PLUS:

| Section            | Content                                      | Visual                        |
| ------------------ | -------------------------------------------- | ----------------------------- |
| Team Overview      | Each direct report's overall label           | Table: Name, Label, Color     |
| Team Competency    | Per-competency labels for each team member   | Heatmap (colors, not numbers) |
| Team Member Detail | Click → individual report (S28) with labels | Drill-down                    |

### 8.4 HOD Dashboard (S26)

Everything TM sees but scoped to ALL departments the HOD manages:

| Section                  | Content                                                                            |
| ------------------------ | ---------------------------------------------------------------------------------- |
| Department Tree Selector | Tree dropdown to switch between managed departments and sub-departments. Cascading visibility: selecting a parent shows all descendant sub-departments. Breadcrumb navigation for drill-down. |
| Department Overview      | All employees in selected dept + all sub-departments with overall labels. Filterable by sub-department. |
| Sub-Department Breakdown | Expandable tree: each sub-department's aggregate label, employee count. Click to drill into sub-dept. Scores roll up from descendants. |
| Per-Team Breakdown       | Group by team manager, show team-level averages (labels). Scoped to selected department/sub-department. |
| Department Competency    | Competency overview across department including all sub-departments (labels). Can scope to specific sub-department. |
| Cross-Department View    | If managing multiple departments: side-by-side comparison of department averages including sub-department roll-ups. |

**Multi-department note:** HOD-department mapping is many-to-many via `department_heads` table. The dashboard queries all departments where `department_heads.employee_id = current_user.id`.

### 8.5 Admin/CXO Dashboard (S27)

Full numeric access:

| Section                     | Content                                                                          | Visual              |
| --------------------------- | -------------------------------------------------------------------------------- | ------------------- |
| Org Score Distribution      | How many employees in each label band                                            | Histogram/donut     |
| Department Comparison       | Average scores per department                                                    | Bar chart (numeric) |
| Top/Bottom Performers       | Highest and lowest scoring employees                                             | Ranked table        |
| Competency Heatmap          | Departments × Competencies with numeric scores                                  | Color-coded matrix  |
| Score by Reviewer Type      | Breakdown of scores by relationship type (Peer vs Manager vs Subordinate vs CXO) | Grouped bar chart   |
| Reviewer Type Comparison    | "What did peers say vs what did the reporting manager say?" per employee          | Side-by-side table  |
| Completion Summary          | Forms submitted / missed / total                                                 | Stats cards         |
| HR Review Summary           | Number of adjustments made during HR review phase                                | Stats card          |
| Individual Drill-Down       | Click employee → full report with per-reviewer breakdown                        | S28                 |

### 8.6 PDF Report (S29)

Downloadable per-employee PDF containing:

- Employee info, cycle info
- Overall score + label
- Per-competency scores + labels
- Per-question scores + labels
- Self vs 360 comparison
- Charts (radar, bar)

### 8.7 Historical Trends (S30)

Cross-cycle comparison for HR Admin/CXO:

- Employee score trend across published cycles (line chart)
- Department average trend (line chart)
- Competency trend (grouped bar chart)

### 8.8 Comparison Tool (S31)

Side-by-side comparison:

- Employee vs Employee (select 2-5 employees)
- Department vs Department
- Cycle vs Cycle (same employees across different time periods)

---

## 9. Cross-Module Dependencies

```
Module 1 (Auth + User Mgmt)
    │
    ├── Provides: Employee data, roles, hierarchy, master data
    │
    ▼
Module 2 (Cycle Management)
    │
    ├── Depends on: Employees, groups, departments (for selection & templates)
    ├── Provides: Cycle config, reviewer mappings, question templates
    │
    ▼
Module 3 (Feedback Journey)
    │
    ├── Depends on: Cycle config, employee data, mappings, templates
    ├── Provides: Submitted forms, calculated scores
    │
    ▼
Module 4 (Dashboard & Analytics)
    │
    ├── Depends on: Scores, employees, cycles, competencies
    └── Provides: Visualizations, reports, exports
```

### Build Order Implication

These modules MUST be built in order. Module 2 cannot start until Module 1's backend is complete. Module 3 cannot start until Module 2 is complete. Module 4 needs Module 3's scoring engine.

**However:** Frontend and backend within each module can be parallelized. And Module 2's master data CRUD (competencies, rating scales, question templates, mapping templates) is independent of the cycle wizard — those can be built first.

---

## 10. Email Notification Touchpoints

| #   | Event                    | Recipient                    | When                                                  |
| --- | ------------------------ | ---------------------------- | ----------------------------------------------------- |
| E01 | Cycle launched           | All cycle employees          | On LAUNCHED                                           |
| E02 | Forms now active         | All cycle employees          | On FORM_ACTIVE                                        |
| E03 | Reminder (pending forms) | Employees with pending forms | Configurable: 7 days before deadline, 3 days before   |
| E04 | Deadline approaching     | Employees with pending forms | 3 days before FORM_CLOSED                             |
| E05 | Form reopened            | Specific reviewer            | When admin reopens their form                         |
| E06 | Results published        | All cycle employees          | On PUBLISHED                                          |
| E07 | Form filled on behalf    | Specific reviewer            | When admin fills on their behalf (audit notification) |
| E08 | OTP code                 | Employee requesting login    | On OTP request (Phase 1 auth)                         |

---

## 11. Technical Requirements Summary

| Requirement      | Specification                                                            |
| ---------------- | ------------------------------------------------------------------------ |
| Response time    | Page load < 2s, API response < 500ms                                     |
| Concurrent users | 50-100 (during peak form-filling)                                        |
| Data privacy     | No reviewer identity leakage. Zero trace of completed reviews.           |
| Accessibility    | WCAG 2.1 AA (keyboard nav, screen reader, contrast)                      |
| Browser support  | Chrome, Firefox, Safari, Edge (latest 2 versions)                        |
| Responsive       | 320px — 1440px (primary: desktop, secondary: tablet)                    |
| Security         | CSRF, XSS prevention, httpOnly cookies, CSP headers                      |
| Audit trail      | All state-changing operations logged with actor, timestamp, changes      |
| Data integrity   | Optimistic locking on concurrent updates, transactions on multi-step ops |

---

## 12. Open Questions & Decisions Needed

| #   | Question                                                                     | Status  | Decision                                            |
| --- | ---------------------------------------------------------------------------- | ------- | --------------------------------------------------- |
| Q1  | Auto-save drafts every 60s during form filling?                              | Open    | Engineering decision                                |
| Q2  | Max character limit for per-question comments?                               | Open    | Suggest 1000 chars                                  |
| Q3  | Should CSV bulk import support updating existing employees (match by email)? | Decided | Yes (per doc 02, UM-71/72)                          |
| Q4  | PDF report template — what charts to include?                               | Open    | Radar + bar chart at minimum                        |
| Q5  | Dark mode support in Phase 1?                                                | Decided | No — Phase 2 enhancement                           |
| Q6  | i18n support in Phase 1?                                                     | Decided | No — English only, Phase 2 enhancement             |
| Q7  | Notification preferences (opt-out of reminders)?                             | Open    | Suggest no — all notifications mandatory (Phase 1) |
| Q8  | Mobile responsive or desktop-only for Phase 1?                               | Open    | Suggest desktop-first, responsive where feasible    |
| Q9  | OTP expiry time?                                                             | Open    | Suggest 5 minutes                                   |
| Q10 | Max OTP retry attempts before cooldown?                                      | Open    | Suggest 3 attempts per OTP, then must request new; 5 OTP requests/hour/email |

---

## 13. What's Next: From Map to Tasks

This document maps the WHAT. The next step is:

1. **Review this map** — identify any gaps, wrong assumptions, missing screens
2. **Deep-dive UX** — for key screens (form filling, dashboard), define exact interactions, loading states, error states, empty states
3. **Split into milestones** — each milestone is a shippable increment visible in the browser
4. **Split milestones into atomic tasks** — each task is 1-4 hours, produces visible output + doc update
5. **Set up Mintlify** — docs site structure mirroring this module structure

---

**End of End-to-End Product Map**

This is the blueprint. Everything we build flows from this document.
