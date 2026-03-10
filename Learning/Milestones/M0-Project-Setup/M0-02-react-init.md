# Task M0-02: Initialize React Project

**Type:** UI
**Status:** NOT_STARTED
**Depends On:** None

---

## 1. Pre-Work (Learn First)

### Concepts You Need
- [ ] Vite (fast React build tool — replaces Create React App)
- [ ] TypeScript strict mode
- [ ] Package managers (npm/bun)

### Resources
- [Vite Getting Started](https://vitejs.dev/guide/) — Scaffolding section (5 min)
- [TypeScript in 5 minutes](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html) (5 min)
- [Ant Design Quick Start](https://ant.design/docs/react/getting-started) — Install + first component (10 min)

### Self-Check
1. What's the difference between Vite and Webpack?
2. What does `"strict": true` in tsconfig.json enable?
3. Why Ant Design instead of building components from scratch?

---

## 2. Scope

### What This Task Produces
- React 18 app with TypeScript strict mode via Vite
- All libraries installed: Ant Design, TanStack Query, Zustand, Tailwind CSS, React Hook Form, Zod
- Basic App.tsx rendering "HR-Suite" text
- Dev server running on port 5173

### What This Task Does NOT Do
- No routing setup (will add with first screens)
- No API client (will add with auth)
- No component library (will build as needed)

### Files You'll Create
| Action | File Path | Why |
|--------|-----------|-----|
| CREATE | `frontend/` | Entire Vite scaffold |
| MODIFY | `frontend/tsconfig.json` | Ensure strict mode |
| CREATE | `frontend/tailwind.config.js` | Tailwind configuration |
| MODIFY | `frontend/src/App.tsx` | Basic app shell |

---

## 3. Dependencies

### Global Dependencies
| Dependency | Install | Why |
|------------|---------|-----|
| Node.js 20+ | `node --version` | JavaScript runtime |
| npm or bun | Comes with Node / `bun --version` | Package manager |

### NPM Packages to Install
```bash
# Core
npm create vite@latest frontend -- --template react-ts

# UI & Styling
npm install antd @ant-design/icons tailwindcss @tailwindcss/vite

# State Management
npm install @tanstack/react-query zustand

# Forms
npm install react-hook-form @hookform/resolvers zod

# Routing
npm install react-router-dom
```

---

## 4. Implementation Flow

### Step-by-Step
1. **Scaffold** — `npm create vite@latest frontend -- --template react-ts`
2. **Install dependencies** — All packages listed above
3. **Configure TypeScript** — Ensure `strict: true` in tsconfig.json
4. **Configure Tailwind** — Add to vite config via `@tailwindcss/vite` plugin
5. **Add Tailwind import** — `@import "tailwindcss"` in main CSS
6. **Clean up** — Remove Vite boilerplate, set App.tsx to simple render
7. **Verify** — `npm run dev` opens in browser, no errors

### Verification Flow
```
npm run dev → browser opens → "HR-Suite" renders → no console errors → TypeScript compiles
```

---

## 5. Edge Cases

| Scenario | Expected Behavior | How to Handle |
|----------|-------------------|---------------|
| Node version too old | Vite may fail | Use nvm to install Node 20+ |
| Port 5173 in use | Vite picks next port | Fine, or set in vite.config.ts |
| TypeScript errors from libraries | Types missing | Install @types/* packages |

---

## 6. Testing

### How to Verify It Works
- [ ] `npm run dev` starts dev server without errors
- [ ] Browser shows "HR-Suite" text
- [ ] No TypeScript errors (`npm run build` succeeds)
- [ ] No console errors in browser DevTools
- [ ] Ant Design component renders (add a `<Button type="primary">Test</Button>` temporarily)
- [ ] Tailwind utility class works (add `<p className="text-red-500">Red text</p>` temporarily)

---

## 7. Done Checklist

- [ ] Vite + React + TypeScript scaffolded
- [ ] All libraries installed (antd, tanstack-query, zustand, tailwind, rhf, zod, react-router)
- [ ] TypeScript strict mode enabled
- [ ] Tailwind CSS working
- [ ] `npm run build` produces no errors
- [ ] Committed: "M0-02: initialize React project with TypeScript, Ant Design, TanStack Query, Zustand, Tailwind"
- [ ] Updated TRACKER.md
