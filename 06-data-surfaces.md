# Tables & Detail Surfaces

**Concept.** A data table and its filter toolbar are the URL-driven list surface: the columns declare width by the expected content (never the browser's auto-sizing), and the toolbar is a pure function of the route's search object — it receives the whole search, it emits the next whole search. Row actions and detail sheets follow predictable contracts, not per-page improvisation.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · React ·
> TanStack · @turystack. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-frontend-pattern` › *How
> a section is written*.

## In this file

- [🌐 Generic pattern (portable — stack-independent)](#generic-pattern-portable-stack-independent)
  - [Invariants (the law the gates enforce)](#invariants-the-law-the-gates-enforce)
- [🛠️ Project-specific (TypeScript · React · TanStack · @turystack)](#project-specific-typescript-react-tanstack-turystack)
  - [✅ How to do it](#how-to-do-it)
- [Detail surfaces](#detail-surfaces)
  - [❌ Never do](#never-do)

**Rules defined here:** `TBL-1` · `TBL-2` · `TBL-3` · `TBL-4` · `TBL-5` · `TBL-6` · `TBL-7` · `TBL-8` · `TBL-9` · `TBL-10` · `TBL-11` · `TBL-12` · `TBL-13` — the law itself is the *Invariants* table below; every ❌ item cites the id it violates.

---

## 🌐 Generic pattern (portable — stack-independent)

**TBL-1 — every column declares a width.** The table layout is never left to the browser's auto-sizing: every column declares a width sized by the expected content. Long or variable text (an id like `usr_00VTzkOEyE9SeFK6Zu8GaYEK`, e-mail, name, description) uses a fixed width **+ truncation**; an actions column uses an explicit compact width. The identity column — the one that says whose row it is — is pinned to the left, so a table scrolled sideways still names each row (`RSP-3`). **[TBL-1]**

**TBL-2 — the toolbar is a function of the route's search.** The page toolbar receives `value` = **exactly** the route's search object and exposes **a single** change callback (`onSearchChange`). Every filter change emits the **next complete search object** — never a partial one, never per-field callbacks (`onStatusChange`, `onTypeChange`). It is this contract that allows cross-cutting decisions (e.g. resetting the page when a filter changes) to live in a single place. **[TBL-2]**

**TBL-3 — the URL shape is stable; UI conversion is internal.** A filter serialized in the URL (e.g. `'active,blocked'`, `'!cancelled'`) converts to the control's shape (an array) **inside** the toolbar, and emits back **in the URL's grammar** — both directions through the list grammar's own serializers, never a parse of the toolbar's (`LST-2`). A UI-only shape never leaks into the search contract. **[TBL-3]**

**TBL-4 — a filter placeholder declares intent.** A filter placeholder is action-oriented: `Filter by organization`, `Filter by status` — never option copy like `All organizations`. The empty/all behavior belongs to the filter's clear, not to the placeholder. Copy law detail in 09-content-i18n.md. **[TBL-4]**

**TBL-5 — a predictable row actions menu, decided by the row itself.** The row's actions sit behind one icon-only `⋯` trigger at the end of the row, whose accessible name names the row — `Options for Ana Souza`, never a bare `Options` (`ACC-1`). Normal actions (`View details`, `Edit`) come first; destructive ones come last, separated by a divider. A missing optional callback does **not** hide the item — it is called with `?.`; an item a permission, the plan or a limit blocks renders inert with its reason, it does not vanish from the menu; one the row's own state rules out is not there (`ARC-ERR-9`, see 07-ui-states-and-feedback.md). **What decides each item is already in the row:** each item is out, inert with its reason or enabled from that row's own `can` verdict, and the permission the session holds decides the rest — the verdict law is `PRM-6` (12-security-permissions.md), the denial's shape `PRM-2`. Opening the menu therefore never fires a request. The menu is the **only** place a row acts in the list: a button, a switch or an `Approve` in a data column is a second one, takes a datum's width and differs from list to list; the step the record is waiting for is the menu's first item after View details. The column exists in every row, so a record with nothing to do still offers View details. On native the menu is the platform's: a context menu (long-press on the row, plus the `⋯` button) on iOS, a `⋮` dropdown on Android, destructive last and marked destructive; an inert item shows its reason as its second line. **[TBL-5]**

**TBL-6 — the detail sheet's data source is deliberate.** The detail sheet uses the **selected entity directly** when the row already has the fields it renders; it uses a **fetch by id** when the detail endpoint has extra fields, the row is intentionally slim, freshness matters, permissions differ, or the sheet needs independent loading/error. The choice shows up in the props contract — it is never an accident. A **deep-linkable** surface has no choice: whoever arrives by address arrives with no row in hand (the record may sit on another page, or under another filter), so it always fetches by id — see `RTE-9` in 04-routes-app-shell.md. The entity-directly path survives for surfaces that are not addressable, such as an inline expansion or a preview popover. **[TBL-6]**

**TBL-8 — opening a record is navigation, not local state.** A row that opens a detail sheet/modal emits `onSelect`/`onOpenDetails` and nothing else: the table does not own the surface, does not hold `selectedRow` and does not render the sheet. The route turns that callback into `resourceId` in the address and the feature's deep-link component renders the surface (`ARC-DEL-9`, `RTE-9`). The table stays a table — which is also why the same table mounts under a page whose detail is a full route instead of a sheet. **[TBL-8]**

**TBL-7 — sheet size follows density.** A compact single-column form/detail uses the compact size; the large size is reserved for dense content: multiple sections, two columns, a nested table. A larger size demands a demonstrated content need. On the web the size is the side panel's width (`md` by default, `lg` for dense); on native it is the sheet's detent — `medium` by default, `large` for dense content or a form whose keyboard would cover half of it — and a sheet that offers both lets the person drag between them. **[TBL-7]**

**TBL-9 — a count comes from the counts read, never from the rows.** Tabs that show how many records each slice holds (`Pending 3`), KPI cards over a list (`12 overdue`) and the count beside each option of a status or boolean filter all read the resource's **counts read**, `GET /{resources}/counts?by=<field>` (`turystack-backend-pattern` › `CTL-13`): one request per sliced field, under the **same filters, search and time zone** the list is showing, with the list's own permission and scope. It answers `{ field, total, by }`: `by` carries **every** value of the field as a key, zero included, and `by[value]` is that tab's number; `total` is the list without a filter on that field — the `All` tab. The filter on the counted field itself is left out, so every tab keeps its number while one of them is selected; when any other filter changes, the counts change with it. The loaded rows are one page — counting them shows `10` for a slice of 4,300 —, and one list request per tab to read its total is N requests for a number the backend answers in one. The counts read has its own outcome: while it is pending or after it failed the tabs still work and show no number — never `0`, which would be a claim. A count of `0` is a fact and is shown. Counts per value over a free-text search — facets beside a search box — are not this read: they are the search index's (`turystack-backend-pattern` › `SRC-5`), and the client never approximates them. A counts read missing from the contract is a contract blocker (`ARC-CTR-5`), not a license to count in the client. **[TBL-9]**

**TBL-10 — a list read page after page scrolls on its own, and keeps what it showed.** Where a list is a plain list rather than a table — the person's own records inside the account settings, such as where they are signed in (ux-pattern 09-settings, owner 2026-12-02) — it carries no card and no table: one list, read a page at a time. The next page is asked for as the end of the list comes into view; a row says it is loading, a control the keyboard reaches asks for it too, and when no page is left the list says so. The next page is asked in the mode the contract answered (`API-7`): the page after the one answered, or the cursor it handed back — never a total turned into `has_more`. A next page that fails is not a failed read: the records already shown stay, and the failure sits at the end of the list with a retry. A record the server moved between pages while they were read is shown once. A write that changes the list reads every loaded page again. **[TBL-10]**

**TBL-11 — every list offers View details, and the row opens it.** Every list's row menu starts with **View details**, then **Edit** where the record is editable — inert with its reason when the permission, the plan or a limit blocks it (`TBL-5`, `PRM-6`) — and only then the other actions, destructive last. A click on the row is **always** View details: the same action as the menu's first item, never the edit and never another action. The details show and never edit in place (`TBL-13`); the edit has its own address, so reloading a form never lands on the details nor the reverse. A record that has no surface of its own opens the record it stands for (an organization's member opens the person). The reason is predictability: a person who clicked a row to look must never land in a form with their changes one keystroke away, and every list in the product answers the click the same way (owner, roadmap 33 item 41). **[TBL-11]**

**TBL-12 — a table sorts by its header, on the server, from the address.** A column a person would order by — a name, an e-mail, a date, a status — is sortable from its header, which shows the order in force (the list's default while the address names none). The order is the list's: the API sorts the whole list (`findPage`) by an allow-list its contract declares (`SortSchema`, `turystack-backend-pattern` › 02-schemas), and the table offers exactly those columns — never a column the API would refuse, never a sort of the rows on screen. Free text (a description) and a count are not sorted unless the API reads them cheaply. The order lives in the address like the filters and the page (`LST-1`), and a new order starts over on the first page. Clearing the order goes back to the default; on the default column the click turns it around, so every sortable column reaches both directions (owner, roadmap 33 item 46). **[TBL-12]**

**TBL-13 — a details panel acts in its footer, with the main actions only.** The panel a row opens shows the record in its body, and the body has nothing to do to it: no button beside a datum, no menu in the header. What the record asks for next lives in the panel's **footer**, always in sight: **two actions at most**, the main one filled. Everything else stays where it is found every time — the row's menu, or the record's own page, which has its actions at the title. The footer and the menu read the same list of actions, with the same verdict and the same dialog behind each (`ARC-ERR-9`), so nothing is offered in one and missing in the other; a record with no step waiting has no footer. A link that only navigates (back to the list, to a related record) is not an action. The reason: the person opened the panel to decide, and closing it to look for the button in a row costs the decision; a panel full of buttons costs the reading. **[TBL-13]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| TBL-1 | Every column entry declares `width` by content; variable text = fixed width + truncation; actions = explicit compact; the identity column pinned left (`RSP-3`) | web only (a native list row has no columns) | constitutional | `manual` | Scenario 1 / ❌ |
| TBL-2 | Toolbar receives `value` = the route's search, exposes only `onSearchChange`, always emits the complete object | A list's filters live in the screen and go down whole; the toolbar emits the complete value | constitutional | `manual` | Scenario 2 / ❌ |
| TBL-3 | URL wire ↔ control shape converted inside the toolbar, with the query-dsl serializers (`LST-2`); the route's search never changes shape | web only (the URL wire) | constitutional | `manual` | Scenario 2 / ❌ |
| TBL-4 | Filter placeholder declares intent (`Filter by…`), never an option (`All…`) | Same | constitutional | `manual` | Scenario 2 / ❌ |
| TBL-5 | Icon-only `⋯` trigger named `Options for <entity>`; normal items first, destructive last after a divider; each item out by the row's state, or enabled or inert-with-reason by its verdict (`PRM-6`) and the session's permission — no request on open; no action in a data column | iOS context menu (long-press + `⋯`), Android `⋮` dropdown; destructive last and marked destructive; an inert item shows its reason as its second line; decided by the row's `can` | constitutional | `gate:row-action-in-menu` · `manual` | Scenario 3 / ❌ |
| TBL-6 | Detail sheet picks its source (selected entity vs fetch by id) by a declared criterion; a deep-linkable surface always fetches by id | Same: a deep-linkable detail always fetches by id | constitutional | `manual` | Scenario 4 / ❌ |
| TBL-7 | Compact side panel (`md`) by default; wide (`lg`) only with proven density | Sheet detent `medium` by default; `large` only for dense content or a long form | constitutional | `manual` | Scenario 4 / ❌ |
| TBL-8 | The row emits `onSelect`; the table holds no `selectedRow` and renders no sheet — opening goes through the address | Same: the row emits `onSelect`; the list holds no selection and presents nothing — the screen's navigation state does | constitutional | `grit:no-selected-row-state` | Scenario 4 / ❌ |
| TBL-9 | Tab counts, KPI cards and status/boolean filter-option counts read `GET /{resources}/counts?by=<field>` (`CTL-13`) with the list's filters, search and tz; `{ field, total, by }`, every value keyed (zero included), `total` = the `All` tab; no number while pending or failed, never a false `0`; never the loaded rows, never one list call per tab; free-text facets are the search's | Same, through the generated client's counts query | constitutional | `manual` | Scenario 5 / ❌ |
| TBL-10 | A plain list read page by page: no card, no table; the next page asked as the end comes into view, a loading row, a keyboard control, an end-of-list line; the next page in the mode the contract answered (`API-7`); a failed next page keeps the shown records and retries at the end; a record moved between pages shown once; a write reads every loaded page again | Same: `LazyVStack` · `LazyColumn` asking the next page at the last row, with the same states | constitutional | `manual` | Scenario 6 / ❌ |
| TBL-11 | Every list's row menu opens with **View details**, then **Edit** where editable (inert with its reason otherwise), destructive last; the row click is that same View details — never the edit; the edit has its own address | Same: the row's tap opens the details; the menu opens with View details, then Edit | constitutional | `gate:row-opens-details` | Scenario 3 / ❌ |
| TBL-12 | A paged list's table sorts from its header on the server: the sortable columns are exactly the contract's `SortSchema` allow-list (name, e-mail, dates, status where the API orders them), the order in force shows (the default when the address names none), the order lives in the address and restarts the page | Same: the list's order in the screen's navigation state, sent through the generated client | constitutional | `gate:table-sort` | Scenario 3 / ❌ |
| TBL-13 | A details panel acts in its footer: the main actions, two at most; no button or menu elsewhere in a `*-details`/`*-sheet`; the others live in the row menu or on the record's page, and all read one list of actions | Same: the sheet's footer holds up to two actions; the others live in the row's menu | constitutional | `gate:row-opens-details` | Scenario 3 / ❌ |

---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated. **Never copy a comment into real code**: feature, route and screen code carries none, and doc comments live only on reusable code (`STR-12`).

**Mechanisms per rule:**

- **TBL-1** — `Table` from `@turystack/react-ui`: every item of `TableColumns<T>` has `width?: number` (pixels). The type marks `width` as optional — **the law makes it mandatory**. Truncation via `Typography truncate` inside the fixed width; the identity column takes `sticky: 'left'`; actions cell via `selector` with a compact `width` (~64), `align="right"`, `sticky: 'right'` and `fixedWidth`.
- **TBL-2** — the search is born in the route (`validateSearch` through the query-dsl codec, passed whole to the page — see 04-routes-app-shell.md and 17-list-filters.md). The toolbar types `value` with the `~sdk` params type (e.g. `ListUsersParams`) — the wire record the hook sends — and builds the next object with a spread: `onSearchChange({ ...value, status, page: undefined })`. Resetting `page` when a filter changes happens **in that merge** — it is only possible because the contract is the complete object.
- **TBL-3** — the route's search keeps a multi-select in the list grammar; the toolbar does `queryToList(value.status)` to feed the `Select mode="multiple"` and `listToQuery({ operator: 'in', values: next })` on emit, both from `@turystack/query-dsl` (`LST-2`). The conversion never shows up in the route nor in the page component.
- **TBL-4** — the `placeholder` prop of `Select`/`Input`/domain select widgets, with intent copy in en-US. Domain selects (`OrganizationSelect` etc.) are business widgets — contract in 03-components-client-state.md.
- **TBL-5** — composed `DropdownMenu`: `DropdownMenu.Trigger asChild` with an icon-only `Button` (`size="icon-sm"`, `variant="ghost"`, `ariaLabel={\`Options for ${user.name}\`}`), normal items, `DropdownMenu.Separator`, then `DropdownMenu.Item variant="destructive"`. Optional callbacks fire with `?.`. `offeredActions` (Scenario 5 of 07-ui-states-and-feedback.md) takes out what the row's state rules out, and each item left takes `disabledReason={reasonOf(user.can.<verb>)}` from the row — the `can` the list response carries on every record —, and a permission goes through `Protected`'s **renderer** form, `{({ reason }) => …}`, which hands the reason to the item instead of removing it (a plain child is removed — see 12-security-permissions.md). When both block an item that stays, the permission's reason is the one shown: it is the one the person can act on first. Native: `TuryMenu` on the row — `.contextMenu` plus the `⋯` button on iOS, the `⋮` `DropdownMenu` on Android — with the same `can` verdicts and `TuryProtected`.
- **TBL-6** — entity directly (a non-addressable preview popover or inline expansion only): prop `user: User` (type from the `~sdk`). Fetch by id: prop `invoiceId: string` + the `useGetInvoice` hook **inside** the sheet — that path gets loading/error of its own (states in 07-ui-states-and-feedback.md). When the surface is mounted by `{Entity}DeepLink`, the fetch already lives in the deep-link component and the sheet receives the derived `outcome` (`DataOutcome<User>`, `UST-10`) as a prop and renders it through `Loaded` — one owner of the query, not two.
- **TBL-8** — `UserTable` receives `onSelect` and calls it in the row/`View details` item; `selectedUser`/`sheetOpen` do not exist in the table. The page mounts `<UserDeepLink resourceId={search.resourceId} onClose={...} />` next to the list — full wiring in Scenario 5 of 04-routes-app-shell.md.
- **TBL-7** — composed `Sheet` from react-ui (`Sheet.Header`/`Sheet.Body`/`Sheet.Footer`). Content density decides the width variant; on native, `TurySheet(detent: .medium)`, with `detents: [.medium, .large]` when the content can grow; if no react-ui size fits, that is the signal to split the content, and to tell the person what is missing (`turystack-frontend-primitives-pattern` › `USO-3`) — never a change to react-ui, never a width pinned with a workaround in the app.

- **TBL-9** — the counts read is generated into the `~sdk` like any read: the generator names its hook after the operation, so `GET /console/invoices/counts` (operation `getInvoiceCounts`, `API-10`) is `useGetInvoiceCounts` — the exact name is whatever the generated SDK exports, never one written by hand. It receives the route's search **whole** (`RTE-6`) plus `by: 'status'`; it does not clear the `status` filter itself, because the backend already leaves the counted field's own filter out — so `Pending 3` stays the count of pending under every other filter on screen. It is wrapped in `useDataOutcome` like any read, and `Tabs.Trigger`'s `count` takes `counts.data.by[status]` only on `success`, the `All` trigger `counts.data.total` — `undefined` otherwise, so no badge rather than a false `0`. A filter option's `count`, a `FilterChip`'s `count` and a `Stat`'s `value` (through `NumberText`, `TXT-8`) read the same response; a `Stat` is `loading` while it is pending. An option shows a number only for a field the read's `by` enum lists (`LST-4`).

- **TBL-11** — the table hands one handler to both ends: `onRowClick={handleView}` on react-ui's `Table` and `onView={handleView}` on the row menu component (`<RoleActions onEdit={handleEdit} onView={handleView} … />`), whose `ActionMenu` opens with `{ id: 'view', label: tApp('viewDetails'), leftSection: <EyeIcon size={16} /> }` and follows with `{ id: 'edit', disabledReason: write.reason ?? reasonOf(row.can.update) }`. The address tells the two apart: `?role=<id>` is the details, `?role=<id>&mode=edit` the form. `gate:row-opens-details` fails a feature's `Table` with no `onRowClick`, with a row click that is not the menu's View details (`onView={handleView}`, a menu written in the table whose first action, `id: 'view'`, calls the handler, or a menu component handed the callback the handler calls), or without `useRowActionsColumn`, and a `*-actions.tsx` whose `ActionMenu` does not open with `id: 'view'` (read through the function that filters the list, too).
- **TBL-12** — `tableSortOf(listQuery, list, handleListChange)` of `packages/web-ui` hands the table `sort` and `onSortChange`: it reads the order in force with the codec (`fromSearchParameters`, the default included) and writes the next one with it, back on the first page; a column the shape's `SortSchema` does not allow throws, as the API would refuse it. Each sortable column is `sorter: true` with `key` equal to the API's field (`key: 'created_at'`). `gate:table-sort` fails a feature's paged `Table` (one with `pagination`) without `sort` and `onSortChange`, a `sorter: true` column whose `key` the list's shape (the `*ListQuery` the table imports) does not sort by, a shape whose sort fields differ from the contract's for the same `operationId`, and a `kind: 'list'` route of a contract whose query declares no `sort: SortSchema(`.
- **TBL-13** — the sheet renders the details component (`<RoleDetails role={role} />`) with the record alone, and `<Sheet.Footer>` with the first two of the record's actions — the hook that builds the row menu's list (`useOrderActions(order)`) builds the footer's, so the verdicts, the reasons and the dialogs are one. `gate:row-opens-details` fails a `*-details.tsx` or `*-sheet.tsx` under `src/features/` with a `<Button` or an `<ActionMenu` outside `<Sheet.Footer>` or a `footer={…}` prop, with an `<ActionMenu` in it, or with a third button there. A button with `href` or `variant="link"` and the way out of an outcome (`notFoundAction`, `errorSection`) are not actions.

- **TBL-10** — the app reads with TanStack's `useInfiniteQuery`: its options are the operation's `list<Resource>.infinite(params)`, which the generator writes where the document declares `x-pagination`: the key — `list<Resource>.key()` matches it, so a write that marks the list stale reads every loaded page again — the first page and the next one, in the mode the contract answered. `useInfiniteDataOutcome` of `@turystack/react-hooks` turns it into `{ outcome, hasMore, loadingMore, onLoadMore }`; the app adds `failedMore: query.isFetchNextPageError`, and `select` flattens the pages keeping each record once by its id. The piece renders react-ui's `List` with `outcome` and `infinite={{ hasMore, loadingMore, onLoadMore, error: failedMore, errorSection, loadingMoreText, loadMoreText, endReachedSection }}` — `List` owns the sentinel, the `Loader` row (a `status`) and the focusable "Load more". In this project, `UserSessionList` of `packages/web-ui`.

**Charts.** A chart is `Chart` (line, area, bar — `orientation="horizontal"` for
a ranking — or `type="donut"`) and a KPI tile's trend is `Sparkline`, both from
`@turystack/react-charts`: drawn with ECharts and themed by react-ui's tokens
(`--chart-1…5`), so light and dark follow the app. A `Chart`'s `title` is
required — it is what assistive technology reads; a `Sparkline` is decorative
unless it carries information, and then it takes `label`, which gives it an
accessible name. Its stylesheet loads after
`@turystack/react-ui/styles.css`, and the screen that draws it is a lazy route,
so ECharts stays out of every other screen's entry bundle (`PRF-4`). A chart
library of the app's own, or an SVG drawn by hand, is a second chart with
none of those decisions.

A table backed by a query takes `outcome`, not `items` — the two are mutually
exclusive in the type, and `items` is what remains for rows that came in as a
prop. With `outcome`, the header, the columns and the pagination stay in place
through all five states, which is the reason a failed read belongs *inside* the
table rather than in place of it: the screen does not shrink and grow between
two accounts. `loading` follows the same split — with `outcome` the primitive
decides between skeleton rows and an overlay over rows that are still valid, and
a real-time event turns neither on. **[UST-2, UST-10, UST-11]**

### ✅ How to do it

**Scenario 1 — columns with `width` + truncation + compact actions:** `[TBL-1]`
```tsx
// src/features/users/components/user-table/user-table.tsx
import { Table, type TableColumns, Typography } from '@turystack/react-ui'

import { useRowActionsColumn } from '@acme/web-ui'

import type { User } from '@/~sdk/types/user'

import { UserRowActions } from '@/features/users/components/user-row-actions/user-row-actions'
import { UserStatus } from '@/features/users/components/user-status/user-status'

import type { UserTableProps } from './user-table.types'

export function UserTable({ onDelete, onEdit, refreshing, users }: UserTableProps) {
  // the row actions: the project's one "Options" column — the "…" centred in
  // its cell, pinned right (ux-pattern D9); never an actions column by hand
  const actionsColumn = useRowActionsColumn<User>((user) => (
    <UserRowActions onDelete={onDelete} onEdit={onEdit} user={user} />
  ))
  const columns: TableColumns<User> = [
    {
      key: 'name',
      label: 'Name',
      width: 220, // variable text: fixed width…
      selector: (user) => <Typography truncate>{user.name}</Typography>, // …+ truncation
    },
    {
      key: 'email',
      label: 'E-mail',
      width: 260,
      selector: (user) => <Typography truncate>{user.email}</Typography>,
    },
    {
      key: 'status',
      label: 'Status',
      width: 120, // predictable content: a tight width
      selector: (user) => <UserStatus status={user.status} />,
    },
    actionsColumn,
  ]

  // the query lives one level up and arrives as one value; the five states
  // are the primitive's to paint
  return <Table columns={columns} itemKey="user_id" outcome={outcome} />
}
```

**Scenario 2 — toolbar with a search contract, internal CSV and an intent placeholder:** `[TBL-2, TBL-3, TBL-4]`
```tsx
// src/features/users/components/users-toolbar/users-toolbar.types.ts
import type { ListUsersParams } from '@/~sdk/user/list-users'

export type UsersToolbarProps = {
  value: ListUsersParams // EXACTLY the route's search object
  onSearchChange: (next: ListUsersParams) => void // the ONLY exposed callback
}
```
```tsx
// src/features/users/components/users-toolbar/users-toolbar.tsx
import { listToQuery, queryToList } from '@turystack/query-dsl'
import { Flex, Input, Select } from '@turystack/react-ui'

import { OrganizationSelect } from '@/features/organizations/components/organization-select/organization-select'

import type { UsersToolbarProps } from './users-toolbar.types'

const STATUS_OPTIONS = [
  { label: 'Active', value: 'active' },
  { label: 'Blocked', value: 'blocked' },
]

export function UsersToolbar({ onSearchChange, value }: UsersToolbarProps) {
  const status = queryToList<string>(value.status) // URL wire → list, INSIDE the toolbar, by the lib
  const statusValue = status?.operator === 'in' ? status.values : undefined

  function handleSearchTermChange(term: string | null) {
    onSearchChange({ ...value, page: undefined, search: term ?? undefined }) // always the COMPLETE object
  }

  function handleStatusChange(next: string[]) {
    onSearchChange({
      ...value,
      page: undefined, // the page reset lives in the merge — that is why the contract is the complete object
      status: next.length > 0 ? listToQuery({ operator: 'in', values: next }) : undefined, // array → wire: the URL's grammar
    })
  }

  function handleOrganizationChange(organizationId: string | null) {
    onSearchChange({ ...value, organization_id: organizationId ?? undefined, page: undefined })
  }

  return (
    <Flex gap="md">
      <Input
        debounce
        onChange={handleSearchTermChange}
        placeholder="Search by name or e-mail"
        value={value.search}
      />
      <Select
        mode="multiple"
        onChange={handleStatusChange}
        optionLabel="label"
        optionValue="value"
        options={STATUS_OPTIONS}
        placeholder="Filter by status" // intent, never "All statuses"
        value={statusValue}
      />
      <OrganizationSelect
        mode="single"
        onChange={handleOrganizationChange}
        placeholder="Filter by organization"
        value={value.organization_id}
      />
    </Flex>
  )
}
```

**Scenario 3 — row actions menu, decided by the row's `can`:** `[TBL-5]`
```tsx
// src/features/users/components/user-row-actions/user-row-actions.tsx
import { Button, DropdownMenu } from '@turystack/react-ui'
import { Ellipsis } from 'lucide-react'

import { useErrorText } from '@turystack/react-i18n'
import { Permission } from '@/~sdk/types/permission'

import { isActionOffered } from '@/support/action-offer/action-offer'
import { Protected } from '@/ui/protected/protected'

import type { UserRowActionsProps } from './user-row-actions.types'

export function UserRowActions({ onDelete, onDetails, onEdit, user }: UserRowActionsProps) {
  const { reasonOf } = useErrorText()
  const offersDelete = isActionOffered(user.can.delete)
  const offersEdit = isActionOffered(user.can.edit)

  function handleDetails() {
    onDetails?.(user) // an optional callback does NOT hide the item — it fires with ?.
  }

  function handleEdit() {
    onEdit?.(user)
  }

  function handleDelete() {
    onDelete?.(user)
  }

  return (
    <DropdownMenu>
      <DropdownMenu.Trigger asChild>
        {/* icon-only ⋯, named after the row it acts on */}
        <Button ariaLabel={`Options for ${user.name}`} size="icon-sm" variant="ghost">
          <Ellipsis />
        </Button>
      </DropdownMenu.Trigger>
      <DropdownMenu.Content align="end">
        <DropdownMenu.Item onClick={handleDetails}>View details</DropdownMenu.Item>
        {/* the row already says whether it can be edited: user.can.edit came with
            the list response — opening the menu asks the API nothing. Its state
            takes the item out; a plan, a limit or a role leaves it inert */}
        {offersEdit && (
          <DropdownMenu.Item disabledReason={reasonOf(user.can.edit)} onClick={handleEdit}>
            Edit
          </DropdownMenu.Item>
        )}
        {offersDelete && <DropdownMenu.Separator />} {/* destructive last, always separated by a divider */}
        {offersDelete && (
          <Protected permissionIds={[Permission.USERS_DELETE]}>
            {/* renderer form: without the permission the item stays, inert, carrying
                the permission's reason; with it, the verdict's reason decides */}
            {({ reason }) => (
              <DropdownMenu.Item
                disabledReason={reason ?? reasonOf(user.can.delete)}
                onClick={handleDelete}
                variant="destructive"
              >
                Delete
              </DropdownMenu.Item>
            )}
          </Protected>
        )}
      </DropdownMenu.Content>
    </DropdownMenu>
  )
}
```

**Scenario 4 — detail sheet: deliberate source in the props contract + density:** `[TBL-6, TBL-7]`
```tsx
// src/features/users/components/user-preview-popover/user-preview-popover.types.ts
// a preview popover is NOT addressable and the row ALREADY HAS the fields it shows
// → entity directly, no fetch (the only place this path survives: popover / inline)
import type { User } from '@/~sdk/types/user'

export type UserPreviewPopoverProps = {
  user: User
  children: ReactNode // the trigger
}

// src/features/invoices/components/invoice-details-sheet/invoice-details-sheet.types.ts
// a sheet opened from a row is addressable (?resourceId=…) — whoever arrives by
// address has no row in hand → fetch by id inside the sheet, never `invoice: Invoice`
export type InvoiceDetailsSheetProps = {
  invoiceId: string
  open?: boolean
  onChange?: (open: boolean) => void
}
```
```tsx
// src/features/invoices/components/invoice-details-sheet/invoice-details-sheet.tsx
import { useDataOutcome } from '@turystack/react-hooks'
import { Loaded, Sheet } from '@turystack/react-ui'

import { useGetInvoice } from '@/~sdk/invoice/get-invoice'

import { InvoiceSummary } from '@/features/invoices/components/invoice-summary/invoice-summary'
import type { InvoiceDetailsSheetProps } from './invoice-details-sheet.types'

export function InvoiceDetailsSheet({ invoiceId, onChange, open }: InvoiceDetailsSheetProps) {
  // one outcome derived from the query — never { data, error, isPending } decided by hand
  const query = useGetInvoice({ invoice_id: invoiceId })
  const outcome = useDataOutcome({ query })

  return (
    // compact single-column detail → md density; lg would demand dense sections/
    // two columns/a nested table (width variant: frontend-primitives-pattern skill)
    <Sheet onChange={onChange} open={open}>
      <Sheet.Header closable>
        <Sheet.Title>Invoice details</Sheet.Title>
      </Sheet.Header>
      <Sheet.Body>
        {/* fetch by id ⇒ the sheet gets pending/denied/not_found/error of its own,
            decided by Loaded in the canonical order (07-ui-states-and-feedback.md) */}
        <Loaded outcome={outcome}>{(invoice) => <InvoiceSummary invoice={invoice} />}</Loaded>
      </Sheet.Body>
    </Sheet>
  )
}
```

**Scenario 5 — tabs with counts from the counts read:** `[TBL-9, TBL-2, RTE-6]`
```tsx
// src/features/invoices/components/invoice-status-tabs/invoice-status-tabs.tsx
import { useDataOutcome } from '@turystack/react-hooks'
import { Tabs } from '@turystack/react-ui'

import { useGetInvoiceCounts } from '@/~sdk/invoice/get-invoice-counts'

import type { InvoiceStatus } from '@/~sdk/types/invoice-status'

import type { InvoiceStatusTabsProps } from './invoice-status-tabs.types'

const LABEL_BY_STATUS = { overdue: 'Overdue', paid: 'Paid', pending: 'Pending' } as const satisfies Record<InvoiceStatus, string>

export function InvoiceStatusTabs({ onSearchChange, value }: InvoiceStatusTabsProps) {
  // ONE read per sliced field, under every filter on screen: the backend
  // leaves the counted field's own filter out — never the loaded rows, never one list call per tab
  const query = useGetInvoiceCounts({ ...value, by: 'status' })
  const counts = useDataOutcome({ query })

  function handleTabChange(next: string) {
    onSearchChange({ ...value, page: undefined, status: next === 'all' ? undefined : next })
  }

  return (
    <Tabs onChange={handleTabChange} value={value.status ?? 'all'}>
      <Tabs.List ariaLabel="Invoice status">
        {/* `total` is the All tab: the list with no status filter */}
        <Tabs.Trigger count={counts.status === 'success' ? counts.data.total : undefined} value="all">
          All
        </Tabs.Trigger>
        {Object.entries(LABEL_BY_STATUS).map(([status, label]) => (
          // pending or failed → no badge at all, never a false 0; a zero is a key and is shown
          <Tabs.Trigger
            count={counts.status === 'success' ? counts.data.by[status] : undefined}
            key={status}
            value={status}
          >
            {label}
          </Tabs.Trigger>
        ))}
      </Tabs.List>
    </Tabs>
  )
}
```

**Scenario 6 — a plain list read page by page:** `[TBL-10, API-7, UST-10]`
```tsx
// apps/console/src/features/account/hooks/use-user-security/use-user-security.ts
const sessionsQuery = useInfiniteQuery({
  // the key, the first page and the next one in the mode the contract answered
  ...listSessions.infinite(),
  enabled: readsSessions,
})
const sessions = {
  ...useInfiniteDataOutcome({ query: sessionsQuery, select: sessionsOf }),
  failedMore: sessionsQuery.isFetchNextPageError,
}

// packages/web-ui/src/features/account/components/user-session-list/user-session-list.tsx
<List
  ariaLabel={t('list')}
  divided
  infinite={{
    endReachedSection: t('endReached'),
    error: sessions.failedMore, // the sessions already read stay on screen
    errorSection: <UserSessionsMoreFailure onRetry={sessions.onLoadMore} />,
    hasMore: sessions.hasMore,
    loadMoreText: t('loadMore'),
    loadingMore: sessions.loadingMore,
    loadingMoreText: t('loadingMore'),
    onLoadMore: sessions.onLoadMore,
  }}
  itemKey="session_id"
  outcome={sessions.outcome}
  renderItem={renderSession}
/>
```

## Detail surfaces

Pick the surface by size and by the context it preserves:

| Case | Surface |
|---|---|
| Quick lookup while the list stays relevant | Sheet/drawer |
| Short edit of a few fields | Modal or compact sheet |
| Dense content, multiple sections or history | Dedicated route |
| Destructive confirmation | `Confirm`; `ActionImpact` when it reaches other records (see 07-ui-states-and-feedback.md) |

Sharing is **not** in that table on purpose: every surface above is addressable
(`ARC-DEL-9`), so "it needs a shareable URL" stopped being an argument for
choosing a route. What decides is density and how much of the list's context the
user needs to keep.

A backoffice tends to preserve table/filters with a sheet; a B2B console alternates
between sheet and route depending on density; an end-user product prefers a route
when the detail is a main experience. This is a heuristic — volume, task and
navigation take precedence over the product's label.

If the row already contains what is needed, pass the entity. Fetch by id only
when the detail demands extra fields, freshness, permission or a slim contract.

### ❌ Never do

```tsx
// ❌ [TBL-1] a column with no width — layout left to the browser's auto-sizing
{ key: 'email', label: 'E-mail', selector: (user) => user.email }

// ❌ [TBL-1] variable text with a fixed width but no truncation — a 28-character id overflows the cell
{ key: 'user_id', label: 'ID', width: 120, selector: (user) => user.user_id }

// ❌ [TBL-11] the row click opens the form — the details are the row's only answer
<Table onRowClick={handleEdit} … />

// ❌ [TBL-11] a row menu with no View details, or one that opens with another action
<ActionMenu actions={[{ id: 'edit', … }, { id: 'delete', variant: 'destructive', … }]} />

// ❌ [TBL-13] a button in the body of the details, and a footer that became the menu
<InvoiceSummary action={<Button onClick={handlePay}>Pay</Button>} invoice={invoice} />
<Sheet.Footer><Button>Pay</Button><Button>Send</Button><Button>Duplicate</Button></Sheet.Footer>

// ❌ [TBL-2] per-field callbacks — the contract is ONE onSearchChange with the complete object
export type UsersToolbarProps = {
  value: ListUsersParams
  onStatusChange: (status: string) => void
  onOrganizationChange: (organizationId: string) => void
}

// ❌ [TBL-2] emits a partial object — wipes every other filter from the route's search
onSearchChange({ status: listToQuery({ operator: 'in', values: next }) })

// ❌ [TBL-3] a UI shape leaking into the route contract — the URL holds the grammar, not an array
onSearchChange({ ...value, status: next }) // next: string[] straight into the URL

// ❌ [TBL-3, LST-2] the toolbar's own parse of the grammar — `!cancelled` and `empty` break it
const statusValue = value.status?.split(',')

// ❌ [TBL-4] an option placeholder instead of intent (copy law: 09-content-i18n.md)
<OrganizationSelect placeholder="All organizations" />

// ❌ [TBL-5, ACC-1] a text trigger that names nothing — every row reads "Options"
<Button size="sm" variant="ghost">Options</Button>

// ❌ [TBL-5] an action in a data column — it is the menu's first item after View details
{ key: 'approve', selector: (order) => <Button onClick={handleApprove}>Approve</Button>, width: 120 }

// ❌ [TBL-5] a request per row to learn what the menu may offer — the row's `can` already says it
const { data: verdicts } = useGetUserPermissions({ user_id: user.user_id }, { enabled: menuOpen })

// ❌ [TBL-5] a plain child inside Protected — it is REMOVED when denied; use the renderer form
<Protected permissionIds={[Permission.USERS_DELETE]}>
  <DropdownMenu.Item onClick={handleDelete} variant="destructive">Delete</DropdownMenu.Item>
</Protected>

// ❌ [TBL-9] counting the loaded page — "Pending 10" for a slice of 4,300
const pendingInvoices = invoices.filter((invoice) => invoice.status === 'pending').length

// ❌ [TBL-9] one list call per tab to read its total — N requests for one grouped answer
const pendingTotal = useListInvoices({ ...value, status: 'pending', limit: 1 }).data?.meta.total_items

// ❌ [TBL-9] a failed counts read shown as zeros — the tabs lie about the data
{counts.status === 'success' ? counts.data.by.pending : 0}

// ❌ [TBL-9] facet counts over a free-text search computed in the client — only the search index knows them (SRC-5)
const facets = groupBy(results.data.data, 'category')

// ❌ [TBL-5] destructive with no divider, before the normal ones, and an item hidden by a missing callback
<DropdownMenu.Content>
  <DropdownMenu.Item onClick={handleDelete}>Delete</DropdownMenu.Item>
  {onDetails && (
    <DropdownMenu.Item onClick={handleDetails}>View details</DropdownMenu.Item>
  )}
</DropdownMenu.Content>

// ❌ [TBL-10] the person's sessions as a table inside a card — a list the settings hold is a plain List read page by page
<Card><Card.Content><Table columns={columns} outcome={outcome} /></Card.Content></Card>

// ❌ [TBL-10, API-7] the next page guessed from the page size — the contract says whether one is left
getNextPageParam: (last, pages) => (last.data.length === 10 ? { page: pages.length + 1 } : undefined)

// ❌ [TBL-10] a failed next page thrown over the whole list — the sessions already read disappear
{query.isError ? <ApplicationReadFailure error={query.error} /> : <List ... />}

// ❌ [TBL-6] fetch by id when the row already has every field the sheet renders,
// AND the surface is not addressable — an extra request + loading with no criterion
// (extra fields/freshness/permission/slim; a deep-linked surface always fetches — RTE-9)
export function UserDetailsSheet({ userId }: { userId: string }) {
  const { data: user } = useGetUser(userId)
  return <Sheet>{/* renders only name + email, which the row already had */}</Sheet>
}

// ❌ [TBL-7] a wide sheet for a compact 3-field single-column form
<Sheet size="lg">
  <UserForm mode="create" />
</Sheet>

// ❌ [TBL-8] the table owning the surface — selection in memory, sheet rendered inside,
// and the address none the wiser (ARC-DEL-9)
export function UserTable({ users }: UserTableProps) {
  const [selectedUser, setSelectedUser] = useState<User | null>(null)

  return (
    <>
      <Table columns={columns} items={users} />
      <UserDetailsSheet open={Boolean(selectedUser)} user={selectedUser} />
    </>
  )
}
```
