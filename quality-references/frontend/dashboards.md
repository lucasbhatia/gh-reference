# Dashboards & Admin Panels

> Reference this file when building: SaaS dashboards, admin panels, internal tools, settings pages, data tables, analytics views.

---

## Top Pick: Start Here

**[satnaing/shadcn-admin](https://github.com/satnaing/shadcn-admin)** (11.5k stars) — Production-ready admin dashboard with 10+ pages, charts, tables, Cmd+K search, dark mode. Easiest to replicate.

For more complex SaaS: **[dubinc/dub](https://github.com/dubinc/dub)** (23.3k stars) — Real production SaaS with monorepo, analytics, multi-tenant.

---

## Repos

### [satnaing/shadcn-admin](https://github.com/satnaing/shadcn-admin)
**Stars**: ~11,500 | **Stack**: TypeScript, React, Vite, shadcn/ui, TanStack Router

**Go to these files:**
- `/src/components/` — All shadcn primitives extended for dashboard use
- Sidebar component — collapsible with nested groups, mobile drawer fallback
- Data table components — with sorting, filtering, pagination
- Command palette — Cmd+K global search across routes and actions

**What to replicate:**
- Shadcn component customization — copy-paste base, then extend without forking
- TanStack Router file-based routing with nested layouts
- Feature-based co-location — routes and their components live together
- RTL support — 25+ components modified for bidirectional text
- Responsive sidebar — collapses to icons on small screens, drawer on mobile

**Inline pattern — Dashboard layout shell:**
```tsx
export default function DashboardLayout({ children }) {
  return (
    <div className="flex min-h-screen">
      {/* Sidebar — hidden on mobile, shown on md+ */}
      <aside className="hidden w-64 shrink-0 border-r bg-card md:block">
        <Sidebar />
      </aside>

      <div className="flex flex-1 flex-col">
        {/* Header */}
        <header className="sticky top-0 z-30 flex h-14 items-center gap-4 border-b bg-background/95 px-6 backdrop-blur supports-[backdrop-filter]:bg-background/60">
          {/* Mobile menu trigger */}
          <Sheet>
            <SheetTrigger asChild className="md:hidden">
              <Button variant="ghost" size="icon"><Menu /></Button>
            </SheetTrigger>
            <SheetContent side="left" className="w-64 p-0">
              <Sidebar />
            </SheetContent>
          </Sheet>

          <Breadcrumbs />
          <div className="ml-auto flex items-center gap-2">
            <CommandMenu />  {/* Cmd+K */}
            <ThemeToggle />
            <UserNav />
          </div>
        </header>

        {/* Page content */}
        <main className="flex-1 p-6">
          {children}
        </main>
      </div>
    </div>
  );
}
```

---

### [dubinc/dub](https://github.com/dubinc/dub)
**Stars**: ~23,250 | **Stack**: Next.js, TypeScript, Tailwind, Turborepo, Prisma, Tinybird

**Go to these files:**
- `packages/ui/` — Standalone `@dub/ui` component package (gold standard for shared UI in monorepos)
- `packages/tailwind-config/` — Shared Tailwind config across the monorepo
- `apps/web/ui/modals/` — Multi-step modals with animations, focus trapping, keyboard nav
- `apps/web/ui/layout/` — Dashboard shell with sidebar, breadcrumbs, responsive collapse

**What to replicate:**
- Monorepo UI package — components in `packages/ui/`, consumed as `@dub/ui`
- Multi-step modals — link creation, QR code generation with smooth step transitions
- Analytics dashboards — charts + responsive tables + real-time data, information-dense but clean
- Micro-interactions — skeleton screens, loading states, toast notifications, hover effects
- Tooltip system with consistent styling, arrow placement, animation timing

**When to use:** When building a production SaaS that needs a polished dashboard with analytics, modals, and a shared component library.

---

### [Kiranism/next-shadcn-dashboard-starter](https://github.com/Kiranism/next-shadcn-dashboard-starter)
**Stars**: ~6,168 | **Stack**: Next.js 16, TypeScript, Tailwind, shadcn/ui

**Go to these files:**
- `features/` — Feature-based folder structure (each feature is self-contained)
- Sidebar component — responsive collapse to icons, smooth transitions, accessible
- Data table components — horizontal scroll on mobile, column hiding, card-view alternatives
- Chart containers — resize and reflow with proper label/legend handling

**What to replicate:**
- Feature-based organization — `features/dashboard`, `features/users`, etc.
- Responsive data tables — hide non-essential columns on mobile, horizontal scroll containment
- Chart responsiveness — labels, legends, data density adapt to viewport size

**When to use:** When you need a dashboard starter that works on tablets and mobile, not just desktop.

---

### [d3george/slash-admin](https://github.com/d3george/slash-admin) *(Hidden Gem)*
**Stars**: ~2,965 | **Stack**: React 19, Vite, TypeScript, Zustand, React Query, shadcn/ui, MSW

**Go to these files:**
- Zustand stores — auth/permission/theme state cleanly separated from server data
- React Query setup — all data fetching via React Query (server cache separation)
- MSW + Faker.js mocks — entire app runs without a backend

**What to replicate:**
- Zustand for UI state + React Query for server cache — the modern recommended split
- Role-based access control managed through Zustand stores, route guards consume declaratively
- MSW mocking layer — run and develop the full app without a backend
- i18n wired through Zustand without overcomplication

**When to use:** When building an admin panel with auth, roles, and you want the app runnable without a backend during development.

---

## Quick Pattern: Data Table

```tsx
// Responsive data table pattern (from shadcn-admin + dashboard-starter)
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from "@/components/ui/table";

function DataTable({ data, columns }) {
  return (
    <div className="rounded-md border">
      {/* Horizontal scroll container for mobile */}
      <div className="overflow-x-auto">
        <Table>
          <TableHeader>
            <TableRow>
              {columns.map(col => (
                <TableHead
                  key={col.key}
                  className={cn(
                    col.hideOnMobile && "hidden md:table-cell"  // hide non-essential on mobile
                  )}
                >
                  {col.label}
                </TableHead>
              ))}
            </TableRow>
          </TableHeader>
          <TableBody>
            {data.map(row => (
              <TableRow key={row.id}>
                {columns.map(col => (
                  <TableCell
                    key={col.key}
                    className={cn(col.hideOnMobile && "hidden md:table-cell")}
                  >
                    {row[col.key]}
                  </TableCell>
                ))}
              </TableRow>
            ))}
          </TableBody>
        </Table>
      </div>
    </div>
  );
}
```

## Quick Pattern: Stats Cards Row

```tsx
function StatsCards({ stats }) {
  return (
    <div className="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
      {stats.map(stat => (
        <Card key={stat.label}>
          <CardHeader className="flex flex-row items-center justify-between pb-2">
            <CardTitle className="text-sm font-medium text-muted-foreground">
              {stat.label}
            </CardTitle>
            <stat.icon className="h-4 w-4 text-muted-foreground" />
          </CardHeader>
          <CardContent>
            <div className="text-2xl font-bold">{stat.value}</div>
            <p className="text-xs text-muted-foreground">
              <span className={cn(
                stat.change > 0 ? "text-green-500" : "text-red-500"
              )}>
                {stat.change > 0 ? "+" : ""}{stat.change}%
              </span>{" "}
              from last month
            </p>
          </CardContent>
        </Card>
      ))}
    </div>
  );
}
```
