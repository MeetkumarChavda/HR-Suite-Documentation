# 360 Feedback Platform - User Management Module

**Version:** 2.1
**Date:** March 2026
**Author:** Om Vekariya
**Changelog:** v2.1 — Updated auth context (Email OTP, not O365), Role vs Group distinction, Dynamic RBAC reference, HOD multi-department support, department_heads management
**Status:** Ready for Development

---

## 1. Overview

### 1.1 Purpose

This document defines the requirements for the User Management module of the 360 Feedback Platform. This module handles all employee data management operations performed by HR Admin after user authentication.

### 1.2 Scope

| In Scope                            | Out of Scope                                    |
| ----------------------------------- | ----------------------------------------------- |
| Employee CRUD operations            | Authentication (covered in doc 06-Auth-RBAC)    |
| Bulk import/export                  | Dynamic RBAC management (covered in doc 06)     |
| Role assignment to employees        | Self-service profile updates                    |
| Reporting hierarchy management      | Approval workflows                              |
| Master data management (read-only)  | Integration with external HRMS                  |
| HOD-department mapping (many-to-many)| Automated data sync                            |
|                                     | Employee self-registration                      |
|                                     | Peer group management                           |
|                                     | Competency assignment to users                  |

### 1.3 Authentication Context

- **Phase 1 Authentication:** Email OTP (6-digit code sent via SMTP). See doc 06 for full details.
- **Phase 2 Authentication:** O365 OAuth 2.0 SSO (additive, not replacing OTP)
- **Prerequisite:** Employee must be pre-registered in the system by HR Admin before they can log in. Unknown emails are rejected at OTP request.
- **Email Matching:** Employee email in system is the login identifier. OTP is sent to this email.
- **RBAC:** Access control uses dynamic permission-based RBAC. See doc 06 for role management and permission model.

### 1.4 Roles vs Groups (Critical Distinction)

**Role** = Platform-level RBAC. Defines what a user CAN DO (permissions, capabilities). Roles are collections of granular permissions (e.g., `employees.create`, `cycles.launch`). HR Admin can create custom roles via UI (see doc 06, Section 5).

**Group** = Cycle-level classification. Determines which question templates an employee receives, which dashboard view they see, and what score visibility rules apply. Groups are: IC, TM, HOD, CXO. Groups are predefined and managed via database only.

| Concept | Managed By | CRUD via UI | Purpose |
| --- | --- | --- | --- |
| Role | HR Admin | Yes (doc 06, S35/S36) | Controls platform permissions (what you CAN DO) |
| Group | Database seed | No (read-only in UI) | Controls 360 feedback experience (question templates, dashboards) |

> **Example:** An employee in the IC group can also have the HR_ADMIN role, giving them full admin permissions while still receiving IC question templates in review cycles.

---

## 2. User Roles & Permissions

### 2.1 Access Control

Access to the User Management module is controlled by **permissions** (not fixed roles). See doc 06 for the full dynamic RBAC system.

| Permission Required | Action | Who Typically Has It |
| --- | --- | --- |
| `employees.read` | View employee list/details | HR_ADMIN, custom roles |
| `employees.create` | Create new employees | HR_ADMIN, custom roles |
| `employees.update` | Edit employee information | HR_ADMIN, custom roles |
| `employees.deactivate` | Deactivate employees | HR_ADMIN |
| `employees.archive` | Archive employees | HR_ADMIN |
| `employees.import` | Bulk CSV import | HR_ADMIN, custom roles |
| `employees.export` | Export to CSV | HR_ADMIN, custom roles |
| `settings.department_heads` | Manage HOD-department mappings | HR_ADMIN |

> **Note:** "HR_ADMIN" and "EMPLOYEE" are system roles with pre-assigned permissions. HR Admin can create additional custom roles with any combination of the above permissions. See doc 06, Section 4 for details.

### 2.2 HR Admin Capabilities

| Capability             | Description                                     |
| ---------------------- | ----------------------------------------------- |
| Create Employee        | Add new employee to the system                  |
| Update Employee        | Modify employee information                     |
| Deactivate Employee    | Mark employee as inactive (soft delete)         |
| Reactivate Employee    | Restore previously deactivated employee         |
| Archive Employee       | Archive employee record (preserves all data)    |
| Bulk Import            | Add/update multiple employees via CSV           |
| Bulk Export            | Export employee data to CSV                     |
| Assign Roles           | Assign one or more roles to employee            |
| Manage Hierarchy       | Assign/change reporting managers                |
| Assign Department      | Assign employee to predefined department        |
| Assign Location        | Assign employee to predefined location          |
| Assign Designation     | Assign employee to predefined designation       |

---

## 3. Functional Requirements

### 3.1 Employee Management

#### 3.1.1 Employee Data Model

| Field                | Type                 | Required | Editable | Description                        |
| -------------------- | -------------------- | -------- | -------- | ---------------------------------- |
| employee_id          | String               | Yes      | No       | Unique identifier (manual)         |
| full_name            | String               | Yes      | Yes      | Employee full name                 |
| email                | String (Email)       | Yes      | Yes      | Login identifier. OTP sent to this email. |
| department_id        | Reference            | Yes      | Yes      | Link to department (predefined)    |
| location_id          | Reference            | Yes      | Yes      | Link to location (predefined)      |
| designation_id       | Reference            | Yes      | Yes      | Link to designation (predefined)   |
| group_id             | Reference            | Yes      | Yes      | Link to group (predefined)         |
| roles                | Reference (Multiple) | Yes      | Yes      | Assigned roles (one or more)       |
| reporting_manager_id | Reference (Employee) | No*      | Yes      | Direct manager (*NULL for CXO)     |
| date_of_joining      | Date                 | Yes      | Yes      | DOJ                                |
| is_active            | Boolean              | Auto     | Yes      | Active status (default: true)      |
| is_archived          | Boolean              | Auto     | No       | Archived status (default: false)   |
| created_at           | DateTime             | Auto     | No       | Record creation timestamp          |
| updated_at           | DateTime             | Auto     | No       | Last update timestamp              |
| created_by           | Reference (Employee) | Auto     | No       | Admin who created                  |
| updated_by           | Reference (Employee) | Auto     | No       | Admin who last updated             |

#### 3.1.2 Create Employee Requirements

| ID    | Requirement                                                              | Priority  |
| ----- | ------------------------------------------------------------------------ | --------- |
| UM-01 | Admin shall create new employee with required fields                     | Must Have |
| UM-02 | System shall validate email uniqueness                                   | Must Have |
| UM-03 | System shall validate email format                                       | Must Have |
| UM-04 | Admin shall provide employee_id (required, not auto-generated)           | Must Have |
| UM-05 | System shall validate employee_id uniqueness                             | Must Have |
| UM-06 | Admin shall select department from predefined departments                | Must Have |
| UM-07 | Admin shall select location from predefined locations                    | Must Have |
| UM-08 | Admin shall select designation from predefined designations              | Must Have |
| UM-09 | Admin shall select group from predefined groups                          | Must Have |
| UM-10 | Admin shall assign one or more roles to employee                         | Must Have |
| UM-11 | Admin shall select reporting manager from active employees (except CXO)  | Must Have |
| UM-12 | System shall validate reporting manager hierarchy (no circular refs)     | Must Have |
| UM-13 | System shall record created_by and created_at                            | Must Have |
| UM-14 | System shall display success message with employee details               | Must Have |

#### 3.1.3 Update Employee Requirements

| ID    | Requirement                                                    | Priority    |
| ----- | -------------------------------------------------------------- | ----------- |
| UM-15 | Admin shall update any editable field                          | Must Have   |
| UM-16 | System shall validate email uniqueness on change               | Must Have   |
| UM-17 | System shall validate hierarchy on reporting manager change    | Must Have   |
| UM-18 | System shall record updated_by and updated_at                  | Must Have   |
| UM-19 | System shall maintain audit trail of changes                   | Must Have   |
| UM-20 | Admin shall be able to change employee's department            | Must Have   |
| UM-21 | Admin shall be able to change employee's location              | Must Have   |
| UM-22 | Admin shall be able to change employee's designation           | Must Have   |
| UM-23 | Admin shall be able to change employee's group                 | Must Have   |
| UM-24 | Admin shall be able to add/remove roles from employee          | Must Have   |
| UM-25 | System shall warn if role change affects active review cycle   | Should Have |

#### 3.1.4 Deactivate Employee Requirements

| ID    | Requirement                                                             | Priority    |
| ----- | ----------------------------------------------------------------------- | ----------- |
| UM-26 | Admin shall deactivate employee (soft delete)                           | Must Have   |
| UM-27 | System shall set is_active = false                                      | Must Have   |
| UM-28 | Deactivated employee shall not appear in active employee lists          | Must Have   |
| UM-29 | Deactivated employee shall not be assignable as reviewer                | Must Have   |
| UM-30 | Deactivated employee's historical data shall be preserved               | Must Have   |
| UM-31 | System shall warn if employee has pending surveys (as subject)          | Must Have   |
| UM-32 | System shall warn if employee has pending surveys (as reviewer)         | Must Have   |
| UM-33 | System shall reassign direct reports to another manager on deactivation | Should Have |

#### 3.1.5 Reactivate Employee Requirements

| ID    | Requirement                                                | Priority  |
| ----- | ---------------------------------------------------------- | --------- |
| UM-34 | Admin shall reactivate previously deactivated employee     | Must Have |
| UM-35 | System shall set is_active = true                          | Must Have |
| UM-36 | Admin shall verify/update employee details on reactivation | Must Have |
| UM-37 | Reactivated employee shall appear in active employee lists | Must Have |

#### 3.1.6 Archive Employee Requirements

| ID    | Requirement                                                              | Priority  |
| ----- | ------------------------------------------------------------------------ | --------- |
| UM-38 | Admin shall archive employee record                                      | Must Have |
| UM-39 | Archived employee data shall be fully preserved                          | Must Have |
| UM-40 | Archived employee shall not appear in any active lists                   | Must Have |
| UM-41 | System shall require confirmation before archiving                       | Must Have |
| UM-42 | System shall reassign direct reports before archiving                    | Must Have |

#### 3.1.7 Role Assignment Requirements

| ID    | Requirement                                                              | Priority  |
| ----- | ------------------------------------------------------------------------ | --------- |
| UM-43 | Admin shall assign one or more roles to any active employee              | Must Have |
| UM-44 | Admin shall remove roles from any employee                               | Must Have |
| UM-45 | Employee must have at least one role assigned                            | Must Have |
| UM-46 | System shall prevent removing the last HR_ADMIN role from the system     | Must Have |
| UM-47 | System shall log all role assignment changes in audit trail              | Must Have |

#### 3.1.8 View Employee Requirements

| ID    | Requirement                                                     | Priority    |
| ----- | --------------------------------------------------------------- | ----------- |
| UM-48 | Admin shall view list of all employees (active/inactive filter) | Must Have   |
| UM-49 | Admin shall search employees by name, email, employee_id        | Must Have   |
| UM-50 | Admin shall filter employees by department                      | Must Have   |
| UM-51 | Admin shall filter employees by location                        | Must Have   |
| UM-52 | Admin shall filter employees by designation                     | Must Have   |
| UM-53 | Admin shall filter employees by group                           | Must Have   |
| UM-54 | Admin shall filter employees by role                            | Must Have   |
| UM-55 | Admin shall filter employees by status (active/inactive)        | Must Have   |
| UM-56 | Admin shall sort employees by name, department, DOJ, etc.       | Must Have   |
| UM-57 | Admin shall view detailed employee profile                      | Must Have   |

---

### 3.2 Bulk Operations

#### 3.2.1 Bulk Import Requirements

| ID    | Requirement                                                 | Priority  |
| ----- | ----------------------------------------------------------- | --------- |
| UM-58 | Admin shall upload CSV file for bulk employee import        | Must Have |
| UM-59 | System shall provide downloadable CSV template              | Must Have |
| UM-60 | System shall validate CSV format before processing          | Must Have |
| UM-61 | System shall validate all required fields for each row      | Must Have |
| UM-62 | System shall validate email uniqueness for all rows         | Must Have |
| UM-63 | System shall validate employee_id uniqueness for all rows   | Must Have |
| UM-64 | System shall validate department exists for all rows        | Must Have |
| UM-65 | System shall validate location exists for all rows          | Must Have |
| UM-66 | System shall validate designation exists for all rows       | Must Have |
| UM-67 | System shall validate group exists for all rows             | Must Have |
| UM-68 | System shall validate reporting manager exists for all rows | Must Have |
| UM-69 | System shall show preview of data before import             | Must Have |
| UM-70 | System shall show validation errors with row numbers        | Must Have |
| UM-71 | System shall support create and update in same import       | Must Have |
| UM-72 | System shall match existing employees by email for updates  | Must Have |
| UM-73 | System shall show import summary (created, updated, failed) | Must Have |
| UM-74 | System shall generate error report for failed rows          | Must Have |
| UM-75 | System shall support importing up to 500 employees per file | Must Have |

#### 3.2.2 CSV Template Format

```csv
employee_id,full_name,email,department,location,designation,group,reporting_manager_email,date_of_joining
EMP001,John Doe,john.doe@company.com,Engineering,Ahmedabad,Software Engineer,IC,michael.roberts@company.com,2024-01-15
EMP002,Alice Smith,alice.smith@company.com,Engineering,Bangalore,Tech Lead,TM,michael.roberts@company.com,2023-06-01
```

| Column                  | Required | Notes                                       |
| ----------------------- | -------- | ------------------------------------------- |
| employee_id             | Yes      | Must be unique                              |
| full_name               | Yes      | -                                           |
| email                   | Yes      | Match key for updates; used for OTP login   |
| department              | Yes      | Must exist in predefined departments        |
| location                | Yes      | Must exist in predefined locations          |
| designation             | Yes      | Must exist in predefined designations       |
| group                   | Yes      | Must exist in predefined groups             |
| reporting_manager_email | Yes*     | Must exist (*blank for CXO group)           |
| date_of_joining         | Yes      | Format: YYYY-MM-DD                          |

> **Note:** Roles cannot be assigned via bulk import. Use the UI to assign roles after import.

#### 3.2.3 Bulk Export Requirements

| ID    | Requirement                                                               | Priority    |
| ----- | ------------------------------------------------------------------------- | ----------- |
| UM-76 | Admin shall export employee list to CSV                                   | Must Have   |
| UM-77 | Admin shall select fields to include in export                            | Should Have |
| UM-78 | Admin shall apply filters before export (dept, location, group, status)   | Must Have   |
| UM-79 | Export shall include all employee fields by default                       | Must Have   |
| UM-80 | Export shall be downloadable file                                         | Must Have   |

---

### 3.3 Role Assignment (Dynamic RBAC)

> **Full RBAC documentation:** Role CRUD, permission model, and role management UI are covered in **doc 06-Auth-RBAC-Design.md**, Sections 4-5. This section covers only the employee-facing role assignment aspects relevant to User Management.

#### 3.3.1 Role Assignment Requirements

| ID    | Requirement                                                                  | Priority  |
| ----- | ---------------------------------------------------------------------------- | --------- |
| UM-81 | Admin shall assign one or more roles to any active employee                  | Must Have |
| UM-82 | Admin shall view list of all available roles (system + custom)               | Must Have |
| UM-83 | Admin shall view employees with a specific role                              | Must Have |
| UM-84 | Admin with `settings.roles` permission can create/edit/delete custom roles   | Must Have |
| UM-85 | System roles (HR_ADMIN, EMPLOYEE) cannot be deleted                          | Must Have |

#### 3.3.2 System Roles (Pre-seeded)

| Name      | Type   | Permissions | Description |
| --------- | ------ | ----------- | --- |
| HR_ADMIN  | System | All 30 permissions | Full platform administrator |
| EMPLOYEE  | System | feedback.submit, feedback.view_own, dashboard.view_own | Base role for all employees |

#### 3.3.3 Role Assignment Rules

| Rule | Detail |
| --- | --- |
| EMPLOYEE role is mandatory | Every employee automatically gets the EMPLOYEE role. It cannot be removed. |
| Additional roles are optional | Employee can have zero or more additional roles (system or custom) |
| Permissions are unioned | If employee has roles [EMPLOYEE, Cycle Manager], they get the union of all permissions |
| At least one HR_ADMIN | System prevents removing HR_ADMIN from the last admin employee |
| Role ≠ Group | Roles control permissions. Groups (IC/TM/HOD/CXO) control 360 feedback experience. |

> **Example:** Employee "John" has Group=IC (gets IC question templates) and Roles=[EMPLOYEE, HR Coordinator] (can view/create employees but not launch cycles).

---

### 3.4 Group (Predefined/Read-Only)

#### 3.4.1 Group Data Model

| Field       | Type    | Required | Description       |
| ----------- | ------- | -------- | ----------------- |
| group_id    | String  | Yes      | Unique identifier |
| group_name  | String  | Yes      | Group name        |
| group_code  | String  | No       | Short code        |
| description | String  | No       | Group description |
| is_active   | Boolean | Yes      | Active status     |

#### 3.4.2 Group Requirements

| ID    | Requirement                                       | Priority  |
| ----- | ------------------------------------------------- | --------- |
| UM-86 | Groups shall be predefined in the system          | Must Have |
| UM-87 | Admin shall view list of all available groups     | Must Have |
| UM-88 | Admin shall view employees in a specific group    | Must Have |
| UM-89 | Admin shall NOT create/update/delete groups       | Must Have |
| UM-90 | Groups shall be managed via database/config only  | Must Have |

#### 3.4.3 Predefined Groups

| ID   | Name | Code | Description              |
| ---- | ---- | ---- | ------------------------ |
| G001 | IC   | IC   | Individual Contributor   |
| G002 | TM   | TM   | Team Manager             |
| G003 | HOD  | HOD  | Head of Department       |
| G004 | CXO  | CXO  | C-Level Executive        |

> **Note:** Group represents the employee's position in organizational hierarchy. Additional groups can be added via database.

---

### 3.5 Department (Predefined/Read-Only)

#### 3.5.1 Department Data Model

| Field           | Type    | Required | Description           |
| --------------- | ------- | -------- | --------------------- |
| department_id   | UUID    | Yes      | Unique identifier     |
| parent_id       | UUID    | No       | Parent department ID (NULL = top-level) |
| department_name | String  | Yes      | Department name       |
| department_code | String  | Yes      | Short code (ENG, ENG-BE, ENG-BE-API) |
| level           | Integer | Yes      | Depth in tree (0 = root, 1 = sub-dept, 2 = team) |
| path            | String  | Yes      | Materialized path: "Engineering/Backend/API Team" (unique) |
| path_codes      | String  | Yes      | Code-based path: "ENG/ENG-BE/ENG-BE-API" |
| sort_order      | Integer | Yes      | Display order among siblings |
| is_active       | Boolean | Yes      | Active status (cascade: deactivating parent deactivates descendants) |

#### 3.5.2 Department Requirements

| ID    | Requirement                                           | Priority  |
| ----- | ----------------------------------------------------- | --------- |
| UM-91 | System shall support hierarchical departments (unlimited depth via parent-child) | Must Have |
| UM-92 | Admin shall view department tree with all levels (expandable hierarchy) | Must Have |
| UM-93 | Admin shall view employees in a specific department (including all sub-department employees) | Must Have |
| UM-94 | Admin shall create, edit, reorder, and deactivate departments and sub-departments via UI | Must Have |
| UM-95 | Initial top-level departments seeded via database; all subsequent changes (including sub-departments) via admin UI | Must Have |
| UM-95a | Admin shall add a sub-department under any existing department (creates child node in tree) | Must Have |
| UM-95b | Admin shall move a department to a new parent (updates path for department and all descendants) | Should Have |
| UM-95c | Deactivating a parent department shall cascade-deactivate all descendant sub-departments | Must Have |
| UM-95d | Cannot deactivate a department that has active employees (in itself or any descendant) | Must Have |

#### 3.5.3 Seed Departments (Top-Level, Admin Adds Sub-Departments via UI)

| Code | Name | Path | Level | Parent |
| ---- | ----------- | ---- | ----- | ------ |
| ENG  | Engineering | Engineering | 0 | — |
| PRD  | Product     | Product | 0 | — |
| SAL  | Sales       | Sales | 0 | — |
| MKT  | Marketing   | Marketing | 0 | — |
| SUP  | Support     | Support | 0 | — |
| HRA  | HR & Admin  | HR & Admin | 0 | — |
| FIN  | Finance     | Finance | 0 | — |
| OPS  | Operations  | Operations | 0 | — |

> **Sub-departments are NOT seeded** — admin creates them via UI after initial setup. Example hierarchy admin might create:
> ```
> Engineering (ENG)
> ├── Backend (ENG-BE)          → path: "Engineering/Backend"
> │   ├── API Team (ENG-BE-API) → path: "Engineering/Backend/API Team"
> │   └── Data Team (ENG-BE-DT) → path: "Engineering/Backend/Data Team"
> ├── Frontend (ENG-FE)         → path: "Engineering/Frontend"
> └── QA (ENG-QA)               → path: "Engineering/QA"
> ```

---

### 3.6 Location (Predefined/Read-Only)

#### 3.6.1 Location Data Model

| Field         | Type    | Required | Description        |
| ------------- | ------- | -------- | ------------------ |
| location_id   | String  | Yes      | Unique identifier  |
| location_name | String  | Yes      | Location/City name |
| location_code | String  | No       | Short code         |
| is_active     | Boolean | Yes      | Active status      |

#### 3.6.2 Location Requirements

| ID     | Requirement                                         | Priority  |
| ------ | --------------------------------------------------- | --------- |
| UM-96  | Locations shall be predefined in the system         | Must Have |
| UM-97  | Admin shall view list of all available locations    | Must Have |
| UM-98  | Admin shall view employees in a specific location   | Must Have |
| UM-99  | Admin shall NOT create/update/delete locations      | Must Have |
| UM-100 | Locations shall be managed via database/config only | Must Have |

#### 3.6.3 Predefined Locations

| ID   | Name      | Code |
| ---- | --------- | ---- |
| L001 | Ahmedabad | AHM  |
| L002 | Bangalore | BLR  |
| L003 | Mumbai    | MUM  |
| L004 | Delhi     | DEL  |
| L005 | Pune      | PUN  |
| L006 | Hyderabad | HYD  |

---

### 3.7 Designation (Predefined/Read-Only)

#### 3.7.1 Designation Data Model

| Field            | Type    | Required | Description       |
| ---------------- | ------- | -------- | ----------------- |
| designation_id   | String  | Yes      | Unique identifier |
| designation_name | String  | Yes      | Job title         |
| designation_code | String  | No       | Short code        |
| is_active        | Boolean | Yes      | Active status     |

#### 3.7.2 Designation Requirements

| ID     | Requirement                                            | Priority  |
| ------ | ------------------------------------------------------ | --------- |
| UM-101 | Designations shall be predefined in the system         | Must Have |
| UM-102 | Admin shall view list of all available designations    | Must Have |
| UM-103 | Admin shall view employees with a specific designation | Must Have |
| UM-104 | Admin shall NOT create/update/delete designations      | Must Have |
| UM-105 | Designations shall be managed via database/config only | Must Have |

#### 3.7.3 Predefined Designations

| ID     | Name                       | Code |
| ------ | -------------------------- | ---- |
| DES001 | Software Engineer          | SE   |
| DES002 | Senior Software Engineer   | SSE  |
| DES003 | Tech Lead                  | TL   |
| DES004 | Engineering Manager        | EM   |
| DES005 | Senior Engineering Manager | SEM  |
| DES006 | Product Manager            | PM   |
| DES007 | Senior Product Manager     | SPM  |
| DES008 | Business Analyst           | BA   |
| DES009 | QA Engineer                | QA   |
| DES010 | Senior QA Engineer         | SQA  |
| DES011 | DevOps Engineer            | DOE  |
| DES012 | UI/UX Designer             | UXD  |
| DES013 | HR Executive               | HRE  |
| DES014 | HR Manager                 | HRM  |
| DES015 | Finance Executive          | FE   |
| DES016 | Finance Manager            | FM   |
| DES017 | Sales Executive            | SLE  |
| DES018 | Sales Manager              | SLM  |
| DES019 | Support Engineer           | SUE  |
| DES020 | Support Manager            | SUM  |
| DES021 | Director                   | DIR  |
| DES022 | Vice President             | VP   |
| DES023 | Chief Technology Officer   | CTO  |
| DES024 | Chief Executive Officer    | CEO  |

---

### 3.8 Reporting Hierarchy Management

#### 3.8.1 Hierarchy Requirements

| ID     | Requirement                                           | Priority    |
| ------ | ----------------------------------------------------- | ----------- |
| UM-106 | Admin shall view organization hierarchy tree          | Must Have   |
| UM-107 | Admin shall change employee's reporting manager       | Must Have   |
| UM-108 | System shall prevent circular reporting relationships | Must Have   |
| UM-109 | Admin shall bulk update reporting managers via CSV    | Should Have |
| UM-110 | System shall show direct reports for any employee     | Must Have   |

#### 3.8.2 Hierarchy Validation Rules

| Rule                   | Description                                        |
| ---------------------- | -------------------------------------------------- |
| No self-reporting      | Employee cannot report to themselves               |
| No circular reference  | A cannot report to B if B reports to A (any depth) |
| Manager must be active | Reporting manager must be an active employee       |
| CXO exception          | CXO group has NULL reporting_manager_id            |

### 3.9 Department Head Management (HOD Multi-Department)

#### 3.9.1 Purpose

One person can be HOD (Head of Department) for multiple departments. For example, Akshay can be HOD of both Pre-Sales and Sales. This is tracked separately from the employee's own department assignment.

#### 3.9.2 Department Head Data Model

```sql
CREATE TABLE department_heads (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employees(id),
    department_id   UUID NOT NULL REFERENCES departments(id),
    assigned_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    assigned_by     UUID REFERENCES employees(id),
    UNIQUE(employee_id, department_id)
);

CREATE INDEX idx_dept_heads_employee ON department_heads(employee_id);
CREATE INDEX idx_dept_heads_department ON department_heads(department_id);
```

#### 3.9.3 Department Head Requirements

| ID     | Requirement                                                                    | Priority  |
| ------ | ------------------------------------------------------------------------------ | --------- |
| UM-111 | Admin shall assign an employee as HOD of one or more departments               | Must Have |
| UM-112 | Admin shall remove HOD-department assignments                                  | Must Have |
| UM-113 | System shall allow multiple HODs per department                                | Must Have |
| UM-114 | System shall allow one HOD across multiple departments                         | Must Have |
| UM-115 | HOD assignment is independent of the employee's own department                 | Must Have |
| UM-116 | HOD dashboard shows all departments the HOD manages (see doc 05)              | Must Have |
| UM-117 | Department Heads tab in Master Data screen (S08) shows all assignments         | Must Have |
| UM-118 | Admin shall search/filter employees when assigning HOD                        | Must Have |
| UM-119 | System shall log all HOD assignment changes in audit trail                    | Must Have |
| UM-120 | Only employees with HOD or CXO group can be assigned as department heads      | Must Have |

#### 3.9.4 Department Head Business Rules

| Rule | Detail |
| --- | --- |
| Group restriction | Only employees with group = HOD or CXO can be assigned as department heads |
| Independence | HOD-department mapping is separate from the employee's own `department_id` field |
| Dashboard scope | The HOD dashboard queries `department_heads` table to determine which departments to show |
| Deactivation | When an employee is deactivated, their department head assignments are preserved but inactive. They can be reassigned on reactivation. |
| No auto-assignment | Department head assignments are manual (not auto-derived from group or department) |

#### 3.9.5 UI: Department Heads Tab (S08)

```
Master Data > Department Heads tab:

┌──────────────────────────────────────────────────────────────────────┐
│ Department Heads                                   [+ Assign HOD]   │
├──────────────────────────────────────────────────────────────────────┤
│ [🔍 Search by employee or department...]                             │
│                                                                      │
│ DEPARTMENT       │ HOD(s)                          │ Actions          │
│ Engineering      │ Akshay Patel, Ravi Mehta        │ [Edit]           │
│ Pre-Sales        │ Akshay Patel                    │ [Edit]           │
│ Sales            │ Akshay Patel, Priya Shah        │ [Edit]           │
│ Product          │ Darshi Parikh                   │ [Edit]           │
│ HR & Admin       │ Kshama Patel                    │ [Edit]           │
│ Marketing        │ (No HOD assigned)               │ [Assign]         │
│ Finance          │ Meetkumar Chavda                │ [Edit]           │
│ Operations       │ (No HOD assigned)               │ [Assign]         │
└──────────────────────────────────────────────────────────────────────┘
```

**Assign/Edit Dialog:**

```
┌──────────────────────────────────────────────────────────────────┐
│ Assign Department Heads: Engineering                        [X]  │
├──────────────────────────────────────────────────────────────────┤
│ Current HODs:                                                    │
│ ☑ Akshay Patel (CXO)          [Remove]                          │
│ ☑ Ravi Mehta (HOD)            [Remove]                          │
│                                                                  │
│ Add HOD:                                                         │
│ [🔍 Search employees (HOD/CXO group only)...]                   │
│                                                                  │
│                              [Cancel]  [Save]                    │
└──────────────────────────────────────────────────────────────────┘
```

---

## 4. User Interface Requirements

### 4.1 Employee List Screen

| Element             | Description                                                      |
| ------------------- | ---------------------------------------------------------------- |
| Search bar          | Search by name, email, employee ID                               |
| Filter: Department  | **Tree dropdown** with hierarchical departments (expandable nodes). Selecting a parent auto-includes sub-departments. Shows path breadcrumb on selection (e.g., "Engineering / Backend"). |
| Filter: Location    | Dropdown with all predefined locations                           |
| Filter: Designation | Dropdown with all predefined designations                        |
| Filter: Group       | Dropdown with all predefined groups                              |
| Filter: Role        | Dropdown with all predefined roles                               |
| Filter: Status      | Toggle: Active / Inactive / All                                  |
| Employee table      | ID, Name, Email, Dept, Location, Designation, Group, Roles, Status |
| Sortable columns    | Click header to sort                                             |
| Pagination          | 25/50/100 per page                                               |
| Actions per row     | View, Edit, Deactivate/Reactivate, Archive                       |
| Bulk actions        | Import, Export buttons                                           |
| Add Employee button | Opens create employee form                                       |

### 4.2 Employee Create/Edit Form

| Section           | Fields                                                        |
| ----------------- | ------------------------------------------------------------- |
| Basic Information | Employee ID (required), Full Name, Email                      |
| Organization      | Department (**tree dropdown** — select any level: top-level, sub-dept, or team), Location (dropdown) |
| Position          | Designation (dropdown), Group (dropdown)                      |
| Roles             | Role assignment (multi-select checkboxes)                     |
| Reporting         | Reporting Manager (searchable dropdown, disabled for CXO)     |
| Dates             | Date of Joining (date picker)                                 |
| Actions           | Save, Cancel                                                  |

### 4.3 Bulk Import Screen

| Step               | Description                                         |
| ------------------ | --------------------------------------------------- |
| Step 1: Upload     | File upload area, download template link            |
| Step 2: Validation | Show validation results, errors with row numbers    |
| Step 3: Preview    | Show data to be imported (create/update counts)     |
| Step 4: Confirm    | Import button, cancel button                        |
| Step 5: Results    | Summary of imported, updated, failed with error log |

### 4.4 Master Data View Screens (Read-Only)

| Screen      | Elements                                          |
| ----------- | ------------------------------------------------- |
| Roles       | Role list with name, type, employee count         |
| Groups      | Group list with name, code, employee count        |
| Departments | **Department tree view** (expandable hierarchy) with name, code, level, employee count (including descendants), HOD name. Actions: Add Sub-department, Edit, Deactivate. Top-level "Add Department" button. Drag-and-drop to reorder within siblings. |
| Locations   | Location list with name, code, employee count     |
| Designations| Designation list with name, code, employee count  |

> **Note:** Groups are read-only (system-defined). Roles, Departments, Locations, and Designations are admin-editable. Departments support full tree CRUD (add sub-departments, move, reorder). See BR-19 (updated).

### 4.5 Organization Hierarchy Screen

| Element               | Description                                |
| --------------------- | ------------------------------------------ |
| Tree view             | Expandable/collapsible hierarchy           |
| Search                | Find employee in tree                      |
| Click on employee     | Show employee card with details            |
| Change Manager action | Quick action to reassign reporting manager |

---

## 5. Business Rules

### 5.1 Employee Rules

| Rule ID | Rule                                                                  |
| ------- | --------------------------------------------------------------------- |
| BR-01   | Employee ID is required and must be provided manually                 |
| BR-02   | Employee ID must be unique across all employees (active and inactive) |
| BR-03   | Email must be unique across all employees (active and inactive)       |
| BR-04   | All employees except CXO group must have a reporting manager          |
| BR-05   | Reporting manager must be an active employee                          |
| BR-06   | Circular reporting relationships are not allowed                      |
| BR-07   | Deactivated employees cannot log in                                   |
| BR-08   | Deactivated employees cannot be assigned as reviewers                 |
| BR-09   | Archive preserves all employee data and history                       |
| BR-10   | Archived employees cannot be restored (use deactivate for temporary)  |
| BR-11   | First HR_ADMIN is seeded via database during initial setup            |
| BR-12   | System must always have at least one active HR_ADMIN                  |

### 5.2 Role Rules (updated for Dynamic RBAC — see doc 06)

| Rule ID | Rule                                                                    |
| ------- | ----------------------------------------------------------------------- |
| BR-13   | Every employee must have the EMPLOYEE role (auto-assigned, cannot remove)|
| BR-14   | Employee can have additional roles (system or custom, zero or more)     |
| BR-15   | Only users with `settings.roles` permission can manage roles            |
| BR-16   | HR Admin can create custom roles via UI (doc 06, S35/S36)              |
| BR-17   | Role name must be unique (case-insensitive)                            |
| BR-18a  | System roles (HR_ADMIN, EMPLOYEE) cannot be deleted                    |
| BR-18b  | At least one employee must have the HR_ADMIN role at all times         |

### 5.3 Master Data Rules

| Rule ID | Rule                                              |
| ------- | ------------------------------------------------- |
| BR-18   | Groups are predefined (no CRUD via application — IC/TM/HOD/CXO are system-defined)   |
| BR-19   | Departments are admin-managed via UI — supports hierarchical tree: create, edit, add sub-department, reorder, deactivate. Deactivating a parent deactivates all descendants. Cannot deactivate if active employees exist in that department or any descendant. |
| BR-19a  | Department `path` (e.g., "Engineering/Backend") must be unique. Same name allowed at different levels (e.g., "Design" under Engineering and "Design" under Product). |
| BR-19b  | Moving a department to a new parent updates `path`, `path_codes`, and `level` for the department AND all descendants in a single transaction. |
| BR-20   | Locations are admin-managed via UI — create, edit, deactivate |
| BR-21   | Designations are admin-managed via UI — create, edit, deactivate |
| BR-22   | Groups only are managed via database/seed. All other master data (departments, locations, designations, reviewer types) are admin-editable via UI. |
| BR-23   | Master data names must be unique within category (departments: unique by `path`, others: unique by `name`) |

### 5.4 Bulk Import Rules

| Rule ID | Rule                                                      |
| ------- | --------------------------------------------------------- |
| BR-24   | Maximum 500 rows per import file                          |
| BR-25   | Email is the primary match key for updates                |
| BR-26   | Employee ID is required in CSV (not auto-generated)       |
| BR-27   | Roles cannot be assigned via bulk import                  |
| BR-28   | All master data references must exist before import       |

### 5.5 Department Head Rules

| Rule ID | Rule                                                                         |
| ------- | ---------------------------------------------------------------------------- |
| BR-29   | Only HOD or CXO group employees can be assigned as department heads          |
| BR-30   | One employee can be HOD of multiple departments (many-to-many)               |
| BR-31   | One department can have multiple HODs                                         |
| BR-32   | HOD-department mapping is independent of employee's own department            |
| BR-33   | Department head assignments are logged in audit trail                        |
| BR-34   | HOD dashboard scope is derived from `department_heads` table, not employee dept |

---

## 6. Edge Cases

| # | Scenario | Expected Behavior |
| --- | --- | --- |
| EC-01 | Admin deactivates an employee who is HOD of 3 departments | Warning shown: "This employee is HOD of 3 departments: [list]. Deactivating will remove their HOD dashboard access. Department head assignments will be preserved and can be reassigned." |
| EC-02 | Admin changes employee's group from HOD to IC | Warning: "This employee is assigned as department head for [N] departments. Changing group to IC will remove those assignments. Continue?" |
| EC-03 | Admin creates employee with duplicate email (case-insensitive) | Error: "An employee with email john.doe@motadata.com already exists." Email comparison is case-insensitive. |
| EC-04 | Bulk import has circular reporting managers | Import fails for affected rows: "Row 5: Circular reporting relationship detected. Employee A reports to B, but B reports to A." |
| EC-05 | Admin archives an employee who has direct reports | Block archive until direct reports are reassigned: "Cannot archive: 5 employees report to this person. Reassign their reporting manager first." |
| EC-06 | Admin changes reporting manager of an employee during active cycle | Warning: "Active cycle in progress. This change will NOT affect reviewer mappings in the current cycle. Mappings are fixed at cycle launch." |
| EC-07 | Bulk import CSV has more than 500 rows | Error before processing: "Maximum 500 rows per import. This file has 723 rows. Please split into multiple files." |
| EC-08 | Employee assigned to a role that is later deactivated | Employee loses permissions from that role on next token refresh. Warning logged. Admin notified. |
| EC-09 | Admin tries to assign department head to an IC-group employee | Error: "Only employees with HOD or CXO group can be assigned as department heads. [Employee Name] has group IC." |
| EC-10 | Two admins edit the same employee simultaneously | Optimistic locking: second save returns conflict error: "This employee was modified by another user. Please refresh and try again." |

---

## 7. Testing Considerations

### 7.1 Employee CRUD Tests

| Test Case | Description |
| --- | --- |
| Create with all required fields | Verify successful creation with proper audit trail |
| Create with duplicate email | Verify error: email uniqueness enforced |
| Create with duplicate employee_id | Verify error: ID uniqueness enforced |
| Update email to existing email | Verify error on save |
| Deactivate with pending cycle | Verify warning about active cycle participation |
| Deactivate last HR_ADMIN | Verify system prevents this action |
| Archive with direct reports | Verify block until reports reassigned |
| Reactivate and verify details | Verify admin can update details on reactivation |

### 7.2 Hierarchy Tests

| Test Case | Description |
| --- | --- |
| Set self as reporting manager | Verify error: no self-reporting |
| Create circular: A→B→C→A | Verify error detected at any depth |
| Change RM during active cycle | Verify warning shown, cycle not affected |
| CXO with reporting manager | Verify disabled/null for CXO group |
| Hierarchy tree rendering | Verify expandable tree with search works for 300+ employees |

### 7.3 Bulk Import Tests

| Test Case | Description |
| --- | --- |
| Valid CSV with 100 rows | Verify all created successfully |
| CSV with mix of new and existing | Verify creates and updates counted separately |
| CSV with invalid department name | Verify row-level error with row number |
| CSV exceeding 500 rows | Verify error before processing |
| CSV with missing required field | Verify row-level validation error |
| CSV with circular reporting managers | Verify detection and error reporting |

### 7.4 Department Head Tests

| Test Case | Description |
| --- | --- |
| Assign HOD to 3 departments | Verify all 3 appear in department_heads table |
| Remove HOD from one department | Verify remaining 2 still work |
| Assign IC-group employee as HOD | Verify error: group restriction |
| Deactivate employee who is HOD | Verify warning shown, assignments preserved |
| Change employee group from HOD to IC | Verify department head assignments removed with warning |
| Dashboard queries department_heads | Verify HOD dashboard shows correct departments |

---

**End of Document**
