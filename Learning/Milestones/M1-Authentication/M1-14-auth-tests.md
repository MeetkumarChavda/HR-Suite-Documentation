# Task M1-14: Authentication Test Suite

**Type:** Test
**Status:** NOT_STARTED
**Depends On:** M1-04 to M1-10 (all backend auth logic must be implemented first)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Go testing basics: `_test.go` files, `func TestXxx(t *testing.T)`, `go test ./...`
- [ ] Table-driven tests — the Go standard for testing multiple inputs/outputs
- [ ] `testify/assert` and `testify/require` — assertion helpers
- [ ] `httptest.NewRecorder` and `httptest.NewRequest` — testing HTTP handlers without a server
- [ ] Test fixtures and setup/teardown patterns in Go
- [ ] `t.Run()` for subtests — groups related tests, each gets its own `t`
- [ ] Integration tests with a real test database (not mocks for DB tests)
- [ ] `t.Cleanup()` for automatic resource cleanup

### Resources
- Read `Concepts/01-Go-Fundamentals.md` — Section 8 (Testing)
- [Go by Example: Testing](https://gobyexample.com/testing) (5 min)
- [Go Blog: Table-Driven Tests](https://go.dev/wiki/TableDrivenTests) (10 min)
- [testify README](https://github.com/stretchr/testify) — assert and require sections (10 min)
- [httptest Package Docs](https://pkg.go.dev/net/http/httptest) (10 min)

### Self-Check (Answer Before Coding)
1. What's the difference between `assert.Equal` and `require.Equal`? When do you use each?
2. Why use `httptest.NewRecorder` instead of starting a real HTTP server in tests?
3. Why should you test with a real PostgreSQL database instead of mocking the repository?
4. What does `t.Parallel()` do and when is it safe to use?

---

## 2. Scope

### What This Task Produces

**Unit Tests (no database, fast):**
- OTP generation: always 6 digits, cryptographically random, leading zeros preserved
- Bcrypt hashing: hash and verify round-trip
- JWT creation: correct claims (sub, exp, permissions, roles, group)
- JWT validation: valid token passes, expired token rejected, tampered token rejected
- Rate limiting: counter increments, window resets, limit enforcement

**Integration Tests (real database):**
- Full login flow: request OTP → verify OTP → get access token → refresh → logout
- Expired OTP rejection
- Max attempts rejection (3 failed attempts locks out)
- OTP supersession (new OTP invalidates old one)
- Refresh token rotation (old refresh token invalidated after use)
- Stolen refresh token detection (family-based revocation)

**Handler Tests (httptest):**
- POST `/auth/otp/request` — valid email, unknown email, rate limited, missing field
- POST `/auth/otp/verify` — valid OTP, wrong OTP, expired OTP, max attempts
- POST `/auth/refresh` — valid refresh, expired refresh, revoked refresh
- POST `/auth/logout` — clears cookies, invalidates refresh token

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `backend/internal/auth/service_test.go` | Unit tests for auth service logic |
| CREATE | `backend/internal/auth/handler_test.go` | HTTP handler tests |
| CREATE | `backend/internal/auth/repository_test.go` | Integration tests (real DB) |
| CREATE | `backend/internal/auth/testhelpers_test.go` | Shared test setup and helpers |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M1-04 | OTP request endpoint + service logic |
| M1-05 | OTP verify endpoint + JWT issuance |
| M1-06 | Token refresh endpoint |
| M1-07 | Logout endpoint |
| M1-08 | Rate limiting logic |
| M1-09 | Auth middleware (JWT extraction) |
| M1-10 | Audit logging |

### Package Dependencies
| Package | Install Command | Why |
|---------|----------------|-----|
| testify | `go get github.com/stretchr/testify` | Assertion helpers |
| pgx test pool | Already have pgx | Integration tests against real PostgreSQL |

### Environment Prerequisites
- [ ] Test PostgreSQL database available (e.g., `hr_suite_test`)
- [ ] `TEST_DATABASE_URL` env var set for integration tests
- [ ] Test DB migrations applied before running tests

---

## 4. Implementation Flow

### Step-by-Step
1. **Create test helpers** — DB setup/teardown, test fixtures, HTTP request builders
2. **Write service unit tests** — OTP generation, hashing, JWT, rate limiting
3. **Write repository integration tests** — OTP CRUD, refresh token CRUD, against real DB
4. **Write handler tests** — full HTTP request/response cycle with httptest
5. **Run full suite** — `go test ./internal/auth/... -v`

### Test Helpers
```go
// internal/auth/testhelpers_test.go
package auth_test

import (
	"bytes"
	"context"
	"encoding/json"
	"net/http"
	"net/http/httptest"
	"testing"

	"github.com/stretchr/testify/require"
)

// newTestRequest creates an httptest request with JSON body.
func newTestRequest(t *testing.T, method, path string, body any) *http.Request {
	t.Helper()
	var buf bytes.Buffer
	if body != nil {
		err := json.NewEncoder(&buf).Encode(body)
		require.NoError(t, err)
	}
	req := httptest.NewRequest(method, path, &buf)
	req.Header.Set("Content-Type", "application/json")
	return req
}

// parseResponse decodes the JSON response body into the given target.
func parseResponse(t *testing.T, rec *httptest.ResponseRecorder, target any) {
	t.Helper()
	err := json.NewDecoder(rec.Body).Decode(target)
	require.NoError(t, err)
}

// testEmployee returns a minimal employee fixture for auth tests.
func testEmployee() map[string]any {
	return map[string]any{
		"email":      "test.user@motadata.com",
		"first_name": "Test",
		"last_name":  "User",
		"is_active":  true,
	}
}
```

### Service Unit Tests
```go
// internal/auth/service_test.go
package auth_test

import (
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
	"github.com/yourorg/hr-suite/internal/auth"
)

// ─── OTP Generation ─────────────────────────────────────────────

func TestGenerateOTP(t *testing.T) {
	t.Parallel()

	tests := []struct {
		name  string
		check func(t *testing.T, otp string)
	}{
		{
			name: "is exactly 6 digits",
			check: func(t *testing.T, otp string) {
				assert.Len(t, otp, 6)
				for _, ch := range otp {
					assert.True(t, ch >= '0' && ch <= '9', "non-digit character: %c", ch)
				}
			},
		},
		{
			name: "preserves leading zeros",
			check: func(t *testing.T, otp string) {
				// Generate many OTPs — at least some should start with 0
				// This test is probabilistic; we generate enough to be confident
				foundLeadingZero := false
				for i := 0; i < 1000; i++ {
					o, err := auth.GenerateOTP()
					require.NoError(t, err)
					if o[0] == '0' {
						foundLeadingZero = true
						break
					}
				}
				assert.True(t, foundLeadingZero, "no OTP with leading zero found in 1000 attempts")
			},
		},
		{
			name: "is not always the same value (randomness check)",
			check: func(t *testing.T, otp string) {
				otps := make(map[string]bool)
				for i := 0; i < 100; i++ {
					o, err := auth.GenerateOTP()
					require.NoError(t, err)
					otps[o] = true
				}
				// 100 random OTPs should produce at least 90 unique values
				assert.Greater(t, len(otps), 90, "too many duplicate OTPs — randomness suspect")
			},
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			t.Parallel()
			otp, err := auth.GenerateOTP()
			require.NoError(t, err)
			tt.check(t, otp)
		})
	}
}

// ─── Bcrypt Hashing ─────────────────────────────────────────────

func TestHashAndVerifyOTP(t *testing.T) {
	t.Parallel()

	tests := []struct {
		name     string
		otp      string
		verify   string
		wantMatch bool
	}{
		{
			name:      "correct OTP matches hash",
			otp:       "482019",
			verify:    "482019",
			wantMatch: true,
		},
		{
			name:      "wrong OTP does not match",
			otp:       "482019",
			verify:    "000000",
			wantMatch: false,
		},
		{
			name:      "OTP with leading zeros",
			otp:       "007123",
			verify:    "007123",
			wantMatch: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			t.Parallel()
			hash, err := auth.HashOTP(tt.otp)
			require.NoError(t, err)
			assert.NotEqual(t, tt.otp, hash, "hash should not equal plaintext")

			match := auth.VerifyOTP(tt.verify, hash)
			assert.Equal(t, tt.wantMatch, match)
		})
	}
}

// ─── JWT Claims ─────────────────────────────────────────────────

func TestCreateAccessToken(t *testing.T) {
	t.Parallel()

	claims := auth.TokenClaims{
		EmployeeID:  "550e8400-e29b-41d4-a716-446655440000",
		Email:       "test@motadata.com",
		Roles:       []string{"EMPLOYEE"},
		Group:       "IC",
		Permissions: []string{"dashboard.view", "feedback.submit"},
	}

	token, err := auth.CreateAccessToken(claims, 15*time.Minute)
	require.NoError(t, err)
	assert.NotEmpty(t, token)

	// Parse it back and verify claims
	parsed, err := auth.ValidateAccessToken(token)
	require.NoError(t, err)

	assert.Equal(t, claims.EmployeeID, parsed.EmployeeID)
	assert.Equal(t, claims.Email, parsed.Email)
	assert.Equal(t, claims.Roles, parsed.Roles)
	assert.Equal(t, claims.Group, parsed.Group)
	assert.Equal(t, claims.Permissions, parsed.Permissions)
}

func TestExpiredTokenRejected(t *testing.T) {
	t.Parallel()

	claims := auth.TokenClaims{
		EmployeeID: "550e8400-e29b-41d4-a716-446655440000",
		Email:      "test@motadata.com",
	}

	// Create token that expired 1 second ago
	token, err := auth.CreateAccessToken(claims, -1*time.Second)
	require.NoError(t, err)

	_, err = auth.ValidateAccessToken(token)
	assert.Error(t, err, "expired token should be rejected")
}

func TestTamperedTokenRejected(t *testing.T) {
	t.Parallel()

	claims := auth.TokenClaims{
		EmployeeID: "550e8400-e29b-41d4-a716-446655440000",
		Email:      "test@motadata.com",
	}

	token, err := auth.CreateAccessToken(claims, 15*time.Minute)
	require.NoError(t, err)

	// Tamper with the token by changing a character in the signature
	tampered := token[:len(token)-1] + "X"

	_, err = auth.ValidateAccessToken(tampered)
	assert.Error(t, err, "tampered token should be rejected")
}

// ─── Rate Limiting ──────────────────────────────────────────────

func TestRateLimiter(t *testing.T) {
	t.Parallel()

	tests := []struct {
		name       string
		key        string
		limit      int
		requests   int
		wantBlocked bool
	}{
		{
			name:        "under limit allows all",
			key:         "test@motadata.com",
			limit:       5,
			requests:    3,
			wantBlocked: false,
		},
		{
			name:        "at limit blocks next request",
			key:         "exceed@motadata.com",
			limit:       5,
			requests:    6,
			wantBlocked: true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			t.Parallel()
			limiter := auth.NewRateLimiter(tt.limit, time.Hour)

			var blocked bool
			for i := 0; i < tt.requests; i++ {
				if !limiter.Allow(tt.key) {
					blocked = true
				}
			}

			assert.Equal(t, tt.wantBlocked, blocked)
		})
	}
}
```

### Handler Tests
```go
// internal/auth/handler_test.go
package auth_test

import (
	"net/http"
	"net/http/httptest"
	"testing"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

// ─── POST /auth/otp/request ─────────────────────────────────────

func TestRequestOTPHandler(t *testing.T) {
	// Setup: create handler with mocked service (or real service with test DB)
	handler := setupTestHandler(t) // you'll implement this based on your DI pattern

	tests := []struct {
		name       string
		body       map[string]any
		wantStatus int
		wantCode   string // error code in response
	}{
		{
			name:       "valid email returns 200",
			body:       map[string]any{"email": "test.user@motadata.com"},
			wantStatus: http.StatusOK,
		},
		{
			name:       "missing email returns 400",
			body:       map[string]any{},
			wantStatus: http.StatusBadRequest,
			wantCode:   "VAL_2002",
		},
		{
			name:       "invalid email format returns 400",
			body:       map[string]any{"email": "not-an-email"},
			wantStatus: http.StatusBadRequest,
			wantCode:   "VAL_2003",
		},
		{
			name:       "unknown email returns 200 with same response (no email enumeration)",
			body:       map[string]any{"email": "nobody@motadata.com"},
			wantStatus: http.StatusOK,
			// NOTE: returns 200 even for unknown emails to prevent email enumeration.
			// This is a security requirement from the auth design doc.
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			req := newTestRequest(t, "POST", "/api/v1/auth/otp/request", tt.body)
			rec := httptest.NewRecorder()

			handler.ServeHTTP(rec, req)

			assert.Equal(t, tt.wantStatus, rec.Code)

			if tt.wantCode != "" {
				var resp map[string]any
				parseResponse(t, rec, &resp)
				errBody, ok := resp["error"].(map[string]any)
				require.True(t, ok, "expected error body in response")
				assert.Equal(t, tt.wantCode, errBody["code"])
			}
		})
	}
}

// ─── POST /auth/otp/verify ──────────────────────────────────────

func TestVerifyOTPHandler(t *testing.T) {
	handler := setupTestHandler(t)

	tests := []struct {
		name       string
		setup      func(t *testing.T) // Create OTP in DB before test
		body       map[string]any
		wantStatus int
		wantCode   string
		checkCookie bool // Should response set auth cookies?
	}{
		{
			name: "valid OTP returns 200 and sets cookies",
			setup: func(t *testing.T) {
				// Insert a valid OTP for test.user@motadata.com
				// This depends on your repository implementation
			},
			body:        map[string]any{"email": "test.user@motadata.com", "otp": "482019"},
			wantStatus:  http.StatusOK,
			checkCookie: true,
		},
		{
			name: "wrong OTP returns 401",
			setup: func(t *testing.T) {
				// Insert OTP "482019", then try wrong one
			},
			body:       map[string]any{"email": "test.user@motadata.com", "otp": "000000"},
			wantStatus: http.StatusUnauthorized,
			wantCode:   "AUTH_1003",
		},
		{
			name: "expired OTP returns 401",
			setup: func(t *testing.T) {
				// Insert OTP with expires_at in the past
			},
			body:       map[string]any{"email": "test.user@motadata.com", "otp": "482019"},
			wantStatus: http.StatusUnauthorized,
			wantCode:   "AUTH_1002",
		},
		{
			name: "max attempts exceeded returns 429",
			setup: func(t *testing.T) {
				// Insert OTP with attempts = max_attempts
			},
			body:       map[string]any{"email": "test.user@motadata.com", "otp": "482019"},
			wantStatus: http.StatusTooManyRequests,
			wantCode:   "AUTH_1004",
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			if tt.setup != nil {
				tt.setup(t)
			}

			req := newTestRequest(t, "POST", "/api/v1/auth/otp/verify", tt.body)
			rec := httptest.NewRecorder()

			handler.ServeHTTP(rec, req)

			assert.Equal(t, tt.wantStatus, rec.Code)

			if tt.checkCookie {
				cookies := rec.Result().Cookies()
				cookieNames := make([]string, len(cookies))
				for i, c := range cookies {
					cookieNames[i] = c.Name
				}
				assert.Contains(t, cookieNames, "access_token", "should set access_token cookie")
				assert.Contains(t, cookieNames, "refresh_token", "should set refresh_token cookie")

				// Verify cookies are httpOnly and SameSite=Strict
				for _, c := range cookies {
					if c.Name == "access_token" || c.Name == "refresh_token" {
						assert.True(t, c.HttpOnly, "%s should be httpOnly", c.Name)
						assert.Equal(t, http.SameSiteStrictMode, c.SameSite, "%s should be SameSite=Strict", c.Name)
					}
				}
			}

			if tt.wantCode != "" {
				var resp map[string]any
				parseResponse(t, rec, &resp)
				errBody, ok := resp["error"].(map[string]any)
				require.True(t, ok)
				assert.Equal(t, tt.wantCode, errBody["code"])
			}
		})
	}
}

// ─── POST /auth/refresh ─────────────────────────────────────────

func TestRefreshTokenHandler(t *testing.T) {
	handler := setupTestHandler(t)

	t.Run("valid refresh token rotates tokens", func(t *testing.T) {
		// 1. Login to get initial tokens
		// 2. Use refresh token
		// 3. Verify new access_token and refresh_token cookies set
		// 4. Verify old refresh token is invalidated
	})

	t.Run("expired refresh token returns 401", func(t *testing.T) {
		// Create a refresh token that has expired
		// Attempt refresh → 401
	})

	t.Run("reuse of old refresh token revokes entire family", func(t *testing.T) {
		// 1. Login → get refresh_token_v1
		// 2. Refresh → get refresh_token_v2 (v1 invalidated)
		// 3. Attempt to use refresh_token_v1 again → THEFT DETECTED
		// 4. Verify ALL tokens in the family are revoked
		// 5. Verify refresh_token_v2 no longer works either
	})
}

// ─── POST /auth/logout ──────────────────────────────────────────

func TestLogoutHandler(t *testing.T) {
	handler := setupTestHandler(t)

	t.Run("logout clears cookies and invalidates refresh token", func(t *testing.T) {
		// 1. Login to get tokens
		// 2. POST /auth/logout with valid access token
		// 3. Verify response sets empty cookies with MaxAge=-1
		// 4. Verify refresh token is invalidated in DB
		// 5. Verify subsequent requests with old tokens fail
	})
}
```

### Repository Integration Tests
```go
// internal/auth/repository_test.go
package auth_test

import (
	"context"
	"testing"
	"time"

	"github.com/stretchr/testify/assert"
	"github.com/stretchr/testify/require"
)

// ─── Integration Test Setup ─────────────────────────────────────
// These tests require a running PostgreSQL instance.
// Set TEST_DATABASE_URL env var to run them.
// Example: TEST_DATABASE_URL=postgres://user:pass@localhost:5432/hr_suite_test

func TestOTPRepository_Integration(t *testing.T) {
	if testing.Short() {
		t.Skip("skipping integration test in short mode")
	}

	db := setupTestDB(t) // Connect to test DB, run migrations, return pool
	repo := auth.NewRepository(db)
	ctx := context.Background()

	t.Run("create and find OTP by email", func(t *testing.T) {
		// 1. Create an employee in the test DB
		employeeID := createTestEmployee(t, db)

		// 2. Store a hashed OTP
		hash, err := auth.HashOTP("482019")
		require.NoError(t, err)

		otpRecord, err := repo.CreateOTP(ctx, auth.CreateOTPParams{
			EmployeeID: employeeID,
			Email:      "test.user@motadata.com",
			OTPHash:    hash,
			ExpiresAt:  time.Now().Add(5 * time.Minute),
		})
		require.NoError(t, err)
		assert.NotEmpty(t, otpRecord.ID)

		// 3. Find the latest OTP for this email
		found, err := repo.FindLatestOTP(ctx, "test.user@motadata.com")
		require.NoError(t, err)
		assert.Equal(t, otpRecord.ID, found.ID)
		assert.False(t, found.IsUsed)
		assert.Equal(t, 0, found.Attempts)
	})

	t.Run("new OTP invalidates previous ones", func(t *testing.T) {
		employeeID := createTestEmployee(t, db)

		// Create first OTP
		hash1, _ := auth.HashOTP("111111")
		otp1, err := repo.CreateOTP(ctx, auth.CreateOTPParams{
			EmployeeID: employeeID,
			Email:      "supersede@motadata.com",
			OTPHash:    hash1,
			ExpiresAt:  time.Now().Add(5 * time.Minute),
		})
		require.NoError(t, err)

		// Create second OTP (should invalidate first)
		hash2, _ := auth.HashOTP("222222")
		_, err = repo.CreateOTP(ctx, auth.CreateOTPParams{
			EmployeeID: employeeID,
			Email:      "supersede@motadata.com",
			OTPHash:    hash2,
			ExpiresAt:  time.Now().Add(5 * time.Minute),
		})
		require.NoError(t, err)

		// First OTP should now be invalidated
		found, err := repo.FindOTPByID(ctx, otp1.ID)
		require.NoError(t, err)
		assert.True(t, found.IsInvalidated, "old OTP should be invalidated when new one is created")
	})

	t.Run("increment attempts stops at max", func(t *testing.T) {
		employeeID := createTestEmployee(t, db)

		hash, _ := auth.HashOTP("333333")
		otp, err := repo.CreateOTP(ctx, auth.CreateOTPParams{
			EmployeeID: employeeID,
			Email:      "attempts@motadata.com",
			OTPHash:    hash,
			ExpiresAt:  time.Now().Add(5 * time.Minute),
		})
		require.NoError(t, err)

		// Increment attempts 3 times (max_attempts = 3)
		for i := 0; i < 3; i++ {
			err = repo.IncrementAttempts(ctx, otp.ID)
			require.NoError(t, err)
		}

		found, err := repo.FindOTPByID(ctx, otp.ID)
		require.NoError(t, err)
		assert.Equal(t, 3, found.Attempts)
		assert.Equal(t, found.Attempts, found.MaxAttempts, "attempts should equal max")
	})
}

func TestRefreshTokenRepository_Integration(t *testing.T) {
	if testing.Short() {
		t.Skip("skipping integration test in short mode")
	}

	db := setupTestDB(t)
	repo := auth.NewRepository(db)
	ctx := context.Background()

	t.Run("create and find refresh token", func(t *testing.T) {
		employeeID := createTestEmployee(t, db)

		token, err := repo.CreateRefreshToken(ctx, auth.CreateRefreshTokenParams{
			EmployeeID: employeeID,
			TokenHash:  "hashed_token_value",
			Family:     "family-uuid-1",
			ExpiresAt:  time.Now().Add(7 * 24 * time.Hour),
		})
		require.NoError(t, err)
		assert.NotEmpty(t, token.ID)

		found, err := repo.FindRefreshTokenByHash(ctx, "hashed_token_value")
		require.NoError(t, err)
		assert.Equal(t, token.ID, found.ID)
		assert.False(t, found.IsRevoked)
	})

	t.Run("revoke token family on reuse detection", func(t *testing.T) {
		employeeID := createTestEmployee(t, db)
		familyID := "family-theft-test"

		// Create token v1
		_, err := repo.CreateRefreshToken(ctx, auth.CreateRefreshTokenParams{
			EmployeeID: employeeID,
			TokenHash:  "token_v1_hash",
			Family:     familyID,
			ExpiresAt:  time.Now().Add(7 * 24 * time.Hour),
		})
		require.NoError(t, err)

		// Create token v2 (simulating rotation)
		_, err = repo.CreateRefreshToken(ctx, auth.CreateRefreshTokenParams{
			EmployeeID: employeeID,
			TokenHash:  "token_v2_hash",
			Family:     familyID,
			ExpiresAt:  time.Now().Add(7 * 24 * time.Hour),
		})
		require.NoError(t, err)

		// Revoke entire family
		err = repo.RevokeTokenFamily(ctx, familyID)
		require.NoError(t, err)

		// Both tokens should be revoked
		t1, err := repo.FindRefreshTokenByHash(ctx, "token_v1_hash")
		require.NoError(t, err)
		assert.True(t, t1.IsRevoked, "v1 should be revoked")

		t2, err := repo.FindRefreshTokenByHash(ctx, "token_v2_hash")
		require.NoError(t, err)
		assert.True(t, t2.IsRevoked, "v2 should be revoked")
	})
}

// ─── Test DB Helpers ────────────────────────────────────────────

// setupTestDB connects to the test database and runs migrations.
// It uses t.Cleanup to drop test data after the test.
func setupTestDB(t *testing.T) *pgxpool.Pool {
	t.Helper()

	dbURL := os.Getenv("TEST_DATABASE_URL")
	if dbURL == "" {
		t.Skip("TEST_DATABASE_URL not set, skipping integration test")
	}

	pool, err := pgxpool.New(context.Background(), dbURL)
	require.NoError(t, err)

	t.Cleanup(func() {
		// Clean up test data (truncate tables, not drop)
		pool.Exec(context.Background(), `
			TRUNCATE otp_codes, refresh_tokens, auth_audit_log, employees CASCADE
		`)
		pool.Close()
	})

	return pool
}

// createTestEmployee inserts a minimal employee record and returns its ID.
func createTestEmployee(t *testing.T, db *pgxpool.Pool) string {
	t.Helper()

	var id string
	err := db.QueryRow(context.Background(), `
		INSERT INTO employees (email, first_name, last_name, is_active)
		VALUES ($1, $2, $3, $4)
		RETURNING id
	`, "test.user@motadata.com", "Test", "User", true).Scan(&id)
	require.NoError(t, err)

	return id
}
```

### Running Tests
```bash
# Run all auth tests (unit only, skips integration)
cd backend && go test ./internal/auth/... -v -short

# Run all auth tests including integration (requires test DB)
cd backend && TEST_DATABASE_URL="postgres://user:pass@localhost:5432/hr_suite_test" go test ./internal/auth/... -v

# Run a specific test
cd backend && go test ./internal/auth/... -v -run TestGenerateOTP

# Run with race detection
cd backend && go test ./internal/auth/... -v -race

# Run with coverage
cd backend && go test ./internal/auth/... -v -coverprofile=coverage.out
go tool cover -html=coverage.out
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| OTP "000000" (all zeros) | Valid OTP — must work | String-based comparison, not integer |
| OTP "099999" (leading zero) | 6 characters, not 5 | Store and compare as string, never convert to int |
| JWT with empty permissions array | Valid token, user has no permissions | `permissions: []` is valid in claims |
| Concurrent refresh requests | Only one succeeds, others get new tokens via rotation | Test with `t.Parallel()` or explicit concurrent goroutines |
| DB connection lost during OTP verify | 500 error, not 401 | Service maps DB errors to SYS_5xxx, not AUTH errors |
| Extremely long email | Rejected by validation | Max length check in handler validation |
| SQL injection in email field | No effect — parameterized queries | sqlc generates parameterized queries |

---

## 6. Testing

### How to Verify Tests Pass
- [ ] `go test ./internal/auth/... -v -short` — all unit tests pass
- [ ] `go test ./internal/auth/... -v` — all integration tests pass (with test DB)
- [ ] `go test ./internal/auth/... -race` — no race conditions detected
- [ ] `go test ./internal/auth/... -coverprofile=c.out && go tool cover -func=c.out` — check coverage %

### Target Coverage
| Area | Target |
|------|--------|
| OTP generation + hashing | 100% |
| JWT creation + validation | 100% |
| Rate limiter | 90%+ |
| Handler routes | 80%+ |
| Repository (integration) | 80%+ |

---

## 7. Done Checklist

- [ ] Pre-work: understand Go testing, table-driven tests, testify, httptest
- [ ] `service_test.go`: OTP generation, hashing, JWT, rate limiting unit tests
- [ ] `handler_test.go`: all 4 auth endpoints tested with httptest
- [ ] `repository_test.go`: OTP and refresh token CRUD integration tests
- [ ] `testhelpers_test.go`: shared fixtures, request builders, DB setup
- [ ] All unit tests pass: `go test -short ./internal/auth/... -v`
- [ ] All integration tests pass: `go test ./internal/auth/... -v`
- [ ] No race conditions: `go test -race ./internal/auth/...`
- [ ] Stolen refresh token detection tested (family revocation)
- [ ] Security: OTP constant-time response tested, cookie flags verified
- [ ] Committed: "M1-14: add auth test suite — unit, handler, and integration tests"
- [ ] Updated TRACKER.md
