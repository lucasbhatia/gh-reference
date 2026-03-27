# Developer Experience & Tooling

> Reference this file when building: CI/CD pipelines, testing setups, linting configs, developer portals, project automation.

---

## Top Pick: Start Here

For CI/CD + testing: **[epicweb-dev/epic-stack](https://github.com/epicweb-dev/epic-stack)** (5.5k stars)

For DX automation: **[theodorusclarence/ts-nextjs-tailwind-starter](https://github.com/theodorusclarence/ts-nextjs-tailwind-starter)** (3.4k stars)

For plugin architecture: **[backstage/backstage](https://github.com/backstage/backstage)** (33k stars)

---

## Repos

### [epicweb-dev/epic-stack](https://github.com/epicweb-dev/epic-stack)
**Stars**: ~5,534 | **Stack**: Remix, TypeScript, Prisma, Playwright, Vitest, Zod, Sentry

**Go to these files:**
- `.github/workflows/` — Single CI workflow covering lint, typecheck, unit, E2E, deploy
- `tests/` — E2E test directory with Playwright config
- `app/utils/` — Auth, DB, validation helpers
- `docs/features.md` — Feature inventory with rationale

**What to replicate:**
- **Testing pyramid:** Vitest (unit) → Testing Library (component) → Playwright (E2E)
- **Single CI file** — one workflow, not 5 separate ones
- **Auth fixtures** — Playwright fixtures bypass login in E2E tests
- **MSW mocking** — third-party APIs mocked at network level
- **Zod everywhere** — runtime validation at all API boundaries
- **Sentry from day one** — don't bolt on monitoring later

**Inline pattern — GitHub Actions CI (single file):**
```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: 'pnpm' }
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck

  test-unit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: 'pnpm' }
      - run: pnpm install --frozen-lockfile
      - run: pnpm test -- --coverage

  test-e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: 'pnpm' }
      - run: pnpm install --frozen-lockfile
      - run: pnpm exec playwright install --with-deps
      - run: pnpm test:e2e
```

**Inline pattern — Playwright auth fixture:**
```ts
// tests/fixtures.ts
import { test as base } from "@playwright/test";

export const test = base.extend<{ authedPage: Page }>({
  authedPage: async ({ page }, use) => {
    // Login once, reuse across tests
    await page.goto("/login");
    await page.fill("[name=email]", "test@example.com");
    await page.fill("[name=password]", "password");
    await page.click("button[type=submit]");
    await page.waitForURL("/dashboard");
    await use(page);
  },
});

// In tests:
test("can view dashboard", async ({ authedPage }) => {
  await authedPage.goto("/dashboard");
  await expect(authedPage.getByText("Welcome")).toBeVisible();
});
```

---

### [theodorusclarence/ts-nextjs-tailwind-starter](https://github.com/theodorusclarence/ts-nextjs-tailwind-starter) *(Hidden Gem)*
**Stars**: ~3,411 | **Stack**: Next.js, TypeScript, Tailwind, Husky, ESLint

**Go to these files:**
- `.husky/pre-commit` — ESLint + Prettier on staged files
- `.husky/commit-msg` — commitlint for conventional commits
- `.husky/post-merge` — auto-install packages after pull
- `.eslintrc.js` — Opinionated config with import sorting
- `tsconfig.json` — `@/` path alias

**Complete DX automation setup to copy:**

```json
// package.json scripts
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "lint": "next lint",
    "lint:fix": "eslint src --fix",
    "format": "prettier --write src",
    "format:check": "prettier --check src",
    "typecheck": "tsc --noEmit",
    "prepare": "husky install"
  }
}
```

```bash
# .husky/pre-commit
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"
npx lint-staged
```

```json
// lint-staged config in package.json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,css,md}": ["prettier --write"]
  }
}
```

```bash
# .husky/commit-msg
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"
npx --no -- commitlint --edit "$1"
```

```js
// commitlint.config.js
module.exports = {
  extends: ["@commitlint/config-conventional"],
  // Enforces: feat: / fix: / docs: / style: / refactor: / test: / chore:
};
```

---

### [backstage/backstage](https://github.com/backstage/backstage)
**Stars**: ~32,950 | **Stack**: React, TypeScript, Node.js, Lerna monorepo

**Go to these files:**
- `plugins/` — Plugin architecture with standardized API surface
- `packages/catalog-model/` — Service catalog data model
- `packages/create-app/` — App scaffolding templates
- `.changeset/` — Changeset-based versioning

**What to replicate:**
- **Plugin architecture** — everything is a plugin with a standardized interface
- **Software catalog** — `catalog-info.yaml` defines every service, library, resource
- **Scaffolder** — codified templates for creating new services with standards baked in
- **TechDocs** — docs-as-code living alongside source

**When to use:** Building internal developer tooling, or studying plugin architectures for any extensible system.

---

### [calcom/cal.com](https://github.com/calcom/cal.com)
**Stars**: ~40,735

**DX-specific patterns:**
- Turborepo caching — only rebuild what changed
- Contributor handbook explaining every architectural decision
- Prisma → tRPC → TypeScript type safety pipeline
- Monorepo packages imported without npm publish cycles

---

### [udecode/zustand-x](https://github.com/udecode/zustand-x) *(Hidden Gem)*
**Stars**: ~458 | **Stack**: TypeScript, Zustand

**What to replicate:** Store factory that eliminates Zustand boilerplate. Auto-generates typed getters, setters, hooks from initial state. Small enough to copy into `lib/store.ts`.

---

## Checklist: New Project DX Setup

```
[ ] TypeScript strict mode
[ ] ESLint with auto-import-sorting
[ ] Prettier
[ ] Husky pre-commit hook (lint-staged)
[ ] Husky commit-msg hook (commitlint)
[ ] Path aliases (@/ prefix)
[ ] Environment variable validation (Zod or t3-env)
[ ] CI: lint + typecheck + test on PR
[ ] Playwright for E2E (at least smoke tests)
[ ] Error monitoring (Sentry or similar)
```
