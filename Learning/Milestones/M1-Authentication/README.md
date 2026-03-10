# M1: Authentication

**Goal:** Working email OTP login with JWT session management
**Tasks:** 14
**Pre-Read:** `Concepts/04-Authentication-JWT.md`, `Concepts/01-Go-Fundamentals.md` (Sections 2,3,6,7)

---

## What You'll Have When Done
- User enters email → receives OTP via email → enters OTP → logged in
- JWT access token (15 min) + refresh token (7 days) in httpOnly cookies
- Token refresh and rotation with theft detection
- Rate limiting on OTP requests
- Auth middleware protecting routes
- Audit log of all auth events
- 3 frontend screens: Login, OTP Verify, Session Expired

---

## New Concepts in This Milestone

| Concept | Why It's New | Where to Learn |
|---------|-------------|----------------|
| Database tables | First real migration | `Concepts/02-PostgreSQL-Fundamentals.md` §2-4 |
| Repository pattern | First data access layer | `Concepts/07-System-Design-Basics.md` §2-3 |
| Bcrypt hashing | OTP + token security | `Concepts/04-Authentication-JWT.md` §OTP |
| JWT creation/validation | Session management | `Concepts/04-Authentication-JWT.md` §JWT |
| httpOnly cookies | Secure token storage | `Concepts/04-Authentication-JWT.md` §Cookies |
| Rate limiting | Abuse prevention | `Concepts/07-System-Design-Basics.md` §8 |
| Middleware context | Passing user info through request | `Concepts/01-Go-Fundamentals.md` §6 |
| SMTP | Sending emails | New — covered in task M1-04 |
| React forms | Login UI | `Concepts/05-React-TypeScript.md` §Forms |

---

## Task Order

```
M1-01 (otp_codes table) ──┐
M1-02 (refresh_tokens)  ──┼── M1-04 (OTP request endpoint)  ──┐
M1-03 (auth_audit_log)  ──┘                                    │
                                                                ├── M1-05 (OTP verify) ── M1-06 (refresh) ── M1-07 (logout)
                                                                │
M1-08 (rate limiting) ─────── depends on M1-04                  │
M1-09 (auth middleware) ────── depends on M1-05                  │
M1-10 (audit logging) ──────── depends on M1-03                 │
                                                                │
M1-11 (Login UI) ──── M1-12 (OTP UI) ──── M1-13 (Expired UI)  │
                                                                │
M1-14 (tests) ──────── depends on M1-04 to M1-10               │
```

DB tasks (01-03) can be done in parallel.
UI tasks (11-13) can start anytime (independent of backend).

---

## Task Files
| File | Task | Type |
|------|------|------|
| `M1-01-otp-codes-table.md` | otp_codes migration | DB |
| `M1-02-refresh-tokens-table.md` | refresh_tokens migration | DB |
| `M1-03-auth-audit-table.md` | auth_audit_log migration | DB |
| `M1-04-otp-request.md` | POST /auth/otp/request | API |
| `M1-05-otp-verify.md` | POST /auth/otp/verify | API |
| `M1-06-token-refresh.md` | POST /auth/refresh | API |
| `M1-07-logout.md` | POST /auth/logout | API |
| `M1-08-rate-limiting.md` | Per-email and per-IP rate limiting | API |
| `M1-09-auth-middleware.md` | JWT extraction + validation middleware | API |
| `M1-10-audit-logging.md` | Auth event logging | API |
| `M1-11-login-page.md` | Login screen (S01) | UI |
| `M1-12-otp-page.md` | OTP verification screen (S02) | UI |
| `M1-13-session-expired.md` | Session expired screen (S03) | UI |
| `M1-14-auth-tests.md` | Auth test suite | Test |

---

## Key Design Decisions (From Docs)
- OTP stored as bcrypt hash, not plain text
- 5-minute expiry, 3 max attempts per OTP
- Access token: 15 min, Refresh token: 7 days
- Refresh tokens use family-based theft detection
- All tokens in httpOnly + SameSite=Strict cookies
- Constant-time response on OTP request (don't reveal if email exists)
