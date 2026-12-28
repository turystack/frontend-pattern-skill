# Routes & App Shell

**Concept.** The route is the sole owner of the router: it declares `Route`, validates search params and translates navigation into callbacks. The page is thin — it extracts router state, wires callbacks and renders business components; data never travels through a loader, always through the SDK hooks inside the components.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · React ·
> TanStack · @turystack. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-frontend-pattern` › *How
> a section is written*.

## In this file

- [🌐 Generic pattern (portable — stack-independent)](#generic-pattern-portable-stack-independent)
  - [Invariants (the law the gates enforce)](#invariants-the-law-the-gates-enforce)
- [Governed by the constitution](#governed-by-the-constitution)
- [🛠️ Project-specific (TypeScript · React · TanStack · @turystack)](#project-specific-typescript-react-tanstack-turystack)
  - [✅ How to do it](#how-to-do-it)
- [App shell and providers](#app-shell-and-providers)
  - [❌ Never do](#never-do)

**Rules defined here:** `RTE-1` · `RTE-2` · `RTE-3` · `RTE-4` · `RTE-6` · `RTE-7` · `RTE-8` · `RTE-9` · `RTE-10` · `RTE-11` · `RTE-L1` — the law itself is the *Invariants* table below; every ❌ item cites the id it violates.

**Retired ids:** `RTE-5` — retired, not renumbered. A review or commit citing
one points at a rule that no longer exists; the number is never reused.

---

## 🌐 Generic pattern (portable — stack-independent)

**RTE-1 — the route is the sole owner of the router.** Only the route file declares the route object and reads router state (search params, path params, navigation). Business components receive plain values and callbacks — they do not even know the router exists, and that is why the same toolbar/list mounts under different routes. **[RTE-1]**

**RTE-2 — declarative tree; generated artifact untouchable.** Routes are born from the router's canonical file structure (global root, pathless layouts, dynamic segments); the artifact derived from the tree is tool-generated and never hand-edited. **[RTE-2]**

**ARC-DEL-8 — what lives in the URL is not a matter of taste.** Before deciding where a piece of state lives, answer: *if the user copies the URL and sends it to a colleague, does the colleague need to see the same thing?* If yes, the state belongs to the address — filter, search, sorting, page/cursor, tab, open record, date range. If no, it belongs to the process and must die with it — hover, focus, open menu, unsent draft, scroll position. A long form's draft puts only its key there (`FRM-16`). Keeping address state in `useState` breaks the back button, the shared link and refresh all at once, and none of the three comes back by adding more code to the component. On native the address is the navigation state: the same question decides what a deep link must reach and what state restoration must bring back after the system killed the app — the stack, the tab, the filter, the open record — and what dies with the process. **[ARC-DEL-8]**

**RTE-3 — the search is validated in the route, and a list's goes through the shared codec.** Every search param goes through validation in the route. When the page mirrors a backend list endpoint (filter, sort, page), the route parses with the list grammar's own codec — the same rules the API parses with, not the generated SDK schema, which carries the shape and drops the rules (`ARC-CTR-8`, 17-list-filters.md). An inline schema in the route is reserved for purely UI params (e.g. a `tab`) with no backend counterpart. **[RTE-3]**

**RTE-4 — no loader for data.** The route does not preload business data; components fetch on mount via SDK hooks and render their own states (skeleton until it resolves — see 02-sdk.md and 07-ui-states-and-feedback.md). **[RTE-4]**

**ARC-DEL-1 — thin page: the route is a delivery boundary.** The page component does three things: extracts router state, wires callbacks (`handle*` → navigation), renders business components. Zero inline domain markup — if the page goes past 2–3 structural elements, extract a component (see 03-components-client-state.md). A route orchestrates, it does not present. **[ARC-DEL-1]**

**RTE-6 — the search goes down whole.** When a component consumes the same shape returned by the route's search, pass the complete object (`params={search}`, `value={search}`) — never rebuild an identical object field by field. **[RTE-6]**

**ARC-DEL-9 — a resource opened over the page lives in the address.** Any page that opens a sheet/modal/detail panel for one record keeps that record's identity in the address, and the surface derives from the address — never from a local boolean fed by the click. Opening is navigation, closing is navigation. Entering with the identity already present rebuilds the surface without a click; an identity that does not resolve is a decided outcome, never a blank overlay. **[ARC-DEL-9]**

**RTE-9 — `resourceId` + a deep-link component, on every page with an overlay.** The identity of the record an overlay shows lives in the address — the URL's search on the web, the navigation state on native (the sheet's item, the pushed path), restorable by a deep link — and the surface is a function of it. On the web the route's search schema declares the optional key `resourceId`; the page reads it and passes it down, and the feature exposes a `{Entity}DeepLink` component that resolves the id and opens the surface. It reacts to the key **declaratively** — the fetch is enabled by the presence of `resourceId` and `open` derives from the same value; no `useEffect` ever opens a surface. Opening emits `onOpen(resource)` → the route navigates adding `resourceId`; closing emits `onClose` → the route navigates removing it. The overlay's `open` is derived (`open={resourceId === entity.id}`), never a `useState` the click sets — two sources for one fact drift on the first back button. Resolution failure follows the outcomes (see 07-ui-states-and-feedback.md): pending → the overlay opens in loading; `not_found` (including another organization's record, which the backend answers 404) and denied → a stated reason with the way back to the collection, never a retry; never a blank sheet. On native the twin is a screen whose sheet item or pushed path carries the id: the screen observes the by-id query and presents from that state, never from a flag the tap set. **[RTE-9]**

**RTE-7 — authentication is decided once, at the boundary of the authenticated tree, and comes back to where the person was going.** A signed-out load is sent to sign-in by the one boundary that wraps the authenticated pages — never by a child component. The trip **carries the return path**: the full address the person asked for (path and search, so the filter and the open record survive), and after sign-in they land there, not on the home page. Only a path of the same app is honoured, so the return path is never an open redirect. On native the boundary is the root view: signed out, it shows the app's own sign-in screens — never the web's, never a browser — and a deep link that arrived signed out is kept and opened once the session exists. **An app is private or public, and it is decided when it is created.** A private app wraps everything: no session, no screen. A public app has an open tree, which renders signed out and asks for nothing, beside the authenticated one; the boundary wraps only the second, and an action of the open tree that needs a person sends them to sign in and brings them back to it. Denial by **permission** is not this law — it lives in 12-security-permissions.md. **[RTE-7]**

**RTE-8 — an authenticated page renders the `Page` wrapper.** Every page in the authenticated group mounts the standard chrome: a header that shows **breadcrumbs or a back link** — the project's design (Figma) picks one, and the whole app uses that one; a top-level page reached from the navigation (Dashboard, a section's index) needs neither —, title/description in a vertical group and actions on the right; optional toolbar for filters; content area. On native the header is the navigation stack's own: the system back button and title, never a back button drawn by hand; content and a footer call to action respect the safe areas, so the primary action sits above the home indicator and is never under it. Product consistency is not optional per page. **[RTE-8]**

**RTE-10 — a page is not a component: it is composed in its route.** The route file builds the page by composing the feature's pieces — `routes/_app/profile.tsx` mounts `Page` with `UserNameSetting`, `UserTimeZoneSetting`, `UserPasswordSetting` — and is the one that reads the router (`RTE-1`). `features/` holds only pieces another page could mount. A `ProfileScreen` the route only forwards to (`component: ProfileScreen`) is a second page file: the route says nothing, and the screen cannot be reused because it is the whole page. **[RTE-10]**

**RTE-11 — a notification or a link opens the resource's deep link, by id.** A push notification, an e-mail link, a universal link (iOS) or an App Link (Android) opens the same address the web would show — the record, in its context (`ARC-DEL-9`) — never the home screen with a toast saying "something changed". Its payload carries identifiers and a kind, and the screen reads the record through the SDK once it opens, with the session and permission checks every entry gets. An id that no longer resolves is the `not_found` outcome, not a crash or a blank screen. **[RTE-11]**

**RTE-L1 — named `Route` export; default export banned.** The tree generator consumes the named export — a default export breaks the convention and exists in no file of the app. **[RTE-L1]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| RTE-1 | Only the route file declares `Route` and reads search/params/navigate; components receive values + callbacks | Only the screen holds the navigation path and reads a deep link's parameters; views take values and closures | constitutional | `biome:noRestrictedImports` | Scenarios 1–4 / ❌ |
| RTE-2 | Route tree declarative by file; `routeTree.gen.ts` generated, never edited | Destinations declared once, typed: a `NavigationStack` path enum · a Navigation Compose graph | constitutional | `gate:generated-untouched` | Scenarios 2–3 / ❌ |
| RTE-3 | Search validated in the route; a list route parses with the query-dsl codec (`fromSearchParameters`, `LST-1`); inline only for a UI-local param | A deep link's parameters parsed and typed once, at the screen | constitutional | `gate:search-schema` · `gate:list-search-codec` | Scenarios 1, 4 / ❌ |
| RTE-4 | No `loader`/`useLoaderData` for data; components fetch via SDK hooks | No data preloaded by navigation: the screen observes its query (`.task { await query.observe() }` · `collectAsState`) | constitutional | `grit:no-route-loader-data` | Scenario 2 / ❌ |
| RTE-6 | Search goes down whole (`params={search}`); never rebuilt field by field | Same: the screen hands its parameters down whole | constitutional | `manual` | Scenario 1 / ❌ |
| RTE-7 | Authentication decided once, at the boundary of the authenticated tree (`AuthProvider` at the root), never in a child; the sign-in trip carries the return path (path + search, same-app only) and lands there | Decided once at the root view: signed out → the app's own sign-in screens, never a browser; a deep link that arrived signed out opens after sign-in. Both: a private app wraps every page, a public one only its authenticated tree | constitutional | `gate:auth-gate-placement` | Scenario 3 / ❌ |
| RTE-8 | An `_app` page renders `Page` (`Page.Header` with breadcrumbs **or** a back link — one of the two, chosen by the design and consistent across the app; a top-level page needs neither —, `Page.Toolbar` optional, `Page.Content`) | A screen renders native-ui's `TuryPage` (title, toolbar, content) inside the navigation stack: the system back button, never a drawn one; a footer action above the home indicator (safe area) | constitutional | `manual` | Scenarios 1–2, 4 / ❌ |
| RTE-9 | A page with an overlay declares `resourceId` in the search and mounts `{Entity}DeepLink`; `open` derived from the search, open/close via `navigate`; an id that does not resolve is `not_found` with the way back | An overlay's resource id lives in the navigation state (the sheet's item, the path), so a deep link reopens it; the sheet presents from that state, never a tap's flag | constitutional | `manual` | Scenario 5 / ❌ |
| RTE-10 | The page is composed in the route file from the feature's reusable pieces; no `*-screen` in `features/` | Same: the screen composes the feature's pieces; no `*Screen` inside `Features/` · `features` | constitutional | `gate:no-feature-screen` | Mechanisms / ❌ |
| RTE-11 | A notification or e-mail link opens the resource's deep link; its payload carries ids and a kind, and the screen fetches the record by id | Same through a universal link (iOS) · App Link (Android) and the push payload; the screen fetches by id after the session check | constitutional | `manual` | ❌ |
| RTE-L1 | Named `Route` export; default export banned | web only | stack lint | `gate:no-default-export-route` | ❌ |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows in this section is how the Turystack frontend expresses them.

| ID | Law | How this stack expresses it | Mobile (iOS · Android) |
|---|---|---|---|
| `ARC-DEL-1` | A delivery boundary is thin: it translates, validates shape, delegates. | the route reads params/search, wires callbacks to navigation and renders components; no hook but the router's, no markup, no `try` (`gate:thin-route`) | the screen reads its parameters, wires events to navigation and composes views; no logic |
| `ARC-DEL-8` | State that survives a reload, a link or history lives in the address. | filters, pagination and tab selection live in the search, not in `useState` | filters, page, tab and open record live in the navigation state, restorable by a deep link and by state restoration (`SceneStorage` · `rememberSaveable`) |
| `ARC-DEL-9` | The identity of a resource opened over the page lives in the address and rebuilds the surface on entry (`RTE-9`). | `resourceId` in the search plus `{Entity}DeepLink` rebuilds the overlay on entry (`RTE-9`) | the resource id in the navigation state rebuilds the sheet on entry |
| `ARC-CTR-1` | The contract is the single source — the search schema derives from it (`RTE-3`). | the list's shape mirrors the endpoint's params; the SDK types the hook call (`RTE-3`, `LST-3`) | the screen's parameters typed by the generated client |
| `ARC-CTR-8` | One list grammar at every edge (`RTE-3`). | `validateSearch` runs the query-dsl codec; the toolbar writes with its serializers (`LST-1`, `LST-2`) | the generated client writes the list's wire |
| `ARC-SEC-2` | The backend revalidates; the route gate is experience (`RTE-7`). | `beforeLoad` shapes the experience; the backend `403` is the protection (`RTE-7`) | the root view's gate is experience; the `403` is the protection |

The route is a delivery boundary like a controller or a handler: it receives an
envelope (path, search, fragment), validates shape, extracts values and
delegates. `RTE-1` through `RTE-8` are **how this stack writes that** — which
file declares the route, where the schema comes from, where the gate sits.

---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated. **Never copy a comment into real code**: feature, route and screen code carries none, and doc comments live only on reusable code (`STR-12`).

**Mechanisms per rule (TanStack Router):**

- **RTE-1** — `export const Route = createFileRoute('...')({...})` exists only in `src/routes/`. `Route.useSearch()`, `Route.useParams()`, `Route.useNavigate()` and `useRouter()` are called only inside the route's `component:`; no component/hook/layout imports `Route` from a route file (see 03-components-client-state.md).
- **RTE-2** — the TanStack Router plugin in Vite generates `src/routeTree.gen.ts` from `src/routes/` — never edit it, never commit it dirty. Files/folders in kebab-case; a dynamic segment is `$param`; a pathless layout carries the `_` prefix (`_app.tsx`); `__root.tsx` is the global root — it mounts the `Provider` from `@turystack/react-ui` (single mount) and the root `Outlet`.
- **Initial scaffold** — `__root.tsx` renders `<RootLayout><Outlet /></RootLayout>`
  and hands `RootError` to `errorComponent`; both live in `layouts/root-layout/`,
  which reads every value the providers need. Each page the scaffold ships is
  composed in its route from reusable pieces (`routes/_app/profile.tsx` mounts
  `UserNameSetting`, `UserTimeZoneSetting`… from `@acme/web-ui`, fed by the
  app's `features/account/`), never a
  `features/*/components/*-screen` the route forwards to (`RTE-10`).
  `gate:thin-route` fails a route that calls a hook other than the router's,
  renders an intrinsic element or catches with `try`.
- **RTE-3** — a list route: `validateSearch: (raw: Record<string, string>) => Object.fromEntries(toSearchParameters(usersQuery, fromSearchParameters(usersQuery, raw)))`, with `usersQuery` the feature's shape built from `@turystack/query-dsl` schemas (`LST-1`, `LST-3`; the router's flat-text `parseSearch`/`stringifySearch` are in 17-list-filters.md). The search is the canonical wire — what the list hook sends. Inline Zod in the route only for UI-local params (`tab`, open panel).
- **RTE-4** — no `loader:`/`useLoaderData`. The business component calls the TanStack Query hook from `~sdk` (`useListUsers`, `useGetUser`) and handles its own states (see 07-ui-states-and-feedback.md).
- **ARC-DEL-1** — the `component:` extracts (`Route.useSearch/useParams`), wires (`handleSelect` → `navigate`), renders (`<UserList />`). Domain markup lives in `features/{feature}/components/`; the route imports only `@/features/{feature}`.
- **RTE-10** — the page in its route:

```tsx
// src/routes/_app/profile.tsx
export const Route = createFileRoute('/_app/profile')({
  component: ProfilePage,
})

function ProfilePage() {
  return (
    <Page>
      <Page.Content>
        <UserNameSetting />
        <UserTimeZoneSetting />
        <UserPasswordSetting />
      </Page.Content>
    </Page>
  )
}
```

  It carries no unit test: `e2e/profile.e2e.test.ts`, at the app's root beside `src/`, proves it (`TST-9`).
- **RTE-6** — a toolbar and a list that consume the search shape receive the complete object: `value={search}` / `params={search}` (the toolbar's full contract — see 06-data-surfaces.md).
- **RTE-7** — the boundary is `<AuthProvider client="console">` of `@acme/oauth-clients`, mounted once in `layouts/root-layout/`: it reads the session's expiry synchronously before the first paint and, signed out, begins the PKCE sign-in in `apps/auth`. It remembers `returnTo` — the page's own `location.pathname` and `location.search`, read from the address itself and never from a query parameter someone could forge — in session storage beside the PKCE verifier and, after the exchange, replaces the history entry with it; when nothing was remembered it lands on `/`. The app writes no gate of its own, no `/login` route and no `auth/` folder (see 01-project-structure.md). Denial by permission uses `hasPermissions` in the specific route's `beforeLoad` — see 12-security-permissions.md.
- **ARC-DEL-9 / RTE-9** — the UI-local key joins the list's shape as a plain field: `{ ...usersQuery, resourceId: z.string().optional() }` — the codec writes a plain string field back as is, so one `validateSearch` covers both (`RTE-3`). The route wires `handleOpenUser` → `navigate({ search: { ...search, resourceId: user.user_id } })` and `handleCloseUser` → `navigate({ search: { ...search, resourceId: undefined } })`; both go through the whole object (`RTE-6`). The `{Entity}DeepLink` lives in `features/{feature}/components/{entity}-deep-link/` and holds the SDK query with `enabled: Boolean(resourceId)` — TanStack Query itself is the first-render mechanism, so there is no `useEffect`, no `useRef` and no mount flag anywhere in the path. Because entry by address can happen with the record outside the loaded page, the deep-link surface **always fetches by id** (`TBL-6`).
- **RTE-8** — `Page` ships in `@turystack/react-ui`; the app composes it and never redefines it in `src/ui/`. `Page.Header` takes `title`, `description`, `action`, `eyebrow` (small line above the title), `badge` (inline after the title), `icon` **or** `media` (a large Avatar — never both), and `breadcrumbs` **or** `back={{ href, label }}` (the parent link above the title; `onClick` in place of `href` renders a button) — the types make each pair mutually exclusive; its arrangement is fixed, so it is the only part with props; `Page.Toolbar` for filters and `Page.Content` for the body take children. In a generated project the app never writes `Page.Header` itself: every page title is `ApplicationPageHeader` of `packages/web-ui`, whose `icon` is required — the icon of the page's rail item, a detail page the one of its list (ux-pattern D19) — and every list body is `ApplicationList`, which sets the toolbar over the rows one page rhythm apart, under the title or inside a tab (D18); both are gated in the CLI's `web-laws`. Every `_app` route renders its page through `ApplicationPage` of `packages/web-ui` — `Layout.Content maxWidth="lg"` + `Page` — so a detail sits at the same left edge and width as its list (ux-pattern D6); no route writes `Layout.Content` or `Page` itself. Every link react-ui renders (`back.href`, breadcrumbs, `Button`/`Card` `href`) follows the router: the root layout hands TanStack Router's `router.navigate({ href })` to `TuryProvider` as `navigation`, so a plain click on an app address is a client navigation and never a document load, while a modified click, a new tab or an outside address stays the browser's (ux-pattern D21); a raw `<a>` in a screen is the finding. Whether the app's pages carry `breadcrumbs` or a back link is the design's decision, taken once for the app; a page that uses the other one is the finding, not the choice itself.
- **RTE-L1** — the tree generator resolves the named `Route` export; a default export does not exist in the app.

**Tree structure:**

```
src/
  routeTree.gen.ts            # generated by the plugin — never edit
  routes/
    __root.tsx                # global root: Provider (single mount), root Outlet — RootLayout mounts <AuthProvider> (RTE-7)
    _app.tsx                  # pathless layout — DefaultLayout (no gate of its own: sign-in lives only in apps/auth)
    _app/
      index.tsx               # → /  (Dashboard — top level: no breadcrumbs, no back link)
      users.tsx               # → /users
      users/
        $userId.tsx           # → /users/$userId
```

### ✅ How to do it

**Scenario 1 — list page with SDK search:** `[RTE-1, RTE-3, ARC-DEL-1, RTE-6, RTE-8]`
```tsx
// src/routes/_app/users.tsx — the route extracts, wires and renders; zero inline domain
import { createFileRoute } from '@tanstack/react-router'

import { fromSearchParameters, toSearchParameters } from '@turystack/query-dsl'

import type { User } from '@/~sdk/types/user'
import { UserList } from '@/features/users/components/user-list/user-list'
import { UsersToolbar } from '@/features/users/components/users-toolbar/users-toolbar'
import { usersQuery } from '@/features/users/support/users/users.query'
import { Page } from '@turystack/react-ui'

export const Route = createFileRoute('/_app/users')({
  component: UsersPage,
  // the list's codec — the API's rules, kept as the canonical wire
  validateSearch: (raw: Record<string, string>) =>
    Object.fromEntries(toSearchParameters(usersQuery, fromSearchParameters(usersQuery, raw))),
})

function UsersPage() {
  const search = Route.useSearch()
  const navigate = Route.useNavigate()

  function handleSearchChange(nextSearch: typeof search) {
    navigate({ search: nextSearch })
  }

  function handleSelect(user: User) {
    navigate({ params: { userId: user.user_id }, to: '/users/$userId' })
  }

  return (
    <Page>
      {/* a top-level page reached from the navigation carries no breadcrumbs and no back link */}
      <Page.Header description="Manage access and profiles." title="Users" />
      <Page.Toolbar>
        {/* the search goes down whole — the toolbar does not know Route exists */}
        <UsersToolbar onSearchChange={handleSearchChange} value={search} />
      </Page.Toolbar>
      <Page.Content>
        <UserList onSelect={handleSelect} params={search} />
      </Page.Content>
    </Page>
  )
}
```

The components see plain values and callbacks (`onSearchChange`, `onSelect`) — the same `UsersToolbar` mounts under another route with a different navigation target.

**Scenario 2 — detail page with `$param`:** `[RTE-1, RTE-2, RTE-4, ARC-DEL-1, RTE-8]`
```tsx
// src/routes/_app/users/$userId.tsx — the route hands over the param; the component fetches via SDK
import { createFileRoute } from '@tanstack/react-router'

import { UserDetail } from '@/features/users/components/user-detail/user-detail'
import { Page } from '@turystack/react-ui'

export const Route = createFileRoute('/_app/users/$userId')({
  component: UserDetailPage,
})

function UserDetailPage() {
  const { userId } = Route.useParams()

  return (
    <Page>
      <Page.Header
        breadcrumbs={[{ href: '/users', label: 'Users' }, { label: 'Details' }]}
        title="User details"
      />
      <Page.Content>
        {/* no loader — UserDetail calls useGetUser({ user_id: userId }) from ~sdk
            and handles its own loading/empty/error (see 07-ui-states-and-feedback.md) */}
        <UserDetail userId={userId} />
      </Page.Content>
    </Page>
  )
}
```

**Scenario 3 — the authenticated boundary and the shell under it:** `[RTE-2, RTE-7]`
```tsx
// src/layouts/root-layout/root-layout.tsx — the one boundary: AuthProvider decides before the first paint
import { AuthProvider } from '@acme/oauth-clients/react'

export function RootLayout({ children }: RootLayoutProps) {
  return (
    // signed out → the PKCE sign-in in apps/auth, remembering returnTo
    // (path + search); after the exchange the person lands back on it
    <AuthProvider client="console">{children}</AuthProvider>
  )
}
```
```tsx
// src/routes/_app.tsx — pathless: the shell only; there is no gate to write here
import { createFileRoute, Outlet, useRouterState } from '@tanstack/react-router'

import { DefaultLayout } from '@/layouts/default-layout/default-layout'

export const Route = createFileRoute('/_app')({
  component: AppShell,
})

function AppShell() {
  // The route reads the router; the shell only gets a boolean.
  // `isLoading` is true while a navigation's `beforeLoad`/loaders are pending,
  // and during `router.invalidate()`. A stale match refreshing in the
  // background does not flip it. Loads under 200ms show no bar.
  const loading = useRouterState({ select: (state) => state.isLoading })

  return (
    <DefaultLayout loading={loading}>
      <Outlet />
    </DefaultLayout>
  )
}
```

A link to `/orders?status=late&resourceId=o_7` opened signed out comes back to
`/orders?status=late&resourceId=o_7` after sign-in — the sheet open, the filter
kept. The native twin: the root view, signed out, shows the app's own sign-in screens,
holds the universal link that launched the app, and pushes it once the session
exists (`RTE-11`).

**Scenario 4 — UI-local search param (the only exception to the SDK schema):** `[RTE-3, RTE-8]`
```tsx
// src/routes/_app/settings.tsx — `tab` does not exist in the backend: inline Zod is allowed
import { createFileRoute } from '@tanstack/react-router'
import { z } from 'zod'

import { SettingsTabs } from '@/features/settings/components/settings-tabs/settings-tabs'
import { Page } from '@turystack/react-ui'

const settingsSearchSchema = z.object({
  tab: z.enum(['profile', 'notifications']).catch('profile'),
})

export const Route = createFileRoute('/_app/settings')({
  component: SettingsPage,
  validateSearch: (raw) => settingsSearchSchema.parse(raw),
})

function SettingsPage() {
  const { tab } = Route.useSearch()
  const navigate = Route.useNavigate()

  function handleTabChange(nextTab: 'profile' | 'notifications') {
    navigate({ search: { tab: nextTab } })
  }

  return (
    <Page>
      <Page.Header title="Settings" />
      <Page.Content>
        <SettingsTabs onTabChange={handleTabChange} tab={tab} />
      </Page.Content>
    </Page>
  )
}
```

**Scenario 5 — list page with a deep-linked sheet:** `[ARC-DEL-9, RTE-9, RTE-3, RTE-6, ARC-DEL-1]`
```tsx
// src/routes/_app/users.tsx — resourceId joins the list's shape; open/close are navigation
import { createFileRoute } from '@tanstack/react-router'
import { fromSearchParameters, toSearchParameters } from '@turystack/query-dsl'
import { z } from 'zod'

import type { User } from '@/~sdk/types/user'
import { UserDeepLink } from '@/features/users/components/user-deep-link/user-deep-link'
import { UserList } from '@/features/users/components/user-list/user-list'
import { UsersToolbar } from '@/features/users/components/users-toolbar/users-toolbar'
import { usersQuery } from '@/features/users/support/users/users.query'
import { Page } from '@turystack/react-ui'

const usersSearch = {
  ...usersQuery,
  resourceId: z.string().optional(), // UI-local key beside the list's own
}

export const Route = createFileRoute('/_app/users')({
  component: UsersPage,
  validateSearch: (raw: Record<string, string>) =>
    Object.fromEntries(toSearchParameters(usersSearch, fromSearchParameters(usersSearch, raw))),
})

function UsersPage() {
  const search = Route.useSearch()
  const navigate = Route.useNavigate()

  function handleSelect(user: User) {
    navigate({ search: { ...search, resourceId: user.user_id } }) // opening IS navigation
  }

  function handleClose() {
    navigate({ search: { ...search, resourceId: undefined } }) // closing IS navigation
  }

  return (
    <Page>
      <Page.Header title="Users" />
      <Page.Content>
        <UserList onSelect={handleSelect} params={search} />
        {/* the sheet is not rendered by the row: it is a function of the address */}
        <UserDeepLink onClose={handleClose} resourceId={search.resourceId} />
      </Page.Content>
    </Page>
  )
}
```
```tsx
// src/features/users/components/user-deep-link/user-deep-link.types.ts
export type UserDeepLinkProps = {
  resourceId?: string
  onClose: () => void
}
```
```tsx
// src/features/users/components/user-deep-link/user-deep-link.tsx
import { useDataOutcome } from '@turystack/react-hooks'

import { useGetUser } from '@/~sdk/user/get-user'

import { UserDetailsSheet } from '@/features/users/components/user-details-sheet/user-details-sheet'

import type { UserDeepLinkProps } from './user-deep-link.types'

export function UserDeepLink({ onClose, resourceId }: UserDeepLinkProps) {
  // the read waits while the id is undefined. No useEffect, no mount flag;
  // one outcome — an id that does not exist lands as not_found, not as an error
  const query = useGetUser({ user_id: resourceId })
  const outcome = useDataOutcome({ query })

  function handleChange(open: boolean) {
    if (!open) {
      onClose() // the sheet never closes itself: it asks the route to navigate
    }
  }

  return (
    // open DERIVES from the address — there is no local boolean to drift
    <UserDetailsSheet onChange={handleChange} open={Boolean(resourceId)} outcome={outcome} />
  )
}
```

A link to `/users?status=active&resourceId=u_42` opens the filtered list **with
the sheet open**, for whoever receives it. Back closes the sheet, F5 keeps it,
and neither behavior needed a line of code — both fall out of the address being
the only source.

## App shell and providers

- The global provider is registered once at the root.
- The authenticated/public boundary is expressed by the router tree.
- Guard and redirect belong to the boundary (`AuthProvider`) and the route, not to the visual shell.
- A navigation still pending after 200 ms shows the shell's top loading bar;
  under 200 ms nothing shows. Native has no shell bar: the pushed screen
  appears at once and paints its own pending state (`UST-2`) only past the same
  200 ms — never a blocking spinner held before the push.
- `layouts/` is mandatory and builds the product shells by composing the Layout
  primitives from `react-ui`.
- The shell is selected in pathless/root routes.
- The shell receives slots/children and composes navigation, header and content;
  it does not fetch feature data nor decide resource permission.
- The root error boundary covers the tree; smaller boundaries exist when a
  subtree has recovery of its own.

```tsx
// src/layouts/default-layout/default-layout.tsx
import { Layout } from '@turystack/react-ui'

import type { DefaultLayoutProps } from './default-layout.types'

export function DefaultLayout({ children, loading = false }: DefaultLayoutProps) {
  return (
    <Layout.Sidebar.Provider>
      <Layout.Sidebar collapsible="icon">
        <Layout.Sidebar.Header>
          {/* the toggle belongs to the rail, never to the page header */}
          <Layout.Sidebar.Brand action={<Layout.Sidebar.Trigger />}>
            {productName}
          </Layout.Sidebar.Brand>
        </Layout.Sidebar.Header>
        {/* product navigation */}
      </Layout.Sidebar>

      {/* No flag: beside a rail the shell reads the sidebar context and
          becomes the content pane itself. Layout.Main is the only <main>.
          `padding` is the step the header, content and footer share. */}
      {/* `loadingBar` absent = no bar; `{ loading }` = on, idle while false.
          Beside the rail it sits on the content pane's top edge. */}
      <Layout loadingBar={{ loading }} padding="md">
        <Layout.Header bordered />
        <Layout.Main>
          <Layout.Content>{children}</Layout.Content>
        </Layout.Main>
      </Layout>
    </Layout.Sidebar.Provider>
  )
}
```

### ❌ Never do

```tsx
// ❌ [RTE-10] a screen in features/ that the route only forwards to
// src/features/profile/components/profile-screen/profile-screen.tsx
export const Route = createFileRoute('/_app/profile')({
  component: ProfileScreen,
})
```

```tsx
// ❌ [RTE-1] a component reaching for the router — banned outside the route file
// src/features/users/components/users-toolbar/users-toolbar.tsx
import { Route } from '@/routes/_app/users'

export function UsersToolbar() {
  const search = Route.useSearch()
  const navigate = Route.useNavigate()
}
```

```tsx
// ❌ [RTE-4] loader/useLoaderData for business data (data comes from the ~sdk hooks)
export const Route = createFileRoute('/_app/users')({
  loader: () => api.listUsers(),
  component: UsersPage,
})

// ❌ [RTE-3] a list's search hand-rolled — or taken from ~sdk, which has the shape and none of the rules
validateSearch: (raw) => z.object({ filter: z.string().optional(), page: z.number() }).parse(raw)
validateSearch: (raw) => listUsersQueryParamsSchema.parse(raw) // use fromSearchParameters (LST-1)

// ❌ [RTE-6] rebuilding the search field by field — pass the whole object
<UserList params={{ filter: search.filter, limit: search.limit, page: search.page }} />
```

```tsx
// ❌ [RTE-7] a local login: a gate inside the component sends the person to a /login the product does not have
function UsersPage() {
  const { session } = useSession()

  if (!session) {
    return <Navigate to="/login" /> // sign-in exists only in apps/auth (PRM-3)
  }
}
// ✅ [RTE-7] no gate in the page: <AuthProvider client="console"> in layouts/root-layout/ remembers
// returnTo (location.pathname + location.search) and begins the PKCE sign-in in apps/auth;
// after the exchange it replaces the history entry with that return path

// ❌ [RTE-7] the sign-in trip forgets where the person was going — they land on /
// and have to find the record again; the return path is path + search, same-app only
window.location.assign(signInUrl) // with no returnTo remembered
navigate({ to: returnTo }) // an unchecked returnTo from the query string: an open redirect

// ❌ [RTE-8] one page with breadcrumbs, the next with a back link — the design picked one
<Page.Header breadcrumbs={[{ href: '/users', label: 'Users' }, { label: 'Details' }]} title="User" />
<Page.Header action={<Button href="/orders" variant="link">Back</Button>} title="Order" />

// ❌ [RTE-11] a push that opens the home screen instead of the record
{ "title": "Invoice paid", "route": "/" }
// ✅ { "kind": "invoice.paid", "invoice_id": "inv_00VU7AjLMk96028EQJZ9FP4X" } → opens /invoices?resourceId=inv_00VU7AjLMk96028EQJZ9FP4X

// ❌ [RTE-2] editing src/routeTree.gen.ts by hand — it is generated by the Vite plugin

// ❌ [RTE-L1] default export — the generator consumes the named `Route` export
export default function UsersPage() {}
```

```tsx
// ❌ [ARC-DEL-9] the open record living in memory — F5, share and back all lose it
function UsersPage() {
  const [selectedUser, setSelectedUser] = useState<User | null>(null)

  return (
    <>
      <UserList onSelect={setSelectedUser} params={search} />
      <UserDetailsSheet open={Boolean(selectedUser)} user={selectedUser} />
    </>
  )
}

// ❌ [RTE-9] two sources for one fact — the address says one thing, the state another
const [open, setOpen] = useState(false)
useEffect(() => {
  if (search.resourceId) {
    setOpen(true) // an effect mirroring the address: it drifts on the first back button
  }
}, [search.resourceId])

// ❌ [RTE-9] a parallel schema for resourceId instead of joining the list's shape (RTE-3)
validateSearch: (raw) => z.object({ resourceId: z.string().optional() }).parse(raw)

// ❌ [RTE-9] the sheet closing itself — closing is navigation, so it belongs to the route
<Sheet onChange={setOpen} open={open} />

// ❌ [RTE-9] deep link resolved from the loaded list — the record may be on another page
const user = users.find((item) => item.user_id === search.resourceId)
```
