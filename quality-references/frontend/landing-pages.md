# Landing Pages & Visual Polish

> Reference this file when building: landing pages, marketing sites, portfolio sites, hero sections, CTAs, testimonials, pricing pages.

---

## Top Pick: Start Here

**[magicuidesign/magicui](https://github.com/magicuidesign/magicui)** (20.5k stars) — 150+ animated copy-paste components built for landing pages. shadcn/ui compatible.

When you need a landing page component (marquee, shimmer button, text animation, particle background), check this repo first.

---

## Repos

### [magicuidesign/magicui](https://github.com/magicuidesign/magicui)
**Stars**: ~20,500 | **Stack**: Next.js, React, Framer Motion, Tailwind, TypeScript

**Go to these files:**
- `registry/magicui/marquee.tsx` — Pure CSS infinite scroll marquee (no JS animation library)
- `registry/magicui/shimmer-button.tsx` — Layered CSS gradient animation for premium button effects
- `registry/magicui/` — Every file here is a standalone animated component you can copy
- `registry.json` — Maps every component to its required CSS keyframes and dependencies

**What to replicate:**
- Self-contained CSS `@keyframes` per component — no global animation pollution
- Registry-based distribution — each component declares its own dependencies
- Text animations (aurora, morphing, sparkles, blur-fade) as isolated single-file components
- Shimmer/glow effects via layered pseudo-elements with CSS gradient animations

**Inline pattern — CSS marquee without JS:**
```tsx
// From magicui marquee pattern
export function Marquee({ children, speed = 40, direction = "left" }) {
  return (
    <div className="flex overflow-hidden [--duration:40s] [--gap:1rem]"
         style={{ "--duration": `${speed}s` } as React.CSSProperties}>
      <div className={cn(
        "flex shrink-0 gap-[--gap] animate-marquee",
        direction === "right" && "direction-reverse"
      )}>
        {children}
        {children} {/* duplicate for seamless loop */}
      </div>
    </div>
  );
}

/* In globals.css or tailwind config: */
@keyframes marquee {
  from { transform: translateX(0); }
  to { transform: translateX(calc(-100% - var(--gap))); }
}
```

---

### [tailark/blocks](https://github.com/tailark/blocks) *(Hidden Gem)*
**Stars**: ~2,225 | **Stack**: Next.js, TypeScript, Tailwind, shadcn/ui

**Go to these files:**
- Browse the component files — each is a self-contained marketing block (hero, features, pricing, testimonials, CTA, footer)
- Each block ships with mobile + tablet + desktop breakpoints pre-built

**What to replicate:**
- Pixel-perfect whitespace and typography hierarchy — these look agency-designed, not template-y
- Consistent spacing scale and color usage across all blocks
- Responsive by default using Tailwind responsive utilities
- Composable blocks — mix and match sections for a complete marketing site

**When to use:** You need a hero section, pricing table, or testimonial grid. Copy a block, customize content, ship.

---

### [shadcn-ui/taxonomy](https://github.com/shadcn-ui/taxonomy)
**Stars**: ~19,200 | **Stack**: Next.js 13, TypeScript, Tailwind, Radix UI, Prisma, Stripe

**Go to these files:**
- `styles/globals.css` — CSS variable theming tokens (the foundation of the visual system)
- `components/ui/` — Atomic component library (button, card, dropdown, dialog)
- `app/(dashboard)/layout.tsx` — Nested layout with sidebar, header, content areas
- `app/(marketing)/` — Marketing page layouts with content sections
- `tailwind.config.js` — Extended theme with custom fonts, keyframes, color scale

**What to replicate:**
- Component composition: atomic `components/ui/` composed into page-level components
- Dark mode via `next-themes` + CSS variables with zero flash
- Dashboard layout precision — nested route groups for different layout shells
- Typography system — custom fonts and carefully tuned spacing

**When to use:** Building a full SaaS product that needs both marketing pages AND a dashboard. This repo has both.

---

### [dubinc/dub](https://github.com/dubinc/dub)
**Stars**: ~23,250 | **Stack**: Next.js, TypeScript, Tailwind, Turborepo

**Go to these files:**
- `packages/ui/` — Standalone `@dub/ui` shared component package (the gold standard for monorepo UI)
- `apps/web/ui/layout/` — Dashboard shell with sidebar, breadcrumbs, responsive collapsing
- `apps/web/ui/modals/` — Multi-step modals with clean state, animations, focus trapping

**What to replicate:**
- Micro-interactions everywhere — loading states, skeleton screens, toasts, hover effects
- Tooltip/popover system with consistent animation timing
- Information-dense analytics views that are still visually clean

**When to use:** When the landing page is part of a larger SaaS product and you need the polish to extend into the dashboard.

---

## Quick Pattern: Landing Page Structure

```tsx
// Standard landing page layout pattern (from taxonomy + blocks)
export default function LandingPage() {
  return (
    <>
      <Header />          {/* sticky nav with blur backdrop */}
      <Hero />            {/* full-width, gradient bg, CTA buttons */}
      <LogoCloud />       {/* marquee or grid of partner logos */}
      <Features />        {/* bento grid or alternating image/text */}
      <Testimonials />    {/* card carousel or grid */}
      <Pricing />         {/* 2-3 tier cards with highlighted recommended */}
      <CTA />             {/* final call to action, gradient bg */}
      <Footer />          {/* links, socials, legal */}
    </>
  );
}

// Hero pattern:
function Hero() {
  return (
    <section className="relative overflow-hidden py-24 md:py-32">
      {/* Background effect - gradient, particles, or grid */}
      <div className="absolute inset-0 bg-gradient-to-b from-background to-muted/50" />

      <div className="container relative mx-auto px-4 text-center">
        {/* Badge */}
        <div className="mb-6 inline-flex items-center rounded-full border px-4 py-1.5 text-sm">
          New Feature
        </div>

        {/* Headline */}
        <h1 className="mx-auto max-w-4xl text-4xl font-bold tracking-tight md:text-6xl lg:text-7xl">
          Your headline here
        </h1>

        {/* Subheadline */}
        <p className="mx-auto mt-6 max-w-2xl text-lg text-muted-foreground">
          Supporting text that explains the value proposition.
        </p>

        {/* CTAs */}
        <div className="mt-10 flex items-center justify-center gap-4">
          <Button size="lg">Get Started</Button>
          <Button size="lg" variant="outline">Learn More</Button>
        </div>
      </div>
    </section>
  );
}
```
