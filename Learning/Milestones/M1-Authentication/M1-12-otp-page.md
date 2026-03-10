# Task M1-12: OTP Verification Page (Screen S02)

**Type:** UI
**Status:** NOT_STARTED
**Depends On:** M1-11 (Login page — navigates here with email in state)

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] React `useRef` — managing focus on individual input elements
- [ ] React `useEffect` — running a countdown timer, cleanup on unmount
- [ ] Controlled inputs — each OTP digit is a separate controlled `<input>`
- [ ] Clipboard API — intercepting paste events to fill all 6 digits
- [ ] React Router `useLocation` — reading state passed from previous page
- [ ] `setInterval` / `clearInterval` for countdown timer
- [ ] TypeScript `React.ClipboardEvent`, `React.KeyboardEvent`, `React.ChangeEvent` types

### Resources
- Read `Concepts/05-React-TypeScript.md` — Refs and Effects sections
- [React useRef Hook](https://react.dev/reference/react/useRef) — focus management pattern (10 min)
- [React useEffect cleanup](https://react.dev/learn/synchronizing-with-effects#how-to-handle-the-effect-firing-twice-in-development) (10 min)
- [MDN Clipboard API — paste event](https://developer.mozilla.org/en-US/docs/Web/API/Element/paste_event) (5 min)

### Self-Check (Answer Before Coding)
1. Why do we use `useRef` instead of `document.getElementById` to focus an input in React?
2. What happens if you don't return a cleanup function from a `useEffect` that creates a `setInterval`?
3. Why is each OTP digit a separate `<input>` instead of one `<input maxLength={6}>`?
4. How does `useLocation().state` work, and what happens if it's `null`?

---

## 2. Scope

### What This Task Produces
- OTP verification page with 6 separate digit inputs
- Auto-advance: typing a digit moves focus to next input
- Backspace: moves focus to previous input and clears it
- Paste support: pasting 6 digits fills all fields at once
- Countdown timer: 5 minutes displayed as `MM:SS`, starts on mount
- "Resend Code" button: disabled during 60-second cooldown after last send
- "Use different email" link: navigates back to Login page (S01)
- Attempt counter: displays "Attempt X of 3" after a failed verification
- Error states: invalid code, expired OTP, max attempts reached

### What This Task Does NOT Do
- No actual OTP verification (backend not built yet — use stub)
- No JWT cookie handling (that's M1-05/M1-09)
- No post-login routing to dashboard (wired up later)

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `frontend/src/features/auth/OTPPage.tsx` | OTP verification screen |
| CREATE | `frontend/src/features/auth/components/OTPInput.tsx` | Reusable 6-digit OTP input component |
| MODIFY | `frontend/src/features/auth/api.ts` | Add `verifyOTP` and `resendOTP` functions |
| MODIFY | `frontend/src/features/auth/schemas.ts` | Add OTP validation schema |
| MODIFY | `frontend/src/features/auth/types.ts` | Add OTP-related types |

---

## 3. Dependencies

### Task Dependencies
| Task | What It Provides |
|------|-----------------|
| M1-11 | Login page that navigates here with `{ email }` in router state |

### Package Dependencies
All packages already installed from M1-11. No new packages needed.

---

## 4. Implementation Flow

### Step-by-Step
1. **Add types** — `VerifyOTPRequest`, `VerifyOTPResponse` to types.ts
2. **Add Zod schema** — 6-digit string, all numeric
3. **Build OTPInput component** — 6 individual inputs with focus management
4. **Build OTPPage** — timer, resend, attempt counter, error display
5. **Add API stubs** — `verifyOTP()`, `resendOTP()`
6. **Add route** — register `/otp-verify` in React Router
7. **Guard route** — if no email in state, redirect to `/login`

### Additional Types
```typescript
// Add to frontend/src/features/auth/types.ts

export interface VerifyOTPRequest {
  email: string;
  otp: string; // 6-digit string like "482019"
}

export interface VerifyOTPResponse {
  message: string;
  // Tokens are set via httpOnly cookies — not in response body
}
```

### OTP Input Component
```tsx
// frontend/src/features/auth/components/OTPInput.tsx
import { useRef, useCallback } from "react";

interface OTPInputProps {
  value: string[];           // Array of 6 single-digit strings
  onChange: (value: string[]) => void;
  disabled?: boolean;
  hasError?: boolean;
}

export function OTPInput({ value, onChange, disabled, hasError }: OTPInputProps) {
  // One ref per input field
  const inputRefs = useRef<(HTMLInputElement | null)[]>([]);

  const focusInput = (index: number) => {
    if (index >= 0 && index < 6) {
      inputRefs.current[index]?.focus();
    }
  };

  const handleChange = (index: number, digit: string) => {
    // Only allow single digits
    if (digit && !/^\d$/.test(digit)) return;

    const newValue = [...value];
    newValue[index] = digit;
    onChange(newValue);

    // Auto-advance to next field
    if (digit && index < 5) {
      focusInput(index + 1);
    }
  };

  const handleKeyDown = (index: number, e: React.KeyboardEvent<HTMLInputElement>) => {
    if (e.key === "Backspace") {
      if (value[index]) {
        // Clear current field
        const newValue = [...value];
        newValue[index] = "";
        onChange(newValue);
      } else if (index > 0) {
        // Move to previous field and clear it
        focusInput(index - 1);
        const newValue = [...value];
        newValue[index - 1] = "";
        onChange(newValue);
      }
      e.preventDefault();
    }

    if (e.key === "ArrowLeft" && index > 0) {
      focusInput(index - 1);
      e.preventDefault();
    }

    if (e.key === "ArrowRight" && index < 5) {
      focusInput(index + 1);
      e.preventDefault();
    }
  };

  const handlePaste = useCallback(
    (e: React.ClipboardEvent) => {
      e.preventDefault();
      const pastedText = e.clipboardData.getData("text").trim();

      // Extract up to 6 digits from pasted text
      const digits = pastedText.replace(/\D/g, "").slice(0, 6).split("");

      if (digits.length === 0) return;

      const newValue = [...value];
      digits.forEach((digit, i) => {
        newValue[i] = digit;
      });
      onChange(newValue);

      // Focus the field after the last pasted digit
      const focusIndex = Math.min(digits.length, 5);
      focusInput(focusIndex);
    },
    [value, onChange]
  );

  const borderColor = hasError
    ? "border-red-500 focus:border-red-500"
    : "border-gray-300 focus:border-blue-500";

  return (
    <div className="flex justify-center gap-3" onPaste={handlePaste}>
      {Array.from({ length: 6 }).map((_, index) => (
        <input
          key={index}
          ref={(el) => {
            inputRefs.current[index] = el;
          }}
          type="text"
          inputMode="numeric"
          maxLength={1}
          value={value[index] || ""}
          onChange={(e) => handleChange(index, e.target.value)}
          onKeyDown={(e) => handleKeyDown(index, e)}
          disabled={disabled}
          className={`h-14 w-12 rounded-lg border-2 text-center text-2xl font-semibold
            outline-none transition-colors ${borderColor}
            disabled:bg-gray-100 disabled:text-gray-400`}
          autoFocus={index === 0}
          aria-label={`Digit ${index + 1} of 6`}
        />
      ))}
    </div>
  );
}
```

### OTP Page Component
```tsx
// frontend/src/features/auth/OTPPage.tsx
import { useState, useEffect } from "react";
import { useLocation, useNavigate, Link } from "react-router-dom";
import { useMutation } from "@tanstack/react-query";
import { Typography, Button, Alert, Card, Space } from "antd";

import { OTPInput } from "./components/OTPInput";
import { verifyOTP, resendOTP } from "./api";
import type { APIError } from "./types";

const { Title, Text } = Typography;

const OTP_EXPIRY_SECONDS = 5 * 60; // 5 minutes
const RESEND_COOLDOWN_SECONDS = 60; // 1 minute between resends

export function OTPPage() {
  const location = useLocation();
  const navigate = useNavigate();
  const email = (location.state as { email?: string })?.email;

  // --- Redirect if no email in state (direct URL access) ---
  useEffect(() => {
    if (!email) {
      navigate("/login", { replace: true });
    }
  }, [email, navigate]);

  // --- OTP digit state ---
  const [digits, setDigits] = useState<string[]>(Array(6).fill(""));

  // --- Countdown timer (5 min expiry) ---
  const [secondsLeft, setSecondsLeft] = useState(OTP_EXPIRY_SECONDS);
  const isExpired = secondsLeft <= 0;

  useEffect(() => {
    if (secondsLeft <= 0) return;

    const interval = setInterval(() => {
      setSecondsLeft((prev) => prev - 1);
    }, 1000);

    return () => clearInterval(interval); // Cleanup on unmount
  }, [secondsLeft]);

  const formatTime = (totalSeconds: number): string => {
    const minutes = Math.floor(totalSeconds / 60);
    const seconds = totalSeconds % 60;
    return `${minutes}:${seconds.toString().padStart(2, "0")}`;
  };

  // --- Resend cooldown ---
  const [resendCooldown, setResendCooldown] = useState(0);

  useEffect(() => {
    if (resendCooldown <= 0) return;

    const interval = setInterval(() => {
      setResendCooldown((prev) => prev - 1);
    }, 1000);

    return () => clearInterval(interval);
  }, [resendCooldown]);

  // --- Attempt counter ---
  const [attemptCount, setAttemptCount] = useState(0);
  const maxAttempts = 3;

  // --- Verify OTP mutation ---
  const verifyMutation = useMutation({
    mutationFn: verifyOTP,
    onSuccess: () => {
      // Tokens are set via httpOnly cookies by the backend
      // Navigate to dashboard (or wherever the app sends authenticated users)
      navigate("/dashboard", { replace: true });
    },
    onError: () => {
      setAttemptCount((prev) => prev + 1);
      // Clear digits so user can retry
      setDigits(Array(6).fill(""));
    },
  });

  // --- Resend OTP mutation ---
  const resendMutation = useMutation({
    mutationFn: resendOTP,
    onSuccess: () => {
      // Reset timer and cooldown
      setSecondsLeft(OTP_EXPIRY_SECONDS);
      setResendCooldown(RESEND_COOLDOWN_SECONDS);
      setAttemptCount(0);
      setDigits(Array(6).fill(""));
      verifyMutation.reset();
    },
  });

  // --- Submit handler ---
  const handleVerify = () => {
    const otp = digits.join("");
    if (otp.length !== 6 || !email) return;
    verifyMutation.mutate({ email, otp });
  };

  // Auto-submit when all 6 digits are filled
  useEffect(() => {
    const otp = digits.join("");
    if (otp.length === 6 && /^\d{6}$/.test(otp) && !verifyMutation.isPending) {
      handleVerify();
    }
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [digits]);

  // --- Resend handler ---
  const handleResend = () => {
    if (!email) return;
    resendMutation.mutate({ email });
  };

  // --- Error message extraction ---
  const getErrorMessage = (): string | null => {
    if (!verifyMutation.isError) return null;

    const err = verifyMutation.error as APIError;
    if (err?.error?.code === "AUTH_1003") return "Invalid code. Please check and try again.";
    if (err?.error?.code === "AUTH_1002") return "Code has expired. Please request a new one.";
    if (err?.error?.code === "AUTH_1004") return "Too many attempts. Please request a new code.";
    if (err?.error?.message) return err.error.message;
    return "Something went wrong. Please try again.";
  };

  const errorMessage = getErrorMessage();
  const isMaxAttemptsReached = attemptCount >= maxAttempts;
  const isDisabled =
    verifyMutation.isPending || isExpired || isMaxAttemptsReached;

  if (!email) return null; // Redirect is happening in useEffect

  return (
    <div className="flex min-h-screen items-center justify-center bg-gray-50 px-4">
      <Card className="w-full max-w-md">
        <Space direction="vertical" size="large" className="w-full text-center">
          <div>
            <Title level={3}>Enter Verification Code</Title>
            <Text type="secondary">
              We sent a 6-digit code to <Text strong>{email}</Text>
            </Text>
          </div>

          {/* Error Alert */}
          {errorMessage && (
            <Alert
              type="error"
              message={errorMessage}
              showIcon
              closable
              onClose={() => verifyMutation.reset()}
            />
          )}

          {/* Expired Alert */}
          {isExpired && !isMaxAttemptsReached && (
            <Alert
              type="warning"
              message="Your code has expired. Please request a new one."
              showIcon
            />
          )}

          {/* Max Attempts Alert */}
          {isMaxAttemptsReached && (
            <Alert
              type="error"
              message="Maximum attempts reached. Please request a new code."
              showIcon
            />
          )}

          {/* OTP Input */}
          <OTPInput
            value={digits}
            onChange={setDigits}
            disabled={isDisabled}
            hasError={verifyMutation.isError}
          />

          {/* Attempt Counter */}
          {attemptCount > 0 && !isMaxAttemptsReached && (
            <Text type="secondary">
              Attempt {attemptCount + 1} of {maxAttempts}
            </Text>
          )}

          {/* Countdown Timer */}
          {!isExpired && (
            <Text type="secondary">
              Code expires in{" "}
              <Text strong className={secondsLeft <= 60 ? "text-red-500" : ""}>
                {formatTime(secondsLeft)}
              </Text>
            </Text>
          )}

          {/* Verify Button (backup — auto-submit handles most cases) */}
          <Button
            type="primary"
            size="large"
            block
            onClick={handleVerify}
            loading={verifyMutation.isPending}
            disabled={digits.join("").length !== 6 || isDisabled}
          >
            Verify Code
          </Button>

          {/* Resend + Change Email */}
          <div className="flex items-center justify-between">
            <Button
              type="link"
              onClick={handleResend}
              disabled={resendCooldown > 0 || resendMutation.isPending}
              loading={resendMutation.isPending}
              size="small"
            >
              {resendCooldown > 0
                ? `Resend Code (${resendCooldown}s)`
                : "Resend Code"}
            </Button>

            <Link to="/login" className="text-sm">
              Use different email
            </Link>
          </div>
        </Space>
      </Card>
    </div>
  );
}
```

### API Additions
```typescript
// Add to frontend/src/features/auth/api.ts

export async function verifyOTP(data: VerifyOTPRequest): Promise<VerifyOTPResponse> {
  const response = await fetch(`${API_BASE}/auth/otp/verify`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    credentials: "include", // Important: include cookies for httpOnly tokens
    body: JSON.stringify(data),
  });

  if (!response.ok) {
    const errorBody = await response.json();
    throw errorBody;
  }

  return response.json();
}

export async function resendOTP(data: { email: string }): Promise<LoginResponse> {
  // Resend is the same as requesting a new OTP
  return requestOTP(data);
}

// --- TEMPORARY STUBS ---
// export async function verifyOTP(data: VerifyOTPRequest): Promise<VerifyOTPResponse> {
//   await new Promise((resolve) => setTimeout(resolve, 1000));
//   if (data.otp === "000000") {
//     throw { error: { code: "AUTH_1003", message: "Invalid OTP", traceId: "stub" } };
//   }
//   return { message: "Verified" };
// }
```

### Functional Flow
```
User arrives from /login with email in router state
  → No email? Redirect to /login immediately
  → Shows 6 digit inputs, timer starts at 5:00
  → User types digit → auto-advance to next input
  → User pastes "482019" → all 6 fields filled
  → All 6 digits filled → auto-submit (calls verifyOTP)
    → Pending: inputs disabled, button shows spinner
    → Success: navigate to /dashboard
    → Error:
      - Invalid code → Alert + increment attempt counter + clear digits
      - Expired → Alert suggesting resend
      - Max attempts → Alert + inputs disabled
  → Timer hits 0:00 → "Code expired" warning, inputs disabled
  → "Resend Code" clicked → new OTP requested, timer resets, cooldown starts (60s)
  → "Use different email" → navigate back to /login
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Direct URL to /otp-verify (no email in state) | Redirect to /login | `useEffect` checks `email`, calls `navigate("/login", { replace: true })` |
| Paste "48" (partial — less than 6 digits) | Fills first 2 fields, focus on 3rd | Paste handler fills available digits, focuses next empty |
| Paste "abc123" (mixed chars) | Extracts "123", fills 3 fields | `replace(/\D/g, "")` strips non-digits before filling |
| Paste "1234567890" (more than 6 digits) | Takes first 6 digits only | `.slice(0, 6)` |
| Timer expires while typing | Inputs become disabled, warning shown | `isExpired` flag disables OTPInput |
| Resend while previous request pending | Button stays disabled | `resendMutation.isPending` disables button |
| Click "Resend Code" multiple times rapidly | Only first fires, 60s cooldown starts | `resendCooldown > 0` disables button |
| 3 failed attempts, then try to type | Inputs disabled, must resend | `isMaxAttemptsReached` disables OTPInput |
| Resend resets attempt counter | Counter goes back to 0 | `handleResend` resets `attemptCount` |
| Browser back button from OTP page | Returns to login | Normal browser behavior, fine |
| Network error on verify | Generic error Alert shown | Caught by mutation, fallback message |

---

## 6. Testing

### How to Verify It Works
- [ ] Page renders when navigated from Login with email in state
- [ ] Redirects to /login if accessed directly (no email)
- [ ] Typing a digit auto-advances focus to next input
- [ ] Backspace clears current and moves to previous
- [ ] Pasting 6 digits fills all inputs and auto-submits
- [ ] Pasting partial digits fills available slots correctly
- [ ] Timer counts down from 5:00 and turns red under 1:00
- [ ] Timer reaching 0:00 disables inputs and shows warning
- [ ] "Resend Code" works and starts 60s cooldown
- [ ] "Resend Code" button shows countdown during cooldown
- [ ] Failed verify increments attempt counter display
- [ ] 3 failed attempts disables inputs with "max attempts" message
- [ ] "Use different email" link navigates to /login
- [ ] Arrow keys move focus left/right between inputs

### Manual Test Steps
```bash
# 1. Start frontend dev server
cd frontend && npm run dev

# 2. Go to /login, enter valid email, submit
#    → Should navigate to /otp-verify

# 3. On OTP page:
#    - Type "1" → focus moves to 2nd input
#    - Press Backspace → moves back to 1st, clears it
#    - Paste "123456" → all fields filled, auto-submits

# 4. Test with stubs:
#    - Stub success: any code except "000000" → navigates to /dashboard
#    - Stub failure: "000000" → error Alert, attempt counter increments

# 5. Test timer: temporarily set OTP_EXPIRY_SECONDS = 10 to see expiry behavior
```

---

## 7. Done Checklist

- [ ] Pre-work: understand useRef for focus, useEffect for timers, paste events
- [ ] `OTPInput` component: 6 inputs with auto-advance, backspace, paste support
- [ ] `OTPPage`: timer, resend, attempt counter, error display
- [ ] Auto-submit when all 6 digits entered
- [ ] Countdown timer with MM:SS format, turns red under 1 minute
- [ ] Resend button with 60-second cooldown
- [ ] "Use different email" link back to /login
- [ ] Route guard: redirect to /login if no email in state
- [ ] Attempt counter shows "Attempt X of 3"
- [ ] Max attempts disables further input
- [ ] API stubs work for verifyOTP and resendOTP
- [ ] Route registered in React Router config
- [ ] Committed: "M1-12: add OTP verification page with auto-advance input and countdown timer"
- [ ] Updated TRACKER.md
