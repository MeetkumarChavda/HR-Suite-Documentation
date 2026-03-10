# Task M1-13: Session Expired Page + API Interceptor (Screen S03)

**Type:** UI
**Status:** NOT_STARTED
**Depends On:** M1-11 (Login page — "Log in again" navigates there)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Axios interceptors (or fetch wrapper pattern) — how to intercept every response globally
- [ ] HTTP 401 status code — what it means and when the server sends it
- [ ] React Router programmatic navigation from outside components
- [ ] Singleton pattern for API client (one instance shared across app)
- [ ] The difference between access token expiry (silent refresh) vs refresh token expiry (session over)

### Resources
- [Axios Interceptors Docs](https://axios-http.com/docs/interceptors) (10 min)
- Read `Concepts/04-Authentication-JWT.md` — Token refresh flow section
- [React Router — Navigation outside components](https://reactrouter.com/en/main/utils/redirect) (5 min)

### Self-Check (Answer Before Coding)
1. Why intercept 401 responses globally instead of handling them in each component?
2. What's the difference between a 401 (access token expired but refresh valid) and a 401 (session fully expired)?
3. Why should the interceptor NOT retry on 401 from the `/auth/refresh` endpoint itself?

---

## 2. Scope

### What This Task Produces
- Session Expired page: friendly message + "Log in again" button
- Centralized API client (Axios instance) with response interceptor
- 401 interceptor: catches expired session → redirects to Session Expired page
- Silent refresh attempt: on first 401, try `/auth/refresh` before giving up
- Shared API client that all features import from `lib/api-client.ts`

### What This Task Does NOT Do
- No actual JWT refresh logic (backend not built — use stubs)
- No token storage (tokens are in httpOnly cookies, managed by browser)

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `frontend/src/features/auth/SessionExpiredPage.tsx` | Session expired screen |
| CREATE | `frontend/src/lib/api-client.ts` | Centralized Axios instance with interceptor |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M1-11 | Login page at `/login` for the "Log in again" link |

### Package Dependencies
| Package | Install Command | Why |
|---------|----------------|-----|
| axios | `npm install axios` | HTTP client with interceptor support |

### Why Axios Over Fetch
- Fetch has no built-in interceptor pattern — you'd need a custom wrapper
- Axios interceptors are the standard approach for token refresh logic
- Axios automatically parses JSON responses
- The auth features (M1-11, M1-12) used `fetch` in stubs — this task migrates to Axios for production use

---

## 4. Implementation Flow

### Step-by-Step
1. **Create Session Expired page** — simple static page with message + button
2. **Set up Axios instance** — base URL, default headers, `withCredentials: true`
3. **Add response interceptor** — catch 401, attempt silent refresh, redirect if refresh fails
4. **Create navigation helper** — way to navigate from outside React components
5. **Refactor auth API calls** — update `api.ts` to use the shared Axios client

### Session Expired Page
```tsx
// frontend/src/features/auth/SessionExpiredPage.tsx
import { useNavigate } from "react-router-dom";
import { Button, Result } from "antd";
import { ClockCircleOutlined } from "@ant-design/icons";

export function SessionExpiredPage() {
  const navigate = useNavigate();

  const handleLoginAgain = () => {
    navigate("/login", { replace: true });
  };

  return (
    <div className="flex min-h-screen items-center justify-center bg-gray-50 px-4">
      <Result
        icon={<ClockCircleOutlined className="text-gray-400" />}
        title="Session Expired"
        subTitle="Your session has expired due to inactivity. Please log in again to continue."
        extra={
          <Button type="primary" size="large" onClick={handleLoginAgain}>
            Log in again
          </Button>
        }
      />
    </div>
  );
}
```

### Centralized API Client with Interceptor
```typescript
// frontend/src/lib/api-client.ts
import axios, { type AxiosError, type InternalAxiosRequestConfig } from "axios";

// --- Navigation helper (set by the app root) ---
// Because interceptors run outside React component tree, we need
// a way to trigger navigation. The app root sets this on mount.
let navigateToSessionExpired: (() => void) | null = null;

export function setNavigateFunction(fn: () => void) {
  navigateToSessionExpired = fn;
}

// --- Axios Instance ---
export const apiClient = axios.create({
  baseURL: "/api/v1",
  headers: { "Content-Type": "application/json" },
  withCredentials: true, // Send httpOnly cookies with every request
});

// --- Track if we're currently refreshing to avoid infinite loop ---
let isRefreshing = false;
let failedQueue: {
  resolve: (value?: unknown) => void;
  reject: (reason?: unknown) => void;
  config: InternalAxiosRequestConfig;
}[] = [];

const processQueue = (error: AxiosError | null) => {
  failedQueue.forEach(({ resolve, reject, config }) => {
    if (error) {
      reject(error);
    } else {
      resolve(apiClient(config));
    }
  });
  failedQueue = [];
};

// --- Response Interceptor ---
apiClient.interceptors.response.use(
  // Success: pass through
  (response) => response,

  // Error: handle 401
  async (error: AxiosError) => {
    const originalRequest = error.config as InternalAxiosRequestConfig & {
      _retry?: boolean;
    };

    // Only handle 401 (Unauthorized)
    if (error.response?.status !== 401) {
      return Promise.reject(error);
    }

    // Don't retry if this IS the refresh request (prevents infinite loop)
    if (originalRequest.url === "/auth/refresh") {
      // Refresh token itself expired — session is truly over
      navigateToSessionExpired?.();
      return Promise.reject(error);
    }

    // Don't retry if we already retried this request
    if (originalRequest._retry) {
      navigateToSessionExpired?.();
      return Promise.reject(error);
    }

    // If already refreshing, queue this request
    if (isRefreshing) {
      return new Promise((resolve, reject) => {
        failedQueue.push({ resolve, reject, config: originalRequest });
      });
    }

    // Attempt silent refresh
    originalRequest._retry = true;
    isRefreshing = true;

    try {
      await apiClient.post("/auth/refresh");
      // Refresh succeeded — new tokens set in cookies automatically
      processQueue(null);
      // Retry the original request
      return apiClient(originalRequest);
    } catch (refreshError) {
      // Refresh failed — session expired
      processQueue(refreshError as AxiosError);
      navigateToSessionExpired?.();
      return Promise.reject(refreshError);
    } finally {
      isRefreshing = false;
    }
  }
);
```

### Navigation Setup in App Root
```tsx
// Add this to your app root component (e.g., App.tsx)
import { useEffect } from "react";
import { useNavigate } from "react-router-dom";
import { setNavigateFunction } from "../lib/api-client";

export function App() {
  const navigate = useNavigate();

  useEffect(() => {
    setNavigateFunction(() => navigate("/session-expired", { replace: true }));
  }, [navigate]);

  // ... rest of App
}
```

### Refactored Auth API (using Axios)
```typescript
// Update frontend/src/features/auth/api.ts to use the shared client
import { apiClient } from "../../lib/api-client";
import type { LoginRequest, LoginResponse, VerifyOTPRequest, VerifyOTPResponse } from "./types";

export async function requestOTP(data: LoginRequest): Promise<LoginResponse> {
  const response = await apiClient.post<LoginResponse>("/auth/otp/request", data);
  return response.data;
}

export async function verifyOTP(data: VerifyOTPRequest): Promise<VerifyOTPResponse> {
  const response = await apiClient.post<VerifyOTPResponse>("/auth/otp/verify", data);
  return response.data;
}

export async function logout(): Promise<void> {
  await apiClient.post("/auth/logout");
}
```

### Functional Flow
```
Any API call returns 401
  → Interceptor catches it
  → Is this the /auth/refresh call itself? → YES: session expired → redirect to /session-expired
  → Already retried? → YES: session expired → redirect
  → Already refreshing? → YES: queue this request, wait for refresh result
  → Attempt POST /auth/refresh
    → Refresh succeeds: retry original request with new token
    → Refresh fails: redirect to /session-expired

/session-expired page
  → Shows "Session Expired" message
  → "Log in again" button → navigates to /login
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Multiple API calls fail with 401 simultaneously | Only one refresh attempt, others queued | `isRefreshing` flag + `failedQueue` pattern |
| Refresh endpoint itself returns 401 | Session truly expired, redirect immediately | Check `originalRequest.url === "/auth/refresh"` |
| Refresh succeeds but retried request still fails | Surface the new error normally | Retry happens once (`_retry` flag), then normal error flow |
| Network down during refresh | Redirect to session expired | `catch` block handles any refresh failure |
| User on session-expired page hits browser back | May see previous page briefly, but next API call will 401 again | Acceptable — no stale data is shown since queries will re-fetch |
| User bookmarks /session-expired | Page renders fine, button sends them to login | Static page, no dependencies |
| Infinite 401 loop | Prevented by `_retry` flag | Each request only retried once |

---

## 6. Testing

### How to Verify It Works
- [ ] `/session-expired` page renders with message and button
- [ ] "Log in again" button navigates to `/login`
- [ ] `apiClient` sends `withCredentials: true` (check browser dev tools)
- [ ] 401 on a normal API call triggers refresh attempt
- [ ] Refresh success → original request retried automatically
- [ ] Refresh failure → navigates to `/session-expired`
- [ ] 401 on `/auth/refresh` itself → immediate redirect (no infinite loop)
- [ ] Multiple simultaneous 401s → only one refresh, all retried after

### Manual Test Steps
```bash
# 1. Start frontend dev server
cd frontend && npm run dev

# 2. Visit /session-expired directly — should show the page
# 3. Click "Log in again" — should go to /login

# 4. Test interceptor (requires some creativity with stubs):
#    - In api-client.ts, temporarily add a test:
#
#    apiClient.get("/test-auth").then(console.log).catch(console.error);
#
#    - Use browser dev tools Network tab to verify:
#      a) Request goes out with credentials
#      b) On 401, refresh is attempted
#      c) On refresh failure, navigation occurs
```

### Stub for Testing Interceptor
```typescript
// Temporary test helper — add to browser console or a test component
import { apiClient } from "../lib/api-client";

// Simulate a 401 to test the interceptor flow
apiClient.interceptors.request.use((config) => {
  if (config.url === "/test-protected") {
    // Force a 401 for testing
    return Promise.reject({
      response: { status: 401 },
      config,
    });
  }
  return config;
});
```

---

## 7. Done Checklist

- [ ] Pre-work: understand Axios interceptors, 401 handling, navigation outside components
- [ ] `SessionExpiredPage.tsx` renders message + "Log in again" button
- [ ] `api-client.ts` creates Axios instance with `withCredentials: true`
- [ ] 401 interceptor attempts silent refresh before redirecting
- [ ] Refresh failure redirects to `/session-expired`
- [ ] Infinite loop prevention: `_retry` flag + refresh URL check
- [ ] Queue pattern: multiple 401s → single refresh → all retried
- [ ] `setNavigateFunction` called in App root
- [ ] Auth `api.ts` refactored to use shared `apiClient`
- [ ] Route registered: `/session-expired`
- [ ] Committed: "M1-13: add session expired page and Axios 401 interceptor with silent refresh"
- [ ] Updated TRACKER.md
