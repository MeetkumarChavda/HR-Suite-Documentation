# Task M1-11: Login Page (Screen S01)

**Type:** UI
**Status:** NOT_STARTED
**Depends On:** None (can build before backend — use API stubs)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] React functional components and JSX syntax
- [ ] Ant Design `Form`, `Input`, `Button`, `Typography`, `Alert` components
- [ ] React Hook Form (RHF) — `useForm`, `Controller`, form state (`isSubmitting`, `errors`)
- [ ] Zod schema validation and `@hookform/resolvers/zod`
- [ ] Controlled vs uncontrolled inputs in React
- [ ] React Router `useNavigate` for programmatic navigation
- [ ] TanStack Query `useMutation` for POST requests
- [ ] TypeScript strict mode: typing props, events, form values

### Resources
- Read `Concepts/05-React-TypeScript.md` — Forms section
- [React Hook Form — Get Started](https://react-hook-form.com/get-started) (15 min)
- [Zod Docs — Basic Usage](https://zod.dev/?id=basic-usage) (10 min)
- [Ant Design Form Component](https://ant.design/components/form) — skim examples (10 min)
- [TanStack Query — Mutations](https://tanstack.com/query/latest/docs/react/guides/mutations) (10 min)

### Self-Check (Answer Before Coding)
1. What is the difference between `register` (RHF native) and `Controller` (for Ant Design inputs)?
2. Why use `useMutation` instead of a plain `fetch` call in an `onSubmit` handler?
3. What does `formState.isSubmitting` give you that a manual `useState(false)` loading flag doesn't?
4. Why validate email format on the client AND the server?

---

## 2. Scope

### What This Task Produces
- Login page with email input and "Send OTP" button
- Client-side email validation (required, valid format, @company.com domain)
- Loading state while request is in flight
- Error display for: email not found, rate limited, network error
- On success: navigate to OTP verification page (S02) with email in state
- API client stub that can be swapped for real backend later

### What This Task Does NOT Do
- No actual OTP sending (backend not built yet — use stub)
- No OTP input (that's M1-12)
- No JWT handling (that's M1-05/M1-09)

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `frontend/src/features/auth/LoginPage.tsx` | Login screen component |
| CREATE | `frontend/src/features/auth/api.ts` | API client functions (stub for now) |
| CREATE | `frontend/src/features/auth/schemas.ts` | Zod validation schemas |
| CREATE | `frontend/src/features/auth/types.ts` | TypeScript types for auth |

---

## 3. Dependencies

### Task Dependencies
None — UI tasks are independent of backend.

### Package Dependencies
| Package | Install Command | Why |
|---------|----------------|-----|
| react-hook-form | `npm install react-hook-form` | Form state management |
| @hookform/resolvers | `npm install @hookform/resolvers` | Connect Zod to RHF |
| zod | `npm install zod` | Schema validation |
| @tanstack/react-query | Already installed (M0-02) | Server state / mutations |
| antd | Already installed (M0-02) | UI components |
| react-router-dom | Already installed (M0-02) | Navigation |

---

## 4. Implementation Flow

### Step-by-Step
1. **Define types** — `LoginRequest`, `LoginResponse`, API error shape
2. **Define Zod schema** — email required, valid email format, @company.com domain
3. **Create API stub** — `requestOTP(email)` that returns a Promise (fake delay for now)
4. **Build LoginPage component** — form with Ant Design Input, RHF validation, mutation
5. **Handle states** — loading, success (navigate), error (display message)
6. **Add route** — register `/login` route in React Router

### Types
```typescript
// frontend/src/features/auth/types.ts

export interface LoginRequest {
  email: string;
}

export interface LoginResponse {
  message: string;
  // Backend will return minimal info — no token here, just "OTP sent"
}

export interface APIError {
  error: {
    code: string;
    message: string;
    details?: { field: string; message: string }[];
    traceId: string;
  };
}
```

### Zod Schema
```typescript
// frontend/src/features/auth/schemas.ts
import { z } from "zod";

export const loginSchema = z.object({
  email: z
    .string()
    .min(1, "Email is required")
    .email("Please enter a valid email address")
    .refine(
      (email) => email.endsWith("@motadata.com"),
      "Please use your company email (@motadata.com)"
    ),
});

export type LoginFormValues = z.infer<typeof loginSchema>;
```

### API Client Stub
```typescript
// frontend/src/features/auth/api.ts
import type { LoginRequest, LoginResponse } from "./types";

const API_BASE = "/api/v1";

export async function requestOTP(data: LoginRequest): Promise<LoginResponse> {
  const response = await fetch(`${API_BASE}/auth/otp/request`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(data),
  });

  if (!response.ok) {
    const errorBody = await response.json();
    throw errorBody; // Will be caught by useMutation's onError
  }

  return response.json();
}

// --- TEMPORARY STUB (remove when backend is ready) ---
// Uncomment this and comment out the real function above to test UI without backend:
//
// export async function requestOTP(data: LoginRequest): Promise<LoginResponse> {
//   await new Promise((resolve) => setTimeout(resolve, 1500)); // fake network delay
//
//   // Simulate error for testing:
//   // throw { error: { code: "BIZ_3001", message: "Email not found. Contact your HR administrator.", traceId: "stub" } };
//   // throw { error: { code: "AUTH_1004", message: "Too many OTP requests. Try again in 5 minutes.", traceId: "stub" } };
//
//   return { message: "OTP sent successfully" };
// }
```

### Login Page Component
```tsx
// frontend/src/features/auth/LoginPage.tsx
import { useForm, Controller } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { useMutation } from "@tanstack/react-query";
import { useNavigate } from "react-router-dom";
import { Form, Input, Button, Typography, Alert, Card, Space } from "antd";
import { MailOutlined } from "@ant-design/icons";

import { loginSchema, type LoginFormValues } from "./schemas";
import { requestOTP } from "./api";
import type { APIError } from "./types";

const { Title, Text } = Typography;

export function LoginPage() {
  const navigate = useNavigate();

  const {
    control,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginFormValues>({
    resolver: zodResolver(loginSchema),
    defaultValues: { email: "" },
  });

  const otpMutation = useMutation({
    mutationFn: requestOTP,
    onSuccess: (_data, variables) => {
      // Navigate to OTP page, passing email via router state
      navigate("/otp-verify", { state: { email: variables.email } });
    },
  });

  const onSubmit = (data: LoginFormValues) => {
    otpMutation.mutate(data);
  };

  // Extract user-friendly error message from API error
  const getErrorMessage = (): string | null => {
    if (!otpMutation.isError) return null;

    const err = otpMutation.error as APIError;
    if (err?.error?.message) {
      return err.error.message;
    }

    // Network error (fetch failed entirely)
    return "Unable to connect to server. Please check your connection and try again.";
  };

  const errorMessage = getErrorMessage();

  return (
    <div className="flex min-h-screen items-center justify-center bg-gray-50 px-4">
      <Card className="w-full max-w-md">
        <Space direction="vertical" size="large" className="w-full">
          <div className="text-center">
            <Title level={3}>360 Feedback Platform</Title>
            <Text type="secondary">
              Enter your company email to receive a login code
            </Text>
          </div>

          {errorMessage && (
            <Alert
              type="error"
              message={errorMessage}
              showIcon
              closable
              onClose={() => otpMutation.reset()}
            />
          )}

          <form onSubmit={handleSubmit(onSubmit)}>
            <Space direction="vertical" size="middle" className="w-full">
              <div>
                <Controller
                  name="email"
                  control={control}
                  render={({ field }) => (
                    <Input
                      {...field}
                      prefix={<MailOutlined />}
                      placeholder="you@motadata.com"
                      size="large"
                      status={errors.email ? "error" : undefined}
                      disabled={otpMutation.isPending}
                      autoFocus
                    />
                  )}
                />
                {errors.email && (
                  <Text type="danger" className="mt-1 text-sm">
                    {errors.email.message}
                  </Text>
                )}
              </div>

              <Button
                type="primary"
                htmlType="submit"
                size="large"
                block
                loading={otpMutation.isPending}
              >
                Send OTP
              </Button>
            </Space>
          </form>
        </Space>
      </Card>
    </div>
  );
}
```

### Functional Flow
```
User opens /login
  → Sees email input + "Send OTP" button
  → Types email → Zod validates on submit
    → Invalid? Show inline error below input
    → Valid? Call requestOTP mutation
      → Loading: button shows spinner, input disabled
      → Success: navigate to /otp-verify with email in state
      → Error (API): show Alert with server error message
      → Error (network): show "Unable to connect" Alert
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Empty email, click Send | Inline error: "Email is required" | Zod `min(1)` validation |
| Invalid email format (e.g., "abc") | Inline error: "Please enter a valid email address" | Zod `.email()` |
| Valid email but wrong domain (e.g., user@gmail.com) | Inline error: "Please use your company email (@motadata.com)" | Zod `.refine()` |
| Email not in system | Alert: "Email not found. Contact your HR administrator." | API returns `BIZ_3001`, display in Alert |
| Rate limited (too many OTP requests) | Alert: "Too many OTP requests. Try again in X minutes." | API returns `AUTH_1004`, display in Alert |
| Network error (server down) | Alert: "Unable to connect to server." | `fetch` throws, caught by mutation |
| Double-click Send button | Only one request fires | `isPending` disables button + shows loading |
| User navigates directly to /otp-verify without email | Redirect back to /login | OTP page checks for state.email (M1-12 handles this) |

---

## 6. Testing

### How to Verify It Works
- [ ] Page renders at `/login` route
- [ ] Empty submit shows "Email is required"
- [ ] `user@gmail.com` shows domain error
- [ ] `valid@motadata.com` triggers mutation (check network tab or stub console log)
- [ ] Button shows loading spinner during request
- [ ] Input is disabled during request
- [ ] Successful response navigates to `/otp-verify`
- [ ] API error response displays in Alert component
- [ ] Alert is dismissible (X button resets mutation state)

### Manual Test Steps
```bash
# 1. Start frontend dev server
cd frontend && npm run dev

# 2. Open http://localhost:5173/login

# 3. Test validation:
#    - Click "Send OTP" with empty field → error shown
#    - Type "abc" → error shown
#    - Type "user@gmail.com" → domain error shown

# 4. Test stub responses:
#    - Use the stub in api.ts to test success/error flows
#    - Toggle between success and error stubs to verify both paths
```

---

## 7. Done Checklist

- [ ] Pre-work: understand RHF + Controller, Zod schemas, useMutation
- [ ] `LoginPage.tsx` renders email input + Send OTP button
- [ ] Zod schema validates: required, email format, company domain
- [ ] `useMutation` calls `requestOTP` on submit
- [ ] Loading state: button spinner + disabled input
- [ ] Error state: Alert with API error message or network error fallback
- [ ] Success: navigates to `/otp-verify` with email in router state
- [ ] API stub works for testing without backend
- [ ] Route registered in React Router config
- [ ] Committed: "M1-11: add login page with email validation and OTP request"
- [ ] Updated TRACKER.md
