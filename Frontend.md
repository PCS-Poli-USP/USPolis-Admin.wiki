# Frontend

The [USPolis-Admin-Frontend](https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend) repository is the SPA for managing classroom allocation, scheduling, buildings, subjects, classes, exams, reservations and related academic administration. It talks to the [USPolis-Admin-Backend](Backend) API.

There's also an end-user-facing docs site built into this repo (Vitepress, `docs/` folder) covering how to *use* USPolis Admin (getting started, allocations, admin, find-classes/exams). This wiki page is about the codebase itself, for contributors.

For local setup, see [Setup the environment](Setup-the-enviroment). For deploy, see [Deploy](Deploy).

## Stack

- **TypeScript** + **React 18**, built with **Vite** (dev server on port 3000, HTTPS locally via `certs/` when `VITE_ENVIROMENT=development`)
- **Chakra UI v2** as the primary component library, plus **MUI v7** (mainly `@mui/x-date-pickers`) — both `ChakraProvider` and MUI `ThemeProvider` wrap the app in `src/main.tsx`
- **React Router v6** for routing (`src/AppRoutes.tsx`)
- **Formik + Yup** for forms and validation
- **Axios** for HTTP, wrapped in custom hooks per resource
- **FullCalendar** for calendar/timetable views, **@tanstack/react-table** for tables
- **Yarn 4 (Berry, node-modules linker)** as package manager — use `yarn`, not `npm`/`pnpm`
- **ESLint** (flat config, typescript-eslint) + **Prettier**
- **Vitepress** for the end-user docs site (`docs/` folder, separate from the app)

## Commands

```bash
yarn install    # install deps
yarn dev        # start Vite dev server (also: yarn start)
yarn build      # production build -> ./build
yarn preview    # preview the production build
yarn lint       # eslint src/
yarn format     # prettier --write on src/
yarn docs       # vitepress dev docs (port 3001)
```

There is no configured test runner yet — `@testing-library/*`/`jest-dom` are installed but there's no `test` script or `*.test.*` files in `src/`.

Environment variables are Vite-style (`VITE_*`), loaded from `.env`/`.env.development`/`.env.production` (gitignored). See `env.example` for the required keys: `VITE_APP_NAME`, `VITE_USPOLIS_API_ENDPOINT`, `VITE_REDIRECT_URI`, `VITE_GOOGLE_AUTH_CLIENT_ID`, `VITE_ENVIROMENT`, `VITE_OVERRIDE_AUTH` (`'true'` bypasses auth in `PrivateRoute`/`RestrictedRoute`/`AdminRoute` during local dev).

## Routing & access control

`src/AppRoutes.tsx` / `src/routes/` — routes are nested and gated by a chain of layout/guard routes:
- `AxiosInterceptorRoute` — wires up the axios interceptor for the session
- `PersistLogin` — restores auth session on load
- `PrivateRoute` — requires `appContext.isAuthenticated` (or `VITE_OVERRIDE_AUTH=true`)
- `RestrictedRoute` / `AdminRoute` — additional role-based gates for staff/admin-only sections

Top-level route groups: `public/*` (no auth), authenticated `profile/*`, `oferings/*` + `dates/*` + `scheduling/*` (restricted), and `admin/*` (admin only — users, sessions, groups, buildings, courses/curriculums/subjects, institutional events, reports, feedbacks). This mirrors the backend's route tiers — see [Backend](Backend).

## Global state

Plain React Context, no Redux/Zustand, under `src/context/`:
- `AppContext` — auth state (`loggedUser`, `accessToken`, `isAuthenticated`), loading flag, logout, `isMobile` (via Chakra `useMediaQuery`)
- `MenuContext` — sidebar/menu UI state
- `FeatureGuideContext` — `react-joyride`-driven onboarding tours (`steps.tsx` per feature)

## API layer

`src/hooks/API/`, `src/services/`, `src/models/http/` — requests never call axios directly from components. The pattern per backend resource is:

1. `src/models/http/requests/<resource>.request.models.ts` and `.../responses/<resource>.response.models.ts` — typed request/response shapes matching the backend API
2. `src/hooks/API/services/use<Resource>Service.ts` — a hook returning CRUD/query functions (`get`, `getById`, `create`, `update`, `deleteById`, ...) built on `useAxiosPrivate()` (authenticated axios instance) or the plain instance from `src/services/api/axios.ts`
3. Callers (pages/components) invoke the service hook, manage their own `useState`/`useEffect` around it, and use `usePaginatedResponse<T>()` for paginated list endpoints

`src/services/auth/auth.service.ts` handles login/logout/refresh; `src/routes/axiosInterceptor.route.tsx` and `src/routes/persistLogin.route.tsx` wire token refresh into axios.

When adding a new backend resource, follow this same three-part pattern (request/response models → service hook → consuming page) rather than calling axios ad hoc.

## Pages & feature modules

Each route maps to a folder under `src/pages/<feature>/`. Larger features follow a consistent internal structure, e.g. `src/pages/classes/`:
- `<feature>.tsx` / `index.tsx` — top-level page (table + toolbar + modals)
- `Tables/` — `@tanstack/react-table` table definitions
- `<Name>Modal/` — a create/edit modal, often broken into a Formik wizard under `Steps/First`, `Steps/Second`, etc., each step having its own `.form.ts` (Yup schema + default values), `.interface.ts` (form types), and `.tsx` (fields)
- Domain validation lives in `src/utils/<feature>/<feature>.validator.ts`, reused by both frontend Yup schemas and any inline checks

"Hub" pages (`adminHub`, `oferingsHub`, `dateHub`, `schedulingHub`, `publicHub`) are landing/menu pages linking into a group of related feature pages.

## Shared building blocks

- `src/components/common/` — reusable UI, notably a form-control kit re-exported from `form/` (`Input`, `SelectInput`, `MultiSelectInput`, `CheckBox`, `ListInput`, `NumberInput`, `SwitchInput`, `RadioButton`, `TextareaInput`) meant to be used inside Formik forms; also `LoadingPage`, `EmptyPage`
- `src/components/allocation/` — shared allocation/calendar widgets used across allocation-related pages
- `src/utils/enums/` — TS enums mirroring backend enums (class types, weekdays, recurrence, conflict types, permission types, etc.) — prefer these over string literals
- `src/utils/<domain>/` — per-domain helpers and validators (mirrors the `pages/`/`hooks/` domain folders)
- `src/utils/theme.ts` — Chakra theme (`chakraTheme`, custom `uspolis.*` color tokens with light/dark semantic tokens) and MUI theme (`muiTheme`)
- `src/utils/tanstackTableHelpers/` — shared column/table helpers
- `src/models/interfaces/` — cross-cutting TS interfaces (e.g. `modalProps.ts` for the common modal open/close prop contract)

## Conventions worth following

- Path/file naming mixes `kebab.case.ts` and `camelCase` per folder depth — match the convention already used in sibling files rather than introducing a new one
- Modal components typically accept a shared `isOpen`/`onClose` contract (see `src/models/interfaces/modalProps.ts`)
- Multi-step forms always separate **schema/defaults** (`*.form.ts`), **types** (`*.interface.ts`), and **markup** (`*.tsx`) into separate files per step
- All user-facing strings are in Portuguese (pt-BR); `moment` is configured with the `pt-br` locale in both `main.tsx` and `AppRoutes.tsx`
- TypeScript is strict (`strict`, `noUnusedLocals`, `noUnusedParameters`); ESLint errors are downgraded to warnings project-wide and `vite-plugin-eslint` runs with `failOnError: false` — lint clean anyway, don't rely on the build to fail

## End-user docs site

`docs/` is a separate Vitepress site (`yarn docs` to run it locally on port 3001) documenting how to *use* the product — not the codebase. It's built in CI and deployed alongside the app to `/docs` on production. See `docs/dev/architecture.md` and `docs/dev/stack.md` in that folder for the product-level (not code-level) architecture picture.
