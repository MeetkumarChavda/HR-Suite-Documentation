# 🎨 Frontend Engineering Rules — React / TypeScript / Production-Grade UI

> These rules encode 10–20 years of battle-tested frontend engineering wisdom from
> organizations like Google, Meta, Airbnb, Vercel, Shopify, and Stripe.
> Follow them religiously. Deviate only with written justification in a design doc.

---

## Table of Contents

1. [Project Structure &amp; Code Organization](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#1-project-structure--code-organization)
2. [TypeScript Best Practices](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#2-typescript-best-practices)
3. [React Component Architecture](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#3-react-component-architecture)
4. [State Management](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#4-state-management)
5. [Data Fetching &amp; Server State](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#5-data-fetching--server-state)
6. [Styling &amp; Design System](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#6-styling--design-system)
7. [Forms &amp; Validation](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#7-forms--validation)
8. [Routing &amp; Navigation](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#8-routing--navigation)
9. [Error Handling &amp; Boundaries](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#9-error-handling--boundaries)
10. [Performance Optimization](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#10-performance-optimization)
11. [Accessibility (a11y)](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#11-accessibility-a11y)
12. [Testing](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#12-testing)
13. [Security](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#13-security)
14. [Internationalization (i18n)](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#14-internationalization-i18n)
15. [Build, Bundle &amp; CI/CD](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#15-build-bundle--cicd)
16. [Code Review Standards](https://claude.ai/chat/41e31fce-b97d-4719-9b75-040f04cb8477#16-code-review-standards)

---

## 1. Project Structure & Code Organization

### 1.1 Standard Layout (Feature-Based)

```
/
├── public/                         # Static assets (favicon, robots.txt)
├── src/
│   ├── app/                        # Next.js App Router (or pages/)
│   │   ├── (auth)/                 # Route groups
│   │   │   ├── login/
│   │   │   └── register/
│   │   ├── (dashboard)/
│   │   │   ├── tickets/
│   │   │   │   ├── page.tsx
│   │   │   │   ├── loading.tsx
│   │   │   │   ├── error.tsx
│   │   │   │   └── layout.tsx
│   │   │   └── assets/
│   │   ├── api/                    # API routes (BFF layer)
│   │   ├── layout.tsx
│   │   └── global.css
│   │
│   ├── features/                   # Feature modules (core business logic)
│   │   ├── tickets/
│   │   │   ├── components/
│   │   │   │   ├── TicketCard.tsx
│   │   │   │   ├── TicketForm.tsx
│   │   │   │   └── TicketTable.tsx
│   │   │   ├── hooks/
│   │   │   │   ├── useTickets.ts
│   │   │   │   └── useTicketMutation.ts
│   │   │   ├── api/
│   │   │   │   └── tickets.api.ts
│   │   │   ├── types/
│   │   │   │   └── ticket.types.ts
│   │   │   ├── utils/
│   │   │   └── index.ts            # Public barrel export
│   │   ├── assets/
│   │   ├── users/
│   │   └── endpoints/
│   │
│   ├── components/                 # Shared UI components
│   │   ├── ui/                     # Primitives (Button, Input, Modal)
│   │   │   ├── Button/
│   │   │   │   ├── Button.tsx
│   │   │   │   ├── Button.test.tsx
│   │   │   │   └── index.ts
│   │   │   ├── Input/
│   │   │   ├── Modal/
│   │   │   ├── DataTable/
│   │   │   └── index.ts
│   │   ├── layout/                 # Sidebar, Header, PageLayout
│   │   └── feedback/               # Toast, Alert, Skeleton, Empty State
│   │
│   ├── hooks/                      # Shared custom hooks
│   │   ├── useDebounce.ts
│   │   ├── useMediaQuery.ts
│   │   ├── useLocalStorage.ts
│   │   └── useClickOutside.ts
│   │
│   ├── lib/                        # Core utilities & configurations
│   │   ├── api-client.ts
│   │   ├── auth.ts
│   │   ├── constants.ts
│   │   ├── env.ts
│   │   └── utils.ts
│   │
│   ├── stores/                     # Global state (Zustand/Jotai)
│   │   ├── auth.store.ts
│   │   └── ui.store.ts
│   │
│   ├── types/                      # Shared TypeScript types
│   │   ├── api.types.ts
│   │   ├── common.types.ts
│   │   └── env.d.ts
│   │
│   ├── styles/                     # Global styles & theme
│   │   ├── tokens.css
│   │   ├── reset.css
│   │   └── typography.css
│   │
│   └── config/
│       └── feature-flags.ts
│
├── tests/                          # E2E tests (Playwright)
│   ├── tickets.spec.ts
│   └── auth.spec.ts
├── .eslintrc.cjs
├── .prettierrc
├── tsconfig.json
├── tailwind.config.ts
├── next.config.ts
└── package.json
```

### 1.2 Rules

* **Feature-first, not layer-first.** Group by feature (`features/tickets/`), not by type.
* **`features/` own their business logic.** Each feature has its own components, hooks, API layer, types. Features should be deletable without breaking other features.
* **`components/ui/` are design-system primitives.** Zero business logic. Reusable across any feature.
* **One component per file.** Named export matching filename. No anonymous default exports.
* **Barrel exports (`index.ts`) at feature boundaries.** `import { TicketCard } from '@/features/tickets'` — NOT deep imports.
* **No circular dependencies.** Features never import from each other directly.
* **`lib/` is for pure utilities.** No React imports. No side effects.
* **Absolute imports always.** `@/features/tickets` not `../../../features/tickets`.
* **Co-locate tests with source.** E2E tests in `/tests/`.

---

## 2. TypeScript Best Practices

### 2.1 Strict Mode (Non-Negotiable)

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "exactOptionalPropertyTypes": true,
    "forceConsistentCasingInFileNames": true,
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] }
  }
}
```

### 2.2 Type Design

```typescript
// ✅ Use type for data shapes, interface for contracts
type Ticket = {
  id: string;
  title: string;
  status: TicketStatus;
  priority: Priority;
  assignedTo: string | null;
  createdAt: string;
  updatedAt: string;
};

// ✅ Discriminated unions for state machines
type TicketStatus = 'open' | 'in_progress' | 'resolved' | 'closed';
type Priority = 'low' | 'medium' | 'high' | 'critical';

// ✅ const assertion for enums
const PRIORITY = {
  LOW: 'low',
  MEDIUM: 'medium',
  HIGH: 'high',
  CRITICAL: 'critical',
} as const;

type Priority = typeof PRIORITY[keyof typeof PRIORITY];

// ✅ API response types
type ApiResponse<T> = {
  data: T;
  pagination?: PaginationMeta;
};

type ApiError = {
  error: {
    code: string;
    message: string;
    details?: Record<string, string>;
    traceId: string;
  };
};

// ✅ Component prop types — explicit, documented
type TicketCardProps = {
  ticket: Ticket;
  onResolve?: (ticketId: string) => void;
  isLoading?: boolean;
  variant?: 'default' | 'compact';
};

// ✅ Use Zod for runtime validation of external data
import { z } from 'zod';

const TicketSchema = z.object({
  id: z.string().uuid(),
  title: z.string().min(1).max(500),
  status: z.enum(['open', 'in_progress', 'resolved', 'closed']),
  priority: z.enum(['low', 'medium', 'high', 'critical']),
  assignedTo: z.string().uuid().nullable(),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime(),
});

type Ticket = z.infer<typeof TicketSchema>;

// ✅ Prefer unknown over any
function parseJSON(raw: string): unknown {
  return JSON.parse(raw);
}

// ✅ Use type guards for narrowing
function isTicket(value: unknown): value is Ticket {
  return typeof value === 'object' && value !== null && 'id' in value;
}

// ✅ Generic types for reusable patterns
type AsyncState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

// ❌ NEVER:
// any, @ts-ignore, as Type (prefer guards), ! (non-null assertion)
// enum (use const objects), object, {}
```

---

## 3. React Component Architecture

### 3.1 Component Design Rules

```tsx
// ✅ Functional components, named exports, destructured props

export function TicketCard({ ticket, onResolve, variant = 'default' }: TicketCardProps) {
  // 1. Hooks at the top
  const [isExpanded, setIsExpanded] = useState(false);
  const { mutate: resolve, isPending } = useResolveMutation();
  
  // 2. Derived state (computed — no useState for derived data)
  const isOverdue = new Date(ticket.dueDate) < new Date();
  const canResolve = ticket.status === 'open' || ticket.status === 'in_progress';
  
  // 3. Event handlers (handle* prefix)
  const handleResolve = useCallback(() => {
    resolve(ticket.id, { onSuccess: () => onResolve?.(ticket.id) });
  }, [ticket.id, resolve, onResolve]);
  
  // 4. Early returns
  if (!ticket) return null;
  
  // 5. Render
  return (
    <article className={cn('ticket-card', variant === 'compact' && 'ticket-card--compact')}>
      <h3>{ticket.title}</h3>
      <StatusBadge status={ticket.status} />
      {canResolve && (
        <Button onClick={handleResolve} loading={isPending}>Resolve</Button>
      )}
    </article>
  );
}
```

### 3.2 Component Hierarchy

```
Page Components (route-level)
  └── Feature Components (business logic, data fetching)
       └── UI Components (presentational, design system)
            └── Primitives (Button, Input, Icon)

Rules:
1. PAGE: fetch data, handle routing, compose features
2. FEATURE: business logic, connect to stores/API
3. UI: ZERO business logic, controlled via props
4. PRIMITIVES: atoms of the design system
```

### 3.3 Composition Patterns

```tsx
// ✅ Compound components
<Tabs defaultValue="details">
  <Tabs.Tab value="details">Details</Tabs.Tab>
  <Tabs.Tab value="history">History</Tabs.Tab>
  <Tabs.Panel value="details"><TicketDetails /></Tabs.Panel>
  <Tabs.Panel value="history"><TicketHistory /></Tabs.Panel>
</Tabs>

// ✅ Render props for flexible rendering
<DataList items={tickets} renderItem={(t) => <TicketRow ticket={t} />} />

// ✅ Polymorphic components
<Button>Click me</Button>
<Button as="a" href="/tickets">View</Button>
<Button as={Link} to="/tickets">View</Button>
```

### 3.4 Anti-Patterns

```tsx
// ❌ Prop drilling 5+ levels → Use context or state management
// ❌ God component (200+ lines) → Extract hooks & sub-components
// ❌ useState for derived data → Just compute it
// ❌ useEffect for event handling → Call in the handler directly
// ❌ Index as key in dynamic lists → Use stable unique ID
// ❌ Inline objects in JSX → Hoist or useMemo
```

---

## 4. State Management

### 4.1 State Decision Tree

```
Where should this state live?

1. URL state → Filters, pagination, sort, active tab → useSearchParams()
2. Server state → API data → TanStack Query (React Query)
3. Form state → User input → React Hook Form + Zod
4. Local UI state → Open/closed, hover → useState
5. Shared UI state → Sidebar, theme, toasts → Zustand
6. Complex cross-feature → Cart, wizard → Zustand with slices

RULE: Most "state management" problems are "server state caching" → React Query.
```

### 4.2 Zustand (Recommended for Client State)

```typescript
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

type UIState = {
  sidebarOpen: boolean;
  theme: 'light' | 'dark' | 'system';
  toggleSidebar: () => void;
  setTheme: (theme: UIState['theme']) => void;
};

export const useUIStore = create<UIState>()(
  devtools(
    persist(
      (set) => ({
        sidebarOpen: true,
        theme: 'system',
        toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
        setTheme: (theme) => set({ theme }),
      }),
      { name: 'ui-store' }
    )
  )
);

// ✅ Use selectors to prevent re-renders
const isOpen = useUIStore((s) => s.sidebarOpen);
// NOT: const { sidebarOpen } = useUIStore();
```

### 4.3 State Rules

```
1. ✅ Minimize state. Compute what you can.
2. ✅ URL is state. Filters & pagination belong in the URL.
3. ✅ Server state ≠ client state. Don't duplicate API data.
4. ✅ Single source of truth.
5. ❌ Never store derived values. Never put form data in global state.
6. ❌ Never useEffect to sync two pieces of state.
7. ❌ Never Redux for new projects. Zustand is simpler.
```

---

## 5. Data Fetching & Server State

### 5.1 TanStack Query

```typescript
// ✅ API layer separate from hooks
export const ticketsApi = {
  list: (params: TicketFilterParams) =>
    apiClient.get<ApiResponse<Ticket[]>>('/api/v1/tickets', { params }),
  get: (id: string) =>
    apiClient.get<Ticket>(`/api/v1/tickets/${id}`),
  create: (data: CreateTicketInput) =>
    apiClient.post<Ticket>('/api/v1/tickets', data),
  update: (id: string, data: UpdateTicketInput) =>
    apiClient.patch<Ticket>(`/api/v1/tickets/${id}`, data),
  delete: (id: string) =>
    apiClient.delete(`/api/v1/tickets/${id}`),
};

// ✅ Query key factory
export const ticketKeys = {
  all: ['tickets'] as const,
  lists: () => [...ticketKeys.all, 'list'] as const,
  list: (filters: TicketFilterParams) => [...ticketKeys.lists(), filters] as const,
  details: () => [...ticketKeys.all, 'detail'] as const,
  detail: (id: string) => [...ticketKeys.details(), id] as const,
};

// ✅ Custom hooks
export function useTickets(filters: TicketFilterParams) {
  return useQuery({
    queryKey: ticketKeys.list(filters),
    queryFn: () => ticketsApi.list(filters),
    staleTime: 30_000,
    placeholderData: keepPreviousData,
  });
}

// ✅ Mutations with optimistic updates
export function useUpdateTicket() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: ({ id, data }: { id: string; data: UpdateTicketInput }) =>
      ticketsApi.update(id, data),
    onMutate: async ({ id, data }) => {
      await queryClient.cancelQueries({ queryKey: ticketKeys.detail(id) });
      const previous = queryClient.getQueryData<Ticket>(ticketKeys.detail(id));
      queryClient.setQueryData<Ticket>(ticketKeys.detail(id), (old) =>
        old ? { ...old, ...data } : old
      );
      return { previous };
    },
    onError: (_err, { id }, context) => {
      if (context?.previous) {
        queryClient.setQueryData(ticketKeys.detail(id), context.previous);
      }
    },
    onSettled: (_data, _err, { id }) => {
      queryClient.invalidateQueries({ queryKey: ticketKeys.detail(id) });
    },
  });
}
```

### 5.2 API Client

```typescript
import axios, { AxiosError } from 'axios';

export const apiClient = axios.create({
  baseURL: env.NEXT_PUBLIC_API_URL,
  timeout: 30_000,
});

// Request — attach auth token + request ID
apiClient.interceptors.request.use((config) => {
  const token = getAccessToken();
  if (token) config.headers.Authorization = `Bearer ${token}`;
  config.headers['X-Request-ID'] = crypto.randomUUID();
  return config;
});

// Response — handle 401 refresh, global error toasts
apiClient.interceptors.response.use(
  (response) => response.data,
  async (error: AxiosError<ApiError>) => {
    if (error.response?.status === 401) {
      try { await refreshToken(); return apiClient.request(error.config!); }
      catch { redirectToLogin(); }
    }
    if (error.response?.status === 429) toast.error('Too many requests.');
    if (error.response?.status && error.response.status >= 500) toast.error('Something went wrong.');
    return Promise.reject(error);
  }
);
```

### 5.3 Data Fetching Rules

```
1. ✅ ALL server data through TanStack Query.
2. ✅ Query keys are structured factories.
3. ✅ Set appropriate staleTime.
4. ✅ Optimistic updates for immediate feedback.
5. ✅ Show skeletons, not spinners.
6. ✅ Prefetch on hover for instant navigation.
7. ❌ Never fetch in useEffect.
8. ❌ Never store API responses in useState/Zustand.
9. ❌ Never make API calls in UI components directly.
```

---

## 6. Styling & Design System

### 6.1 Design Token System

```css
:root {
  --color-text-primary:    #111827;
  --color-text-secondary:  #6b7280;
  --color-surface:         #ffffff;
  --color-surface-raised:  #f9fafb;
  --color-border:          #e5e7eb;
  --color-border-focus:    #3b82f6;
  --color-brand:           #3b82f6;
  --color-success:         #10b981;
  --color-warning:         #f59e0b;
  --color-error:           #ef4444;

  --space-1: 0.25rem; --space-2: 0.5rem; --space-3: 0.75rem;
  --space-4: 1rem; --space-6: 1.5rem; --space-8: 2rem;

  --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
  --shadow-md: 0 4px 6px rgba(0,0,0,0.07);

  --duration-fast: 150ms;
  --duration-normal: 200ms;
  --easing-default: cubic-bezier(0.4, 0, 0.2, 1);

  --z-dropdown: 1000; --z-sticky: 1100; --z-modal: 1300;
  --z-popover: 1400; --z-toast: 1500; --z-tooltip: 1600;
}

[data-theme='dark'] {
  --color-text-primary:   #f9fafb;
  --color-text-secondary: #9ca3af;
  --color-surface:        #111827;
  --color-border:         #374151;
}
```

### 6.2 Tailwind + cn() Pattern

```tsx
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

function Badge({ variant, children }: BadgeProps) {
  return (
    <span className={cn(
      'inline-flex items-center rounded-full px-2 py-0.5 text-xs font-medium',
      variant === 'success' && 'bg-green-100 text-green-800',
      variant === 'warning' && 'bg-amber-100 text-amber-800',
      variant === 'error'   && 'bg-red-100 text-red-800',
    )}>
      {children}
    </span>
  );
}
```

### 6.3 Styling Rules

```
1. ✅ Design tokens in CSS variables. Components consume tokens, NEVER raw values.
2. ✅ Tailwind for utilities. Custom CSS only for complex animations.
3. ✅ cn() for conditional/merged classes.
4. ✅ Dark mode via CSS variable overrides.
5. ✅ 4px base grid. Consistent z-index scale.
6. ❌ No inline styles. No !important. No magic numbers. No CSS-in-JS.
```

---

## 7. Forms & Validation

```tsx
// ✅ React Hook Form + Zod
const createTicketSchema = z.object({
  title: z.string().min(1, 'Title is required').max(500),
  description: z.string().max(10_000).optional(),
  priority: z.enum(['low', 'medium', 'high', 'critical']),
  tags: z.array(z.string().max(50)).max(10).optional(),
});

type CreateTicketFormData = z.infer<typeof createTicketSchema>;

export function CreateTicketForm({ onSuccess }: { onSuccess?: () => void }) {
  const { mutate: createTicket, isPending } = useCreateTicket();
  const { register, handleSubmit, reset, formState: { errors, isDirty } } = useForm<CreateTicketFormData>({
    resolver: zodResolver(createTicketSchema),
    defaultValues: { title: '', priority: 'medium', tags: [] },
    mode: 'onBlur',
  });

  const onSubmit = handleSubmit((data) => {
    createTicket(data, {
      onSuccess: () => { reset(); onSuccess?.(); toast.success('Ticket created'); },
      onError: (e) => toast.error(e.message || 'Failed to create ticket'),
    });
  });

  return (
    <form onSubmit={onSubmit} noValidate>
      <FormField label="Title" error={errors.title?.message} required>
        <Input {...register('title')} aria-invalid={!!errors.title} autoFocus />
      </FormField>
      <FormField label="Priority" error={errors.priority?.message} required>
        <Select {...register('priority')}>
          <option value="low">Low</option>
          <option value="medium">Medium</option>
          <option value="high">High</option>
          <option value="critical">Critical</option>
        </Select>
      </FormField>
      <Button type="submit" loading={isPending} disabled={!isDirty || isPending}>
        Create Ticket
      </Button>
    </form>
  );
}
```

### Form Rules

```
1. ✅ Zod schema = single source of truth.
2. ✅ Validate on blur. Show errors inline below field.
3. ✅ Disable submit when pristine or invalid.
4. ✅ Loading state on submit button. Reset after success.
5. ✅ Confirm before discarding unsaved changes.
6. ❌ Never controlled inputs for every keystroke unless needed.
```

---

## 8. Routing & Navigation

```tsx
// ✅ URL as state for filters
export function TicketFilters() {
  const router = useRouter();
  const searchParams = useSearchParams();
  const pathname = usePathname();

  const updateFilter = useCallback((key: string, value: string | null) => {
    const params = new URLSearchParams(searchParams.toString());
    value ? params.set(key, value) : params.delete(key);
    params.delete('page');
    router.push(`${pathname}?${params.toString()}`);
  }, [router, searchParams, pathname]);

  return (
    <Select value={searchParams.get('status') ?? ''}
      onChange={(e) => updateFilter('status', e.target.value || null)}>
      <option value="">All</option>
      <option value="open">Open</option>
    </Select>
  );
}

// ✅ Prefetch on hover
<Link href={`/tickets/${ticket.id}`} prefetch={true}>{ticket.title}</Link>

// ✅ Route guards via middleware.ts
export function middleware(request: NextRequest) {
  const token = request.cookies.get('auth-token');
  if (!token && !request.nextUrl.pathname.startsWith('/login'))
    return NextResponse.redirect(new URL('/login', request.url));
}
```

---

## 9. Error Handling & Boundaries

```tsx
// ✅ Granular error boundaries per feature
export default function DashboardPage() {
  return (
    <PageLayout>
      <ErrorBoundary fallback={<WidgetError title="Ticket Stats" />}>
        <Suspense fallback={<StatsSkeleton />}>
          <TicketStats />
        </Suspense>
      </ErrorBoundary>
      <ErrorBoundary fallback={<WidgetError title="Activity" />}>
        <Suspense fallback={<ActivitySkeleton />}>
          <RecentActivity />
        </Suspense>
      </ErrorBoundary>
    </PageLayout>
  );
}
```

### Error Rules

```
1. ✅ Error boundaries at feature level. Always show recovery action.
2. ✅ Log to Sentry/Datadog. Show friendly messages.
3. ✅ Toast for action failures. Inline for form errors.
4. ❌ Never swallow errors. Never show raw API errors.
5. ❌ Never let sidebar error crash main content.
```

---

## 10. Performance Optimization

```tsx
// ✅ React.memo for expensive components
export const TicketRow = memo(function TicketRow({ ticket }: TicketRowProps) { ... });

// ✅ useMemo for expensive computations
const filtered = useMemo(() =>
  tickets.filter(matchesSearch).sort(compareFn),
  [tickets, searchQuery, sortBy]
);

// ✅ Virtualization for 100+ items
import { useVirtualizer } from '@tanstack/react-virtual';

// ✅ Code splitting
const Analytics = lazy(() => import('@/features/tickets/components/Analytics'));

// ✅ Dynamic import for heavy libs
const handleExport = async () => {
  const { exportToCSV } = await import('@/lib/export');
  exportToCSV(tickets, 'tickets.csv');
};
```

### Performance Rules

```
1. ✅ Measure first (React Profiler, Lighthouse).
2. ✅ Code-split at route level. Lazy-load heavy components.
3. ✅ Virtualize lists 100+ items. Debounce inputs 300ms.
4. ✅ Optimize images (WebP, lazy, proper sizing).
5. ❌ Never premature optimize. Never memoize everything.
```

---

## 11. Accessibility (a11y) — WCAG 2.1 AA

```tsx
// ✅ Semantic HTML
<main><h1>Tickets</h1><nav aria-label="Filters">...</nav></main>

// ✅ Interactive elements
<button aria-label="Close" aria-expanded={isOpen} aria-controls="menu">
  <XIcon aria-hidden="true" />
</button>

// ✅ Form accessibility
<label htmlFor="priority">Priority</label>
<select id="priority" aria-required="true" aria-invalid={!!error}
  aria-describedby={error ? 'priority-error' : undefined}>
</select>
{error && <p id="priority-error" role="alert">{error}</p>}

// ✅ Focus management in modals
// ✅ Skip link
<a href="#main" className="sr-only focus:not-sr-only">Skip to content</a>
// ✅ Live regions
<div aria-live="polite">{message}</div>
```

### Accessibility Rules

```
1. ✅ All interactive elements keyboard-reachable.
2. ✅ Visible focus indicators. Contrast ≥ 4.5:1.
3. ✅ Form fields have labels. Errors announced (role="alert").
4. ✅ Modals trap focus, close on Escape.
5. ✅ Use semantic HTML before ARIA.
6. ✅ Test keyboard-only + screen reader.
7. ❌ Never rely on color alone. Never disable zoom.
```

---

## 12. Testing

### Testing Strategy

```
E2E (Playwright)      — 5-10 critical user flows
Integration (RTL)     — Feature-level with mocked API
Unit (Vitest)         — Hooks, utils, pure functions, component behavior
```

```tsx
// ✅ Component test — behavior, not implementation
describe('TicketCard', () => {
  it('calls onResolve when clicked', async () => {
    const user = userEvent.setup();
    const onResolve = vi.fn();
    render(<TicketCard ticket={mockTicket} onResolve={onResolve} />);
    await user.click(screen.getByRole('button', { name: /resolve/i }));
    expect(onResolve).toHaveBeenCalledWith('1');
  });
});

// ✅ E2E — critical paths
test('create ticket', async ({ page }) => {
  await page.goto('/tickets');
  await page.getByRole('button', { name: 'Create Ticket' }).click();
  await page.getByLabel('Title').fill('Server down');
  await page.getByRole('button', { name: 'Create Ticket' }).click();
  await expect(page.getByText('Ticket created')).toBeVisible();
});
```

### Testing Rules

```
1. ✅ Test behavior: getByRole > getByLabelText > getByText > getByTestId.
2. ✅ Mock API with MSW (not fetch mocks).
3. ✅ Each test independent. Test error paths.
4. ✅ Accessibility checks (axe-core) in component tests.
5. ❌ Never test implementation details or third-party libraries.
```

---

## 13. Security

```
□ No secrets in client code (NEXT_PUBLIC_ only for non-sensitive)
□ Sanitize user HTML (DOMPurify) before dangerouslySetInnerHTML
□ CSP headers + security headers configured
□ JWT in httpOnly cookie, not localStorage
□ CSRF protection. External links: rel="noopener noreferrer"
□ npm audit passing. Input validation client AND server.
□ Rate limit forms to prevent spam.
```

---

## 14. Internationalization (i18n)

```tsx
// ✅ Never hardcode user-facing strings
<h1>{t('tickets.title')}</h1>
{t('tickets.count', { count: tickets.length })}

// ✅ Locale-aware formatting
new Intl.DateTimeFormat(locale, { dateStyle: 'medium' }).format(date);
new Intl.NumberFormat(locale, { style: 'currency', currency: 'USD' }).format(amount);

// ✅ RTL support
<html dir={isRTL ? 'rtl' : 'ltr'}>
```

---

## 15. Build, Bundle & CI/CD

### CI Pipeline (Every PR)

```yaml
1. tsc --noEmit                    # Type check
2. eslint . --max-warnings 0       # Lint
3. prettier --check .              # Format
4. vitest run --coverage           # Unit tests
5. next build                      # Build
6. Bundle size delta check         # Performance
7. npm audit --audit-level=high    # Security
```

### Bundle Size Budget

```
First Load JS:     < 100KB gzipped
Per-route JS:      < 50KB
Largest component:  < 30KB
Total CSS:          < 50KB

✅ Check impact BEFORE adding a dependency (bundlephobia.com)
✅ Tree-shakeable (ESM). Dynamic import > 30KB components.
❌ Never import entire libraries (lodash-es, not lodash).
```

### ESLint Config

```javascript
module.exports = {
  extends: [
    'next/core-web-vitals',
    'plugin:@typescript-eslint/strict-type-checked',
    'plugin:jsx-a11y/strict',
    'prettier',
  ],
  rules: {
    '@typescript-eslint/no-explicit-any': 'error',
    '@typescript-eslint/consistent-type-imports': 'error',
    'react/jsx-no-leaked-render': 'error',
    'no-restricted-imports': ['error', {
      patterns: [{ group: ['../*'], message: 'Use @/ imports' }],
    }],
  },
};
```

---

## 16. Code Review Standards

### PR Checklist

```
□ < 300 lines of logic. One concern per PR.
□ Screenshots/video for UI changes (mobile too).
□ TypeScript strict — no any, no @ts-ignore.
□ Component follows hierarchy (page → feature → UI → primitive).
□ State in right place (URL? server? local? global?).
□ Error states handled (loading, error, empty).
□ Accessible (keyboard, screen reader, contrast).
□ No unnecessary re-renders.
□ Tests cover behavior. No hardcoded strings.
□ Bundle impact acceptable.
□ Would I understand this in 6 months?
```

---

## Quick Reference: The Non-Negotiables

| Rule                         | Why                                         |
| ---------------------------- | ------------------------------------------- |
| TypeScript strict mode       | Catches bugs at compile time                |
| Feature-first folders        | Features are deletable, teams own them      |
| Server state in React Query  | Caching, dedup, background refresh for free |
| Zod for runtime validation   | API data is unknown until validated         |
| Error boundaries per feature | One widget crash ≠ whole page crash        |
| Accessible by default        | Legal + moral + better UX                   |
| URL as state for filters     | Shareable, bookmarkable, back-button works  |
| Code-split at routes         | Users skip code for unvisited pages         |
| Test behavior, not impl      | Tests survive refactors                     |
| No secrets in client         | NEXT_PUBLIC_ is visible to everyone         |

---

> **"Make it work. Make it right. Make it accessible."**
>
> The best frontend code is invisible — users don't notice the engineering,
> they just notice that everything works smoothly.

*Last updated: 2025 | Version: 1.0*
*Based on practices from Meta (React), Vercel (Next.js), Airbnb, Shopify, and Stripe.*
