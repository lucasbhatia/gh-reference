# Mobile-First & Responsive Design

> Reference this file when building: mobile-first web apps, responsive layouts, bottom sheets, touch-friendly UIs, progressive enhancement.

---

## Top Pick: Start Here

**[emilkowalski/vaul](https://github.com/emilkowalski/vaul)** (8.2k stars) — The drawer/bottom sheet. For the mobile-first interaction pattern itself.

**[adrianhajdin/social_media_app](https://github.com/adrianhajdin/social_media_app)** (1.5k stars) — For full app responsive layout (bottom nav on mobile, sidebar on desktop).

---

## Repos

### [emilkowalski/vaul](https://github.com/emilkowalski/vaul)
**Stars**: ~8,236 | **Stack**: React, TypeScript, CSS

**Go to these files:**
- `src/index.tsx` — Entire drawer in ~600 lines of vanilla React
- `src/use-snap-points.ts` — Snap point calculation from touch velocity
- `src/use-prevent-scroll.ts` — iOS scroll prevention (the definitive technique)

**What to replicate:**
- iOS-native drag-to-dismiss with velocity-based snap and spring animation
- CSS-only entry/exit animations (~3KB, no Framer Motion)
- Multiple snap points — peek, half, full
- SSR-safe rendering

**When to use:** Any mobile overlay, bottom sheet, drawer, or action sheet.

---

### [adrianhajdin/social_media_app](https://github.com/adrianhajdin/social_media_app) *(Hidden Gem)*
**Stars**: ~1,473 | **Stack**: React, TypeScript, Appwrite, Tailwind, React Query

**Go to these files:**
- `src/components/shared/BottomBar.tsx` — Mobile bottom navigation
- `src/components/shared/LeftSidebar.tsx` — Desktop sidebar
- `src/components/shared/Topbar.tsx` — Mobile top bar
- `src/_root/pages/` — Page layouts with responsive grids

**What to replicate:**
- Bottom nav on mobile → sidebar on desktop (Instagram-like pattern)
- Infinite scroll via React Query `useInfiniteQuery` + IntersectionObserver
- Post grids: 1-column mobile → 2-3 columns desktop with aspect ratio preservation
- All interactive elements sized for 44px minimum touch targets

---

### [nextjs/saas-starter](https://github.com/nextjs/saas-starter)
**Stars**: ~15,546 | **Stack**: Next.js, TypeScript, Tailwind, shadcn/ui, Drizzle, Stripe

**Go to these files:**
- `app/(dashboard)/layout.tsx` — Responsive dashboard layout
- `app/(login)/` — Mobile-optimized auth pages
- `components/` — shadcn/ui with responsive adjustments

**What to replicate:**
- Dashboard sidebar collapses gracefully — Tailwind breakpoints only, no JS responsive logic
- Forms sized for mobile keyboards — proper input sizing, label placement, spacing
- Lean architecture — ~20 core files, easy to trace responsive patterns

---

### [Kiranism/next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter)
**Stars**: ~6,168 | **Stack**: Next.js 16, TypeScript, Tailwind, shadcn/ui

**What to replicate:**
- Sidebar collapse to icons on small screens with transition animations
- Data tables: horizontal scroll + column hiding on mobile + card-view alternatives
- Chart containers that resize with proper label/legend density

---

## Core Responsive Patterns

### Layout switching pattern
```tsx
// Mobile: bottom nav + no sidebar
// Desktop: sidebar + no bottom nav
export default function AppLayout({ children }) {
  return (
    <div className="flex min-h-screen flex-col md:flex-row">
      {/* Desktop sidebar */}
      <aside className="hidden w-64 shrink-0 border-r md:block">
        <nav className="sticky top-0 flex h-screen flex-col p-4">
          <Logo />
          <NavLinks />
          <UserMenu className="mt-auto" />
        </nav>
      </aside>

      {/* Mobile top bar */}
      <header className="sticky top-0 z-40 border-b bg-background/95 backdrop-blur md:hidden">
        <div className="flex h-14 items-center px-4">
          <Logo size="sm" />
          <div className="ml-auto"><UserMenu /></div>
        </div>
      </header>

      {/* Content */}
      <main className="flex-1 pb-16 md:pb-0"> {/* pb-16 for bottom nav space */}
        {children}
      </main>

      {/* Mobile bottom nav */}
      <nav className="fixed bottom-0 left-0 right-0 z-40 border-t bg-background md:hidden">
        <div className="flex h-16 items-center justify-around">
          <NavIcon href="/" icon={Home} label="Home" />
          <NavIcon href="/search" icon={Search} label="Search" />
          <NavIcon href="/create" icon={Plus} label="Create" />
          <NavIcon href="/profile" icon={User} label="Profile" />
        </div>
      </nav>
    </div>
  );
}
```

### Responsive grid pattern
```tsx
// Content grid that adapts: 1 col → 2 col → 3 col
<div className="grid gap-4 grid-cols-1 sm:grid-cols-2 lg:grid-cols-3">
  {items.map(item => <Card key={item.id} {...item} />)}
</div>

// Dashboard stats: stack on mobile, row on desktop
<div className="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
  {stats.map(stat => <StatCard key={stat.label} {...stat} />)}
</div>
```

### Dialog on desktop, drawer on mobile
```tsx
import { useMediaQuery } from "@/hooks/use-media-query";
import { Dialog, DialogContent } from "@/components/ui/dialog";
import { Drawer, DrawerContent } from "@/components/ui/drawer"; // vaul

function ResponsiveModal({ open, onOpenChange, children }) {
  const isDesktop = useMediaQuery("(min-width: 768px)");

  if (isDesktop) {
    return (
      <Dialog open={open} onOpenChange={onOpenChange}>
        <DialogContent>{children}</DialogContent>
      </Dialog>
    );
  }

  return (
    <Drawer open={open} onOpenChange={onOpenChange}>
      <DrawerContent>{children}</DrawerContent>
    </Drawer>
  );
}
```

### Touch target sizing
```tsx
// MINIMUM 44x44px touch targets on mobile (Apple HIG / WCAG)
// Use p-3 (48px with text) or min-h-[44px] min-w-[44px]
<button className="flex min-h-[44px] min-w-[44px] items-center justify-center rounded-lg p-3">
  <Icon className="h-5 w-5" />
</button>
```
