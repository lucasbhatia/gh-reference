# Animation & Motion

> Reference this file when building: page transitions, scroll animations, hover effects, text reveals, micro-interactions, 3D product pages.

---

## Decision: Which animation tool?

| Need | Use | Reference Repo |
|---|---|---|
| Simple effects (shimmer, pulse, spin, fade) | CSS `@keyframes` | magicui, sonner |
| Enter/exit, layout, gestures, drag | Framer Motion | motion-primitives |
| Complex scroll-triggered timelines | GSAP + ScrollTrigger | adrianhajdin/iphone, scrollytelling |
| 3D product showcases | Three.js + GSAP | adrianhajdin/iphone |
| Toast/notification animations | CSS only (no library) | emilkowalski/sonner |

**Rule of thumb:** Start with CSS. Add Framer Motion only when you need gesture, layout animation, or exit animation. Add GSAP only for complex scroll-synced timelines.

---

## Repos

### [ibelick/motion-primitives](https://github.com/ibelick/motion-primitives)
**Stars**: ~5,500 | **Stack**: Next.js, Framer Motion, TypeScript, Tailwind

**Go to these files:**
- `components/core/text-effect.tsx` — Per-char/word/line text animation with stagger
- `components/core/animated-group.tsx` — Container that staggers children with named presets
- `components/core/morphing-dialog.tsx` — Shared layout animation between two states
- `components/core/sliding-number.tsx` — Digit-by-digit number animation

**What to replicate:**
- **Preset + Override pattern** — ship named presets (`blur`, `fade-in-blur`, `scale`, `slide`), allow full `variants` override
- **Stagger orchestration** — container `variants` control child delay via `staggerChildren`
- **Granularity via `per` prop** — animate per-character (0.03s), per-word (0.05s), per-line (0.1s)
- **Single-file, copy-pasteable** — each component is one file, no shared state

**Inline pattern — Preset + Override:**
```tsx
import { motion, type Variants } from "framer-motion";

const presets: Record<string, { container: Variants; item: Variants }> = {
  "fade-up": {
    container: {
      hidden: { opacity: 0 },
      visible: { opacity: 1, transition: { staggerChildren: 0.05 } },
    },
    item: {
      hidden: { opacity: 0, y: 20, filter: "blur(4px)" },
      visible: { opacity: 1, y: 0, filter: "blur(0px)" },
    },
  },
  "scale": {
    container: {
      hidden: { opacity: 0 },
      visible: { opacity: 1, transition: { staggerChildren: 0.04 } },
    },
    item: {
      hidden: { opacity: 0, scale: 0.8 },
      visible: { opacity: 1, scale: 1 },
    },
  },
};

interface AnimatedGroupProps {
  preset?: keyof typeof presets;
  variants?: { container?: Variants; item?: Variants }; // override
  children: React.ReactNode;
}

function AnimatedGroup({ preset = "fade-up", variants, children }: AnimatedGroupProps) {
  const base = presets[preset];
  const containerVariants = variants?.container ?? base.container;
  const itemVariants = variants?.item ?? base.item;

  return (
    <motion.div initial="hidden" animate="visible" variants={containerVariants}>
      {React.Children.map(children, child => (
        <motion.div variants={itemVariants}>{child}</motion.div>
      ))}
    </motion.div>
  );
}
```

**Inline pattern — Text animation:**
```tsx
function TextReveal({ text, preset = "fade-up" }: { text: string; preset?: string }) {
  const words = text.split(" ");
  return (
    <motion.p initial="hidden" animate="visible"
      variants={{ visible: { transition: { staggerChildren: 0.05 } } }}>
      {words.map((word, i) => (
        <motion.span key={i} className="inline-block mr-[0.25em]"
          variants={{
            hidden: { opacity: 0, y: 20, filter: "blur(4px)" },
            visible: { opacity: 1, y: 0, filter: "blur(0px)", transition: { duration: 0.4 } },
          }}>
          {word}
        </motion.span>
      ))}
    </motion.p>
  );
}
```

---

### [adrianhajdin/iphone](https://github.com/adrianhajdin/iphone)
**Stars**: ~1,600 | **Stack**: React, Vite, GSAP, Three.js, Tailwind

**Go to these files:**
- `src/utils/animations.js` — GSAP wrapper functions (copy this into any GSAP project)
- `src/components/Model.jsx` — Three.js + GSAP timeline coordination
- `src/components/VideoCarousel.jsx` — GSAP-controlled video playback with progress indicators
- `src/components/Hero.jsx`, `Highlights.jsx`, `Features.jsx` — Section components with scroll triggers

**What to replicate:**
- **GSAP utility abstraction** — wrap `gsap.to()` + ScrollTrigger into reusable functions
- **Scroll trigger config** — `toggleActions: 'restart reverse restart reverse'`, `start: 'top 85%'`
- **GSAP + Three.js** — timeline synchronizes camera rotation with DOM animations

**Inline pattern — GSAP wrapper (copy this):**
```js
// src/utils/animations.js — use in every GSAP project
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
gsap.registerPlugin(ScrollTrigger);

export function animateWithGsap(target, animationProps, scrollProps) {
  gsap.to(target, {
    ...animationProps,
    scrollTrigger: {
      trigger: target,
      toggleActions: "restart reverse restart reverse",
      start: "top 85%",
      ...scrollProps,
    },
  });
}

export function animateWithGsapTimeline(timeline, rotationRef, rotationState, target, animationProps, scrollProps) {
  timeline.to(rotationRef.current.rotation, {
    y: rotationState,
    duration: 1,
    ease: "power2.inOut",
  });
  timeline.to(target, { ...animationProps, ease: "power2.inOut" }, "<"); // "<" = same time
}
```

---

### [basementstudio/scrollytelling](https://github.com/basementstudio/scrollytelling)
**Stars**: ~1,535 | **Stack**: React, GSAP, TypeScript

**What to replicate:**
- **Declarative scroll API** — `<Scrollytelling.Root>`, `<Scrollytelling.Animation>`, `<Scrollytelling.Waypoint>` instead of imperative GSAP
- **React-safe GSAP lifecycle** — handles cleanup, refs, useEffect timing, SSR

**When to use:** When you want scroll-driven storytelling but don't want to manage GSAP lifecycle manually.

---

### [emilkowalski/sonner](https://github.com/emilkowalski/sonner) *(Hidden Gem for CSS animation)*
**Stars**: ~12,100 | **Stack**: React, TypeScript, CSS

**Go to these files:**
- `src/styles.css` — All animations are pure CSS `@keyframes`
- `src/state.ts` — Observer/pub-sub pattern in ~100 lines (imperative `toast()` API)
- `src/index.tsx` — The entire toaster component

**What to replicate:**
- **CSS-only enter/exit** — no animation library, still smooth and polished
- **CSS variable stacking** — `--index`, `--toasts-before`, `--offset` for dynamic positioning
- **Observer pattern** — class-based pub/sub outside React for imperative APIs like `toast()`

**Inline pattern — Observer for imperative API:**
```ts
// From sonner's src/state.ts — use for any imperative UI (toast, modal, notification)
class Observer {
  subscribers: Array<(toast: Toast) => void> = [];

  subscribe(fn: (toast: Toast) => void) {
    this.subscribers.push(fn);
    return () => { this.subscribers = this.subscribers.filter(s => s !== fn); };
  }

  publish(toast: Toast) {
    this.subscribers.forEach(fn => fn(toast));
  }

  create(data: Partial<Toast>) {
    const toast = { id: counter++, ...data };
    this.publish(toast);
    return toast.id;
  }

  dismiss(id: number) {
    this.publish({ id, dismiss: true });
  }
}

const toastState = new Observer();

// Imperative API:
export const toast = (message: string) => toastState.create({ message });
export const toast.dismiss = (id: number) => toastState.dismiss(id);

// React hook to consume:
function useToasts() {
  const [toasts, setToasts] = useState<Toast[]>([]);
  useEffect(() => toastState.subscribe(toast => {
    setToasts(prev => toast.dismiss
      ? prev.filter(t => t.id !== toast.id)
      : [...prev, toast]
    );
  }), []);
  return toasts;
}
```

---

### [magicuidesign/magicui](https://github.com/magicuidesign/magicui)
**Stars**: ~20,500 | **Stack**: Next.js, React, Framer Motion, Tailwind

**For CSS-only animated components (no Framer Motion needed):**
- `registry/magicui/marquee.tsx` — Infinite scroll marquee
- `registry/magicui/shimmer-button.tsx` — Shimmer effect button
- `registry/magicui/` — Browse all components, most are single-file

**Inline pattern — Shimmer button (CSS only):**
```tsx
function ShimmerButton({ children, className, ...props }) {
  return (
    <button className={cn(
      "group relative overflow-hidden rounded-lg bg-primary px-6 py-3 text-primary-foreground",
      className
    )} {...props}>
      {/* Shimmer overlay */}
      <div className="absolute inset-0 -translate-x-full bg-gradient-to-r from-transparent via-white/20 to-transparent group-hover:animate-shimmer" />
      <span className="relative">{children}</span>
    </button>
  );
}

/* tailwind.config.js: */
// animation: { shimmer: "shimmer 2s infinite" }
// keyframes: { shimmer: { "100%": { transform: "translateX(100%)" } } }
```
