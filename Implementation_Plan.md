# Frontend Architecture Refactoring Plan

This plan details a comprehensive architectural refactoring of the Restaurant OS frontend. The objective is to establish a clean, production-ready foundation (improving maintainability, scalability, and code organization) **without altering the current UI, features, or workflows**.

## User Review Required

Please review the proposed architectural changes below. No user-facing functionality will change, but this involves significant internal reorganization of the codebase.

## Open Questions

Are you open to using `Zustand` (a tiny, modern state management library) to replace the current `localStorage` refresh hacks, or would you prefer a custom, zero-dependency `useSyncExternalStore` solution that wraps the existing `localStorage` logic? The plan currently proposes the zero-dependency route to minimize new packages, but Zustand is highly recommended for production apps.

---

## Proposed Changes


### 1. Folder Structure & Component Decomposition
We will introduce a more scalable feature-based folder structure. Large components (like `OrderView.tsx` and `OrderHistory.tsx`) will be broken down.

**[NEW] `src/features/`**
Create domain-specific folders to house complex logic rather than dumping everything in `src/components/`.
- `src/features/tables/` (TableGrid, etc.)
- `src/features/orders/` (OrderCart, OrderMenuGrid)
- `src/features/menu/` (MenuManager internals)
- `src/features/history/` (OrderHistory internals like DueOrders, PaidOrders)

**[MODIFY] `src/pages/`**
We will migrate page-level components here to act as routing entry points.
- `src/pages/TablesPage.tsx`
- `src/pages/OrderPage.tsx`
- `src/pages/MenuPage.tsx`
- `src/pages/HistoryPage.tsx`

---

### 2. True Routing Implementation
We will eliminate the `page` state in `Index.tsx` and utilize the already-installed `react-router-dom` to implement URL-based routing.

**[MODIFY] `src/App.tsx` & `src/pages/Index.tsx`**
- Configure `<Routes>` to point to `/tables`, `/table/:id`, `/menu`, and `/history`.
- `Index.tsx` will become the `Layout` component containing the `Sidebar` and an `<Outlet />` for the main content.

**[MODIFY] `src/components/Sidebar.tsx`**
- Refactor to use `react-router-dom`'s `<NavLink>` or `useNavigate` instead of relying on a passed-down `onChange` prop.

---

### 3. State Management & localStorage Refactoring
The 350-line `store.ts` file is monolithic and components rely on a hack (`setTick`) to force updates.

**[DELETE] `src/lib/store.ts`**
This file will be completely decomposed.

**[NEW] `src/lib/store/`**
We will break the store into smaller, domain-specific modules:
- `types.ts`: All interfaces (`MenuItem`, `TableOrder`, etc.)
- `menuStore.ts`: Menu CRUD operations.
- `orderStore.ts`: Active order logic.
- `historyStore.ts`: History and payments logic.

**[NEW] `src/hooks/useStore.ts` (Reactive Storage)**
- We will implement a custom reactive wrapper around `localStorage` (likely leveraging `useSyncExternalStore` and a custom event emitter).
- This will completely remove the need for the `refresh()` anti-pattern scattered across `TableGrid.tsx` and `OrderView.tsx`. Components will automatically re-render when the specific data they care about changes.

---

## Verification Plan

### Automated Tests
- Since there are no existing unit tests, we will verify the application compiles successfully via `npm run build` after the refactor.

### Manual Verification
We will manually verify the core workflow in the browser (`npm run dev`):
1. **Routing**: Verify that navigating between sidebar items updates the URL and browser history works.
2. **Persistence**: Verify that adding an item to a table, refreshing the page, and returning to that table retains the state.
3. **Cross-Component Reactivity**: Verify that paying an order immediately updates the "Tables" view (making the table available) without needing a hard refresh.
