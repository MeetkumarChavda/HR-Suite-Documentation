# React + TypeScript for This Project

Focused on what our frontend actually uses. Not a full React course.

---

## Our Frontend Stack

| Tool | Purpose |
|------|---------|
| React 18 | UI library (component-based) |
| TypeScript (strict) | Type safety — catches bugs at compile time |
| Vite | Build tool (fast dev server, fast builds) |
| Ant Design | UI component library (tables, forms, modals, etc.) |
| TanStack Query | Server state management (API calls, caching, refetching) |
| Zustand | Client state management (UI state like sidebar open/closed) |
| Tailwind CSS | Utility-first CSS (no custom CSS files) |
| React Hook Form + Zod | Form handling + validation |

---

## Key Concepts

### 1. TypeScript Strict Mode
**What:** Every variable must have a type. No `any`. No implicit `undefined`.

```typescript
// Types for API responses
interface Employee {
  id: string;
  full_name: string;
  email: string;
  department: { id: string; name: string };
  status: 'active' | 'inactive' | 'archived';  // union type
}

// Props
interface EmployeeCardProps {
  employee: Employee;
  onEdit: (id: string) => void;
}
```

### 2. Feature-First Folder Structure
```
src/
├── features/
│   ├── auth/           # Login, OTP, session
│   ├── employees/      # Employee CRUD
│   ├── cycles/         # Cycle management
│   └── dashboard/      # All dashboards
├── components/         # Shared/reusable components
├── hooks/              # Shared custom hooks
├── lib/                # API client, utils
└── types/              # Shared type definitions
```

### 3. TanStack Query (Server State)
**What:** Manages all API calls. Handles loading, error, caching, refetching.

```typescript
// Fetch data
const { data, isLoading, error } = useQuery({
  queryKey: ['employees', filters],
  queryFn: () => api.employees.list(filters),
});

// Mutate data
const mutation = useMutation({
  mutationFn: (data: CreateEmployeeInput) => api.employees.create(data),
  onSuccess: () => queryClient.invalidateQueries({ queryKey: ['employees'] }),
});
```

**Why?** You don't write loading/error states manually. No Redux for API data.

### 4. Zustand (Client State)
**What:** Simple store for UI-only state (sidebar collapsed, selected tab, theme).

```typescript
const useUIStore = create<UIState>((set) => ({
  sidebarCollapsed: false,
  toggleSidebar: () => set((s) => ({ sidebarCollapsed: !s.sidebarCollapsed })),
}));
```

**Rule:** Server data → TanStack Query. UI state → Zustand. URL state → URL params.

### 5. Permission Component
```typescript
// Conditional rendering based on permission
<Can permission="employees.create">
  <Button onClick={openCreateForm}>Add Employee</Button>
</Can>

// Route guard
<PermissionRoute permission="cycles.launch">
  <CycleWizard />
</PermissionRoute>
```

---

## Resources
- [React Docs (new)](https://react.dev/) — "Learn React" section (30 min)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/) — Basics + Everyday Types (20 min)
- [TanStack Query Docs](https://tanstack.com/query/latest/docs/react/overview) — Quick Start (15 min)
- [Ant Design Components](https://ant.design/components/overview) — Browse components you'll use (15 min)
- [Zustand GitHub](https://github.com/pmndrs/zustand) — README (5 min)
- [React Hook Form](https://react-hook-form.com/get-started) — Quick Start (10 min)

---

## Self-Check
1. What's the difference between TanStack Query and Zustand? When do you use which?
2. Why `useQuery` instead of `useEffect` + `fetch` + `useState`?
3. What does `invalidateQueries` do after a mutation?
4. Why feature-first folders instead of grouping by type (all components together)?
5. What does TypeScript strict mode actually enforce?
