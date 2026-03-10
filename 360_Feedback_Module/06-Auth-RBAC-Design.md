# Authentication & Dynamic RBAC Module - Detailed Design Document

**Version:** 1.0
**Date:** March 2026
**Parent Document:** 01-Product-Requirements-Document.md, 02-End-to-End-Product-Map.md
**Related:** 02-User-Management-Module.md (employees must exist before login)
**Status:** Ready for Engineering Review

---

## 1. Module Overview

### 1.1 Purpose

This document defines the **complete authentication flow, session management, and dynamic role-based access control (RBAC)** system for the 360 Feedback Platform. It covers how employees log in (Email OTP in Phase 1, O365 SSO in Phase 2), how JWT tokens are issued and managed, how permissions are modeled and enforced, and how HR Admin manages roles and permissions through the UI.

### 1.2 Key Design Decisions

| Decision | Detail | Rationale |
| --- | --- | --- |
| Email OTP in Phase 1 | Employee enters company email → receives 6-digit OTP → enters OTP → JWT issued. No password, no SSO. | Simplest auth that works. Zero external dependency. O365 SSO deferred to Phase 2 to reduce initial scope. |
| Employee must be pre-registered | Only employees already in the DB (created by HR Admin) can request an OTP. Unknown emails are rejected. | Prevents unauthorized access. HR Admin controls who can log in by managing employee records. |
| Dynamic RBAC (not hardcoded) | Permissions are granular (`module.action` level). HR Admin can create custom roles and assign any combination of permissions. | Future-proof. Avoids code changes when permission requirements evolve. Supports flexible org structures. |
| Role vs Group separation | Roles = platform-level RBAC (what you CAN DO). Groups = cycle-level classification (IC/TM/HOD/CXO — determines question templates, dashboard views). | One controls capability, the other controls 360 feedback experience. An IC-group employee can have HR_ADMIN role. |
| JWT with permissions array | JWT claims include `permissions[]` alongside `roles[]` and `group`. Frontend uses `permissions[]` for route guards and UI element visibility. | Avoids additional API calls to check permissions. Frontend can instantly decide what to show/hide. |
| System roles are immutable | Pre-seeded roles (HR_ADMIN, EMPLOYEE) cannot be deleted or have their core permissions removed. Custom roles are fully configurable. | Guarantees the platform always has baseline access control. Prevents accidental lockout. |
| OTP via SMTP only (Phase 1) | OTP delivered via company SMTP server. No SMS, no push notification. | Email is available to all employees. SMTP is simple to configure. SMS adds cost and complexity. |

### 1.3 Scope

| In Scope | Out of Scope |
| --- | --- |
| Email OTP login flow (request, verify, error handling) | O365 OAuth 2.0 SSO (Phase 2) |
| OTP generation, delivery (SMTP), expiry, rate limiting | SMS/push OTP delivery |
| JWT access token + refresh token strategy | Multi-factor authentication (MFA) |
| Session management (login, refresh, logout) | Social login (Google, GitHub) |
| Dynamic permission model (`module.action`) | IP-based access restrictions |
| Role CRUD (system + custom roles) | Organizational unit-based permissions |
| Permission assignment UI (S35, S36) | API key authentication |
| Permission enforcement middleware (`RequirePermission`) | Fine-grained row-level security |
| Audit trail for auth events | Password-based authentication |
| Error handling and security hardening | Session impersonation |

### 1.4 Dependencies

| Module | Dependency | Detail |
| --- | --- | --- |
| User Management (doc 02) | Employee records | Employee must exist with valid email and `is_active = true` before they can request an OTP |
| Email/SMTP Service | OTP delivery | SMTP configuration must be in place for OTP emails |
| Frontend Routing | Route guards | Frontend reads JWT `permissions[]` to decide which routes and UI elements are accessible |
| All Modules | Permission enforcement | Every API endpoint is protected by `RequirePermission("module.action")` middleware |

---

## 2. Authentication Flow — Email OTP (Phase 1)

### 2.1 Flow Overview

```
Employee enters company email on Login Page (S01)
    ↓
System checks: does this email exist in `employees` table with is_active = true?
    ↓ YES                                          ↓ NO
Generate 6-digit OTP                    Show error: "Email not found.
Store in `otp_codes` table              Contact your HR administrator."
Send OTP via SMTP email
Redirect to OTP Verify Page (S02)
    ↓
Employee enters 6-digit OTP
    ↓
System validates: correct code + not expired + not exceeded max attempts
    ↓ VALID                                        ↓ INVALID
Generate JWT (access + refresh)         Show error with remaining attempts
Set httpOnly cookies                    or "OTP expired, request a new one"
Redirect to Dashboard                  or "Too many attempts, wait X min"
    ↓
Employee is logged in
```

### 2.2 OTP Generation & Delivery

#### 2.2.1 OTP Generation Rules

| Attribute | Value | Notes |
| --- | --- | --- |
| Format | 6-digit numeric | 000000–999999 (leading zeros preserved) |
| Generation | Cryptographically random (`crypto/rand`) | NOT `math/rand` — must be unpredictable |
| Uniqueness | Not required to be globally unique | Same OTP could be issued to different users at different times |
| Storage | Hashed (bcrypt or SHA-256 with salt) in `otp_codes` table | Never stored in plaintext. Prevents DB leak from exposing valid OTPs. |
| Expiry | 5 minutes from generation | Configurable via `system_settings` table (key: `otp_expiry_minutes`) — admin-editable at runtime |
| Single use | OTP is invalidated after successful verification | Cannot be reused even if within expiry window |
| Supersession | New OTP request invalidates all previous unexpired OTPs for that email | Only the latest OTP is valid |

#### 2.2.2 OTP Data Model

```sql
CREATE TABLE otp_codes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employees(id),
    email           VARCHAR(255) NOT NULL,
    otp_hash        VARCHAR(255) NOT NULL,       -- bcrypt hash of the 6-digit code
    expires_at      TIMESTAMPTZ NOT NULL,         -- generation_time + 5 minutes
    attempts        INT NOT NULL DEFAULT 0,       -- verification attempts against this OTP
    max_attempts    INT NOT NULL DEFAULT 3,       -- max allowed verification attempts
    is_used         BOOLEAN NOT NULL DEFAULT FALSE, -- true after successful verification
    is_invalidated  BOOLEAN NOT NULL DEFAULT FALSE, -- true when superseded by newer OTP
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ip_address      INET,                          -- IP that requested the OTP
    user_agent      TEXT                           -- browser user agent
);

CREATE INDEX idx_otp_codes_email ON otp_codes(email, created_at DESC);
CREATE INDEX idx_otp_codes_employee ON otp_codes(employee_id);
```

#### 2.2.3 OTP Email Template

| Attribute | Content |
| --- | --- |
| Subject | `Your 360 Feedback Login Code: {OTP}` |
| From | `noreply@{company-domain}` (configurable) |
| Body (plain text) | `Your one-time login code is: {OTP}\n\nThis code expires in 5 minutes.\nIf you did not request this code, please ignore this email.\n\nDo not share this code with anyone.` |
| Body (HTML) | Styled template with OTP in large monospace font, expiry notice, security warning |
| Priority | High |

#### 2.2.4 SMTP Configuration

```go
type SMTPConfig struct {
    Host        string // e.g., "smtp.company.com"
    Port        int    // e.g., 587
    Username    string // SMTP auth username
    Password    string // SMTP auth password (from env/secret)
    FromEmail   string // e.g., "noreply@motadata.com"
    FromName    string // e.g., "360 Feedback Platform"
    UseTLS      bool   // true for STARTTLS
    MaxRetries  int    // e.g., 3 (retry on transient SMTP failure)
    TimeoutSecs int    // e.g., 10
}
```

### 2.3 Rate Limiting

#### 2.3.1 OTP Request Rate Limits

| Limit | Value | Window | Action on Exceed |
| --- | --- | --- | --- |
| Per email | 5 OTP requests | Per hour (rolling) | "Too many OTP requests. Please try again in {X} minutes." |
| Per IP | 20 OTP requests | Per hour (rolling) | "Too many requests from this location. Please try again later." |
| Global | 200 OTP requests | Per minute | Circuit breaker: temporary 429 for all OTP requests |

#### 2.3.2 OTP Verification Rate Limits

| Limit | Value | Action on Exceed |
| --- | --- | --- |
| Per OTP code | 3 verification attempts | OTP is permanently invalidated. User must request a new one. |
| Per email (failed verifications) | 10 failed attempts per hour | Account temporarily locked for 15 minutes. "Too many failed attempts. Please try again in 15 minutes." |
| Per IP (failed verifications) | 30 failed attempts per hour | IP temporarily blocked for 30 minutes |

#### 2.3.3 Implementation Notes

- Rate limiting uses in-memory store (Go `sync.Map` or similar) for Phase 1
- Future: Redis-based rate limiting for multi-instance deployment
- All rate limit counters reset on successful login
- Rate limit state is NOT persisted across server restarts (acceptable for Phase 1)

### 2.4 Login Page (S01)

#### 2.4.1 UI Specification

```
┌──────────────────────────────────────────────────────────────────────┐
│                                                                      │
│                    ┌─────────────────────┐                           │
│                    │    [Company Logo]    │                           │
│                    │                     │                           │
│                    │ 360 Feedback Platform│                           │
│                    └─────────────────────┘                           │
│                                                                      │
│               Sign in with your company email                        │
│                                                                      │
│               Email Address                                          │
│               ┌──────────────────────────────┐                      │
│               │ you@motadata.com             │                      │
│               └──────────────────────────────┘                      │
│                                                                      │
│               ┌──────────────────────────────┐                      │
│               │     Request Login Code       │                      │
│               └──────────────────────────────┘                      │
│                                                                      │
│               Need access? Contact your HR team.                     │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

#### 2.4.2 Field Validation

| Field | Validation | Error Message |
| --- | --- | --- |
| Email | Required | "Email address is required" |
| Email | Valid email format (RFC 5322) | "Please enter a valid email address" |
| Email | Max 255 characters | "Email address is too long" |

#### 2.4.3 Behavior

| Action | Behavior |
| --- | --- |
| Submit | Disable button, show spinner: "Sending login code..." |
| Success (200) | Navigate to `/login/verify?email={email}` (email passed via state, NOT URL for security) |
| Email not found (404) | Show inline error: "No account found for this email. Contact your HR administrator to get registered." |
| Employee inactive (403) | Show inline error: "Your account is inactive. Contact your HR administrator." |
| Rate limited (429) | Show inline error: "Too many requests. Please wait {X} minutes before trying again." |
| SMTP failure (500) | Show inline error: "Unable to send login code. Please try again in a moment." |
| Network error | Show inline error: "Unable to connect. Check your internet connection." |

#### 2.4.4 UX Details

- Email field has `autofocus` on page load
- Enter key submits the form
- Email is trimmed and lowercased before submission
- On `?expired=true` query param (S03 redirect), show banner: "Your session has expired. Please sign in again."
- No "Remember me" checkbox (OTP is single-use anyway)
- Footer: "Need access? Contact your HR team."

#### 2.4.5 API

```
POST /api/v1/auth/otp/request

Request:
{
    "email": "john.doe@motadata.com"
}

Response (200 - Success):
{
    "message": "OTP sent to your email",
    "expires_in_seconds": 300,
    "masked_email": "j***e@motadata.com"
}

Response (404 - Email not found):
{
    "error": "AUTH_1001",
    "message": "No account found for this email"
}

Response (403 - Inactive):
{
    "error": "AUTH_1002",
    "message": "Account is inactive"
}

Response (429 - Rate limited):
{
    "error": "AUTH_1004",
    "message": "Too many OTP requests",
    "retry_after_seconds": 600
}
```

### 2.5 OTP Verification Page (S02)

#### 2.5.1 UI Specification

```
┌──────────────────────────────────────────────────────────────────────┐
│                                                                      │
│                    ┌─────────────────────┐                           │
│                    │    [Company Logo]    │                           │
│                    │                     │                           │
│                    │ 360 Feedback Platform│                           │
│                    └─────────────────────┘                           │
│                                                                      │
│               Enter the 6-digit code sent to                         │
│               j***e@motadata.com                                     │
│                                                                      │
│               ┌───┐ ┌───┐ ┌───┐  ┌───┐ ┌───┐ ┌───┐                │
│               │ _ │ │ _ │ │ _ │  │ _ │ │ _ │ │ _ │                │
│               └───┘ └───┘ └───┘  └───┘ └───┘ └───┘                │
│                                                                      │
│               Code expires in 4:32                                   │
│                                                                      │
│               ┌──────────────────────────────┐                      │
│               │        Verify Code           │                      │
│               └──────────────────────────────┘                      │
│                                                                      │
│               Didn't receive the code? [Resend Code]                │
│               [← Use a different email]                              │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

#### 2.5.2 OTP Input Behavior

| Aspect | Behavior |
| --- | --- |
| Input format | 6 individual digit inputs (antd `<Input.OTP>` or custom) |
| Auto-advance | Entering a digit auto-focuses the next input |
| Paste support | Pasting a 6-digit code fills all 6 inputs |
| Backspace | Deletes current digit and moves focus to previous input |
| Auto-submit | Form auto-submits when all 6 digits are entered |
| Input filter | Only digits (0-9) accepted. Letters and symbols are ignored. |
| Keyboard | Number keys and numpad both work |

#### 2.5.3 Countdown Timer

- Shows remaining time in `M:SS` format (e.g., "4:32")
- Starts at 5:00 (or configured OTP expiry)
- Timer is frontend-only (visual aid). Actual expiry is validated server-side.
- When timer reaches 0:00: show "Code expired. [Request a new code]"
- Timer is RED when under 1 minute

#### 2.5.4 Behavior

| Action | Behavior |
| --- | --- |
| Submit (auto or manual) | Disable inputs, show spinner: "Verifying..." |
| Success (200) | Store tokens in httpOnly cookies (set by server), redirect to dashboard |
| Wrong OTP (401) | Show error: "Invalid code. {N} attempts remaining." Shake animation on inputs. Clear inputs. |
| OTP expired (410) | Show error: "Code has expired. Please request a new one." Show "Resend Code" prominently. |
| Max attempts exceeded (429) | Show error: "Too many failed attempts. Please request a new code." Disable inputs. |
| Account locked (423) | Show error: "Account temporarily locked due to too many failed attempts. Please try again in {X} minutes." |
| Resend Code | Calls OTP request API again. Shows: "New code sent!" Resets timer. |
| Use different email | Navigate back to `/login` (S01) |

#### 2.5.5 API

```
POST /api/v1/auth/otp/verify

Request:
{
    "email": "john.doe@motadata.com",
    "otp": "482951"
}

Response (200 - Success):
{
    "access_token": "eyJhbG...",    -- also set as httpOnly cookie
    "refresh_token": "eyJhbG...",   -- also set as httpOnly cookie
    "expires_in": 900,
    "user": {
        "id": "uuid",
        "email": "john.doe@motadata.com",
        "full_name": "John Doe",
        "group": "IC",
        "roles": ["EMPLOYEE"],
        "permissions": ["dashboard.view_own", "feedback.submit", ...]
    }
}

Response (401 - Invalid OTP):
{
    "error": "AUTH_1005",
    "message": "Invalid code",
    "remaining_attempts": 2
}

Response (410 - Expired):
{
    "error": "AUTH_1006",
    "message": "Code has expired"
}

Response (429 - Too many attempts):
{
    "error": "AUTH_1007",
    "message": "Too many failed attempts",
    "retry_after_seconds": 900
}
```

### 2.6 Session Expired Page (S03)

When a refresh token fails (expired or invalidated), the user is redirected to:

```
/login?expired=true
```

The Login Page (S01) detects this query parameter and shows a banner:

```
┌──────────────────────────────────────────────────────────────────┐
│ ⚠ Your session has expired. Please sign in again.               │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3. JWT Strategy & Session Management

### 3.1 Token Design

| Token | Type | Lifetime | Storage | Purpose |
| --- | --- | --- | --- | --- |
| Access Token | JWT (signed, not encrypted) | 15 minutes | httpOnly, Secure, SameSite=Strict cookie | Authenticates API requests |
| Refresh Token | JWT or opaque token | 7 days | httpOnly, Secure, SameSite=Strict cookie | Obtains new access tokens without re-login |

#### 3.1.1 Access Token Claims (JWT)

```json
{
    "sub": "employee-uuid",
    "email": "john.doe@motadata.com",
    "full_name": "John Doe",
    "group": "IC",
    "roles": ["EMPLOYEE", "HR_ADMIN"],
    "permissions": [
        "dashboard.view_own",
        "employees.read",
        "employees.create",
        "employees.update",
        "cycles.read",
        "cycles.create",
        "cycles.launch",
        "feedback.submit"
    ],
    "department_id": "dept-uuid",
    "iat": 1709500000,
    "exp": 1709500900,
    "jti": "unique-token-id"
}
```

**Claim Details:**

| Claim | Type | Description |
| --- | --- | --- |
| `sub` | UUID string | Employee ID (primary identifier) |
| `email` | string | Employee email |
| `full_name` | string | Display name |
| `group` | string | Cycle-level group: IC, TM, HOD, CXO |
| `roles` | string[] | Role names assigned to this employee |
| `permissions` | string[] | Flat list of all permissions from all assigned roles |
| `department_id` | UUID string | Employee's department (for scoped queries) |
| `iat` | number | Issued at (Unix timestamp) |
| `exp` | number | Expiry (Unix timestamp) |
| `jti` | string | Unique token ID (for revocation tracking) |

#### 3.1.2 Refresh Token

| Attribute | Value |
| --- | --- |
| Format | Opaque random string (64 chars) or JWT |
| Storage (server) | `refresh_tokens` table with employee_id, token_hash, expires_at, device_info |
| Rotation | On each refresh, old token is invalidated and new pair (access + refresh) is issued |
| Revocation | On logout, refresh token is deleted from DB |
| Family tracking | If a revoked refresh token is used, ALL tokens for that employee are invalidated (stolen token detection) |

#### 3.1.3 Refresh Token Data Model

```sql
CREATE TABLE refresh_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id     UUID NOT NULL REFERENCES employees(id),
    token_hash      VARCHAR(255) NOT NULL,
    expires_at      TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    revoked_at      TIMESTAMPTZ,
    ip_address      INET,
    user_agent      TEXT,
    family_id       UUID NOT NULL  -- groups tokens from the same login session
);

CREATE INDEX idx_refresh_tokens_employee ON refresh_tokens(employee_id);
CREATE INDEX idx_refresh_tokens_hash ON refresh_tokens(token_hash);
CREATE INDEX idx_refresh_tokens_family ON refresh_tokens(family_id);
```

### 3.2 Token Lifecycle

```
Login (OTP verified)
    ↓
Server generates:
    - Access token (JWT, 15 min)
    - Refresh token (opaque, 7 days)
    - Both set as httpOnly cookies
    ↓
Frontend makes API requests with access token (auto-attached via cookie)
    ↓
Access token expires (after 15 min)
    ↓
Frontend receives 401 from API
    ↓
Frontend calls POST /api/v1/auth/refresh (refresh token sent automatically via cookie)
    ↓ Success                                      ↓ Failure (refresh expired/revoked)
New access + refresh tokens                    Redirect to /login?expired=true
Old refresh token invalidated                  Clear all cookies
    ↓
Continue API requests with new access token
```

### 3.3 Token Refresh

```
POST /api/v1/auth/refresh

Request: (no body — refresh token sent via httpOnly cookie)

Response (200):
{
    "access_token": "eyJhbG...",     -- new access token (also set as cookie)
    "refresh_token": "new-refresh",  -- new refresh token (also set as cookie)
    "expires_in": 900
}

Response (401 - Invalid/expired refresh token):
{
    "error": "AUTH_1003",
    "message": "Session expired"
}
```

**Frontend Token Refresh Strategy:**

| Aspect | Implementation |
| --- | --- |
| Trigger | HTTP 401 response from any API call |
| Queue | While refreshing, queue all other API calls. After refresh, retry queued calls. |
| Concurrency | Only one refresh request at a time (mutex/lock). Concurrent 401s share the same refresh. |
| Failure | If refresh fails, clear auth state and redirect to `/login?expired=true` |
| Proactive | Optionally: refresh when access token has < 2 minutes remaining (avoids user-visible delays) |

### 3.4 Logout

```
POST /api/v1/auth/logout

Request: (no body — tokens sent via httpOnly cookies)

Response (200):
{
    "message": "Logged out successfully"
}

Server-side:
1. Revoke the refresh token (mark revoked_at in DB)
2. Clear access_token and refresh_token cookies (set expired)
3. Log audit event: "User logged out"

Client-side:
1. Clear Zustand auth store
2. Clear any cached user data
3. Redirect to /login
```

### 3.5 Security Considerations

| Concern | Mitigation |
| --- | --- |
| Token theft | httpOnly cookies prevent JavaScript access. Secure flag ensures HTTPS only. SameSite=Strict prevents CSRF. |
| Refresh token theft | Token rotation: each refresh issues a new token and invalidates the old one. Stolen token detection via family tracking. |
| OTP brute force | 3 attempts per OTP, 10 failed verifications per hour per email, IP-based limits |
| Email enumeration | Same error message timing for existing vs non-existing emails (constant-time response). However, the error MESSAGE does differentiate (see S01 behavior) — this is a conscious UX tradeoff. |
| Session fixation | New session (new tokens) created on every successful login |
| Token signing | HMAC-SHA256 (HS256) with strong secret key (≥256 bits). Key rotation supported. |
| Cookie scope | Path: `/`, Domain: app domain only, httpOnly: true, Secure: true, SameSite: Strict |

### 3.6 Auth Event Audit Trail

All authentication events are logged in `auth_audit_log`:

```sql
CREATE TABLE auth_audit_log (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id UUID REFERENCES employees(id),  -- NULL for failed lookups
    email       VARCHAR(255) NOT NULL,
    event_type  VARCHAR(50) NOT NULL,
    ip_address  INET,
    user_agent  TEXT,
    metadata    JSONB,                           -- additional context
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_auth_audit_employee ON auth_audit_log(employee_id, created_at DESC);
CREATE INDEX idx_auth_audit_email ON auth_audit_log(email, created_at DESC);
```

| Event Type | When | Metadata |
| --- | --- | --- |
| `OTP_REQUESTED` | OTP request received | `{ "otp_id": "...", "rate_limit_remaining": 4 }` |
| `OTP_SENT` | OTP email successfully sent | `{ "otp_id": "..." }` |
| `OTP_SEND_FAILED` | SMTP failure | `{ "error": "connection timeout" }` |
| `OTP_VERIFIED` | Successful OTP verification | `{ "otp_id": "..." }` |
| `OTP_FAILED` | Wrong OTP entered | `{ "otp_id": "...", "attempts": 2 }` |
| `OTP_EXPIRED` | Expired OTP used | `{ "otp_id": "..." }` |
| `LOGIN_SUCCESS` | JWT tokens issued | `{ "token_family": "..." }` |
| `TOKEN_REFRESHED` | Access token refreshed | `{ "family_id": "..." }` |
| `LOGOUT` | User logged out | `{ "family_id": "..." }` |
| `RATE_LIMITED` | Rate limit exceeded | `{ "limit_type": "per_email", "retry_after": 600 }` |
| `ACCOUNT_LOCKED` | Too many failed attempts | `{ "lock_duration_minutes": 15 }` |
| `EMAIL_NOT_FOUND` | Login attempt with unknown email | `{}` |
| `ACCOUNT_INACTIVE` | Login attempt with inactive account | `{}` |

---

## 4. Dynamic RBAC System

### 4.1 Permission Model

Permissions follow the `module.action` pattern. Each permission represents a specific capability in the platform.

#### 4.1.1 Permission Registry

| Module | Permission | Description |
| --- | --- | --- |
| **employees** | `employees.create` | Create new employee records |
| | `employees.read` | View employee list and details |
| | `employees.update` | Edit employee information |
| | `employees.deactivate` | Deactivate employee accounts |
| | `employees.archive` | Archive employee records (irreversible) |
| | `employees.import` | Bulk import employees via CSV |
| | `employees.export` | Export employee data to CSV |
| **cycles** | `cycles.create` | Create new review cycles |
| | `cycles.read` | View cycle list and details |
| | `cycles.update` | Edit cycle configuration |
| | `cycles.launch` | Launch a configured cycle |
| | `cycles.close` | Manually close form filling |
| | `cycles.publish` | Publish cycle results |
| **masters** | `masters.competencies` | CRUD competency master data |
| | `masters.rating_scales` | CRUD rating scale master data |
| | `masters.question_templates` | CRUD question template master data |
| | `masters.mapping_templates` | CRUD reviewer mapping template master data |
| | `masters.departments` | CRUD department hierarchy (create sub-departments, edit, reorder, deactivate) |
| | `masters.locations` | CRUD location master data |
| | `masters.designations` | CRUD designation master data |
| | `masters.reviewer_types` | CRUD reviewer type master data (add custom types beyond system defaults) |
| **feedback** | `feedback.submit` | Submit own feedback forms (self + colleague) |
| | `feedback.view_own` | View own feedback results |
| | `feedback.fill_on_behalf` | Fill feedback on behalf of another reviewer |
| | `feedback.reopen` | Reopen submitted feedback forms |
| **hr_review** | `hr_review.view` | View HR review dashboard |
| | `hr_review.adjust` | Make rating adjustments (exclude, override, DNC) |
| **dashboard** | `dashboard.view_own` | View own dashboard (IC-level) |
| | `dashboard.view_team` | View team dashboard (TM-level) |
| | `dashboard.view_department` | View department dashboard (HOD-level) |
| | `dashboard.view_org` | View organization-wide dashboard (CXO/Admin-level) |
| **reports** | `reports.generate` | Generate PDF reports |
| | `reports.export_csv` | Export data to CSV |
| | `reports.view_historical` | View historical trends |
| | `reports.comparison` | Use comparison tools |
| **settings** | `settings.roles` | Manage roles (CRUD) |
| | `settings.permissions` | Assign/revoke permissions to roles |
| | `settings.department_heads` | Manage HOD-department assignments |
| | `settings.system_settings` | Manage org-level configuration (timezone, OTP expiry, JWT TTLs, etc.) |

#### 4.1.2 Permission Data Model

```sql
CREATE TABLE permissions (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code        VARCHAR(100) NOT NULL UNIQUE,  -- e.g., "employees.create"
    module      VARCHAR(50) NOT NULL,           -- e.g., "employees"
    action      VARCHAR(50) NOT NULL,           -- e.g., "create"
    description VARCHAR(500),
    is_system   BOOLEAN NOT NULL DEFAULT FALSE, -- true for built-in permissions
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE roles (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(100) NOT NULL UNIQUE,
    description VARCHAR(500),
    is_system   BOOLEAN NOT NULL DEFAULT FALSE, -- true for HR_ADMIN, EMPLOYEE
    is_active   BOOLEAN NOT NULL DEFAULT TRUE,
    created_by  UUID REFERENCES employees(id),
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by  UUID REFERENCES employees(id)
);

CREATE TABLE role_permissions (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    role_id       UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,
    granted_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    granted_by    UUID REFERENCES employees(id),
    UNIQUE(role_id, permission_id)
);

CREATE TABLE employee_roles (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id UUID NOT NULL REFERENCES employees(id) ON DELETE CASCADE,
    role_id     UUID NOT NULL REFERENCES roles(id),
    assigned_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    assigned_by UUID REFERENCES employees(id),
    UNIQUE(employee_id, role_id)
);

CREATE INDEX idx_role_permissions_role ON role_permissions(role_id);
CREATE INDEX idx_employee_roles_employee ON employee_roles(employee_id);
CREATE INDEX idx_employee_roles_role ON employee_roles(role_id);
```

### 4.2 System Roles (Pre-seeded, Immutable)

These roles are created during database initialization and CANNOT be deleted.

#### 4.2.1 HR_ADMIN Role

| Attribute | Value |
| --- | --- |
| Name | HR_ADMIN |
| Description | Full platform administrator with all permissions |
| Is System | true |
| Can Delete | No |
| Can Modify Permissions | Core permissions cannot be removed. Additional permissions can be added. |

**Default Permissions:** ALL permissions in the system.

#### 4.2.2 EMPLOYEE Role

| Attribute | Value |
| --- | --- |
| Name | EMPLOYEE |
| Description | Base role for all employees. Provides feedback submission and own dashboard access. |
| Is System | true |
| Can Delete | No |
| Can Modify Permissions | Core permissions cannot be removed. Additional permissions can be added. |

**Default Permissions:**

- `feedback.submit`
- `feedback.view_own`
- `dashboard.view_own`

#### 4.2.3 System Role Rules

| Rule | Detail |
| --- | --- |
| Cannot delete system roles | Attempting to delete HR_ADMIN or EMPLOYEE returns error |
| Cannot remove core permissions | System roles have a set of core permissions that cannot be removed. Additional permissions can be added. |
| At least one HR_ADMIN | System prevents removing the HR_ADMIN role from the last HR Admin employee |
| All employees get EMPLOYEE role | Every employee automatically gets the EMPLOYEE role on creation. It cannot be removed. |
| HR_ADMIN gets all new permissions | When new permissions are registered (e.g., new module added), they are automatically granted to the HR_ADMIN role |

### 4.3 Custom Roles

HR Admin can create custom roles to model any permission combination the organization needs.

#### 4.3.1 Custom Role Examples

| Role Name | Use Case | Permissions |
| --- | --- | --- |
| HR Coordinator | Helps HR Admin with employee management but cannot launch cycles | `employees.*`, `masters.*`, `cycles.read` |
| Cycle Manager | Can create and manage cycles but not employee data | `cycles.*`, `masters.*`, `feedback.fill_on_behalf`, `feedback.reopen` |
| Report Viewer | Can view org-wide dashboards and generate reports but cannot modify anything | `dashboard.view_org`, `reports.*` |
| HOD Plus | HOD-level dashboard access + ability to view org-wide data | `dashboard.view_department`, `dashboard.view_org`, `reports.generate` |

#### 4.3.2 Custom Role Rules

| Rule | Detail |
| --- | --- |
| Unique name | Role name must be unique (case-insensitive) |
| Naming constraints | 3-100 characters, alphanumeric + spaces + hyphens + underscores |
| At least one permission | A role must have at least one permission assigned |
| Can be deactivated | Deactivated roles stop granting permissions to assigned employees |
| Deactivation warning | If employees are assigned to this role, show warning with count before deactivation |
| Can be deleted | Only if no employees are currently assigned. Otherwise, must deactivate first. |
| Audit trail | All role changes (create, update permissions, deactivate, delete) are logged |

### 4.4 Permission Resolution

When a user logs in, the system computes their effective permissions:

```
Effective Permissions = UNION of all permissions from all active roles assigned to the employee

Example:
    Employee has roles: [EMPLOYEE, Cycle Manager]

    EMPLOYEE grants: [feedback.submit, feedback.view_own, dashboard.view_own]
    Cycle Manager grants: [cycles.*, masters.*, feedback.fill_on_behalf, feedback.reopen]

    Effective Permissions = [
        feedback.submit, feedback.view_own, dashboard.view_own,
        cycles.create, cycles.read, cycles.update, cycles.launch, cycles.close, cycles.publish,
        masters.competencies, masters.rating_scales, masters.question_templates, masters.mapping_templates,
        feedback.fill_on_behalf, feedback.reopen
    ]
```

**Wildcard Expansion:**

- Permissions are stored individually (no `cycles.*` in DB). When displaying in UI, modules with all actions granted show a "Select All" checkbox.
- The `*` notation in this doc is shorthand for "all permissions in that module."

### 4.5 Permission Enforcement (Backend)

#### 4.5.1 Middleware

```go
// RequirePermission returns middleware that checks if the authenticated user
// has the specified permission in their JWT claims.
func RequirePermission(permission string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            claims := auth.GetClaims(r.Context())
            if claims == nil {
                http.Error(w, "Unauthorized", http.StatusUnauthorized)
                return
            }
            if !claims.HasPermission(permission) {
                http.Error(w, "Forbidden", http.StatusForbidden)
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}

// Usage in routes:
r.With(RequirePermission("employees.create")).Post("/api/v1/employees", handler.CreateEmployee)
r.With(RequirePermission("cycles.launch")).Post("/api/v1/cycles/{id}/launch", handler.LaunchCycle)
```

#### 4.5.2 Route-Permission Matrix

| Route | Method | Required Permission |
| --- | --- | --- |
| `/api/v1/employees` | GET | `employees.read` |
| `/api/v1/employees` | POST | `employees.create` |
| `/api/v1/employees/:id` | PUT | `employees.update` |
| `/api/v1/employees/:id/deactivate` | POST | `employees.deactivate` |
| `/api/v1/employees/:id/archive` | POST | `employees.archive` |
| `/api/v1/employees/import` | POST | `employees.import` |
| `/api/v1/employees/export` | GET | `employees.export` |
| `/api/v1/cycles` | GET | `cycles.read` |
| `/api/v1/cycles` | POST | `cycles.create` |
| `/api/v1/cycles/:id` | PUT | `cycles.update` |
| `/api/v1/cycles/:id/launch` | POST | `cycles.launch` |
| `/api/v1/cycles/:id/close` | POST | `cycles.close` |
| `/api/v1/cycles/:id/publish` | POST | `cycles.publish` |
| `/api/v1/cycles/:id/review` | GET | `hr_review.view` |
| `/api/v1/cycles/:id/review/adjustments` | POST | `hr_review.adjust` |
| `/api/v1/roles` | GET/POST/PUT/DELETE | `settings.roles` |
| `/api/v1/permissions` | GET | `settings.permissions` |
| `/api/v1/roles/:id/permissions` | PUT | `settings.permissions` |
| `/api/v1/feedback/submit` | POST | `feedback.submit` |
| `/api/v1/feedback/fill-on-behalf` | POST | `feedback.fill_on_behalf` |
| `/api/v1/feedback/:id/reopen` | POST | `feedback.reopen` |
| `/api/v1/dashboard/own` | GET | `dashboard.view_own` |
| `/api/v1/dashboard/team` | GET | `dashboard.view_team` |
| `/api/v1/dashboard/department` | GET | `dashboard.view_department` |
| `/api/v1/dashboard/org` | GET | `dashboard.view_org` |
| `/api/v1/reports/pdf` | POST | `reports.generate` |
| `/api/v1/reports/csv` | GET | `reports.export_csv` |

### 4.6 Permission Enforcement (Frontend)

#### 4.6.1 Permission-Based Component

```tsx
// Can component — shows children only if user has the required permission
interface CanProps {
    permission: string;       // e.g., "employees.create"
    children: React.ReactNode;
    fallback?: React.ReactNode; // optional: what to show if no permission
}

function Can({ permission, children, fallback = null }: CanProps) {
    const permissions = useAuthStore(s => s.user?.permissions ?? []);
    if (permissions.includes(permission)) {
        return <>{children}</>;
    }
    return <>{fallback}</>;
}

// Usage:
<Can permission="employees.create">
    <Button>Add Employee</Button>
</Can>

<Can permission="cycles.launch" fallback={<Tooltip title="You don't have permission to launch cycles"><Button disabled>Launch</Button></Tooltip>}>
    <Button onClick={handleLaunch}>Launch Cycle</Button>
</Can>
```

#### 4.6.2 Route Guards

```tsx
// Protected route that checks permission before rendering
function PermissionRoute({ permission, children }: { permission: string; children: React.ReactNode }) {
    const permissions = useAuthStore(s => s.user?.permissions ?? []);
    if (!permissions.includes(permission)) {
        return <Navigate to="/403" replace />;
    }
    return <>{children}</>;
}

// Route definitions:
<Route path="/employees" element={<PermissionRoute permission="employees.read"><EmployeeList /></PermissionRoute>} />
<Route path="/settings/roles" element={<PermissionRoute permission="settings.roles"><RoleList /></PermissionRoute>} />
```

#### 4.6.3 Frontend Route-Permission Mapping

| Route | Required Permission | Redirect If Missing |
| --- | --- | --- |
| `/login`, `/login/verify` | None (public) | — |
| `/dashboard` | `dashboard.view_own` | `/403` |
| `/employees` | `employees.read` | `/403` |
| `/employees/new` | `employees.create` | `/403` |
| `/employees/:id` | `employees.read` | `/403` |
| `/employees/import` | `employees.import` | `/403` |
| `/master-data` | `employees.read` | `/403` |
| `/hierarchy` | `employees.read` | `/403` |
| `/cycles` | `cycles.read` | `/403` |
| `/cycles/new` | `cycles.create` | `/403` |
| `/cycles/:id` | `cycles.read` | `/403` |
| `/cycles/:id/review` | `hr_review.view` | `/403` |
| `/masters/*` | `masters.*` (any master permission) | `/403` |
| `/settings/roles` | `settings.roles` | `/403` |
| `/feedback/*` | `feedback.submit` | `/403` |
| `/reports/*` | `reports.generate` or `reports.export_csv` | `/403` |

#### 4.6.4 Navigation Menu Visibility

The sidebar navigation only shows links the user has permission to access:

| Menu Item | Show If User Has |
| --- | --- |
| Dashboard | `dashboard.view_own` (always for logged-in users) |
| Employees | `employees.read` |
| Hierarchy | `employees.read` |
| Master Data | `employees.read` |
| Cycles | `cycles.read` |
| Masters (Competencies, etc.) | any `masters.*` permission |
| Feedback | `feedback.submit` (only during active cycle) |
| Reports | any `reports.*` permission |
| Settings > Roles | `settings.roles` |
| Settings > Department Heads | `settings.department_heads` |

---

## 5. Role Management UI

### 5.1 Role List Screen (S35)

```
┌──────────────────────────────────────────────────────────────────────┐
│ Roles & Permissions                                   [+ Create Role]│
├──────────────────────────────────────────────────────────────────────┤
│ [🔍 Search roles...]                                                 │
│                                                                      │
│ SYSTEM ROLES                                                         │
│ ┌────────────────────────────────────────────────────────────────┐   │
│ │ 🔒 HR_ADMIN                              30 permissions │ 3 users │
│ │    Full platform administrator                     [View]     │   │
│ ├────────────────────────────────────────────────────────────────┤   │
│ │ 🔒 EMPLOYEE                               3 permissions │ 312 users│
│ │    Base role for all employees                     [View]     │   │
│ └────────────────────────────────────────────────────────────────┘   │
│                                                                      │
│ CUSTOM ROLES                                                         │
│ ┌────────────────────────────────────────────────────────────────┐   │
│ │ HR Coordinator                            8 permissions │ 2 users │
│ │    Helps HR with employee management      [Edit] [Deactivate] │   │
│ ├────────────────────────────────────────────────────────────────┤   │
│ │ Cycle Manager                            12 permissions │ 1 user  │
│ │    Manages review cycles                  [Edit] [Deactivate] │   │
│ ├────────────────────────────────────────────────────────────────┤   │
│ │ Report Viewer (Inactive)                  5 permissions │ 0 users │
│ │    View-only access to reports            [Edit] [Activate]   │   │
│ └────────────────────────────────────────────────────────────────┘   │
│                                                                      │
│ System roles cannot be edited or deleted. Custom roles are fully     │
│ configurable.                                                        │
└──────────────────────────────────────────────────────────────────────┘
```

#### 5.1.1 Screen Elements

| Element | Description |
| --- | --- |
| System Roles section | Shows HR_ADMIN and EMPLOYEE with lock icon. View-only (no edit/delete). |
| Custom Roles section | Shows all custom roles created by HR Admin |
| Permission count | Number of permissions assigned to this role |
| User count | Number of employees currently assigned to this role |
| View button | Opens role detail with permissions (read-only for system roles) |
| Edit button | Opens permission assignment screen (S36) — custom roles only |
| Deactivate button | Deactivates role (with confirmation if users assigned) |
| Activate button | Shown for inactive roles — reactivates the role |
| Create Role button | Opens create role dialog/form |
| Search | Filters roles by name |

#### 5.1.2 Create Role Dialog

```
┌──────────────────────────────────────────────────────────────────┐
│ Create New Role                                             [X]  │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│ Role Name *                                                      │
│ ┌──────────────────────────────────────────────────────────────┐ │
│ │                                                              │ │
│ └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
│ Description                                                      │
│ ┌──────────────────────────────────────────────────────────────┐ │
│ │                                                              │ │
│ │                                                              │ │
│ └──────────────────────────────────────────────────────────────┘ │
│                                                                  │
│                              [Cancel]  [Create & Assign Perms]   │
└──────────────────────────────────────────────────────────────────┘
```

| Field | Validation | Error Message |
| --- | --- | --- |
| Role Name | Required | "Role name is required" |
| Role Name | 3-100 chars | "Role name must be between 3 and 100 characters" |
| Role Name | Unique (case-insensitive, server-checked) | "A role with this name already exists" |
| Role Name | Alphanumeric + spaces + hyphens + underscores | "Role name can only contain letters, numbers, spaces, hyphens, and underscores" |
| Description | Optional, max 500 chars | "Description must be under 500 characters" |

**On Create:** Role is created with zero permissions. User is immediately redirected to S36 (Permission Assignment) to assign permissions.

**API:** `POST /api/v1/roles`

### 5.2 Permission Assignment Screen (S36)

```
┌──────────────────────────────────────────────────────────────────────┐
│ ← Back to Roles                                                      │
│                                                                      │
│ Role: HR Coordinator                        [Save Changes] [Cancel]  │
│ Description: Helps HR with employee management                       │
│ Assigned to: 2 employees                                             │
├──────────────────────────────────────────────────────────────────────┤
│ [🔍 Search permissions...]                                           │
│                                                                      │
│ MODULE: Employees                                    [☑ Select All]  │
│ ┌────────────────────────────────────────────────────────────────┐   │
│ │ ☑ employees.create     Create new employee records            │   │
│ │ ☑ employees.read       View employee list and details         │   │
│ │ ☑ employees.update     Edit employee information              │   │
│ │ ☐ employees.deactivate Deactivate employee accounts           │   │
│ │ ☐ employees.archive    Archive employee records               │   │
│ │ ☑ employees.import     Bulk import employees via CSV          │   │
│ │ ☑ employees.export     Export employee data to CSV            │   │
│ └────────────────────────────────────────────────────────────────┘   │
│                                                                      │
│ MODULE: Cycles                                       [☐ Select All]  │
│ ┌────────────────────────────────────────────────────────────────┐   │
│ │ ☐ cycles.create        Create new review cycles               │   │
│ │ ☑ cycles.read          View cycle list and details            │   │
│ │ ☐ cycles.update        Edit cycle configuration               │   │
│ │ ☐ cycles.launch        Launch a configured cycle              │   │
│ │ ☐ cycles.close         Manually close form filling            │   │
│ │ ☐ cycles.publish       Publish cycle results                  │   │
│ └────────────────────────────────────────────────────────────────┘   │
│                                                                      │
│ MODULE: Masters                                      [☐ Select All]  │
│ ... (same pattern for all modules)                                   │
│                                                                      │
│ MODULE: Feedback                                     [☐ Select All]  │
│ ...                                                                  │
│                                                                      │
│ MODULE: HR Review                                    [☐ Select All]  │
│ ...                                                                  │
│                                                                      │
│ MODULE: Dashboard                                    [☐ Select All]  │
│ ...                                                                  │
│                                                                      │
│ MODULE: Reports                                      [☐ Select All]  │
│ ...                                                                  │
│                                                                      │
│ MODULE: Settings                                     [☐ Select All]  │
│ ...                                                                  │
│                                                                      │
│ Total: 8 of 30 permissions selected                                  │
│                                                                      │
│ ⚠ Changes will affect 2 employees currently assigned to this role.  │
│ Their permissions will be updated on their next login or token        │
│ refresh.                                                             │
│                                                                      │
│                                        [Save Changes] [Cancel]       │
└──────────────────────────────────────────────────────────────────────┘
```

#### 5.2.1 Screen Elements

| Element | Description |
| --- | --- |
| Module sections | Permissions grouped by module. Each module has a "Select All" checkbox. |
| Per-permission checkbox | Check/uncheck individual permissions |
| Permission description | Short description next to each permission |
| Search | Filters permissions by code or description |
| Permission counter | "8 of 30 permissions selected" — live count |
| Impact warning | Shows how many employees will be affected by the change |
| Save Changes | Saves the updated permission set for this role |
| Cancel | Discards changes and returns to role list |

#### 5.2.2 Behavior

| Action | Behavior |
| --- | --- |
| Check "Select All" | Checks all permissions in that module |
| Uncheck "Select All" | Unchecks all permissions in that module |
| Individual check/uncheck | Updates "Select All" checkbox (indeterminate if partial) |
| Save | Confirmation dialog if employees affected: "This will update permissions for {N} employees. Their active sessions will reflect the changes on next token refresh. Continue?" |
| System role viewing | For HR_ADMIN and EMPLOYEE, all checkboxes are disabled (read-only). Core permissions show lock icon. |
| Zero permissions | Cannot save with zero permissions. Show error: "A role must have at least one permission." |

#### 5.2.3 Permission Propagation

When a role's permissions are updated:

| Timing | Behavior |
| --- | --- |
| Immediate | The role-permission mapping is updated in the database |
| Next token refresh | Employees with this role get new permissions in their JWT on next access token refresh (≤15 minutes) |
| Next login | Employees get updated permissions immediately on next login |
| Force refresh (optional) | Admin can optionally trigger "Force refresh all sessions" to invalidate all access tokens for affected employees (engineering decision for Phase 1 vs Phase 2) |

**API:**

```
GET /api/v1/roles
GET /api/v1/roles/:id
POST /api/v1/roles
PUT /api/v1/roles/:id
DELETE /api/v1/roles/:id

GET /api/v1/permissions                      -- list all permissions
GET /api/v1/roles/:id/permissions            -- list permissions for a role
PUT /api/v1/roles/:id/permissions            -- update permissions for a role

Request body for PUT /api/v1/roles/:id/permissions:
{
    "permission_ids": ["uuid1", "uuid2", "uuid3"]
}
```

---

## 6. Edge Cases & Error Handling

### 6.1 Authentication Edge Cases

| # | Scenario | Expected Behavior |
| --- | --- | --- |
| EC-01 | User requests OTP, then requests another before first expires | First OTP is invalidated. Only the latest OTP works. |
| EC-02 | User enters OTP correctly but after expiry | Error: "Code has expired. Please request a new one." No partial credit. |
| EC-03 | User enters wrong OTP 3 times | OTP is permanently invalidated: "Too many failed attempts for this code. Please request a new one." |
| EC-04 | User fails 10 OTP verifications in 1 hour | Account locked for 15 minutes. All existing OTPs invalidated. |
| EC-05 | SMTP server is down | OTP request returns 500: "Unable to send login code. Please try again." OTP is NOT stored (no point). Retry after SMTP recovery. |
| EC-06 | Employee is deactivated while they have a valid session | On next API call, access token is valid (JWT is self-contained) but refresh will fail (server checks `is_active` during refresh). Session ends within 15 minutes. |
| EC-07 | Employee's role is changed while they have a valid session | Current access token retains old permissions until it expires (≤15 min). New permissions reflected on next token refresh. |
| EC-08 | Two browser tabs: one logs out, other tries API call | Tab 2's next API call gets 401 (access token cookie cleared by logout). Refresh also fails (refresh token revoked). Tab 2 redirected to login. |
| EC-09 | Network timeout during OTP verification | Frontend shows: "Request timed out. Please try again." OTP attempt is NOT counted if server didn't receive it. |
| EC-10 | User clears cookies/cache mid-session | Next API call gets 401. No auto-recovery possible. User must re-login. |
| EC-11 | Concurrent refresh token requests | Server handles race condition: first request succeeds, second request with same old refresh token detects reuse and invalidates the entire token family (potential theft). |
| EC-12 | Email is found in DB but employee has no roles assigned | Should not happen (EMPLOYEE role is mandatory). If it does, login succeeds but user sees empty dashboard with message: "No permissions assigned. Contact your HR administrator." |
| EC-13 | OTP email goes to spam | Platform responsibility ends at SMTP send. UX: show text "Check your spam folder if you don't see the email." |
| EC-14 | Multiple employees with same email | Should not happen (email is unique in DB). If DB constraint is violated, login returns first active match with warning in logs. |

### 6.2 RBAC Edge Cases

| # | Scenario | Expected Behavior |
| --- | --- | --- |
| EC-20 | Admin tries to delete the last HR_ADMIN role assignment | Error: "Cannot remove — this is the only employee with the HR_ADMIN role. Assign HR_ADMIN to another employee first." |
| EC-21 | Admin deactivates a role that 5 employees have | Confirmation dialog: "This role is assigned to 5 employees. Deactivating it will remove these permissions from all 5 employees on their next login. Continue?" |
| EC-22 | New permission registered (new module added) | Permission appears in the permission registry. HR_ADMIN role automatically gets it. Custom roles can add it via S36. |
| EC-23 | Admin creates a role with the same name as a system role | Error: "A role named 'HR_ADMIN' already exists." (case-insensitive check) |
| EC-24 | Admin tries to delete a custom role assigned to employees | Error: "Cannot delete — 3 employees are assigned to this role. Remove all assignments or deactivate the role instead." |
| EC-25 | Employee has overlapping permissions from multiple roles | Permissions are unioned. No conflict — if any role grants a permission, the employee has it. |
| EC-26 | Admin removes all custom roles from an employee | EMPLOYEE role remains (cannot be removed). Employee retains base permissions. |
| EC-27 | Permission enforcement on route that user just lost access to | Frontend: route guard redirects to /403. Backend: returns 403 Forbidden. |
| EC-28 | Admin modifies their own role (removes settings.roles from their role) | System prevents removing `settings.roles` permission from the HR_ADMIN role (system role protection). If admin is modifying a custom role they also have, they lose access to the role management screen on next refresh — they would need another HR_ADMIN to restore it. |

---

## 7. Validation Rules Summary

### 7.1 OTP Request Validation

| Rule ID | Rule | Error Code |
| --- | --- | --- |
| AUTH-V01 | Email is required | `AUTH_1000` |
| AUTH-V02 | Email must be valid format | `AUTH_1000` |
| AUTH-V03 | Email must exist in employees table | `AUTH_1001` |
| AUTH-V04 | Employee must be active (is_active = true) | `AUTH_1002` |
| AUTH-V05 | Email must not be rate-limited (≤5 requests/hour) | `AUTH_1004` |
| AUTH-V06 | IP must not be rate-limited (≤20 requests/hour) | `AUTH_1004` |

### 7.2 OTP Verification Validation

| Rule ID | Rule | Error Code |
| --- | --- | --- |
| AUTH-V07 | OTP is required (6 digits) | `AUTH_1005` |
| AUTH-V08 | OTP must match stored hash | `AUTH_1005` |
| AUTH-V09 | OTP must not be expired | `AUTH_1006` |
| AUTH-V10 | OTP must not be already used | `AUTH_1006` |
| AUTH-V11 | OTP must not be invalidated (superseded) | `AUTH_1006` |
| AUTH-V12 | Attempts must not exceed max (3 per OTP) | `AUTH_1007` |
| AUTH-V13 | Account must not be locked (10 failed/hour) | `AUTH_1007` |

### 7.3 Role Management Validation

| Rule ID | Rule | Error Code |
| --- | --- | --- |
| RBAC-V01 | Role name is required (3-100 chars) | `RBAC_2001` |
| RBAC-V02 | Role name must be unique (case-insensitive) | `RBAC_2002` |
| RBAC-V03 | Role name: alphanumeric + spaces + hyphens + underscores | `RBAC_2003` |
| RBAC-V04 | Description max 500 chars | `RBAC_2004` |
| RBAC-V05 | Cannot delete system roles | `RBAC_2005` |
| RBAC-V06 | Cannot remove core permissions from system roles | `RBAC_2006` |
| RBAC-V07 | Cannot delete role with assigned employees | `RBAC_2007` |
| RBAC-V08 | Role must have ≥1 permission | `RBAC_2008` |
| RBAC-V09 | Permission IDs must be valid UUIDs | `RBAC_2009` |
| RBAC-V10 | Cannot remove last HR_ADMIN assignment | `RBAC_2010` |

---

## 8. Testing Considerations

### 8.1 Authentication Tests

#### 8.1.1 Unit Tests

| Test Case | Description |
| --- | --- |
| OTP generation | Verify 6-digit numeric, cryptographically random, hashed storage |
| OTP expiry | Generate OTP, wait > expiry, verify returns expired error |
| OTP single use | Verify same OTP cannot be used twice |
| OTP supersession | Request OTP, request again, verify first OTP is invalid |
| Rate limiting | Verify 6th request in 1 hour returns 429 |
| Account locking | Verify 11th failed verification in 1 hour locks account |
| JWT generation | Verify claims include correct sub, roles, permissions, group |
| JWT expiry | Verify token with past expiry is rejected |
| Refresh token rotation | Verify old refresh token is invalid after new one issued |
| Refresh token family | Verify reuse of revoked token invalidates entire family |
| Email validation | Verify RFC 5322 compliance, trimming, lowercasing |
| Inactive employee | Verify login rejected for is_active=false |

#### 8.1.2 Integration Tests

| Test Case | Description |
| --- | --- |
| Full login flow | Request OTP → Verify OTP → Receive tokens → Access protected endpoint |
| Token refresh flow | Login → Wait for access token expiry → Refresh → Access endpoint |
| Logout flow | Login → Logout → Verify tokens are invalid |
| SMTP integration | Verify OTP email is delivered via SMTP (use test SMTP server) |
| Concurrent login | Two sessions for same user, verify independent token families |
| Session expiry | Login → Let refresh token expire → Verify redirect to login |
| Role change mid-session | Login → Admin changes user's role → Verify new permissions on refresh |

#### 8.1.3 Security Tests

| Test Case | Description |
| --- | --- |
| OTP brute force | Verify lockout after max failed attempts |
| Token tampering | Modify JWT payload → Verify 401 (signature invalid) |
| Expired token | Use expired access token → Verify 401 |
| Cookie theft simulation | Use token from different IP/user-agent → Verify behavior |
| CSRF protection | Verify SameSite cookie prevents cross-origin requests |
| SQL injection in email | Verify parameterized queries prevent injection |
| Timing attack | Verify constant-time comparison for OTP verification |

### 8.2 RBAC Tests

#### 8.2.1 Unit Tests

| Test Case | Description |
| --- | --- |
| Permission resolution | Verify union of permissions from multiple roles |
| RequirePermission middleware | Verify 403 when permission missing, 200 when present |
| System role protection | Verify cannot delete/modify core permissions of system roles |
| Last HR_ADMIN protection | Verify cannot remove last HR_ADMIN assignment |
| Custom role CRUD | Verify create, read, update, deactivate, delete lifecycle |
| Permission registration | Verify new permissions auto-granted to HR_ADMIN |
| Role deactivation | Verify deactivated role stops granting permissions |

#### 8.2.2 Integration Tests

| Test Case | Description |
| --- | --- |
| Full role lifecycle | Create role → Assign permissions → Assign to employee → Login as employee → Verify access → Revoke permission → Verify 403 |
| Permission propagation | Change role permissions → Verify employee gets new permissions on refresh |
| Multiple roles | Assign 3 roles to employee → Verify union of all permissions |
| Frontend route guards | Login with limited permissions → Verify restricted routes return 403 page |
| Navigation filtering | Login with limited permissions → Verify sidebar only shows permitted items |
| API permission check | Call protected endpoint without permission → Verify 403 response |

#### 8.2.3 Edge Case Tests

| Test Case | Description |
| --- | --- |
| Concurrent role updates | Two admins modify same role simultaneously → Verify optimistic locking / last-write-wins |
| Role with 0 users delete | Verify custom role with 0 assignments can be deleted |
| Role with users delete | Verify custom role with assignments cannot be deleted (only deactivated) |
| All permissions removed from custom role | Verify save blocked: "Role must have at least one permission" |
| System role with additional permissions | Verify additional permissions can be added to system roles |

---

## 9. O365 SSO (Phase 2 — Outline Only)

### 9.1 Overview

In Phase 2, O365 OAuth 2.0 SSO will be added as an alternative login method alongside Email OTP.

### 9.2 Planned Flow

```
Employee clicks "Sign in with Office 365" on Login Page
    ↓
Redirect to Microsoft OAuth 2.0 authorization endpoint
    ↓
Employee authenticates with Microsoft credentials
    ↓
Microsoft redirects back with authorization code
    ↓
Backend exchanges code for access token
    ↓
Backend extracts email from Microsoft profile
    ↓
System matches email to employees table
    ↓
JWT tokens issued (same as OTP flow from this point)
```

### 9.3 Phase 2 Changes

| Component | Change |
| --- | --- |
| Login Page (S01) | Add "Sign in with Office 365" button below OTP form |
| Backend | Add OAuth 2.0 authorization code flow handler |
| Config | Add O365 tenant ID, client ID, client secret, redirect URI |
| env vars | `O365_TENANT_ID`, `O365_CLIENT_ID`, `O365_CLIENT_SECRET`, `O365_REDIRECT_URI` |
| JWT | Same token structure — auth method is transparent to downstream |
| Audit log | New event types: `O365_LOGIN_START`, `O365_LOGIN_SUCCESS`, `O365_LOGIN_FAILED` |

### 9.4 Coexistence

Both login methods can coexist:
- Employee can choose either OTP or O365 SSO
- Same JWT is issued regardless of auth method
- Admin can configure which methods are enabled (both, OTP only, O365 only)

---

## 10. Configuration Reference

### 10.1 Configuration Sources

Configuration comes from two sources:

**Environment variables** (secrets and infrastructure — NOT stored in DB):

| Variable | Type | Default | Description |
| --- | --- | --- | --- |
| `JWT_SIGNING_KEY` | string | — | HMAC-SHA256 signing key (≥256 bits, required) |
| `DATABASE_URL` | string | — | PostgreSQL connection string |
| `SMTP_HOST` | string | — | SMTP server hostname |
| `SMTP_PORT` | int | 587 | SMTP server port |
| `SMTP_USERNAME` | string | — | SMTP auth username |
| `SMTP_PASSWORD` | string | — | SMTP auth password |
| `SMTP_FROM_EMAIL` | string | — | Sender email address |
| `SMTP_FROM_NAME` | string | "360 Feedback" | Sender display name |
| `SMTP_USE_TLS` | bool | true | Use STARTTLS |

**`system_settings` table** (admin-editable at runtime via UI, no restart needed):

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `org_timezone` | string | "Asia/Kolkata" | IANA timezone for deadlines, reminders, display |
| `org_name` | string | "Motadata" | Organization name (emails, reports) |
| `otp_expiry_minutes` | int | 5 | OTP expiry duration |
| `otp_max_attempts` | int | 3 | Max verification attempts per OTP |
| `otp_rate_limit_per_hour` | int | 5 | Max OTP requests per email per hour |
| `session_access_ttl_minutes` | int | 15 | JWT access token lifetime |
| `session_refresh_ttl_days` | int | 7 | JWT refresh token lifetime |
| `ad_hoc_reminder_cooldown_hours` | int | 24 | Min hours between ad-hoc reminders per person |
| `max_import_rows` | int | 500 | Max rows per CSV import |

> **Why split?** Secrets (JWT key, SMTP password) stay in env vars — never in DB. Tunable behavior (OTP expiry, JWT TTL, timezone) lives in `system_settings` so admin can adjust without developer involvement or server restart.

### 10.2 Database Seeds

On first deployment, the following data must be seeded:

**Permissions:** All permissions from Section 4.1.1 (30 original + 5 new: masters.departments, masters.locations, masters.designations, masters.reviewer_types, settings.system_settings = **35 total**)

**System Roles:**
- HR_ADMIN with all 35 permissions
- EMPLOYEE with 3 permissions (feedback.submit, feedback.view_own, dashboard.view_own)

**First Admin Employee:**
- Must be created via database seed or migration script
- Assigned both EMPLOYEE and HR_ADMIN roles
- This employee can then create other employees and assign roles via UI

---

## 11. Glossary

| Term | Definition |
| --- | --- |
| OTP | One-Time Password — 6-digit code sent via email for authentication |
| JWT | JSON Web Token — signed token containing user claims for stateless authentication |
| Access Token | Short-lived JWT (15 min) used to authenticate API requests |
| Refresh Token | Long-lived token (7 days) used to obtain new access tokens |
| Permission | Granular capability in the format `module.action` (e.g., `employees.create`) |
| Role | Named collection of permissions (e.g., HR_ADMIN, Cycle Manager) |
| System Role | Pre-seeded role that cannot be deleted (HR_ADMIN, EMPLOYEE) |
| Custom Role | Admin-created role with arbitrary permission combination |
| Group | Cycle-level classification (IC/TM/HOD/CXO) — NOT related to RBAC |
| Token Family | Group of refresh tokens from the same login session, used for theft detection |
| Rate Limiting | Mechanism to prevent abuse by limiting request frequency |

---

**End of Document**
