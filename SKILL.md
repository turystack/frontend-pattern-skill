---
name: turystack-frontend-pattern
description: "How a Turystack frontend is written, web and mobile side by side under the same rule ids (React + react-query-sdk + React Query on the web; SwiftUI and Compose + native-ui + the native-molda client + MoldaQuery on mobile, with screen models as the hook's twin) — project structure and ownership, the generated SDK (generated from the contract's OpenAPI files, with no server running) and server state, business components and client state, routes, app shell and resource deep links, forms, tables and detail surfaces, the loading/empty/partial/error/denied states, blocked actions left inert with their reason, blast radius before a destructive confirm, accessibility, copy and i18n, desktop-only management versus responsive public surfaces and density, error handling, permissions and offline, performance, uploads, list counts, tests and telemetry. Use it whenever you create, change or review frontend code in a Turystack app, web or native: a screen or route, a form, a table, a filter, a modal, a permission-gated action, an empty or error state, a deep link — including when the request sounds routine, like 'add a column', 'show this field' or 'hide this button', because those are the ones that quietly break a law. Read turystack-architecture-pattern first. For how a single UI primitive is built, use turystack-frontend-primitives-pattern."
---

# turystack-frontend-pattern

Use this skill when creating, changing or reviewing a frontend: web or mobile
(iOS and Android).

## Prerequisite

`turystack-architecture-pattern` is the constitution and comes first. The law
lives there; this skill is how the frontend expresses it. A constitutional law
is **never restated here** — it is cited by its id, which always starts with
`ARC-` (`ARC-CTR-7`, `ARC-DEL-8`, `ARC-ERR-8`, `ARC-ERR-9`…). When the two
disagree, the constitution wins.

Local ids (`STR`, `API`, `COM`, `RTE`, `FRM`, `TBL`, `UST`, `ACC`, `TXT`, `RSP`,
`ERR`, `PRM`, `TST`, `TEL`, `PRF`, `UPL`, `LST`) are scoped to this skill. The backend skill has its
own `ERR`, `TST` and `TEL`, and the two never cross.

Most of what feels like a "frontend rule" is constitutional: where state lives,
who invalidates a cache, how many outcomes a read has, what a denied capability
looks like, what a destructive write owes the user. Reading the constitution
first is what keeps those decisions from being reinvented per screen.

## How to use

1. Read `00-overview.md` for the stack context and the constitutional laws this
   skill expresses.
2. Read `01-project-structure.md`, and open the catalogue of libraries
   (`turystack-harness` › `HRN-53`, its `06-catalog.md`) **before** hand-writing a
   hook, a formatter, a chart or a primitive: most of them already have a library
   (`ARC-LAY-8`).
3. Read the sections your task touches, from the routing table below — the whole
   section, not a remembered summary of it.
4. Check the library documentation for props, components, hooks and setup. Never
   invent a prop: read the primitive's real types.

## How a section is written

Every section splits in two, and the split is the point:

- **🌐 Generic pattern** — the portable law. Each rule has a stable id and, when
  the reason is not obvious, a paragraph explaining *why*. It closes with the
  **Invariants** table, which is what a review binds to, and a **Governed by the
  constitution** table mapping each `ARC-…` law to its frontend expression.
- **🛠️ Project-specific** — the same rules as TypeScript · React · TanStack ·
  @turystack code: mechanisms per rule, ✅ scenarios, and a **❌ Never
  do** block where every item carries the id it violates. Where the native
  form needs code, a **Mobile (Swift · Kotlin)** block sits beside it.

`XXX-n` is **constitutional** (it would survive a stack swap); `XXX-Ln` is a
**stack lint** (it exists because of this toolchain and would invert elsewhere —
still enforced here). Comments inside the examples are didactic: they explain
the rule, and never belong in real code (`STR-12`).

The **Invariants** table is read column by column: the **id** a review binds
to, the **law** in one line, its **mobile** form (Swift · Kotlin — the same law
on iOS and Android; `Same` when it reads unchanged, `web only` when it has no
native form), its **class** (`constitutional` or `stack lint`),
the **gate** that checks it, and the **detector** — how that gate catches the
violation, which is stack-specific and therefore lives in the 🛠️ half.

Every section opens with a **Rules defined here** line naming the ids it owns,
so you can confirm you opened the right file before reading it. A section
that says `none` states no law of its own — everything in it is cited.

## Routing

| Touching | Read |
|---|---|
| A native screen, a screen model, `packages/mobile-ui`, the native-molda client | `01-project-structure.md` (mobile tree), `02-sdk.md` (client on mobile), `03-components-client-state.md` (`COM-12`), then the Mobile column of each section |
| Structure, owner, imports, comments and blank lines | `01-project-structure.md` |
| Which library answers a need | `turystack-harness` › `HRN-53` (`06-catalog.md`) |
| SDK, HTTP, query, mutation, cache, real-time channel | `02-sdk.md` |
| Feature boundary, business component, local primitive or client state | `03-components-client-state.md` |
| Unique field, availability check, "is this name already taken" | `03-components-client-state.md` (`COM-10`) |
| A field the list or the panel lacks, a request per row, `useQueries` | `02-sdk.md` (`API-12`) |
| The next page, a "whole list", a select over many records | `02-sdk.md` (`API-13`) |
| A decision of this product about its own interface, or a correction a person made on one screen | `03-components-client-state.md` (`COM-13`) |
| Route, screen, params, navigation, deep link (`resourceId`), providers or shell | `04-routes-app-shell.md` |
| A push notification, an e-mail or app link that opens a record | `04-routes-app-shell.md` (`RTE-11`) |
| Form | `05-forms.md` |
| A field that may be "none" — free, no limit, no end date | `05-forms.md` (`FRM-15`) |
| A long form that must survive a reload — a draft | `05-forms.md` (`FRM-16`) |
| Leaving a dirty form, the keyboard over a field, keyboard type and autofill | `05-forms.md` (`FRM-13`, `FRM-14`) |
| Table, toolbar, list or detail surface | `06-data-surfaces.md` |
| Tab counts, KPI cards over a list, a filter option's count | `06-data-surfaces.md` (`TBL-9`) |
| Loading, overlay, empty, error, feedback, blocked action, denied surface, blast radius | `07-ui-states-and-feedback.md` |
| Any query whose result reaches the screen — the outcome and who paints it | `07-ui-states-and-feedback.md` (`UST-10`, `UST-11`) |
| Offline — kept content, inert writes, reconnect | `07-ui-states-and-feedback.md` (`UST-12`) |
| A device permission (camera, photos, location, notifications) asked or denied | `07-ui-states-and-feedback.md` (`UST-13`) |
| Keyboard, ARIA and focus | `08-accessibility.md` |
| Text size — Dynamic Type, font scale, browser zoom | `08-accessibility.md` (`ACC-9`) |
| Copy, labels, placeholders, language, dates, numbers and plurals | `09-content-i18n.md` |
| Desktop-only management vs mobile-first public surfaces, breakpoints, density and touch targets | `10-responsive-density.md` |
| Exception, feedback, an error inside an open dialog, error boundary | `11-error-handling.md` |
| Auth (web: `apps/auth` over OAuth; native: the app's own screens), permission, per-row `can`, another organization's record, secrets and XSS | `12-security-permissions.md` |
| Unit, render, interaction, a11y and e2e — which file gets which test, the 85 % floor, one E2E per page route | `13-testing.md` |
| Error reporting, crash symbols, web and native vitals, events | `14-telemetry.md` |
| Code splitting, list windowing, media, budgets (bundle, download size, cold start), cache staleness | `15-performance.md` |
| File upload, its limits, per-file states, background transfer, other ways in when a permission is off, stored-file lifetime | `16-file-uploads.md` |
| A list's filters, sort and page in the URL or the navigation state — the codec, `FilterBar`, chips | `17-list-filters.md` |

## Before you finish

1. **Outcomes.** Does every asynchronous surface you touched decide its
   outcomes in the canonical order — pending → denied → not_found → error →
   empty → success, `not_found` on every read by id — derived once
   (`useDataOutcome` on web, from the query's `QueryState` on native) and handed
   to the surface, never restated as a chain of `if`s and never fed a `?? []` ·
   `.orEmpty()`? (`ARC-ERR-8`, `UST-10`, `UST-11`)
2. **Denial.** Is any action or surface hidden because of a permission, a plan,
   a limit or an unmet dependency, instead of inert with its reason — or kept
   inert when the record's own state rules it out, instead of gone? Inert is
   `disabledReason` on web; on native the same reason, revealed by a tap (a
   menu item: the reason as its second line) and read with the control's
   accessibility label, never only a hint? Does each row
   menu read its own row's `can`, and does another organization's record read as
   not found? (`ARC-ERR-9`, `PRM-2`, `PRM-5`, `PRM-6`)
3. **Address.** Does state that must survive a reload or a shared link live in
   the address — the URL on web; on native, the navigation state a deep link
   restores — including the identity of a resource opened in an overlay?
   (`ARC-DEL-8`, `ARC-DEL-9`, `LST-6`)
4. **Derived data.** Is server data still read from the cache rather than copied
   into local state, and does every mutation invalidate what it made stale?
   Is the number of requests the same with 5 rows and with 20, is each page
   asked by the person, and does nothing read again by itself?
   (`ARC-CTR-7`, `ARC-CON-9`, `API-12`, `API-13`, `PRF-5`)
5. **Contract.** Any type, permission string or endpoint shape written by hand
   that the generated SDK already declares? (`ARC-CTR-1`)
6. **Lists.** Does every list route parse its search with the query-dsl codec,
   and does every filter go back to the URL through its serializers — never a
   `split(',')` or a hand-built `URLSearchParams`? Does every row menu open
   with View details, then Edit where the record is editable, and does the
   row click open those same details — never the edit? Does the details panel act
   only in its footer, two actions at most, the others in the row menu? Does every paged table sort from
   its header by exactly the contract's allow-list, kept in the address?
   (`ARC-CTR-8`, `LST-1`, `LST-2`, `TBL-11`, `TBL-12`, `TBL-13`)
7. **Destructive writes.** Does every destructive action always go through a
   confirmation (`Confirm` · `TuryConfirm`) — never an undo in its place —
   whose copy states the consequence and whether it can be undone (never
   `Are you sure?`), and does it show what else the action reaches, before it
   runs? Does a failure inside it stay inline there? (`UST-7`, `ARC-CON-11`,
   `ERR-10`)
8. **Primitives.** Did you reach for parallel HTML or a `className` escape hatch
   instead of extending the primitive? (`COM-5`)
9. **Accessibility.** Role and accessible name present, focus handled, the
   accessibility audit clean — `axe` in the web component test, the platform
   audit on native (`ACC-7`) — the screen whole at the largest text size, and
   every target at the minimum touch area? (`ACC-*`, `TST-6`, `ACC-9`, `RSP-4`)
10. **Uniqueness.** Is a "is this already taken" answered by the contract's
   availability read inside its own input component — advisory, failing open —
   rather than by a listing counted in the consumer? (`COM-10`, `ARC-CON-4`)
11. **Width.** Is a management screen built for the desktop only — no
   `useIsMobile`, no phone variant — and a public surface mobile-first?
   (`RSP-1`, `RSP-L1`)
12. **Counts.** Do tab counts, KPI cards and filter-option counts read the
   resource's counts read (`GET /{resources}/counts?by=<field>`, `total` for
   the `All` tab), never the loaded rows nor one list call per tab? (`TBL-9`)
13. **Copy.** Every string from the dictionary in sentence case, and every date,
   number and plural written by the platform formatter (`FormatProvider` ·
   `TuryFormatterText`)? And is every translatable field the API answers
   (`i18nText`: a role's name, a policy's name) shown as it came — no
   dictionary entry re-wording a database row by its key, a search sending
   the term alone? (`TXT-1`, `TXT-4`, `TXT-8`, `TXT-10`)
14. **Offline and device permissions.** Without a connection, does loaded
   content stay (dated), do writes go inert with `No connection` — nothing
   queued, nothing resent by itself — and does a denied device permission keep
   the feature on screen with **Open Settings**? (`UST-12`, `UST-13`)
15. **Tests.** Does every business file you touched have its own test at
   ≥ 85 % on its own, does `routes/` hold no `.test`, and does every page
   route have its E2E at the mirrored path in the app's `e2e/`, outside
   `src/` — its main path, one to three cases, the states and validations left
   to the components' tests? (`TST-9`, `TST-17`, `TST-18`, `TST-24`)
16. **Comments.** No doc comment on a feature, route or screen, no law id
   anywhere in the code, and a blank line between members and import groups?
   (`STR-12`, `STR-13`)
17. **Feature roots.** Does each feature's root hold only its folders, every
   query shape, constant and search type in `support/<concern>/`, and does every
   import name a file, no index in the app? (`STR-2`, `STR-3`, `STR-14`)
18. **Outcomes.** Is every `next_action`, code dispatch, `202` operation and
   `warnings` read through the library's helper — the resend counted down from
   `resend_available_at`, the `202` followed to its end, the warnings
   translated beside the success — does `required_actions` (profile or
   `403 access.required_action`) open the app's mapped screen, and does a `429`
   say its wait? (`UST-14`, `ERR-11`, `ERR-12`)
19. **Decisions of this product.** Did you read `turystack.interface` and the
   project's decisions page before drawing the screen, and did a correction
   that holds everywhere get declared and swept, not fixed in one place?
   (`COM-13`)

Each id above carries a gate binding in its Invariants table, and
`turystack-proof` prints this same list with real pass/fail — `manual` bindings
stop for a person to sign. Binding kinds: `turystack-architecture-pattern` ›
`00-overview.md` › *Gate*.

## Ownership rule

This skill answers **which decision to apply and where the code belongs**. The
libraries and `turystack-frontend-primitives-pattern` answer **how the
primitive/hook is implemented and which props exist**. Do not replicate their
READMEs here.
