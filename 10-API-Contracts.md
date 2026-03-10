# 10 — API Contracts

> Authoritative API contract for the HR-Suite 360 Feedback Platform.
> All endpoints use REST conventions under `/api/v1/`. 83 endpoints across 11 modules.

---

## 1. Conventions

### 1.1 Base URL

```
http://localhost:8080/api/v1
```

### 1.2 Authentication

- **Phase 1:** Email OTP → JWT in httpOnly cookies (SameSite=Strict)
- Access token: 15 min expiry
- Refresh token: 7 days, rotated on use, family-based theft detection
- All protected endpoints require valid access token via cookie

### 1.3 Standard Success Response

```json
// Single item
{
  "data": { ... }
}

// List with cursor pagination
{
  "data": [ ... ],
  "pagination": {
    "next_cursor": "eyJjcmVhdGVkX2F0IjoiMjAyNi0wMS0xMFQxMDowMDowMFoiLCJpZCI6ImFiYzEyMyJ9",
    "has_more": true,
    "total_count": 342
  }
}
```

### 1.4 Standard Error Response

```json
{
  "error": {
    "code": "VAL_2001",
    "message": "Required field missing",
    "details": {
      "email": "email is required",
      "full_name": "full_name is required"
    },
    "trace_id": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

### 1.5 Error Code Registry

| Range | Category | HTTP Status |
|---|---|---|
| AUTH_1001–1007 | Authentication / Authorization | 401, 403, 429 |
| VAL_2001–2005 | Validation | 400 |
| BIZ_3001–3009 | Business Logic | 404, 409, 422 |
| SYS_5001–5003 | System / Server | 500, 503 |

| Code | Meaning |
|---|---|
| AUTH_1001 | Invalid credentials / email not found |
| AUTH_1002 | Rate limit exceeded |
| AUTH_1003 | OTP expired |
| AUTH_1004 | OTP max attempts exceeded |
| AUTH_1005 | Invalid or expired refresh token |
| AUTH_1006 | Token family revoked (theft detected) |
| AUTH_1007 | Insufficient permission |
| VAL_2001 | Required field missing |
| VAL_2002 | Invalid format (email, UUID, date) |
| VAL_2003 | Value out of range |
| VAL_2004 | Invalid value (not in allowed set) |
| VAL_2005 | Exceeds maximum length |
| BIZ_3001 | Resource not found |
| BIZ_3002 | Duplicate resource (email, name, code) |
| BIZ_3003 | Invalid state transition |
| BIZ_3004 | Concurrent modification (version conflict) |
| BIZ_3005 | Resource in use by active cycle |
| BIZ_3006 | Business rule violation |
| BIZ_3007 | Circular reference detected |
| BIZ_3008 | Cannot remove last HR_ADMIN |
| BIZ_3009 | Cannot delete (has dependents) |
| SYS_5001 | Internal server error |
| SYS_5002 | Database error |
| SYS_5003 | Email service unavailable |

### 1.6 Pagination Parameters

| Param | Type | Default | Description |
|---|---|---|---|
| `limit` | integer | 25 | Items per page (1–100) |
| `cursor` | string | — | Opaque cursor from previous response |

### 1.7 Common Headers

| Header | Direction | Description |
|---|---|---|
| `Content-Type` | Request | `application/json` |
| `X-Request-ID` | Both | Correlation ID (generated if missing) |
| `Cookie` | Request | Contains `access_token` and `refresh_token` |
| `Set-Cookie` | Response | Set on login/refresh |

---

## 2. Auth Endpoints (4)

### 2.1 POST /auth/otp/request

Request a one-time password for email login.

**Auth:** Public | **Rate Limit:** 5/email/hour, 20/IP/hour

**Request:**
```json
{
  "email": "john.doe@company.com"
}
```

**Response (200):**
```json
{
  "data": {
    "message": "OTP sent successfully",
    "expires_in": 300
  }
}
```

**Errors:** AUTH_1001 (email not found), AUTH_1002 (rate limit), VAL_2001 (missing email), VAL_2002 (invalid email format)

---

### 2.2 POST /auth/otp/verify

Verify OTP and receive JWT tokens.

**Auth:** Public | **Rate Limit:** 3 attempts/OTP, 10 failed/email/hour

**Request:**
```json
{
  "email": "john.doe@company.com",
  "otp": "482910"
}
```

**Response (200):**
```json
{
  "data": {
    "employee": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "employee_code": "EMP001",
      "full_name": "John Doe",
      "email": "john.doe@company.com",
      "group": "IC",
      "roles": ["EMPLOYEE"],
      "permissions": ["feedback.submit", "dashboard.view_own"]
    }
  }
}
```

Sets `access_token` and `refresh_token` as httpOnly cookies.

**Errors:** AUTH_1001 (email not found), AUTH_1003 (OTP expired), AUTH_1004 (max attempts), VAL_2001 (missing fields)

---

### 2.3 POST /auth/refresh

Rotate access and refresh tokens.

**Auth:** Refresh token cookie required

**Request:** Empty body. Refresh token read from cookie.

**Response (200):**
```json
{
  "data": {
    "message": "Tokens refreshed"
  }
}
```

Sets new `access_token` and `refresh_token` cookies.

**Errors:** AUTH_1005 (invalid/expired token), AUTH_1006 (family revoked — theft detected, all sessions invalidated)

---

### 2.4 POST /auth/logout

Revoke refresh token and clear cookies.

**Auth:** Required

**Request:** Empty body.

**Response (200):**
```json
{
  "data": {
    "message": "Logged out successfully"
  }
}
```

Clears `access_token` and `refresh_token` cookies.

---

## 3. Employee Endpoints (10)

### 3.1 GET /employees

List employees with filtering, search, and cursor pagination.

**Auth:** Required | **Permission:** `employees.read`

**Query Parameters:**

| Param | Type | Description |
|---|---|---|
| `status` | string | Filter: `active`, `inactive`, `archived`, `all` (default: `active`) |
| `department_id` | UUID | Filter by department |
| `location_id` | UUID | Filter by location |
| `designation_id` | UUID | Filter by designation |
| `group_id` | UUID | Filter by group |
| `search` | string | Search by name, email, or employee_code |
| `limit` | integer | Page size (default: 25, max: 100) |
| `cursor` | string | Pagination cursor |

**Response (200):**
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "employee_code": "EMP001",
      "full_name": "John Doe",
      "email": "john.doe@company.com",
      "department": {
        "id": "...",
        "name": "Engineering"
      },
      "location": {
        "id": "...",
        "name": "Ahmedabad"
      },
      "designation": {
        "id": "...",
        "name": "Software Engineer"
      },
      "group": {
        "id": "...",
        "name": "Individual Contributor",
        "code": "IC"
      },
      "reporting_manager": {
        "id": "...",
        "full_name": "Jane Smith"
      },
      "roles": ["EMPLOYEE"],
      "status": "active",
      "date_of_joining": "2024-01-15T00:00:00Z",
      "created_at": "2024-01-15T10:30:00Z"
    }
  ],
  "pagination": {
    "next_cursor": "eyJ...",
    "has_more": true,
    "total_count": 342
  }
}
```

---

### 3.2 POST /employees

Create a new employee.

**Auth:** Required | **Permission:** `employees.create`

**Request:**
```json
{
  "employee_code": "EMP042",
  "full_name": "Alice Johnson",
  "email": "alice.johnson@company.com",
  "department_id": "uuid",
  "location_id": "uuid",
  "designation_id": "uuid",
  "group_id": "uuid",
  "reporting_manager_id": "uuid",
  "date_of_joining": "2026-03-01",
  "role_ids": ["uuid-employee-role"]
}
```

**Response (201):** Full employee object (same shape as list item).

**Validation:**
- `employee_code`: required, unique
- `email`: required, unique, valid format
- `full_name`: required, max 200 chars
- `department_id`, `location_id`, `designation_id`, `group_id`: required, must exist
- `reporting_manager_id`: required for non-CXO, must be active employee, no circular reference
- `date_of_joining`: required, valid date
- `role_ids`: required, at least one, all must exist

**Errors:** VAL_2001 (missing), VAL_2002 (format), BIZ_3002 (duplicate email/code), BIZ_3001 (FK not found), BIZ_3007 (circular ref)

---

### 3.3 GET /employees/{employeeID}

Get single employee details.

**Auth:** Required | **Permission:** `employees.read`

**Response (200):**
```json
{
  "data": {
    "id": "uuid",
    "employee_code": "EMP001",
    "full_name": "John Doe",
    "email": "john.doe@company.com",
    "department": { "id": "uuid", "name": "Engineering" },
    "location": { "id": "uuid", "name": "Ahmedabad" },
    "designation": { "id": "uuid", "name": "Software Engineer" },
    "group": { "id": "uuid", "name": "Individual Contributor", "code": "IC" },
    "reporting_manager": { "id": "uuid", "full_name": "Jane Smith" },
    "direct_reports_count": 0,
    "roles": [
      { "id": "uuid", "name": "EMPLOYEE" }
    ],
    "status": "active",
    "date_of_joining": "2024-01-15T00:00:00Z",
    "version": 3,
    "created_at": "2024-01-15T10:30:00Z",
    "updated_at": "2026-02-20T14:00:00Z",
    "created_by": { "id": "uuid", "full_name": "Admin User" },
    "updated_by": { "id": "uuid", "full_name": "Admin User" }
  }
}
```

**Errors:** BIZ_3001 (not found)

---

### 3.4 PUT /employees/{employeeID}

Update employee information. Uses optimistic locking via `version`.

**Auth:** Required | **Permission:** `employees.update`

**Request:**
```json
{
  "full_name": "John A. Doe",
  "email": "john.doe@company.com",
  "department_id": "uuid",
  "location_id": "uuid",
  "designation_id": "uuid",
  "group_id": "uuid",
  "reporting_manager_id": "uuid",
  "date_of_joining": "2024-01-15",
  "version": 3
}
```

**Response (200):** Updated employee object.

**Errors:** BIZ_3001 (not found), BIZ_3002 (duplicate email), BIZ_3004 (version conflict), BIZ_3007 (circular ref)

---

### 3.5 POST /employees/{employeeID}/deactivate

Soft-deactivate an employee (status → inactive).

**Auth:** Required | **Permission:** `employees.deactivate`

**Request:**
```json
{
  "version": 3
}
```

**Response (200):**
```json
{
  "data": {
    "id": "uuid",
    "status": "inactive",
    "warnings": [
      "Employee has 2 pending reviews as reviewer",
      "Employee has 3 direct reports that need reassignment"
    ]
  }
}
```

**Errors:** BIZ_3001, BIZ_3004, BIZ_3006 (already inactive)

---

### 3.6 POST /employees/{employeeID}/reactivate

Reactivate a deactivated employee (status → active).

**Auth:** Required | **Permission:** `employees.deactivate`

**Request:**
```json
{
  "version": 4
}
```

**Response (200):** Updated employee object with `status: "active"`.

**Errors:** BIZ_3001, BIZ_3004, BIZ_3006 (not inactive)

---

### 3.7 POST /employees/{employeeID}/archive

Archive an employee (status → archived, deleted_at set).

**Auth:** Required | **Permission:** `employees.archive`

**Request:**
```json
{
  "version": 4,
  "reassign_reports_to": "uuid"
}
```

**Response (200):**
```json
{
  "data": {
    "id": "uuid",
    "status": "archived"
  }
}
```

**Rules:** Direct reports must be reassigned before archiving. Employee must be `inactive` first.

**Errors:** BIZ_3001, BIZ_3004, BIZ_3006 (not inactive, has unassigned reports)

---

### 3.8 POST /employees/import

Bulk import employees via CSV upload.

**Auth:** Required | **Permission:** `employees.import`

**Request:** `Content-Type: multipart/form-data`

| Field | Type | Description |
|---|---|---|
| `file` | file | CSV file (max 5MB) |

**CSV Format:**
```csv
employee_code,full_name,email,department,location,designation,group,reporting_manager_email,date_of_joining
EMP042,Alice Johnson,alice@company.com,Engineering/Backend,Ahmedabad,Software Engineer,IC,bob@company.com,2026-03-01
EMP043,Bob Smith,bob@company.com,Engineering,Ahmedabad,Tech Lead,TM,,2024-06-01
```

> **Department uses path notation:** `Engineering/Backend` resolves via `departments.path`. Top-level departments are just `Engineering`. See schema doc Section 10 for full resolution rules. `reporting_manager_email` uses email (not employee code) for human readability.

**Response (200):**
```json
{
  "data": {
    "total_rows": 50,
    "created": 45,
    "skipped": 3,
    "errors": 2,
    "error_details": [
      { "row": 12, "field": "email", "error": "duplicate email: bob@company.com" },
      { "row": 31, "field": "department", "error": "department not found: Marketing" }
    ]
  }
}
```

---

### 3.9 GET /employees/export

Export employee list to CSV.

**Auth:** Required | **Permission:** `employees.export`

**Query Parameters:** Same filters as GET /employees.

**Response:** `Content-Type: text/csv` with `Content-Disposition: attachment; filename="employees_2026-03-04.csv"`.

---

### 3.10 PUT /employees/{employeeID}/roles

Assign roles to an employee (replaces current roles).

**Auth:** Required | **Permission:** `settings.roles`

**Request:**
```json
{
  "role_ids": ["uuid-employee-role", "uuid-hr-admin-role"]
}
```

**Response (200):**
```json
{
  "data": {
    "employee_id": "uuid",
    "roles": [
      { "id": "uuid", "name": "EMPLOYEE" },
      { "id": "uuid", "name": "HR_ADMIN" }
    ]
  }
}
```

**Rules:** EMPLOYEE role is always included (cannot be removed). At least one role required. Cannot remove last HR_ADMIN in the system.

**Errors:** VAL_2001, BIZ_3001 (role not found), BIZ_3008 (last HR_ADMIN)

---

## 4. Lookup Endpoints (6)

### 4.1 GET /departments

**Auth:** Required | **Permission:** `employees.read`

Returns hierarchical department tree. Each department includes its children recursively.

**Query params:**
- `flat=true` — returns flat list instead of tree (useful for dropdowns). Each item includes `path` for display.

**Response (200) — Tree (default):**
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Engineering",
      "code": "ENG",
      "path": "Engineering",
      "level": 0,
      "is_active": true,
      "employee_count": 85,
      "children": [
        {
          "id": "uuid",
          "name": "Backend",
          "code": "ENG-BE",
          "path": "Engineering/Backend",
          "level": 1,
          "is_active": true,
          "employee_count": 40,
          "children": [
            {
              "id": "uuid",
              "name": "API Team",
              "code": "ENG-BE-API",
              "path": "Engineering/Backend/API Team",
              "level": 2,
              "is_active": true,
              "employee_count": 15,
              "children": []
            }
          ]
        },
        {
          "id": "uuid",
          "name": "Frontend",
          "code": "ENG-FE",
          "path": "Engineering/Frontend",
          "level": 1,
          "is_active": true,
          "employee_count": 30,
          "children": []
        }
      ]
    },
    {
      "id": "uuid",
      "name": "Product",
      "code": "PROD",
      "path": "Product",
      "level": 0,
      "is_active": true,
      "employee_count": 20,
      "children": []
    }
  ]
}
```

### 4.1a POST /departments

**Auth:** Required | **Permission:** `masters.create`

Create a new department (top-level or sub-department).

**Request:**
```json
{
  "name": "Backend",
  "code": "ENG-BE",
  "parent_id": "uuid-of-engineering"
}
```

**Response (201):**
```json
{
  "data": {
    "id": "uuid",
    "name": "Backend",
    "code": "ENG-BE",
    "parent_id": "uuid-of-engineering",
    "path": "Engineering/Backend",
    "level": 1,
    "is_active": true
  }
}
```

**Errors:**
- `VAL_2001` — name/code missing
- `VAL_2002` — code already exists
- `VAL_2003` — path already exists (duplicate name under same parent)
- `BIZ_3001` — parent_id not found or inactive

### 4.1b PUT /departments/{id}

**Auth:** Required | **Permission:** `masters.update`

Update department name, code, or move to new parent.

**Request:**
```json
{
  "name": "Backend Engineering",
  "code": "ENG-BE",
  "parent_id": "uuid-new-parent",
  "sort_order": 2
}
```

> **Moving a department:** If `parent_id` changes, the system updates `path`, `path_codes`, and `level` for this department AND all descendants in a single transaction.

### 4.1c PUT /departments/{id}/deactivate

**Auth:** Required | **Permission:** `masters.update`

Deactivate a department and all its descendants. Fails if active employees exist.

**Errors:**
- `BIZ_3002` — cannot deactivate: X active employees exist in this department or descendants

### 4.2 GET /locations

Same shape as departments: `{ id, name, code, is_active }`.

### 4.3 GET /designations

Same shape: `{ id, name, code, is_active }`.

### 4.4 GET /groups

**Response (200):**
```json
{
  "data": [
    { "id": "uuid", "name": "Individual Contributor", "code": "IC", "is_system": true, "is_active": true },
    { "id": "uuid", "name": "Team Manager", "code": "TM", "is_system": true, "is_active": true },
    { "id": "uuid", "name": "Head of Department", "code": "HOD", "is_system": true, "is_active": true },
    { "id": "uuid", "name": "CXO", "code": "CXO", "is_system": true, "is_active": true }
  ]
}
```

### 4.4a GET /reviewer-types

**Auth:** Required | **Permission:** `employees.read`

Returns all reviewer types from the master table.

**Response (200):**
```json
{
  "data": [
    { "id": "uuid", "name": "Self", "code": "self", "category": "always_included", "is_system": true, "is_active": true, "sort_order": 1 },
    { "id": "uuid", "name": "Reporting Manager", "code": "reporting_manager", "category": "always_included", "is_system": true, "is_active": true, "sort_order": 2 },
    { "id": "uuid", "name": "Peers", "code": "peers", "category": "nominated", "is_system": true, "is_active": true, "sort_order": 3 },
    { "id": "uuid", "name": "Subordinates", "code": "subordinates", "category": "nominated", "is_system": true, "is_active": true, "sort_order": 4 },
    { "id": "uuid", "name": "Cross-Functional", "code": "cross_functional", "category": "nominated", "is_system": false, "is_active": true, "sort_order": 5 }
  ]
}
```

### 4.4b POST /reviewer-types

**Auth:** Required | **Permission:** `masters.reviewer_types`

Create a custom reviewer type. System types (self, reporting_manager) are immutable.

**Request:**
```json
{
  "name": "External Stakeholder",
  "code": "external_stakeholder",
  "description": "External clients or partners",
  "category": "custom"
}
```

### 4.4c GET /system-settings

**Auth:** Required | **Permission:** `settings.system_settings`

Returns all configurable system settings.

**Response (200):**
```json
{
  "data": [
    { "key": "org_timezone", "value": "Asia/Kolkata", "description": "IANA timezone for deadlines and display", "is_editable": true },
    { "key": "org_name", "value": "Motadata", "description": "Organization name", "is_editable": true },
    { "key": "otp_expiry_minutes", "value": 5, "description": "OTP validity window", "is_editable": true },
    { "key": "session_access_ttl_minutes", "value": 15, "description": "JWT access token lifetime", "is_editable": true },
    { "key": "max_import_rows", "value": 500, "description": "Max rows per CSV import", "is_editable": true }
  ]
}
```

### 4.4d PUT /system-settings

**Auth:** Required | **Permission:** `settings.system_settings`

Batch update system settings.

**Request:**
```json
{
  "settings": [
    { "key": "org_timezone", "value": "Asia/Kolkata" },
    { "key": "otp_expiry_minutes", "value": 10 }
  ]
}
```

**Errors:**
- `VAL_2001` — unknown key
- `BIZ_3001` — setting is not editable

### 4.5 GET /org-hierarchy

Return the organizational tree structure.

**Auth:** Required | **Permission:** `employees.read`

**Response (200):**
```json
{
  "data": [
    {
      "id": "uuid",
      "full_name": "CEO Name",
      "designation": "CEO",
      "group": "CXO",
      "direct_reports": [
        {
          "id": "uuid",
          "full_name": "VP Engineering",
          "designation": "VP",
          "group": "HOD",
          "direct_reports": [
            {
              "id": "uuid",
              "full_name": "Tech Lead",
              "designation": "Tech Lead",
              "group": "TM",
              "direct_reports": []
            }
          ]
        }
      ]
    }
  ]
}
```

### 4.6 PUT /departments/{deptID}/heads

Assign HOD(s) to a department.

**Auth:** Required | **Permission:** `employees.update`

**Request:**
```json
{
  "employee_ids": ["uuid-1", "uuid-2"]
}
```

**Response (200):**
```json
{
  "data": {
    "department_id": "uuid",
    "heads": [
      { "id": "uuid-1", "full_name": "HOD One" },
      { "id": "uuid-2", "full_name": "HOD Two" }
    ]
  }
}
```

---

## 5. RBAC Endpoints (6)

### 5.1 GET /permissions

List all 30 permissions grouped by module.

**Auth:** Required | **Permission:** `settings.permissions`

**Response (200):**
```json
{
  "data": [
    {
      "module": "employees",
      "permissions": [
        { "id": "uuid", "action": "create", "description": "Create new employee" },
        { "id": "uuid", "action": "read", "description": "View employee list and details" },
        { "id": "uuid", "action": "update", "description": "Edit employee information" }
      ]
    },
    {
      "module": "cycles",
      "permissions": [ ... ]
    }
  ]
}
```

### 5.2 GET /roles

List all roles with their permissions.

**Auth:** Required | **Permission:** `settings.roles`

**Response (200):**
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "HR_ADMIN",
      "description": "Full administrative access",
      "is_system": true,
      "is_active": true,
      "permission_count": 30,
      "employee_count": 3
    },
    {
      "id": "uuid",
      "name": "EMPLOYEE",
      "description": "Base role for all employees",
      "is_system": true,
      "is_active": true,
      "permission_count": 2,
      "employee_count": 342
    }
  ]
}
```

### 5.3 POST /roles

Create a custom role.

**Auth:** Required | **Permission:** `settings.roles`

**Request:**
```json
{
  "name": "TEAM_LEAD",
  "description": "Team leads with read access to cycles and team dashboards",
  "permission_ids": ["uuid-1", "uuid-2", "uuid-3"]
}
```

**Response (201):** Role object with permissions.

**Errors:** BIZ_3002 (duplicate name), VAL_2001 (missing name), BIZ_3001 (permission not found)

### 5.4 PUT /roles/{roleID}

Update a custom role (system roles are immutable).

**Auth:** Required | **Permission:** `settings.roles`

**Request:**
```json
{
  "name": "TEAM_LEAD",
  "description": "Updated description",
  "version": 1
}
```

**Errors:** BIZ_3001, BIZ_3004, BIZ_3006 (cannot modify system role)

### 5.5 DELETE /roles/{roleID}

Deactivate a custom role (sets is_active = false).

**Auth:** Required | **Permission:** `settings.roles`

**Response (200):**
```json
{
  "data": { "id": "uuid", "name": "TEAM_LEAD", "is_active": false }
}
```

**Errors:** BIZ_3001, BIZ_3006 (cannot delete system role), BIZ_3009 (role has assigned employees)

### 5.6 PUT /roles/{roleID}/permissions

Bulk replace permissions for a role.

**Auth:** Required | **Permission:** `settings.permissions`

**Request:**
```json
{
  "permission_ids": ["uuid-1", "uuid-2", "uuid-3", "uuid-4"],
  "version": 1
}
```

**Response (200):**
```json
{
  "data": {
    "role_id": "uuid",
    "permissions": [
      { "id": "uuid-1", "module": "employees", "action": "read" },
      { "id": "uuid-2", "module": "cycles", "action": "read" }
    ]
  }
}
```

**Errors:** BIZ_3006 (cannot modify system role permissions), BIZ_3004 (version conflict)

---

## 6. Master Module Endpoints (18)

### 6.1 Competencies

#### POST /competencies

**Auth:** Required | **Permission:** `masters.create`

**Request:**
```json
{
  "name": "Communication",
  "code": "COMM",
  "description": "Ability to communicate effectively"
}
```

**Response (201):** `{ "data": { "id": "uuid", "name": "Communication", "code": "COMM", ... } }`

**Errors:** BIZ_3002 (duplicate code)

#### GET /competencies

**Auth:** Required | **Permission:** `employees.read`

**Query:** `?is_active=true` (default: true)

**Response (200):**
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Communication",
      "code": "COMM",
      "description": "...",
      "is_active": true,
      "in_use": true
    }
  ]
}
```

#### PUT /competencies/{competencyID}

**Auth:** Required | **Permission:** `masters.update`

**Request:**
```json
{
  "name": "Communication Skills",
  "description": "Updated description",
  "is_active": true,
  "version": 1
}
```

**Errors:** BIZ_3004 (version), BIZ_3005 (cannot deactivate if in active cycle)

#### DELETE /competencies/{competencyID}

Soft delete. **Permission:** `masters.delete`

**Errors:** BIZ_3005 (in use by active cycle)

---

### 6.2 Rating Scales

#### POST /rating-scales

**Auth:** Required | **Permission:** `masters.create`

**Request:**
```json
{
  "name": "5-Point Likert Scale",
  "description": "Standard agreement scale",
  "is_default": false,
  "options": [
    { "numeric_value": 5, "label": "Strongly Agree", "description": "...", "color_hex": "#22C55E", "sort_order": 1 },
    { "numeric_value": 4, "label": "Agree", "description": "...", "color_hex": "#3B82F6", "sort_order": 2 },
    { "numeric_value": 3, "label": "Neutral", "description": "...", "color_hex": "#6B7280", "sort_order": 3 },
    { "numeric_value": 2, "label": "Disagree", "description": "...", "color_hex": "#F59E0B", "sort_order": 4 },
    { "numeric_value": 1, "label": "Strongly Disagree", "description": "...", "color_hex": "#EF4444", "sort_order": 5 }
  ]
}
```

**Response (201):** Full scale object with options.

**Validation:** Min 2 options, max 10, unique numeric_value within scale, unique sort_order.

#### GET /rating-scales

**Auth:** Required | **Permission:** `employees.read`

**Response (200):**
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Standard 4-Point Impact Scale",
      "description": "...",
      "is_default": true,
      "is_active": true,
      "in_use": true,
      "options": [
        { "id": "uuid", "numeric_value": 4, "label": "Outstanding Impact", "color_hex": "#22C55E", "sort_order": 1 },
        { "id": "uuid", "numeric_value": 3, "label": "Significant Impact", "color_hex": "#3B82F6", "sort_order": 2 },
        { "id": "uuid", "numeric_value": 2, "label": "Moderate Impact", "color_hex": "#F59E0B", "sort_order": 3 },
        { "id": "uuid", "numeric_value": 1, "label": "Not Enough Impact", "color_hex": "#EF4444", "sort_order": 4 }
      ]
    }
  ]
}
```

#### PUT /rating-scales/{scaleID}

Update scale and options. **Permission:** `masters.update`

**Errors:** BIZ_3005 (in use by active cycle), BIZ_3004 (version conflict)

#### DELETE /rating-scales/{scaleID}

Soft delete. **Permission:** `masters.delete`. Cannot delete default scale. Cannot delete if in active cycle.

---

### 6.3 Question Templates

#### POST /question-templates

**Auth:** Required | **Permission:** `masters.create`

**Request:**
```json
{
  "name": "2026 Standard Template",
  "description": "Standard questions for annual review",
  "rating_scale_id": "uuid",
  "sets": [
    {
      "group_code": "IC",
      "questions": [
        {
          "competency_id": "uuid-comm",
          "question_text": "How effectively does this person communicate?",
          "sort_order": 1,
          "is_required": true,
          "comment_enabled": true
        },
        {
          "competency_id": "uuid-team",
          "question_text": "How well does this person collaborate with the team?",
          "sort_order": 2,
          "is_required": true,
          "comment_enabled": true
        }
      ]
    },
    {
      "group_code": "TM",
      "questions": [ ... ]
    },
    {
      "group_code": "HOD",
      "questions": [ ... ]
    }
  ]
}
```

**Response (201):** Full template with nested sets and questions.

#### GET /question-templates

**Auth:** Required | **Permission:** `employees.read`

**Response (200):** List of templates (without nested questions — use detail endpoint).

```json
{
  "data": [
    {
      "id": "uuid",
      "name": "2026 Standard Template",
      "description": "...",
      "rating_scale": { "id": "uuid", "name": "Standard 4-Point Impact Scale" },
      "set_count": 3,
      "total_questions": 30,
      "is_active": true,
      "in_use": true
    }
  ]
}
```

#### GET /question-templates/{templateID}

Full template detail with all sets and questions.

**Response (200):**
```json
{
  "data": {
    "id": "uuid",
    "name": "2026 Standard Template",
    "rating_scale": {
      "id": "uuid",
      "name": "Standard 4-Point Impact Scale",
      "options": [ ... ]
    },
    "sets": [
      {
        "id": "uuid",
        "group": { "id": "uuid", "code": "IC", "name": "Individual Contributor" },
        "questions": [
          {
            "id": "uuid",
            "competency": { "id": "uuid", "name": "Communication", "code": "COMM" },
            "question_text": "How effectively does this person communicate?",
            "sort_order": 1,
            "is_required": true,
            "comment_enabled": true,
            "is_active": true
          }
        ]
      }
    ],
    "version": 2,
    "created_at": "...",
    "updated_at": "..."
  }
}
```

#### PUT /question-templates/{templateID}

Update template (same shape as create + `version`). **Permission:** `masters.update`

**Errors:** BIZ_3005 (in use by active cycle), BIZ_3004 (version)

#### DELETE /question-templates/{templateID}

Soft delete. **Permission:** `masters.delete`

---

### 6.4 Mapping Templates

#### POST /mapping-templates

**Auth:** Required | **Permission:** `masters.create`

**Request:**
```json
{
  "name": "Q1 2026 Standard Mapping",
  "description": "Standard reviewer assignments",
  "entries": [
    {
      "employee_id": "uuid-emp1",
      "reviewer_id": "uuid-emp1",
      "reviewer_type": "self"
    },
    {
      "employee_id": "uuid-emp1",
      "reviewer_id": "uuid-manager",
      "reviewer_type": "reporting_manager"
    },
    {
      "employee_id": "uuid-emp1",
      "reviewer_id": "uuid-peer1",
      "reviewer_type": "peers"
    }
  ]
}
```

**Response (201):** Template with entry count.

#### GET /mapping-templates

List. **Response:** `{ id, name, description, entry_count, is_active }`.

#### GET /mapping-templates/{templateID}

Detail with all entries, organized by employee.

**Response (200):**
```json
{
  "data": {
    "id": "uuid",
    "name": "Q1 2026 Standard Mapping",
    "entries_by_employee": [
      {
        "employee": { "id": "uuid", "full_name": "John Doe", "group": "IC" },
        "receives_from": [
          { "reviewer": { "id": "uuid", "full_name": "John Doe" }, "reviewer_type": "self" },
          { "reviewer": { "id": "uuid", "full_name": "Jane Smith" }, "reviewer_type": "reporting_manager" },
          { "reviewer": { "id": "uuid", "full_name": "Bob Wilson" }, "reviewer_type": "peers" }
        ],
        "gives_to": [
          { "employee": { "id": "uuid", "full_name": "Alice Brown" }, "reviewer_type": "peers" }
        ]
      }
    ]
  }
}
```

#### PUT /mapping-templates/{templateID}

Full replace of entries + metadata. **Permission:** `masters.update`

#### DELETE /mapping-templates/{templateID}

Soft delete. **Permission:** `masters.delete`

---

## 7. Cycle Endpoints (14)

### 7.1 GET /cycles

List cycles with status badges.

**Auth:** Required | **Permission:** `cycles.read`

**Query:** `?state=draft,launched,form_active` (comma-separated), `limit`, `cursor`

**Response (200):**
```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Q1 2026 Annual Review",
      "state": "form_active",
      "participant_count": 342,
      "form_completion": {
        "total": 2400,
        "submitted": 1800,
        "pending": 600
      },
      "launch_date": "2026-03-01T00:00:00Z",
      "form_deadline": "2026-03-15T00:00:00Z",
      "created_by": { "id": "uuid", "full_name": "Admin" },
      "created_at": "2026-02-20T10:00:00Z"
    }
  ],
  "pagination": { ... }
}
```

### 7.2 POST /cycles

Create a new cycle (DRAFT state). Wizard Step 1.

**Auth:** Required | **Permission:** `cycles.create`

**Request:**
```json
{
  "name": "Q1 2026 Annual Review",
  "description": "Annual 360 feedback cycle for Q1 2026"
}
```

**Response (201):**
```json
{
  "data": {
    "id": "uuid",
    "name": "Q1 2026 Annual Review",
    "description": "...",
    "state": "draft",
    "version": 1
  }
}
```

**Errors:** BIZ_3002 (duplicate name)

### 7.3 GET /cycles/{cycleID}

Get full cycle detail including all wizard step data.

**Auth:** Required | **Permission:** `cycles.read`

**Response (200):**
```json
{
  "data": {
    "id": "uuid",
    "name": "Q1 2026 Annual Review",
    "description": "...",
    "state": "draft",
    "reviewer_types_config": [
      {
        "type": "self",
        "category": "always_included",
        "is_selected": true
      },
      {
        "type": "peers",
        "category": "nominated",
        "is_selected": true,
        "nomination": {
          "who_nominates": "admin",
          "limits": {
            "IC": { "min": 2, "max": 4 },
            "TM": { "min": 1, "max": 3 },
            "HOD": { "min": 1, "max": 2 }
          }
        }
      }
    ],
    "timeline": {
      "launch_date": "2026-03-01T00:00:00Z",
      "form_submission_days": 14,
      "publish_review_days": 2,
      "exclude_weekends": true,
      "auto_advance": false,
      "reminder_enabled": true,
      "reminder_days": [7, 3, 1]
    },
    "question_sets": [
      {
        "group": { "id": "uuid", "code": "IC" },
        "question_template": { "id": "uuid", "name": "2026 Standard Template" },
        "rating_scale": { "id": "uuid", "name": "Standard 4-Point" }
      }
    ],
    "visibility_config": { ... },
    "participant_count": 342,
    "reviewer_mapping_count": 2400,
    "wizard_completion": {
      "step_1_cycle": true,
      "step_2_reviewers": true,
      "step_3_questions": true,
      "step_4_timelines": true,
      "step_5_visibility": false,
      "step_6_participants": false
    },
    "version": 5,
    "created_at": "...",
    "updated_at": "..."
  }
}
```

### 7.4 PUT /cycles/{cycleID}

Update cycle metadata (Step 1). Only in DRAFT state.

**Auth:** Required | **Permission:** `cycles.update`

**Request:**
```json
{
  "name": "Q1 2026 Annual Review (Updated)",
  "description": "Updated description",
  "version": 5
}
```

**Errors:** BIZ_3003 (not in DRAFT), BIZ_3004 (version)

### 7.5 DELETE /cycles/{cycleID}

Delete a cycle. Only allowed in DRAFT state.

**Auth:** Required | **Permission:** `cycles.update`

**Errors:** BIZ_3003 (not in DRAFT)

### 7.6 PUT /cycles/{cycleID}/reviewers

Update reviewer type selection and nomination config (Step 2). DRAFT only.

**Auth:** Required | **Permission:** `cycles.update`

**Request:**
```json
{
  "reviewer_types_config": [
    { "type": "self", "category": "always_included", "is_selected": true },
    { "type": "reporting_manager", "category": "always_included", "is_selected": true },
    {
      "type": "peers",
      "category": "nominated",
      "is_selected": true,
      "nomination": {
        "who_nominates": "admin",
        "limits": {
          "IC": { "min": 2, "max": 4 },
          "TM": { "min": 1, "max": 3 },
          "HOD": { "min": 1, "max": 2 }
        }
      }
    }
  ],
  "version": 5
}
```

### 7.7 PUT /cycles/{cycleID}/questions

Set question templates per group (Step 3). DRAFT only.

**Auth:** Required | **Permission:** `cycles.update`

**Request:**
```json
{
  "question_sets": [
    { "group_id": "uuid-ic", "question_template_id": "uuid-template", "rating_scale_id": null },
    { "group_id": "uuid-tm", "question_template_id": "uuid-template", "rating_scale_id": null },
    { "group_id": "uuid-hod", "question_template_id": "uuid-template-hod", "rating_scale_id": null }
  ],
  "version": 6
}
```

### 7.8 PUT /cycles/{cycleID}/timelines

Configure timeline and reminders (Step 4). DRAFT only.

**Auth:** Required | **Permission:** `cycles.update`

**Request:**
```json
{
  "launch_date": "2026-03-01T00:00:00Z",
  "form_submission_days": 14,
  "publish_review_days": 2,
  "exclude_weekends": true,
  "auto_advance": false,
  "reminder_enabled": true,
  "reminder_days": [7, 3, 1],
  "version": 7
}
```

**Validation:** `form_submission_days >= 1`, `publish_review_days >= 1`, max 10 reminder days, launch_date must be future (in DRAFT).

### 7.9 PUT /cycles/{cycleID}/visibility

Configure visibility settings (Step 5). DRAFT only.

**Auth:** Required | **Permission:** `cycles.update`

**Request:**
```json
{
  "config": {
    "progress_visibility": {
      "tm_can_see_team_status": false,
      "hod_can_see_dept_status": false
    },
    "while_filling": {
      "reporting_manager": {
        "can_view": true,
        "can_view_types": ["self", "peers"],
        "share_anonymously": true
      }
    },
    "after_filling": {
      "reporting_manager": {
        "can_view": true,
        "can_view_types": ["self", "peers", "subordinates"],
        "share_anonymously": true
      }
    },
    "after_publishing": {
      "self": {
        "can_view": true,
        "can_view_types": ["self", "reporting_manager", "peers"]
      },
      "reporting_manager": {
        "can_view": true,
        "can_view_types": ["self", "peers", "subordinates", "reporting_manager"],
        "share_anonymously": false
      }
    }
  },
  "version": 8
}
```

### 7.10 PUT /cycles/{cycleID}/participants

Assign employees to cycle with group overrides (Step 6a). DRAFT only.

**Auth:** Required | **Permission:** `cycles.update`

**Request:**
```json
{
  "participants": [
    { "employee_id": "uuid-1", "assigned_group_id": "uuid-ic" },
    { "employee_id": "uuid-2", "assigned_group_id": "uuid-tm" },
    { "employee_id": "uuid-3", "assigned_group_id": "uuid-hod" }
  ],
  "version": 9
}
```

**Response (200):**
```json
{
  "data": {
    "cycle_id": "uuid",
    "participant_count": 342,
    "by_group": {
      "IC": 280,
      "TM": 45,
      "HOD": 15,
      "CXO": 2
    }
  }
}
```

### 7.11 PUT /cycles/{cycleID}/reviewer-mappings

Set reviewer-reviewee assignments (Step 6b). DRAFT only.

**Auth:** Required | **Permission:** `cycles.update`

**Request:**
```json
{
  "mappings": [
    { "reviewee_id": "uuid-emp1", "reviewer_id": "uuid-emp1", "reviewer_type": "self" },
    { "reviewee_id": "uuid-emp1", "reviewer_id": "uuid-mgr", "reviewer_type": "reporting_manager" },
    { "reviewee_id": "uuid-emp1", "reviewer_id": "uuid-peer1", "reviewer_type": "peers" },
    { "reviewee_id": "uuid-emp1", "reviewer_id": "uuid-peer2", "reviewer_type": "peers" }
  ],
  "import_from_template_id": null,
  "version": 10
}
```

**Notes:** Can send `import_from_template_id` instead of `mappings` to import from a mapping template. Server validates min/max reviewer counts per type per group.

**Errors:** BIZ_3006 (reviewer count below min/above max), BIZ_3001 (employee not a participant)

### 7.12 POST /cycles/{cycleID}/launch

Launch cycle: DRAFT → LAUNCHED → FORM_ACTIVE. Generates all form_instances.

**Auth:** Required | **Permission:** `cycles.launch`

**Request:**
```json
{
  "version": 11
}
```

**Pre-conditions (all required):**
- All 6 wizard steps completed and valid
- At least 1 participant
- Every participant has at least 1 reviewer
- Min/max reviewer counts satisfied
- Launch date is set
- Question template assigned for every group that has participants

**Response (200):**
```json
{
  "data": {
    "cycle_id": "uuid",
    "state": "form_active",
    "forms_generated": 2400,
    "participants": 342,
    "launch_date": "2026-03-01T00:00:00Z",
    "form_deadline": "2026-03-15T00:00:00Z"
  }
}
```

**Side effects:** Generates form_instances, sends CYCLE_START and SURVEY_ASSIGNED notifications.

**Errors:** BIZ_3003 (not DRAFT), BIZ_3006 (wizard incomplete), BIZ_3004 (version)

### 7.13 POST /cycles/{cycleID}/close-forms

Close form submission: FORM_ACTIVE → FORM_CLOSED.

**Auth:** Required | **Permission:** `cycles.close`

**Request:** `{ "version": 12 }`

**Side effects:** Marks un-submitted forms as "missed", triggers score calculation, transitions to FORM_CLOSED then HR_REVIEW.

**Errors:** BIZ_3003 (not FORM_ACTIVE)

### 7.14 GET /cycles/{cycleID}/progress

Admin progress dashboard for a cycle.

**Auth:** Required | **Permission:** `cycles.read`

**Response (200):**
```json
{
  "data": {
    "cycle_id": "uuid",
    "state": "form_active",
    "overall": {
      "total_forms": 2400,
      "submitted": 1800,
      "in_progress": 200,
      "not_started": 350,
      "missed": 50,
      "completion_percentage": 75.0
    },
    "by_department": [
      {
        "department": { "id": "uuid", "name": "Engineering" },
        "total": 800,
        "submitted": 650,
        "completion_percentage": 81.25
      }
    ],
    "by_reviewer_type": [
      { "reviewer_type": "self", "total": 342, "submitted": 300 },
      { "reviewer_type": "reporting_manager", "total": 342, "submitted": 280 },
      { "reviewer_type": "peers", "total": 1200, "submitted": 900 }
    ],
    "timeline": {
      "form_deadline": "2026-03-15T00:00:00Z",
      "days_remaining": 11,
      "status": "on_track"
    }
  }
}
```

---

## 8. Feedback Endpoints (6)

### 8.1 GET /feedback/pending

Get current user's pending work (self-feedback + colleague reviews).

**Auth:** Required | **Permission:** `feedback.submit`

**Response (200):**
```json
{
  "data": {
    "self_feedback": [
      {
        "form_id": "uuid",
        "cycle": { "id": "uuid", "name": "Q1 2026 Annual Review" },
        "status": "not_started",
        "deadline": "2026-03-15T00:00:00Z",
        "days_remaining": 11
      }
    ],
    "colleague_reviews": [
      {
        "form_id": "uuid",
        "cycle": { "id": "uuid", "name": "Q1 2026 Annual Review" },
        "reviewee": { "id": "uuid", "full_name": "Jane Smith" },
        "reviewer_type": "peers",
        "status": "in_progress",
        "deadline": "2026-03-15T00:00:00Z",
        "days_remaining": 11
      }
    ],
    "summary": {
      "total_pending": 5,
      "self_pending": 1,
      "colleague_pending": 4
    }
  }
}
```

**Note:** Only shows forms with status `not_started` or `in_progress`. Submitted forms are NOT shown (no-trace rule).

### 8.2 GET /feedback/forms/{formID}

Load a form for filling. Returns questions with any saved draft responses.

**Auth:** Required | **Permission:** `feedback.submit`

**Authorization:** Reviewer must be the authenticated user (or admin for fill-on-behalf).

**Response (200):**
```json
{
  "data": {
    "form_id": "uuid",
    "form_type": "colleague",
    "reviewer_type": "peers",
    "reviewee": {
      "id": "uuid",
      "full_name": "Jane Smith",
      "designation": "Software Engineer",
      "department": "Engineering"
    },
    "cycle": { "id": "uuid", "name": "Q1 2026 Annual Review" },
    "status": "in_progress",
    "rating_scale": {
      "options": [
        { "numeric_value": 4, "label": "Outstanding Impact", "color_hex": "#22C55E" },
        { "numeric_value": 3, "label": "Significant Impact", "color_hex": "#3B82F6" },
        { "numeric_value": 2, "label": "Moderate Impact", "color_hex": "#F59E0B" },
        { "numeric_value": 1, "label": "Not Enough Impact", "color_hex": "#EF4444" }
      ]
    },
    "questions": [
      {
        "id": "uuid-q1",
        "competency": { "id": "uuid", "name": "Communication" },
        "question_text": "How effectively does this person communicate?",
        "sort_order": 1,
        "is_required": true,
        "comment_enabled": true,
        "response": {
          "rating_value": 3,
          "comment_text": "Good communicator"
        }
      },
      {
        "id": "uuid-q2",
        "competency": { "id": "uuid", "name": "Teamwork" },
        "question_text": "How well does this person collaborate?",
        "sort_order": 2,
        "is_required": true,
        "comment_enabled": true,
        "response": null
      }
    ],
    "deadline": "2026-03-15T00:00:00Z"
  }
}
```

**Note:** For IC/TM/HOD users, `numeric_value` is NOT sent — only `label` and `color_hex`. CXO/Admin receives both.

### 8.3 PUT /feedback/forms/{formID}/draft

Save draft responses (auto-save).

**Auth:** Required | **Permission:** `feedback.submit`

**Request:**
```json
{
  "responses": [
    { "question_id": "uuid-q1", "rating_value": 3, "comment_text": "Good communicator" },
    { "question_id": "uuid-q2", "rating_value": null, "comment_text": null }
  ]
}
```

**Response (200):**
```json
{
  "data": {
    "form_id": "uuid",
    "status": "in_progress",
    "saved_at": "2026-03-04T14:30:00Z",
    "completion": {
      "answered": 1,
      "total": 10,
      "percentage": 10
    }
  }
}
```

### 8.4 POST /feedback/forms/{formID}/submit

Submit a completed form. Immutable after submission.

**Auth:** Required | **Permission:** `feedback.submit`

**Request:**
```json
{
  "responses": [
    { "question_id": "uuid-q1", "rating_value": 3, "comment_text": "Good communicator" },
    { "question_id": "uuid-q2", "rating_value": 4, "comment_text": "" }
  ],
  "version": 2
}
```

**Validation:** All required questions must have a `rating_value`.

**Response (200):**
```json
{
  "data": {
    "form_id": "uuid",
    "status": "submitted",
    "submitted_at": "2026-03-04T14:35:00Z"
  }
}
```

**Side effects:** Form disappears from pending list (no-trace rule). Score recalculated if all forms for this reviewee are submitted.

**Errors:** BIZ_3003 (form not in fillable status), BIZ_3006 (cycle not in FORM_ACTIVE), VAL_2001 (missing required answers)

### 8.5 POST /feedback/forms/{formID}/fill-on-behalf

Admin fills a form on behalf of a reviewer.

**Auth:** Required | **Permission:** `feedback.fill_on_behalf`

**Request:**
```json
{
  "responses": [
    { "question_id": "uuid-q1", "rating_value": 3, "comment_text": "Based on manager input" },
    { "question_id": "uuid-q2", "rating_value": 3, "comment_text": "" }
  ],
  "reason": "Reviewer on extended leave, manager provided verbal feedback"
}
```

**Response (200):**
```json
{
  "data": {
    "form_id": "uuid",
    "status": "submitted",
    "filled_on_behalf": true,
    "filled_on_behalf_by": { "id": "uuid", "full_name": "Admin User" }
  }
}
```

### 8.6 POST /feedback/forms/{formID}/reopen

Reopen a submitted form. Original responses preserved in audit; new blank form created.

**Auth:** Required | **Permission:** `feedback.reopen`

**Request:**
```json
{
  "reason": "Reviewer submitted by mistake, requested to redo"
}
```

**Response (200):**
```json
{
  "data": {
    "new_form_id": "uuid-new",
    "original_form_id": "uuid-old",
    "status": "not_started"
  }
}
```

**Rules:** Only during FORM_ACTIVE state. Original form preserved with `original_form_instance_id` link.

---

## 9. HR Review Endpoints (4)

### 9.1 GET /cycles/{cycleID}/review

Get HR Review dashboard data.

**Auth:** Required | **Permission:** `hr_review.view`

**Query:** `?department_id=uuid&search=name&flagged_only=true`

**Response (200):**
```json
{
  "data": {
    "cycle_id": "uuid",
    "state": "hr_review",
    "summary": {
      "total_employees": 342,
      "reviewed": 120,
      "pending_review": 222,
      "adjustments_made": 15,
      "flagged": 8
    },
    "employees": [
      {
        "employee": { "id": "uuid", "full_name": "John Doe", "department": "Engineering", "group": "IC" },
        "overall_score": 3.25,
        "overall_label": "Significant Impact",
        "scores_by_reviewer_type": [
          { "reviewer_type": "self", "score": 3.50, "response_count": 1 },
          { "reviewer_type": "reporting_manager", "score": 3.00, "response_count": 1 },
          { "reviewer_type": "peers", "score": 3.25, "response_count": 3 }
        ],
        "scores_by_competency": [
          { "competency": "Communication", "score": 3.50 },
          { "competency": "Teamwork", "score": 3.00 }
        ],
        "flags": [
          { "type": "large_self_gap", "message": "Self-rating 1.5+ higher than peer average" }
        ],
        "adjustments": [],
        "form_count": { "submitted": 5, "missed": 0, "total": 5 }
      }
    ],
    "pagination": { ... }
  }
}
```

### 9.2 POST /cycles/{cycleID}/review/adjustments

Create a rating adjustment (exclude, override, or DNC).

**Auth:** Required | **Permission:** `hr_review.adjust`

**Request:**
```json
{
  "form_instance_id": "uuid",
  "question_id": "uuid",
  "adjustment_type": "override",
  "adjusted_rating": 3.00,
  "reason": "Reviewer appears to have misunderstood the question based on comment context"
}
```

For `exclude` or `dnc`, `adjusted_rating` is omitted:
```json
{
  "form_instance_id": "uuid",
  "question_id": null,
  "adjustment_type": "exclude",
  "reason": "Reviewer had no interaction with this employee during the review period"
}
```

**Response (201):**
```json
{
  "data": {
    "id": "uuid",
    "adjustment_type": "override",
    "original_rating": 1.00,
    "adjusted_rating": 3.00,
    "reason": "...",
    "adjusted_by": { "id": "uuid", "full_name": "Admin User" },
    "adjusted_at": "2026-03-04T15:00:00Z"
  }
}
```

**Side effects:** Triggers score recalculation for affected employee.

**Errors:** BIZ_3003 (cycle not in HR_REVIEW), BIZ_3001 (form/question not found)

### 9.3 POST /cycles/{cycleID}/review/adjustments/{adjustmentID}/revert

Revert a previous adjustment.

**Auth:** Required | **Permission:** `hr_review.adjust`

**Request:** `{}`

**Response (200):**
```json
{
  "data": {
    "id": "uuid",
    "is_reverted": true,
    "reverted_by": { "id": "uuid", "full_name": "Admin User" },
    "reverted_at": "2026-03-04T15:30:00Z"
  }
}
```

**Side effects:** Score recalculated to restore original value.

### 9.4 POST /cycles/{cycleID}/publish

Publish results: HR_REVIEW → PUBLISHED. Makes results visible per visibility config.

**Auth:** Required | **Permission:** `cycles.publish`

**Request:**
```json
{
  "version": 13
}
```

**Response (200):**
```json
{
  "data": {
    "cycle_id": "uuid",
    "state": "published",
    "published_at": "2026-03-04T16:00:00Z",
    "employees_notified": 342
  }
}
```

**Side effects:** Sends RESULTS_PUBLISHED notification to all participants.

**Errors:** BIZ_3003 (not in HR_REVIEW), BIZ_3004 (version)

---

## 10. Dashboard Endpoints (6)

### 10.1 GET /dashboard/own

IC/TM own results dashboard.

**Auth:** Required | **Permission:** `dashboard.view_own`

**Query:** `?cycle_id=uuid` (required)

**Response (200):**
```json
{
  "data": {
    "employee": { "id": "uuid", "full_name": "John Doe", "group": "IC" },
    "cycle": { "id": "uuid", "name": "Q1 2026 Annual Review" },
    "overall": {
      "label": "Significant Impact",
      "color_hex": "#3B82F6"
    },
    "self_vs_360": {
      "self_label": "Outstanding Impact",
      "overall_360_label": "Significant Impact"
    },
    "by_competency": [
      {
        "competency": { "id": "uuid", "name": "Communication", "code": "COMM" },
        "label": "Outstanding Impact",
        "color_hex": "#22C55E"
      },
      {
        "competency": { "id": "uuid", "name": "Teamwork", "code": "TEAM" },
        "label": "Significant Impact",
        "color_hex": "#3B82F6"
      }
    ],
    "by_reviewer_type": [
      { "reviewer_type": "self", "label": "Outstanding Impact", "response_count": 1 },
      { "reviewer_type": "reporting_manager", "label": "Significant Impact", "response_count": 1 },
      { "reviewer_type": "peers", "label": "Significant Impact", "response_count": 3 }
    ],
    "comments": [
      {
        "question": "How effectively does this person communicate?",
        "competency": "Communication",
        "comment": "Great communicator, always clear and concise",
        "reviewer_type": "peers"
      }
    ]
  }
}
```

**Note:** For IC/TM/HOD — only labels, NO numeric values. For CXO/Admin — includes `score` numeric alongside `label`.

### 10.2 GET /dashboard/team

TM's team dashboard.

**Auth:** Required | **Permission:** `dashboard.view_team`

**Query:** `?cycle_id=uuid`

**Response (200):**
```json
{
  "data": {
    "cycle": { "id": "uuid", "name": "Q1 2026 Annual Review" },
    "team_summary": {
      "total_members": 8,
      "average_label": "Significant Impact"
    },
    "members": [
      {
        "employee": { "id": "uuid", "full_name": "Alice Brown", "designation": "Software Engineer" },
        "overall_label": "Outstanding Impact",
        "overall_color": "#22C55E",
        "by_competency": [
          { "competency": "Communication", "label": "Outstanding Impact" },
          { "competency": "Teamwork", "label": "Significant Impact" }
        ]
      }
    ],
    "team_by_competency": [
      { "competency": "Communication", "average_label": "Significant Impact" },
      { "competency": "Teamwork", "average_label": "Significant Impact" }
    ],
    "distribution": {
      "Outstanding Impact": 2,
      "Significant Impact": 4,
      "Moderate Impact": 1,
      "Not Enough Impact": 1
    }
  }
}
```

### 10.3 GET /dashboard/department

HOD's department dashboard.

**Auth:** Required | **Permission:** `dashboard.view_department`

**Query:** `?cycle_id=uuid&department_id=uuid` (department_id required for multi-dept HODs)

**Response (200):**
```json
{
  "data": {
    "department": { "id": "uuid", "name": "Engineering" },
    "cycle": { "id": "uuid", "name": "Q1 2026 Annual Review" },
    "summary": {
      "total_employees": 45,
      "average_label": "Significant Impact"
    },
    "by_manager": [
      {
        "manager": { "id": "uuid", "full_name": "Jane Smith" },
        "team_size": 8,
        "average_label": "Significant Impact",
        "distribution": { ... }
      }
    ],
    "by_competency": [
      { "competency": "Communication", "average_label": "Significant Impact" },
      { "competency": "Leadership", "average_label": "Moderate Impact" }
    ],
    "distribution": { ... }
  }
}
```

### 10.4 GET /dashboard/org

CXO/Admin org-wide dashboard with numeric scores.

**Auth:** Required | **Permission:** `dashboard.view_org`

**Query:** `?cycle_id=uuid&view=numeric` (view: `numeric` or `label`, default: `numeric`)

**Response (200):**
```json
{
  "data": {
    "cycle": { "id": "uuid", "name": "Q1 2026 Annual Review" },
    "kpi": {
      "total_employees": 342,
      "overall_average": 3.15,
      "overall_label": "Significant Impact",
      "completion_rate": 95.2,
      "response_rate": 92.1
    },
    "by_department": [
      {
        "department": { "id": "uuid", "name": "Engineering" },
        "employee_count": 120,
        "average_score": 3.25,
        "average_label": "Significant Impact"
      }
    ],
    "competency_heatmap": [
      {
        "competency": "Communication",
        "by_department": [
          { "department": "Engineering", "score": 3.40 },
          { "department": "Product", "score": 3.10 }
        ]
      }
    ],
    "distribution": {
      "Outstanding Impact": { "count": 45, "percentage": 13.2 },
      "Significant Impact": { "count": 180, "percentage": 52.6 },
      "Moderate Impact": { "count": 95, "percentage": 27.8 },
      "Not Enough Impact": { "count": 22, "percentage": 6.4 }
    },
    "top_performers": [
      { "employee": { "id": "uuid", "full_name": "..." }, "score": 3.85 }
    ],
    "bottom_performers": [
      { "employee": { "id": "uuid", "full_name": "..." }, "score": 1.50 }
    ]
  }
}
```

### 10.5 GET /dashboard/trends

Historical cross-cycle trends.

**Auth:** Required | **Permission:** `dashboard.view_own`

**Query:** `?employee_id=uuid` (own or team member based on permission)

**Response (200):**
```json
{
  "data": {
    "employee": { "id": "uuid", "full_name": "John Doe" },
    "cycles": [
      {
        "cycle": { "id": "uuid", "name": "Q3 2025 Review" },
        "overall_label": "Moderate Impact",
        "by_competency": [
          { "competency": "Communication", "label": "Moderate Impact" }
        ]
      },
      {
        "cycle": { "id": "uuid", "name": "Q1 2026 Review" },
        "overall_label": "Significant Impact",
        "by_competency": [
          { "competency": "Communication", "label": "Significant Impact" }
        ]
      }
    ]
  }
}
```

### 10.6 GET /dashboard/compare

Comparison tool — compare two entities across dimensions.

**Auth:** Required | **Permission:** `dashboard.view_team`

**Query:** `?cycle_id=uuid&compare_type=individual_vs_dept&entity_a=uuid&entity_b=uuid`

**Compare Types:** `individual_vs_dept`, `team_vs_team`, `dept_vs_dept`, `individual_vs_individual`, `dept_vs_org`, `cycle_vs_cycle`, `individual_vs_team`, `team_vs_dept`

**Response (200):**
```json
{
  "data": {
    "compare_type": "individual_vs_dept",
    "entity_a": {
      "type": "individual",
      "name": "John Doe",
      "overall_label": "Significant Impact",
      "by_competency": [
        { "competency": "Communication", "label": "Outstanding Impact" }
      ]
    },
    "entity_b": {
      "type": "department",
      "name": "Engineering Average",
      "overall_label": "Significant Impact",
      "by_competency": [
        { "competency": "Communication", "label": "Significant Impact" }
      ]
    },
    "gaps": [
      {
        "competency": "Communication",
        "direction": "above",
        "gap_label": "1 level above department average"
      }
    ]
  }
}
```

---

## 11. Report Endpoints (2)

### 11.1 POST /reports/pdf/{employeeID}

Generate a PDF report for an employee.

**Auth:** Required | **Permission:** `reports.generate`

**Query:** `?cycle_id=uuid`

**Response (200):** `Content-Type: application/pdf` with `Content-Disposition: attachment; filename="360_report_john_doe_q1_2026.pdf"`

**Report contents:** Overall score, competency breakdown, reviewer-type breakdown, comments (anonymous), self-vs-360 comparison, trends (if multi-cycle).

### 11.2 GET /reports/csv/{cycleID}

Export cycle data as CSV.

**Auth:** Required | **Permission:** `reports.export_csv`

**Query:** `?include=scores,responses,adjustments` (comma-separated)

**Response:** `Content-Type: text/csv` with `Content-Disposition: attachment`.

---

## 12. Health Endpoints (2)

### 12.1 GET /health/live

**Auth:** None

**Response (200):**
```json
{ "status": "ok" }
```

Always returns 200 if the process is alive.

### 12.2 GET /health/ready

**Auth:** None

**Response (200):**
```json
{ "status": "ready", "checks": { "database": "ok" } }
```

Returns 503 if database is unreachable:
```json
{ "status": "not_ready", "checks": { "database": "failed" } }
```

---

## 13. Endpoint Summary

| Module | Count | Endpoints |
|---|---|---|
| Auth | 4 | otp/request, otp/verify, refresh, logout |
| Employees | 10 | list, create, get, update, deactivate, reactivate, archive, import, export, assign-roles |
| Lookups | 6 | departments, locations, designations, groups, org-hierarchy, assign-dept-heads |
| RBAC | 6 | list-permissions, list-roles, create-role, update-role, delete-role, assign-permissions |
| Masters | 18 | Competencies (4), Rating Scales (4), Question Templates (5), Mapping Templates (5) |
| Cycles | 14 | list, create, get, update, delete, 6 wizard steps, launch, close-forms, progress |
| Feedback | 6 | pending, get-form, save-draft, submit, fill-on-behalf, reopen |
| HR Review | 4 | dashboard, create-adjustment, revert-adjustment, publish |
| Dashboard | 6 | own, team, department, org, trends, compare |
| Reports | 2 | pdf, csv |
| Health | 2 | live, ready |
| **Total** | **78** | |
