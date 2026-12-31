# List Filters

**Concept.** A list's filter, sort and page live in the URL, and the URL speaks
the grammar the API parses — `?status=!cancelled&amount=>=1000&sort=-created_at`.
The rules of that grammar come from `@turystack/query-dsl`, installed in the
app: the route parses the address with its codec, the toolbar writes it back
with its serializers, and the chips show a value already made. The generated SDK
carries the transport and the types, never the rules. Every number the list
shows about itself — a tab's count, a KPI card, a filter option's count — comes
from the resource's counts read, never from the rows that happen to be loaded;
that law is `TBL-9` in 06-data-surfaces.md, and this file only wires it to the
filters. On native the same state lives in the screen's navigation state and
reaches the API through the generated client, in the same wire.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · React ·
> TanStack · @turystack. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-frontend-pattern` › *How
> a section is written*.

**Rules defined here:** `LST-1` · `LST-2` · `LST-3` · `LST-4` · `LST-6`
— the law itself is the *Invariants* table below; every ❌ item cites the id it
violates.

**Retired ids:** `LST-5` — retired, not renumbered: the list's counts are one
law, `TBL-9` in 06-data-surfaces.md, aligned with the backend's counts read.

---

## 🌐 Generic pattern (portable — stack-independent)

**LST-1 — the route parses the address with the shared codec.** A list route
validates its search with the same definition the API parses with, and keeps
the canonical text as its state: whatever a hand-edited URL holds, the screen
sees what the server would accept, or an error — never a third reading.
**[LST-1]**

**LST-2 — a filter is written back by the codec, never by hand.** Every change
the toolbar emits is serialized by the definition's own writers. A query string
assembled at the call site is a grammar nobody declared, and it drifts from the
API's the first time either side gains an operator. **[LST-2]**

**LST-3 — the list's shape is declared once, in the feature.** Which params the
list takes, and their allowed values, are one declaration in the feature built
from the shared schemas, mirroring the endpoint's. The generated client is not
that declaration: it holds the types and the URL, and drops the rules — empty
ranges, repeated operators, relative dates. **[LST-3]**

**LST-4 — the filter bar composes the library; a chip receives its value
made.** The bar and the chips are the UI library's, consumed as they are; each
chip is handed the value already formatted, and the parse stays in the
toolbar. A filter control the library lacks is solved with the controls it
has, and the person is told; never a change to the library (`turystack-harness`
› `HRN-27`). An option shows its
count only when the counts read slices that field — its `by` enum lists it
(`TBL-9`); otherwise the option has no number at all, never one counted in the
client. **[LST-4]**

**LST-6 — a native list keeps the same state in its navigation state.** On
native, filter, sort and page live in the screen's navigation state — restored
by state restoration and by a deep link — and the request is written from it in
the same wire, by query-dsl's grammar through the generated client. A push
notification or a deep link names the resource and opens it on top of its list,
never a list the person then has to search. **[LST-6]**

### Invariants (the law the gates enforce)

| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| LST-1 | A list route's `validateSearch` parses with `fromSearchParameters(shape, raw)` and keeps the canonical wire (`toSearchParameters`) as its search | The same shape in the screen's navigation state (`LST-6`) | constitutional | `gate:list-search-codec` | Scenario 1 / ❌ |
| LST-2 | Filters are written with `toSearchParameters` or the per-type serializers (`listToQuery`, `rangeToQuery`, `dateRangeToQuery`, `sortToQuery`); no `URLSearchParams` built in screen code | web only (the URL wire); the request carries the same wire through the generated client | constitutional | `gate:list-search-codec` | Scenario 2 / ❌ |
| LST-3 | The shape is declared once per list in the feature with query-dsl schemas; the SDK schema never stands in for it | Same | constitutional | `manual` | Scenario 1 / ❌ |
| LST-4 | `FilterBar`/`FilterChip` from `@turystack/react-ui` composed as they are; the chip gets a formatted `value`; a missing control is solved with the ones it has; an option's count only when the counts read's `by` lists its field (`TBL-9`) | native-ui's filter pieces composed as they are; a missing control is solved with the ones it has | constitutional | `manual` | Scenario 2 / ❌ |
| LST-6 | A list's filter, sort and page survive restoration and links wherever it runs (on web, `LST-1`); a push or deep link opens the resource itself, over its list | Filter, sort and page in the screen's navigation state (`NavigationStack` path · Navigation Compose route), serialized in query-dsl's wire by the generated client | constitutional | `manual` | Mobile / ❌ |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack frontend expresses them.

| ID | Law | How this stack expresses it | Mobile (iOS · Android) |
|---|---|---|---|
| `ARC-CTR-8` | One list grammar at every edge. | the app installs `@turystack/query-dsl`; route, toolbar and SDK call meet in its wire | the generated client writes the same wire |
| `ARC-DEL-8` | State that survives a reload lives in the address. | filter, sort and page are the route's search, never `useState` | filter, sort and page live in the screen's navigation state, never in a view's `@State` (`LST-6`) |
| `ARC-CTR-1` | The contract is declared once. | the shape mirrors the endpoint's keys and values; the SDK types the call | same |

---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

**Mechanisms per rule:**

- **LST-1** — the router keeps search values as flat text:
  `createRouter({ parseSearch: parseSearchWith(String), stringifySearch: stringifySearchWith(String) })`
  from `@tanstack/react-router`. The default JSON serializer reads `page=2` as a
  number and writes `"2"` with quotes, which is a third grammar. The route's
  `validateSearch` is `toSearchParameters(shape, fromSearchParameters(shape, raw))`
  flattened to a record: the parse applies the API's rules (throws a `ZodError`
  the route's `errorComponent` renders), the write drops defaults (page 1, the
  default sort, `UTC`) so one state has one URL.
- **LST-2** — the toolbar keeps `value` as the route's wire record (`TBL-2`) and
  converts only at its controls: `queryToList(value.status)` in,
  `listToQuery({ operator: 'in', values })` out; ranges with
  `queryToRange`/`rangeToQuery`, dates with `queryToDateRange`/`dateRangeToQuery`.
  A page reset is `page: undefined` in the same merge.
- **LST-3** — `src/features/{feature}/support/{list}/{list}.query.ts` exports the shape
  object; allowed values are the endpoint's, and its keys the endpoint's param
  names, verbatim. The list hook receives the route's search whole (`RTE-6`).
- **LST-4** — `<FilterBar onClear>` with one `<FilterChip label value onRemove>`
  per filter; the picker inside is a react-ui control (`Select`,
  `DateRangeInput`). A chip's `count` and an
  option's count come from the counts read (`TBL-9`), only for a field its
  `by` enum lists.

### ✅ How to do it

**Scenario 1 — the shape and the route:** `[LST-1, LST-3, RTE-3, RTE-6]`

```tsx
// src/features/orders/support/orders/orders.query.ts — the endpoint's params, with the lib's rules
import {
  DateRangeSchema,
  ListSchema,
  MoneyRangeSchema,
  PaginationSchema,
  SortSchema,
  TimezoneSchema,
} from '@turystack/query-dsl'

export const ordersQuery = {
  status: ListSchema(['pending', 'paid', 'cancelled']),
  amount: MoneyRangeSchema,
  created_at: DateRangeSchema,
  tz: TimezoneSchema,
  sort: SortSchema(['created_at', 'amount'], {
    default: [{ direction: 'desc', field: 'created_at' }],
  }),
  pagination: PaginationSchema({ maxLimit: 50 }),
}
```

```tsx
// src/routes/_app/orders.tsx
import { createFileRoute } from '@tanstack/react-router'
import { fromSearchParameters, toSearchParameters } from '@turystack/query-dsl'
import { Page } from '@turystack/react-ui'

import { OrderList } from '@/features/orders/components/order-list/order-list'
import { OrdersToolbar } from '@/features/orders/components/orders-toolbar/orders-toolbar'
import { ordersQuery } from '@/features/orders/support/orders/orders.query'

export const Route = createFileRoute('/_app/orders')({
  component: OrdersPage,
  // parsed with the API's rules, kept as the canonical wire
  validateSearch: (raw: Record<string, string>) =>
    Object.fromEntries(toSearchParameters(ordersQuery, fromSearchParameters(ordersQuery, raw))),
})

function OrdersPage() {
  const search = Route.useSearch()
  const navigate = Route.useNavigate()

  function handleSearchChange(next: typeof search) {
    navigate({ search: next })
  }

  return (
    <Page>
      <ApplicationPageHeader icon={<PackageIcon size={16} />} title="Orders" />
      {/* the list body of packages/web-ui: tools over rows, spaced by it alone */}
      <ApplicationList
        toolbar={
          <OrdersToolbar onSearchChange={handleSearchChange} value={search} />
        }
      >
        <OrderList params={search} />
      </ApplicationList>
    </Page>
  )
}
```

**Scenario 2 — the toolbar: chips over the codec:** `[LST-2, LST-4, TBL-2, TBL-4]`

```tsx
// src/features/orders/components/orders-toolbar/orders-toolbar.tsx
import { listToQuery, queryToList } from '@turystack/query-dsl'
import { FilterBar, FilterChip } from '@turystack/react-ui'

import type { OrderStatus } from '@/~sdk/types/order-status'

import { OrderStatusPicker } from '@/features/orders/components/order-status-picker/order-status-picker'

import type { OrdersToolbarProps } from './orders-toolbar.types'

export function OrdersToolbar({ onSearchChange, value }: OrdersToolbarProps) {
  const status = queryToList<OrderStatus>(value.status) // wire → control, by the lib

  function handleStatusChange(next: OrderStatus[]) {
    onSearchChange({
      ...value,
      page: undefined, // the reset lives in the merge
      status: next.length > 0 ? listToQuery({ operator: 'in', values: next }) : undefined,
    })
  }

  function handleStatusRemove() {
    onSearchChange({ ...value, page: undefined, status: undefined })
  }

  function handleClear() {
    onSearchChange({ sort: value.sort })
  }

  return (
    <FilterBar onClear={handleClear}>
      <FilterChip
        label="Status"
        onRemove={handleStatusRemove}
        value={status?.operator === 'in' ? status.values.join(', ') : undefined}
      >
        <OrderStatusPicker onChange={handleStatusChange} />
      </FilterChip>
    </FilterBar>
  )
}
```

**Scenario 3 — the tabs and the KPI read the counts read:** `[TBL-9, LST-4, RTE-6]`

```tsx
// src/features/orders/components/order-status-tabs/order-status-tabs.tsx
import { useDataOutcome } from '@turystack/react-hooks'
import { NumberText, Stat, Tabs } from '@turystack/react-ui'

// GET /console/orders/counts?by=status — the name is the operation's own
import { useGetOrderCounts } from '@/~sdk/order/get-order-counts'
import type { OrderStatus } from '@/~sdk/types/order-status'

import type { OrderStatusTabsProps } from './order-status-tabs.types'

export function OrderStatusTabs({ onStatusChange, params, status }: OrderStatusTabsProps) {
  // the list's own filters, search and tz, plus `by` — one call for every tab
  const query = useGetOrderCounts({ ...params, by: 'status' })
  const counts = useDataOutcome({ query })

  // { field: 'status', total, by: { pending, paid, … } } — every status a key, zero included
  function countOf(value: OrderStatus) {
    return counts.status === 'success' ? counts.data.by[value] : undefined
  }

  return (
    <>
      <Stat
        label="Pending orders"
        loading={counts.status === 'pending'}
        value={<NumberText value={countOf('pending')} />}
      />
      {/* `all` is no status filter; the page turns it into `status: undefined` */}
      <Tabs onChange={onStatusChange} value={status ?? 'all'}>
        <Tabs.List ariaLabel="Order status">
          <Tabs.Trigger count={counts.status === 'success' ? counts.data.total : undefined} value="all">All</Tabs.Trigger>
          <Tabs.Trigger count={countOf('pending')} value="pending">Pending</Tabs.Trigger>
          <Tabs.Trigger count={countOf('paid')} value="paid">Paid</Tabs.Trigger>
        </Tabs.List>
      </Tabs>
    </>
  )
}
```

### Mobile (Swift · Kotlin)

The list's state is a value in the screen's navigation state, the twin of the
route's search (`LST-6`); the generated client writes it in query-dsl's wire:

```swift
struct OrdersRoute: Hashable, Codable {   // a NavigationStack destination, restored with the path
  var status: [OrderStatus] = []
  var sort: OrdersSort = .createdAtDesc
  var page = 1
}

let orders = queryClient.query(api.orders.listOrdersQuery(
  status: route.status.isEmpty ? nil : .in(route.status), // the client serializes `status=pending,paid`
  sort: route.sort,
  page: route.page
))
```
```kotlin
@Serializable
data class OrdersRoute(val status: List<OrderStatus> = emptyList(), val sort: OrdersSort = OrdersSort.CreatedAtDesc, val page: Int = 1)
```

A push or a deep link to `orders/{order_id}` pushes the order's screen over its
list (`ARC-DEL-9`); the list keeps its own navigation state underneath.

### ❌ Never do

```tsx
// ❌ [LST-1, LST-3] the SDK schema as the list's rules — `>5;<3` and `now-30d` pass as strings
validateSearch: (raw) => listOrdersQueryParamsSchema.parse(raw)

// ❌ [LST-2] a query string built by hand — a grammar nobody declared
const params = new URLSearchParams({ status: next.join(',') })

// ❌ [LST-2] parsing the wire in the component
const statuses = value.status?.split(',')

// ❌ [LST-1] the default JSON serializer — `page=2` becomes a number, `"2"` comes back quoted
createRouter({ routeTree })

// ❌ [LST-4] changing react-ui to fit a filter — use the controls it has and say what is missing (HRN-27)

// ❌ [TBL-9, API-13] a second list fetched to count — the counts read already answers, under the same filters
const all = useListOrders({ limit: 1000 })

// ❌ [LST-4, TBL-9] an option count for a field the counts read's `by` does not list
<OrderCarrierPicker counts={countCarriersInPage(orders)} />
```
```swift
// ❌ [LST-6] the filter in a view's @State — lost on restoration, unreachable by a deep link
@State private var status: [OrderStatus] = []
```
