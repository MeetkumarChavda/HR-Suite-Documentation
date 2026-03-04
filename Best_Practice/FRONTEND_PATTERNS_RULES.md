# 🪝 FRONTEND_PATTERNS_RULES.md — Hooks, Patterns & Advanced Architecture

> The difference between a junior and senior frontend engineer isn't knowing React.
> It's knowing WHEN to use which pattern and WHY.

---

## 1. Custom Hook Library

### 1.1 Essential Hooks Every Project Needs

```tsx
// ✅ useDebounce — debounce a value (for search inputs)
export function useDebounce<T>(value: T, delay: number = 300): T {
  const [debounced, setDebounced] = useState(value);
  
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  
  return debounced;
}

// Usage:
const [search, setSearch] = useState('');
const debouncedSearch = useDebounce(search, 300);
const { data } = useTickets({ search: debouncedSearch }); // Only fetches after 300ms pause


// ✅ useMediaQuery — responsive logic in JS
export function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState(false);
  
  useEffect(() => {
    const mql = window.matchMedia(query);
    setMatches(mql.matches);
  
    const handler = (e: MediaQueryListEvent) => setMatches(e.matches);
    mql.addEventListener('change', handler);
    return () => mql.removeEventListener('change', handler);
  }, [query]);
  
  return matches;
}

// Usage:
const isMobile = useMediaQuery('(max-width: 768px)');
const isDesktop = useMediaQuery('(min-width: 1024px)');


// ✅ useClickOutside — close dropdowns/modals on outside click
export function useClickOutside<T extends HTMLElement>(
  handler: () => void
): React.RefObject<T> {
  const ref = useRef<T>(null);
  
  useEffect(() => {
    const listener = (event: MouseEvent | TouchEvent) => {
      if (!ref.current || ref.current.contains(event.target as Node)) return;
      handler();
    };
  
    document.addEventListener('mousedown', listener);
    document.addEventListener('touchstart', listener);
    return () => {
      document.removeEventListener('mousedown', listener);
      document.removeEventListener('touchstart', listener);
    };
  }, [handler]);
  
  return ref;
}


// ✅ usePrevious — track previous value (for comparisons)
export function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T | undefined>(undefined);
  
  useEffect(() => {
    ref.current = value;
  });
  
  return ref.current;
}


// ✅ useDisclosure — manage open/close state
export function useDisclosure(initial = false) {
  const [isOpen, setIsOpen] = useState(initial);
  
  const open = useCallback(() => setIsOpen(true), []);
  const close = useCallback(() => setIsOpen(false), []);
  const toggle = useCallback(() => setIsOpen((v) => !v), []);
  
  return { isOpen, open, close, toggle } as const;
}

// Usage:
const modal = useDisclosure();
<Button onClick={modal.open}>Open</Button>
<Modal open={modal.isOpen} onClose={modal.close} />


// ✅ useCopyToClipboard
export function useCopyToClipboard() {
  const [copied, setCopied] = useState(false);
  
  const copy = useCallback(async (text: string) => {
    try {
      await navigator.clipboard.writeText(text);
      setCopied(true);
      setTimeout(() => setCopied(false), 2000);
      return true;
    } catch {
      return false;
    }
  }, []);
  
  return { copied, copy } as const;
}


// ✅ useScrollLock — prevent body scroll (for modals)
export function useScrollLock(locked: boolean) {
  useEffect(() => {
    if (!locked) return;
  
    const originalOverflow = document.body.style.overflow;
    const originalPaddingRight = document.body.style.paddingRight;
    const scrollbarWidth = window.innerWidth - document.documentElement.clientWidth;
  
    document.body.style.overflow = 'hidden';
    document.body.style.paddingRight = `${scrollbarWidth}px`;
  
    return () => {
      document.body.style.overflow = originalOverflow;
      document.body.style.paddingRight = originalPaddingRight;
    };
  }, [locked]);
}


// ✅ useIntersectionObserver — lazy loading, infinite scroll
export function useIntersectionObserver(
  options?: IntersectionObserverInit
) {
  const [entry, setEntry] = useState<IntersectionObserverEntry | null>(null);
  const [node, setNode] = useState<Element | null>(null);
  
  useEffect(() => {
    if (!node) return;
  
    const observer = new IntersectionObserver(
      ([entry]) => setEntry(entry),
      options
    );
  
    observer.observe(node);
    return () => observer.disconnect();
  }, [node, options?.threshold, options?.rootMargin]);
  
  return { ref: setNode, entry, isVisible: !!entry?.isIntersecting };
}

// Usage for infinite scroll:
const { ref, isVisible } = useIntersectionObserver({ threshold: 0 });
useEffect(() => {
  if (isVisible && hasNextPage) fetchNextPage();
}, [isVisible, hasNextPage]);

<div ref={ref} /> // Sentinel element at bottom of list


// ✅ useKeyboardShortcut
export function useKeyboardShortcut(
  combo: string,  // e.g., "ctrl+k", "meta+shift+p"
  callback: () => void,
  options?: { enabled?: boolean }
) {
  useEffect(() => {
    if (options?.enabled === false) return;
  
    const keys = combo.toLowerCase().split('+');
  
    const handler = (e: KeyboardEvent) => {
      const match = keys.every((key) => {
        if (key === 'ctrl') return e.ctrlKey;
        if (key === 'meta' || key === 'cmd') return e.metaKey;
        if (key === 'shift') return e.shiftKey;
        if (key === 'alt') return e.altKey;
        return e.key.toLowerCase() === key;
      });
    
      if (match) {
        e.preventDefault();
        callback();
      }
    };
  
    document.addEventListener('keydown', handler);
    return () => document.removeEventListener('keydown', handler);
  }, [combo, callback, options?.enabled]);
}

// Usage:
useKeyboardShortcut('meta+k', () => setCommandPaletteOpen(true));
useKeyboardShortcut('escape', () => closeModal(), { enabled: isModalOpen });
```

### 1.2 Hook Rules

```
1. ✅ Hooks start with "use" — always.
2. ✅ Custom hooks extract reusable logic, not JSX.
3. ✅ Hooks are composable — a hook can call other hooks.
4. ✅ Return objects for 3+ values, tuples for 1-2.
5. ✅ Document each hook with JSDoc + usage example.
6. ✅ Each hook has its own test file.
7. ❌ Never put business logic in hooks meant to be generic.
8. ❌ Never create a hook for a single useState call.
9. ❌ Never call hooks conditionally or in loops.
```

---

## 2. Data Patterns

### 2.1 Infinite Scroll

```tsx
export function useInfiniteTickets(filters: Filters) {
  return useInfiniteQuery({
    queryKey: ticketKeys.list(filters),
    queryFn: ({ pageParam }) => ticketsApi.list({ ...filters, cursor: pageParam }),
    initialPageParam: undefined as string | undefined,
    getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
    staleTime: 30_000,
  });
}

export function TicketInfiniteList() {
  const { data, fetchNextPage, hasNextPage, isFetchingNextPage } = useInfiniteTickets(filters);
  const { ref, isVisible } = useIntersectionObserver();
  
  useEffect(() => {
    if (isVisible && hasNextPage && !isFetchingNextPage) fetchNextPage();
  }, [isVisible, hasNextPage, isFetchingNextPage]);
  
  const allTickets = data?.pages.flatMap((page) => page.data) ?? [];
  
  return (
    <>
      {allTickets.map((ticket) => (
        <TicketCard key={ticket.id} ticket={ticket} />
      ))}
    
      <div ref={ref} className="h-10">
        {isFetchingNextPage && <Spinner />}
      </div>
    </>
  );
}
```

### 2.2 Optimistic UI Pattern

```tsx
// ✅ Instant feedback with rollback on error
export function useToggleFavorite() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (ticketId: string) => ticketsApi.toggleFavorite(ticketId),
  
    onMutate: async (ticketId) => {
      // Cancel outgoing refetches
      await queryClient.cancelQueries({ queryKey: ticketKeys.detail(ticketId) });
    
      // Snapshot current state
      const previous = queryClient.getQueryData<Ticket>(ticketKeys.detail(ticketId));
    
      // Optimistically update
      queryClient.setQueryData<Ticket>(ticketKeys.detail(ticketId), (old) =>
        old ? { ...old, isFavorite: !old.isFavorite } : old
      );
    
      return { previous };
    },
  
    onError: (_err, ticketId, context) => {
      // Rollback to snapshot
      if (context?.previous) {
        queryClient.setQueryData(ticketKeys.detail(ticketId), context.previous);
      }
      toast.error('Failed to update. Please try again.');
    },
  
    onSettled: (_data, _err, ticketId) => {
      // Always refetch to ensure consistency
      queryClient.invalidateQueries({ queryKey: ticketKeys.detail(ticketId) });
    },
  });
}
```

### 2.3 Prefetching

```tsx
// ✅ Prefetch on hover for instant navigation
function TicketRow({ ticket }: { ticket: Ticket }) {
  const queryClient = useQueryClient();
  
  const handleMouseEnter = () => {
    queryClient.prefetchQuery({
      queryKey: ticketKeys.detail(ticket.id),
      queryFn: () => ticketsApi.get(ticket.id),
      staleTime: 30_000,
    });
  };
  
  return (
    <Link
      href={`/tickets/${ticket.id}`}
      onMouseEnter={handleMouseEnter}
      onFocus={handleMouseEnter}  // Also prefetch on keyboard focus
    >
      {ticket.title}
    </Link>
  );
}

// ✅ Prefetch next page in paginated list
function TicketList({ page }: { page: number }) {
  const queryClient = useQueryClient();
  const { data } = useTickets({ page });
  
  useEffect(() => {
    if (data?.pagination.hasMore) {
      queryClient.prefetchQuery({
        queryKey: ticketKeys.list({ page: page + 1 }),
        queryFn: () => ticketsApi.list({ page: page + 1 }),
      });
    }
  }, [data, page]);
}
```

---

## 3. UI Patterns

### 3.1 Command Palette (⌘K)

```tsx
export function CommandPalette() {
  const [open, setOpen] = useState(false);
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 200);
  
  useKeyboardShortcut('meta+k', () => setOpen(true));
  
  const { data: results, isLoading } = useQuery({
    queryKey: ['search', debouncedQuery],
    queryFn: () => searchApi.global(debouncedQuery),
    enabled: debouncedQuery.length > 1,
    staleTime: 60_000,
  });
  
  // Group results by type
  const grouped = useMemo(() => {
    if (!results) return {};
    return Object.groupBy(results, (r) => r.type);
  }, [results]);
  
  return (
    <Modal open={open} onClose={() => setOpen(false)} size="lg">
      <div className="flex items-center gap-2 border-b px-4 py-3">
        <SearchIcon className="h-5 w-5 text-secondary" />
        <input
          autoFocus
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          placeholder="Search tickets, assets, users..."
          className="flex-1 bg-transparent outline-none"
          role="combobox"
          aria-expanded={!!results}
          aria-controls="search-results"
        />
        <kbd className="rounded border px-1.5 py-0.5 text-xs text-secondary">ESC</kbd>
      </div>
    
      <div id="search-results" role="listbox" className="max-h-[400px] overflow-y-auto p-2">
        {isLoading && <Spinner className="mx-auto my-8" />}
      
        {Object.entries(grouped).map(([type, items]) => (
          <div key={type}>
            <div className="px-2 py-1.5 text-xs font-medium text-secondary uppercase">
              {type}
            </div>
            {items?.map((item) => (
              <button
                key={item.id}
                role="option"
                className="w-full flex items-center gap-3 rounded-md px-3 py-2 hover:bg-surface-raised"
                onClick={() => {
                  router.push(item.url);
                  setOpen(false);
                }}
              >
                <item.icon className="h-4 w-4 text-secondary" />
                <span>{item.title}</span>
                <span className="ml-auto text-xs text-secondary">{item.subtitle}</span>
              </button>
            ))}
          </div>
        ))}
      
        {debouncedQuery && !isLoading && !results?.length && (
          <div className="py-8 text-center text-sm text-secondary">
            No results for "{debouncedQuery}"
          </div>
        )}
      </div>
    </Modal>
  );
}
```

### 3.2 Confirmation Dialog Pattern

```tsx
// ✅ Reusable confirm dialog via hook
type ConfirmOptions = {
  title: string;
  message: string;
  confirmLabel?: string;
  variant?: 'danger' | 'default';
};

const ConfirmContext = createContext<{
  confirm: (options: ConfirmOptions) => Promise<boolean>;
} | null>(null);

export function ConfirmProvider({ children }: { children: React.ReactNode }) {
  const [state, setState] = useState<(ConfirmOptions & { resolve: (v: boolean) => void }) | null>(null);
  
  const confirm = useCallback((options: ConfirmOptions): Promise<boolean> => {
    return new Promise((resolve) => {
      setState({ ...options, resolve });
    });
  }, []);
  
  const handleConfirm = () => { state?.resolve(true); setState(null); };
  const handleCancel = () => { state?.resolve(false); setState(null); };
  
  return (
    <ConfirmContext.Provider value={{ confirm }}>
      {children}
      {state && (
        <Modal open onClose={handleCancel} title={state.title}>
          <p className="text-secondary">{state.message}</p>
          <Modal.Footer>
            <Button variant="ghost" onClick={handleCancel}>Cancel</Button>
            <Button variant={state.variant === 'danger' ? 'danger' : 'primary'}
              onClick={handleConfirm}>
              {state.confirmLabel ?? 'Confirm'}
            </Button>
          </Modal.Footer>
        </Modal>
      )}
    </ConfirmContext.Provider>
  );
}

export function useConfirm() {
  const ctx = useContext(ConfirmContext);
  if (!ctx) throw new Error('useConfirm must be used within ConfirmProvider');
  return ctx.confirm;
}

// Usage:
const confirm = useConfirm();
const handleDelete = async (id: string) => {
  const confirmed = await confirm({
    title: 'Delete Ticket?',
    message: 'This action cannot be undone.',
    confirmLabel: 'Delete',
    variant: 'danger',
  });
  if (confirmed) deleteTicket(id);
};
```

### 3.3 Unsaved Changes Guard

```tsx
export function useUnsavedChanges(isDirty: boolean) {
  // Browser beforeunload
  useEffect(() => {
    if (!isDirty) return;
  
    const handler = (e: BeforeUnloadEvent) => {
      e.preventDefault();
      e.returnValue = '';
    };
  
    window.addEventListener('beforeunload', handler);
    return () => window.removeEventListener('beforeunload', handler);
  }, [isDirty]);
}

// In a form:
const { formState: { isDirty } } = useForm();
useUnsavedChanges(isDirty);
```

---

## 4. Table Patterns

### 4.1 Server-Side Table State

```tsx
// ✅ All table state in URL (shareable, bookmarkable)
export function useTableState() {
  const searchParams = useSearchParams();
  const router = useRouter();
  const pathname = usePathname();
  
  const state = useMemo(() => ({
    page: Number(searchParams.get('page') ?? 1),
    perPage: Number(searchParams.get('per_page') ?? 25),
    sortBy: searchParams.get('sort') ?? 'created_at',
    sortOrder: (searchParams.get('order') ?? 'desc') as 'asc' | 'desc',
    search: searchParams.get('q') ?? '',
    filters: Object.fromEntries(
      Array.from(searchParams.entries()).filter(([k]) => k.startsWith('filter_'))
    ),
  }), [searchParams]);
  
  const update = useCallback((updates: Partial<typeof state>) => {
    const params = new URLSearchParams(searchParams.toString());
  
    Object.entries(updates).forEach(([key, value]) => {
      if (value === null || value === undefined || value === '') {
        params.delete(key);
      } else {
        params.set(key, String(value));
      }
    });
  
    // Reset page when filters change
    if ('search' in updates || 'filters' in updates) {
      params.delete('page');
    }
  
    router.push(`${pathname}?${params.toString()}`);
  }, [router, pathname, searchParams]);
  
  return { ...state, update };
}
```

### 4.2 Column Visibility & Ordering

```tsx
export function useColumnPreferences(tableId: string, defaultColumns: string[]) {
  const [visible, setVisible] = useState<string[]>(() => {
    const saved = localStorage.getItem(`table-cols-${tableId}`);
    return saved ? JSON.parse(saved) : defaultColumns;
  });
  
  const toggle = useCallback((columnId: string) => {
    setVisible((prev) => {
      const next = prev.includes(columnId)
        ? prev.filter((c) => c !== columnId)
        : [...prev, columnId];
      localStorage.setItem(`table-cols-${tableId}`, JSON.stringify(next));
      return next;
    });
  }, [tableId]);
  
  const reset = useCallback(() => {
    setVisible(defaultColumns);
    localStorage.removeItem(`table-cols-${tableId}`);
  }, [tableId, defaultColumns]);
  
  return { visible, toggle, reset };
}
```

---

## 5. Permission & Authorization Patterns

```tsx
// ✅ Permission-based UI rendering
type Permission =
  | 'tickets:read' | 'tickets:write' | 'tickets:delete'
  | 'assets:read' | 'assets:write'
  | 'users:manage' | 'settings:manage';

function usePermissions(): Set<Permission> {
  const user = useAuthStore((s) => s.user);
  return useMemo(() => new Set(user?.permissions ?? []), [user]);
}

function useHasPermission(permission: Permission): boolean {
  const permissions = usePermissions();
  return permissions.has(permission);
}

// ✅ Permission gate component
function Can({ permission, children, fallback }: {
  permission: Permission;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}) {
  const allowed = useHasPermission(permission);
  if (!allowed) return fallback ?? null;
  return <>{children}</>;
}

// Usage:
<Can permission="tickets:delete">
  <Button variant="danger" onClick={handleDelete}>Delete</Button>
</Can>

<Can permission="settings:manage" fallback={<p>Contact admin for access</p>}>
  <SettingsPanel />
</Can>

// ✅ Disable instead of hide (when user should know the action exists)
function DeleteButton({ ticketId }: { ticketId: string }) {
  const canDelete = useHasPermission('tickets:delete');
  return (
    <Button
      variant="danger"
      onClick={() => handleDelete(ticketId)}
      disabled={!canDelete}
      title={!canDelete ? 'You need delete permission' : undefined}
    >
      Delete
    </Button>
  );
}
```

---

## 6. Performance Patterns

### 6.1 Debounced Search

```tsx
export function SearchInput({ onSearch }: { onSearch: (query: string) => void }) {
  const [value, setValue] = useState('');
  const debouncedValue = useDebounce(value, 300);
  
  useEffect(() => {
    onSearch(debouncedValue);
  }, [debouncedValue, onSearch]);
  
  return (
    <Input
      value={value}
      onChange={(e) => setValue(e.target.value)}
      placeholder="Search..."
      leftAdornment={<SearchIcon className="h-4 w-4 text-secondary" />}
      rightAdornment={
        value && (
          <button onClick={() => setValue('')} aria-label="Clear search">
            <XIcon className="h-4 w-4" />
          </button>
        )
      }
    />
  );
}
```

### 6.2 Windowed Selection

```tsx
// ✅ For lists with 1000+ selectable items
export function useWindowedSelection<T>(items: T[], getId: (item: T) => string) {
  const [selectedIds, setSelectedIds] = useState<Set<string>>(new Set());
  const [lastClickedIndex, setLastClickedIndex] = useState<number | null>(null);
  
  const handleClick = useCallback((index: number, event: React.MouseEvent) => {
    setSelectedIds((prev) => {
      const next = new Set(prev);
      const id = getId(items[index]);
    
      // Shift+click: range selection
      if (event.shiftKey && lastClickedIndex !== null) {
        const start = Math.min(lastClickedIndex, index);
        const end = Math.max(lastClickedIndex, index);
        for (let i = start; i <= end; i++) {
          next.add(getId(items[i]));
        }
      }
      // Ctrl/Meta+click: toggle individual
      else if (event.ctrlKey || event.metaKey) {
        next.has(id) ? next.delete(id) : next.add(id);
      }
      // Normal click: single select
      else {
        next.clear();
        next.add(id);
      }
    
      return next;
    });
  
    setLastClickedIndex(index);
  }, [items, getId, lastClickedIndex]);
  
  const selectAll = useCallback(() => {
    setSelectedIds(new Set(items.map(getId)));
  }, [items, getId]);
  
  const clearSelection = useCallback(() => {
    setSelectedIds(new Set());
  }, []);
  
  return {
    selectedIds,
    handleClick,
    selectAll,
    clearSelection,
    isSelected: (id: string) => selectedIds.has(id),
    selectedCount: selectedIds.size,
  };
}
```

---

## 7. Error Recovery Patterns

### 7.1 Retry with UI Feedback

```tsx
export function RetryableWidget({ children, queryKey }: {
  children: React.ReactNode;
  queryKey: unknown[];
}) {
  const queryClient = useQueryClient();
  
  return (
    <ErrorBoundary
      fallback={(error, reset) => (
        <div className="rounded-lg border border-error/20 bg-error/5 p-6 text-center">
          <AlertCircle className="mx-auto h-8 w-8 text-error mb-3" />
          <p className="font-medium text-primary mb-1">Something went wrong</p>
          <p className="text-sm text-secondary mb-4">{error.message}</p>
          <Button
            variant="secondary"
            onClick={() => {
              queryClient.invalidateQueries({ queryKey });
              reset();
            }}
          >
            Try again
          </Button>
        </div>
      )}
    >
      {children}
    </ErrorBoundary>
  );
}
```

### 7.2 Graceful Degradation

```tsx
// ✅ Show stale data with refresh indicator
function TicketList() {
  const { data, isLoading, isFetching, isError, error, refetch } = useTickets(filters);
  
  return (
    <div className="relative">
      {/* Background refresh indicator */}
      {isFetching && !isLoading && (
        <div className="absolute top-0 left-0 right-0 h-0.5 bg-brand animate-pulse" />
      )}
    
      {/* Error with stale data fallback */}
      {isError && data && (
        <Banner variant="warning" className="mb-4">
          Failed to refresh. Showing cached data from {formatRelative(data.fetchedAt)}.
          <Button variant="link" onClick={() => refetch()}>Retry</Button>
        </Banner>
      )}
    
      {/* Error without any data */}
      {isError && !data && (
        <ErrorState error={error} onRetry={refetch} />
      )}
    
      {/* Loading skeleton */}
      {isLoading && <TicketTableSkeleton />}
    
      {/* Data */}
      {data && <DataTable columns={columns} data={data.items} />}
    </div>
  );
}
```

---

## 8. File Upload Patterns

```tsx
export function useFileUpload(options: {
  maxSize?: number;       // bytes
  accept?: string[];      // ['image/png', 'image/jpeg', 'application/pdf']
  maxFiles?: number;
}) {
  const [files, setFiles] = useState<File[]>([]);
  const [uploading, setUploading] = useState(false);
  const [progress, setProgress] = useState<Record<string, number>>({});
  const [errors, setErrors] = useState<string[]>([]);
  
  const validate = useCallback((file: File): string | null => {
    if (options.maxSize && file.size > options.maxSize) {
      return `${file.name} exceeds ${formatBytes(options.maxSize)} limit`;
    }
    if (options.accept && !options.accept.includes(file.type)) {
      return `${file.name} is not an accepted file type`;
    }
    return null;
  }, [options]);
  
  const addFiles = useCallback((newFiles: FileList | File[]) => {
    const fileArray = Array.from(newFiles);
    const validationErrors: string[] = [];
    const validFiles: File[] = [];
  
    for (const file of fileArray) {
      const error = validate(file);
      if (error) {
        validationErrors.push(error);
      } else {
        validFiles.push(file);
      }
    }
  
    if (options.maxFiles) {
      const remaining = options.maxFiles - files.length;
      if (validFiles.length > remaining) {
        validationErrors.push(`Maximum ${options.maxFiles} files allowed`);
        validFiles.splice(remaining);
      }
    }
  
    setErrors(validationErrors);
    setFiles((prev) => [...prev, ...validFiles]);
  }, [files.length, options.maxFiles, validate]);
  
  const removeFile = useCallback((index: number) => {
    setFiles((prev) => prev.filter((_, i) => i !== index));
  }, []);
  
  const upload = useCallback(async () => {
    setUploading(true);
  
    try {
      const results = await Promise.all(
        files.map(async (file) => {
          const formData = new FormData();
          formData.append('file', file);
        
          const response = await apiClient.post('/api/v1/uploads', formData, {
            onUploadProgress: (e) => {
              const pct = Math.round((e.loaded * 100) / (e.total ?? 1));
              setProgress((prev) => ({ ...prev, [file.name]: pct }));
            },
          });
        
          return response.data;
        })
      );
    
      setFiles([]);
      setProgress({});
      return results;
    } finally {
      setUploading(false);
    }
  }, [files]);
  
  return { files, addFiles, removeFile, upload, uploading, progress, errors };
}
```

---

## 9. Anti-Pattern Catalog

```tsx
// ❌ Anti-Pattern: Prop drilling
// Fix: Context, Zustand, or composition

// ❌ Anti-Pattern: useEffect for everything
useEffect(() => { if (submitted) doThing(); }, [submitted]);
// Fix: Call doThing() directly in the submit handler

// ❌ Anti-Pattern: State synchronization
const [a, setA] = useState('');
const [b, setB] = useState('');
useEffect(() => { setB(transform(a)); }, [a]);
// Fix: const b = transform(a);  // Derived, not synced

// ❌ Anti-Pattern: Fetching in useEffect
useEffect(() => { fetch('/api/tickets').then(setData); }, []);
// Fix: Use TanStack Query

// ❌ Anti-Pattern: Premature abstraction
function useTicketStatusBadgeColor(status: string) { ... }
// Fix: Just inline it. A hook for one className is overkill.

// ❌ Anti-Pattern: Giant useEffect
useEffect(() => {
  // 30 lines of setup code
  // event listeners
  // API calls
  // timers
}, [dep1, dep2, dep3, dep4, dep5]);
// Fix: Split into focused hooks or multiple effects

// ❌ Anti-Pattern: State for open/close of 10 modals
const [isModal1Open, setModal1Open] = useState(false);
const [isModal2Open, setModal2Open] = useState(false);
// Fix: useDisclosure() hook for each, or a modal manager

// ❌ Anti-Pattern: Copying props to state
const [name, setName] = useState(props.name);
useEffect(() => { setName(props.name); }, [props.name]);
// Fix: Use props.name directly, or use key={props.id} to reset
```

---

## 10. Naming Conventions

```typescript
// Components: PascalCase
TicketCard, UserAvatar, DataTable

// Hooks: camelCase with "use" prefix
useTickets, useDebounce, useMediaQuery

// Event handlers: "handle" prefix in component, "on" prefix in props
const handleClick = () => { ... }
<Button onClick={handleClick} />
// Prop: onSubmit, onChange, onSelect
// Handler: handleSubmit, handleChange, handleSelect

// Boolean props: "is", "has", "should", "can" prefix
isLoading, isOpen, hasError, shouldAnimate, canEdit

// API functions: verb + noun
createTicket, updateUser, deleteAsset, fetchNotifications

// Types: PascalCase, suffix with purpose
TicketCardProps, CreateTicketInput, TicketListResponse

// Constants: SCREAMING_SNAKE_CASE
MAX_FILE_SIZE, DEFAULT_PAGE_SIZE, API_TIMEOUT

// Files: PascalCase for components, camelCase for utilities
TicketCard.tsx, useDebounce.ts, api-client.ts, formatDate.ts

// Directories: kebab-case
feature-flags/, date-utils/

// Test files: same name + .test
TicketCard.test.tsx, useDebounce.test.ts
```

---

> **"The best code is the code that doesn't exist.
> The second best is the code that's so simple it obviously has no bugs."**
>
> Prefer simplicity. Prefer composition. Prefer deletion.
> Every pattern here exists to solve a real problem —
> don't use a pattern until you have the problem.
>
