# Features, Components & Client State

**Concept.** A business component belongs to a feature, composes primitives and
interprets entities/flows without knowing the router: route state arrives as
props, navigation leaves as a callback. When there is an API, it consumes the
generated SDK. Recurring API-derived rendering becomes a `{Entity}{Concern}`
widget with its own hook and mapping; a primitive wrapper derives props via
`Omit` and never redeclares a parallel contract.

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
- [Client state ownership](#client-state-ownership)
- [Primitive ownership](#primitive-ownership)
  - [❌ Never do](#never-do)

**Rules defined here:** `COM-1` · `COM-2` · `COM-3` · `COM-4` · `COM-5` · `COM-6` · `COM-7` · `COM-8` · `COM-9` · `COM-10` · `COM-11` · `COM-12` · `COM-13` · `COM-L1` · `COM-L2` — the law itself is the *Invariants* table below; every ❌ item cites the id it violates.

---

## 🌐 Generic pattern (portable — stack-independent)

**COM-1 — components belong to a feature.** Units that carry domain meaning
live in `features/{feature}/components/`: lists, cards, forms, filters and
actions. Whoever consumes one names its file; there is no index
(`STR-3`). Another feature takes a feature's components and hooks and
nothing else of it (`STR-2`). Prop-drilling beyond two levels is a signal
to promote the state to the route or to expose a callback along the chain. **[COM-1]**

**COM-2 — API shapes come from the SDK.** When the feature consumes an API,
every prop that carries an entity or a query uses the SDK type — preferring the
entity's main type (`User`, `Organization`) over a list-response item alias.
Never redeclare the shape by hand; slicing (`Pick`/`Omit`/`Partial`, indexed
access) happens in the component's types file, on top of the imported type. The
payload schema also comes from the SDK; every remote access goes through the
generated hooks (see `02-sdk.md` and `05-forms.md`). **[COM-2]**

**COM-3 — the component is router-free.** A component never knows the router: route state (search, params) arrives as props; navigation leaves as a callback (`onSelect`, `onOpenDetails`). The route is the only layer that wires those props to the router — including for navigating (see `04-routes-app-shell.md`). **[COM-3]**

**COM-4 — prop conventions.** Data props are named after the entity (`user`, `users` — plural for arrays); callbacks are prefixed `on*` (`onSelect`, `onSubmit`, `onCancel`); state booleans are positive and unprefixed (`open`, `loading`, `disabled` — never `isOpen`/`isLoading`); control props and callbacks are optional when the component still renders safely (`open?`, `onOpenChange?`, `onSuccess?`) and are called with `?.` — entity props required to render stay mandatory. An absent optional callback does **not** hide the action nor short-circuit the render, and neither does a missing permission, plan or limit: the action renders inert with its reason. The one thing that takes it off the surface is the record's own state, read from its `can` (`ARC-ERR-9`, see `07-ui-states-and-feedback.md`) — never the fallout of a missing callback. Slots take `ReactNode` (`header?: ReactNode`) or a render prop (`renderRow?: (row: T) => ReactNode`). **[COM-4]**

**COM-5 — a wrapper derives from the primitive.** A business component that wraps a primitive derives its public props from the **primitive's exported type**, omitting only what it manages internally (`Omit`) — it never redeclares a parallel contract (`value`/`onChange`/`placeholder`/`disabled` by hand). This holds especially for entity selects: they inherit the contract of the library's `Select`, encapsulate options/loading/search, and support the `single` and `multiple` modes when the entity is naturally selected both ways. **[COM-5]**

**COM-6 — a `{Entity}{Concern}` widget is mandatory once boilerplate emerges.** Recurring API-derived rendering — enum→display mapping (status → tone + label), API-backed options (a select populated by a listing query), fetch + fallback (avatar with initials, logo with placeholder), domain-governed formatting — **must** become a `{Entity}{Concern}` business widget (`UserStatus`, `OrganizationSelect`, `UserAvatar`) that owns its own hook **and** its own mapping, with an almost empty prop surface. Trigger: extract when **two** of three hold — (a) enum→display mapping; (b) fetch or fallback; (c) it appears in 2+ places (or clearly will). The hook is for a widget that exists once per screen (a select's options); one rendered per row takes the record and reads nothing (`API-12`). An entity has **one** identity widget (picture or initials, name, main line) and it is the same piece in the table, the panel, the dialog and the options and chosen value of a select. Distinct from the "dumb" component (`UserCard` receiving `user: User`): the encapsulated widget owns *fetching* and *interpretation*, not just layout. **[COM-6]**

**COM-7 — premature extraction is a bug too.** Zero or **one** trigger condition → inline is the right call. These stay inline: (1) trivial render — no mapping, fetch or fallback; (2) composition coupled to the parent's state; (3) page-specific composition that will not repeat; (4) UI-only visual rule that is not a domain concept; (5) one-off list with the entity already in scope. Purely presentational formatting (currency, document, copyable value) uses a **neutral** primitive from the library or from `src/ui/`, never a per-entity wrapper. **[COM-7]**

**COM-8 — destructive confirmation is composed, and shows what it reaches.** Confirming a destructive action composes the library's shared confirmation primitive — never a modal reassembled by hand; a typed-confirmation rule only if the product explicitly requires it. When the action reaches other entities, the confirmation is the library's impact confirmation, showing the **blast radius** read from the backend before the confirm is offered (`ARC-CON-11`, contract in `07-ui-states-and-feedback.md`) — the component never counts the impact itself; when it reaches nothing else, the plain confirmation. Its copy states the consequence and whether it can be undone, never `Are you sure?` (`UST-7`). The failure of the confirmed action shows inside the confirmation, which stays open — never a toast behind it (`UST-6`, `11-error-handling.md`). The confirmation takes its platform's form, which the primitive owns: on the web a centered alert dialog; on iOS a confirmation dialog anchored to the control that opened it (a popover with its arrow on that control; a tap outside cancels); on Android a centered dialog with text buttons, the confirm on the trailing side. **[COM-8]**

**COM-9 — states are first-class.** Every component that renders asynchronous data handles loading, empty and error explicitly — happy-path-only does not ship. The full matrix of the five realities (loading/empty/error/partial/success) and mutation feedback are law in `07-ui-states-and-feedback.md`. **[COM-9]**

**COM-10 — a field with a uniqueness rule becomes its own input component.** A
field the backend constrains to be unique gets a `{Entity}{Field}Input`
(`ProductNameInput`, `OrganizationSlugInput`, `UserEmailInput`) that owns the
availability read, its states and the reason it renders. This extraction is
**mandatory at the first occurrence**: it overrides the 2-of-3 trigger of
`COM-6` and the "one-off stays inline" of `COM-7`, because what is being
contained is not boilerplate but a **rule** — a domain constraint with two
implementations is two rules, and the copy is the one that diverges the day the
rule gains a condition.

The verdict comes from the contract's availability read (`ARC-CTR-1`; endpoint
standard is `turystack-backend-pattern` › `CTL-8`). A listing filtered in the
consumer is never the check: it is the same defect `ARC-CON-11` names for a
blast radius — the consumer re-deriving what the authority owns, silently, in
the direction of under-reporting. A missing endpoint is a contract blocker
(`ARC-CTR-5`), not a license to reconstruct the rule client-side.

The read is **advisory and non-binding**: the constraint at the authority is
what decides (`ARC-CON-4`), so the submit still handles the uniqueness code
the write throws when the value is taken (`product.name_already_exists`,
`FRM-11`) — a duplicate value, not an edit conflict — and two people typing the
same value at once stays an expected race, not a defect. Six consequences follow, in order:

1. the value **always** leaves through `onChange`
   (`turystack-frontend-primitives-pattern` › `PROP-7`). What an
   unavailable value loses is its **validity**, never its emission — a
   component that swallows the emission leaves the form holding the last
   available value while the screen shows another, and the submit writes the
   stale one in silence, which is a worse failure than the one the check was
   built to prevent;
2. the verdict leaves on its own channel, carrying the catalogue's `code` and
   `message` (`ARC-ERR-2`, `ARC-ERR-6`) — never a sentence written inside the
   component, which would drift from the one the write throws;
3. the component renders its own reason inline (`ARC-ERR-9`), so it states the
   block on its own and works outside a form;
4. `checking` gates the submit exactly as a pending mutation does (`FRM-7`);
   without it the user beats the debounce and submits before the verdict;
5. a **failed** read is not a taken value. Unknown fails open and lets the
   submit through, because refusing is the authority's job — the read has five
   outcomes and `error` is not `success` carrying a `false` (`ARC-ERR-8`);
6. in edit, the read excludes the record being edited, or every form collides
   with itself.

The counter-case is real and follows `COM-7`: when losing the submit costs the
user nothing — a single-field form, a value retyped in two seconds — the
"already taken" error on submit already says it, and the probe is premature extraction
wearing a rule's clothes. The check earns its place when the submit carries work
already done. **[COM-10]**

**COM-11 — a component's name carries its whole subject.**

A name that ends in a generic noun — `List`, `Setting`, `Settings`, `Menu`,
`Form`, `Table`, `Card`, `Sheet`, `Modal`, `Dialog`, `Panel`, `Section`,
`Switcher`, `Picker`, `Toolbar`, `Actions`, `Detail`, `Details`,
`Verification`, `Badge`, `Badges`, `Summary` — starts with the entity it is
about, the way the contract names it (an exported `z.object` of a domain's
entity schema, `domains/**/*.schema.ts`, singular or plural), or with
`Application` for a piece of the app itself that runs signed out. `NameSetting`
says what it edits and not whose; in a project with three apps and a shared
`packages/web-ui`, "whose" is the half that tells two pieces apart:
`UserNameSetting`, `UserTimeZoneSetting`, `UserPasswordSetting`,
`UserContactVerification`, `UserAccountMenu`, `ApplicationLocaleSwitcher`,
`RoleForm`. Folder and files follow the name (`user-session-list/user-session-list.tsx`).

The gate proves the prefix is an entity; which entity is the owner is review.
`SessionList` passes it, because `session` is an entity — and it is still
`UserSessionList`, because the session is the user's. **[COM-11]**

**COM-12 — a screen model holds state and derivation, and never requests.**

The screen model is the mobile twin of a hook: an `@Observable` class in
Swift, a state holder exposing `StateFlow` in Kotlin. It keeps what the screen
is doing (a draft, a step, a selection) and derives what it shows (issues by
field, a label). The request is the screen's: it reads and writes through the
native-molda client's server state (`MoldaQuery` / `molda-query`, the twin of React
Query) and hands the model values. A model that holds the client becomes a
second cache nobody invalidates. On the web the same holds for the hooks of
`packages/web-ui` (`STR-10`). **[COM-12]**

**COM-13 — what one product decided about its interface is declared once, where a gate reads it.**

A product has standing decisions no law makes for it: every button with an
icon, a supplier never named, a confirmation of its own over the library's.
Said in a conversation, each one is broken again by the next screen, and the
person repeats it. So the decision is written in the project — the root
`package.json`, `turystack.interface` — and the gates hold every screen to it;
what a gate cannot read is a line in the project's own decisions page, read
before a screen is built. When a person corrects one screen, ask what the
correction is: a broken law (cite it), this product's decision (declare it,
then sweep every screen for it), or that place alone. A decision never enters
this skill, and never contradicts a law. **[COM-13]**

**Stack lints (React/JSX/TS — they invert in another stack):**

**COM-L1 — handlers named `handle*`.** Event/callback props in JSX take only named functions: `function handleSelect() { ... }` in the component body, or a direct reference to an already-named function (e.g. `disclosure.open`). An inline lambda (`onClick={() => ...}`, `onChange={(next) => { ... }}`) is banned. **Render** callbacks (`.map`, a column's `render`, render props) are not event handlers and stay inline when trivial. **[COM-L1]**

**COM-L2 — no redundant nullish fallback.** Do not coerce an optional value out of habit: if the target prop accepts `undefined`, the value passes straight through (`open={open}`, never `open={open ?? false}`). Use `??` only when the fallback intentionally changes behavior **and** the target type requires a concrete value (e.g. `options` requires an array; `null` → `undefined` required by the type). **[COM-L2]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| COM-1 | A business component lives in `features/{feature}/components/`; another feature imports only the component's or the hook's own file (`STR-2`) | `Features/<Subject>/Components/` (iOS) · `features.<subject>.components` (Android); outside, only the `public` surface | constitutional | `gate:direct-imports` | Scenarios 1–2 / ❌ |
| COM-2 | When there is an API, entity/query shapes come from the SDK; never redeclared; sliced on top of the imported type | An app's component takes the Molda-generated type; a `packages/mobile-ui` component takes plain fields (`name`, `email`), never the SDK object | constitutional | `gate:derived-internal-type` · `manual` | Scenarios 1, 3 / ❌ — the gate refuses a bare `string`/`number`/`boolean` member of a `*.types.ts` named like a field of an entity schema; a shape restated under another name stays review |
| COM-3 | A component never imports `Route` and never navigates; it receives props and emits callbacks | A view never navigates: values and closures in; the screen moves the navigation path | constitutional | `biome:noRestrictedImports` | Scenario 2 / ❌ |
| COM-4 | Data props named after the entity; `on*`; positive unprefixed booleans; optionals called with `?.`; neither a missing callback nor a failed check removes the action | Same: data named after the entity, `on*` closures, positive booleans, optional events called with `?()` · `?.invoke()` | constitutional | `manual` | Scenarios 2, 4 / ❌ |
| COM-5 | A wrapper derives its props from the primitive's exported type with `Omit`; never a parallel contract | A wrapper takes the native-ui component's own parameters; never a parallel contract | constitutional | `gate:no-parallel-contract` | Scenario 3 / ❌ |
| COM-6 | Recurring API-derived rendering (2-of-3 trigger) becomes a `{Entity}{Concern}` widget with its own hook + mapping | Same trigger: a `{Entity}{Concern}` view with its own query helper and mapping | constitutional | `manual` | Scenario 3 / ❌ |
| COM-7 | Zero-or-one trigger condition → inline; five counter-cases; neutral formatting stays generic | Same | constitutional | `manual` | Scenario 5 / ❌ |
| COM-8 | Destructive confirmation composes the shared `Confirm` (`ActionImpact` when its route declares `impact: 'read'`); never a reassembled modal; copy states consequence and reversibility; a failure stays inside it | Composes native-ui's `TuryConfirm` (`TuryActionImpact` for a route with `impact: 'read'`): iOS a confirmation dialog anchored to its trigger, Android a centered dialog with text buttons; never a reassembled alert | constitutional | `gate:no-reassembled-confirm` · `manual` | Scenario 4 / ❌ |
| COM-9 | Explicit loading/empty/error in every component with asynchronous data | Same, from `QueryState` | constitutional | `test:five-outcomes` | Scenario 1 (law in `07-ui-states-and-feedback.md`) |
| COM-10 | A field with a uniqueness rule becomes a `{Entity}{Field}Input` owning the contract's availability read; advisory, fails open, emits value and verdict on separate channels | Same: a `{Entity}{Field}Input` owning the availability read; advisory, fails open | constitutional | `manual` | Scenario 6 / ❌ |
| COM-11 | A component name ending in a generic noun (`List`, `Setting`, `Menu`, `Form`…) starts with a contract entity (with or without its domain's prefix, or a kind of it: `SaleInvoiceTable`), with what its feature is about (`features/orders` → `OrderTable`) or with `Application`; `account`, `home` and `settings` are places, never a subject; which entity owns it is review | Same names on both platforms (`UserNameSetting`, `UserSessionList`) | constitutional | `gate:component-subject` | ❌ |
| COM-12 | A screen model (the mobile hook) holds state and derivation and never requests; the screen reads and writes through server state | An `@Observable` class (Swift) · a `StateFlow` holder (Kotlin) in `ScreenModels/` · `features.<subject>.models`; no `MoldaQuery`, `QueryClient`, facade or HTTP client — the screen runs the request | constitutional | `gate:screen-model-no-request` | ❌ — the gate refuses, in `ScreenModels/` · `features/<subject>/models/`, an import of `MoldaQuery` or an HTTP client (`io.ktor…api…` is Ktor, not the SDK), a `QueryClient`, an HTTP client or transport (`HTTPClient`, `URLSessionTransport`, `KtorHttpTransport`), `ClientConfiguration`, and a `<Name>Api` held or constructed (`let api = StoreApi(…)`); native-molda's runtime types and the generated types (`StoreApi.Profile`) stay allowed |
| COM-13 | A product's standing interface decision is declared in the project (`turystack.interface` in the root `package.json`: `buttonIcon`, `forbiddenCopy`, `wrappedPrimitives`, `exceptions` with their reason) and every screen is held to it | Same decisions, read by review | constitutional | `gate:button-icon` · `gate:forbidden-copy` · `gate:wrapped-primitive` · `manual` | ❌ |
| COM-L1 | An event prop in JSX takes a named function (`handle*`/reference); inline lambda banned | web only (JSX) | stack lint | `grit:no-inline-handler` | Scenarios 2, 4 / ❌ |
| COM-L2 | No `?? false`/`?? ''` when the target accepts `undefined` | web only | stack lint | `grit:no-redundant-fallback` | Scenarios 3–4 / ❌ |

---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated. **Never copy a comment into the code**: feature, route and screen code carries none, and doc comments live only on reusable code (`STR-12`).

**Mechanisms per rule (React 19 · TanStack · `@turystack/react-ui`):**

- **COM-1** — the component lives in `src/features/{feature}/components/{component}/`
  with `{component}.tsx` and `{component}.types.ts`. A sibling, a route and
  another feature name the same file,
  `@/features/users/components/user-card/user-card`. Helpers live in
  `features/{feature}/support/`, private to the feature (`STR-2`). Missing primitive or prop →
  solve it with what `@turystack/react-ui` has and tell the person what is missing
  (`turystack-harness` › `HRN-27`); a project primitive in `src/ui/` (or
  `packages/web-ui` when several apps need it) only when they ask — never a change
  to react-ui, never a workaround with `className`. UI boolean → `useDisclosure`
  (`@turystack/react-hooks`, re-exported by `@turystack/react-ui`); dismissible
  container with a form → `useUnsaved` (`@turystack/react-ui`, `FRM-13`). Action gated by
  permission → `<Protected permissionIds={[...]}>`.
- **COM-2** — `import type { User } from '@/~sdk/types/user'`: always the main type (`User`, `Organization`), never `ListUsersData['data'][number]`. Same for listing params (`ListUsersParams`). Slicing in the component's `.types.ts` (`User['status']`, `Pick<User, ...>`). Zod from `~sdk` with `standardSchemaResolver` when there is a form (see `05-forms.md`). Every read/write through the generated hooks (`useListUsers`, `useCreateUser`) — no `fetch`/`axios`; a symbol missing after `api:generate` is a backend blocker (see `02-sdk.md`).
- **COM-3** — `createFileRoute`, `Route.useSearch`, `Route.useParams` and `useNavigate` from `@tanstack/react-router` exist **only** in `src/routes/` (see `04-routes-app-shell.md`). The route wires `onSelect` to a `navigate({ to: ... })`; the component never knows a router exists.
- **COM-4** — alphabetical prop destructuring; `onDelete?.(user)` in the handler; the button renders even with `onDelete` `undefined`. `<Protected>` does not remove it either — it renders it inert with the reason (see `12-security-permissions.md`); what the state rules out leaves through `isActionOffered` · `offeredActions` (`07-ui-states-and-feedback.md`). Slots typed `ReactNode` in the `.types.ts`.
- **COM-5** — the public type is born from `Omit<SelectProps<...>, 'debounce' | 'infinite' | 'onSearchChange' | 'optionGroup' | 'optionLabel' | 'optionValue' | 'options' | 'outcome' | 'searchable'>`: the internal plumbing goes out, and `value`, `defaultValue`, `onChange`, `mode`, `placeholder`, `disabled`, `size` are **inherited**, never retyped (a single select clears via `value = null`). The same holds for any wrapper of a `@turystack/react-ui` primitive (contracts in the `frontend-primitives-pattern` skill).
- **COM-6** — `{Entity}{Concern}` naming: `UserStatus`, `UserAvatar`, `OrganizationSelect`, `RoleBadge`, `PaymentMethodIcon`. The widget concentrates the mapping (`Record<Status, Variant>`) and the fallback; a select reads its options with its own SDK operation (`listOrganizations`), one page and what was typed (`API-13`), and a widget drawn per row calls none (`API-12`); every consumer becomes a one-liner: `<UserStatus status={user.status} />`.
- **COM-7** — the five counter-cases are in Scenario 5. Repeated presentational formatting (currency, document, copyable value) belongs in a neutral primitive from the library/`src/ui/` — do not create `InvoiceAmount` for what a generic currency primitive already solves.
- **COM-8** — `Confirm` from `@turystack/react-ui` controlled by `useDisclosure` from `@turystack/react-hooks` for the radius-free case; `onConfirm` returns the mutation's promise, so a rejection keeps the dialog open with its message and a success closes it through `onClose`; `ActionImpact` (which composes `Confirm`) fed by the SDK hook of `GET /{resources}/{id}/impact?action=<verb>` through `useDataOutcome` when the action reaches other records (Scenario 7 of `07-ui-states-and-feedback.md`). Never an `impact` hand-rendered in `Confirm`'s `content` or in a `Modal`. The confirmed mutation's error shows its translated text, `errorText(error)`, inside the confirmation (see `11-error-handling.md`); pending and success feedback in `07-ui-states-and-feedback.md`.
- **COM-9** — early returns in the order `isPending` → `error` → empty, with `Skeleton`/`Loader`, `Alert` and the empty message before the happy path. Full matrix, pagination by `meta.mode` and mutation feedback in `07-ui-states-and-feedback.md` and `02-sdk.md`.
- **COM-10** — `src/features/products/components/product-name-input/`. Public type from `Omit<InputProps, 'debounce' | 'loading' | 'rightSection'>` (`COM-5`: only the plumbing it manages goes out — `value`, `defaultValue`, `onChange`, `placeholder`, `disabled`, `size` stay inherited), plus `excludeProductId?` and `onAvailabilityChange?: (availability: {Entity}{Field}Availability) => void`. The probe is `useGetProductAvailability` from `~sdk` with `{ enabled }` in its options — never `useListProducts` (see `CTL-8` in the backend skill). The debounce is on the **probe**, never on the emission: `useDebounceValue` from `@turystack/react-hooks` feeds the query's `value`, while `onChange` forwards the keystroke straight through (`Input`'s own `debounce` prop would delay the emission too — that is the swallowed-value failure of `COM-10`). Status is `idle | checking | available | taken`, and it is derived from the query, not stored in state (`ARC-CTR-7`); it reaches the parent through an effect keyed on the derived status, with `useEventCallback` stabilising the parent's handler — the verdict arrives from the network, so there is no interaction to hang it on, and an unstable handler identity would re-fire it on every parent render. While `checking`, a `Loader` goes in the `rightSection`, never the `Input`'s `loading`: that prop disables the field, and a disabled field drops the focus of whoever is still typing. Inside a form, the consumer maps `taken` to `setError(field, { message: errorText(reason) })` and `available` to `clearErrors(field)`, and adds `checking` to the in-flight gate of `FRM-7` (see `05-forms.md`).
- **COM-L1** — extract a `function handle*` in the component body; a named reference coming from a hook (`confirm.on`) is valid. A render `.map` and a `Table` column's `render` are not event props — they stay inline.
- **COM-L2** — with `open?: boolean` on the primitive, `open={open}` passes straight through. `?? []` for a mandatory `options: Option[]` and `?? undefined` to convert `null` → `undefined` are intentional — allowed.

### ✅ How to do it

**Scenario 1 — list component: SDK + composition + explicit states:** `[COM-1, COM-2, COM-9]`

```tsx
// src/features/users/components/user-list/user-list.types.ts — SDK shapes, never redeclared
import type { ListUsersParams } from '@/~sdk/user/list-users'
import type { User } from '@/~sdk/types/user'

export type UserListProps = {
  params: ListUsersParams
  onSelect?: (user: User) => void
}
```

```tsx
// src/features/users/components/user-list/user-list.tsx
import { Alert, Flex, Skeleton } from '@turystack/react-ui'

import { useErrorText } from '@turystack/react-i18n'
import { useListUsers } from '@/~sdk/user/list-users'

import { UserCard } from '@/features/users/components/user-card/user-card'

import type { UserListProps } from './user-list.types'

export function UserList({ onSelect, params }: UserListProps) {
  const errorText = useErrorText()
  const { data, error, isPending } = useListUsers(params)

  // the three realities come before the happy path (full matrix in 07-ui-states-and-feedback.md)
  if (isPending) {
    return <Skeleton className="h-60" />
  }

  // the error's text, translated by its code (see 11-error-handling.md)
  if (error) {
    return (
      <Alert variant="destructive">
        <Alert.Description>{errorText(error)}</Alert.Description>
      </Alert>
    )
  }

  if (data.data.length === 0) {
    return (
      <Alert>
        <Alert.Description>No users found.</Alert.Description>
      </Alert>
    )
  }

  return (
    <Flex direction="column" gap="sm">
      {/* .map is a render callback, not an event handler */}
      {data.data.map((user) => (
        <UserCard key={user.user_id} onSelect={onSelect} user={user} />
      ))}
    </Flex>
  )
}
```

**Scenario 2 — router-free card with a named handler:** `[COM-1, COM-3, COM-4, COM-L1]`

```tsx
// src/features/users/components/user-card/user-card.types.ts
import type { User } from '@/~sdk/types/user'

export type UserCardProps = {
  user: User
  onSelect?: (user: User) => void
}
```

```tsx
// src/features/users/components/user-card/user-card.tsx
import { Button, Card } from '@turystack/react-ui'

// another business component, imported from its own file
import { UserStatus } from '@/features/users/components/user-status/user-status'

import type { UserCardProps } from './user-card.types'

export function UserCard({ onSelect, user }: UserCardProps) {
  // handler named handle*; optional callback called with ?.
  function handleSelect() {
    onSelect?.(user)
  }

  return (
    <Card>
      <Card.Header>
        <Card.Title>{user.name}</Card.Title>
        <UserStatus status={user.status} />
      </Card.Header>
      <Card.Footer>
        {/* the button exists even without onSelect */}
        <Button onClick={handleSelect} variant="ghost">
          Open
        </Button>
      </Card.Footer>
    </Card>
  )
}
```

> The route wires `onSelect` to a `navigate(...)` — the component never imports `Route` nor `useNavigate` (COM-3, see `04-routes-app-shell.md`).

**Scenario 3 — `{Entity}{Concern}` widgets: enum→display, fallback, derived select:** `[COM-2, COM-5, COM-6, COM-L2, API-12]`

```tsx
// src/features/users/components/user-status/user-status.types.ts — slicing ON TOP OF the SDK type
import type { User } from '@/~sdk/types/user'

export type UserStatusProps = {
  status: User['status']
}
```

```tsx
// src/features/users/components/user-status/user-status.tsx — trigger (a)+(c): mapping in ONE place
import { Badge, type BadgeVariant, Typography } from '@turystack/react-ui'

import type { User } from '@/~sdk/types/user'

import type { UserStatusProps } from './user-status.types'

// only the exceptions get a badge; the resting status is neutral text, so the
// eye finds the one row that needs someone
const VARIANT_BY_EXCEPTION = {
  invited: 'outline',
  suspended: 'destructive',
} as const satisfies Record<Exclude<User['status'], 'active'>, BadgeVariant>

const LABEL_BY_STATUS: Record<User['status'], string> = {
  active: 'Active',
  invited: 'Invited',
  suspended: 'Suspended',
}

export function UserStatus({ status }: UserStatusProps) {
  const label = LABEL_BY_STATUS[status]

  if (status === 'active') {
    return <Typography variant="muted">{label}</Typography>
  }

  return <Badge variant={VARIANT_BY_EXCEPTION[status]}>{label}</Badge>
}
```

```tsx
// src/features/users/components/user-avatar/user-avatar.tsx — trigger (b)+(c): the fallback in ONE place
import { Avatar } from '@turystack/react-ui'

import type { UserAvatarProps } from './user-avatar.types'

// user: Pick<User, 'avatar_url' | 'name'>, nested in the record the list answered —
// a useGetUser(userId) here would be one request per row (API-12)
export function UserAvatar({ size = 'md', user }: UserAvatarProps) {
  const initials = user.name
    .split(' ')
    .map((part) => part[0])
    .slice(0, 2)
    .join('')
    .toUpperCase()

  // the fallback (initials) goes as children; src accepts null directly in the Avatar contract
  return (
    <Avatar size={size} src={user.avatar_url}>
      {initials}
    </Avatar>
  )
}
```

```tsx
// src/features/organizations/components/organization-select/organization-select.types.ts — derives from the primitive
import type { SelectProps } from '@turystack/react-ui'

import type { Organization } from '@/~sdk/types/organization'

export type OrganizationSelectMode = 'single' | 'multiple'

// Omit removes ONLY the internal plumbing; value/onChange/mode/placeholder/disabled/size
// are INHERITED from Select — never retyped
export type OrganizationSelectProps<
  Mode extends OrganizationSelectMode = 'single',
> = Omit<
  SelectProps<Organization, string, string, Mode>,
  | 'debounce'
  | 'infinite'
  | 'onSearchChange'
  | 'optionGroup'
  | 'optionLabel'
  | 'optionValue'
  | 'options'
  | 'outcome'
  | 'searchable'
>
```

```tsx
// src/features/organizations/components/organization-select/organization-select.tsx
import { useInfiniteQuery } from '@tanstack/react-query'
import { useInfiniteDataOutcome } from '@turystack/react-hooks'
import { Select } from '@turystack/react-ui'
import { useState } from 'react'

import { listOrganizations } from '@/~sdk/organization/list-organizations'

import type {
  OrganizationSelectMode,
  OrganizationSelectProps,
} from './organization-select.types'

export function OrganizationSelect<
  Mode extends OrganizationSelectMode = 'single',
>(props: OrganizationSelectProps<Mode>) {
  const [search, setSearch] = useState('')
  const organizationsQuery = useInfiniteQuery(
    listOrganizations.infinite({ search: search || undefined }),
  )
  const { hasMore, loadingMore, onLoadMore, outcome } = useInfiniteDataOutcome({
    query: organizationsQuery,
    select: (pages) => pages.flatMap((page) => page.data),
  })

  return (
    <Select
      placeholder="Select an organization"
      {...props}
      debounce
      infinite={{ hasMore, loadingMore, onLoadMore }}
      onSearchChange={setSearch}
      optionLabel="name"
      optionValue="organization_id"
      outcome={outcome}
      searchable
    />
  )
}
```

> The search and the next page are the API's (`API-13`): with `limit: 100`, the 101st organization could never be chosen. `Select` finds the chosen option among the ones it holds, so a value that comes from the address and is not on the first page is one more read by its id, never a larger page. A set the contract closes — an enum, the plans of the product — is a plain `options`.

> Every consumer becomes a one-liner: `<UserStatus status={user.status} />`, `<UserAvatar size="sm" user={user} />`, `<OrganizationSelect mode="multiple" onChange={handleChangeOrganizations} value={organizationIds} />`. Mapping, fetch and fallback live in a single place.

**Scenario 4 — destructive action in the row's menu, confirmed by `Confirm`:** `[COM-4, COM-8, COM-L1, COM-L2]`

```tsx
// src/features/users/components/user-actions/user-actions.types.ts
import type { User } from '@/~sdk/types/user'

export type UserActionsProps = {
  user: User
  onDelete?: (user: User) => Promise<unknown> // a write event returns a Promise
  onEdit?: (user: User) => void
}
```

```tsx
// src/features/users/components/user-actions/user-actions.tsx
import { useDisclosure } from '@turystack/react-hooks'
import { Button, Confirm, DropdownMenu } from '@turystack/react-ui'
import { Ellipsis } from 'lucide-react'

import { useErrorText } from '@turystack/react-i18n'

import { isActionOffered } from '@/support/action-offer/action-offer'

import type { UserActionsProps } from './user-actions.types'

export function UserActions({ onDelete, onEdit, user }: UserActionsProps) {
  const confirm = useDisclosure()
  const { reasonOf } = useErrorText()
  const offersDelete = isActionOffered(user.can.delete)

  function handleEdit() {
    onEdit?.(user)
  }

  // the promise goes back to Confirm: a rejection keeps the dialog open with its
  // message (never a toast behind it), a success closes it through onClose
  async function handleConfirmDelete() {
    await onDelete?.(user)
  }

  return (
    <>
      {/* Delete is never a filled button beside Edit: it lives last in the
          row's menu, separated, and the filled destructive is the confirm's */}
      <DropdownMenu>
        <DropdownMenu.Trigger asChild>
          <Button ariaLabel={`Options for ${user.name}`} size="icon-sm" variant="ghost">
            <Ellipsis />
          </Button>
        </DropdownMenu.Trigger>
        <DropdownMenu.Content align="end">
          <DropdownMenu.Item onClick={handleEdit}>Edit</DropdownMenu.Item>
          <DropdownMenu.Separator />
          {/* confirm.on is a named reference coming from the hook; the row's
              own verdict decides, no extra request: its state takes the item
              out, a plan, a limit or a role leaves it inert with the reason */}
          {offersDelete && (
            <DropdownMenu.Item
              disabledReason={reasonOf(user.can.delete)}
              onClick={confirm.on}
              variant="destructive"
            >
              Delete
            </DropdownMenu.Item>
          )}
        </DropdownMenu.Content>
      </DropdownMenu>
      {/* shared Confirm, never a hand-reassembled Modal; the copy is the
          consequence and whether it comes back; open passed straight
          through, no ?? false */}
      <Confirm
        confirmProps={{ variant: 'destructive' }}
        confirmText="Delete user"
        description={`${user.name} loses access right away. Deleting cannot be undone.`}
        onClose={confirm.off}
        onConfirm={handleConfirmDelete}
        open={confirm.value}
        title={`Delete ${user.name}?`}
      />
    </>
  )
}
```

> The delete mutation and its feedback (pending, success toast, invalidation) follow `02-sdk.md` and `07-ui-states-and-feedback.md`; the route hands `onDelete` the mutation's `mutateAsync`, and a failure reads its translated text, `errorText(error)`, inside the dialog (`11-error-handling.md`).

**Scenario 5 — when NOT to extract (the five counter-cases):** `[COM-7]`

```tsx
// 1) trivial render — no mapping/fetch/fallback: the cell stays inline;
//    <UserEmail user={user} /> would only hide a string render
{ key: 'email', label: 'Email', width: 220, selector: (user) => user.email }

// 2) composition coupled to the parent's state — the encapsulated widget (UserAvatar ✅)
//    lives INSIDE, but checkbox+avatar+name with selection belongs to the table;
//    <UserNameCell /> would only rename the boilerplate
{
  key: 'name',
  label: 'Name',
  width: 280,
  selector: (user) => (
    <Flex align="center" gap="sm">
      <Checkbox checked={isSelected(user.user_id)} onChange={handleToggleSelect} />
      <UserAvatar size="sm" user={user} />
      {user.name}
    </Flex>
  ),
}
```

```tsx
// 3) page-specific composition that does not repeat — the dashboard greeting;
//    <DashboardGreeting /> is over-engineering
<h1>Welcome back, {profile.name}</h1>
<span>{organizations.length} active organizations</span>
```

```tsx
// 4) UI-only visual rule — "recent" is a table rule, not a User domain concept;
//    it lives in the table config, not in a <UserFreshnessIndicator />
highlighted: (user) => daysSince(user.created_at) < 7,
```

```tsx
// 5) one-off list with the entity already in scope — the audit only shows in the detail;
//    <UserAudit user={user} /> adds noise
<Flex direction="column" gap="xs">
  <span>Created by {user.created_by.name}</span>
  <span>Updated on {formatDate(user.updated_at)}</span>
</Flex>
```

**Scenario 6 — uniqueness rule contained in one input component:** `[COM-2, COM-5, COM-10, COM-L1]`

```tsx
// src/features/products/components/product-name-input/product-name-input.types.ts
import type { InputProps } from '@turystack/react-ui'

import type { Product } from '@/~sdk/types/product'

export type ProductNameAvailabilityStatus =
  | 'idle'
  | 'checking'
  | 'available'
  | 'taken'

export type ProductNameAvailability = {
  status: ProductNameAvailabilityStatus
  // code + message come from the catalogue, never written here
  reason?: { code: string; message: string }
}

// only the plumbing the component manages goes out;
// value/defaultValue/onChange/placeholder/disabled/size stay inherited
export type ProductNameInputProps = Omit<
  InputProps,
  'debounce' | 'loading' | 'rightSection'
> & {
  excludeProductId?: Product['product_id']
  onAvailabilityChange?: (availability: ProductNameAvailability) => void
}
```

```tsx
// src/features/products/components/product-name-input/product-name-input.tsx
import { useDebounceValue, useEventCallback } from '@turystack/react-hooks'
import { Input, Loader, Typography } from '@turystack/react-ui'
import { useEffect } from 'react'

import { useGetProductAvailability } from '@/~sdk/product/get-product-availability'

import type {
  ProductNameAvailability,
  ProductNameInputProps,
} from './product-name-input.types'

export function ProductNameInput({
  excludeProductId,
  onAvailabilityChange,
  onChange,
  value,
  ...props
}: ProductNameInputProps) {
  const [probe, setProbe] = useDebounceValue<string | null>(value ?? null, 400)

  const { data, error, isFetching } = useGetProductAvailability(
    { exclude_product_id: excludeProductId, field: 'name', value: probe ?? '' },
    // no probe with nothing typed, and none while the user is still typing
    { enabled: Boolean(probe) },
  )

  function resolveStatus(): ProductNameAvailabilityStatus {
    if (!probe) {
      return 'idle'
    }
    if (isFetching) {
      return 'checking'
    }
    // a FAILED probe is not a taken value — unknown fails open,
    // the backend constraint is what refuses
    if (error || !data) {
      return 'idle'
    }
    return data.available ? 'available' : 'taken'
  }

  const status = resolveStatus()
  const reason = status === 'taken' ? data?.reason : undefined

  // the verdict arrives from the network, not from an interaction, so the effect is
  // the honest channel; useEventCallback keeps the parent's handler identity stable,
  // which is what stops the notification from re-firing on every parent render
  const emitAvailability = useEventCallback(onAvailabilityChange)
  const errorText = useErrorText()

  useEffect(() => {
    emitAvailability?.({ reason, status })
  }, [emitAvailability, reason, status])

  function handleChange(next: string | null) {
    // the value ALWAYS leaves; what an unavailable value loses is
    // validity, never the emission
    onChange?.(next)
    setProbe(next)
  }

  return (
    <>
      <Input
        {...props}
        onChange={handleChange}
        // not `loading`: it disables the field and takes the focus from whoever types
        rightSection={status === 'checking' ? <Loader size="sm" /> : undefined}
        value={value}
      />
      {/* the component states the block on its own, so it works outside a form */}
      {reason && <Typography variant="caption">{errorText(reason)}</Typography>}
    </>
  )
}
```

```tsx
// src/features/products/components/product-form/product-form.tsx — the form maps the verdict
// to its own error channel and adds `checking` to the in-flight gate
const errorText = useErrorText()
const [availability, setAvailability] = useState<ProductNameAvailability>({
  status: 'idle',
})

function handleAvailabilityChange(next: ProductNameAvailability) {
  setAvailability(next)

  if (next.status === 'taken' && next.reason) {
    // the reason's code, translated — never a literal here
    form.setError('name', { message: errorText(next.reason) })
    return
  }

  // cleared only on a confirmed `available`: clearing on idle/checking would wipe
  // the schema's own error for the field
  if (next.status === 'available') {
    form.clearErrors('name')
  }
}

const submitting =
  form.formState.isSubmitting ||
  createProduct.isPending ||
  availability.status === 'checking'
```

> The submit still handles the uniqueness code the write throws when the value
> is taken (`product.name_already_exists`, `FRM-11`) — a duplicate, not an edit
> conflict: the probe narrows the window, it never closes it (`ARC-CON-4`).

## Client state ownership

Choose the owner before creating state:

| State | Owner |
|---|---|
| Remote data and request status | generated hook/TanStack Query |
| Params, shareable filters and pagination | route search |
| Form values, dirty and errors | React Hook Form |
| Session | `useSession` from `@acme/oauth-clients` — never an app `auth/` |
| Permissions the signed-in user holds | the profile query, into `ProtectedProvider` |
| Open/closed and ephemeral local selection | component or `useDisclosure` |
| Exit guard with unsaved changes | `useUnsaved` (`FRM-13`) |

Use `@turystack/react-hooks` directly. An app-local hook is born only when the
library does not cover the need: a feature-specific one stays in the feature's
folder; a cross-cutting one may live in `hooks/`.

Context exists only for client state shared by a subtree and with a clear owner.
Do not use context/store to mirror a query response.

## Primitive ownership

- Generic component reusable across products → Turystack kit.
- Primitive specific to this product → `ui/`, when it emerges in the project.
- Component that interprets an entity/flow →
  `features/{feature}/components/`.
- Feature-private helper/mapping → `features/{feature}/support/`.
- Primitive props and implementation follow `frontend-primitives-pattern`.

### Mobile (Swift · Kotlin)

**`packages/mobile-ui` component — plain fields in, an `async` event out:** `[STR-10, COM-2, COM-4, COM-11]`

```swift
public struct UserNameSetting: View {
    let name: String
    let email: String
    let onSubmit: (String) async throws -> Void
}
```

```kotlin
@Composable
fun UserNameSetting(name: String, email: String, onSubmit: suspend (String) -> Unit)
```

**Screen model — state and derivation; the screen runs the request:** `[COM-12]`

```swift
import MoldaRuntime
import Observation

@Observable final class UserNameSettingModel {
    var draft: String
    var issues: [ValidationIssue] = []
    var nameIssue: ValidationIssue? { issues.issues(for: "name").first }
    init(name: String) { draft = name }
}
```

```kotlin
class UserNameSettingModel(name: String) {
    private val mutableDraft = MutableStateFlow(name)
    val draft: StateFlow<String> = mutableDraft
    fun change(next: String) { mutableDraft.value = next }
}
```

The screen holds the query and the mutation (`queryClient.query(…)`,
`queryClient.mutation(…)`), hands `UserNameSetting` the fields, and passes
`onSubmit` as `save.perform(…)`.

### ❌ Never do

```tsx
// ❌ [COM-3] component imports Route / reads the router directly
import { Route } from '@/routes/users'

export function UserList() {
  const search = Route.useSearch()
}

// ❌ [COM-3] component navigates — navigation is a callback the route wires to the router
import { useNavigate } from '@tanstack/react-router'

export function UserCard({ user }: UserCardProps) {
  const navigate = useNavigate()
}
```

```tsx
// ❌ [COM-11] no subject — whose name, whose menu? UserNameSetting, UserAccountMenu, ApplicationLocaleSwitcher
export function NameSetting() {}
export function AccountMenu() {}
export function LocaleSwitcher() {}
```

```tsx
// ❌ [COM-6, API-12] a widget drawn per row that reads by id — one request per row
<UserAvatar userId={order.customer_id} />

// ❌ [API-13] a page that pretends to be the whole list — the 101st is never offered
const { data } = useListOrganizations({ limit: 100 })

// ❌ [COM-6] each screen drawing the person its own way — one identity widget per entity
<Flex><Avatar src={member.avatar_url} /><Typography>{member.name}</Typography></Flex>

// ❌ [COM-13] the library's piece where this product declared its own (wrappedPrimitives)
import { ActionImpact } from '@turystack/react-ui'
```

```tsx
// ❌ [COM-L1] inline lambda in an event prop — extract function handleSelect()
<Button onClick={() => onSelect?.(user)}>Open</Button>

// ❌ [COM-L2] redundant fallback — open?: boolean accepts undefined
<Confirm open={open ?? false} />
```

```tsx
// ❌ [COM-5] parallel contract redeclaring the primitive's props — derive from SelectProps + Omit
export type OrganizationSelectProps = {
  value?: string
  onChange?: (value: string) => void
  placeholder?: string
  disabled?: boolean
}

// ❌ [COM-2] hand-redeclared shape / list-item alias instead of the main type
export type UserCardProps = {
  user: { user_id: string; name: string; status: string }
}
type UserItem = ListUsers200['data'][number]
```

```tsx
// ❌ [COM-6] inline enum→display mapping repeated in 2+ places — trigger tripped: becomes <UserStatus />
<Badge variant={user.status === 'active' ? 'default' : 'destructive'}>
  {user.status === 'active' ? 'Active' : 'Suspended'}
</Badge>

// ❌ [COM-7] premature extraction — zero trigger conditions, the wrapper only hides a <span>
export function UserEmail({ user }: UserEmailProps) {
  return <span>{user.email}</span>
}
```

```tsx
// ❌ [COM-4] optional callback removing the action — it renders, and it fires with ?.
{onEdit && <Button onClick={handleEdit}>Edit</Button>}

// ❌ [COM-4] a permission removing the action — the law is inert + reason (ARC-ERR-9)
{canDelete && <Button onClick={handleDelete}>Delete</Button>}

// ❌ [COM-8, UST-7] a question instead of the consequence — say what happens and whether it comes back
<Confirm description="Are you sure you want to delete this user?" title="Delete user" />

// ❌ [COM-8] a filled destructive button beside Edit — delete goes last in the row's menu
<Button onClick={confirm.on} variant="destructive">Delete</Button>

// ❌ [COM-8, UST-6] the confirmed action's failure as a toast behind a dialog that already closed
function handleConfirmDelete() {
  deleteUser.mutate({ user_id: user.user_id }, { onError: (error) => toast.error(errorText(error)) })
  confirm.off()
}

// ❌ [COM-8] modal reassembled by hand for a destructive confirmation — compose <Confirm />
<Modal open={confirm.value}>
  <span>Are you sure?</span>
  <Button onClick={handleDelete}>Delete</Button>
</Modal>

// ❌ [COM-8] cascading deletion confirmed on the entity's name alone — the radius
// has to be read from the backend and shown BEFORE the confirm (ARC-CON-11):
// compose <ActionImpact impact={impact} … /> instead
<Confirm description="This action cannot be undone." onConfirm={handleDelete} title="Delete team?" />

// ❌ [COM-1] a folder is not a file, and another feature's support/ is its own
import { UserCard } from '@/features/users'
import { userInitials } from '@/features/users/support/user-initials/user-initials'

// correct, in users and outside it:
import { UserCard } from '@/features/users/components/user-card/user-card'

// ❌ copying server state into client state
const [orders, setOrders] = useState<Order[]>([])
useEffect(() => setOrders(query.data ?? []), [query.data])

// ❌ recreating a hook already available in the library
export function useToggle() {}
```

```tsx
// ❌ [COM-10] uniqueness rebuilt from a listing — a second implementation of the
// constraint, which diverges the first time the rule gains a condition
const { data } = useListProducts({ name })
const nameTaken = (data?.data.length ?? 0) > 0

// ❌ [COM-10] the emission swallowed when the value is taken — the form keeps the last
// available value while the screen shows another, and the submit writes the stale one
function handleChange(next: string | null) {
  if (nameTaken) {
    return
  }
  onChange?.(next)
}

// ❌ [COM-10] a failed probe read as "taken" — a dead network blocks a submit
// the backend would have accepted
const nameTaken = Boolean(error) || data?.available === false

// ❌ [COM-10] reason written in the component — it drifts from what the write throws
setError('name', { message: 'This name is already in use.' })

// ❌ [COM-10] `loading` while the probe runs — the Input disables itself and the
// person loses the cursor in the middle of the word; the loader is the rightSection
<Input loading={status === 'checking'} onChange={handleChange} value={value} />

// ❌ [COM-10] no `checking` in the in-flight gate — the user beats the debounce
const submitting = form.formState.isSubmitting || createProduct.isPending

// ❌ [COM-10] edit form probing without excluding itself — it collides with its own record
useGetProductAvailability({ field: 'name', value: probe })

// ❌ [COM-10] the rule inlined in the form because "it only happens here" — COM-7 does not
// apply to a domain constraint; the extraction is mandatory at the first occurrence
```

```swift
// ❌ [COM-12] the screen model holds the client — a second cache nobody invalidates
@Observable final class ProfileScreenModel {
    let queryClient: QueryClient
    let api: AcmeStoreApi
}
```
