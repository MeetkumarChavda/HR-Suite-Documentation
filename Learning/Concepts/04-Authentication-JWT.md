# Authentication & JWT for This Project

How our auth system works and why each decision was made.

---

## Our Auth Flow (Email OTP)

```
1. User enters email → POST /auth/otp/request
2. Server sends 6-digit OTP to email (SMTP)
3. User enters OTP → POST /auth/otp/verify
4. Server validates → sets JWT cookies (access + refresh)
5. Every API call includes cookies automatically
6. Access token expires (15 min) → POST /auth/refresh
7. Refresh token expires (7 days) → User logs in again
```

---

## Key Concepts

### OTP (One-Time Password)
- 6-digit number generated with `crypto/rand` (secure random)
- Stored as bcrypt hash (not plain text!) — same as password hashing
- Expires in 5 minutes
- Max 3 verification attempts
- Rate limited: 5 OTPs per email per hour

**Why bcrypt?** If database is compromised, attacker can't see OTPs.

### JWT (JSON Web Token)
- A signed JSON payload: `{ "sub": "user-id", "permissions": [...], "exp": 1234567890 }`
- Server signs with secret key → client can't tamper
- **Access token:** Short-lived (15 min), carries permissions
- **Refresh token:** Long-lived (7 days), used only to get new access token

**Why two tokens?** Access token is used for every request (if stolen, attacker has 15 min). Refresh token is used rarely and rotated on each use.

### httpOnly Cookies
- Tokens stored in httpOnly cookies (JavaScript can't read them)
- `SameSite=Strict` prevents CSRF attacks
- `Secure=true` in production (HTTPS only)

**Why cookies over localStorage?** localStorage is vulnerable to XSS (any injected script can steal tokens). httpOnly cookies are invisible to JavaScript.

### Token Rotation & Theft Detection
- Each refresh creates a new pair (access + refresh)
- Refresh tokens have a `family_id` — all tokens in a family share it
- If a revoked token is reused → entire family revoked (detects theft)

```
Normal flow:
  RefreshToken-1 (family: A) → used → creates RefreshToken-2 (family: A) → RefreshToken-1 revoked

Theft detected:
  Attacker uses stolen RefreshToken-1 (already revoked) → family A entirely revoked → legit user must re-login
```

---

## Resources
- [JWT.io](https://jwt.io/) — Decode JWTs visually, read the intro (10 min)
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html) — Security best practices (15 min)
- [Go JWT library (golang-jwt)](https://github.com/golang-jwt/jwt) — README (10 min)
- [bcrypt in Go](https://pkg.go.dev/golang.org/x/crypto/bcrypt) — Simple API (5 min)

---

## Self-Check
1. Why hash the OTP with bcrypt instead of storing it plain?
2. Why two tokens (access + refresh) instead of one long-lived token?
3. How does the "family" concept detect token theft?
4. Why httpOnly cookies instead of localStorage?
5. What happens when the access token expires mid-session?
