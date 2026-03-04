# 360 Feedback Platform - User Management Module

**Version:** 2.0
**Date:** February 2026
**Author:** Om Vekariya
**Status:** Ready for Development

---

## 1. Overview

### 1.1 Purpose

This document defines the requirements for the User Management module of the 360 Feedback Platform. This module handles all employee data management operations performed by HR Admin after user authentication.

### 1.2 Scope

| In Scope                        | Out of Scope                     |
| ------------------------------- | -------------------------------- |
| Employee CRUD operations        | Authentication (handled by O365) |
| Bulk import/export              | Self-service profile updates     |
| Role assignment (multiple)      | Approval workflows               |
| Reporting hierarchy management  | Integration with external HRMS   |
| Master data management          | Automated data sync              |
|                                 | Employee self-registration       |
|                                 | Peer group management            |
|                                 | Competency assignment to users   |

### 1.3 Authentication Context

- **Authentication Provider:** Microsoft Office 365
- **Authentication Method:** OAuth 2.0 / SSO
- **Assumption:** User is already authenticated via Office 365 before accessing this module
- **Email Matching:** Employee email in system must match Office 365 email for successful login

---

## 2. User Roles & Permissions

### 2.1 System Roles

| Role       | Access Level                    | Description                          |
| ---------- | ------------------------------- | ------------------------------------ |
| HR_ADMIN   | Full access (CRUD all entities) | User Management module full access   |
| CXO        | View only (organization-wide)   | Can view all employee data           |
| HOD        | View own department only        | Can view department employee data    |
| TM         | View own team only              | Can view direct reports data         |
| IC         | No access                       | Cannot access User Management module |

> **Note:** An employee can have multiple roles assigned. For example, a Team Manager in HR department can have both TM and HR_ADMIN roles.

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
| email                | String (Email)       | Yes      | Yes      | Must match O365 email for login    |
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
| email                   | Yes      | Match key for updates; must match O365      |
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

### 3.3 Role (Predefined/Read-Only)

#### 3.3.1 Role Data Model

| Field       | Type    | Required | Description                              |
| ----------- | ------- | -------- | ---------------------------------------- |
| role_id     | String  | Yes      | Unique identifier                        |
| role_name   | String  | Yes      | Role name                                |
| role_type   | Enum    | Yes      | ORG (organizational) / SYSTEM (portal)   |
| description | String  | No       | Role description                         |
| is_active   | Boolean | Yes      | Active status                            |

#### 3.3.2 Role Requirements

| ID    | Requirement                                      | Priority  |
| ----- | ------------------------------------------------ | --------- |
| UM-81 | Roles shall be predefined in the system          | Must Have |
| UM-82 | Admin shall view list of all available roles     | Must Have |
| UM-83 | Admin shall view employees with a specific role  | Must Have |
| UM-84 | Admin shall NOT create/update/delete roles       | Must Have |
| UM-85 | Roles shall be managed via database/config only  | Must Have |

#### 3.3.3 Predefined Roles

| ID   | Name     | Type   | Description                           |
| ---- | -------- | ------ | ------------------------------------- |
| R001 | IC       | ORG    | Individual Contributor                |
| R002 | TM       | ORG    | Team Manager                          |
| R003 | HOD      | ORG    | Head of Department                    |
| R004 | CXO      | ORG    | C-Level Executive                     |
| R005 | HR_ADMIN | SYSTEM | HR Administrator (User Mgmt access)   |

> **Role Assignment Rules:**
> - Employee must have exactly ONE organizational role (IC, TM, HOD, or CXO)
> - Employee can have ZERO or MORE system roles (HR_ADMIN, etc.)
> - Example: An employee can be TM (org role) + HR_ADMIN (system role)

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
| department_id   | String  | Yes      | Unique identifier     |
| department_name | String  | Yes      | Department name       |
| department_code | String  | No       | Short code (ENG, PRD) |
| is_active       | Boolean | Yes      | Active status         |

#### 3.5.2 Department Requirements

| ID    | Requirement                                           | Priority  |
| ----- | ----------------------------------------------------- | --------- |
| UM-91 | Departments shall be predefined in the system         | Must Have |
| UM-92 | Admin shall view list of all available departments    | Must Have |
| UM-93 | Admin shall view employees in a specific department   | Must Have |
| UM-94 | Admin shall NOT create/update/delete departments      | Must Have |
| UM-95 | Departments shall be managed via database/config only | Must Have |

#### 3.5.3 Predefined Departments

| ID   | Name        | Code |
| ---- | ----------- | ---- |
| D001 | Engineering | ENG  |
| D002 | Product     | PRD  |
| D003 | Sales       | SAL  |
| D004 | Marketing   | MKT  |
| D005 | Support     | SUP  |
| D006 | HR & Admin  | HRA  |
| D007 | Finance     | FIN  |
| D008 | Operations  | OPS  |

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

---

## 4. User Interface Requirements

### 4.1 Employee List Screen

| Element             | Description                                                      |
| ------------------- | ---------------------------------------------------------------- |
| Search bar          | Search by name, email, employee ID                               |
| Filter: Department  | Dropdown with all predefined departments                         |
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
| Organization      | Department (dropdown), Location (dropdown)                    |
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
| Departments | Department list with name, code, employee count   |
| Locations   | Location list with name, code, employee count     |
| Designations| Designation list with name, code, employee count  |

> **Note:** All master data screens are read-only. No Add/Edit/Delete buttons.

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

### 5.2 Role Rules

| Rule ID | Rule                                                          |
| ------- | ------------------------------------------------------------- |
| BR-13   | Employee must have exactly ONE organizational role            |
| BR-14   | Employee can have ZERO or MORE system roles                   |
| BR-15   | Only HR_ADMIN can assign/remove roles                         |
| BR-16   | Roles are predefined (no CRUD via application)                |
| BR-17   | Role name must be unique                                      |

### 5.3 Master Data Rules

| Rule ID | Rule                                              |
| ------- | ------------------------------------------------- |
| BR-18   | Groups are predefined (no CRUD via application)   |
| BR-19   | Departments are predefined (no CRUD via app)      |
| BR-20   | Locations are predefined (no CRUD via app)        |
| BR-21   | Designations are predefined (no CRUD via app)     |
| BR-22   | All master data managed via database/config only  |
| BR-23   | Master data names must be unique within category  |

### 5.4 Bulk Import Rules

| Rule ID | Rule                                                      |
| ------- | --------------------------------------------------------- |
| BR-24   | Maximum 500 rows per import file                          |
| BR-25   | Email is the primary match key for updates                |
| BR-26   | Employee ID is required in CSV (not auto-generated)       |
| BR-27   | Roles cannot be assigned via bulk import                  |
| BR-28   | All master data references must exist before import       |

---

**End of Document**
