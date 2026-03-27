# Quality Code Reference System

> **For AI agents.** This folder is a routing system. When a user asks you to build something, this README tells you which files to read so you can write code at production quality.

## How This Works

1. User asks you to build something
2. You read THIS file to figure out what kind of project it is
3. You read the specific `.md` files this README points you to
4. Those files contain: repo links, exact file paths to study, inline code patterns, and the stack to use
5. You write code matching that quality level

**You do NOT need to read every file.** Only read what matches the task.

---

## Step 1: What is the user building?

Read the user's request and classify it. Then go to the matching section below.

### Web Frontend (React/Next.js)

**If the user wants a landing page, marketing site, or portfolio site:**
- Read: [`frontend/landing-pages.md`](frontend/landing-pages.md) — hero sections, CTAs, marketing blocks, scroll animations
- Read: [`animation/motion.md`](animation/motion.md) — Framer Motion presets, GSAP scroll effects, CSS keyframe patterns
- Read: [`frontend/theming.md`](frontend/theming.md) — CSS variable tokens, dark mode, color systems

**If the user wants a SaaS dashboard or admin panel:**
- Read: [`frontend/dashboards.md`](frontend/dashboards.md) — layouts, sidebars, tables, charts, modals
- Read: [`frontend/theming.md`](frontend/theming.md) — CSS variable tokens, dark mode, color systems
- Read: [`architecture/state-management.md`](architecture/state-management.md) — Zustand patterns, React Query, state splitting

**If the user wants a component library or design system:**
- Read: [`frontend/components.md`](frontend/components.md) — compound components, headless primitives, variant APIs
- Read: [`frontend/theming.md`](frontend/theming.md) — token systems, color scales

**If the user wants a blog, docs site, or content site:**
- Read: [`frontend/landing-pages.md`](frontend/landing-pages.md) — layout patterns, typography
- Read: [`frontend/theming.md`](frontend/theming.md) — theming tokens

**If the user wants an e-commerce site:**
- Read: [`frontend/dashboards.md`](frontend/dashboards.md) — product grids, cart modals, checkout flows share dashboard patterns
- Read: [`frontend/landing-pages.md`](frontend/landing-pages.md) — marketing sections
- Read: [`animation/motion.md`](animation/motion.md) — micro-interactions, hover effects

**If the user wants a mobile-first or responsive web app:**
- Read: [`frontend/responsive.md`](frontend/responsive.md) — mobile nav, drawers, touch targets, responsive grids
- Read: [`animation/motion.md`](animation/motion.md) — gesture-based UI, bottom sheets

### Data & Visualization

**If the user wants charts, graphs, or a data dashboard:**
- Read: [`data-viz/charts.md`](data-viz/charts.md) — React chart libraries, D3 patterns, theming charts

**If the user wants a financial/trading UI:**
- Read: [`data-viz/charts.md`](data-viz/charts.md) — candlestick charts, real-time data, Canvas rendering
- Read: [`finance-ml/trading-ui.md`](finance-ml/trading-ui.md) — trading dashboards, financial chart styling

### Finance, Quant & ML

**If the user wants an ML pipeline or model training:**
- Read: [`finance-ml/ml-pipelines.md`](finance-ml/ml-pipelines.md) — sklearn patterns, experiment configs, model zoos

**If the user wants portfolio optimization or backtesting:**
- Read: [`finance-ml/portfolio-backtest.md`](finance-ml/portfolio-backtest.md) — vectorized backtesting, walk-forward validation, portfolio optimization

**If the user wants quant trading strategies:**
- Read: [`finance-ml/trading-ui.md`](finance-ml/trading-ui.md) — strategy notebooks, signal generation, financial visualization

### Architecture & Tooling

**If the user wants to set up a new project from scratch:**
- Read: [`architecture/project-structure.md`](architecture/project-structure.md) — monorepo, feature folders, file organization
- Read: [`dx/tooling.md`](dx/tooling.md) — ESLint, Husky, CI/CD, testing setup

**If the user wants a real-time app (chat, collaboration):**
- Read: [`architecture/state-management.md`](architecture/state-management.md) — Zustand at scale, slice patterns
- Read: [`frontend/components.md`](frontend/components.md) — compound components

**If the user is building an API or backend:**
- Read: [`architecture/project-structure.md`](architecture/project-structure.md) — tRPC, Prisma, monorepo patterns
- Read: [`dx/tooling.md`](dx/tooling.md) — testing, CI/CD, monitoring

---

## Step 2: Default Stack

If the user does NOT specify a stack, use these defaults:

| Layer | Default | Why |
|---|---|---|
| Framework | Next.js (App Router) | Most repos here use it; best docs; server components |
| Language | TypeScript (strict) | Every top repo uses TS |
| Styling | Tailwind CSS + CSS variables | shadcn/ui ecosystem standard |
| Components | shadcn/ui (Radix primitives) | Copy-paste, own the code, accessible |
| State (UI) | Zustand | Lightweight, scalable slice pattern |
| State (server) | React Query or Server Actions | Depends on data fetching pattern |
| Animation | Framer Motion | For interactions. CSS keyframes for simple effects |
| Charts | Recharts or nivo | Recharts for simple, nivo for complex |
| Python ML | scikit-learn + Pandas | sklearn API is the standard interface |
| Python viz | Plotly | Interactive, works in notebooks and dashboards |
| Python finance | vectorbt + skfolio | Vectorized backtesting + portfolio optimization |

---

## Step 3: Universal Code Rules

**Apply these to EVERY file you write, regardless of category.** These are distilled from all 36 reference repos.

### Always use `cn()` for conditional Tailwind classes
```tsx
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

### Always use CSS variables for theme tokens — never hardcode colors
```css
:root {
  --background: 0 0% 100%;
  --foreground: 240 10% 3.9%;
  --primary: 240 5.9% 10%;
  --muted: 240 4.8% 95.9%;
  --border: 240 5.9% 90%;
  --radius: 0.5rem;
}
.dark {
  --background: 240 10% 3.9%;
  --foreground: 0 0% 98%;
}
```

### Always use feature-based folder structure
```
src/
  features/
    auth/
      api/
      components/
      hooks/
      types/
    dashboard/
      ...
  components/   # shared only
  lib/          # cn(), api client, etc.
  stores/       # global Zustand stores
```

### Always use variant-based component APIs
```tsx
import { cva, type VariantProps } from "class-variance-authority";
const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        outline: "border border-input hover:bg-accent",
        ghost: "hover:bg-accent hover:text-accent-foreground",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 px-3",
        lg: "h-11 px-8",
      },
    },
    defaultVariants: { variant: "default", size: "default" },
  }
);
```

### Always split state by type
```
UI state (sidebar open, modal visible)     → Zustand
Server data (users, posts, API responses)  → React Query / server actions
Form state (field values, validation)      → react-hook-form
URL state (filters, pagination)            → useSearchParams
```

### Always design mobile-first
```tsx
// Bottom nav on mobile, sidebar on desktop
<aside className="hidden md:flex md:w-64 md:flex-col">
  <Sidebar />
</aside>
<nav className="fixed bottom-0 left-0 right-0 md:hidden">
  <BottomNav />
</nav>
```

### For Python: always use sklearn-compatible interfaces
```python
class MyModel(BaseEstimator):
    def fit(self, X, y=None):
        return self
    def predict(self, X):
        return results

# NEVER random split time-series. Always walk-forward.
```

---

## Step 4: Fetching Repo Code

When you need to see actual source code from a referenced repo:

```
# Raw file from GitHub:
https://raw.githubusercontent.com/{owner}/{repo}/main/{path}

# Example:
https://raw.githubusercontent.com/emilkowalski/sonner/main/src/state.ts
```

Use `WebFetch` on these URLs to pull the actual code when the inline snippets in the category files aren't enough.

**If a file path is stale** (404), search the repo for the concept name, not the exact path. Repos refactor.

---

## File Map

```
quality-references/
  README.md                          ← YOU ARE HERE (router)
  frontend/
    landing-pages.md                 ← Hero sections, marketing blocks, visual polish
    dashboards.md                    ← Admin panels, SaaS dashboards, tables, modals
    components.md                    ← Component architecture, headless primitives, APIs
    theming.md                       ← Color systems, CSS variables, dark mode
    responsive.md                    ← Mobile-first, drawers, touch targets, responsive grids
  animation/
    motion.md                        ← Framer Motion, GSAP, CSS keyframes, scroll effects
  data-viz/
    charts.md                        ← React charts, D3, Canvas rendering, dashboards
  finance-ml/
    ml-pipelines.md                  ← sklearn patterns, experiment config, model training
    portfolio-backtest.md            ← Backtesting engines, portfolio optimization
    trading-ui.md                    ← Financial chart styling, strategy notebooks
  architecture/
    project-structure.md             ← Monorepos, feature folders, file organization
    state-management.md              ← Zustand, React Query, state splitting patterns
  dx/
    tooling.md                       ← ESLint, Husky, CI/CD, testing, monitoring
```
