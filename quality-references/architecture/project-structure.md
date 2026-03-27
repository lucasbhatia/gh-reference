# Project Structure & Organization

> Reference this file when building: new projects from scratch, monorepos, full-stack apps, restructuring existing codebases.

---

## Top Pick: Start Here

**[dubinc/dub](https://github.com/dubinc/dub)** (23.3k stars) — Best real-world Turborepo monorepo. Start here for SaaS.

**[alan2207/bulletproof-react](https://github.com/alan2207/bulletproof-react)** (34.7k stars) — Best architecture guide. Read `docs/project-structure.md` before starting any React project.

---

## Decision: Which structure?

| Project type | Structure | Reference |
|---|---|---|
| Solo project, single app | Feature-based folders | bulletproof-react |
| SaaS with shared packages | Turborepo monorepo | dubinc/dub |
| Enterprise with many apps | Turborepo + tRPC | calcom/cal.com |
| Quick starter | Opinionated template | theodorusclarence/ts-nextjs-tailwind-starter |
| Full-stack with testing | Batteries-included | epicweb-dev/epic-stack |

---

## Repos

### [alan2207/bulletproof-react](https://github.com/alan2207/bulletproof-react)
**Stars**: ~34,700 | **Stack**: React, TypeScript, Zustand, React Query, Tailwind

**Go to these files:**
- `docs/project-structure.md` — Full folder map with rationale for every directory
- `docs/state-management.md` — Categorizes state into UI, Server Cache, Form, URL
- `src/features/` — Feature-based organization in practice

**The structure to follow for any single-app React project:**
```
src/
  app/              # App-level setup: providers, routes, global error boundary
    routes/         # Route definitions (pages)
    provider.tsx    # Compose all providers

  features/         # THE CORE — each feature is self-contained
    auth/
      api/          # API calls (React Query hooks, server actions)
        login.ts
        register.ts
      components/   # Feature-specific components
        LoginForm.tsx
        AuthGuard.tsx
      hooks/        # Feature-specific hooks
        useAuth.ts
      types/        # Feature-specific types
        index.ts
      index.ts      # Public API — only export what other features need

    dashboard/
      api/
      components/
      hooks/
      types/
      index.ts

    settings/
      ...

  components/       # SHARED components only (used by 2+ features)
    ui/             # Primitive UI (Button, Card, Dialog — from shadcn)
    layouts/        # Layout shells (DashboardLayout, AuthLayout)

  hooks/            # SHARED hooks only
    use-media-query.ts
    use-debounce.ts

  lib/              # Utilities
    cn.ts           # Tailwind class merge
    api-client.ts   # Fetch wrapper
    validations.ts  # Shared Zod schemas

  stores/           # GLOBAL Zustand stores (sidebar, theme, notifications)
    ui-store.ts
    notification-store.ts

  types/            # GLOBAL types
    index.ts

  config/           # App configuration
    env.ts          # Environment variable validation
    site.ts         # Site metadata
```

**Rules from bulletproof-react:**
1. Features never import from other features directly — use the public `index.ts` API
2. Shared components/hooks are only created when used by 2+ features
3. State is colocated as close to consumers as possible
4. Global state is a last resort

---

### [dubinc/dub](https://github.com/dubinc/dub)
**Stars**: ~23,250 | **Stack**: Next.js, TypeScript, Turborepo, Prisma, Tinybird

**Go to these files:**
- Root `turbo.json` — Pipeline configuration for build/dev/lint
- `apps/web/` — Main Next.js App Router application
- `packages/ui/` — Shared component library (`@dub/ui`)
- `packages/prisma/` — Database schema as isolated package
- `packages/tinybird/` — Analytics pipeline config
- `packages/tailwind-config/` — Shared Tailwind config

**The structure for Turborepo monorepo:**
```
root/
  turbo.json          # Pipeline config: build, dev, lint, test
  package.json        # Workspace root

  apps/
    web/              # Main Next.js application
      app/            # App Router pages
      ui/             # App-specific UI (modals, layouts)
      lib/            # App-specific utils
    website/          # Marketing site (optional, separate app)

  packages/
    ui/               # @your-org/ui — shared component library
      src/
        button.tsx
        card.tsx
        dialog.tsx
      package.json
      tsconfig.json

    prisma/           # @your-org/db — database schema + client
      schema.prisma
      migrations/
      index.ts        # Exports PrismaClient

    tailwind-config/  # @your-org/tailwind — shared Tailwind config
      tailwind.config.ts

    utils/            # @your-org/utils — shared utilities
      src/
        cn.ts
        format.ts

    email/            # @your-org/email — email templates (optional)
    tsconfig/         # Shared TypeScript configs
```

**Key monorepo patterns:**
- Each package has its own `package.json`, `tsconfig.json`, and can be imported by name
- `turbo.json` defines build pipeline with caching — only rebuild what changed
- `packages/ui/` components are imported as `@dub/ui` in the main app
- Database schema lives in `packages/prisma/` — one source of truth

---

### [calcom/cal.com](https://github.com/calcom/cal.com)
**Stars**: ~40,735 | **Stack**: Next.js, TypeScript, Turborepo, Prisma, tRPC

**What to replicate beyond Dub:**
- **tRPC for end-to-end type safety** — Prisma types flow through tRPC routers to frontend
- **Published + internal packages** — SDK and embeds published to npm, others stay internal
- **Handbook** at `handbook.cal.com/engineering/codebase/monorepo-turborepo`

**When to use over Dub pattern:** When you have a team, need tRPC, or want published SDKs alongside internal packages.

---

### [epicweb-dev/epic-stack](https://github.com/epicweb-dev/epic-stack)
**Stars**: ~5,534 | **Stack**: Remix, TypeScript, Prisma, Tailwind, Playwright, Vitest

**Go to these files:**
- `docs/features.md` — Every included feature with rationale
- `.github/workflows/` — Single CI workflow for everything
- `tests/` — E2E testing setup with Playwright
- `app/utils/` — Auth, DB, validation helpers

**What to replicate:**
- Testing at every level — Vitest unit, Testing Library component, Playwright E2E
- Single CI pipeline — one file handles lint, typecheck, test, deploy
- Zod validation at all API boundaries
- Sentry + structured logging from day one

---

### [theodorusclarence/ts-nextjs-tailwind-starter](https://github.com/theodorusclarence/ts-nextjs-tailwind-starter) *(Hidden Gem)*
**Stars**: ~3,411 | **Stack**: Next.js, TypeScript, Tailwind

**Go to these files:**
- `.husky/pre-commit` — ESLint + Prettier on staged files
- `.husky/commit-msg` — Conventional commit enforcement
- `.husky/post-merge` — Auto package install after pull
- `.eslintrc.js` — Opinionated config with import sorting
- `tsconfig.json` — `@/` path alias

**What to replicate:**
- Three Husky hooks enforcing quality before code enters repo
- Conventional commits via commitlint
- Absolute imports with `@/` prefix
- Zero-tolerance ESLint + auto-sorted imports

**When to use:** Clone this to start any project with DX automation from line one.
