# Frontend Engineering AI Playbook

**Applies to:** React.js, Next.js, JavaScript, TypeScript  
**Enforcement Level:** Mandatory  
**Audience:** All frontend developers at Cogent Labs

⚠️ These standards are **not optional**. They ensure consistency, maintainability, and high-quality code across all frontend projects.  
This Playbook is also optimized for AI usage inside **Cursor** so developers get consistent outputs.

---

## 1. Folder & Architecture Rules (Repo-Specific)

- `/src/components/ui/*` → atomic UI elements only (**no business logic**).
- `/src/components/forms/*` → form UIs typed by **Zod** schemas from `/src/schemas`.
- `/src/pages/*` → page-level containers (composition only, no business logic).
- `/src/hooks/*` → logic only, **no JSX**; custom hooks prefixed with `use*`.
- `/src/services/*` → API clients only, use `axiosInstance.ts`. Never call axios in components.
- `/src/schemas/*` → Zod schemas for forms & API validation.
- `/src/types/*` → API & shared type definitions.
- `/src/utils/*` → pure helpers only (no DOM/React code).

---

## 2. JavaScript Standards

- Use `const` by default. Use `let` only when reassignment is required. `var` is **prohibited**.
- Always use **object/array destructuring**.
- **No arrow functions directly in JSX**:

  ```tsx
  // ❌ Wrong
  <button onClick={() => handleClick(id)} />;

  // ✅ Correct
  const onClickHandler = () => handleClick(id);
  <button onClick={onClickHandler} />;
  ```

* Avoid unnecessary `useCallback` / `useMemo` (use only for real performance needs).
* Prefer **default parameters** over short-circuiting.
* **Inline styles are prohibited** — use Tailwind or CSS modules.
* Avoid magic numbers/strings → extract **named constants** or **enums**.
* Use named constants for settings (timeouts, limits, etc.).

---

## 3. React Component Standards

- Only **function components** are allowed. Class components are banned.
- No anonymous exports; prefer **named functions**.
- **One component per file**. Max **300 lines** — split into subcomponents if bigger.
- Props must be destructured at the function top.
- Every component must include a **JSDoc** block for props & usage.
- Inline comments required around non-trivial business logic.
- Break complex/nested JSX into smaller subcomponents.
- Use stable unique IDs as React keys (`key={item.id}`).

---

## 4. Hooks

- Custom hooks must be prefixed with `use` (`useAuth`, `usePagination`).
- Hooks must **not** be used inside conditions or loops.
- Avoid large `useEffect` blocks; extract helpers or split into multiple effects.
- Do **not** add `useCallback`/`useMemo` just to silence linter warnings.

---

## 5. TypeScript Standards

- **No `any`**. Use `unknown` + narrowing if type is uncertain.
- Explicit return types for all exported functions/components.
- Use `interface` for object shapes (props, context).
- Use `type` for unions/intersections/utility types.
- Prefer **discriminated unions** over boolean flags for multi-state logic.
- Use `as const` to preserve literal intent (button sizes, statuses).
- Use utility types (`Pick`, `Omit`, `Partial`, `Readonly`, `Record`) to avoid repetition.

---

## 6. Rendering Strategy (React/Next.js)

- **SSR/RSC** for SEO-sensitive or public pages (landing, marketing).
- **CSR** only for highly interactive/private views (dashboards).
- **RSC** preferred for non-interactive/static blocks (FAQs, pricing).
- Fetch sensitive data only on the server; never expose secrets to client code.
- Use `<Suspense>` + streaming when supported to improve TTI.

---

## 7. Thinking in React (Design Mindset)

- **UI is a tree** → always break features into parent/child components.
- Apply the **5-Step Framework**:

  1. Break UI into component hierarchy.
  2. Build static version with props.
  3. Identify minimal, complete state.
  4. Decide where state should live.
  5. Add interactivity & derived logic.

- Good component principles: **SRP**, **composability**, **reusability**, meaningful naming.
- **Separate logic & UI** → hooks for logic, components for structure.
- Think LEGO bricks → Atoms → Molecules → Organisms → Pages.

---

## 8. Accessibility & UX

- All interactive elements must have accessible names/labels.
- Inputs must link to `<label>`; groups use `<fieldset>/<legend>`.
- Ensure keyboard navigation (focus order, escape/enter handlers).
- Images require descriptive `alt`. Avoid using `<div>` as buttons.

---

## 9. Clean Code

- **No dead or commented-out code** in PRs.
- Prefer **early returns** over nested conditionals.
- Variable names must be meaningful (`userEmail`, not `val`).
- Group imports in order:

  1. External libs
  2. Absolute imports
  3. Relative imports

---

## 10. Testing & QA

- Unit tests required for:

  - All public functions.
  - All reusable components.
  - All custom hooks.

- Use **Jest + @testing-library/react** for UI.
- All tests must pass before merging a PR.

---

## 11. CI/CD Requirements

- Every project must include a CI pipeline with:

  - Linting.
  - Tests.
  - Build checks.

- Production deployments must pass CI & be manually approved.

---

## 12. Testing Standards (Unit + Integration)

**Tooling:** Jest, @testing-library/react, @testing-library/user-event, MSW (for network), Testing Library queries by role/label, `src/tests/setupTests.ts` for global config.

### 12.1 What to Test

- **Units:** reusable components (pure UI/props), custom hooks (state/logic), pure utils.
- **Integrations:** user flows across components (form fill → submit → API → UI updates).
- **Contracts:** schema validation (Zod), API boundaries (types + mock server).

### 12.2 Rules

- Prefer **user-centric** tests (role/label/name queries); avoid testing implementation details.
- No `waitFor` abuse—use `findBy*` first for async UI.
- Don’t mock React internals. Mock **network** with **MSW** only.
- Each reusable component/hook should have a minimal test; keep tests colocated under `__tests__/`.
- Keep tests **fast** and **deterministic**; avoid real timers/network.
- Coverage target (recommended): **80% lines/branches** (raise per repo needs).

### 12.3 Project Conventions

- Setup: `src/tests/setupTests.ts` (RTL config, MSW setup if used).
- Test layout:
  - `src/components/**/__tests__/*.test.tsx`
  - `src/hooks/**/__tests__/*.test.tsx`
- Naming: `*.test.tsx` / `*.test.ts`.

### 12.4 Commands

- Run all: `npm test -- --watch=false`
- With coverage: `npm test -- --coverage`
- Single file: `npm test -- src/components/forms/__tests__/UserForm.test.tsx --watch=false`
