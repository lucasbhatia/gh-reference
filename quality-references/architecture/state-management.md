# State Management Patterns

> Reference this file when building: apps with complex state, real-time UIs, admin panels with auth, multi-store architectures.

---

## Top Pick: Start Here

**[lobehub/lobe-chat](https://github.com/lobehub/lobe-chat)** (74.4k stars) — Zustand slice pattern at scale. The gold standard for large apps.

**[alan2207/bulletproof-react](https://github.com/alan2207/bulletproof-react)** (34.7k stars) — The philosophy. Read `docs/state-management.md` first.

---

## Rule: Split State by Type

This is the most important pattern. From bulletproof-react:

```
UI State (sidebar open, modal visible, theme)    → Zustand
Server Cache (users, posts, API data)             → React Query / Server Actions
Form State (field values, validation, dirty)      → react-hook-form / useActionState
URL State (filters, sort, pagination, search)     → useSearchParams / nuqs
```

**Never put server data in Zustand.** React Query handles caching, deduplication, background refetch, optimistic updates. Zustand is for UI state only.

---

## Repos

### [lobehub/lobe-chat](https://github.com/lobehub/lobe-chat)
**Stars**: ~74,400 | **Stack**: Next.js, TypeScript, Zustand, Ant Design, tRPC

**Go to these files:**
- `src/store/chat/slices/message/action.ts` — Slice-level actions
- `src/store/chat/slices/message/initialState.ts` — Slice initial state
- `src/store/chat/slices/message/selectors.ts` — Co-located selectors
- `src/store/session/slices/` — Modular session with sub-slices
- Wiki: `State-Management-Intro` and `Folder-Structure`

**What to replicate:**
- **Slice pattern at scale** — each store has `slices/` with `action.ts`, `initialState.ts`, `selectors.ts`, `reducers.ts`
- **Selector composition** — selectors co-located with slices, composed for derived state
- **Fractal architecture** — store mirrors feature structure
- **Action/reducer separation** — Redux-like predictability within Zustand

**Inline pattern — Zustand slice architecture:**
```tsx
// Store structure for a large app:
// src/store/
//   chat/
//     slices/
//       message/
//         action.ts
//         initialState.ts
//         selectors.ts
//       topic/
//         action.ts
//         initialState.ts
//         selectors.ts
//     store.ts        ← combines slices
//   session/
//     slices/...
//     store.ts

// --- slices/message/initialState.ts ---
export interface MessageSlice {
  messages: Message[];
  isLoading: boolean;
  activeMessageId: string | null;
}

export const initialMessageState: MessageSlice = {
  messages: [],
  isLoading: false,
  activeMessageId: null,
};

// --- slices/message/action.ts ---
import { StateCreator } from "zustand";

export interface MessageActions {
  sendMessage: (content: string) => Promise<void>;
  deleteMessage: (id: string) => void;
  setActiveMessage: (id: string | null) => void;
}

export const createMessageSlice: StateCreator<
  ChatStore,  // full store type
  [],
  [],
  MessageSlice & MessageActions
> = (set, get) => ({
  ...initialMessageState,

  sendMessage: async (content) => {
    set({ isLoading: true });
    const message = await api.sendMessage(content);
    set(state => ({
      messages: [...state.messages, message],
      isLoading: false,
    }));
  },

  deleteMessage: (id) => {
    set(state => ({
      messages: state.messages.filter(m => m.id !== id),
    }));
  },

  setActiveMessage: (id) => set({ activeMessageId: id }),
});

// --- slices/message/selectors.ts ---
export const messageSelectors = {
  activeMessage: (state: ChatStore) =>
    state.messages.find(m => m.id === state.activeMessageId),

  unreadCount: (state: ChatStore) =>
    state.messages.filter(m => !m.read).length,

  // Composed selector:
  activeMessageWithTopic: (state: ChatStore) => {
    const message = messageSelectors.activeMessage(state);
    const topic = topicSelectors.byId(state, message?.topicId);
    return { message, topic };
  },
};

// --- store.ts ---
import { create } from "zustand";

type ChatStore = MessageSlice & MessageActions & TopicSlice & TopicActions;

export const useChatStore = create<ChatStore>()((...a) => ({
  ...createMessageSlice(...a),
  ...createTopicSlice(...a),
}));

// Usage in components:
const messages = useChatStore(state => state.messages);
const sendMessage = useChatStore(state => state.sendMessage);
const activeMessage = useChatStore(messageSelectors.activeMessage);
```

---

### [alan2207/bulletproof-react](https://github.com/alan2207/bulletproof-react)
**Stars**: ~34,700 | **Stack**: React, TypeScript, Zustand, React Query

**Go to these files:**
- `docs/state-management.md` — State categorization framework
- `src/features/{feature}/api/` — React Query hooks per feature
- `src/stores/` — Global UI state only

**Key insight:** State management is about choosing the RIGHT TOOL for each type of state, not putting everything in one place.

---

### [d3george/slash-admin](https://github.com/d3george/slash-admin) *(Hidden Gem)*
**Stars**: ~2,965 | **Stack**: React 19, Vite, Zustand, React Query, MSW

**What to replicate:**
- Clean Zustand + React Query split in practice
- RBAC (role-based access control) managed in Zustand
- MSW mocks so the entire app runs without a backend

---

### [pmndrs/zustand](https://github.com/pmndrs/zustand)
**Stars**: ~57,500 | **Stack**: React, TypeScript

**Go to these files:**
- `docs/guides/slices-pattern.md` — Canonical slice composition
- `docs/guides/typescript.md` — Type-safe store creation
- `docs/integrations/persisting-store-data.md` — Persistence middleware
- `docs/guides/testing.md` — Mocking and resetting in tests

---

### [udecode/zustand-x](https://github.com/udecode/zustand-x) *(Hidden Gem)*
**Stars**: ~458 | **Stack**: TypeScript, Zustand

**What to replicate:**
- Store factory — `createStore()` auto-generates typed getters, setters, hooks
- Zero boilerplate selectors
- Small enough to copy into your own `lib/store.ts`

**When to use:** When you have 3+ stores and boilerplate is repetitive.

---

## Quick Pattern: Simple Zustand Store (for small apps)

```tsx
// For apps with 1-3 stores, skip slices. Keep it simple:
import { create } from "zustand";
import { persist } from "zustand/middleware";

interface UIStore {
  sidebarOpen: boolean;
  theme: "light" | "dark" | "system";
  toggleSidebar: () => void;
  setTheme: (theme: "light" | "dark" | "system") => void;
}

export const useUIStore = create<UIStore>()(
  persist(
    (set) => ({
      sidebarOpen: true,
      theme: "system",
      toggleSidebar: () => set(s => ({ sidebarOpen: !s.sidebarOpen })),
      setTheme: (theme) => set({ theme }),
    }),
    { name: "ui-store" }  // persists to localStorage
  )
);
```
