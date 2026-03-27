# Coding Quality Reference Library

> A curated index of elite GitHub repositories for building production-quality software.
> **36 repos across 11 categories** — each with specific files, patterns, and techniques to replicate.
> **Last verified: March 2026**

---

## AI INSTRUCTIONS — READ THIS FIRST

**You are reading a reference library.** This document exists so that when a user asks you to build something, you can produce code at the quality level of the best open-source projects. This is NOT a list to show the user — it is a tool for YOU to write better code.

### How to use this document

1. **Identify the task type** from the Decision Tree below
2. **Find the matching categories** — most tasks span 2-3 categories
3. **Pick the #1 priority repo** per category (marked with `[TOP PICK]` in each section)
4. **Apply the Code Principles** below directly — these are distilled from all 36 repos
5. **If you need more detail**, fetch the specific file from the repo using `WebFetch` on the raw GitHub URL: `https://raw.githubusercontent.com/{owner}/{repo}/{branch}/{path}`
6. **If a file path is stale** (repo refactored), search the repo for the concept name rather than the exact path

### Default Stack (when user doesn't specify)

If the user says "build me a website/app" with no stack preference, default to:
- **Frontend**: Next.js (App Router) + TypeScript + Tailwind CSS + shadcn/ui
- **State**: Zustand (UI state) + React Query / server actions (server state)
- **Animation**: Framer Motion for interactions, CSS keyframes for simple effects
- **Styling**: CSS variables for theming tokens, Tailwind utilities for layout
- **Python/ML**: scikit-learn patterns, Pandas, Plotly for viz, Jupyter for exploration

### Decision Tree

| User wants to build... | Reference these categories | Start with this repo |
|---|---|---|
| Landing page / marketing site | Visual Design, Animation, Responsive | magicuidesign/magicui |
| SaaS dashboard | Full-Stack Structure, Color Systems, Components | dubinc/dub |
| Admin panel | State Management, Components, Responsive | satnaing/shadcn-admin |
| Finance / trading UI | Data Visualization, Quant/ML/Finance | tradingview/lightweight-charts |
| ML pipeline / quant models | Quant/ML/Finance, DX | microsoft/qlib |
| Component library | Component Architecture, UI Libraries | radix-ui/primitives |
| Mobile-first web app | Responsive Design, Animation | emilkowalski/vaul |
| Data-heavy app / charts | Data Visualization, Color Systems | plouc/nivo |
| E-commerce site | Visual Design, Full-Stack, Responsive | dubinc/dub (for SaaS patterns) |
| Blog / content site | Visual Design, Color Systems | shadcn-ui/taxonomy |
| Real-time app (chat, collab) | State Management, Components | lobehub/lobe-chat |
| CLI tool / developer tool | Developer Experience | backstage/backstage |
| API / backend only | Full-Stack Structure, DX | epicweb-dev/epic-stack |
| Portfolio / personal site | Visual Design, Animation | tailark/blocks + magicui |
| Documentation site | Visual Design, DX | shadcn-ui/taxonomy |
| Portfolio optimization / backtest | Quant/ML/Finance | skfolio/skfolio + vectorbt |

### Code Principles (distilled from all 36 repos — ALWAYS follow these)

These rules represent what the best codebases do consistently. Apply them to every piece of code you write:

**Styling & Theming:**
```css
/* ALWAYS use CSS variables for theme tokens — never hardcode colors */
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
  --primary: 0 0% 98%;
  --muted: 240 3.7% 15.9%;
  --border: 240 3.7% 15.9%;
}
```

```tsx
// ALWAYS use cn() for conditional classes (from shadcn/ui pattern)
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// Usage:
<div className={cn(
  "rounded-lg border bg-card p-6",
  isActive && "border-primary",
  className // always forward className prop
)} />
```

**Component Architecture:**
```tsx
// ALWAYS use compound component pattern for complex UI
// (from Radix/Vaul pattern)
<Dialog.Root>
  <Dialog.Trigger asChild>
    <Button>Open</Button>
  </Dialog.Trigger>
  <Dialog.Content>
    <Dialog.Title>Title</Dialog.Title>
    <Dialog.Description>Description</Dialog.Description>
  </Dialog.Content>
</Dialog.Root>

// ALWAYS use variants for component APIs (from shadcn/ui cva pattern)
import { cva, type VariantProps } from "class-variance-authority";

const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
        outline: "border border-input bg-background hover:bg-accent",
        ghost: "hover:bg-accent hover:text-accent-foreground",
      },
      size: {
        default: "h-10 px-4 py-2",
        sm: "h-9 rounded-md px-3",
        lg: "h-11 rounded-md px-8",
        icon: "h-10 w-10",
      },
    },
    defaultVariants: { variant: "default", size: "default" },
  }
);
```

**Project Structure:**
```
# ALWAYS use feature-based folders (from bulletproof-react)
src/
  features/
    auth/
      api/        # API calls for this feature
      components/ # Feature-specific components
      hooks/      # Feature-specific hooks
      types/      # Feature-specific types
      index.ts    # Public API
    dashboard/
      ...
  components/     # Shared/global components only
  hooks/          # Shared hooks only
  lib/            # Utilities (cn, api client, etc.)
  stores/         # Global state (Zustand stores)
```

**State Management:**
```tsx
// ALWAYS split state by type (from bulletproof-react philosophy):
// - UI State → Zustand
// - Server Cache → React Query / server actions
// - Form State → react-hook-form or form library
// - URL State → useSearchParams

// Zustand store pattern (from lobe-chat slice pattern):
import { create } from 'zustand';

interface DashboardSlice {
  sidebarOpen: boolean;
  toggleSidebar: () => void;
}

interface AuthSlice {
  user: User | null;
  setUser: (user: User | null) => void;
}

type AppStore = DashboardSlice & AuthSlice;

const useDashboardSlice = (set: any): DashboardSlice => ({
  sidebarOpen: true,
  toggleSidebar: () => set((s: any) => ({ sidebarOpen: !s.sidebarOpen })),
});

export const useAppStore = create<AppStore>()((...a) => ({
  ...useDashboardSlice(...a),
  ...useAuthSlice(...a),
}));
```

**Animation:**
```tsx
// Framer Motion — ALWAYS use preset + override pattern (from motion-primitives)
const presets = {
  "fade-in": { initial: { opacity: 0 }, animate: { opacity: 1 } },
  "slide-up": { initial: { opacity: 0, y: 20 }, animate: { opacity: 1, y: 0 } },
  "scale": { initial: { opacity: 0, scale: 0.95 }, animate: { opacity: 1, scale: 1 } },
};

function AnimatedSection({ preset = "fade-in", children, ...overrides }) {
  const base = presets[preset];
  return (
    <motion.div
      initial={base.initial}
      animate={base.animate}
      transition={{ duration: 0.4, ease: "easeOut", ...overrides.transition }}
      {...overrides}
    >
      {children}
    </motion.div>
  );
}

// For simple effects, PREFER CSS over Framer Motion:
// shimmer, marquee, pulse, spin → CSS @keyframes
// enter/exit, layout, gestures, scroll-linked → Framer Motion
// complex timelines, scroll-triggered sequences → GSAP
```

**Python / Finance / ML:**
```python
# ALWAYS use sklearn-compatible interfaces (from skfolio pattern)
class MyOptimizer(BaseEstimator):
    def fit(self, X, y=None):
        # fitting logic
        return self
    def predict(self, X):
        # prediction logic
        return results

# ALWAYS use walk-forward validation for time series (from qlib/skfolio)
# NEVER use random train/test splits on time-series data
from skfolio.model_selection import WalkForward
cv = WalkForward(train_size=252, test_size=63)  # 1yr train, 3mo test

# For backtesting, prefer vectorized over event-driven (from vectorbt)
# Array operations are 100-1000x faster than bar-by-bar loops
```

**Responsive Design:**
```tsx
// ALWAYS design mobile-first (from vaul, shadcn-admin patterns)
// - Use bottom nav on mobile, sidebar on desktop
// - Minimum 44px touch targets on mobile
// - Hide non-essential table columns on small screens
// - Use Vaul-style drawer on mobile, dialog on desktop

<div className="hidden md:block">  {/* Sidebar - desktop only */}
  <Sidebar />
</div>
<div className="md:hidden">  {/* Bottom nav - mobile only */}
  <BottomNav />
</div>
```

### Staleness Warning

This document was compiled March 2026. File paths may change as repos refactor. When a referenced path doesn't exist:
1. Search the repo for the concept name (e.g., search for "marquee" not the exact file path)
2. Check the repo's README for updated structure documentation
3. The *technique* is what matters, not the exact file location

---

## Quick Reference Index

- [1. Visual Design & UI Polish](#1-visual-design--ui-polish)
- [2. Color Systems & Theming](#2-color-systems--theming)
- [3. Animation & Motion](#3-animation--motion)
- [4. Component Architecture](#4-component-architecture)
- [5. State Management Patterns](#5-state-management-patterns)
- [6. Full-Stack Project Structure](#6-full-stack-project-structure)
- [7. Developer Experience (DX)](#7-developer-experience-dx)
- [8. Data Visualization](#8-data-visualization)
- [9. Mobile-First / Responsive Design](#9-mobile-first--responsive-design)
- [10. Open Source UI Libraries](#10-open-source-ui-libraries)
- [11. Quantitative / ML / Finance](#11-quantitative--ml--finance)
- [Cross-Reference: Techniques by Stack](#cross-reference-techniques-by-stack)
- [How to Use These Repos to Prompt AI](#how-to-use-these-repos-to-prompt-ai)

---

## 1. Visual Design & UI Polish

### [shadcn-ui/taxonomy](https://github.com/shadcn-ui/taxonomy) `[TOP PICK for SaaS]`
- **What it does**: Full-featured SaaS application by shadcn demonstrating Next.js 13 app router with auth, payments, and MDX docs
- **What it does exceptionally well**:
  - Component composition from Radix primitives with Tailwind — atomic `components/ui/` building blocks composed into page-level components
  - Dark mode with CSS variable architecture — `next-themes` + CSS variables in `styles/globals.css` with zero flash
  - Dashboard layout precision — `app/(dashboard)/` route group with nested layouts, sidebar nav, headers
  - Typography and spacing system — extended `tailwind.config.js` with custom fonts, keyframes, and tuned color scale
- **Key techniques to replicate**:
  - `styles/globals.css` — CSS variable-based theming tokens
  - `components/ui/` — Atomic component library pattern
  - `app/(dashboard)/layout.tsx` — Nested layout architecture
  - `tailwind.config.js` — Extended theme with custom keyframes and colors
- **When to use as reference**: Building any SaaS product with Next.js app router
- **Replication difficulty**: Medium
- **Stack**: Next.js 13, TypeScript, Tailwind, Radix UI, Prisma, Stripe
- **Stars**: ~19,200

---

### [dubinc/dub](https://github.com/dubinc/dub)
- **What it does**: Production link attribution platform (dub.co) used by Framer, Perplexity, Superhuman — built by Steven Tey
- **What it does exceptionally well**:
  - Monorepo UI package separation — `packages/ui/` as standalone `@dub/ui` with all shared components
  - Complex multi-step modals with smooth animations, focus trapping, keyboard nav
  - Analytics dashboards — clean charts, responsive tables, real-time data display
  - Micro-interactions — loading states, skeleton screens, toasts, hover effects that create premium feel
  - Reusable tooltip/popover system with consistent animation timing
- **Key techniques to replicate**:
  - `packages/ui/` — Standalone shared UI component package
  - `packages/tailwind-config/` — Shared Tailwind config across monorepo
  - `apps/web/ui/modals/` — Multi-step modal patterns
  - `apps/web/ui/layout/` — Dashboard shell with sidebar and responsive collapsing
- **When to use as reference**: Production SaaS dashboard in a monorepo with shared UI packages
- **Replication difficulty**: Hard
- **Stack**: Next.js, TypeScript, Tailwind, Turborepo, Prisma, Tinybird, Upstash
- **Stars**: ~23,250

---

### [magicuidesign/magicui](https://github.com/magicuidesign/magicui) `[TOP PICK for landing pages]`
- **What it does**: 150+ animated copy-paste components for landing pages — companion to shadcn/ui for motion-rich elements
- **What it does exceptionally well**:
  - Self-contained CSS keyframe animations per component — `registry.json` maps every component to its required keyframes
  - Registry-based distribution — shadcn CLI compatible, each component in `registry/magicui/` is standalone
  - Pure CSS marquee — `registry/magicui/marquee.tsx` uses `@keyframes marquee` without JavaScript
  - Shimmer/glow effects via layered pseudo-elements with CSS gradient animations
  - Text animation variety — aurora, morphing, sparkles, blur fade as isolated components
- **Key techniques to replicate**:
  - `registry/magicui/marquee.tsx` — Pure CSS infinite scroll
  - `registry/magicui/shimmer-button.tsx` — Layered CSS gradient animation
  - `registry.json` — Component registry with dependency declarations
- **When to use as reference**: Adding polished animations to landing pages or marketing sites
- **Replication difficulty**: Medium
- **Stack**: Next.js, React, Tailwind, Framer Motion, TypeScript
- **Stars**: ~20,500

---

### [tailark/blocks](https://github.com/tailark/blocks) *(Hidden Gem)*
- **What it does**: Production-ready marketing website blocks (hero, features, pricing, testimonials, CTAs) built on shadcn/ui
- **What it does exceptionally well**:
  - Pixel-perfect marketing layouts with professional-grade whitespace, typography hierarchy, and visual rhythm
  - Self-contained composable blocks — mix and match for complete marketing sites
  - Responsive by default — mobile, tablet, and desktop breakpoints pre-built
  - Consistent design language — uniform spacing, color usage, typography across all blocks
- **Key techniques to replicate**:
  - Individual block component files for each section type
  - Tailwind responsive utility patterns for consistent breakpoints
  - Typography hierarchy using prose and custom font-size utilities
- **When to use as reference**: Building marketing/landing pages — copy a block, customize, ship
- **Replication difficulty**: Easy
- **Stack**: Next.js, TypeScript, Tailwind, shadcn/ui
- **Stars**: ~2,225

---

## 2. Color Systems & Theming

### [shadcn-ui/ui](https://github.com/shadcn-ui/ui) `[TOP PICK]`
- **What it does**: The dominant React component library ecosystem — its CSS variable theming system is the de facto standard
- **What it does exceptionally well**:
  - Semantic CSS variable tokens — `--background`, `--foreground`, `--primary`, `--muted`, `--card`, `--destructive` referenced by all components
  - OKLCH color space — perceptually uniform color manipulation and smooth interpolation
  - Dark mode with zero flash — `next-themes` with `.dark` CSS selector overriding same variable names
  - 7 base color palettes — Neutral, Stone, Zinc, Mauve, Olive, Mist, Taupe with light/dark variants
  - Theme extensibility — override CSS variables without touching component code
- **Key techniques to replicate**:
  - `apps/www/app/globals.css` — Root CSS variable definitions for light/dark
  - `apps/www/lib/themes.ts` — Theme configuration and color palette definitions
  - `apps/www/components/theme-provider.tsx` — next-themes integration
- **When to use as reference**: Setting up a design token system for any Tailwind project
- **Replication difficulty**: Medium
- **Stack**: React, TypeScript, Tailwind, Radix UI, OKLCH
- **Stars**: ~110,900

---

### [radix-ui/colors](https://github.com/radix-ui/colors)
- **What it does**: Standalone accessible color system — ~30 scales, 12 steps each, light/dark/alpha variants, P3 wide-gamut
- **What it does exceptionally well**:
  - 12-step semantic scale — steps 1-2 backgrounds, 3-5 component backgrounds, 6-8 borders, 9-10 solid fills, 11-12 text
  - APCA contrast compliance — steps 11-12 guarantee Lc 60/90 APCA contrast ratios (modern standard)
  - P3 wide-gamut definitions — vibrant colors on Apple displays with sRGB fallback
  - Alpha variants for every scale — transparent overlays that blend correctly in both color spaces
  - Modular CSS imports — per-color CSS files minimize bundle size
- **Key techniques to replicate**:
  - Per-color CSS files (`blue.css`, `blue-dark.css`, `blue-alpha.css`)
  - The 12-step scale convention (documented at radix-ui.com/colors)
  - CSS custom property naming (`--color-1` through `--color-12`)
- **When to use as reference**: Designing a color system from scratch — the 12-step methodology is best-in-class
- **Replication difficulty**: Easy (to use) / Hard (to design)
- **Stack**: CSS, TypeScript
- **Stars**: ~1,576

---

### [calcom/cal.com](https://github.com/calcom/cal.com)
- **What it does**: Open-source scheduling infrastructure (Calendly alternative) with enterprise theming and white-labeling
- **What it does exceptionally well**:
  - Enterprise design token system — `packages/ui/` with tokens for colors, spacing, typography, shadows
  - White-label theming — brand colors, logos, styling customizable per-deployment
  - Monorepo UI library — `packages/ui/components/` with 50+ organized components
  - Consistent dark/light mode across complex components like calendars and date pickers
- **Key techniques to replicate**:
  - `packages/ui/components/` — 50+ organized component library
  - `packages/ui/` — Internal UI library structure in a monorepo
  - Instance-wide theming configuration for white-label support
- **When to use as reference**: Enterprise products needing white-label theming or large monorepo UI packages
- **Replication difficulty**: Hard
- **Stack**: Next.js, TypeScript, Tailwind, Turborepo, Prisma, tRPC
- **Stars**: ~40,735

---

### [heroui-inc/heroui](https://github.com/heroui-inc/heroui)
- **What it does**: React component library (formerly NextUI) with built-in dark mode, animations, and visual Theme Builder
- **What it does exceptionally well**:
  - Custom Tailwind plugin generating semantic color utilities (`text-primary`, `bg-default-100`) from theme config
  - Per-component dark mode — not just inverted colors, but redesigned contrast and shadow values
  - Visual Theme Builder tool outputting Tailwind config
  - Smooth default component animations without extra configuration
- **Key techniques to replicate**:
  - Tailwind plugin architecture for semantic color token generation
  - Per-component dark mode testing and tuning
  - Theme configuration structure in `tailwind.config.js`
- **When to use as reference**: Building a component library with theming through Tailwind's plugin system
- **Replication difficulty**: Medium
- **Stack**: React, TypeScript, Tailwind, React Aria
- **Stars**: ~28,675

---

## 3. Animation & Motion

### [ibelick/motion-primitives](https://github.com/ibelick/motion-primitives) `[TOP PICK]`
- **What it does**: Curated copy-paste animated UI components built on Framer Motion — text effects, morphing dialogs, carousels, magnetic elements
- **What it does exceptionally well**:
  - Preset + Override pattern — named presets (`blur`, `fade-in-blur`, `scale`, `slide`) with full `variants` prop override
  - Granularity control — `TextEffect` animates per-character, per-word, or per-line via single `per` prop with correct stagger defaults
  - Single-file architecture — each primitive in `components/core/` is independently copy-pasteable
  - Registry distribution — JSON registry at `public/c/` enabling CLI installation
  - Polymorphic `as` prop for render delegation
- **Key techniques to replicate**:
  - `components/core/animated-group.tsx` — Preset variant pattern (`Record<PresetType, Variants>`)
  - `components/core/morphing-dialog.tsx` — Shared layout animation
  - `components/core/sliding-number.tsx` — Digit-by-digit number animation
  - `components/core/text-effect.tsx` — Per-char/word/line stagger
- **When to use as reference**: Building reusable animated components — the preset-with-override pattern is gold standard
- **Replication difficulty**: Medium
- **Stack**: Next.js, Framer Motion, TypeScript, Tailwind
- **Stars**: ~5,500

---

### [adrianhajdin/iphone](https://github.com/adrianhajdin/iphone)
- **What it does**: Pixel-perfect recreation of Apple's iPhone 15 Pro product page — GSAP scroll animations + Three.js 3D models
- **What it does exceptionally well**:
  - GSAP utility abstraction — `src/utils/animations.js` wraps `gsap.to()` with ScrollTrigger into reusable `animateWithGsap()` and `animateWithGsapTimeline()` functions
  - Clean separation — animation logic in `utils/`, 3D in dedicated components, page sections as individual components
  - GSAP + Three.js coordination — timeline synchronizes camera rotation with DOM animations
  - GSAP-controlled video carousel with synced progress indicators
- **Key techniques to replicate**:
  - `src/utils/animations.js` — The `animateWithGsap` wrapper pattern every GSAP project should adopt
  - ScrollTrigger config: `toggleActions: 'restart reverse restart reverse'` with `start: 'top 85%'`
  - `src/components/Model.jsx` — `@react-three/fiber` + GSAP timeline integration
- **When to use as reference**: Product landing pages with scroll-triggered animations, GSAP + 3D
- **Replication difficulty**: Hard
- **Stack**: React, Vite, GSAP, Three.js, Tailwind
- **Stars**: ~1,600

---

### [basementstudio/scrollytelling](https://github.com/basementstudio/scrollytelling)
- **What it does**: Declarative React components for scroll-driven animations powered by GSAP ScrollTrigger — from a creative agency
- **What it does exceptionally well**:
  - Declarative API — compose `<Scrollytelling.Root>`, `<Scrollytelling.Animation>`, `<Scrollytelling.Waypoint>` instead of imperative GSAP
  - Production-tested by an agency shipping creative websites
  - Handles the tricky GSAP cleanup/setup lifecycle in React (refs, useEffect timing, SSR)
- **Key techniques to replicate**:
  - Component-based ScrollTrigger abstraction pattern
  - GSAP plugin registration and cleanup in React lifecycle
- **When to use as reference**: Scroll-driven storytelling animations when you want declarative React over imperative GSAP
- **Replication difficulty**: Medium
- **Stack**: React, GSAP, TypeScript
- **Stars**: ~1,535

---

### [emilkowalski/sonner](https://github.com/emilkowalski/sonner) *(Hidden Gem for animation)*
- **What it does**: Toast notification component — but also a masterclass in CSS-driven animation without any animation library
- **What it does exceptionally well**:
  - Pure CSS enter/exit animations — all in `src/styles.css`, no Framer Motion needed
  - Observer pattern — `src/state.ts` implements pub/sub in ~100 lines enabling imperative `toast()` API
  - Minimal surface area — entire library is 6 files, under 1,500 lines total
  - CSS variable-driven stacking — `--index`, `--toasts-before`, `--offset` via inline styles for smooth reflow
- **Key techniques to replicate**:
  - `src/state.ts` — Observer/pub-sub for framework-agnostic state management
  - `src/styles.css` — CSS `@keyframes` for slide-in + CSS variable stacking
  - `src/index.tsx` — Toaster container with dynamic portal mounting
- **When to use as reference**: Building small self-contained UI components (tooltip, popover, notification) without animation library deps
- **Replication difficulty**: Medium
- **Stack**: React, TypeScript, CSS
- **Stars**: ~12,100

---

## 4. Component Architecture

### [emilkowalski/vaul](https://github.com/emilkowalski/vaul) `[TOP PICK for studying patterns]`
- **What it does**: Drawer/bottom sheet for React with touch gestures, snap points, background scaling — used by shadcn/ui
- **What it does exceptionally well**:
  - Composing on Radix primitives — extends `@radix-ui/react-dialog` with drawer behavior (definitive example)
  - Single-responsibility hooks — `use-snap-points.ts`, `use-prevent-scroll.ts`, `use-position-fixed.ts`, `use-scale-background.ts`, `use-controllable-state.ts`, `use-composed-refs.ts`
  - Constants extraction — `src/constants.ts` defines `VELOCITY_THRESHOLD`, `CLOSE_THRESHOLD`, etc. as named constants
  - Discriminated union types — enforces `fadeFromIndex` only with `snapPoints` at compile time
  - Compound component pattern via `DrawerContext`
- **Key techniques to replicate**:
  - `src/use-snap-points.ts` — Gesture-based snapping with velocity thresholds
  - `src/use-prevent-scroll.ts` — Definitive iOS scroll prevention
  - `src/constants.ts` + `src/types.ts` — Config and types separated from logic
- **When to use as reference**: Gesture-driven components, composing on Radix, controlled/uncontrolled state pattern
- **Replication difficulty**: Hard
- **Stack**: React, TypeScript, Radix UI Dialog, CSS
- **Stars**: ~8,200

---

### [radix-ui/primitives](https://github.com/radix-ui/primitives)
- **What it does**: The foundational headless UI library that shadcn/ui, Vaul, and many others build upon — 30+ unstyled accessible primitives
- **What it does exceptionally well**:
  - One package per primitive — `packages/react/dialog/`, `packages/react/accordion/` etc., each standalone
  - Consistent compound component API — every primitive uses `<Component.Root>`, `<Component.Trigger>`, `<Component.Content>`
  - Accessibility-first — ARIA, keyboard nav, focus management built into primitive layer
  - Shared internal packages — `use-controllable-state`, `compose-refs`, `react-context` extracted into reusable utils
  - `asChild` / `Slot` pattern for polymorphic rendering
- **Key techniques to replicate**:
  - `packages/react/dialog/src/` — How Dialog, Trigger, Content, Overlay compose
  - `packages/react/use-controllable-state/` — Controlled/uncontrolled hook pattern
  - The `asChild` / `Slot` pattern for render delegation
- **When to use as reference**: Designing any component library API, implementing accessibility, building headless components
- **Replication difficulty**: Hard
- **Stack**: React, TypeScript, Turborepo monorepo
- **Stars**: ~18,700

---

### [chakra-ui/zag](https://github.com/chakra-ui/zag)
- **What it does**: Framework-agnostic component logic library modeling every UI component as a finite state machine — by the Chakra UI creator
- **What it does exceptionally well**:
  - State machine-driven architecture — each component in `packages/machines/` has explicit states, transitions, guards
  - Framework-agnostic core — pure TypeScript, React/Solid/Vue/Svelte adapters are thin wrappers
  - 20+ production machines — accordion, carousel, combobox, date-picker, color-picker, dialog, and more
  - `connect()` pattern — returns prop objects to spread onto DOM elements, separating behavior from rendering
- **Key techniques to replicate**:
  - `packages/machines/dialog/` — State machine with states, events, transitions, context, guards
  - The `connect()` pattern returning spreadable prop objects
  - `packages/frameworks/react/` — Thin React adapter over framework-agnostic logic
- **When to use as reference**: Complex interactive components (date pickers, autocompletes), framework-agnostic logic
- **Replication difficulty**: Hard
- **Stack**: TypeScript, XState-inspired FSMs, multi-framework
- **Stars**: ~5,000

---

### [theodorusclarence/ts-nextjs-tailwind-starter](https://github.com/theodorusclarence/ts-nextjs-tailwind-starter) *(Hidden Gem)*
- **What it does**: Batteries-included Next.js starter with opinionated component architecture and conventions
- **What it does exceptionally well**:
  - Component taxonomy — `src/components/buttons/` (Button, IconButton, TextButton), `src/components/links/` (ArrowLink, ButtonLink, IconLink, PrimaryLink, UnstyledLink)
  - UnstyledLink as base — all link variants extend from one base component (composition over inheritance)
  - Environment validation — `src/lib/env.ts` validates env vars at build time
  - Clean utility layer — `src/lib/utils.ts`, `src/lib/helper.ts`, `src/lib/logger.ts`
- **Key techniques to replicate**:
  - `src/components/links/` — Base-to-variant component hierarchy
  - `src/components/buttons/Button.tsx` — Variant-based button with size/color props
  - `src/constant/config.ts` and `src/constant/env.ts` — Centralized configuration
- **When to use as reference**: Starting a new Next.js project — well-organized component hierarchy template
- **Replication difficulty**: Easy
- **Stack**: Next.js, TypeScript, Tailwind
- **Stars**: ~3,400

---

## 5. State Management Patterns

### [lobehub/lobe-chat](https://github.com/lobehub/lobe-chat) `[TOP PICK]`
- **What it does**: Open-source AI chat framework with multi-agent collaboration, multi-LLM support, plugins, knowledge bases
- **What it does exceptionally well**:
  - Zustand slice pattern at scale — 30+ state variables, 20+ actions across modular slices. Each store (`src/store/chat/`, `src/store/session/`) has `slices/` with `action.ts`, `initialState.ts`, `selectors.ts`, `reducers.ts`
  - Selector composition — selectors co-located with slices, composed for derived state, preventing unnecessary re-renders
  - Fractal architecture — store mirrors feature structure
  - Documented state management — dedicated wiki explaining architectural decisions
  - Action/reducer separation within Zustand — Redux-like predictability without boilerplate
- **Key techniques to replicate**:
  - `src/store/chat/slices/message/action.ts` — Slice-level action definitions
  - `src/store/session/slices/` — Modular session state with sub-slices
  - `src/store/chat/slices/message/` — Full slice folder structure
  - Wiki: `State-Management-Intro` and `Folder-Structure`
- **When to use as reference**: Medium-to-large React app with Zustand and 10+ stores with complex interdependencies
- **Replication difficulty**: Hard
- **Stack**: Next.js, TypeScript, Zustand, Ant Design, tRPC
- **Stars**: ~74,400

---

### [alan2207/bulletproof-react](https://github.com/alan2207/bulletproof-react)
- **What it does**: Opinionated architecture guide and reference implementation for production React apps — a replicable blueprint
- **What it does exceptionally well**:
  - Feature-based architecture — `src/features/` groups all domain logic by feature, not technical layer
  - State management philosophy — `docs/state-management.md` categorizes state into UI, Server Cache, Form, and URL State with different tools for each
  - Colocation principle — state localized near consuming components, global only when truly necessary
  - Project standards documentation — `docs/project-structure.md` maps every folder with rationale
  - Layered testing strategy — unit, integration, E2E organized within features
- **Key techniques to replicate**:
  - `src/features/{feature}/api/` — API layer per feature
  - `src/features/{feature}/components/` — Domain-specific components
  - `src/stores/` — Global application state
  - `docs/state-management.md` — State categorization framework
  - `docs/project-structure.md` — Full folder map with rationale
- **When to use as reference**: Starting any new React project — read this before writing code
- **Replication difficulty**: Medium
- **Stack**: React, TypeScript, Zustand, React Query, Tailwind
- **Stars**: ~34,700

---

### [d3george/slash-admin](https://github.com/d3george/slash-admin) *(Hidden Gem)*
- **What it does**: Modern React admin dashboard with RBAC, i18n, and theming
- **What it does exceptionally well**:
  - Zustand + React Query integration — clean separation where Zustand handles UI/client state, React Query handles server cache
  - Role-based access control in state — permissions managed through Zustand, route guards consume declaratively
  - MSW mocking layer — entire app runnable without a backend via Mock Service Worker + Faker.js
  - Responsive + i18n wired through Zustand without overcomplication
- **Key techniques to replicate**:
  - Zustand stores for auth/permission/theme state
  - React Query for all data fetching (server cache separation)
  - MSW service worker mocks for API simulation
- **When to use as reference**: Admin panel with clean Zustand + React Query split and role-based access
- **Replication difficulty**: Medium
- **Stack**: React 19, Vite, TypeScript, Zustand, React Query, shadcn/ui, MSW
- **Stars**: ~2,965

---

### [pmndrs/zustand](https://github.com/pmndrs/zustand)
- **What it does**: The Zustand library itself — its docs and examples are a masterclass in state management patterns
- **What it does exceptionally well**:
  - Middleware composition — `docs/` demonstrates chaining `devtools`, `persist`, `immer`, `subscribeWithSelector`
  - Slice pattern documentation — `docs/guides/slices-pattern.md` is the canonical reference
  - TypeScript patterns — `docs/guides/typescript.md` for typed stores, slices, middleware chains
  - Testing patterns — `docs/guides/testing.md` for mocking and resetting stores
- **Key techniques to replicate**:
  - `docs/guides/slices-pattern.md` — Composing slices into one store
  - `docs/guides/typescript.md` — Type-safe store creation
  - `docs/integrations/persisting-store-data.md` — Persistence middleware
- **When to use as reference**: Implementing any Zustand store — the canonical way to do persistence, slices, middleware, testing
- **Replication difficulty**: Easy
- **Stack**: React, TypeScript
- **Stars**: ~57,500

---

## 6. Full-Stack Project Structure

### [dubinc/dub](https://github.com/dubinc/dub) `[TOP PICK]`
- **What it does**: Link attribution platform by Steven Tey — production SaaS with Turborepo monorepo
- **What it does exceptionally well**:
  - Turborepo monorepo — `apps/web` + `packages/` (`ui`, `utils`, `prisma`, `email`, `tailwind-config`, `tinybird`, `cli`, `embeds`, `stripe-app`)
  - Shared UI component library — `packages/ui` as `@dub/ui` consumed by main app
  - Infrastructure as packages — DB schema, analytics, email templates all isolated and testable
  - Multi-tenancy via Next.js middleware
  - Edge-first architecture — Redis caching for hot reads, Clickhouse for analytics
- **Key techniques to replicate**:
  - Root `turbo.json` — Pipeline configuration across packages
  - `apps/web/` — Next.js App Router application
  - `packages/ui/` — Shared component library pattern
  - `packages/prisma/` — Database schema as a package
- **When to use as reference**: SaaS product with monorepo, shared packages, multi-tenancy
- **Replication difficulty**: Hard
- **Stack**: Next.js, TypeScript, Turborepo, Prisma, Tinybird, Upstash, Tailwind
- **Stars**: ~23,250

---

### [calcom/cal.com](https://github.com/calcom/cal.com)
- **What it does**: Open-source scheduling infrastructure with enterprise-grade monorepo
- **What it does exceptionally well**:
  - Enterprise monorepo — `apps/` (web, website, API) + `packages/` (shared libraries)
  - tRPC end-to-end type safety — Prisma → tRPC → frontend with zero runtime type bugs
  - Published + internal packages — some packages (embed, SDK) go to npm, others stay internal
  - Contribution-ready architecture — extensive handbook explaining every decision
  - Feature flags + i18n at scale
- **Key techniques to replicate**:
  - `apps/web/` — Main application
  - `apps/website/` — Marketing site in same monorepo
  - `packages/` — Shared packages (embeds, prisma, trpc, ui, lib)
  - `turbo.json` — Build pipeline configuration
  - tRPC router definitions for end-to-end type safety
- **When to use as reference**: Large-scale SaaS with a team, tRPC type safety, monorepo with published SDKs
- **Replication difficulty**: Hard
- **Stack**: Next.js, TypeScript, Turborepo, Prisma, tRPC, Tailwind
- **Stars**: ~40,735

---

### [epicweb-dev/epic-stack](https://github.com/epicweb-dev/epic-stack)
- **What it does**: Full-stack Remix starter by Kent C. Dodds — auth, testing, CI/CD, monitoring, email pre-configured
- **What it does exceptionally well**:
  - Testing at every level — Vitest unit, Testing Library component, Playwright E2E, auto-cleaning test DB
  - Single CI pipeline — one GitHub Actions workflow for lint, type check, unit tests, E2E, deploy
  - Runtime validation with Zod — all form inputs and API boundaries use Zod schemas
  - Production observability — Sentry, structured logging, health check endpoints from day one
  - Comprehensive docs — `docs/features.md` catalogs every feature with rationale
- **Key techniques to replicate**:
  - `tests/` — E2E test directory with Playwright config
  - `.github/workflows/` — Single CI workflow covering everything
  - `app/utils/` — Auth, DB, validation helpers
  - `docs/features.md` — Feature inventory with decisions documented
- **When to use as reference**: Setting up testing, CI/CD, monitoring in any full-stack JS/TS app (patterns transfer to Next.js)
- **Replication difficulty**: Medium
- **Stack**: Remix, TypeScript, Prisma, Tailwind, Playwright, Vitest, Zod, Sentry
- **Stars**: ~5,534

---

### [theodorusclarence/ts-nextjs-tailwind-starter](https://github.com/theodorusclarence/ts-nextjs-tailwind-starter) *(Hidden Gem)*
- **What it does**: Batteries-included starter focused on DX automation
- **What it does exceptionally well**:
  - Three Husky hooks — `pre-commit` (ESLint + Prettier), `commit-msg` (commitlint), `post-merge` (auto-install)
  - Absolute imports with `@/` prefix pre-configured
  - GitHub Actions on PR — automated lint checks
  - Conventional commit enforcement via commitlint
  - Opinionated ESLint with auto-sorted imports
- **Key techniques to replicate**:
  - `.husky/pre-commit` — ESLint + Prettier on staged files
  - `.husky/commit-msg` — Conventional commit enforcement
  - `.eslintrc.js` — Import sorting and consistent patterns
  - `tsconfig.json` — Path alias configuration
- **When to use as reference**: Setting up any new project with complete DX toolchain
- **Replication difficulty**: Easy
- **Stack**: Next.js, TypeScript, Tailwind, Husky, ESLint, Prettier
- **Stars**: ~3,411

---

## 7. Developer Experience (DX)

### [backstage/backstage](https://github.com/backstage/backstage) `[TOP PICK for plugin architecture]`
- **What it does**: Spotify's framework for building internal developer portals — service catalogs, docs, CI/CD, K8s dashboards
- **What it does exceptionally well**:
  - Plugin architecture — everything is a plugin with standardized API surface
  - Software catalog — `catalog-info.yaml` defines every service, library, resource
  - TechDocs — documentation-as-code living alongside source, rendered in portal
  - Scaffolder — codified project creation templates enforcing standards
  - Unified CI/CD view across different providers
- **Key techniques to replicate**:
  - `plugins/` — Plugin architecture with standardized API
  - `packages/catalog-model/` — Service catalog data model
  - `packages/techdocs-common/` — Documentation-as-code infrastructure
  - `packages/create-app/` — App scaffolding templates
  - `.changeset/` — Changeset-based versioning for monorepo
- **When to use as reference**: Internal developer tooling, plugin architectures, catalog models
- **Replication difficulty**: Hard
- **Stack**: React, TypeScript, Node.js, Lerna monorepo
- **Stars**: ~32,950

---

### [epicweb-dev/epic-stack](https://github.com/epicweb-dev/epic-stack) *(Also in Full-Stack)*
- **DX-specific strengths**:
  - All-in-one CI — single GitHub Actions file for the full quality pipeline
  - Playwright auth fixtures — E2E tests authenticate without login flow
  - MSW for API mocking — deterministic, fast tests
  - Sentry configured from start, not bolted on
- **When to use as reference for DX**: Template for testing + CI/CD + monitoring working together

---

### [calcom/cal.com](https://github.com/calcom/cal.com) *(Also in Full-Stack)*
- **DX-specific strengths**:
  - Turborepo caching — rebuild only what changed
  - Contributor documentation — engineering handbook explaining every architectural decision
  - Prisma → tRPC → TypeScript type safety pipeline — zero runtime API type bugs
  - Zero-publish-cycle monorepo packages

---

### [udecode/zustand-x](https://github.com/udecode/zustand-x) *(Hidden Gem)*
- **What it does**: Zustand store factory reducing boilerplate — auto-generates typed getters, setters, and hooks
- **What it does exceptionally well**:
  - Store factory pattern — `createStore()` auto-generates `store.get('name')`, `store.set('name', value)`, `store.use('name')`
  - Zero boilerplate selectors — auto-generated from state shape
  - Composable middleware at factory level
  - Full type inference from initial state — no manual annotations
- **Key techniques to replicate**:
  - The store factory pattern — small enough to copy into your own `lib/store.ts`
- **When to use as reference**: 3+ Zustand stores with repetitive boilerplate
- **Replication difficulty**: Easy
- **Stack**: TypeScript, Zustand, React
- **Stars**: ~458

---

## 8. Data Visualization

### [plouc/nivo](https://github.com/plouc/nivo) `[TOP PICK for React charts]`
- **What it does**: Comprehensive React data viz library — 27+ chart types built on D3 with SVG, Canvas, and HTML rendering
- **What it does exceptionally well**:
  - Monorepo per chart type — each chart is its own package under `/packages` (`@nivo/bar`, `@nivo/line`, `@nivo/heatmap`)
  - Triple rendering targets — same API across SVG, Canvas, HTML. Compare `BarCanvas.tsx` vs `Bar.tsx`
  - Declarative theming system — deeply nested theme object controls every visual element via `/packages/core/src/theming/`
  - React-spring animation integration — smooth enter/exit/update transitions
  - Interactive documentation — `/website` is itself a reference Gatsby site with live chart editors
- **Key techniques to replicate**:
  - D3 scale/layout computation separated from React rendering
  - Theme object deep-merge pattern for consistent styling
  - Monorepo package isolation (pnpm workspaces + Lerna)
- **When to use as reference**: Custom charting libraries, multiple rendering backends, theming for visual components
- **Replication difficulty**: Medium
- **Stack**: TypeScript, React, D3.js, React-spring
- **Stars**: ~14,000

---

### [satnaing/shadcn-admin](https://github.com/satnaing/shadcn-admin)
- **What it does**: Production-ready admin dashboard with 10+ pages, 25+ components, charts, global search, dark/light mode
- **What it does exceptionally well**:
  - Component composition from shadcn primitives — study `/src/components/`
  - Feature-based folder structure — routes and components co-located per feature
  - Collapsible sidebar with nested groups — reusable navigation pattern
  - Cmd+K command palette — global search across routes and actions
  - RTL-aware — 25+ components modified for bidirectional text
- **Key techniques to replicate**:
  - Shadcn component customization workflow (copy-paste + extend)
  - TanStack Router file-based routing with nested layouts
  - Responsive sidebar with mobile drawer fallback
- **When to use as reference**: Any React admin dashboard with tables, forms, charts
- **Replication difficulty**: Easy
- **Stack**: TypeScript, React, Vite, shadcn/ui, TanStack Router
- **Stars**: ~11,500

---

### [tradingview/lightweight-charts](https://github.com/tradingview/lightweight-charts)
- **What it does**: Smallest and fastest financial HTML5 charting — candlestick, line, area, bar, histogram with real-time streaming
- **What it does exceptionally well**:
  - Canvas-based rendering pipeline — pure Canvas, no SVG/DOM overhead, handles thousands of data points
  - Plugin system — `plugin-examples/` for drawing tools, overlays, indicators without modifying core
  - Financial indicator patterns — `indicator-examples/` for moving averages, bands
  - Memory-efficient — incremental updates, O(1) append to time-series data
  - Multiple build variants — standalone, ESM, CJS via Rollup
- **Key techniques to replicate**:
  - Canvas-based chart rendering with pixel-perfect financial graphics
  - Time-series data model with O(1) append
  - Plugin architecture for extensible visualization layers
- **When to use as reference**: Financial/trading UIs, real-time charts, Canvas rendering engines
- **Replication difficulty**: Hard
- **Stack**: TypeScript, HTML5 Canvas, Rollup
- **Stars**: ~14,200

---

### [evidence-dev/evidence](https://github.com/evidence-dev/evidence) *(Hidden Gem)*
- **What it does**: Open-source BI platform — interactive dashboards from SQL queries in Markdown files, DuckDB for local processing
- **What it does exceptionally well**:
  - SQL-in-Markdown paradigm — write SQL in `.md` files, reference results in chart components
  - Monorepo separation — query engine, visualization components, deployment tooling in `/packages/`
  - Templated page generation — single template generates hundreds of pages (one per customer)
  - DuckDB integration — local analytical queries without a server
- **Key techniques to replicate**:
  - Markdown-as-application-layer pattern (SQL + visualization)
  - Svelte reactive component binding to query results
  - DuckDB as embedded analytics engine
- **When to use as reference**: Reporting tools, BI-as-code, data-driven static sites from SQL
- **Replication difficulty**: Medium
- **Stack**: JavaScript, Svelte, DuckDB, Tailwind
- **Stars**: ~6,100

---

## 9. Mobile-First / Responsive Design

### [adrianhajdin/social_media_app](https://github.com/adrianhajdin/social_media_app) *(Hidden Gem)* `[TOP PICK for mobile-web]`
- **What it does**: Modern social media app (Snapgram) with native mobile feel — infinite scroll, posts, profiles, responsive layouts
- **What it does exceptionally well**:
  - Native mobile feel on web — bottom nav on mobile transforms to sidebar on desktop (like Instagram)
  - Infinite scroll — React Query `useInfiniteQuery` with intersection observer
  - Responsive grids — 1-column mobile to 2-3 columns desktop with aspect ratio handling
  - Touch-friendly — all elements sized for 44px touch targets with appropriate hover/active states
- **Key techniques to replicate**:
  - `src/components/shared/` — Responsive components (BottomBar, LeftSidebar, Topbar)
  - `src/_root/pages/` — Responsive grid patterns
  - React Query infinite scroll with intersection observer
- **When to use as reference**: Social or content-heavy apps needing native feel on mobile + desktop
- **Replication difficulty**: Medium
- **Stack**: React, TypeScript, Appwrite, Tailwind, React Query
- **Stars**: ~1,473

---

### [nextjs/saas-starter](https://github.com/nextjs/saas-starter)
- **What it does**: Official Next.js SaaS starter by Lee Robinson — auth, Stripe, team management, responsive dashboard
- **What it does exceptionally well**:
  - Responsive dashboard shell — sidebar collapses gracefully, Tailwind breakpoints only (no JS-based responsive)
  - Mobile-optimized forms — proper sizing for mobile keyboards, shadcn/ui form components
  - Deliberately lean — ~20 files for core app, easy to trace responsive patterns
  - Responsive animated terminal on landing page
- **Key techniques to replicate**:
  - `app/(dashboard)/layout.tsx` — Responsive dashboard layout
  - `app/(login)/` — Mobile-optimized auth pages
  - `lib/` — Clean server actions, auth, database separation
- **When to use as reference**: Starting any SaaS project — cleanest possible responsive starting point
- **Replication difficulty**: Easy
- **Stack**: Next.js, TypeScript, Tailwind, shadcn/ui, Drizzle, Stripe
- **Stars**: ~15,546

---

### [Kiranism/next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter)
- **What it does**: Admin dashboard starter with auth, charts, tables, forms, and feature-based folder structure
- **What it does exceptionally well**:
  - Responsive sidebar — collapses to icons on small screens, smooth transitions, accessible
  - Responsive data tables — horizontal scroll, column hiding on small screens, card-view alternatives
  - Feature-based folders — `features/dashboard`, `features/users` etc.
  - Chart responsiveness — resize and reflow with proper label/legend handling
- **Key techniques to replicate**:
  - Feature-based folder structure under `features/`
  - Responsive sidebar collapse/expand
  - Data table responsive patterns (column hiding, scroll)
- **When to use as reference**: Admin panels usable on tablets and mobile alongside desktop
- **Replication difficulty**: Easy
- **Stack**: Next.js 16, TypeScript, Tailwind, shadcn/ui
- **Stars**: ~6,168

---

### [emilkowalski/vaul](https://github.com/emilkowalski/vaul) *(Also in Component Architecture)*
- **What it does**: Drawer/bottom sheet — the de facto standard for mobile-friendly drawer navigation on web
- **Mobile-specific strengths**:
  - iOS-native drag-to-dismiss gesture with velocity-based snap points and spring animation
  - CSS-only animations (~3KB gzipped) — no Framer Motion overhead
  - Multiple snap points for partial drawer states (peek, half, full)
  - SSR-safe rendering patterns
- **Key techniques to replicate**:
  - `src/index.tsx` — Gesture-based UI in ~600 lines of vanilla React
  - CSS animation approach without animation libraries
  - Snap point calculation from touch velocity and position
- **When to use as reference**: Any mobile overlay, bottom sheet, or drawer pattern
- **Replication difficulty**: Medium
- **Stack**: React, TypeScript, CSS
- **Stars**: ~8,236

---

## 10. Open Source UI Libraries

### [shadcn-ui/ui](https://github.com/shadcn-ui/ui) *(Also in Color Systems)* `[TOP PICK]`
- **What it does**: The most influential UI component distribution system — copy components into your project and own the code
- **Library-architecture-specific strengths**:
  - Registry architecture — `packages/shadcn/src/registry/` with `schema.ts`, `resolver.ts`, `fetcher.ts`, `parser.ts`, `builder.ts`, `validator.ts`
  - CLI commands — `packages/shadcn/src/commands/` with `add.ts`, `init.ts`, `diff.ts`, `build.ts`, `migrate.ts`
  - Multi-framework templates — `packages/shadcn/src/templates/` for Next.js, Vite, Astro, Laravel, React Router
  - Style transformation pipeline — `packages/shadcn/src/styles/` and `src/utils/transformers/`
- **When to use as reference**: Building any component distribution system or CLI, structuring a component library
- **Stars**: ~110,900

---

### [mantinedev/mantine](https://github.com/mantinedev/mantine)
- **What it does**: 100+ components, 50+ hooks, form handling, notifications, rich text, dates, charts — one of the most complete React UI libraries
- **What it does exceptionally well**:
  - Hook library — 50+ hooks (`use-debounce`, `use-intersection`, `use-local-storage`, `use-media-query`, `use-clipboard`, `use-idle`, `use-hotkeys`)
  - CSS Modules over CSS-in-JS — zero-runtime styling with full SSR compatibility
  - CSS variable theming — color schemes, custom colors, radius, spacing, component-level overrides without runtime overhead
  - Clean monorepo — separate packages for core, hooks, form, dates, notifications, charts
  - 100+ production components handling edge cases, RTL, accessibility
- **Key techniques to replicate**:
  - CSS Modules + CSS variables theming approach
  - Hooks package structure (each hook in its own file)
  - Polymorphic components and style props
  - Form library design (`@mantine/form`)
- **When to use as reference**: Building a comprehensive design system, structuring a large component monorepo, CSS Modules evaluation
- **Replication difficulty**: Hard
- **Stack**: React, TypeScript, CSS Modules
- **Stars**: ~30,800

---

### [SyntaxUI/syntaxui](https://github.com/SyntaxUI/syntaxui) *(Hidden Gem)*
- **What it does**: Free collection of pre-built Tailwind components and animations with live previews and copy-paste code
- **What it does exceptionally well**:
  - Breadth of animation examples — text, hover, loading, background, scroll animations all in one place
  - Zero-dependency — most components use only Tailwind + optional Framer Motion
  - Category-based organization for quick lookup
- **Key techniques to replicate**:
  - CSS-only animations via Tailwind `@keyframes` and `animate-` utilities
  - Framer Motion patterns for text reveal, stagger, hover
- **When to use as reference**: Quick copy-paste animation components, learning visual effects with Tailwind
- **Replication difficulty**: Easy
- **Stack**: Next.js, React, Tailwind, Framer Motion
- **Stars**: ~975

---

## 11. Quantitative / ML / Finance

### [microsoft/qlib](https://github.com/microsoft/qlib) `[TOP PICK for ML pipelines]`
- **What it does**: Full-stack AI-driven quant investment platform — data ingestion, feature engineering, model training, backtesting, portfolio optimization, order execution
- **What it does exceptionally well**:
  - Loose-coupled modular architecture — each component usable standalone
  - ML model zoo with benchmarks — `examples/` has LightGBM, XGBoost, Linear, Transformer, GNN configs all benchmarked on same datasets
  - Point-in-Time database — prevents look-ahead bias by tracking data availability timestamps (`qlib/data/`)
  - Meta-learning framework — adaptive model selection based on market regimes
  - RD-Agent — LLM-powered autonomous agents for factor mining
- **Key techniques to replicate**:
  - Config-driven experiment management (YAML configs in `examples/benchmarks/`)
  - Rolling model training with walk-forward validation
  - Alpha factor expression engine (`qlib/contrib/data/handler.py`)
  - Nested decision execution framework
- **When to use as reference**: End-to-end ML pipeline for finance, reproducible model benchmarking, production quant platforms
- **Replication difficulty**: Hard
- **Stack**: Python, PyTorch, LightGBM, scikit-learn, NumPy, Pandas
- **Stars**: ~39,400

---

### [skfolio/skfolio](https://github.com/skfolio/skfolio) *(Hidden Gem)*
- **What it does**: Portfolio optimization library mirroring scikit-learn API — `fit()`, `predict()`, `GridSearchCV`, `Pipeline` for portfolios
- **What it does exceptionally well**:
  - scikit-learn compatible interface — all optimizers implement `BaseEstimator` and `TransformerMixin` (`src/skfolio/optimization/`)
  - Time-series cross-validation — `WalkForwardCV` and `CombinatorialPurgedCV` preventing data leakage (`src/skfolio/model_selection/`)
  - Robust covariance estimation — Ledoit-Wolf, Gerber, Oracle shrinkage, denoising (`src/skfolio/moments/`)
  - Prior model framework — Black-Litterman, Factor Models, Entropy Pooling as composable steps (`src/skfolio/prior/`)
  - 100% test coverage
- **Key techniques to replicate**:
  - Wrapping optimization solvers in sklearn estimator interface
  - `CombinatorialPurgedCV` for backtest-safe model selection
  - Hierarchical Risk Parity and Nested Clusters Optimization
  - Copula-based distribution modeling (`src/skfolio/distribution/`)
- **When to use as reference**: Portfolio optimization, ML cross-validation for financial models, sklearn-compatible library design
- **Replication difficulty**: Medium
- **Stack**: Python, scikit-learn, CVXPY, Plotly, NumPy, Pandas
- **Stars**: ~1,900

---

### [je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading)
- **What it does**: 17 quantitative trading strategies in Python notebooks — technical analysis, statistical arbitrage, derivatives, quantamental research
- **What it does exceptionally well**:
  - Self-contained strategy notebooks — each has data loading, signal generation, backtesting, visualization in one file
  - Publication-ready visualization — position tracking overlays, indicator plots, parameter sensitivity heatmaps, P&L curves
  - Quantamental research — "Oil Money" (petrocurrency causality), "Smart Farmers" (convex optimization), "Wisdom of Crowds" (ensemble forecasting)
  - Progressive complexity — simple MACD to Monte Carlo to graph-theory portfolio optimization
  - Mathematical documentation — each strategy has README with background and references
- **Key techniques to replicate**:
  - Signal generation + position tracking backtesting pattern
  - Matplotlib financial chart styling (candlestick overlays, dual-axis plots)
  - Pair trading cointegration testing workflow
  - Monte Carlo price path simulation
- **When to use as reference**: Learning quant strategies, notebook templates for financial backtesting, trading signal visualization
- **Replication difficulty**: Easy
- **Stack**: Python, Jupyter, Matplotlib, Pandas, NumPy
- **Stars**: ~9,500

---

### [polakowo/vectorbt](https://github.com/polakowo/vectorbt)
- **What it does**: High-performance backtesting engine using N-dimensional arrays — vectorized strategy evaluation across thousands of parameter combos
- **What it does exceptionally well**:
  - Vectorized computation — array operations instead of bar loops, NumPy + Numba JIT for orders-of-magnitude speedup
  - Lego-brick modularity — data, indicators, signals, portfolio all composable independently
  - Plotly dashboard integration — interactive drawdown, trade markers, heatmaps, equity curves in Jupyter
  - Parameter space exploration — thousands of variants in single call with heatmap visualization
  - Numba-accelerated custom indicators — `@njit` decorators for near-C speed in Python
- **Key techniques to replicate**:
  - Vectorized backtesting (array-based vs event-driven)
  - Numba JIT for financial computation
  - Multi-dimensional parameter sweep with heatmap visualization
  - Plotly interactive portfolio analytics
- **When to use as reference**: High-performance backtesting, evaluating many strategy variants, NumPy/Numba + Plotly
- **Replication difficulty**: Medium
- **Stack**: Python, NumPy, Numba, Pandas, Plotly
- **Stars**: ~7,000

---

## Cross-Reference: Techniques by Stack

### Next.js / React / TypeScript

| Technique | Best Repo Reference | Difficulty |
|---|---|---|
| CSS variable theming tokens | shadcn-ui/ui `apps/www/app/globals.css` | Medium |
| Dark/light mode with zero flash | shadcn-ui/taxonomy `styles/globals.css` | Easy |
| Monorepo shared UI package | dubinc/dub `packages/ui/` | Hard |
| Feature-based folder structure | bulletproof-react `src/features/` | Medium |
| Zustand slice pattern at scale | lobehub/lobe-chat `src/store/` | Hard |
| Zustand + React Query split | d3george/slash-admin | Medium |
| tRPC end-to-end type safety | calcom/cal.com `packages/trpc/` | Hard |
| Turborepo monorepo config | dubinc/dub `turbo.json` | Medium |
| Compound component API | radix-ui/primitives `packages/react/` | Hard |
| Headless UI primitives | radix-ui/primitives | Hard |
| Composing on Radix primitives | emilkowalski/vaul `src/index.tsx` | Hard |
| Copy-paste component distribution | shadcn-ui/ui `packages/shadcn/src/registry/` | Medium |
| Multi-step modal patterns | dubinc/dub `apps/web/ui/modals/` | Medium |
| Responsive sidebar collapse | Kiranism/next-shadcn-dashboard-starter | Easy |
| Mobile drawer/bottom sheet | emilkowalski/vaul | Medium |
| Infinite scroll with React Query | adrianhajdin/social_media_app | Medium |
| Husky + commitlint + ESLint automation | theodorusclarence/ts-nextjs-tailwind-starter | Easy |
| CI/CD single workflow | epicweb-dev/epic-stack `.github/workflows/` | Medium |
| E2E testing with Playwright | epicweb-dev/epic-stack `tests/` | Medium |

### Animation

| Technique | Best Repo Reference | Difficulty |
|---|---|---|
| Framer Motion preset + override pattern | ibelick/motion-primitives `components/core/` | Medium |
| Per-character/word text animation | motion-primitives `components/core/text-effect.tsx` | Medium |
| GSAP scroll-triggered animations | adrianhajdin/iphone `src/utils/animations.js` | Hard |
| GSAP + Three.js integration | adrianhajdin/iphone `src/components/Model.jsx` | Hard |
| Declarative scroll animations | basementstudio/scrollytelling | Medium |
| CSS-only enter/exit animations | emilkowalski/sonner `src/styles.css` | Medium |
| Pure CSS marquee | magicuidesign/magicui `registry/magicui/marquee.tsx` | Easy |
| Shimmer/glow button effects | magicuidesign/magicui `registry/magicui/shimmer-button.tsx` | Easy |
| Observer pattern for imperative APIs | emilkowalski/sonner `src/state.ts` | Medium |

### Python / Data Science / Finance

| Technique | Best Repo Reference | Difficulty |
|---|---|---|
| Config-driven ML experiments | microsoft/qlib `examples/benchmarks/` | Hard |
| Walk-forward model validation | microsoft/qlib, skfolio | Hard |
| sklearn-compatible optimization | skfolio/skfolio `src/skfolio/optimization/` | Medium |
| Time-series cross-validation | skfolio `src/skfolio/model_selection/` | Medium |
| Vectorized backtesting | polakowo/vectorbt | Medium |
| Numba JIT for financial computation | polakowo/vectorbt | Medium |
| Signal generation + backtesting notebook | je-suis-tm/quant-trading | Easy |
| Matplotlib financial chart styling | je-suis-tm/quant-trading | Easy |
| Plotly interactive analytics dashboard | polakowo/vectorbt | Medium |
| Portfolio optimization pipeline | skfolio/skfolio | Medium |

### Data Visualization

| Technique | Best Repo Reference | Difficulty |
|---|---|---|
| D3 + React chart library architecture | plouc/nivo `packages/` | Medium |
| Canvas-based financial charts | tradingview/lightweight-charts | Hard |
| Admin dashboard with charts | satnaing/shadcn-admin | Easy |
| SQL-driven BI dashboards | evidence-dev/evidence | Medium |
| Chart theming system | plouc/nivo `packages/core/src/theming/` | Medium |

### Color Systems

| Technique | Best Repo Reference | Difficulty |
|---|---|---|
| 12-step semantic color scale | radix-ui/colors | Easy (use) / Hard (design) |
| OKLCH color space tokens | shadcn-ui/ui `apps/www/app/globals.css` | Medium |
| Tailwind plugin for semantic colors | heroui-inc/heroui | Medium |
| White-label enterprise theming | calcom/cal.com `packages/ui/` | Hard |
| P3 wide-gamut color support | radix-ui/colors | Medium |

---

## Key Patterns Worth Extracting Across All Repos

These patterns appear repeatedly in the best codebases:

1. **Preset + Override** (Motion Primitives, Magic UI) — Ship animation defaults via named presets, allow full `variants`/`transition` override
2. **Observer/Pub-Sub for imperative APIs** (Sonner) — Use class-based Observer outside React for `toast()`-style calls
3. **Compound Components + Context** (Vaul, Radix) — `<Root>` provides context, sub-components consume it
4. **Controlled/Uncontrolled State Hook** (Vaul, Radix) — `useControllableState` in every well-architected component library
5. **Single-file, copy-paste components** (shadcn, Magic UI, Motion Primitives) — Components as source code, not packages
6. **Constants extraction** (Vaul) — Physics values, thresholds, magic numbers in dedicated constants file
7. **State machines for complex interactions** (Zag) — Explicit states, transitions, guards eliminate impossible states
8. **Feature-based folder structure** (Bulletproof React, slash-admin) — Group by domain, not technical layer
9. **Infrastructure as packages** (Dub, Cal.com) — DB schema, analytics, email as isolated monorepo packages
10. **CSS variable theming tokens** (shadcn/ui, Radix Colors) — Semantic tokens that swap for theme changes

---

## How to Use These Repos to Prompt AI

### Pattern 1: Reference a specific technique
```
Build a card component with the same hover animation quality as Motion Primitives.
Use the preset + override pattern from components/core/animated-group.tsx.
```

### Pattern 2: Reference a category
```
Build me a SaaS dashboard. Reference the Full-Stack Structure repos:
- Use Dub's monorepo package separation (packages/ui/, packages/prisma/)
- Use the Zustand slice pattern from Lobe Chat (src/store/)
- Use shadcn/ui's CSS variable theming (apps/www/app/globals.css)
```

### Pattern 3: Reference for a domain
```
Build a quantitative finance dashboard with:
- TradingView Lightweight Charts for the candlestick chart (Canvas-based)
- The shadcn-admin layout for the dashboard shell
- skfolio's sklearn API pattern for the portfolio optimizer backend
- vectorbt's Plotly pattern for interactive analytics
```

### Pattern 4: Match a visual standard
```
This landing page should match the visual quality of dubinc/dub and tailark/blocks.
Use Magic UI's marquee and shimmer-button for the hero section.
Use the CSS variable theming pattern from shadcn/ui.
```

### Pattern 5: Architecture reference
```
Set up this project with the same architecture as bulletproof-react:
- Feature-based folders (src/features/)
- State split: Zustand for UI, React Query for server cache
- Follow the testing strategy from epic-stack
```

### Pattern 6: Finance / ML reference
```
Build an ML backtesting pipeline following microsoft/qlib patterns:
- Config-driven experiments (YAML in examples/benchmarks/)
- Walk-forward validation
- Include LightGBM, XGBoost, and ensemble models
- Visualize results using vectorbt's Plotly heatmap pattern
```

---

## Contribution Notes

### Adding new repos to this list

1. **Verify quality gate**:
   - [ ] README is well-written and project is documented
   - [ ] Code is readable and not minified/obfuscated
   - [ ] There are actual replicable patterns (not just a demo)
   - [ ] Visual output is genuinely impressive OR architecture is genuinely clean
   - [ ] Would make a developer say "I want to build like this"

2. **Document with specificity**: Point to exact files, not just the repo. "Study `src/utils/animations.js`" not "study the code."

3. **Include a hidden gem**: Each category should have at least one repo under 5k stars that punches above its weight.

4. **Keep it current**: Remove repos that haven't been updated in 2+ years. Check star counts annually.

5. **Test replicability**: Before adding, try actually using a technique from the repo. If it's not replicable, don't include it.

---

## Master Repository Index

| # | Repo | Stars | Categories | Stack |
|---|---|---|---|---|
| 1 | [shadcn-ui/ui](https://github.com/shadcn-ui/ui) | 110.9k | Color Systems, UI Libraries | React, Tailwind, Radix |
| 2 | [lobehub/lobe-chat](https://github.com/lobehub/lobe-chat) | 74.4k | State Management | Next.js, Zustand |
| 3 | [pmndrs/zustand](https://github.com/pmndrs/zustand) | 57.5k | State Management | React, TypeScript |
| 4 | [calcom/cal.com](https://github.com/calcom/cal.com) | 40.7k | Full-Stack, Color Systems, DX | Next.js, tRPC, Turborepo |
| 5 | [microsoft/qlib](https://github.com/microsoft/qlib) | 39.4k | Quant/ML/Finance | Python, PyTorch, LightGBM |
| 6 | [alan2207/bulletproof-react](https://github.com/alan2207/bulletproof-react) | 34.7k | State Management | React, TypeScript |
| 7 | [backstage/backstage](https://github.com/backstage/backstage) | 33.0k | Developer Experience | React, TypeScript, Node.js |
| 8 | [mantinedev/mantine](https://github.com/mantinedev/mantine) | 30.8k | UI Libraries | React, CSS Modules |
| 9 | [heroui-inc/heroui](https://github.com/heroui-inc/heroui) | 28.7k | Color Systems | React, Tailwind, React Aria |
| 10 | [dubinc/dub](https://github.com/dubinc/dub) | 23.3k | Visual Design, Full-Stack | Next.js, Turborepo |
| 11 | [magicuidesign/magicui](https://github.com/magicuidesign/magicui) | 20.5k | Visual Design, Animation | React, Framer Motion |
| 12 | [shadcn-ui/taxonomy](https://github.com/shadcn-ui/taxonomy) | 19.2k | Visual Design | Next.js 13, Tailwind |
| 13 | [radix-ui/primitives](https://github.com/radix-ui/primitives) | 18.7k | Component Architecture | React, TypeScript |
| 14 | [nextjs/saas-starter](https://github.com/nextjs/saas-starter) | 15.5k | Responsive Design | Next.js, Tailwind, Drizzle |
| 15 | [tradingview/lightweight-charts](https://github.com/tradingview/lightweight-charts) | 14.2k | Data Viz, Finance | TypeScript, Canvas |
| 16 | [plouc/nivo](https://github.com/plouc/nivo) | 14.0k | Data Visualization | React, D3, TypeScript |
| 17 | [emilkowalski/sonner](https://github.com/emilkowalski/sonner) | 12.1k | Animation | React, CSS |
| 18 | [satnaing/shadcn-admin](https://github.com/satnaing/shadcn-admin) | 11.5k | Data Visualization | React, Vite, shadcn/ui |
| 19 | [je-suis-tm/quant-trading](https://github.com/je-suis-tm/quant-trading) | 9.5k | Quant/Finance | Python, Jupyter |
| 20 | [emilkowalski/vaul](https://github.com/emilkowalski/vaul) | 8.2k | Component Architecture, Responsive | React, TypeScript |
| 21 | [polakowo/vectorbt](https://github.com/polakowo/vectorbt) | 7.0k | Quant/Finance | Python, NumPy, Plotly |
| 22 | [Kiranism/next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter) | 6.2k | Responsive Design | Next.js, shadcn/ui |
| 23 | [evidence-dev/evidence](https://github.com/evidence-dev/evidence) | 6.1k | Data Visualization | Svelte, DuckDB |
| 24 | [epicweb-dev/epic-stack](https://github.com/epicweb-dev/epic-stack) | 5.5k | Full-Stack, DX | Remix, Playwright, Vitest |
| 25 | [ibelick/motion-primitives](https://github.com/ibelick/motion-primitives) | 5.5k | Animation | Framer Motion, Next.js |
| 26 | [chakra-ui/zag](https://github.com/chakra-ui/zag) | 5.0k | Component Architecture | TypeScript, FSM |
| 27 | [theodorusclarence/ts-nextjs-tailwind-starter](https://github.com/theodorusclarence/ts-nextjs-tailwind-starter) | 3.4k | Full-Stack, Component Arch | Next.js, Tailwind |
| 28 | [d3george/slash-admin](https://github.com/d3george/slash-admin) | 3.0k | State Management | React, Zustand, React Query |
| 29 | [tailark/blocks](https://github.com/tailark/blocks) | 2.2k | Visual Design | Next.js, shadcn/ui |
| 30 | [skfolio/skfolio](https://github.com/skfolio/skfolio) | 1.9k | Quant/ML/Finance | Python, sklearn, CVXPY |
| 31 | [radix-ui/colors](https://github.com/radix-ui/colors) | 1.6k | Color Systems | CSS |
| 32 | [adrianhajdin/iphone](https://github.com/adrianhajdin/iphone) | 1.6k | Animation | React, GSAP, Three.js |
| 33 | [basementstudio/scrollytelling](https://github.com/basementstudio/scrollytelling) | 1.5k | Animation | React, GSAP |
| 34 | [adrianhajdin/social_media_app](https://github.com/adrianhajdin/social_media_app) | 1.5k | Responsive Design | React, Appwrite, Tailwind |
| 35 | [SyntaxUI/syntaxui](https://github.com/SyntaxUI/syntaxui) | 975 | UI Libraries | Next.js, Tailwind |
| 36 | [udecode/zustand-x](https://github.com/udecode/zustand-x) | 458 | DX | TypeScript, Zustand |

---

*Last updated: March 2026. Verify star counts and maintenance status before relying on any repo.*
