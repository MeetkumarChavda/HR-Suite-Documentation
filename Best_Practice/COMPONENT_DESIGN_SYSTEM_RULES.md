# 🧩 COMPONENT_DESIGN_SYSTEM_RULES.md — UI Components, Design Tokens & Theming

> A design system is not a component library. It's a shared language between
> design and engineering. Build it right, and every new feature is faster than the last.

---

## 1. Design System Architecture

### 1.1 Component Tiers

```
Tier 1: PRIMITIVES (Atoms)
  └── Button, Input, Textarea, Select, Checkbox, Radio, Switch, Badge
  └── Icon, Avatar, Tooltip, Spinner, Skeleton
  └── Typography (Heading, Text, Label, Caption)
  
  Rules:
    - Zero business logic
    - Fully controlled via props
    - All variants declared, no ad-hoc styles
    - Accessibility baked in (ARIA, keyboard)
    - Storybook story for every variant

Tier 2: COMPOSITES (Molecules)
  └── FormField (Label + Input + Error)
  └── SearchInput (Input + Icon + Clear button)
  └── DatePicker, Combobox, MultiSelect
  └── Card, DataTable, Pagination
  └── Modal, Drawer, Dropdown, Popover
  └── Toast, Alert, Banner, EmptyState
  
  Rules:
    - Composed from primitives
    - May contain interaction logic (open/close, selection)
    - Still generic — no business domain concepts
    - Handles keyboard navigation internally

Tier 3: PATTERNS (Organisms)
  └── PageLayout, SidebarLayout, DashboardGrid
  └── CommandPalette, NotificationCenter
  └── FilterBar, BulkActionBar
  
  Rules:
    - Composed from composites + primitives
    - May have light business awareness (filter categories)
    - Typically used in 3+ features

Tier 4: FEATURES (Domain-specific)
  └── TicketCard, AssetTable, EndpointStatusPanel
  └── Live in features/ directory, NOT components/
```

### 1.2 Component File Structure

```
components/ui/Button/
├── Button.tsx          # Component implementation
├── Button.test.tsx     # Unit tests
├── Button.stories.tsx  # Storybook stories
└── index.ts            # Barrel export

// index.ts — clean public API
export { Button } from './Button';
export type { ButtonProps } from './Button';
```

---

## 2. Building Primitives

### 2.1 Button (The Gold Standard)

```tsx
import { forwardRef, type ButtonHTMLAttributes } from 'react';
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
import { Loader2 } from 'lucide-react';
import { cn } from '@/lib/utils';

// ✅ Define all variants with CVA (class-variance-authority)
const buttonVariants = cva(
  // Base styles
  [
    'inline-flex items-center justify-center gap-2',
    'rounded-md font-medium',
    'transition-colors duration-150',
    'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-offset-2',
    'disabled:pointer-events-none disabled:opacity-50',
    'select-none',
  ].join(' '),
  {
    variants: {
      variant: {
        primary:   'bg-brand text-white hover:bg-brand-hover focus-visible:ring-brand',
        secondary: 'bg-surface border border-border text-primary hover:bg-surface-raised',
        ghost:     'text-secondary hover:bg-surface-raised hover:text-primary',
        danger:    'bg-error text-white hover:bg-red-600 focus-visible:ring-error',
        link:      'text-brand underline-offset-4 hover:underline',
      },
      size: {
        sm: 'h-8 px-3 text-xs',
        md: 'h-9 px-4 text-sm',
        lg: 'h-11 px-6 text-base',
        icon: 'h-9 w-9',
      },
    },
    defaultVariants: {
      variant: 'primary',
      size: 'md',
    },
  }
);

type ButtonProps = ButtonHTMLAttributes<HTMLButtonElement> &
  VariantProps<typeof buttonVariants> & {
    /** Render as a different element (using Radix Slot) */
    asChild?: boolean;
    /** Show loading spinner and disable interaction */
    loading?: boolean;
    /** Icon to show before the label */
    leftIcon?: React.ReactNode;
    /** Icon to show after the label */
    rightIcon?: React.ReactNode;
  };

// ✅ forwardRef for proper ref forwarding
export const Button = forwardRef<HTMLButtonElement, ButtonProps>(
  (
    {
      className,
      variant,
      size,
      asChild = false,
      loading = false,
      leftIcon,
      rightIcon,
      disabled,
      children,
      ...props
    },
    ref
  ) => {
    const Comp = asChild ? Slot : 'button';
  
    return (
      <Comp
        ref={ref}
        className={cn(buttonVariants({ variant, size }), className)}
        disabled={disabled || loading}
        aria-busy={loading}
        {...props}
      >
        {loading ? (
          <Loader2 className="h-4 w-4 animate-spin" aria-hidden="true" />
        ) : (
          leftIcon
        )}
        {children}
        {!loading && rightIcon}
      </Comp>
    );
  }
);
Button.displayName = 'Button';

export { buttonVariants };
export type { ButtonProps };
```

### 2.2 Input

```tsx
import { forwardRef, type InputHTMLAttributes } from 'react';
import { cn } from '@/lib/utils';

type InputProps = InputHTMLAttributes<HTMLInputElement> & {
  /** Error state — shows red border */
  error?: boolean;
  /** Left adornment (icon, prefix text) */
  leftAdornment?: React.ReactNode;
  /** Right adornment (icon, suffix, clear button) */
  rightAdornment?: React.ReactNode;
};

export const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ className, error, leftAdornment, rightAdornment, ...props }, ref) => {
    return (
      <div className="relative">
        {leftAdornment && (
          <div className="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3">
            {leftAdornment}
          </div>
        )}
        <input
          ref={ref}
          className={cn(
            'flex h-9 w-full rounded-md border bg-surface px-3 py-1.5 text-sm',
            'placeholder:text-muted',
            'transition-colors duration-150',
            'focus:outline-none focus:ring-2 focus:ring-brand focus:ring-offset-1',
            'disabled:cursor-not-allowed disabled:opacity-50',
            error
              ? 'border-error focus:ring-error'
              : 'border-border hover:border-border-strong',
            leftAdornment && 'pl-10',
            rightAdornment && 'pr-10',
            className
          )}
          aria-invalid={error || undefined}
          {...props}
        />
        {rightAdornment && (
          <div className="absolute inset-y-0 right-0 flex items-center pr-3">
            {rightAdornment}
          </div>
        )}
      </div>
    );
  }
);
Input.displayName = 'Input';
```

### 2.3 FormField (Composite)

```tsx
type FormFieldProps = {
  label: string;
  htmlFor?: string;
  error?: string;
  description?: string;
  required?: boolean;
  children: React.ReactNode;
};

export function FormField({
  label,
  htmlFor,
  error,
  description,
  required,
  children,
}: FormFieldProps) {
  const id = htmlFor ?? useId();
  const errorId = `${id}-error`;
  const descId = `${id}-desc`;
  
  return (
    <div className="space-y-1.5">
      <label
        htmlFor={id}
        className="block text-sm font-medium text-primary"
      >
        {label}
        {required && <span className="ml-0.5 text-error" aria-hidden="true">*</span>}
      </label>
    
      {description && (
        <p id={descId} className="text-xs text-secondary">
          {description}
        </p>
      )}
    
      <div>
        {/* Clone child to inject id and aria props */}
        {React.isValidElement(children)
          ? React.cloneElement(children as React.ReactElement, {
              id,
              'aria-describedby': cn(
                error && errorId,
                description && descId
              ) || undefined,
              'aria-invalid': !!error || undefined,
              'aria-required': required || undefined,
            })
          : children}
      </div>
    
      {error && (
        <p id={errorId} role="alert" className="text-xs text-error flex items-center gap-1">
          <AlertCircle className="h-3 w-3 shrink-0" aria-hidden="true" />
          {error}
        </p>
      )}
    </div>
  );
}
```

---

## 3. Complex Components

### 3.1 DataTable

```tsx
// ✅ Fully featured DataTable with sorting, selection, pagination

type Column<T> = {
  id: string;
  header: string;
  accessorKey?: keyof T;
  cell?: (row: T) => React.ReactNode;
  sortable?: boolean;
  width?: string;
  align?: 'left' | 'center' | 'right';
};

type DataTableProps<T> = {
  columns: Column<T>[];
  data: T[];
  keyExtractor: (row: T) => string;
  
  // Sorting
  sortBy?: string;
  sortOrder?: 'asc' | 'desc';
  onSort?: (columnId: string) => void;
  
  // Selection
  selectable?: boolean;
  selectedKeys?: Set<string>;
  onSelectionChange?: (keys: Set<string>) => void;
  
  // Pagination
  pagination?: PaginationMeta;
  onPageChange?: (page: number) => void;
  
  // Row actions
  onRowClick?: (row: T) => void;
  rowActions?: (row: T) => DropdownMenuItem[];
  
  // States
  loading?: boolean;
  emptyState?: React.ReactNode;
};

export function DataTable<T>({
  columns,
  data,
  keyExtractor,
  sortBy,
  sortOrder,
  onSort,
  selectable,
  selectedKeys = new Set(),
  onSelectionChange,
  pagination,
  onPageChange,
  onRowClick,
  rowActions,
  loading,
  emptyState,
}: DataTableProps<T>) {
  const allSelected = data.length > 0 && data.every((r) => selectedKeys.has(keyExtractor(r)));
  
  const handleSelectAll = () => {
    if (allSelected) {
      onSelectionChange?.(new Set());
    } else {
      onSelectionChange?.(new Set(data.map(keyExtractor)));
    }
  };
  
  const handleSelectRow = (key: string) => {
    const next = new Set(selectedKeys);
    next.has(key) ? next.delete(key) : next.add(key);
    onSelectionChange?.(next);
  };
  
  if (loading) {
    return <DataTableSkeleton columns={columns.length} rows={10} />;
  }
  
  if (!data.length) {
    return emptyState ?? <EmptyState title="No data found" />;
  }
  
  return (
    <div className="space-y-4">
      {/* Bulk action bar */}
      {selectedKeys.size > 0 && (
        <BulkActionBar count={selectedKeys.size} onClear={() => onSelectionChange?.(new Set())} />
      )}
    
      <div className="overflow-x-auto rounded-lg border border-border">
        <table className="w-full text-sm" role="grid">
          <thead>
            <tr className="border-b bg-surface-raised">
              {selectable && (
                <th className="w-12 px-3 py-3">
                  <Checkbox
                    checked={allSelected}
                    indeterminate={selectedKeys.size > 0 && !allSelected}
                    onChange={handleSelectAll}
                    aria-label="Select all rows"
                  />
                </th>
              )}
              {columns.map((col) => (
                <th
                  key={col.id}
                  className={cn(
                    'px-4 py-3 text-left text-xs font-medium text-secondary uppercase tracking-wider',
                    col.sortable && 'cursor-pointer select-none hover:text-primary',
                    col.align === 'right' && 'text-right',
                    col.align === 'center' && 'text-center',
                  )}
                  style={{ width: col.width }}
                  onClick={() => col.sortable && onSort?.(col.id)}
                  aria-sort={
                    sortBy === col.id
                      ? sortOrder === 'asc' ? 'ascending' : 'descending'
                      : undefined
                  }
                >
                  <span className="flex items-center gap-1">
                    {col.header}
                    {sortBy === col.id && (
                      <SortIcon direction={sortOrder!} />
                    )}
                  </span>
                </th>
              ))}
              {rowActions && <th className="w-12" />}
            </tr>
          </thead>
          <tbody className="divide-y divide-border">
            {data.map((row) => {
              const key = keyExtractor(row);
              const isSelected = selectedKeys.has(key);
            
              return (
                <tr
                  key={key}
                  className={cn(
                    'transition-colors hover:bg-surface-raised',
                    isSelected && 'bg-brand/5',
                    onRowClick && 'cursor-pointer',
                  )}
                  onClick={() => onRowClick?.(row)}
                  aria-selected={isSelected || undefined}
                >
                  {selectable && (
                    <td className="px-3 py-3" onClick={(e) => e.stopPropagation()}>
                      <Checkbox
                        checked={isSelected}
                        onChange={() => handleSelectRow(key)}
                        aria-label={`Select row ${key}`}
                      />
                    </td>
                  )}
                  {columns.map((col) => (
                    <td
                      key={col.id}
                      className={cn(
                        'px-4 py-3 text-primary',
                        col.align === 'right' && 'text-right',
                        col.align === 'center' && 'text-center',
                      )}
                    >
                      {col.cell
                        ? col.cell(row)
                        : col.accessorKey
                        ? String(row[col.accessorKey] ?? '')
                        : null}
                    </td>
                  ))}
                  {rowActions && (
                    <td className="px-2" onClick={(e) => e.stopPropagation()}>
                      <DropdownMenu items={rowActions(row)} />
                    </td>
                  )}
                </tr>
              );
            })}
          </tbody>
        </table>
      </div>
    
      {pagination && onPageChange && (
        <Pagination
          page={pagination.page}
          totalPages={pagination.totalPages}
          total={pagination.total}
          onPageChange={onPageChange}
        />
      )}
    </div>
  );
}
```

### 3.2 Modal

```tsx
// ✅ Accessible modal with focus trap, escape close, body scroll lock
import { useEffect, useRef, useCallback } from 'react';
import { createPortal } from 'react-dom';
import { useFocusTrap } from '@/hooks/useFocusTrap';
import { useScrollLock } from '@/hooks/useScrollLock';

type ModalProps = {
  open: boolean;
  onClose: () => void;
  title: string;
  description?: string;
  children: React.ReactNode;
  size?: 'sm' | 'md' | 'lg' | 'xl' | 'full';
  /** Prevent closing on overlay click */
  persistent?: boolean;
};

export function Modal({
  open,
  onClose,
  title,
  description,
  children,
  size = 'md',
  persistent = false,
}: ModalProps) {
  const dialogRef = useRef<HTMLDivElement>(null);
  const titleId = useId();
  const descId = useId();
  
  // Focus trap
  useFocusTrap(dialogRef, open);
  
  // Scroll lock
  useScrollLock(open);
  
  // Close on Escape
  useEffect(() => {
    if (!open) return;
    const handleKey = (e: KeyboardEvent) => {
      if (e.key === 'Escape') onClose();
    };
    document.addEventListener('keydown', handleKey);
    return () => document.removeEventListener('keydown', handleKey);
  }, [open, onClose]);
  
  // Close on overlay click
  const handleOverlayClick = useCallback(
    (e: React.MouseEvent) => {
      if (!persistent && e.target === e.currentTarget) onClose();
    },
    [persistent, onClose]
  );
  
  if (!open) return null;
  
  const sizeClasses = {
    sm: 'max-w-sm',
    md: 'max-w-lg',
    lg: 'max-w-2xl',
    xl: 'max-w-4xl',
    full: 'max-w-[90vw]',
  };
  
  return createPortal(
    <div
      className="fixed inset-0 z-modal flex items-center justify-center"
      onClick={handleOverlayClick}
      role="presentation"
    >
      {/* Backdrop */}
      <div className="absolute inset-0 bg-black/50 animate-fade-in" aria-hidden="true" />
    
      {/* Dialog */}
      <div
        ref={dialogRef}
        role="dialog"
        aria-modal="true"
        aria-labelledby={titleId}
        aria-describedby={description ? descId : undefined}
        className={cn(
          'relative w-full rounded-xl bg-surface p-6 shadow-xl',
          'animate-slide-in',
          sizeClasses[size],
        )}
      >
        {/* Header */}
        <div className="flex items-start justify-between mb-4">
          <div>
            <h2 id={titleId} className="text-lg font-semibold text-primary">
              {title}
            </h2>
            {description && (
              <p id={descId} className="mt-1 text-sm text-secondary">
                {description}
              </p>
            )}
          </div>
          <button
            onClick={onClose}
            className="rounded-md p-1 text-secondary hover:text-primary hover:bg-surface-raised transition"
            aria-label="Close dialog"
          >
            <X className="h-5 w-5" />
          </button>
        </div>
      
        {/* Content */}
        {children}
      </div>
    </div>,
    document.body
  );
}

// Compound components for structured modals
Modal.Body = function ModalBody({ children }: { children: React.ReactNode }) {
  return <div className="py-2">{children}</div>;
};

Modal.Footer = function ModalFooter({ children }: { children: React.ReactNode }) {
  return <div className="flex justify-end gap-3 pt-4 border-t mt-4">{children}</div>;
};
```

---

## 4. Design Token Architecture

### 4.1 Token Hierarchy

```
Primitive Tokens (raw values)
  └── --blue-500: #3b82f6
  └── --gray-100: #f3f4f6
  └── --space-4:  1rem
      │
      ▼
Semantic Tokens (meaning)
  └── --color-brand: var(--blue-500)
  └── --color-surface: var(--white)
  └── --color-error: var(--red-500)
      │
      ▼
Component Tokens (scoped)
  └── --button-bg: var(--color-brand)
  └── --button-text: var(--color-text-inverse)
  └── --input-border: var(--color-border)
```

### 4.2 Dark Mode Strategy

```css
/* ✅ Override semantic tokens, not components */
:root {
  /* Primitive tokens — NEVER change per theme */
  --blue-500: #3b82f6;
  --gray-100: #f3f4f6;
  --gray-900: #111827;
  
  /* Semantic tokens — change per theme */
  --color-bg:           #ffffff;
  --color-bg-subtle:    #f9fafb;
  --color-text:         #111827;
  --color-text-muted:   #6b7280;
  --color-border:       #e5e7eb;
  --color-brand:        var(--blue-500);
}

[data-theme='dark'] {
  --color-bg:           #0f172a;
  --color-bg-subtle:    #1e293b;
  --color-text:         #f1f5f9;
  --color-text-muted:   #94a3b8;
  --color-border:       #334155;
  /* --color-brand stays the same */
}

/* ✅ Components use ONLY semantic tokens */
.card {
  background: var(--color-bg-subtle);
  border: 1px solid var(--color-border);
  color: var(--color-text);
}
/* This card automatically works in dark mode — zero component changes */
```

### 4.3 Theme Switcher

```tsx
export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const theme = useUIStore((s) => s.theme);
  
  useEffect(() => {
    const root = document.documentElement;
  
    if (theme === 'system') {
      const systemTheme = window.matchMedia('(prefers-color-scheme: dark)').matches
        ? 'dark'
        : 'light';
      root.setAttribute('data-theme', systemTheme);
    
      // Listen for system changes
      const mq = window.matchMedia('(prefers-color-scheme: dark)');
      const handler = (e: MediaQueryListEvent) => {
        root.setAttribute('data-theme', e.matches ? 'dark' : 'light');
      };
      mq.addEventListener('change', handler);
      return () => mq.removeEventListener('change', handler);
    }
  
    root.setAttribute('data-theme', theme);
  }, [theme]);
  
  return <>{children}</>;
}
```

---

## 5. Animation & Motion

### 5.1 Animation Principles

```css
/* ✅ Micro-interactions: fast, subtle */
.btn {
  transition: background-color 150ms ease, transform 100ms ease;
}
.btn:active {
  transform: scale(0.98);
}

/* ✅ Page transitions: smooth, meaningful */
@keyframes slideIn {
  from { opacity: 0; transform: translateY(8px); }
  to   { opacity: 1; transform: translateY(0); }
}
.animate-slide-in {
  animation: slideIn 200ms ease-out;
}

/* ✅ Staggered list animations */
.list-item {
  animation: fadeIn 200ms ease-out both;
}
.list-item:nth-child(1) { animation-delay: 0ms; }
.list-item:nth-child(2) { animation-delay: 50ms; }
.list-item:nth-child(3) { animation-delay: 100ms; }

/* ✅ Respect user preferences */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

### 5.2 Animation Rules

```
1. ✅ 150-300ms for UI transitions. Never > 500ms.
2. ✅ ease-out for entrances. ease-in for exits.
3. ✅ Transform/opacity only for 60fps (avoid animating layout properties).
4. ✅ Respect prefers-reduced-motion.
5. ✅ Loading skeletons shimmer gently (not aggressively).
6. ✅ Stagger list items for visual delight (50ms increments).
7. ❌ Never animate for the sake of it. Motion should convey meaning.
8. ❌ Never block interaction during animation.
9. ❌ Never use setTimeout for animation timing.
```

---

## 6. Responsive Design

### 6.1 Breakpoint Strategy

```css
/* ✅ Mobile-first breakpoints */
/* Default styles = mobile */
/* sm: 640px  — large phones landscape */
/* md: 768px  — tablets */
/* lg: 1024px — laptops */
/* xl: 1280px — desktops */
/* 2xl: 1536px — large desktops */

/* ✅ Use min-width (mobile-first) */
.card { padding: var(--space-4); }       /* mobile */
@media (min-width: 768px) {
  .card { padding: var(--space-6); }     /* tablet+ */
}

/* ✅ In Tailwind */
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
```

### 6.2 Responsive Component Patterns

```tsx
// ✅ Responsive sidebar
function AppLayout({ children }: { children: React.ReactNode }) {
  const isMobile = useMediaQuery('(max-width: 768px)');
  const sidebarOpen = useUIStore((s) => s.sidebarOpen);
  
  return (
    <div className="flex h-screen">
      {isMobile ? (
        // Mobile: drawer overlay
        <Drawer open={sidebarOpen} onClose={() => useUIStore.getState().toggleSidebar()}>
          <Sidebar />
        </Drawer>
      ) : (
        // Desktop: persistent sidebar
        <aside className={cn(
          'border-r bg-surface-raised transition-all duration-200',
          sidebarOpen ? 'w-64' : 'w-16'
        )}>
          <Sidebar collapsed={!sidebarOpen} />
        </aside>
      )}
    
      <main className="flex-1 overflow-auto">{children}</main>
    </div>
  );
}

// ✅ Responsive DataTable → Cards on mobile
function TicketList({ tickets }: { tickets: Ticket[] }) {
  const isMobile = useMediaQuery('(max-width: 768px)');
  
  if (isMobile) {
    return (
      <div className="space-y-3">
        {tickets.map((t) => <TicketCard key={t.id} ticket={t} />)}
      </div>
    );
  }
  
  return <DataTable columns={ticketColumns} data={tickets} />;
}
```

---

## 7. Icon System

```tsx
// ✅ Use lucide-react (tree-shakeable, consistent)
import { AlertCircle, Check, ChevronDown, X } from 'lucide-react';

// ✅ Wrap in a consistent Icon component
type IconProps = {
  icon: React.ComponentType<{ className?: string }>;
  size?: 'xs' | 'sm' | 'md' | 'lg';
  className?: string;
  label?: string;  // For standalone icons
};

const sizeMap = { xs: 'h-3 w-3', sm: 'h-4 w-4', md: 'h-5 w-5', lg: 'h-6 w-6' };

export function Icon({ icon: IconComp, size = 'md', className, label }: IconProps) {
  return (
    <IconComp
      className={cn(sizeMap[size], className)}
      aria-hidden={!label}
      aria-label={label}
      role={label ? 'img' : undefined}
    />
  );
}

// ✅ Usage
<Icon icon={AlertCircle} size="sm" className="text-error" />
<Icon icon={Check} label="Completed" />  // Accessible standalone icon
```

---

## 8. Loading States

```tsx
// ✅ Skeleton components matching the real content shape

export function Skeleton({ className }: { className?: string }) {
  return (
    <div
      className={cn('animate-pulse rounded-md bg-surface-raised', className)}
      aria-hidden="true"
    />
  );
}

// ✅ Match the real component's shape exactly
export function TicketCardSkeleton() {
  return (
    <div className="rounded-lg border p-4 space-y-3">
      <Skeleton className="h-5 w-3/4" />      {/* title */}
      <Skeleton className="h-4 w-1/2" />      {/* subtitle */}
      <div className="flex gap-2">
        <Skeleton className="h-6 w-16 rounded-full" /> {/* badge */}
        <Skeleton className="h-6 w-20 rounded-full" /> {/* badge */}
      </div>
    </div>
  );
}

export function TicketTableSkeleton({ rows = 10 }: { rows?: number }) {
  return (
    <div className="border rounded-lg overflow-hidden">
      {/* Header */}
      <div className="bg-surface-raised px-4 py-3 flex gap-4">
        {Array.from({ length: 5 }).map((_, i) => (
          <Skeleton key={i} className="h-4 flex-1" />
        ))}
      </div>
      {/* Rows */}
      {Array.from({ length: rows }).map((_, i) => (
        <div key={i} className="px-4 py-3 flex gap-4 border-t">
          {Array.from({ length: 5 }).map((_, j) => (
            <Skeleton key={j} className="h-4 flex-1" />
          ))}
        </div>
      ))}
    </div>
  );
}

// ✅ Rules:
// - Always match the skeleton to the real content's size/shape
// - Use subtle animation (not aggressive flashing)
// - Show skeletons, NOT spinners (except for buttons)
// - For tables: show exact number of expected rows
```

---

## 9. Toast / Notification System

```tsx
// ✅ Global toast system with types
import { create } from 'zustand';

type Toast = {
  id: string;
  type: 'success' | 'error' | 'warning' | 'info';
  title: string;
  description?: string;
  duration?: number; // ms, 0 = persistent
  action?: { label: string; onClick: () => void };
};

type ToastStore = {
  toasts: Toast[];
  add: (toast: Omit<Toast, 'id'>) => void;
  dismiss: (id: string) => void;
};

const useToastStore = create<ToastStore>((set) => ({
  toasts: [],
  add: (toast) => {
    const id = crypto.randomUUID();
    set((s) => ({ toasts: [...s.toasts, { ...toast, id }] }));
  
    const duration = toast.duration ?? 5000;
    if (duration > 0) {
      setTimeout(() => {
        set((s) => ({ toasts: s.toasts.filter((t) => t.id !== id) }));
      }, duration);
    }
  },
  dismiss: (id) => set((s) => ({ toasts: s.toasts.filter((t) => t.id !== id) })),
}));

// ✅ Convenience API
export const toast = {
  success: (title: string, opts?: Partial<Toast>) =>
    useToastStore.getState().add({ type: 'success', title, ...opts }),
  error: (title: string, opts?: Partial<Toast>) =>
    useToastStore.getState().add({ type: 'error', title, duration: 0, ...opts }),
  warning: (title: string, opts?: Partial<Toast>) =>
    useToastStore.getState().add({ type: 'warning', title, ...opts }),
  info: (title: string, opts?: Partial<Toast>) =>
    useToastStore.getState().add({ type: 'info', title, ...opts }),
};

// ✅ Toasts always have aria-live and role="alert"
// ✅ Error toasts are persistent (no auto-dismiss)
// ✅ Include undo action when relevant (e.g., "Ticket deleted" → Undo)
// ✅ Max 3 visible toasts, queue the rest
```

---

## 10. Storybook Best Practices

```tsx
// ✅ Every UI component has a Storybook story
// Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  title: 'UI/Button',
  component: Button,
  args: { children: 'Button' },
  argTypes: {
    variant: { control: 'select', options: ['primary', 'secondary', 'ghost', 'danger'] },
    size: { control: 'select', options: ['sm', 'md', 'lg'] },
    loading: { control: 'boolean' },
    disabled: { control: 'boolean' },
  },
};

export default meta;
type Story = StoryObj<typeof Button>;

export const Primary: Story = { args: { variant: 'primary' } };
export const Secondary: Story = { args: { variant: 'secondary' } };
export const Ghost: Story = { args: { variant: 'ghost' } };
export const Danger: Story = { args: { variant: 'danger' } };

export const Loading: Story = {
  args: { loading: true, children: 'Saving...' },
};

export const WithIcons: Story = {
  args: { leftIcon: <Plus className="h-4 w-4" />, children: 'Create' },
};

export const AllVariants: Story = {
  render: () => (
    <div className="flex gap-3 items-center">
      <Button variant="primary">Primary</Button>
      <Button variant="secondary">Secondary</Button>
      <Button variant="ghost">Ghost</Button>
      <Button variant="danger">Danger</Button>
    </div>
  ),
};

// ✅ Rules:
// - Every primitive has: default, all variants, disabled, loading
// - Every composite has: default, with error, empty state
// - Use Storybook for visual regression testing (Chromatic)
// - Stories are documentation — write them for new team members
```

---

> **"A design system is a product serving products."**
>
> Invest in it like you would any product: with research, iteration, and care.
> The cost of NOT having one is paid every time a developer guesses at spacing,
> creates a custom button variant, or asks "what color should this be?"
>
