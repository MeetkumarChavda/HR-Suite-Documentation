# 08 — Database Schema Design

> Authoritative PostgreSQL 16 schema for the HR-Suite 360 Feedback Platform.
> All tables follow conventions from `DATABASE_RULES.md` and ADR-001 through ADR-006.

---

## 1. Conventions

| Convention | Rule |
|---|---|
| Primary Keys | `UUID DEFAULT gen_random_uuid()` — NO auto-increment, NO TEXT PKs |
| Timestamps | `TIMESTAMPTZ` everywhere — NO `DATETIME`, NO `TIMESTAMP` |
| Audit Columns | `created_at`, `updated_at`, `created_by`, `updated_by` on every mutable table |
| Optimistic Locking | `version INTEGER NOT NULL DEFAULT 1` on concurrently-updated tables |
| Soft Delete | `deleted_at TIMESTAMPTZ` where data must be preserved but hidden |
| Text Columns | `TEXT NOT NULL` + `CHECK` constraints — NO `ENUM`, NO `VARCHAR(n)` |
| Numeric Scores | `NUMERIC(5,2)` — NO `FLOAT`, NO `REAL` |
| Multi-Tenancy | **None.** Single-tenant deployment (ADR-002, ADR-006). NO `tenant_id`, NO RLS. |
| Pagination | Cursor-based (keyset) — NO `OFFSET` |
| Indexes | Partial indexes with `WHERE deleted_at IS NULL`; only on actual query patterns |
| Foreign Keys | `ON DELETE RESTRICT` by default; `ON DELETE CASCADE` for owned sub-resources |
| Boolean | `BOOLEAN NOT NULL DEFAULT FALSE` — never nullable booleans |
| Naming | Tables: `snake_case` plural. Columns: `snake_case`. Indexes: `idx_{table}_{columns}`. Constraints: `chk_{table}_{column}`, `uq_{table}_{columns}` |

### Auto-update Trigger

Applied to every table with `updated_at`:

```sql
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = now();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## 2. Entity-Relationship Diagram

```
┌─────────────┐       ┌──────────────┐       ┌──────────────┐
│ departments │◄──────┤  employees   │──────►│  locations   │
└──────┬──────┘  dept │              │ loc   └──────────────┘
       │              │  id          │
       │              │  employee_code       ┌──────────────┐
       ▼              │  full_name   │──────►│ designations │
┌────────────────┐    │  email       │ desig └──────────────┘
│department_heads│◄───┤  group_id    │
│  employee_id   │    │  reporting   │──────►┌──────────┐
│  department_id │    │   _manager_id│  self │  groups  │
└────────────────┘    │  status      │       └──────────┘
                      └──────┬───────┘
                             │
          ┌──────────────────┼──────────────────────┐
          ▼                  ▼                       ▼
   ┌──────────────┐  ┌──────────────┐       ┌──────────────┐
   │employee_roles│  │  otp_codes   │       │refresh_tokens│
   │ employee_id  │  │ employee_id  │       │ employee_id  │
   │ role_id ─────┤  │ otp_hash     │       │ token_hash   │
   └──────┬───────┘  │ expires_at   │       │ family_id    │
          │          └──────────────┘       └──────────────┘
          ▼
   ┌──────────────┐      ┌──────────────┐
   │    roles     │─────►│role_permissions│
   │  id, name    │      │ role_id       │
   │  is_system   │      │ permission_id─┤
   └──────────────┘      └───────┬──────┘
                                 ▼
                         ┌──────────────┐
                         │ permissions  │
                         │ module.action│
                         └──────────────┘

   ┌──────────────┐     ┌─────────────────────┐     ┌──────────────┐
   │ competencies │◄────┤      questions       │────►│question_     │
   │  id, name    │     │  question_text       │     │template_sets │
   └──────────────┘     │  competency_id       │     │ template_id  │
                        │  template_set_id     │     │ group_id     │
                        └──────────────────────┘     └──────┬───────┘
                                                            │
   ┌──────────────┐     ┌──────────────────────┐            │
   │rating_scales │────►│rating_scale_options   │     ┌──────┴───────┐
   │  id, name    │     │  numeric_value, label │     │question_     │
   │  is_default  │     │  color_hex            │     │templates     │
   └──────────────┘     └──────────────────────┘     │ rating_scale │
                                                     └──────────────┘

   ┌──────────────────────────────────────────────────────────────┐
   │                         cycles                               │
   │  id, name, state, reviewer_types_config (JSONB)             │
   └──────┬──────────┬──────────┬──────────┬──────────┬──────────┘
          │          │          │          │          │
          ▼          ▼          ▼          ▼          ▼
   ┌───────────┐ ┌─────────┐ ┌─────────┐ ┌────────┐ ┌──────────┐
   │cycle_     │ │cycle_   │ │cycle_   │ │cycle_  │ │cycle_    │
   │timelines  │ │partici- │ │question_│ │reviewer│ │visibility│
   │launch_date│ │pants    │ │sets     │ │mappings│ │_config   │
   │form_days  │ │emp+group│ │group →  │ │who     │ │JSONB     │
   │reminders  │ │         │ │template │ │reviews │ │per-phase │
   └───────────┘ └─────────┘ └─────────┘ │whom    │ └──────────┘
                                         └───┬────┘
                                             │ generates
                                             ▼
   ┌──────────────────┐     ┌──────────────────┐
   │  form_instances  │────►│  form_responses  │
   │  reviewer_id     │     │  question_id     │
   │  reviewee_id     │     │  rating_value    │
   │  status          │     │  comment_text    │
   └────────┬─────────┘     └──────────────────┘
            │
            ▼
   ┌──────────────────┐     ┌──────────────────┐
   │calculated_scores │     │rating_adjustments│
   │  employee_id     │     │  form_instance_id│
   │  score_type      │     │  adjustment_type │
   │  score NUMERIC   │     │  original_rating │
   └──────────────────┘     │  adjusted_rating │
                            │  reason          │
                            └──────────────────┘

   ┌─────────────────────┐     ┌──────────────────┐
   │notification_templates│───►│ notification_log │
   │  code, subject       │    │  recipient_id    │
   │  body_template       │    │  status          │
   └─────────────────────┘    └──────────────────┘

   ┌──────────────────┐     ┌──────────────────┐
   │  auth_audit_log  │     │    audit_log     │
   │  auth events     │     │  all state changes│
   └──────────────────┘     └──────────────────┘
```

---

## 3. Tables by Module

### 3.1 Auth Module (3 tables)

#### Table 1: `otp_codes`

Stores hashed OTP codes for email-based authentication.

```sql
CREATE TABLE otp_codes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    email           TEXT NOT NULL,
    otp_hash        TEXT NOT NULL,                          -- bcrypt hash of 6-digit OTP
    expires_at      TIMESTAMPTZ NOT NULL,                   -- created_at + 5 minutes
    attempts        INTEGER NOT NULL DEFAULT 0,             -- increment on each verify attempt
    max_attempts    INTEGER NOT NULL DEFAULT 3,
    is_used         BOOLEAN NOT NULL DEFAULT FALSE,         -- marked TRUE on successful verify
    is_superseded   BOOLEAN NOT NULL DEFAULT FALSE,         -- TRUE when newer OTP issued for same email
    ip_address      TEXT,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
    -- No updated_at/created_by/updated_by/version: system-managed, append-mostly
);

-- Active OTP lookup: find valid OTP for verification
CREATE INDEX idx_otp_codes_email_active
    ON otp_codes (email, created_at DESC)
    WHERE is_used = FALSE AND is_superseded = FALSE;

-- Cleanup: find expired OTPs for batch deletion
CREATE INDEX idx_otp_codes_expires_at
    ON otp_codes (expires_at)
    WHERE is_used = FALSE;

-- Rate limiting: count recent OTPs per email
CREATE INDEX idx_otp_codes_employee_created
    ON otp_codes (employee_id, created_at DESC);
```

#### Table 2: `refresh_tokens`

JWT refresh tokens with family-based rotation and theft detection.

```sql
CREATE TABLE refresh_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    token_hash      TEXT NOT NULL,                          -- SHA-256 hash of refresh token
    family_id       UUID NOT NULL,                          -- token family for theft detection
    expires_at      TIMESTAMPTZ NOT NULL,                   -- created_at + 7 days
    is_revoked      BOOLEAN NOT NULL DEFAULT FALSE,
    revoked_at      TIMESTAMPTZ,
    ip_address      TEXT,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Token lookup by hash (verify endpoint)
CREATE UNIQUE INDEX idx_refresh_tokens_token_hash
    ON refresh_tokens (token_hash);

-- Family-based theft detection: find all tokens in a family
CREATE INDEX idx_refresh_tokens_family
    ON refresh_tokens (family_id)
    WHERE is_revoked = FALSE;

-- Cleanup: find expired tokens
CREATE INDEX idx_refresh_tokens_employee
    ON refresh_tokens (employee_id, created_at DESC);
```

#### Table 3: `auth_audit_log`

Immutable log of all authentication events.

```sql
CREATE TABLE auth_audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID REFERENCES employees(id),          -- NULL for failed login attempts with unknown email
    event_type      TEXT NOT NULL CHECK (event_type IN (
                        'otp_requested', 'otp_verified', 'otp_failed',
                        'login_success', 'login_failed',
                        'token_refreshed', 'token_refresh_failed',
                        'logout', 'session_expired',
                        'family_revoked'                    -- theft detection triggered
                    )),
    ip_address      TEXT,
    user_agent      TEXT,
    metadata        JSONB DEFAULT '{}',                     -- event-specific data (e.g., failure reason)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
    -- Immutable: no updated_at/version
);

-- Query auth events by employee (security review)
CREATE INDEX idx_auth_audit_log_employee
    ON auth_audit_log (employee_id, created_at DESC);

-- Query by event type (anomaly detection)
CREATE INDEX idx_auth_audit_log_event_type
    ON auth_audit_log (event_type, created_at DESC);

-- Rate limiting: recent events per IP
CREATE INDEX idx_auth_audit_log_ip
    ON auth_audit_log (ip_address, created_at DESC);
```

---

### 3.2 User Management Module (7 tables)

#### Table 4: `departments`

Supports unlimited nesting via `parent_id` self-reference. Uses **materialized path** (`path`) for fast descendant queries without recursive CTEs on every dashboard load.

```sql
CREATE TABLE departments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id       UUID REFERENCES departments(id) ON DELETE RESTRICT,  -- NULL = top-level department
    name            TEXT NOT NULL,
    code            TEXT NOT NULL,                          -- short code (e.g., "ENG", "ENG-BE", "ENG-BE-API")
    level           INTEGER NOT NULL DEFAULT 0,             -- 0 = root, 1 = sub-dept, 2 = team, etc.
    path            TEXT NOT NULL DEFAULT '',               -- materialized path: "Engineering/Backend/API Team"
    path_codes      TEXT NOT NULL DEFAULT '',               -- code-based path: "ENG/ENG-BE/ENG-BE-API" (for CSV import resolution)
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    sort_order      INTEGER NOT NULL DEFAULT 0,             -- display order among siblings
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID REFERENCES employees(id),          -- NULL for seed data
    updated_by      UUID REFERENCES employees(id),

    CONSTRAINT uq_departments_code UNIQUE (code),
    CONSTRAINT uq_departments_path UNIQUE (path),           -- full path must be unique (allows same name at different levels)
    CONSTRAINT chk_departments_level CHECK (
        (parent_id IS NULL AND level = 0) OR
        (parent_id IS NOT NULL AND level > 0)
    )
);

CREATE TRIGGER trg_departments_updated_at
    BEFORE UPDATE ON departments
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Find children of a department (immediate sub-departments)
CREATE INDEX idx_departments_parent
    ON departments (parent_id)
    WHERE is_active = TRUE;

-- Find all descendants by path prefix (e.g., WHERE path LIKE 'Engineering/Backend/%')
-- This avoids recursive CTE for dashboard rollup queries
CREATE INDEX idx_departments_path
    ON departments USING btree (path text_pattern_ops)
    WHERE is_active = TRUE;

-- Tree display: order siblings within a parent
CREATE INDEX idx_departments_sibling_order
    ON departments (parent_id, sort_order);
```

> **Path maintenance:** When a department is renamed or moved, the application layer must update `path` and `path_codes` for the department AND all its descendants in a single transaction. This is rare (admin-only, infrequent) and affects few rows, so the denormalization cost is justified by the query performance gain on every dashboard load.

> **Name uniqueness:** The old `UNIQUE (name)` is replaced by `UNIQUE (path)`. This allows "Design" under "Engineering" and "Design" under "Marketing" — they have different paths: `Engineering/Design` vs `Marketing/Design`.

**Example data:**

| id | parent_id | name | code | level | path | path_codes |
|---|---|---|---|---|---|---|
| uuid-1 | NULL | Engineering | ENG | 0 | Engineering | ENG |
| uuid-2 | uuid-1 | Backend | ENG-BE | 1 | Engineering/Backend | ENG/ENG-BE |
| uuid-3 | uuid-1 | Frontend | ENG-FE | 1 | Engineering/Frontend | ENG/ENG-FE |
| uuid-4 | uuid-2 | API Team | ENG-BE-API | 2 | Engineering/Backend/API Team | ENG/ENG-BE/ENG-BE-API |
| uuid-5 | NULL | Product | PROD | 0 | Product | PROD |
| uuid-6 | uuid-5 | Design | PROD-DES | 1 | Product/Design | PROD/PROD-DES |

**Common query patterns:**

```sql
-- Get all descendants of "Engineering" (for dashboard rollup)
SELECT * FROM departments WHERE path LIKE 'Engineering/%' OR path = 'Engineering';

-- Get all employees in Engineering and ALL sub-departments
SELECT e.* FROM employees e
JOIN departments d ON e.department_id = d.id
WHERE d.path LIKE 'Engineering/%' OR d.path = 'Engineering';

-- Get immediate children only (for tree UI)
SELECT * FROM departments WHERE parent_id = $1 ORDER BY sort_order;

-- Get ancestors (breadcrumb): split path by '/' and lookup
-- Or use recursive CTE (rare, only for breadcrumb display):
WITH RECURSIVE ancestors AS (
    SELECT * FROM departments WHERE id = $1
    UNION ALL
    SELECT d.* FROM departments d JOIN ancestors a ON d.id = a.parent_id
)
SELECT * FROM ancestors ORDER BY level;
```

#### Table 5: `locations`

```sql
CREATE TABLE locations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    code            TEXT NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID REFERENCES employees(id),
    updated_by      UUID REFERENCES employees(id),

    CONSTRAINT uq_locations_name UNIQUE (name),
    CONSTRAINT uq_locations_code UNIQUE (code)
);

CREATE TRIGGER trg_locations_updated_at
    BEFORE UPDATE ON locations
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

#### Table 6: `designations`

```sql
CREATE TABLE designations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    code            TEXT NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID REFERENCES employees(id),
    updated_by      UUID REFERENCES employees(id),

    CONSTRAINT uq_designations_name UNIQUE (name),
    CONSTRAINT uq_designations_code UNIQUE (code)
);

CREATE TRIGGER trg_designations_updated_at
    BEFORE UPDATE ON designations
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

#### Table 7: `groups`

Cycle-level classification (IC, TM, HOD, CXO). Determines question templates and dashboard views. **Not the same as RBAC roles.**

```sql
CREATE TABLE groups (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,                          -- "Individual Contributor", "Team Manager", etc.
    code            TEXT NOT NULL,                          -- "IC", "TM", "HOD", "CXO"
    description     TEXT NOT NULL DEFAULT '',
    is_system       BOOLEAN NOT NULL DEFAULT FALSE,         -- TRUE for IC/TM/HOD/CXO (immutable)
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_groups_name UNIQUE (name),
    CONSTRAINT uq_groups_code UNIQUE (code)
);

CREATE TRIGGER trg_groups_updated_at
    BEFORE UPDATE ON groups
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

#### Table 8: `reviewer_types`

Master lookup for reviewer relationship types. Referenced by cycle mappings, form instances, and score calculations. **Eliminates free-text reviewer_type across 4+ tables.**

```sql
CREATE TABLE reviewer_types (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,                          -- "Self", "Reporting Manager", "Peers", "Subordinates"
    code            TEXT NOT NULL,                          -- "self", "reporting_manager", "peers", "subordinates"
    description     TEXT NOT NULL DEFAULT '',
    category        TEXT NOT NULL CHECK (category IN ('always_included', 'nominated', 'custom')),
    is_system       BOOLEAN NOT NULL DEFAULT FALSE,         -- TRUE for self, reporting_manager (immutable)
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID REFERENCES employees(id),
    updated_by      UUID REFERENCES employees(id),

    CONSTRAINT uq_reviewer_types_name UNIQUE (name),
    CONSTRAINT uq_reviewer_types_code UNIQUE (code)
);

CREATE TRIGGER trg_reviewer_types_updated_at
    BEFORE UPDATE ON reviewer_types
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

> **Why `code` as the FK target (not UUID)?** `reviewer_type` appears in JSONB configs (`cycles.reviewer_types_config`), score aggregation queries, and dashboard groupings. Using human-readable codes like `"peers"` keeps queries readable and JSONB configs understandable. The UNIQUE constraint on `code` allows it to serve as a FK target.

---

#### Table 9: `employees`

Core employee table. Central entity referenced by most other tables.

```sql
CREATE TABLE employees (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_code       TEXT NOT NULL,                      -- manual employee ID (e.g., "EMP001")
    full_name           TEXT NOT NULL,
    email               TEXT NOT NULL,                      -- login identifier, OTP sent here
    department_id       UUID NOT NULL REFERENCES departments(id) ON DELETE RESTRICT,
    location_id         UUID NOT NULL REFERENCES locations(id) ON DELETE RESTRICT,
    designation_id      UUID NOT NULL REFERENCES designations(id) ON DELETE RESTRICT,
    group_id            UUID NOT NULL REFERENCES groups(id) ON DELETE RESTRICT,
    reporting_manager_id UUID REFERENCES employees(id) ON DELETE RESTRICT,  -- NULL for top-level (CXO)
    date_of_joining     TIMESTAMPTZ NOT NULL,
    timezone            TEXT NOT NULL DEFAULT 'Asia/Kolkata',   -- IANA timezone (e.g., "Asia/Kolkata", "America/New_York")
    status              TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'inactive', 'archived')),
    deleted_at          TIMESTAMPTZ,                        -- set when archived (soft delete)
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID REFERENCES employees(id),      -- NULL for seed admin
    updated_by          UUID REFERENCES employees(id),
    version             INTEGER NOT NULL DEFAULT 1,         -- optimistic locking

    CONSTRAINT uq_employees_employee_code UNIQUE (employee_code),
    CONSTRAINT uq_employees_email UNIQUE (email)
);

CREATE TRIGGER trg_employees_updated_at
    BEFORE UPDATE ON employees
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- List active employees (most common query)
CREATE INDEX idx_employees_status
    ON employees (status)
    WHERE deleted_at IS NULL;

-- Filter by department
CREATE INDEX idx_employees_department
    ON employees (department_id)
    WHERE deleted_at IS NULL;

-- Filter by group
CREATE INDEX idx_employees_group
    ON employees (group_id)
    WHERE deleted_at IS NULL;

-- Org hierarchy: find direct reports
CREATE INDEX idx_employees_reporting_manager
    ON employees (reporting_manager_id)
    WHERE deleted_at IS NULL AND status = 'active';

-- Search by name (prefix search)
CREATE INDEX idx_employees_full_name
    ON employees (full_name text_pattern_ops)
    WHERE deleted_at IS NULL;

-- Cursor pagination: ordered by created_at, id
CREATE INDEX idx_employees_cursor
    ON employees (created_at, id)
    WHERE deleted_at IS NULL;
```

#### Table 10: `department_heads`

Many-to-many: one HOD can head multiple departments (at any level in the hierarchy).

**Cascading visibility rule:** HOD of a department automatically sees data for ALL descendant sub-departments. This is enforced in the application layer using the department's `path` for descendant queries — NOT by creating extra rows in this table.

```sql
CREATE TABLE department_heads (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    department_id   UUID NOT NULL REFERENCES departments(id) ON DELETE CASCADE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID REFERENCES employees(id),

    CONSTRAINT uq_department_heads_employee_dept UNIQUE (employee_id, department_id)
);

-- Find all departments for an HOD
CREATE INDEX idx_department_heads_employee
    ON department_heads (employee_id);

-- Find HOD(s) for a department
CREATE INDEX idx_department_heads_department
    ON department_heads (department_id);
```

> **Cascading visibility example:**
> - Priya is HOD of "Engineering" (`department_heads` row: Priya → Engineering)
> - Rahul is HOD of "Backend" (`department_heads` row: Rahul → Backend)
> - Dashboard query for Priya: `SELECT ... FROM departments WHERE path LIKE 'Engineering/%' OR path = 'Engineering'` → sees Engineering + Backend + Frontend + QA + all teams
> - Dashboard query for Rahul: `SELECT ... FROM departments WHERE path LIKE 'Engineering/Backend/%' OR path = 'Engineering/Backend'` → sees Backend + API Team + Data Team only
> - **No extra rows needed** in `department_heads` — the `path` column on `departments` does the work

---

### 3.3 RBAC Module (4 tables)

#### Table 11: `permissions`

30 granular permissions in `module.action` format.

```sql
CREATE TABLE permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    module          TEXT NOT NULL,                          -- "employees", "cycles", "feedback", etc.
    action          TEXT NOT NULL,                          -- "create", "read", "update", "launch", etc.
    description     TEXT NOT NULL DEFAULT '',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_permissions_module_action UNIQUE (module, action)
);
```

#### Table 12: `roles`

System roles (HR_ADMIN, EMPLOYEE) + custom admin-created roles.

```sql
CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    description     TEXT NOT NULL DEFAULT '',
    is_system       BOOLEAN NOT NULL DEFAULT FALSE,         -- TRUE for HR_ADMIN, EMPLOYEE (immutable)
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID REFERENCES employees(id),          -- NULL for system roles
    updated_by      UUID REFERENCES employees(id),
    version         INTEGER NOT NULL DEFAULT 1,

    CONSTRAINT uq_roles_name UNIQUE (name)
);

CREATE TRIGGER trg_roles_updated_at
    BEFORE UPDATE ON roles
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

#### Table 13: `role_permissions`

Many-to-many: which permissions are assigned to which role.

```sql
CREATE TABLE role_permissions (
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id   UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID REFERENCES employees(id),

    PRIMARY KEY (role_id, permission_id)
);

-- Find all roles that have a specific permission
CREATE INDEX idx_role_permissions_permission
    ON role_permissions (permission_id);
```

#### Table 14: `employee_roles`

Many-to-many: which roles are assigned to which employee. Every employee must have at least the EMPLOYEE role (enforced in application layer).

```sql
CREATE TABLE employee_roles (
    employee_id     UUID NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE RESTRICT,
    assigned_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    assigned_by     UUID REFERENCES employees(id),

    PRIMARY KEY (employee_id, role_id)
);

-- Find all employees with a specific role
CREATE INDEX idx_employee_roles_role
    ON employee_roles (role_id);
```

---

### 3.4 Master Modules (8 tables)

#### Table 15: `competencies`

Competency categories used in question templates and score aggregation.

```sql
CREATE TABLE competencies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    code            TEXT NOT NULL,                          -- e.g., "COMM", "LEAD", "TEAM"
    description     TEXT NOT NULL DEFAULT '',
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID REFERENCES employees(id),
    updated_by      UUID REFERENCES employees(id),
    version         INTEGER NOT NULL DEFAULT 1,

    CONSTRAINT uq_competencies_code UNIQUE (code)
);

CREATE TRIGGER trg_competencies_updated_at
    BEFORE UPDATE ON competencies
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE UNIQUE INDEX idx_competencies_name_active
    ON competencies (name)
    WHERE deleted_at IS NULL;
```

#### Table 16: `rating_scales`

Rating scale definitions. Default is a 4-point impact scale.

```sql
CREATE TABLE rating_scales (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    description     TEXT NOT NULL DEFAULT '',
    is_default      BOOLEAN NOT NULL DEFAULT FALSE,         -- only one can be default
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID REFERENCES employees(id),
    updated_by      UUID REFERENCES employees(id),
    version         INTEGER NOT NULL DEFAULT 1
);

CREATE TRIGGER trg_rating_scales_updated_at
    BEFORE UPDATE ON rating_scales
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Enforce single default scale
CREATE UNIQUE INDEX idx_rating_scales_default
    ON rating_scales (is_default)
    WHERE is_default = TRUE AND deleted_at IS NULL;

CREATE UNIQUE INDEX idx_rating_scales_name_active
    ON rating_scales (name)
    WHERE deleted_at IS NULL;
```

#### Table 17: `rating_scale_options`

Individual rating options within a scale (value, label, color).

```sql
CREATE TABLE rating_scale_options (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    rating_scale_id UUID NOT NULL REFERENCES rating_scales(id) ON DELETE CASCADE,
    numeric_value   INTEGER NOT NULL,                       -- e.g., 1, 2, 3, 4
    label           TEXT NOT NULL,                          -- e.g., "Outstanding Impact"
    description     TEXT NOT NULL DEFAULT '',
    color_hex       TEXT NOT NULL DEFAULT '#6B7280',        -- e.g., "#22C55E"
    sort_order      INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_rating_scale_options_value
        UNIQUE (rating_scale_id, numeric_value),
    CONSTRAINT uq_rating_scale_options_order
        UNIQUE (rating_scale_id, sort_order),
    CONSTRAINT chk_rating_scale_options_value
        CHECK (numeric_value >= 1 AND numeric_value <= 10)
);

CREATE TRIGGER trg_rating_scale_options_updated_at
    BEFORE UPDATE ON rating_scale_options
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

#### Table 18: `question_templates`

Reusable question template packages. Each contains per-group question sets.

```sql
CREATE TABLE question_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    description     TEXT NOT NULL DEFAULT '',
    rating_scale_id UUID NOT NULL REFERENCES rating_scales(id) ON DELETE RESTRICT,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID REFERENCES employees(id),
    updated_by      UUID REFERENCES employees(id),
    version         INTEGER NOT NULL DEFAULT 1
);

CREATE TRIGGER trg_question_templates_updated_at
    BEFORE UPDATE ON question_templates
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE UNIQUE INDEX idx_question_templates_name_active
    ON question_templates (name)
    WHERE deleted_at IS NULL;
```

#### Table 19: `question_template_sets`

Per-group question sets within a template (IC set, TM set, HOD set).

```sql
CREATE TABLE question_template_sets (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    question_template_id    UUID NOT NULL REFERENCES question_templates(id) ON DELETE CASCADE,
    group_id                UUID NOT NULL REFERENCES groups(id) ON DELETE RESTRICT,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_question_template_sets_template_group
        UNIQUE (question_template_id, group_id)
);

CREATE TRIGGER trg_question_template_sets_updated_at
    BEFORE UPDATE ON question_template_sets
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

#### Table 20: `questions`

Individual questions within a template set, each mapped to a competency.

```sql
CREATE TABLE questions (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    question_template_set_id    UUID NOT NULL REFERENCES question_template_sets(id) ON DELETE CASCADE,
    competency_id               UUID NOT NULL REFERENCES competencies(id) ON DELETE RESTRICT,
    question_text               TEXT NOT NULL,
    sort_order                  INTEGER NOT NULL,
    is_required                 BOOLEAN NOT NULL DEFAULT TRUE,
    comment_enabled             BOOLEAN NOT NULL DEFAULT TRUE,
    is_active                   BOOLEAN NOT NULL DEFAULT TRUE,
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_questions_set_order
        UNIQUE (question_template_set_id, sort_order)
);

CREATE TRIGGER trg_questions_updated_at
    BEFORE UPDATE ON questions
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Find questions by competency (score rollup queries)
CREATE INDEX idx_questions_competency
    ON questions (competency_id)
    WHERE is_active = TRUE;
```

#### Table 21: `mapping_templates`

Reusable reviewer mapping templates. Can be imported into cycles.

```sql
CREATE TABLE mapping_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    description     TEXT NOT NULL DEFAULT '',
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    deleted_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID REFERENCES employees(id),
    updated_by      UUID REFERENCES employees(id),
    version         INTEGER NOT NULL DEFAULT 1
);

CREATE TRIGGER trg_mapping_templates_updated_at
    BEFORE UPDATE ON mapping_templates
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE UNIQUE INDEX idx_mapping_templates_name_active
    ON mapping_templates (name)
    WHERE deleted_at IS NULL;
```

#### Table 22: `mapping_template_entries`

Individual reviewer assignments within a mapping template.

```sql
CREATE TABLE mapping_template_entries (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    mapping_template_id     UUID NOT NULL REFERENCES mapping_templates(id) ON DELETE CASCADE,
    employee_id             UUID NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    reviewer_id             UUID NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    reviewer_type           TEXT NOT NULL REFERENCES reviewer_types(code),  -- FK to master lookup
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_mapping_entries_unique_assignment
        UNIQUE (mapping_template_id, employee_id, reviewer_id, reviewer_type)
);

-- Find all reviewers for an employee in a template
CREATE INDEX idx_mapping_entries_employee
    ON mapping_template_entries (mapping_template_id, employee_id);

-- Find all employees a reviewer is assigned to
CREATE INDEX idx_mapping_entries_reviewer
    ON mapping_template_entries (mapping_template_id, reviewer_id);
```

---

### 3.5 Cycle Management Module (6 tables)

#### Table 23: `cycles`

Core cycle entity with 6-state machine.

```sql
CREATE TABLE cycles (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                    TEXT NOT NULL,
    description             TEXT NOT NULL DEFAULT '',
    state                   TEXT NOT NULL DEFAULT 'draft' CHECK (state IN (
                                'draft', 'launched', 'form_active',
                                'form_closed', 'hr_review', 'published'
                            )),
    review_type             TEXT NOT NULL DEFAULT 'same_time_for_all',  -- fixed in Phase 1
    frequency               TEXT NOT NULL DEFAULT 'one_time',           -- fixed in Phase 1
    reviewer_types_config   JSONB NOT NULL DEFAULT '[]',
    -- Structure:
    -- [
    --   {
    --     "type": "self",
    --     "category": "always_included",
    --     "is_selected": true
    --   },
    --   {
    --     "type": "peers",
    --     "category": "nominated",
    --     "is_selected": true,
    --     "nomination": {
    --       "who_nominates": "admin",
    --       "limits": {
    --         "IC": {"min": 2, "max": 4},
    --         "TM": {"min": 1, "max": 3},
    --         "HOD": {"min": 1, "max": 2}
    --       }
    --     }
    --   }
    -- ]
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by              UUID NOT NULL REFERENCES employees(id) ON DELETE RESTRICT,
    updated_by              UUID REFERENCES employees(id),
    version                 INTEGER NOT NULL DEFAULT 1
);

CREATE TRIGGER trg_cycles_updated_at
    BEFORE UPDATE ON cycles
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- List cycles by state (cycle list page)
CREATE INDEX idx_cycles_state
    ON cycles (state, created_at DESC);

-- Unique cycle name
CREATE UNIQUE INDEX idx_cycles_name
    ON cycles (name);

-- Cursor pagination
CREATE INDEX idx_cycles_cursor
    ON cycles (created_at, id);
```

#### Table 24: `cycle_timelines`

Timeline configuration for a cycle (1:1 with cycles).

```sql
CREATE TABLE cycle_timelines (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle_id                UUID NOT NULL REFERENCES cycles(id) ON DELETE CASCADE,
    launch_date             TIMESTAMPTZ,                    -- NULL until configured in wizard step 4
    form_submission_days    INTEGER NOT NULL DEFAULT 14,     -- Stage 1 duration
    publish_review_days     INTEGER NOT NULL DEFAULT 2,      -- Stage 2 duration
    exclude_weekends        BOOLEAN NOT NULL DEFAULT FALSE,
    auto_advance            BOOLEAN NOT NULL DEFAULT FALSE,  -- auto-close forms on deadline
    reminder_enabled        BOOLEAN NOT NULL DEFAULT TRUE,
    reminder_days           JSONB NOT NULL DEFAULT '[7, 3, 1]',  -- days before deadline
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_cycle_timelines_cycle UNIQUE (cycle_id),
    CONSTRAINT chk_cycle_timelines_form_days CHECK (form_submission_days >= 1),
    CONSTRAINT chk_cycle_timelines_publish_days CHECK (publish_review_days >= 1)
);

CREATE TRIGGER trg_cycle_timelines_updated_at
    BEFORE UPDATE ON cycle_timelines
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

#### Table 25: `cycle_participants`

Employees assigned to a cycle with their cycle-specific group (may differ from permanent group).

```sql
CREATE TABLE cycle_participants (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle_id            UUID NOT NULL REFERENCES cycles(id) ON DELETE CASCADE,
    employee_id         UUID NOT NULL REFERENCES employees(id) ON DELETE RESTRICT,
    assigned_group_id   UUID NOT NULL REFERENCES groups(id) ON DELETE RESTRICT,  -- cycle-specific group
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by          UUID REFERENCES employees(id),

    CONSTRAINT uq_cycle_participants_cycle_employee
        UNIQUE (cycle_id, employee_id)
);

-- Find all participants for a cycle
CREATE INDEX idx_cycle_participants_cycle
    ON cycle_participants (cycle_id);

-- Find all cycles an employee is part of
CREATE INDEX idx_cycle_participants_employee
    ON cycle_participants (employee_id);

-- Filter participants by group within a cycle
CREATE INDEX idx_cycle_participants_group
    ON cycle_participants (cycle_id, assigned_group_id);
```

#### Table 26: `cycle_question_sets`

Which question template is used for each group in a cycle.

```sql
CREATE TABLE cycle_question_sets (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle_id                UUID NOT NULL REFERENCES cycles(id) ON DELETE CASCADE,
    group_id                UUID NOT NULL REFERENCES groups(id) ON DELETE RESTRICT,
    question_template_id    UUID NOT NULL REFERENCES question_templates(id) ON DELETE RESTRICT,
    rating_scale_id         UUID REFERENCES rating_scales(id) ON DELETE RESTRICT,  -- override, NULL = use template default
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_cycle_question_sets_cycle_group
        UNIQUE (cycle_id, group_id)
);

CREATE TRIGGER trg_cycle_question_sets_updated_at
    BEFORE UPDATE ON cycle_question_sets
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

#### Table 27: `cycle_reviewer_mappings`

Actual reviewer-reviewee assignments for a cycle. Created in wizard step 6 or imported from mapping template.

```sql
CREATE TABLE cycle_reviewer_mappings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle_id        UUID NOT NULL REFERENCES cycles(id) ON DELETE CASCADE,
    reviewee_id     UUID NOT NULL REFERENCES employees(id) ON DELETE RESTRICT,
    reviewer_id     UUID NOT NULL REFERENCES employees(id) ON DELETE RESTRICT,
    reviewer_type   TEXT NOT NULL REFERENCES reviewer_types(code),  -- FK to master lookup
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID REFERENCES employees(id),

    CONSTRAINT uq_cycle_reviewer_mappings_unique
        UNIQUE (cycle_id, reviewee_id, reviewer_id, reviewer_type)
);

-- Find all reviewers for a reviewee in a cycle
CREATE INDEX idx_cycle_reviewer_mappings_reviewee
    ON cycle_reviewer_mappings (cycle_id, reviewee_id);

-- Find all reviewees for a reviewer in a cycle (pending work list)
CREATE INDEX idx_cycle_reviewer_mappings_reviewer
    ON cycle_reviewer_mappings (cycle_id, reviewer_id);

-- Count by reviewer type (progress dashboard)
CREATE INDEX idx_cycle_reviewer_mappings_type
    ON cycle_reviewer_mappings (cycle_id, reviewer_type);
```

#### Table 28: `cycle_visibility_config`

Per-role visibility settings for a cycle (1:1 with cycles). Stored as JSONB for flexibility.

```sql
CREATE TABLE cycle_visibility_config (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle_id        UUID NOT NULL REFERENCES cycles(id) ON DELETE CASCADE,
    config          JSONB NOT NULL DEFAULT '{}',
    -- Structure:
    -- {
    --   "progress_visibility": {
    --     "tm_can_see_team_status": false,
    --     "hod_can_see_dept_status": false
    --   },
    --   "while_filling": {
    --     "reporting_manager": {
    --       "can_view": true,
    --       "can_view_types": ["self", "peers"],
    --       "share_anonymously": true
    --     }
    --   },
    --   "after_filling": { ... },
    --   "after_publishing": { ... }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_cycle_visibility_config_cycle UNIQUE (cycle_id)
);

CREATE TRIGGER trg_cycle_visibility_config_updated_at
    BEFORE UPDATE ON cycle_visibility_config
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

---

### 3.6 Feedback & Scoring Module (3 tables)

#### Table 29: `form_instances`

One form per reviewer-reviewee pair per cycle. Generated on cycle launch.

```sql
CREATE TABLE form_instances (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle_id                    UUID NOT NULL REFERENCES cycles(id) ON DELETE RESTRICT,
    reviewer_id                 UUID NOT NULL REFERENCES employees(id) ON DELETE RESTRICT,
    reviewee_id                 UUID NOT NULL REFERENCES employees(id) ON DELETE RESTRICT,
    form_type                   TEXT NOT NULL CHECK (form_type IN ('self', 'colleague')),
    reviewer_type               TEXT NOT NULL REFERENCES reviewer_types(code),  -- FK to master lookup
    status                      TEXT NOT NULL DEFAULT 'not_started' CHECK (status IN (
                                    'not_started', 'in_progress', 'submitted', 'missed'
                                )),
    submitted_at                TIMESTAMPTZ,                -- set on submit
    filled_on_behalf            BOOLEAN NOT NULL DEFAULT FALSE,
    filled_on_behalf_by         UUID REFERENCES employees(id),
    filled_on_behalf_reason     TEXT,
    original_form_instance_id   UUID REFERENCES form_instances(id),  -- non-NULL if reopened form
    reopen_reason               TEXT,
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT now(),
    version                     INTEGER NOT NULL DEFAULT 1,

    CONSTRAINT uq_form_instances_cycle_reviewer_reviewee
        UNIQUE (cycle_id, reviewer_id, reviewee_id, reviewer_type),
    CONSTRAINT chk_form_instances_self
        CHECK (form_type != 'self' OR reviewer_id = reviewee_id),
    CONSTRAINT chk_form_instances_colleague
        CHECK (form_type != 'colleague' OR reviewer_id != reviewee_id)
);

CREATE TRIGGER trg_form_instances_updated_at
    BEFORE UPDATE ON form_instances
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Pending work: find all forms for a reviewer
CREATE INDEX idx_form_instances_reviewer
    ON form_instances (reviewer_id, status)
    WHERE status IN ('not_started', 'in_progress');

-- Score calculation: find all submitted forms for a reviewee
CREATE INDEX idx_form_instances_reviewee
    ON form_instances (cycle_id, reviewee_id, status)
    WHERE status = 'submitted';

-- Admin progress dashboard: count by cycle and status
CREATE INDEX idx_form_instances_cycle_status
    ON form_instances (cycle_id, status);

-- Admin progress: forms per reviewee
CREATE INDEX idx_form_instances_cycle_reviewee
    ON form_instances (cycle_id, reviewee_id);
```

#### Table 30: `form_responses`

Individual question responses within a form instance. Draft responses updated in place; finalized on submit.

```sql
CREATE TABLE form_responses (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    form_instance_id    UUID NOT NULL REFERENCES form_instances(id) ON DELETE CASCADE,
    question_id         UUID NOT NULL REFERENCES questions(id) ON DELETE RESTRICT,
    rating_value        INTEGER,                            -- NULL until answered; references rating_scale_options.numeric_value
    comment_text        TEXT,                               -- optional reviewer comment
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_form_responses_form_question
        UNIQUE (form_instance_id, question_id),
    CONSTRAINT chk_form_responses_rating
        CHECK (rating_value IS NULL OR (rating_value >= 1 AND rating_value <= 10))
);

CREATE TRIGGER trg_form_responses_updated_at
    BEFORE UPDATE ON form_responses
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

#### Table 31: `calculated_scores`

Pre-computed scores for dashboard queries. Recalculated on form submission and HR review adjustments.

```sql
CREATE TABLE calculated_scores (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle_id        UUID NOT NULL REFERENCES cycles(id) ON DELETE RESTRICT,
    employee_id     UUID NOT NULL REFERENCES employees(id) ON DELETE RESTRICT,
    score_type      TEXT NOT NULL CHECK (score_type IN (
                        'overall',                          -- final weighted average
                        'competency',                       -- per-competency average
                        'reviewer_type',                    -- per-reviewer-type average
                        'competency_reviewer_type'          -- competency × reviewer_type
                    )),
    competency_id   UUID REFERENCES competencies(id),       -- populated for competency, competency_reviewer_type
    reviewer_type   TEXT REFERENCES reviewer_types(code),    -- populated for reviewer_type, competency_reviewer_type
    score           NUMERIC(5,2) NOT NULL,
    score_label     TEXT,                                   -- mapped label (e.g., "Outstanding Impact")
    response_count  INTEGER NOT NULL DEFAULT 0,             -- number of responses contributing
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TRIGGER trg_calculated_scores_updated_at
    BEFORE UPDATE ON calculated_scores
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Dashboard: get all scores for an employee in a cycle
CREATE INDEX idx_calculated_scores_employee
    ON calculated_scores (cycle_id, employee_id, score_type);

-- Dashboard: get scores by type across employees (org-level)
CREATE INDEX idx_calculated_scores_cycle_type
    ON calculated_scores (cycle_id, score_type);

-- Unique constraint: one score per dimension
CREATE UNIQUE INDEX idx_calculated_scores_unique
    ON calculated_scores (cycle_id, employee_id, score_type, COALESCE(competency_id, '00000000-0000-0000-0000-000000000000'::uuid), COALESCE(reviewer_type, ''));
```

---

### 3.7 HR Review Module (1 table)

#### Table 32: `rating_adjustments`

Admin rating adjustments during HR_REVIEW phase. Original ratings are never modified — adjustments are stored separately.

```sql
CREATE TABLE rating_adjustments (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cycle_id            UUID NOT NULL REFERENCES cycles(id) ON DELETE RESTRICT,
    form_instance_id    UUID NOT NULL REFERENCES form_instances(id) ON DELETE RESTRICT,
    question_id         UUID REFERENCES questions(id) ON DELETE RESTRICT,  -- NULL = entire form adjustment
    adjustment_type     TEXT NOT NULL CHECK (adjustment_type IN ('exclude', 'override', 'dnc')),
    original_rating     NUMERIC(5,2),                       -- preserved original value
    adjusted_rating     NUMERIC(5,2),                       -- new value (NULL for exclude/dnc)
    reason              TEXT NOT NULL,                       -- mandatory justification
    adjusted_by         UUID NOT NULL REFERENCES employees(id) ON DELETE RESTRICT,
    adjusted_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    is_reverted         BOOLEAN NOT NULL DEFAULT FALSE,
    reverted_by         UUID REFERENCES employees(id),
    reverted_at         TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
    -- Immutable after creation (revert creates is_reverted=true, doesn't delete)
);

-- Find all adjustments for a cycle (HR Review dashboard)
CREATE INDEX idx_rating_adjustments_cycle
    ON rating_adjustments (cycle_id)
    WHERE is_reverted = FALSE;

-- Find adjustments for a specific form
CREATE INDEX idx_rating_adjustments_form
    ON rating_adjustments (form_instance_id)
    WHERE is_reverted = FALSE;
```

---

### 3.8 Notifications Module (2 tables)

#### Table 33: `notification_templates`

Reusable email/notification templates.

```sql
CREATE TABLE notification_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            TEXT NOT NULL,                          -- "CYCLE_START", "SURVEY_REMINDER", "OTP", etc.
    name            TEXT NOT NULL,
    subject_template TEXT NOT NULL,                         -- Go template: "360 Feedback Cycle \"{{.CycleName}}\" has started"
    body_template   TEXT NOT NULL,                          -- Go template with placeholders
    channel         TEXT NOT NULL DEFAULT 'email' CHECK (channel IN ('email', 'in_app')),
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),

    CONSTRAINT uq_notification_templates_code_channel UNIQUE (code, channel)
);

CREATE TRIGGER trg_notification_templates_updated_at
    BEFORE UPDATE ON notification_templates
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

#### Table 34: `notification_log`

Record of all sent notifications.

```sql
CREATE TABLE notification_log (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    notification_template_id UUID REFERENCES notification_templates(id) ON DELETE SET NULL,
    recipient_id            UUID NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    cycle_id                UUID REFERENCES cycles(id) ON DELETE SET NULL,
    channel                 TEXT NOT NULL CHECK (channel IN ('email', 'in_app')),
    subject                 TEXT NOT NULL,
    body                    TEXT NOT NULL,
    status                  TEXT NOT NULL DEFAULT 'pending' CHECK (status IN (
                                'pending', 'sent', 'failed'
                            )),
    sent_at                 TIMESTAMPTZ,
    error_message           TEXT,
    metadata                JSONB DEFAULT '{}',             -- additional context (e.g., retry count)
    created_at              TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT now()  -- tracks when status changed (pending → sent/failed)
);

CREATE TRIGGER trg_notification_log_updated_at
    BEFORE UPDATE ON notification_log
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Find notifications for a recipient (notification inbox)
CREATE INDEX idx_notification_log_recipient
    ON notification_log (recipient_id, created_at DESC);

-- Find pending notifications (send queue)
CREATE INDEX idx_notification_log_pending
    ON notification_log (status, created_at)
    WHERE status = 'pending';

-- Throttle check: recent notifications per recipient
CREATE INDEX idx_notification_log_throttle
    ON notification_log (recipient_id, channel, created_at DESC);
```

---

### 3.9 Audit Module (1 table)

#### Table 35: `audit_log`

System-wide audit trail for all state-changing operations. Immutable.

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor_id        UUID REFERENCES employees(id),          -- NULL for system actions
    action          TEXT NOT NULL,                          -- "employee.created", "cycle.launched", "rating.adjusted"
    entity_type     TEXT NOT NULL,                          -- "employee", "cycle", "form_instance", etc.
    entity_id       UUID NOT NULL,
    old_values      JSONB,                                 -- previous state (NULL for create)
    new_values      JSONB,                                 -- new state (NULL for delete)
    ip_address      TEXT,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Query audit trail for a specific entity
CREATE INDEX idx_audit_log_entity
    ON audit_log (entity_type, entity_id, created_at DESC);

-- Query audit trail by actor
CREATE INDEX idx_audit_log_actor
    ON audit_log (actor_id, created_at DESC);

-- Query by action type
CREATE INDEX idx_audit_log_action
    ON audit_log (action, created_at DESC);

-- Time-range queries (compliance)
CREATE INDEX idx_audit_log_created
    ON audit_log (created_at DESC);
```

---

### 3.10 System Configuration (1 table)

#### Table 36: `system_settings`

Key-value store for org-level configuration. Eliminates hardcoded constants (timezone, org name, default locale, feature flags). Admin-editable via settings UI.

```sql
CREATE TABLE system_settings (
    key             TEXT PRIMARY KEY,                       -- "org_timezone", "org_name", "default_locale", etc.
    value           JSONB NOT NULL,                        -- flexible: string, number, object, array
    description     TEXT NOT NULL DEFAULT '',
    is_editable     BOOLEAN NOT NULL DEFAULT TRUE,         -- FALSE for system-critical settings
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_by      UUID REFERENCES employees(id)
);

CREATE TRIGGER trg_system_settings_updated_at
    BEFORE UPDATE ON system_settings
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

> **Usage examples:**
> - `org_timezone`: `"Asia/Kolkata"` — used for deadline display, stage transitions, reminder scheduling
> - `org_name`: `"Motadata"` — used in email templates, PDF reports
> - `default_locale`: `"en-IN"` — date/number formatting
> - `max_import_rows`: `500` — configurable import limit (not hardcoded)
> - `otp_expiry_minutes`: `5` — OTP validity window
> - `otp_max_attempts`: `3` — max OTP verification attempts
> - `session_access_ttl_minutes`: `15` — JWT access token TTL
> - `session_refresh_ttl_days`: `7` — JWT refresh token TTL

---

## 4. Index Strategy Summary

| Table | Index | Type | Purpose |
|---|---|---|---|
| departments | `(parent_id) WHERE is_active` | Partial | Find children of a department |
| departments | `(path text_pattern_ops) WHERE is_active` | Partial | Descendant queries via path prefix |
| departments | `(parent_id, sort_order)` | Standard | Sibling ordering for tree display |
| otp_codes | `(email, created_at DESC) WHERE NOT used AND NOT superseded` | Partial | Active OTP lookup |
| refresh_tokens | `(token_hash)` | Unique | Token verification |
| refresh_tokens | `(family_id) WHERE NOT revoked` | Partial | Theft detection |
| employees | `(status) WHERE deleted_at IS NULL` | Partial | Active employee list |
| employees | `(department_id) WHERE deleted_at IS NULL` | Partial | Department filter |
| employees | `(reporting_manager_id) WHERE active` | Partial | Org hierarchy |
| employees | `(full_name text_pattern_ops) WHERE deleted_at IS NULL` | Partial | Name prefix search |
| employees | `(created_at, id) WHERE deleted_at IS NULL` | Partial | Cursor pagination |
| department_heads | `(employee_id)` | Standard | HOD's departments |
| department_heads | `(department_id)` | Standard | Department's HODs |
| competencies | `(name) WHERE deleted_at IS NULL` | Partial unique | Unique active names |
| rating_scales | `(is_default) WHERE is_default AND deleted_at IS NULL` | Partial unique | Single default |
| question_templates | `(name) WHERE deleted_at IS NULL` | Partial unique | Unique active names |
| questions | `(competency_id) WHERE is_active` | Partial | Competency rollup |
| cycles | `(state, created_at DESC)` | Standard | Cycle list by state |
| cycle_participants | `(cycle_id, assigned_group_id)` | Standard | Group filter |
| cycle_reviewer_mappings | `(cycle_id, reviewee_id)` | Standard | Reviewee's reviewers |
| cycle_reviewer_mappings | `(cycle_id, reviewer_id)` | Standard | Reviewer's reviewees |
| form_instances | `(reviewer_id, status) WHERE pending` | Partial | Pending work list |
| form_instances | `(cycle_id, reviewee_id, status) WHERE submitted` | Partial | Score calculation |
| form_instances | `(cycle_id, status)` | Standard | Progress dashboard |
| calculated_scores | `(cycle_id, employee_id, score_type)` | Standard | Employee dashboard |
| rating_adjustments | `(cycle_id) WHERE NOT reverted` | Partial | HR Review dashboard |
| notification_log | `(status, created_at) WHERE pending` | Partial | Send queue |
| audit_log | `(entity_type, entity_id, created_at DESC)` | Standard | Entity history |

---

## 5. Seed Data

### 5.1 System Groups

```sql
INSERT INTO groups (id, name, code, description, is_system, sort_order) VALUES
    (gen_random_uuid(), 'Individual Contributor', 'IC', 'Regular employees without direct reports', TRUE, 1),
    (gen_random_uuid(), 'Team Manager',           'TM', 'Manages a team of ICs',                  TRUE, 2),
    (gen_random_uuid(), 'Head of Department',     'HOD','Heads one or more departments',           TRUE, 3),
    (gen_random_uuid(), 'CXO',                    'CXO','C-suite / top leadership',                TRUE, 4);
```

### 5.2 System Reviewer Types

```sql
INSERT INTO reviewer_types (id, name, code, description, category, is_system, sort_order) VALUES
    (gen_random_uuid(), 'Self',               'self',               'Employee self-assessment',                    'always_included', TRUE, 1),
    (gen_random_uuid(), 'Reporting Manager',   'reporting_manager',  'Direct manager reviews the employee',         'always_included', TRUE, 2),
    (gen_random_uuid(), 'Peers',              'peers',              'Same-level colleagues',                       'nominated',       TRUE, 3),
    (gen_random_uuid(), 'Subordinates',        'subordinates',       'Direct reports of the person being reviewed', 'nominated',       TRUE, 4),
    (gen_random_uuid(), 'Cross-Functional',    'cross_functional',   'Peers from different departments',            'nominated',       FALSE, 5);
```

### 5.3 System Roles

```sql
INSERT INTO roles (id, name, description, is_system) VALUES
    (gen_random_uuid(), 'HR_ADMIN', 'Full administrative access to all modules', TRUE),
    (gen_random_uuid(), 'EMPLOYEE', 'Base role for all authenticated employees',  TRUE);
```

### 5.4 Permissions (35)

```sql
INSERT INTO permissions (id, module, action, description) VALUES
    -- employees (7)
    (gen_random_uuid(), 'employees', 'create',     'Create new employee'),
    (gen_random_uuid(), 'employees', 'read',       'View employee list and details'),
    (gen_random_uuid(), 'employees', 'update',     'Edit employee information'),
    (gen_random_uuid(), 'employees', 'deactivate', 'Deactivate an employee'),
    (gen_random_uuid(), 'employees', 'archive',    'Archive an employee'),
    (gen_random_uuid(), 'employees', 'import',     'Bulk import employees via CSV'),
    (gen_random_uuid(), 'employees', 'export',     'Export employee data to CSV'),

    -- cycles (6)
    (gen_random_uuid(), 'cycles', 'create',  'Create new review cycle'),
    (gen_random_uuid(), 'cycles', 'read',    'View cycle list and details'),
    (gen_random_uuid(), 'cycles', 'update',  'Edit cycle configuration'),
    (gen_random_uuid(), 'cycles', 'launch',  'Launch a cycle (DRAFT → LAUNCHED)'),
    (gen_random_uuid(), 'cycles', 'close',   'Close forms (FORM_ACTIVE → FORM_CLOSED)'),
    (gen_random_uuid(), 'cycles', 'publish', 'Publish results (HR_REVIEW → PUBLISHED)'),

    -- hr_review (2)
    (gen_random_uuid(), 'hr_review', 'view',   'View HR Review dashboard'),
    (gen_random_uuid(), 'hr_review', 'adjust', 'Make rating adjustments (exclude/override/DNC)'),

    -- feedback (3)
    (gen_random_uuid(), 'feedback', 'submit',          'Submit feedback forms'),
    (gen_random_uuid(), 'feedback', 'fill_on_behalf',  'Fill a form on behalf of a reviewer'),
    (gen_random_uuid(), 'feedback', 'reopen',          'Reopen a submitted form'),

    -- dashboard (4)
    (gen_random_uuid(), 'dashboard', 'view_own',        'View own feedback results'),
    (gen_random_uuid(), 'dashboard', 'view_team',       'View direct reports results'),
    (gen_random_uuid(), 'dashboard', 'view_department', 'View department-wide results (includes sub-departments)'),
    (gen_random_uuid(), 'dashboard', 'view_org',        'View organization-wide results'),

    -- reports (2)
    (gen_random_uuid(), 'reports', 'generate',   'Generate PDF/detailed reports'),
    (gen_random_uuid(), 'reports', 'export_csv', 'Export data to CSV'),

    -- masters (7) — cycle masters + admin-editable lookup data
    (gen_random_uuid(), 'masters', 'create',         'Create cycle master data (competencies, scales, templates)'),
    (gen_random_uuid(), 'masters', 'update',         'Edit cycle master data'),
    (gen_random_uuid(), 'masters', 'delete',         'Delete/deactivate cycle master data'),
    (gen_random_uuid(), 'masters', 'departments',    'CRUD department hierarchy (create sub-departments, edit, reorder, deactivate)'),
    (gen_random_uuid(), 'masters', 'locations',      'CRUD location master data'),
    (gen_random_uuid(), 'masters', 'designations',   'CRUD designation master data'),
    (gen_random_uuid(), 'masters', 'reviewer_types', 'CRUD reviewer type master data (add custom types)'),

    -- settings (3)
    (gen_random_uuid(), 'settings', 'roles',           'Manage roles'),
    (gen_random_uuid(), 'settings', 'permissions',     'Assign permissions to roles'),
    (gen_random_uuid(), 'settings', 'system_settings', 'Manage org-level configuration (timezone, OTP expiry, JWT TTLs)');
```

### 5.5 Default Role-Permission Assignments

```sql
-- HR_ADMIN gets all 30 permissions
INSERT INTO role_permissions (role_id, permission_id, created_at)
SELECT r.id, p.id, now()
FROM roles r
CROSS JOIN permissions p
WHERE r.name = 'HR_ADMIN';

-- EMPLOYEE gets basic permissions
INSERT INTO role_permissions (role_id, permission_id, created_at)
SELECT r.id, p.id, now()
FROM roles r
CROSS JOIN permissions p
WHERE r.name = 'EMPLOYEE'
  AND (p.module, p.action) IN (
    ('feedback', 'submit'),
    ('dashboard', 'view_own')
  );
```

### 5.6 Default Rating Scale

```sql
-- Insert the default 4-point impact scale
WITH scale AS (
    INSERT INTO rating_scales (id, name, description, is_default)
    VALUES (gen_random_uuid(), 'Standard 4-Point Impact Scale', 'Default rating scale for 360 feedback', TRUE)
    RETURNING id
)
INSERT INTO rating_scale_options (rating_scale_id, numeric_value, label, description, color_hex, sort_order)
SELECT scale.id, v.numeric_value, v.label, v.description, v.color_hex, v.sort_order
FROM scale,
(VALUES
    (4, 'Outstanding Impact',   'Consistently exceeds expectations with exceptional results', '#22C55E', 1),
    (3, 'Significant Impact',   'Frequently exceeds expectations with strong results',       '#3B82F6', 2),
    (2, 'Moderate Impact',      'Meets expectations with adequate results',                  '#F59E0B', 3),
    (1, 'Not Enough Impact',    'Below expectations, improvement needed',                    '#EF4444', 4)
) AS v(numeric_value, label, description, color_hex, sort_order);
```

### 5.7 Default Notification Templates

```sql
INSERT INTO notification_templates (id, code, name, subject_template, body_template, channel) VALUES
    (gen_random_uuid(), 'OTP',              'OTP Code',           'Your login code: {{.OTP}}',
     'Hi {{.Name}},\n\nYour one-time login code is: {{.OTP}}\n\nThis code expires in 5 minutes.\n\nIf you did not request this, please ignore this email.',
     'email'),
    (gen_random_uuid(), 'CYCLE_START',      'Cycle Started',      '360 Feedback Cycle "{{.CycleName}}" has started',
     'Hi {{.Name}},\n\nA new 360 feedback cycle "{{.CycleName}}" has been launched. You have been assigned {{.FormCount}} form(s) to complete.\n\nDeadline: {{.Deadline}}',
     'email'),
    (gen_random_uuid(), 'SURVEY_ASSIGNED',  'Survey Assigned',    'You have been assigned to review {{.RevieweeName}}',
     'Hi {{.Name}},\n\nYou have been assigned to provide feedback for {{.RevieweeName}} in the "{{.CycleName}}" cycle.\n\nPlease complete your review by {{.Deadline}}.',
     'email'),
    (gen_random_uuid(), 'SURVEY_REMINDER',  'Survey Reminder',    'Reminder: {{.PendingCount}} surveys pending - Due in {{.DaysLeft}} days',
     'Hi {{.Name}},\n\nYou have {{.PendingCount}} pending review(s) to complete.\n\nDeadline: {{.Deadline}} ({{.DaysLeft}} days remaining).\n\nPlease log in to complete your feedback.',
     'email'),
    (gen_random_uuid(), 'SELF_REMINDER',    'Self-Feedback Reminder', 'Reminder: Complete your self-feedback - Due in {{.DaysLeft}} days',
     'Hi {{.Name}},\n\nYour self-feedback for "{{.CycleName}}" is still pending.\n\nDeadline: {{.Deadline}} ({{.DaysLeft}} days remaining).',
     'email'),
    (gen_random_uuid(), 'RESULTS_PUBLISHED','Results Published',  'Your 360 Feedback results are now available',
     'Hi {{.Name}},\n\nThe results for "{{.CycleName}}" have been published. You can now view your feedback dashboard.\n\nLog in to see your results.',
     'email');
```

### 5.8 System Settings

```sql
INSERT INTO system_settings (key, value, description, is_editable) VALUES
    ('org_timezone',              '"Asia/Kolkata"',                  'IANA timezone for deadlines, reminders, and display',       TRUE),
    ('org_name',                  '"Motadata"',                      'Organization name (used in emails, reports)',                TRUE),
    ('default_locale',            '"en-IN"',                         'Default locale for date/number formatting',                 TRUE),
    ('max_import_rows',           '500',                             'Maximum rows allowed in CSV bulk import',                   TRUE),
    ('otp_expiry_minutes',        '5',                               'OTP validity window in minutes',                            TRUE),
    ('otp_max_attempts',          '3',                               'Maximum OTP verification attempts before lockout',          TRUE),
    ('otp_rate_limit_per_hour',   '5',                               'Maximum OTP requests per email per hour',                   TRUE),
    ('session_access_ttl_minutes','15',                              'JWT access token lifetime in minutes',                      TRUE),
    ('session_refresh_ttl_days',  '7',                               'JWT refresh token lifetime in days',                        TRUE),
    ('ad_hoc_reminder_cooldown_hours', '24',                         'Minimum hours between ad-hoc reminders per person',         TRUE);
```

---

## 6. Migration File Mapping

| Migration | Tables Created | Dependencies |
|---|---|---|
| `000001_create_extensions` | — | Enables `pgcrypto` (gen_random_uuid) |
| `000002_create_functions` | — | Creates `update_updated_at()` trigger function |
| `000003_create_lookup_tables` | departments, locations, designations, groups, reviewer_types | None |
| `000004_create_employees` | employees, department_heads | lookup tables |
| `000005_create_auth_tables` | otp_codes, refresh_tokens, auth_audit_log | employees |
| `000006_create_rbac_tables` | permissions, roles, role_permissions, employee_roles | employees |
| `000007_create_master_tables` | competencies, rating_scales, rating_scale_options, question_templates, question_template_sets, questions, mapping_templates, mapping_template_entries | employees, groups, reviewer_types |
| `000008_create_cycle_tables` | cycles, cycle_timelines, cycle_participants, cycle_question_sets, cycle_reviewer_mappings, cycle_visibility_config | employees, groups, question_templates, reviewer_types |
| `000009_create_feedback_tables` | form_instances, form_responses, calculated_scores | cycles, employees, questions, competencies, reviewer_types |
| `000010_create_review_tables` | rating_adjustments | cycles, form_instances, questions, employees |
| `000011_create_notification_tables` | notification_templates, notification_log | employees, cycles |
| `000012_create_audit_table` | audit_log | employees |
| `000013_create_system_settings` | system_settings | employees |
| `000014_seed_data` | — | Seeds groups, reviewer_types, roles, permissions, role_permissions, rating scale, notification templates, system_settings |

Each migration has a corresponding `.up.sql` and `.down.sql` file.

---

## 7. Soft Delete Strategy

| Table | Uses `deleted_at`? | Reason |
|---|---|---|
| employees | Yes | Archived employees must be hidden but data preserved for historical cycles |
| competencies | Yes | Deactivated competencies preserved for past cycle data |
| rating_scales | Yes | Past cycles reference deleted scales |
| question_templates | Yes | Past cycles reference deleted templates |
| mapping_templates | Yes | May be deleted but referenced by past cycles |
| departments | No | Uses `is_active` flag only (always visible in admin) |
| locations | No | Uses `is_active` flag only |
| designations | No | Uses `is_active` flag only |
| groups | No | System groups are immutable |
| roles | No | Uses `is_active` flag only |
| All junction tables | No | Rows are inserted/deleted directly |
| Auth tables | No | Expired records cleaned up via batch job |
| Audit/log tables | No | Immutable, never deleted |
| Cycle tables | No | Cycles are never deleted (only state transitions) |
| Feedback tables | No | Immutable after submission |

**Query Pattern:** All queries against soft-deletable tables include `WHERE deleted_at IS NULL` unless explicitly requesting deleted records (e.g., admin audit view).

---

## 8. Optimistic Locking Usage

| Table | Uses `version`? | Reason |
|---|---|---|
| employees | Yes | Multiple admins may edit the same employee |
| roles | Yes | Role configuration may be edited concurrently |
| competencies | Yes | Master data editing by admin |
| rating_scales | Yes | Master data editing by admin |
| question_templates | Yes | Template editing by admin |
| mapping_templates | Yes | Template editing by admin |
| cycles | Yes | Wizard steps and state transitions (critical) |
| form_instances | Yes | Status transitions (submit, reopen, fill on behalf) |
| All other tables | No | Either immutable, system-managed, or owned sub-resources covered by parent's version |

**Update Pattern:**

```sql
UPDATE employees
SET full_name = $1, updated_at = now(), updated_by = $2, version = version + 1
WHERE id = $3 AND version = $4;
-- If rows affected = 0 → concurrent modification detected → return BIZ_3xxx error
```

---

## 9. Table Count Summary

| Module | Count | Tables |
|---|---|---|
| Auth | 3 | otp_codes, refresh_tokens, auth_audit_log |
| User Management | 7 | departments, locations, designations, groups, reviewer_types, employees, department_heads |
| RBAC | 4 | permissions, roles, role_permissions, employee_roles |
| Master Modules | 8 | competencies, rating_scales, rating_scale_options, question_templates, question_template_sets, questions, mapping_templates, mapping_template_entries |
| Cycle Management | 6 | cycles, cycle_timelines, cycle_participants, cycle_question_sets, cycle_reviewer_mappings, cycle_visibility_config |
| Feedback & Scoring | 3 | form_instances, form_responses, calculated_scores |
| HR Review | 1 | rating_adjustments |
| Notifications | 2 | notification_templates, notification_log |
| Audit | 1 | audit_log |
| System Config | 1 | system_settings |
| **Total** | **36** | |

---

## 10. Import/Export: Name-to-UUID Resolution Strategy

Employee CSV import uses **human-readable names** (not UUIDs, not codes). The system resolves names to UUIDs during validation.

### CSV Template (Export Format = Import Format)

```csv
employee_code,full_name,email,department,designation,location,group,reporting_manager_email,date_of_joining
EMP001,Rahul Sharma,rahul@motadata.com,Engineering/Backend,Senior Developer,Ahmedabad,IC,priya@motadata.com,2023-01-15
EMP002,Priya Patel,priya@motadata.com,Engineering,Tech Lead,Ahmedabad,TM,,2021-06-01
EMP003,Sita Verma,sita@motadata.com,Engineering/Backend/API Team,Developer,Ahmedabad,IC,rahul@motadata.com,2024-03-01
```

> **Department uses path notation:** `Engineering/Backend` means the "Backend" sub-department under "Engineering". Top-level departments are just `Engineering`. This matches the `departments.path` column directly.

### Resolution Rules

| CSV Column | Resolves To | Lookup Query | On Not Found |
|---|---|---|---|
| `department` | `departments.id` | `WHERE path = $1 AND is_active = TRUE` (exact path match) | **Reject row** with suggestion: "Did you mean 'Engineering/Backend'?" and list available paths |
| `designation` | `designations.id` | `WHERE name = $1 AND is_active = TRUE` | **Reject row** with available options listed |
| `location` | `locations.id` | `WHERE name = $1 AND is_active = TRUE` | **Reject row** with available options listed |
| `group` | `groups.id` | `WHERE code = $1` (IC/TM/HOD/CXO) | **Reject row** — groups are system-defined |
| `reporting_manager_email` | `employees.id` | `WHERE email = $1 AND status = 'active'` | **Reject row** — manager must exist first |

### Key Rules
- **Path notation for departments** — `Engineering/Backend/API Team` resolves via `departments.path` column (exact match, case-insensitive)
- **Case-insensitive matching** for all name lookups (`LOWER(name) = LOWER($1)`, `LOWER(path) = LOWER($1)`)
- **Reject unknown, never auto-create** — admin must create master data (including sub-departments) first via Master Data screen (S08)
- **All-or-nothing** — if ANY row fails validation, zero rows are imported
- **Max 500 rows** per file (configurable via `system_settings.max_import_rows`)
- **Email is the match key** for updates — if email exists, treat as update; if new, treat as create
- **Circular reporting detection** — validate that no import creates A→B→A manager chains
- **Fuzzy suggestions** — on name mismatch, use Levenshtein distance to suggest closest match from all department paths
- **Export always uses full path** — even if employee is in a top-level department, export shows `Engineering` (not just name). This ensures round-trip: export → edit → re-import works without ambiguity
