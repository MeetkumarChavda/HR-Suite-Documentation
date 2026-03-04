# ⚡ FRONTEND_PRODUCTION_RULES.md — Performance, Operations & Production Readiness

> A frontend isn't production-ready when it looks nice. It's ready when it loads
> in 2 seconds on a 3G connection and works for a blind user.

---

## 1. Core Web Vitals (Non-Negotiable)

```
LCP < 2.5s | INP < 200ms | CLS < 0.1

Monitor with: Lighthouse, Vercel Speed Insights, web-vitals npm package
```

```tsx
// Report to analytics
import { useReportWebVitals } from 'next/web-vitals';
useReportWebVitals((metric) => {
  analytics.track('web-vital', { name: metric.name, value: metric.value, rating: metric.rating });
});
```

---

## 2. Bundle Optimization

### Tree Shaking & Dynamic Imports

```typescript
// ✅ Named imports
import { debounce } from 'lodash-es';     // ~600B
// ❌ import _ from 'lodash';              // ~70KB

// ✅ Lazy-load heavy components
const RichTextEditor = lazy(() => import('@/components/ui/RichTextEditor'));
const ChartDashboard = lazy(() => import('@/features/analytics/Dashboard'));

// ✅ Library-level splitting
const handleExportPDF = async () => {
  const { jsPDF } = await import('jspdf');
  const doc = new jsPDF();
};
```

### Bundle Budgets

```
First Load JS:     < 100KB gzipped
Per-route JS:      < 50KB
Total CSS:         < 50KB

Before adding ANY dependency check:
1. bundlephobia.com — gzipped size?
2. ESM exports? (tree-shakeable)
3. Can native APIs do this?
4. Maintenance — last commit < 6 months?
5. Transitive deps count?
```

---

## 3. Rendering Strategies

```
Static (SSG)      → Marketing, docs, rarely changing
ISR               → Blog, product pages (revalidate: 3600)
SSR               → SEO + per-request data
Client (CSR)      → Behind auth, real-time dashboards
Streaming SSR     → Progressive loading, multiple widgets

For B2B SaaS (OneOps):
  Login/Register:    Static + Client hydration
  Dashboard:         Client-side (behind auth)
  Ticket List:       Client-side with React Query
  Public KB/Docs:    ISR
```

### Server vs Client Components

```tsx
// ✅ Default to Server Components (zero JS shipped)
export default async function Page() {
  const config = await getConfig(); // server
  return (
    <PageLayout>
      <InteractiveWidget config={config} />  {/* 'use client' only here */}
    </PageLayout>
  );
}

// ✅ Push 'use client' as LOW as possible
// ❌ Never make entire page 'use client'
```

---

## 4. Caching Strategy

```typescript
// TanStack Query cache by data type
const CACHE_CONFIG = {
  featureFlags: { staleTime: 5 * 60_000 },    // Rarely changes
  userProfile:  { staleTime: 2 * 60_000 },
  ticketList:   { staleTime: 15_000 },         // Changes often
  ticketDetail: { staleTime: 30_000 },
  notifications: { staleTime: 0, refetchInterval: 30_000 },  // Real-time
};

// HTTP cache headers
// Static assets (hashed): Cache-Control: public, max-age=31536000, immutable
// API responses:          Cache-Control: private, max-age=30, stale-while-revalidate=60
// HTML pages:             Cache-Control: public, max-age=0, must-revalidate
```

---

## 5. Error Monitoring (Sentry)

```typescript
Sentry.init({
  dsn: env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.1,
  sampleRate: 1.0,
  ignoreErrors: [
    'ResizeObserver loop limit exceeded',
    /Loading chunk \d+ failed/,
  ],
  beforeSend(event) {
    if (event.user) { delete event.user.ip_address; delete event.user.email; }
    return event;
  },
});

// Custom error tracking
try {
  await submitTicket(data);
} catch (error) {
  Sentry.captureException(error, {
    extra: { ticketData: data, tenantId },
    tags: { feature: 'ticket-creation' },
  });
}
```

---

## 6. Network Resilience

```tsx
// ✅ Offline indicator
export function NetworkStatus() {
  const [isOnline, setIsOnline] = useState(navigator.onLine);
  useEffect(() => {
    const on = () => setIsOnline(true);
    const off = () => setIsOnline(false);
    window.addEventListener('online', on);
    window.addEventListener('offline', off);
    return () => { window.removeEventListener('online', on); window.removeEventListener('offline', off); };
  }, []);
  if (isOnline) return null;
  return (
    <div role="alert" className="fixed top-0 inset-x-0 z-toast bg-warning p-2 text-center text-sm">
      You are offline. Changes will sync when connection is restored.
    </div>
  );
}
```

---

## 7. Authentication Flow

```typescript
// Token management:
// 1. Login → access_token (15min) + refresh_token (httpOnly cookie)
// 2. API calls → attach access_token in header
// 3. 401 → auto-refresh with queue (prevent multiple refreshes)
// 4. Refresh fails → redirect to login

// ✅ Request queue during token refresh
let isRefreshing = false;
let failedQueue: Array<{ resolve: Function; reject: Function }> = [];

apiClient.interceptors.response.use(null, async (error) => {
  if (error.response?.status !== 401 || error.config._retry) return Promise.reject(error);
  
  if (isRefreshing) {
    return new Promise((resolve, reject) => {
      failedQueue.push({ resolve, reject });
    }).then((token) => {
      error.config.headers.Authorization = `Bearer ${token}`;
      return apiClient(error.config);
    });
  }
  
  error.config._retry = true;
  isRefreshing = true;
  try {
    const { accessToken } = await authApi.refresh();
    failedQueue.forEach(({ resolve }) => resolve(accessToken));
    failedQueue = [];
    error.config.headers.Authorization = `Bearer ${accessToken}`;
    return apiClient(error.config);
  } catch (refreshError) {
    failedQueue.forEach(({ reject }) => reject(refreshError));
    failedQueue = [];
    window.location.href = '/login';
    return Promise.reject(refreshError);
  } finally { isRefreshing = false; }
});

// ✅ On logout: clear ALL cached data
function handleLogout() {
  queryClient.clear();
  useAuthStore.getState().clearAuth();
  router.push('/login');
}
```

---

## 8. Real-Time Updates

```typescript
// ✅ WebSocket with auto-reconnect + React Query integration
export function useRealtimeUpdates() {
  const queryClient = useQueryClient();
  useEffect(() => {
    let reconnectAttempts = 0;
    function connect() {
      const ws = new WebSocket(env.NEXT_PUBLIC_WS_URL);
      ws.onopen = () => { reconnectAttempts = 0; };
      ws.onmessage = (event) => {
        const msg = JSON.parse(event.data);
        if (msg.type.startsWith('ticket.'))
          queryClient.invalidateQueries({ queryKey: ['tickets'] });
        if (msg.type === 'notification')
          queryClient.invalidateQueries({ queryKey: ['notifications'] });
      };
      ws.onclose = () => {
        const delay = Math.min(1000 * 2 ** reconnectAttempts++, 30_000);
        setTimeout(connect, delay);
      };
    }
    connect();
  }, [queryClient]);
}

// ✅ Polling fallback for simpler needs
useQuery({ queryKey: ['notifications'], queryFn: getUnread, refetchInterval: 15_000 });
```

---

## 9. Feature Flags (Frontend)

```tsx
// Type-safe flags
type FeatureFlags = { aiAssistant: boolean; bulkActions: boolean; exportPDF: boolean; };

export function useFeatureFlags() {
  const { data } = useQuery({
    queryKey: ['feature-flags'],
    queryFn: () => apiClient.get<FeatureFlags>('/api/v1/feature-flags'),
    staleTime: 5 * 60_000,
  });
  return data ?? DEFAULT_FLAGS;
}

// Feature gate component
function FeatureGate({ flag, children }: { flag: keyof FeatureFlags; children: React.ReactNode }) {
  const flags = useFeatureFlags();
  if (!flags[flag]) return null;
  return <>{children}</>;
}

<FeatureGate flag="aiAssistant"><AIPanel /></FeatureGate>
```

---

## 10. Multi-Tenancy (Frontend)

```typescript
// ✅ Tenant from auth, NOT from URL or user selection
const tenantId = useAuthStore((s) => s.user?.tenantId);

// ✅ Tenant-aware cache keys (prevent cross-tenant leaks)
const ticketKeys = {
  all: (tenantId: string) => ['tickets', tenantId] as const,
  list: (tenantId: string, filters: Filters) => ['tickets', tenantId, 'list', filters] as const,
};

// ✅ Clear cache on tenant switch or logout
queryClient.clear();
```

---

## 11. Environment Config

```typescript
// ✅ Type-safe with Zod — fail at build time if missing
import { z } from 'zod';
const envSchema = z.object({
  NEXT_PUBLIC_API_URL: z.string().url(),
  NEXT_PUBLIC_WS_URL: z.string().url(),
  NEXT_PUBLIC_ENV: z.enum(['development', 'staging', 'production']),
  NEXT_PUBLIC_SENTRY_DSN: z.string().optional(),
});
export const env = envSchema.parse(process.env);
// ❌ Never access process.env directly
```

---

## 12. Production Readiness Checklist

```
## Performance
□ Lighthouse > 90 all categories
□ LCP < 2.5s, INP < 200ms, CLS < 0.1
□ First Load JS < 100KB gzipped
□ Images: WebP, lazy, proper sizing
□ Code splitting at routes + heavy components
□ Web Vitals reporting

## Reliability
□ Error boundaries per feature
□ Sentry with source maps
□ Offline indicator + degradation
□ API retry with backoff
□ 404 and 500 error pages

## Security
□ No secrets in client bundle
□ CSP + security headers
□ XSS prevention (DOMPurify)
□ CSRF protection
□ Auth tokens in httpOnly cookies
□ npm audit passing

## Accessibility
□ WCAG 2.1 AA
□ Keyboard nav end-to-end
□ Screen reader tested
□ Contrast > 4.5:1
□ Focus indicators visible
□ prefers-reduced-motion

## Testing
□ Unit coverage > 70%
□ E2E critical flows
□ Visual regression
□ axe-core accessibility
□ Cross-browser (Chrome, FF, Safari, Edge)
□ Responsive (320px — 1440px)

## Monitoring
□ Web Vitals dashboard
□ Error rate alerts
□ Session recording (PostHog)
□ Bundle size CI check

## Deployment
□ Preview deploys per PR
□ Auto-rollback on error spike
□ CDN for static assets
□ Cache headers correct
□ Service worker (if applicable)

## DX
□ Dev server < 5s startup
□ Hot reload < 2s
□ TypeScript strict, zero @ts-ignore
□ ESLint + Prettier on save
□ Storybook for components
□ README with setup
```

---

> **"Performance is a feature. Accessibility is a requirement. Security is non-negotiable."**
>
