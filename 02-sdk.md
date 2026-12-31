# API Contract & Server State

**Concept.** Every frontend consumes an API; OpenAPI generates its typed door.
The SDK's types, schemas and hooks are canonical; TanStack Query is the only
owner of server state.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · React ·
> TanStack Query · react-query-sdk. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-frontend-pattern` › *How
> a section is written*.

---

**Rules defined here:** `API-1` · `API-2` · `API-6` · `API-7` · `API-8` · `API-9` · `API-10` · `API-11` · `API-12` · `API-13` — the
law is the *Invariants* table below; every ❌ item cites the id it violates.

**Retired ids:** `API-3` · `API-4` · `API-5` — retired, not renumbered. A
review or commit citing one points at a rule that no longer exists; the number
is never reused.

## 🌐 Generic pattern (portable — stack-independent)

**API-1 — one door to the network.**

Every request leaves through the single configured client. Base URL, auth
header, error-contract parsing and network behavior are decided once, so a
change to any of them lands everywhere at the same time. A `fetch` at the call
site is a second client with none of those decisions. **[API-1]**

**API-2 — the contract has an owner, and it is not the app.**

The generated surface is mandatory and regenerated; the app edits none of it.
A hand-edited generated file survives exactly until the next generation.
**[API-2]**

**API-9 — the transport is the generator's, configured once, so the app has no transport folder.**

The client every app needs already comes with the generated SDK. What the app
decides about it — base URL, credentials, deadline, the active language — is
configured once, at the entry, in one place. A transport written per app is a
second client beside the one the SDK calls, and the two drift. So a component
calls the generated hook directly. A wrapper that only renames a generated type
and forwards its options is a second declaration of the contract with nothing
of its own. **[API-9]**

**API-6 — pending, refreshing and real-time are three different states.**

First load has no content to preserve; a refresh has content that must not
flicker; a real-time update changes data nobody asked to reload. Collapsing them
into one boolean produces either a spinner over readable content or a silent
swap the user never notices. **[API-6]**

**API-8 — a live channel is declared, enters through the cache, and assumes a gap.**

A channel exists where a person waits for what someone else does — a
conversation, an alert, a queue being served — and the product declares which
subjects have one. Everywhere else a screen reads once and keeps what it read
(`PRF-5`).

A real-time channel is a second source of the same data, so it has one owner —
the module that already owns transport — and it lands in the **same cache** the
fetch writes to. A parallel store means two answers to one question, and the
screen shows whichever rendered last.

A connection also drops, and while it was down the client missed events it will
never be told about. So when **the channel** comes back, its owner invalidates
the keys that channel feeds, and only those: the loss is known, so this is an
invalidation, not a screen that reads again by itself. The network coming back
says nothing about the other reads, and asks for none of them. **[API-8]**

**API-11 — what differs by stage is read at boot, never compiled in.**

One build serves every stage. A value that differs by stage — the API's
address, another site's, the sign-in app's social providers — is read when
the app starts from the configuration the stage serves beside the build; a
value compiled in is the stage it was built for, shipped to the next one.
**[API-11]**

**API-7 — pagination keeps the mode the contract returned.**

A paginated response declares how it is paginated. Converting page/total into
cursor/has_more (or the reverse) in the client invents a shape the server never
promised, and the next page is requested with parameters the endpoint does not
accept. **[API-7]**

**API-12 — a screen reads its records complete, in a number of reads that does not grow with its rows.**

A page, a panel or a dialog shows what one read answered; so does each row. A
second request to enrich — the member's photo per row, the plan's name per
card, a detail per item to learn one flag — is N+1 through the network: 20 rows
are 20 requests, each with its own loading and its own failure, and the screen
fills in pieces. When the record lacks a field the screen shows, the contract
is incomplete (`ARC-CTR-5`): the field enters the response of the main record,
on the backend, brought by a join. An endpoint of its own comes second, only when
that makes no sense — the pins of a map, the days of a month, a summary.
Reads that are not enrichment stay what they are — a filter's or a select's
options, the counts (`TBL-9`), a second subject of the same page — because
their number is written in the screen, not in the data. The exception is a read
the person asks for by opening one item (a private file's signed address), and
it is declared where the gate reads it (`COM-13`). **[API-12]**

**API-13 — a list is the page the person asked for, never the whole of it.**

The next page is read when the person scrolls to the end, changes the page or
searches. Code that asks for it alone — an effect that calls the next page
while there is one, a `while`, all the pages at once — downloads the customer's
whole history to answer something the server knows: 40 pages are 40 requests
today and 400 next year. What such code wanted has an owner on the server: the
filter, the order, the count and the sum are the read's (`ARC-CTR-8`, `TBL-9`);
a map, a month or a summary is an endpoint (`API-12`); a select over many
records sends what was typed. A poll asks only for what may have changed — a
status, a count — and never reads again the pages already on screen.
**[API-13]**

### Invariants (the law the gates enforce)

| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| API-1 | Every call goes through the configured SDK client; `fetch`/`axios` at the call site is forbidden | Every call goes through the generated native-molda client (`<Audience>Api`); `URLSession`, Ktor or OkHttp at a call site is forbidden | constitutional | `gate:no-fetch-outside-client` | Flow / ❌ |
| API-2 | `src/~sdk/` is mandatory, regenerated and never edited | The native-molda output (`<Audience>Api` module · `…api` package) is mandatory, regenerated by `native-molda generate`, never edited | constitutional | `gate:generated-untouched` | Flow / ❌ |
| API-6 | Pending, refreshing and real-time are distinct states | Same, from `QueryState`: `status` pending, `isFetching` refreshing, a live update written into the cache | constitutional | `manual` | Loading, refresh and real-time / ❌ |
| API-7 | Pagination preserves the discriminated mode returned by the contract | Same: `InfiniteQuery` walks the contract's `x-pagination`; the mode stays the contract's | constitutional | `manual` | Pagination / ❌ |
| API-8 | A live channel is declared per subject, has one owner, writes into the same cache as the fetch, and invalidates only the keys it feeds when the channel itself comes back | Same: one owner writes into the `QueryClient` (`setQueryData`) and invalidates its keys; the client is built with `refetchOnReconnect: false` | constitutional | `gate:realtime-owner` | Real-time / ❌ |
| API-10 | A hook is named by the operation's intention: `use` + the route's `operationId` (`useListMembers`, `useRevokeInvitation`, `useChangeMemberRole`), the verb from the verb table (`turystack-backend-pattern` › `UC-13`, `CTL-15`); no app source names a path-shaped hook (`useGetConsoleMembers`, `usePostConsoleInvitationsInvitationIdRevoke`) or a bare verb (`useRevoke`); each app's `~sdk` is generated from its own audience's document, so the name carries no audience | The native-molda client's method is the `operationId` (`listMembers()`), never a path | constitutional | `gate:route-operation-id` | Hook names / ❌ |
| API-11 | A value that differs by stage is read at boot from the stage's `/config.json` with `siteConfig()`; no app source reads `import.meta.env` beyond Vite's own flags (`DEV`, `PROD`, `MODE`, `SSR`, `BASE_URL`) | Not applicable: a native app is built per stage, its values its build's | constitutional | `gate:stage-config-at-boot` | The client / ❌ |
| API-12 | The reads of a screen are a fixed number: never one per row, card or item to enrich it; a field the record lacks goes into the contract, on the main record first, as an endpoint only when that makes no sense | Same: a row view takes the record; no `MoldaQuery` in a row | constitutional | `gate:no-read-per-item` | Complete records / ❌ |
| API-13 | A list is read one page at a time, each asked by the person (scroll, page, search); no effect, `while` or `Promise.all` walks the pages, no hook answers the whole list, a select over many records searches in the API, a poll reads no page again; filter, order, count and sum are the server's | Same: `fetchNextPage()` of the `InfiniteQuery` only from the last row on screen or a control; never in a `while hasNextPage`, a `.task` · `LaunchedEffect` that calls itself again, nor over all the pages at once | constitutional | `gate:no-whole-list` | Pagination / ❌ |
| API-9 | No `src/api/` in an app: the client is `@turystack/react-query-sdk/runtime`'s, configured once at the entry with `configureClient`; a component imports `~sdk/<tag>/<operation>` and `~sdk/types/<entity>` directly; a helper that is not API goes to `src/support/` | No hand-written client: `ClientConfiguration`, the generated facade and one `QueryClient` built once at the app root | constitutional | `gate:no-api-folder` | The client / ❌ |

Ids are stable across versions; a gap is a law that moved to the constitution.

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack frontend expresses them.

| ID | Law | How this stack expresses it | Mobile (iOS · Android) |
|---|---|---|---|
| `ARC-CTR-1` | The contract is the single source; never redeclared. | types and schemas from `~sdk` | types and validation from the native-molda output |
| `ARC-CTR-4` | A generated artifact is immutable. | `~sdk/` regenerated, never edited | the native-molda output regenerated (`native-molda generate`), never edited |
| `ARC-CTR-5` | A missing symbol is a contract blocker, not a license to work around it. | `api:generate` → typecheck → only then consume | `native-molda generate` → build → only then consume |
| `ARC-CTR-9` | The contract is the domains' entity schemas and the API's route contracts, and a frontend imports neither. | the SDK is the only door; no domain package and no file of `apps/api` appears in an app's imports | the native-molda client is the only door; it reads `apps/api/openapi/<audience>.json` |
| `ARC-CTR-8` | One list grammar at every edge. | the SDK sends the list's wire; its rules come from `@turystack/query-dsl`, installed in the app (17-list-filters.md) | the generated client writes the list's wire |
| `ARC-CTR-7` | Contract data stays derived; never copied into state of its own. | `query.data` read directly; no `useState`/context/store mirroring the server | `query.state.data` read directly; no `@State` · `MutableStateFlow` mirroring the server |
| `ARC-CON-9` | A replica is derived; the write declares what it invalidates. | an accepted write marks its tag's reads stale by itself; what it changes in other tags is `invalidates` in `react-query-sdk.config.ts` | the mutation invalidates its query keys (`invalidates:`) |
| `ARC-CON-10` | An optimistic write declares snapshot, rollback and reconciliation. | `setQueryData` only with the three steps written out | `setQueryData` with `onMutate` snapshot, `restore` rollback and reconciliation |
| `ARC-ERR-8` | A remote read has five outcomes, all decided. | pending/empty/partial/error/success — the branch law lives in `07-ui-states-and-feedback.md` | the same five, from `QueryState` |

---

## 🛠️ Project-specific (TypeScript · React · TanStack Query · react-query-sdk)

### Flow

```text
apps/api/openapi/<audience>.json — written from the contract by apps/api/src/openapi.ts
  → react-query-sdk generate
  → one file per operation (hook, options, types) + its Zod schema + entity types
  → the client of @turystack/react-query-sdk/runtime, configured by configureClient
  → business component
```

The document is OpenAPI 3.1 (`openapi: '3.1.0'`, JSON Schema 2020-12): a
nullable field is a type list (`{ type: ['string', 'null'] }`) or an `anyOf`
with a `null` branch, never 3.0's `nullable`. react-query-sdk, native-molda and
`@turystack/openapi-sdk` read both, so a nullable field arrives typed
`T | null`; a tool that only reads 3.0 refuses the document and is not used
to validate or generate from it.

### During the Design

A screen is built before the API exists (`turystack-harness` › `03-design.md`).
`pnpm design` starts the frontends, the docs and the mock, without the real API.
**The SDK is generated from the contract, not from a server**: `api:generate`
runs the API's `openapi` script, which writes each audience's document to
`apps/api/openapi/` from `apps/api/src/contract.ts`, and the generator reads that file
(`react-query-sdk.config.ts` points at `../api/openapi/<audience>.json`), so it needs nothing
running. `~sdk/` is committed, and `pnpm build` and
`pnpm typecheck` regenerate it first. The mock takes the API's portless name
(`api.<project>`), so a frontend changes no environment variable between the two.

The screen therefore has nothing to change when the real API arrives. It was
written against generated hooks, and the contract phase proves the real OpenAPI
is the same document (`ARC-CTR-11`). A screen that reaches around the SDK to
"talk to the mock" is the one thing that would not survive it.

- The frontend never imports a route contract of the API, its `contract.ts` or a domain package, not even a type (`ARC-CTR-9`).
- Every state the screen has is a mock scenario, and the scenarios are what a
  person validates: empty, denied, an error, each a scenario, each reached
  through the same hooks.
- A symbol missing from the SDK is still a contract blocker (`ARC-CTR-5`), and in
  the Design the fix is in the conversation: the contract changes with the docs,
  the mocks and the screen. After the freeze it goes back to the person.
- The session is the mock's too: `authorize`, `token` and `refresh` answer, and
  since the frontend reads only `expires_at`, it signs in as usual.
- The mock does no real sort, filter or pagination. A list screen sends the real
  query and renders what comes back; whether the list really sorts is the e2e's.

The names in that output are the backend's, verbatim: the generator performs no
case translation. A model field the schema spells `user_id` reaches the component
as `user_id`, and a closed enum the schema spells `active` arrives as `active`.
Renaming either on the way in is a second declaration of the contract
(`ARC-CTR-1`) — a mapping layer that must be kept in step with every
regeneration. So a component reads the field by the name the schema gave it, a
request object is keyed by the names the operation declares, and `itemKey`,
`optionValue` or any other `keyof T` prop names the field, not a camelCase echo
of it.

What the frontend owns is unaffected: route params and their `$param` files,
component props, hooks, handlers and local variables have no contract governing
them and stay camelCase. The two meet on one line often — `navigate({ params: {
userId: user.user_id } })` sends a contract field into a router param — and each
half keeps its own spelling.

### The client

There is no `src/api/` (`API-9`). The transport is the `fetch` client of
`@turystack/react-query-sdk/runtime`, the library that generates the SDK. The
app configures it once, at the entry, in `main.tsx`, from the stage's
`/config.json` — the build is the same bytes in every stage, so the API's
address is read at boot, never compiled in (no `VITE_` address):

```tsx
import { configureClient } from '@turystack/react-query-sdk/runtime'

import { configureAuthClient, endSession, renewSession } from '@acme/oauth-clients/react'
import { loadSiteConfig } from '@acme/web-ui/client'

const site = await loadSiteConfig()

configureClient({
  baseURL: site.apiBaseUrl,
  locale: () => document.documentElement.lang,
  session: {
    onEnded: endSession,
    renew: () => renewSession('console'),
  },
})
configureAuthClient({
  apiBaseUrl: site.apiBaseUrl,
})
```

The infra writes `/config.json` into each site (`apiBaseUrl`, `origins` — every
site of the stage — `stage`, and for the sign-in app `socialProviders`, each
provider whose public id the stage holds; the shape of
`@turystack/infra/site-config`); in development the app's Vite server answers
it from `.env` (`API_URL`, `<APP>_ORIGIN`, `GOOGLE_CLIENT_ID`…). Anything else
that differs by stage is read from it with `siteConfig()`, never from
`import.meta.env` (`API-11`).

The client sends the session cookie, the deadline and `accept-language` from
the active language, so no call passes a locale. A refused session is renewed
once for every call that found it over, and each is sent again, once; when the
renewal is refused, `onEnded` takes the person to sign in. No screen and no
layout watches for the expiry. The query cache comes from the same runtime:
`createQueryClient()`, created once in the root layout.

A refusal reaches the query as an `ApiError`: `code` is the catalogue's,
`metadata` the rest of the body, `status` the answer's. It is read with
`apiExceptionOf(error)` of `@turystack/react-i18n`, which reads a library's
error the same way. The full law is in 11-error-handling.md.

A component imports what it needs from the SDK by the generated name, from the
file of that name — the SDK has no index (`STR-2`, `STR-3`):

```tsx
import { useListMembers } from '@/~sdk/member/list-members'
import type { Member } from '@/~sdk/types/member'
```

One file per operation holds the operation and its hook. The hook is
`useX(params, options)`; a write takes one object, the path params side by side
and the payload in `body`:

```tsx
const members = useListMembers({ limit: 20 })
const changeMemberRole = useChangeMemberRole({ onSuccess })

changeMemberRole.mutate({ body: { role_id: role.role_id }, membership_id: member.membership_id })

listMembers.query({ limit: 20 }) // the options, for any TanStack API
listMembers.infinite() // where the document declares x-pagination
listMembers.key() // matches every read of the list
removeMember.impact({ membership_id: member.membership_id }) // the read that says what the write reaches
```

A read waits while a required param is `undefined`. A form's schema is in
`<operation>.schema`, a file of its own, so a screen that only reads does not
load Zod. The hooks are generic: name the query first
(`const query = useListMembers()`) and hand it to `useDataOutcome`.

### What a write makes stale

A write the API accepts marks every read of its own tag stale, with no code in
the screen. What it changes in another tag is said once, in the config:

```ts
// react-query-sdk.config.ts
import { defineConfig } from '@turystack/react-query-sdk'

export default defineConfig({
  input: '../api/openapi/console.json',
  invalidates: {
    Role: ['getProfile', 'Membership'], // every write of the tag
    switchSession: '*', // one operation, and every read
    signOut: false, // nothing
  },
})
```

A name that matches no tag and no operation fails the generation. A screen
calls `invalidateQueries` only for what no write of its own changed: the owner
of a live channel, or a refusal that says the list on screen is old.

### Hook names

The generator names every hook, operation and type after the route's `operationId`, and
the contract writes it as verb + resource (`turystack-backend-pattern` ›
`CTL-15`): `useListMembers`, `useGetRole`, `useChangeMemberRole`,
`useRevokeInvitation`. The screen reads what the call does, with the same verb
the use-case behind it carries. The audience is not in the name: each app's
`react-query-sdk.config.ts` reads its own `apps/api/openapi/<audience>.json`, so the
console's `useGetProfile` and the backoffice's never meet. A hook named after
the path (`usePostConsoleInvitationsInvitationIdRevoke`) means the route has no
`operationId` — fixed in the contract, never renamed in the app (`API-10`).

What used to sit beside the transport has its owner:

| Was in `src/api/` | Now |
|---|---|
| `http-client` | `@turystack/react-query-sdk/runtime`, configured by `configureClient` |
| `api-error` (reading the code, the status, `isUnexpected`) | `apiExceptionOf`, `statusOf`, `isUnexpected` of `@turystack/react-i18n` |
| `query-client` (the cache and its retry rule) | `createQueryClient` of `@turystack/react-query-sdk/runtime` |
| `denial` (the codes that mean "you may not") | `@turystack/react-i18n`, beside `useErrorText` |
| renewing and ending the session (the OAuth library's routes, outside the SDK) | `packages/oauth-clients/react` |
| a wrapper per resource (`members.ts`, `roles.ts`…) | nothing — the component calls the hook (`FRM-6`, `COM-2`) |
| `browserTimeZone`, `consoleSignInUrl` (not API) | `src/support/` |

The audience, when one exists, chooses the OpenAPI surface consumed; with no
specific audience, the project uses the `auth` audience. The default runtime
base is the backend origin, `http://api.<project>.localhost:1356` behind portless.

### The client on mobile (Swift · Kotlin)

The SDK is native-molda's: `native-molda generate` reads `apps/api/openapi/<audience>.json`
and writes the types, the validation, the client and the query helpers (`API-2`),
one module per audience inside `packages/mobile-ui` (`STR-15`).
The app builds the facade and one `QueryClient` once, at its root (`API-9`):

```swift
let api = AcmeStoreApi(configuration: ClientConfiguration(baseURL: baseURL, middlewares: middlewares))
let queryClient = QueryClient(sessionExpired: { session.end() })
```

```kotlin
val api = AcmeStoreApi(ClientConfiguration(baseUrl = baseUrl, middlewares = middlewares))
val queryClient = QueryClient(scope, sessionExpired = { session.end() })
```

A screen reads and writes through the generated helpers, the twin of the web's
hooks; the view observes, and a screen model never holds the client (`COM-12`):

```swift
@State private var profile = queryClient.query(api.profile.getStoreProfileQuery())
// .task { await profile.observe() } — profile.state is the QueryState
```

```kotlin
val profile = remember { queryClient.query(api.profile.getStoreProfileQuery()) }
val state by profile.state.collectAsState()
```

A refusal is `MoldaError.api(ApiError)` · `ApiException` (a `MoldaException`); the code is
`ApiError.code`, its text native-i18n's (`ERR-9`).

### State

- Server state → generated hook/TanStack Query.
- Route params/search → router.
- Form input → React Hook Form.
- Ephemeral presentation state → local state or Turystack hook.
- Session → `useSession` from `@acme/oauth-clients`; the app has no `auth/` of its own (`01-project-structure.md`).
- Permissions → the profile query, into `ProtectedProvider`.

Never sync a query with local state through `useEffect`.

### Loading, refresh and real-time

```typescript
const query = useListOrders(search)
const outcome = useDataOutcome({
  query,
  select: (page) => page.data,
})

return <OrderTable outcome={outcome} />
```

The three states are still three — they are decided by `useDataOutcome` and
painted by the surface, in the order `UST-10` fixes, instead of by an `if` per
screen. Skeleton on the first load, overlay over rows that are still valid, and
nothing at all for a live update, are the primitive's answers to `API-6` and
`UST-2`. The full law is in 07-ui-states-and-feedback.md.

- First load uses a skeleton.
- A refetch that preserves content uses an overlay.
- A list whose pagination fully replaces the layout may go back to the skeleton.
- A table preserves header/structure and uses an overlay on the changed region.
- A real-time event updates/invalidates the cache with no visible loading state.

### Mutations

After success, invalidate the resource's generated keys — that is `ARC-CON-9` in
this stack: the write says which derived reads just went stale.

An optimistic `setQueryData` is allowed only with the three steps of
`ARC-CON-10` written out: snapshot before, reconciliation with the response,
restoration **and** a visible error on failure. Without all three, invalidate and
wait. The mutation's pending state belongs to the control that fired the action.

### Real-time

The client module owns the connection, the same way it owns the HTTP client — one instance,
configured once, never a socket opened inside a feature (`API-8`). An arriving
event does exactly one of two things, decided per resource:

| Event carries | Do | Because |
|---|---|---|
| the full new state | write it into the cache | the payload already is the answer (`ARC-IDM-5`) |
| only that something changed | invalidate the resource's keys | the server still owns the shape (`ARC-CON-9`) |

Never both, and never a `useState` alongside the cache holding the "live"
version — that is `ARC-CTR-7` with a socket attached.

Three behaviours follow from the connection being unreliable:

- **When the channel comes back, invalidate what it feeds.** Events that happened
  during the gap are gone; those keys are stale in a way no event will correct.
  The channel's owner does it (`invalidateQueries` on the keys it writes), on
  the channel's own reconnection — never `refetchOnReconnect`, which asks for
  every read on screen because the network blinked (`PRF-5`).
- **A live update shows no loading.** It replaces data the user is already
  reading, so a spinner would flash content that never left (`API-6`).
- **An update the user did not ask for does not steal focus or scroll.** A row
  changing under an open menu is a bug, not freshness.

### Lists: the SDK carries transport, not rules

The generator writes the types and the client builds the URL, with no `refine` or
`transform`: in the SDK a range is a `string`, so `>5;<3`, a repeated
operator, `now-30d` or a duplicated list value all type-check. The rules of a
list's filter, sort and page come from `@turystack/query-dsl`, which the app
installs: the route parses with its codec and the toolbar writes with its
serializers (`LST-1`, `LST-2`). The list hook then receives the route's search
— the canonical wire — whole, and sends it as it is. The SDK's query schema is
never the list's validation, and never parsed by hand.

### Complete records

A row, a card or a cell receives the record and reads nothing (`API-12`). What
it shows about a related record comes nested in the response
(`order.customer.avatar_url`), and the same record feeds the list, the panel
and the dialog. `useQueries` is for a fixed set of different reads; over
`rows.map(…)` it is the N+1 with a nicer name. Several ids at once are one
operation of the contract (`GET /orders?order_id=…`), never `Promise.all` over
the client. In review, open the network tab on a page of 20 rows and on one of
5: the number of requests is the same.

### Pagination

Do not convert a discriminated response into a shape of your own. `mode: 'page'`
uses `page`/`total_items`; `mode: 'cursor'` uses `next_cursor`/`has_more`. The route search and the
toolbar preserve the same mode.

Who asks for the next page is a gesture (`API-13`): the end of a `List` coming into
view (`TBL-10`), the pager of a table, the scroll of a select. On mobile the last
row asks for it:

```swift
OrderRow(order: order)
    .onAppear { if order.id == orders.state.items.last?.id { Task { await orders.fetchNextPage() } } }
```

```kotlin
items(state.items, key = { it.orderId }) { order ->
    OrderRow(order)
    if (order == state.items.last()) LaunchedEffect(order.orderId) { orders.fetchNextPage() }
}
```

A select reads the first page and sends what was typed (`OrganizationSelect`,
`03-components-client-state.md` › Scenario 3). A `refetchInterval` never goes on an
infinite query: it reads every loaded page again at each turn. Poll the status
or the counts, and let a change mark the list stale.

### Verification

1. run `pnpm api:generate` at the root — it reads the contract, with no server running;
2. confirm the generated symbol;
3. run typecheck;
4. only then implement the consumer.

The generator's options belong to the CLI template and to the README of
`@turystack/react-query-sdk`, not to this skill.

### `@turystack/react-query-sdk` or `@turystack/openapi-sdk`

A React app reads the API through `@turystack/react-query-sdk`: its hooks are what put the server state
in TanStack Query (`API-1`, `API-9`). `@turystack/openapi-sdk` generates a
different thing from the same OpenAPI file — a dependency-free TypeScript client
called as `sdk.tag.operation()`, with no hooks and no cache — so it never
replaces react-query-sdk in an app of `apps/`. It is the SDK for a TypeScript consumer
that is not a React screen: a script or a seed that calls the API, another
service, an e2e helper outside the browser, or the package a partner installs to
integrate. Its config (`defineSdk({ name, input, output })`) points at the same
`apps/api/openapi/<audience>.json`, and `openapi-sdk generate` runs before that
consumer's build, so it too needs no server running.

### ❌ Never do

- `[ARC-CTR-4]` Editing the generated SDK.
- `[ARC-CTR-9]` Importing a schema, a type or a mock from a domain or from `apps/api` in an app.
- `[ARC-CTR-1]` Hand-writing a `User` type or a request schema when it already exists in the SDK.
- `[ARC-CTR-5]` Using a temporary `fetch` because the endpoint has not shown up.
- `[API-1]` Calling `fetch`/`axios` from a component, hook or feature — or `URLSession`, Ktor or OkHttp beside the native-molda client on mobile.
- `[API-9]` Creating `src/api/`, writing an app's own `http-client` beside the SDK's, configuring that client anywhere but `main.tsx` with `configureClient`, or wrapping a generated hook in a file that renames its type and forwards its options.
- `[API-11]` Reading a stage's value from `import.meta.env` — a `VITE_API_URL`, a `VITE_GOOGLE_CLIENT_ID` — instead of `siteConfig()`.
- `[ARC-CTR-7]` Copying `query.data` into local state, or syncing a query with `useEffect`.
- `[ARC-ERR-8, UST-11]` Treating a pending `undefined` as an empty list — `query.data ?? []` at a call site, instead of handing the surface the outcome.
- `[API-6]` Showing loading on a real-time update, or a skeleton over content the user was already reading.
- `[ARC-CON-9]` Leaving a write's reach into another tag out of `invalidates`, or calling `invalidateQueries` in a screen for what the config declares.
- `[ARC-CON-10]` Writing optimistically without snapshot, reconciliation and a visible failure.
- `[API-7]` Rewriting a paginated response into a shape of your own.
- `[API-12]` A request per row to enrich it: `useQueries({ queries: rows.map(…) })`, `Promise.all(ids.map((id) => getOrder(id)))`, or a cell, card or avatar whose component calls `useGetX(id)` — the list's record carries it.
- `[API-13]` Walking the pages with nobody asking: `useEffect(() => { if (query.hasNextPage) query.fetchNextPage() }, [query])`, `while (page.meta.has_more)`, `Promise.all(pages.map((page) => listOrders.query({ page })))`, or a `useAllOrders()` that hides any of them.
- `[API-13]` Asking for a page big enough to be the whole list — `limit: 1000` — to filter, sort, count or sum it in the browser.
- `[API-13]` A `refetchInterval` on an infinite query, or on the list when only its counts are waited for.
- `[API-10]` Importing a path-shaped hook (`usePatchConsoleOrganizationsOrganizationId`) — the contract's route is missing its `operationId`, which is a contract blocker (`ARC-CTR-5`), not a name to work around.
- `[ARC-CTR-8, LST-1]` Validating a list's search with the SDK's query schema, or parsing its params by hand — the rules are `@turystack/query-dsl`'s.
- `[API-8]` Opening a socket inside a feature, or keeping live data in a store beside the cache.
- `[API-8]` Treating the channel's reconnection as a resume, so a gap in events becomes a screen that is quietly wrong — or as a reason to read everything on screen again.
- `[API-8, PRF-5]` A channel, or a poll in its place, on a subject nobody is waiting on.
