---
allowed-tools: Read, Edit, Write, Glob, Grep
description: Rules and patterns for generating frontend code in this project
argument-hint: [description of what to build]
---

# Frontend Generation Rules

Use these rules whenever generating or modifying frontend code in this project.

## Stack

- React 19, TypeScript, TailwindCSS v4, Vite 7
- React Router v7 (`useNavigate`, `useParams`)
- Radix UI primitives via shadcn-style components in `components/ui/`
- Lucide React for icons
- Path alias: `@/` → `src/`

---

## File & Component Conventions

- Named exports only — no default exports for components
- One component per file; filename matches the export name in kebab-case
- Pages go in `src/pages/` (auth pages under `pages/auth/`, chart pages under `pages/chart/`)
- Reusable UI primitives go in `src/components/ui/`
- Layout wrappers (headers, footers, protected routes) go in `src/components/layout/`
- Use `.tsx` for all React files

## Component Props

- Define props inline as a destructured parameter type, not a separate interface:
  ```tsx
  export const MyComponent = ({ title, onClose }: { title: string; onClose: () => void }) => { ... }
  ```
- For complex props, define a local `interface` in the same file (see `WorkflowChoiceCard`)

---

## Styling

- Use TailwindCSS utility classes exclusively — no inline styles, no CSS modules
- Use `cn()` from `@/lib/utils` to merge conditional classes:
  ```tsx
  import { cn } from "@/lib/utils"
  className={cn("base-classes", condition && "conditional-class", className)}
  ```
- Spread `className` and `...props` through when building primitive wrappers (see `@/components/ui/field.tsx`)
- Use `data-slot` attributes on primitive components to enable parent-driven styling via CSS selectors

---

## State & Refs

- Use `useState` for values that drive rendering
- Use `useRef` for values that must not trigger re-renders (e.g. retry flags)
- Ref variable names must end in `Ref` (React Compiler requirement): `retriedRef`, `inputRef`
- Never read or write `ref.current` during render — only in event handlers, effects, or async callbacks

---

## API Calls & Services

- All HTTP calls go through `@/lib/fetchClient.ts` — never use `fetch` directly in components
- Each domain has a service class in `src/services/` (e.g. `chartService`, `authService`)
- Service methods return `{ data }` on success or `{ errorMessage, statusCode? }` on failure
- Always check `fetchResult.errorMessage` before accessing `fetchResult.data`

### 401 Retry Pattern

For any authenticated request that can return 401, use `handleUnauthorized` from `@/lib/handleUnauthorized.ts`:

```ts
import { handleUnauthorized } from "@/lib/handleUnauthorized"

const retriedRef = useRef(false)

const fetchSomething = async () => {
  const fetchResult = await someService.doThing()

  if (fetchResult.errorMessage) {
    if (!retriedRef.current && fetchResult.statusCode === 401) {
      await handleUnauthorized(retriedRef, navigate, fetchSomething)
      return
    }
    // handle other errors
    return
  }
  // handle success
}
```

- `handleUnauthorized` attempts token refresh, navigates to `/login` if refresh also 401s, otherwise sets `retriedRef.current = true`, calls `cb()`, then resets it to `false`
- If `cb` requires arguments, wrap it: `() => fetchSomething(arg)`
- Never inline the interceptor logic — always use `handleUnauthorized`

---

## Forms

- Use the `Field` / `FieldGroup` / `FieldLabel` / `FieldError` / `FieldDescription` components from `@/components/ui/field.tsx` for form layouts
- Use `Input` from `@/components/ui/input.tsx` and `Button` from `@/components/ui/button.tsx`
- Controlled inputs: bind `value` + `onChange`; derive `onChange` handler inline or with a named handler
- Disable submit buttons when required fields are empty or a request is in flight

---

## Error Handling in Pages

- Maintain separate boolean state per error type: `networkError`, `serverError`, `notFoundError`, etc.
- Use a `Record<number, () => void>` map to dispatch status codes to setters:
  ```ts
  const errors: Record<number, () => void> = {
    404: () => setNotFoundError(true),
    500: () => setServerError(true),
  }
  if (fetchResult.statusCode && fetchResult.statusCode in errors) {
    errors[fetchResult.statusCode]()
  } else {
    setNetworkError(true)
  }
  ```
- Render the `<Error>` page component from `@/pages/error.tsx` for full-page errors

---

## Routing & Navigation

- Use `useNavigate()` for programmatic navigation
- Use `useParams()` to read URL params
- Protected routes are wrapped in `@/components/layout/protected-route.tsx`
- Route paths follow the pattern `/chart/:token`

---

## Icons

- Import icons from `lucide-react`
- Always pass `strokeWidth` and size as props where visual consistency matters:
  ```tsx
  <Icon strokeWidth={1.5} className="w-6 h-6" />
  ```

---

## What to Avoid

- Do not create hooks just to call a plain async function — use a regular function and pass `navigate` if needed
- Do not read refs during render
- Do not use `useEffect` for event-driven side effects; only use it for mount/lifecycle logic
- Do not add speculative abstractions — build only what the current task requires
- Do not add error handling for cases that cannot occur (trust service return types)

Arguments: $ARGUMENTS
