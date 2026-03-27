# Component Architecture

> Reference this file when building: component libraries, design systems, reusable UI primitives, compound components.

---

## Top Pick: Start Here

**[radix-ui/primitives](https://github.com/radix-ui/primitives)** (18.7k stars) — The headless component library everything else builds on. Study this for API design.

For gesture/physics-based components: **[emilkowalski/vaul](https://github.com/emilkowalski/vaul)** (8.2k stars) — Masterclass in building on top of Radix.

---

## Repos

### [radix-ui/primitives](https://github.com/radix-ui/primitives)
**Stars**: ~18,700 | **Stack**: React, TypeScript, Turborepo monorepo

**Go to these files:**
- `packages/react/dialog/src/` — How Dialog, Trigger, Content, Overlay, Close compose together
- `packages/react/use-controllable-state/` — The controlled/uncontrolled hook (used in every good component lib)
- `packages/react/slot/` — The `asChild` / `Slot` pattern for polymorphic rendering
- `packages/react/accordion/src/` — Simpler compound component to study first

**What to replicate:**
- **One package per primitive** — each component standalone with its own `package.json`
- **Consistent compound API** — every primitive: `<X.Root>`, `<X.Trigger>`, `<X.Content>`
- **Accessibility-first** — ARIA, keyboard nav, focus management in the primitive layer
- **`asChild` pattern** — any primitive renders as the child element via `Slot`

**Inline pattern — Compound component with context:**
```tsx
import { createContext, useContext } from "react";

// 1. Create context
const AccordionContext = createContext<{ openItem: string | null; toggle: (id: string) => void } | null>(null);

function useAccordion() {
  const ctx = useContext(AccordionContext);
  if (!ctx) throw new Error("useAccordion must be used within Accordion.Root");
  return ctx;
}

// 2. Root provides state
function Root({ children }: { children: React.ReactNode }) {
  const [openItem, setOpenItem] = useState<string | null>(null);
  const toggle = (id: string) => setOpenItem(prev => prev === id ? null : id);
  return (
    <AccordionContext.Provider value={{ openItem, toggle }}>
      <div role="region">{children}</div>
    </AccordionContext.Provider>
  );
}

// 3. Sub-components consume context
function Item({ value, children }: { value: string; children: React.ReactNode }) {
  const { openItem } = useAccordion();
  return <div data-state={openItem === value ? "open" : "closed"}>{children}</div>;
}

function Trigger({ value, children }: { value: string; children: React.ReactNode }) {
  const { toggle } = useAccordion();
  return (
    <button onClick={() => toggle(value)} aria-expanded={openItem === value}>
      {children}
    </button>
  );
}

// 4. Export as namespace
export const Accordion = { Root, Item, Trigger, Content };

// Usage: <Accordion.Root><Accordion.Item value="1">...</Accordion.Item></Accordion.Root>
```

---

### [emilkowalski/vaul](https://github.com/emilkowalski/vaul)
**Stars**: ~8,200 | **Stack**: React, TypeScript, Radix UI Dialog, CSS

**Go to these files:**
- `src/index.tsx` — Entire drawer in one file (~600 lines), extends `@radix-ui/react-dialog`
- `src/use-snap-points.ts` — Snap point math with velocity thresholds
- `src/use-prevent-scroll.ts` — Definitive iOS scroll prevention
- `src/use-scale-background.ts` — Background scale effect
- `src/use-controllable-state.ts` — Controlled/uncontrolled pattern
- `src/constants.ts` — `VELOCITY_THRESHOLD`, `CLOSE_THRESHOLD`, `BORDER_RADIUS` etc.

**What to replicate:**
- **Composing on Radix** — imports `@radix-ui/react-dialog` and adds drawer behavior on top
- **Single-responsibility hooks** — each concern gets its own hook file
- **Constants extraction** — physics values, thresholds in a dedicated file (not magic numbers inline)
- **Discriminated unions** — `WithFadeFromProps | WithoutFadeFromProps` catches API misuse at compile time
- **CSS-only animations** — ~3KB gzipped, no Framer Motion needed for smooth enter/exit

---

### [chakra-ui/zag](https://github.com/chakra-ui/zag)
**Stars**: ~5,000 | **Stack**: TypeScript, finite state machines, React/Solid/Vue/Svelte adapters

**Go to these files:**
- `packages/machines/dialog/` — State machine with explicit states, events, transitions, guards
- `packages/frameworks/react/` — Thin React adapter over framework-agnostic logic
- Any machine in `packages/machines/` — 20+ production components

**What to replicate:**
- **State machine architecture** — each component is a FSM eliminating impossible states
- **Framework-agnostic core** — pure TypeScript, zero framework imports
- **`connect()` pattern** — returns prop objects to spread on DOM elements, separating logic from rendering

**When to use:** Complex interactive components (date pickers, autocompletes, color pickers) where many states need managing.

---

### [shadcn-ui/ui](https://github.com/shadcn-ui/ui)
**Stars**: ~110,900 | **Stack**: React, TypeScript, Tailwind, Radix UI

**Go to these files:**
- `packages/shadcn/src/registry/` — `schema.ts`, `resolver.ts`, `fetcher.ts`, `parser.ts` (the distribution system)
- `packages/shadcn/src/commands/add.ts` — How the CLI resolves dependencies and installs components
- `apps/www/registry/` — Every component with standardized file structure

**What to replicate:**
- **Copy-paste distribution** — components as source code, not npm packages
- **cva (class-variance-authority)** for variant-based styling
- **Radix primitive + Tailwind** composition pattern
- **Registry architecture** — JSON manifest declaring each component's dependencies

---

### [theodorusclarence/ts-nextjs-tailwind-starter](https://github.com/theodorusclarence/ts-nextjs-tailwind-starter) *(Hidden Gem)*
**Stars**: ~3,400 | **Stack**: Next.js, TypeScript, Tailwind

**Go to these files:**
- `src/components/links/UnstyledLink.tsx` — Base link component all others extend
- `src/components/links/` — ArrowLink, ButtonLink, IconLink, PrimaryLink all compose from UnstyledLink
- `src/components/buttons/Button.tsx` — Variant-based button with size/color props

**What to replicate:**
- **Base-to-variant hierarchy** — one unstyled base, multiple styled variants extending it
- **Component taxonomy** — organized into `buttons/`, `links/`, `forms/`, `layout/`

**Inline pattern — Base component with variants:**
```tsx
// UnstyledLink.tsx — the base everything extends
const UnstyledLink = forwardRef<HTMLAnchorElement, UnstyledLinkProps>(
  ({ href, children, className, ...rest }, ref) => {
    const isExternal = !href.startsWith("/") && !href.startsWith("#");
    return isExternal ? (
      <a ref={ref} href={href} target="_blank" rel="noopener noreferrer"
         className={className} {...rest}>{children}</a>
    ) : (
      <Link ref={ref} href={href} className={className} {...rest}>{children}</Link>
    );
  }
);

// PrimaryLink.tsx — styled variant
function PrimaryLink({ className, ...rest }: UnstyledLinkProps) {
  return <UnstyledLink className={cn("text-primary hover:underline", className)} {...rest} />;
}

// ArrowLink.tsx — behavioral variant
function ArrowLink({ children, className, ...rest }: UnstyledLinkProps) {
  return (
    <UnstyledLink className={cn("group inline-flex items-center gap-1", className)} {...rest}>
      {children}
      <ArrowRight className="transition-transform group-hover:translate-x-1" />
    </UnstyledLink>
  );
}
```
