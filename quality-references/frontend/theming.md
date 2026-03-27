# Color Systems & Theming

> Reference this file when building: dark/light mode, design tokens, color palettes, white-label theming, brand customization.

---

## Top Pick: Start Here

**[shadcn-ui/ui](https://github.com/shadcn-ui/ui)** (110.9k stars) — The CSS variable token system that became the industry standard. Start here.

For deep color theory: **[radix-ui/colors](https://github.com/radix-ui/colors)** (1.6k stars) — 12-step semantic scale with APCA contrast.

---

## Repos

### [shadcn-ui/ui](https://github.com/shadcn-ui/ui)
**Stars**: ~110,900 | **Stack**: React, TypeScript, Tailwind, Radix UI, OKLCH

**Go to these files:**
- `apps/www/app/globals.css` — Root CSS variable definitions for light and dark themes
- `apps/www/lib/themes.ts` — Theme configuration and color palette definitions
- `apps/www/components/theme-provider.tsx` — next-themes integration pattern

**What to replicate:**
- Semantic CSS variable tokens — `--background`, `--foreground`, `--primary`, `--muted`, `--card`, `--destructive`
- OKLCH color space — perceptually uniform, smooth interpolation
- Zero-flash dark mode — `next-themes` with `attribute="class"` + `suppressHydrationWarning` on `<html>`
- 7 base palettes — Neutral, Stone, Zinc, Mauve, Olive, Mist, Taupe

**Complete theming setup to copy:**
```css
/* globals.css — the foundation of every project */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 240 10% 3.9%;
    --card: 0 0% 100%;
    --card-foreground: 240 10% 3.9%;
    --popover: 0 0% 100%;
    --popover-foreground: 240 10% 3.9%;
    --primary: 240 5.9% 10%;
    --primary-foreground: 0 0% 98%;
    --secondary: 240 4.8% 95.9%;
    --secondary-foreground: 240 5.9% 10%;
    --muted: 240 4.8% 95.9%;
    --muted-foreground: 240 3.8% 46.1%;
    --accent: 240 4.8% 95.9%;
    --accent-foreground: 240 5.9% 10%;
    --destructive: 0 84.2% 60.2%;
    --destructive-foreground: 0 0% 98%;
    --border: 240 5.9% 90%;
    --input: 240 5.9% 90%;
    --ring: 240 5.9% 10%;
    --radius: 0.5rem;
  }

  .dark {
    --background: 240 10% 3.9%;
    --foreground: 0 0% 98%;
    --card: 240 10% 3.9%;
    --card-foreground: 0 0% 98%;
    --popover: 240 10% 3.9%;
    --popover-foreground: 0 0% 98%;
    --primary: 0 0% 98%;
    --primary-foreground: 240 5.9% 10%;
    --secondary: 240 3.7% 15.9%;
    --secondary-foreground: 0 0% 98%;
    --muted: 240 3.7% 15.9%;
    --muted-foreground: 240 5% 64.9%;
    --accent: 240 3.7% 15.9%;
    --accent-foreground: 0 0% 98%;
    --destructive: 0 62.8% 30.6%;
    --destructive-foreground: 0 0% 98%;
    --border: 240 3.7% 15.9%;
    --input: 240 3.7% 15.9%;
    --ring: 240 4.9% 83.9%;
  }
}
```

```tsx
// theme-provider.tsx
"use client";
import { ThemeProvider as NextThemesProvider } from "next-themes";

export function ThemeProvider({ children, ...props }: React.ComponentProps<typeof NextThemesProvider>) {
  return <NextThemesProvider {...props}>{children}</NextThemesProvider>;
}

// In root layout.tsx:
<html suppressHydrationWarning>
  <body>
    <ThemeProvider attribute="class" defaultTheme="system" enableSystem disableTransitionOnChange>
      {children}
    </ThemeProvider>
  </body>
</html>
```

```ts
// tailwind.config.ts — reference CSS variables in Tailwind
const config = {
  darkMode: ["class"],
  theme: {
    extend: {
      colors: {
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: { DEFAULT: "hsl(var(--primary))", foreground: "hsl(var(--primary-foreground))" },
        secondary: { DEFAULT: "hsl(var(--secondary))", foreground: "hsl(var(--secondary-foreground))" },
        muted: { DEFAULT: "hsl(var(--muted))", foreground: "hsl(var(--muted-foreground))" },
        accent: { DEFAULT: "hsl(var(--accent))", foreground: "hsl(var(--accent-foreground))" },
        destructive: { DEFAULT: "hsl(var(--destructive))", foreground: "hsl(var(--destructive-foreground))" },
        border: "hsl(var(--border))",
        input: "hsl(var(--input))",
        ring: "hsl(var(--ring))",
      },
      borderRadius: { lg: "var(--radius)", md: "calc(var(--radius) - 2px)", sm: "calc(var(--radius) - 4px)" },
    },
  },
};
```

---

### [radix-ui/colors](https://github.com/radix-ui/colors)
**Stars**: ~1,576 | **Stack**: CSS, TypeScript

**Go to these files:**
- Individual color CSS files — `blue.css`, `blue-dark.css`, `blue-alpha.css`
- Documentation at `radix-ui.com/colors/docs/palette-composition/understanding-the-scale`

**What to replicate:**
- **12-step semantic scale** — the most important pattern in this entire reference system:
  - Steps 1-2: App/page backgrounds
  - Steps 3-5: Component backgrounds (hover, active)
  - Steps 6-8: Borders (subtle, default, strong)
  - Steps 9-10: Solid fills (default, hover)
  - Steps 11-12: Text (low-contrast, high-contrast)
- **APCA contrast** — steps 11-12 guarantee readable text on step 2 backgrounds
- **P3 wide-gamut** — vibrant colors on modern displays, sRGB fallback
- **Alpha variants** — transparent overlays that blend correctly

**When to use:** When designing a color system from scratch. Even if you don't use Radix, adopt the 12-step methodology.

---

### [calcom/cal.com](https://github.com/calcom/cal.com)
**Stars**: ~40,735 | **Stack**: Next.js, TypeScript, Tailwind, Turborepo

**Go to these files:**
- `packages/ui/components/` — 50+ components with consistent token usage
- `packages/ui/` — Internal UI library structure
- Design system docs at `design.cal.com`

**What to replicate:**
- **White-label theming** — brand colors, logos, styling per-deployment via token overrides
- **Enterprise token system** — covers colors, spacing, typography, shadows
- **Consistent dark/light mode** across complex components (calendars, date pickers)

**When to use:** When you need white-label/multi-tenant theming where each customer gets their brand.

---

### [heroui-inc/heroui](https://github.com/heroui-inc/heroui)
**Stars**: ~28,675 | **Stack**: React, TypeScript, Tailwind, React Aria

**Go to these files:**
- Tailwind plugin source — generates semantic color utilities from theme config
- Theme configuration in `tailwind.config.js`

**What to replicate:**
- **Tailwind plugin for semantic tokens** — `text-primary`, `bg-default-100` generated from config
- **Per-component dark mode tuning** — not just inverted colors but redesigned contrast and shadows
- **Visual Theme Builder** — tool outputs Tailwind config

**When to use:** When you want theming through Tailwind's plugin system rather than raw CSS variables.
