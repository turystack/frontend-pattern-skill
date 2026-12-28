# UI States & Feedback

**Concept.** The backend answers "the operation succeeded or it threw". The frontend answers a harder question: **what the user SEES while it happens, and what they FEEL when it fails.** Every surface backed by an async query/mutation has several realities, not one. A component that only renders the happy path is "correct" for every structural gate — and still hands a white box to the real user with no data, a slow network or an expired token. This section turns "usable" into a gate, not into hope.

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
  - [❌ Never do](#never-do)

**Rules defined here:** `UST-2` · `UST-3` · `UST-4` · `UST-5` · `UST-6` · `UST-7` · `UST-8` · `UST-9` · `UST-10` · `UST-11` · `UST-12` · `UST-13` · `UST-14` — the law itself is the *Invariants* table below; every ❌ item cites the id it violates.

**Retired ids:** `UST-1` — retired, not renumbered. A review or commit citing
one points at a rule that no longer exists; the number is never reused.

---

## 🌐 Generic pattern (portable — stack-independent)

**ARC-ERR-8 — the five realities of every surface with data.** Every surface backed by async data has **five states** — and each one is decided explicitly before any styling of the happy path. `success` is the only one that is always born; the other four are the law. The fixtures that prove the five branches live in the tests (see 13-testing.md). **[ARC-ERR-8]**

| State | Law |
|---|---|
| **loading** | Skeleton on the first load or on a full replacement; `LoadingOverlay` when valid content stays on screen during an update; a spinner only for a compact operation of unknown shape. Real-time updates in-place, with no loading. |
| **empty** | An intentional state of its own, with copy + the next action. Never visually identical to loading. |
| **error** | A retry affordance, not a dead end. It tells "failed to load" apart from "you are not allowed to see this" (permission). |
| **denied** | Not one of the five, decided alongside them: the reason in the empty state's shape, no retry — the law is `ARC-ERR-9`/`UST-9`. |
| **not found** | Decided alongside them too, for a read by id: the id does not resolve — deleted, mistyped, or another organization's record, which the backend answers 404. A stated reason and the way back to the collection; no retry, because retrying finds nothing again — the law is `UST-10`. |
| **partial** | Paginated / streamed / null fields — the dangerous middle that devs forget. |
| **success** | The only one that normally gets built. |

```mermaid
stateDiagram-v2
    [*] --> loading
    loading --> empty: data.length == 0
    loading --> error: query.isError
    loading --> partial: null fields / paginated
    loading --> success: data present
    partial --> success: more loaded
    error --> loading: retry
```

**UST-2 — honest loading preserves continuity.** Use a skeleton that replicates the next shape on the first load or when the whole useful region will be replaced; use a loading overlay over valid content during an async update that enters loading; use a spinner only for a compact, indeterminate operation of unknown shape. Real-time events update the content in-place without entering loading. On touch screens a list or detail the person can refresh by hand takes pull-to-refresh: the content stays where it is and the system's refresh indicator is the whole loading state — never a skeleton over what they were reading. Never cause a flash/layout shift nor disguise loading as another state (see 02-sdk.md). **[UST-2]**

**UST-3 — empty is product, not absence.** The empty state is an intentional state: copy that explains + the next possible action. Never visually identical to loading — the user has to tell "I am waiting" apart from "there is nothing here". **[UST-3]**

**UST-4 — error with a way out.** The error state offers retry, never a dead end. It tells "failed to load" (retry solves it) apart from "you are not allowed to see this" and "this does not exist" — neither is an error state: the first is the denied surface of `UST-9`, the second the `not_found` outcome of `UST-10`. The text shown is the error's own, translated by its code (`ERR-9`, see 11-error-handling.md). **[UST-4]**

**UST-5 — partial is a state, not a bug.** A paginated list shows the current page + honest navigation; an optional/null field renders a deliberate placeholder (`—`), never a raw `undefined` nor a crash. The middle ground between "nothing" and "everything" is designed, not endured. Dynamic pagination consumption in 02-sdk.md. **[UST-5]**

**UST-6 — mutation feedback contract.** Every async action has: a pending that **disables the trigger** (no double-fire) and a result that is **always surfaced** — success and error via toast or inline. A silent mutation does not exist. An action fired from a confirmation surfaces its failure **inside** that confirmation, which stays open with the error's text — a toast behind a dialog that already closed reports a failure the person can no longer act on. **[UST-6]**

**UST-7 — destructive confirms first, always.** Every destructive action — delete, revoke, cancel, remove access, end a session — goes through explicit confirmation before firing. "Undo instead of confirm" is not an alternative: an undo toast lasts seconds, is missed by whoever looked away and by a screen reader that announced something else, and cannot recall what already reached other people (an e-mail, a revoked session, a webhook). The confirmation's copy states the **consequence** and **whether it can be undone** — `Ana loses access to 3 projects right away. This cannot be undone.` — never `Are you sure?`, which asks the person to do the thinking the screen should have done. Its confirm button names the action (`Delete user`), never `OK`/`Yes`. **[UST-7]**

**ARC-ERR-9 — the cause of a block decides whether the action stays.** What someone could unlock with the record staying as it is **stays on screen, inert, with its reason** within reach — a tooltip on hover and focus on the web, a tap that opens the reason on native: a missing permission, the commercial plan (`raising the credit limit requires a contract above the minimum tier`), an exhausted limit of the account (`10 of 10 seats in use`), an unmet dependency (`no payment method registered`). Removing that affordance produces the four failures the constitution lists — the user does not know the capability exists, does not know what unlocks it, sees a different screen than a colleague on the same build, and reads the absence as a bug. What the **record's own state** rules out **leaves**: a paid invoice has no `Pay`, a shipped order no `Ship`. The status already says it, and an inert item per verb buries the ones that work. The two causes are told apart by the contract, never by eye: a permission comes from the session, and a verdict's `reason` is a code the app either lists as explained (who may, plan, limit) or does not (state). A submit that waits for the form to be valid, a transfer or the connection is neither case: it stays inert and says what it waits for. **Exception:** a control disabled while its own mutation is in flight owes no sentence — the loading indicator already is the reason (`UST-6`). **[ARC-ERR-9]**

**UST-8 — the reason is copy with a contract, and it is reachable.** The disabled reason is a short sentence naming what is missing (`Requires the Delete users permission`, `All 10 seats of the plan are in use`, `Raising the credit limit requires a contract above the minimum tier`) — never a generic `Not available`, never the raw code, never data the user may not see. It comes from the permission/error catalogue (`ARC-SEC-12`, `ARC-ERR-1`), so the same block reads the same on every screen. When the product has a path that unlocks it, the surface offers that path next to the inert control (`Compare plans`, `Add a payment method`, `Request access`) — the blocked control is where the user already is, which makes it the cheapest place to explain a business rule. And it has to be **reachable**: the blocked control stays in the tab order (`aria-disabled`, not the `disabled` attribute), refuses activation, shows the reason on hover **and** on keyboard focus, and is described by it, so a screen reader hears it too (see 08-accessibility.md). A control with the `disabled` attribute fires no pointer event and takes no focus, so a tooltip hung on it never opens — an unreachable tooltip is the same as no reason at all, plus the illusion of one. A phone has no hover, so on native the blocked control looks unavailable and **stays tappable**: a tap never runs the action — it opens the reason (a compact popover on iOS, a persistent plain tooltip on Android) until a tap outside. The one exception is an item inside a menu (`TuryMenu`, a row's `⋯`): a menu already lists its items as rows, so the item is dimmed and not pickable and the reason is the item's second line, under its label — no popover over a menu; VoiceOver · TalkBack still focus it, read the reason with its name and announce it as unavailable. **[UST-8]**

**UST-9 — a denied read renders its reason in place of the content.** A list, table, panel or page the user may not read — no permission, but also a plan/contract that does not include it (`Usage reports start on the Business contract`), a closed period, a feature not contracted — renders a **stated-reason card in the empty state's shape**: icon, title, the reason, and the next action when one exists (`Request access`, `Compare contracts`). It is not the error branch: there is no retry, because retrying changes nothing. It is not the empty branch either: `there is nothing here` and `you may not see what is here` are different facts, and collapsing them makes the user believe the data was lost. The surface stays in the layout — the table keeps its header and toolbar, the section keeps its title — so the screen does not silently shrink between two accounts. **[UST-9]**

**UST-10 — the outcomes are derived once, in the canonical order.** The order between them is law, not preference: `pending` → `denied` → `not_found` → `error` → `empty` → `success`. `denied` and `not_found` are decided **before** `error`, because a denial or a missing record that reaches the generic branch is swallowed by it and the user is offered a retry that can never work; `empty` is decided **after** the read succeeded, because a pending `undefined` is not an empty list. `not_found` belongs to a read by id — a detail page, a deep-linked sheet, a notification's target: the id does not resolve, which includes another organization's record (the backend answers it 404, never 403, so the screen does not confirm it exists). It renders a stated reason (`This invoice no longer exists or is not in this organization`) and the way **back to the collection** — never a retry, never a blank surface. Restating that order per surface means restating it wrongly somewhere, and the wrong one stays invisible until a customer hits it. So the order lives in one derivation that every surface consumes, and a screen chooses **what** each outcome looks like, never **whether** it exists. **[UST-10]**

**UST-11 — a data surface receives the outcome, never a fallback.** A table, a list, a select or a region takes the derived outcome and paints all five states itself — that is what makes forgetting one impossible rather than merely discouraged. Feeding it `query.data ?? []` instead is the defect this whole section exists to stop: it converts a failure into `no results found`, which is the one screen that tells the user a lie they cannot detect. The data is unreachable before the read succeeded, so the fallback has nowhere to happen. **[UST-11]**

**UST-12 — offline is a state, not an error per request.** When the device has no connection, what was already loaded **stays on screen**, marked with when it was last brought up to date; a number only the network can tell right now — a balance, stock, a live total — shows `—` instead of a stale value read as current; every write renders inert with the reason `No connection` · `Sem conexão` (`UST-8`), never a submit that fails three seconds later. **Nothing is queued and nothing is resent automatically**: a write the person did not see land is a write they did not decide to repeat. When the connection returns, the writes become available again — they do not fire by themselves — and **no read asks again by itself**: a first read the drop interrupted finishes, and what is on screen keeps its date and offers the refresh (`PRF-5`). A write that was already in flight when the connection dropped fails like any failure (`UST-6`, inline when its surface is still open — `ERR-10`) and offers a **manual** retry that resends the same request with the same idempotency key (`ARC-IDM-6`), so a write that did reach the server is not applied twice. A read that never loaded is the `error` outcome with its retry: offline adds no outcome, it decides what the existing ones look like without a network. On the web the same holds for a management app that loses the network mid-task. **[UST-12]**

**UST-13 — a device permission the person turned off is a denial with a way back.** Camera, photos, location, notifications, contacts: when the operating system's permission is denied, the feature that needs it stays on screen and states which permission is off and what it is for, with an **Open Settings** action on native (the browser's site settings instructions on the web). It is the denied kind of `ARC-ERR-9` — never a hidden button, never a permission prompt fired again in a loop (the system will not show it twice), never a generic error. The first request is asked in context, when the person reaches for the feature, with one line saying why — never at launch. **[UST-13]**

**UST-14 — an action's outcome is read in its standard shape, and each shape has one look.** When an action answers something other than the record it changed, the answer is one of four shapes the backend publishes for every product (`turystack-backend-pattern` › `CTL-17`), and the screen reads each with one helper instead of a field per endpoint. **Next step** (`next_action`): a `redirect` navigates inside the product, an `external_link` opens the provider's page (refused once it expired — the screen asks for a fresh one), a `challenge` hands the step to its handler; an unknown type is a defect, never ignored. **Code sent** (a code dispatch): the screen says where the code went (the masked destination) and counts the resend down from `resend_available_at` — the button inert with `Resend in 40 s` until then (`UST-8`) — never a timer the screen invented. **Work deferred** (`202` with an async operation): the screen shows it as running, follows the operation's `poll` until `succeeded` or `failed`, and says the outcome; a `202` is never read as done. **Caveats** (`warnings`): the success is surfaced as a success (`UST-6`), and each warning's code is translated like an error's and shown beside it — never dropped, never shown as an error. **[UST-14]**

**ARC-CON-11 — an action that reaches other records confirms with its impact.** When deleting, deactivating, cancelling or archiving reaches entities besides the one named, the confirmation shows what goes with it **before** the confirm button: each impacted kind's **true total**, a bounded sample of the affected records (the total heads it and what the sample leaves out is counted, never hidden), whatever forbids the action outright, and whether it can be undone — an irreversible action is acknowledged, not merely clicked. The impact is the backend's impact read, one shape for every action (`action`, `reversible`, `notice`, `impacted`, `blocking`); each product computes it in its own use-case, and the client never counts it from the loaded list, which sees 10 of 4,300 rows and never sees the effects it did not fetch. While that read is pending the confirm stays inert with its reason (`UST-8`); if it fails, confirming is not offered — the button stays visible and inert with the reason (`ARC-ERR-9`), because a blind confirmation is worse than no confirmation. An action that only blocks the entity itself reaches nothing else, so its read carries one `notice` line and the confirmation shows just that text; an action that never reaches anything is the simple confirmation of `UST-7`. **[ARC-CON-11]**

**ARC-CON-10 — optimistic declares the three steps.** An optimistic update only exists with the three written down: a snapshot before the write to the cache; reconciliation with the response on success (the server may have written a different value); restoring the snapshot **and a visible error** on failure. Reverting silently is worse than not being optimistic — the value "comes back on its own" and the user does not know the action failed. Without the three, invalidate and wait. **[ARC-CON-10]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| UST-2 | Skeleton on the first load/full replacement; overlay when valid content stays; real-time with no loading; a manual refresh on touch is pull-to-refresh over kept content | Same, with native-ui's `TurySkeleton`; pull-to-refresh (`.refreshable` · `PullToRefreshBox`) keeps the content | constitutional | `manual` | Scenarios 1 and 4 / ❌ |
| UST-3 | Intentional empty with copy + next action; never identical to loading | Same, with `TuryEmptyState` | constitutional | `manual` | Scenario 1 / ❌ |
| UST-4 | Error with retry; failed-to-load ≠ permission-denied ≠ not-found; the error's text translated by its code | Same, with `TuryErrorState` and its retry | constitutional | `manual` | Scenario 1 / ❌ |
| UST-5 | Partial designed: honest pagination, null field with a deliberate placeholder | Same | constitutional | `manual` | Scenario 1 / ❌ |
| UST-6 | Mutation: pending disables the trigger; success/error always surfaced (toast or inline); a confirmed action's failure stays inside the open confirmation | Same: a pending `Mutation` disables the trigger; success and failure always surfaced; `TuryConfirm` stays open with the failure | constitutional | `manual` | Scenario 2 / ❌ |
| UST-7 | A destructive action always goes through explicit confirmation — never undo instead; the copy states the consequence and whether it can be undone, never `Are you sure?`; the confirm names the action | Same, with `TuryConfirm` | constitutional | `manual` | Scenario 2 / ❌ |
| UST-8 | The disabled reason is catalogue copy, specific, free of the data behind the permission, and reachable by hover, keyboard focus and screen reader (`disabledReason`, never a `disabled` control) | Same copy; the control stays tappable, a tap opens the reason (iOS popover · Android persistent plain tooltip) and never runs the action — a menu item instead shows the reason as its second line; VoiceOver · TalkBack read it with the name and announce it unavailable | constitutional | `test:denial-visible` | Scenario 5 / ❌ |
| UST-9 | A denied read renders a reason card in the empty state's shape, with no retry, keeping the surface in the layout | Same | constitutional | `test:denial-visible` | Scenario 6 / ❌ |
| UST-10 | The outcomes come from one derivation in the canonical order (pending → denied → not_found → error → empty → success); a read by id whose id does not resolve is `not_found` — a reason and the way back to the collection, no retry; a surface chooses what each looks like, never whether it exists | Same: derived once from `QueryState`, in the canonical order; `not_found` pops back to the collection's screen | constitutional | `gate:data-outcome` | Scenario 1 / ❌ |
| UST-11 | A data surface receives the outcome; server data never reaches it through a fallback | Same: no fallback (`?? []` · `.orEmpty()`) between the query and the surface | constitutional | `grit:no-data-fallback` | Scenario 1 / ❌ |
| UST-12 | Offline: loaded content stays, dated; network-only numbers show `—`; writes inert with `No connection` · `Sem conexão`; nothing queued, nothing resent and nothing read again automatically on reconnect; a write cut by the drop shows its error with a manual retry (same idempotency key) | Same, from the system's network monitor (`NWPathMonitor` · `ConnectivityManager`) | constitutional | `manual` | ❌ |
| UST-13 | A denied device permission keeps the feature on screen with which permission is off and why, plus Open Settings; asked in context, never at launch, never re-prompted in a loop | `TuryDeviceAccess` · `TuryDeviceAccessPrompt`: denied → the reason and **Open Settings** | constitutional | `manual` | ❌ |
| UST-14 | An action's outcome is read in its standard shape through one helper: `next_action` followed (redirect navigates, external_link opens unless expired, challenge to its handler, an unknown type a defect); a code dispatch shows the masked destination and counts the resend down from `resend_available_at`; a `202` followed by its operation's `poll` until it ends; `warnings` translated by code beside the success | Same shapes, read by the native-molda client; the countdown from `resend_available_at` | constitutional | `manual` | UST-14 / ❌ |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows in this section is how the Turystack frontend expresses them.

| ID | Law | How this stack expresses it | Mobile (iOS · Android) |
|---|---|---|---|
| `ARC-ERR-8` | A remote read has five outcomes; all of them decided. | five branches with intentional DOM, proven by fixtures in the component test | five branches, proven in the screen's test |
| `ARC-ERR-9` | A block of permission, plan or limit is stated (`UST-8`, `UST-9`); what the record's state rules out leaves. | `offeredActions` over the record's `can` takes out what its state rules out; what stays is inert with a reachable reason — `disabledReason={reasonOf(entity.can.verb)}` (`UST-8`); denied surface with react-ui's `Unavailable` (`UST-9`) | inert control with its reason, revealed by a tap (`disabledReason`, `TuryProtected`, `can` verdicts); a denied surface states why (`TuryUnavailable`) |
| `ARC-CON-10` | An optimistic write declares snapshot, reconciliation and rollback. | `setQueryData` only with snapshot, reconciliation and a visible failure | `setQueryData` only with snapshot, reconciliation and a visible failure |
| `ARC-CON-11` | A cascading write declares its blast radius, read from the authority, before the confirm. | the confirm reads the impacted set from the API before offering the button | `TuryActionImpact` reads the impacted set before offering the button |
| `ARC-CON-9` | A replica is derived; a write declares what it invalidates. | the mutation invalidates the generated keys of what it changed | the mutation invalidates the keys of what it changed |
| `ARC-ERR-6` | The consumer branches on a code, never on a message. | the branch reads `apiExceptionOf(error)?.code`, never the rendered message | the branch reads `ApiError.code` · `ApiException.code` |
| `ARC-ERR-7` | Every error becomes visible feedback or a propagated failure. | every failure becomes inline feedback, a toast or a boundary — never a swallow | same, never a swallowed `try?` · `runCatching` |

The `UST-*` laws that remain are presentational: *how* each outcome shows up in
this stack (skeleton × overlay, empty copy, retry affordance). The fact that the
five exist is `ARC-ERR-8`.

---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated. **Never copy a comment into real code**: feature, route and screen code carries none, and doc comments live only on reusable code (`STR-12`).

**Mechanisms per rule:**

- **ARC-ERR-8 / UST-10** — `useDataOutcome` from `@turystack/react-hooks` turns a `~sdk` query result into `DataOutcome<T>`, a union discriminated on `status`: `pending`, `denied`, `not_found`, `error`, `empty`, `success`. The canonical order lives in that derivation, so no screen restates it. `select` cuts the rows out of the paginated envelope (`meta` still goes to `Pagination` by itself — `API-7`); `empty` defaults to an empty array and takes a predicate when the payload is not one. Which error codes mean *denied* is answered once, at the root, through `DataOutcomeContext` — never by an `error.statusCode === 403` scattered through components (`ARC-ERR-6`, `ERR-8`). `data` exists only on the `success` member, which is what makes the fallback of `UST-11` impossible to write. `not_found` is decided the same way as denial — once, at the root, by the not-found codes (the resource's `<module>.not_found` suffix, the framework's `NOT_FOUND`, an HTTP 404 and the app's extra codes passed once as `useDataOutcomeConfig({ notFoundCodes })` of `@turystack/react-i18n`), never by a `statusCode === 404` in a component — and paints a reason with a link back to the collection the route names: react-ui's `Loaded`, `Table` and `List` take that way back as `notFoundAction` (and `notFoundSection` to replace the whole card; `Select` takes `notFoundSection`); `{Entity}DeepLink` and a detail page render it in place of the surface (`RTE-9`). The fixtures for the outcomes are mounted in tests — see 13-testing.md.
- **UST-11** — react-ui's `Table`, `List` and `Select` take `outcome` in place of `items`/`options`, mutually exclusive in the type, and paint all five states: skeleton rows while pending, the reason while denied, a retry while failed, `emptySection` while empty, and a `LoadingOverlay` over valid rows while a refresh is in flight — which is `UST-2` decided by the primitive instead of by each screen. For a surface that is none of the three — a panel, a card, a section of a sheet — `Loaded` takes the same value and hands the data to a function child, and a confirmation reading its blast radius hands it to `ActionImpact` (`ARC-CON-11`). Where nothing paints it for you, the union is read directly and the compiler asks for the branch you left out.
- **UST-2** — react-ui's `Skeleton` replicates the next shape on the initial `isPending` or on a full replacement, such as list pagination. When the query keeps the previous data during `isFetching`, `LoadingOverlay` preserves that content; in `Table`, use the `loading` prop for filter, sort and pagination after the first result. `Loader` stays restricted to a compact operation of unknown shape. A subscription/real-time event applies the change to the cache without turning loading on.
- **UST-3** — an empty composed with `Flex` + `Typography` + a next-action `Button`; in `Table`, the `emptySection` prop.
- **UST-4** — `Alert variant="destructive"` with `Alert.Title`/`Alert.Description` + `Alert.Action` calling `refetch`. The description is `errorText(error)` — the dictionary's text for the error's code (`ERR-9`; branch only on `apiExceptionOf(error)?.code` — see 11-error-handling.md). A permission denial does not render the generic retry alert: it renders the `Unavailable` card (`UST-9`) — decided by the app's one list of denial codes (`useDataOutcomeConfig({ denialCodes })` of `@turystack/react-i18n`, `ERR-8` in 11-error-handling.md), never by one code or the HTTP status scattered through the component. A record that does not exist is not an error either: the same config's not-found list (`NOT_FOUND`, any `.not_found` code, a 404, plus `notFoundCodes`) yields the `not_found` outcome, painted with `notFoundAction` — the way back to the collection (`RTE-9`) — and never a retry.
- **UST-5** — react-ui's `Pagination` fed by the response's `meta` (`mode: 'page' | 'cursor'` — the complete switch is a law of 02-sdk.md); an optional field renders a deliberate `—`.
- **UST-14** — the readers are `@turystack/react-i18n`'s, by shape: `followNextAction(response, { navigate, open, challenge, other })` reads `next_action` (or the step itself), navigates a `redirect`, opens an `external_link` with `window.location.assign`, hands a `challenge` to its handler, and answers what it did — `'expired'` for a link or challenge past its `expires_at` (the screen asks for a fresh one), `'refused'` for a URL it will not follow — a `redirect` that is not a path of the app nor an absolute URL of an origin passed in `origins` (an `http(s)` origin, or a native app's private scheme as `br.com.acme.customer:`), an `external_link` or challenge URL that is not `https:` — and `'unhandled'` for a type no handler took; the caller treats both as a defect. The sign-in app follows the login's answer the same way: `followNextAction(response, { navigate, open, origins })`, `origins` being its own `window.location.origin` and the origin (or private scheme) of the pending authorization's `redirect_uri` — the same callback the `OAuthModule` registered — and a `'refused'` shows an error on the form instead of leaving. A code dispatch: `const { canResend, seconds } = useResendCountdown(dispatch)` of `@turystack/react-hooks` and `useResendText()(seconds)` for the label (`Resend in 30 s` → `Resend code`), the button inert with that reason while `!canResend`; `isCodeExpired(dispatch)` tells the code field to ask for a new one. A `202`: the operation's `poll` is the generated `GET` of the operation, polled with `refetchInterval` while `status` is `queued` or `running` (its `retry_after` is the interval when present), stopped at `succeeded` or `failed`, the failure's `error.code` translated by `errorText`. Warnings: `warningsOf(response)` and `useWarningText()(warning)` — the dictionary's `<module>.warnings.<name>` with the warning's values, `outcome.warning_fallback` when the entry is missing, never the code — shown in an `Alert` beside the success toast or inside the surface that stays open.
- **UST-6** — `Button loading={isPending}` (the prop already blocks a new click); react-ui's `toast.success(...)` / `toast.error(errorText(error))`; an inline field error via RHF's `setError` (see 05-forms.md). An action behind `Confirm` or `ActionImpact` uses `mutateAsync` in `onConfirm` and rethrows `new Error(errorText(error))`: the rejection keeps the dialog open and shows that text inside it. Invalidating the list on success is a law of 02-sdk.md.
- **UST-7** — react-ui's `Confirm` (`title`, `description`, `confirmText`, `onConfirm`, `onClose`) controlled by `useDisclosure` from `@turystack/react-hooks` — never a hand-rebuilt modal (see 03-components-client-state.md). `description` is the consequence and its reversibility, from the dictionary; `confirmText` is the verb; `confirmProps={{ variant: 'destructive' }}` puts the one filled destructive button inside the dialog, so the trigger outside it never is one (a menu item or a non-filled button). An action that reaches other records composes `ActionImpact` instead, which is `Confirm` fed by the impact read (`ARC-CON-11`).
- **UST-12** — the root reads connectivity once (`onlineManager` of TanStack Query on the web; `NWPathMonitor` · `ConnectivityManager` behind the `QueryClient` on native) and pauses fetching while offline, so cached data stays as `success` instead of turning into `error`; `dataUpdatedAt` dates it. A write control takes `disabledReason={t('app.offline')}` from the same flag; a field whose value only the network can tell renders `—` while offline. `createQueryClient` sets the mutations' default to `networkMode: 'always'` and `retry: 0`, because TanStack's own default (`online`) pauses a mutation while offline and fires it on reconnect — the queue this law forbids. Its queries set `refetchOnReconnect: false` and `refetchOnWindowFocus: false`: a query paused before its first answer still runs, one that has data waits for the person (`PRF-5`). A mutation that failed because the request never got an answer keeps its variables and its idempotency key, and the error's retry calls `mutate` again with both — the person presses it, nothing presses it for them.
- **UST-13** — native-ui's `TuryDeviceAccess` reads the OS permission (`notAsked`, `denied`, `deniedForever`…) and `TuryDeviceAccessPrompt` paints it: the first ask in context, and once denied the reason with **Open Settings**. The web twin is the browser's `Permissions` API state with the instruction to re-enable it in the site settings.
- **ARC-ERR-9 / UST-8** — native: native-ui controls take the same `disabledReason`; the control keeps its tap, opens `TuryDisabledReasonPopover` (iOS) · a persistent plain tooltip (Android, Material `PlainTooltip`) instead of acting — a `TuryMenu` item instead dims and carries the reason as its second line —, and folds the reason into its accessibility label with the value "Unavailable" — never only an accessibility hint, which a person can switch off. Who decides the block: a **fact in the response** (`invoice.status`, `data.length`) is read straight from the SDK type; a **business rule** (contract tier, quota, lifecycle) arrives as a published verdict — `<entity>.can.<verb>`, `{ allowed: boolean, reason: string | null }` in the entity's contract, `reason` a catalogue code (`sales.order_already_shipped`) present iff `allowed` is false — and is read in two steps. First, whether the action is offered: `support/action-offer` holds the app's one list of explained codes (who may, plan, limit) and two functions over it — `isActionOffered(verdict)`, true when allowed or when the reason is on the list, and `offeredActions(actions)`, which takes a menu's or a footer's actions, each with its `verdict`, and drops the ones the record's state rules out (Scenario 5). Then, for what stayed, `disabledReason={reasonOf(member.can.promote)}`. `reasonOf` comes from the same `useErrorText()` as `errorText` (`ERR-9` in 11-error-handling.md): `undefined` while allowed, else the dictionary's words for the code — never the code itself. The component never re-derives the rule from tier/plan/status fields. `can` holds business verdicts only: a permission is not in it, it stays with `<Protected>`. Missing verdict in the contract is a backend blocker like any missing symbol (see 02-sdk.md), not a rule to reimplement here. The reason goes in the control's `disabledReason` prop — `Button`, `DropdownMenu.Item`/`CheckboxItem`/`RadioItem`, `Tabs.Trigger`, the `Layout.Sidebar` rows, `Toggle`, `SegmentedControl` (`optionDisabledReason`), `Radio`, `Checkbox`, `Accordion` items, `Tag`, `FilterChip`, `BulkAction`, `SpotlightSearch` items and `Stepper.Step`. It blocks the control and keeps it keyboard-reachable, opens a tooltip on hover **and** focus, and wires the sentence as the accessible description — never a `title` attribute, never a hand-made wrapper around a `disabled` control (`Tooltip` over a disabled button reaches the mouse only). Permission blocks go through `<Protected>`, which applies exactly this treatment (see 12-security-permissions.md).
- **UST-9** — `Unavailable` ships in `@turystack/react-ui`: the empty state's shape with a lock — icon, `title` (default: the `unavailable.title` label), `reason` (translated catalogue text, `string | undefined`; missing or blank, it reads the `unavailable.reason` label — the card is never drawn reasonless) and an optional `action` — and no retry. The app never builds its own copy in `src/ui/`. The name is deliberately not `PermissionDenied`: the same card serves a plan/contract that does not include the feature, a closed period or a permission the session lacks. `Table`, `List`, `Select` and `Loaded` already render it on a `denied` outcome, with `outcome.reason`; their `deniedSection` takes your own `<Unavailable … size="sm" variant="plain" />` when the surface has a title or a way out to add, and header and toolbar survive either way. A panel or page uses it directly (`variant="outlined"`, the default, draws the dashed edge of the region). It is chosen by the denial codes of `useDataOutcome` (`ERR-8`), by a verdict the entity publishes (`reason={reasonOf(report.can.read)}`), or by `<Protected fallback={<Unavailable … />}>` when permission is known upfront and no request is even made.
- **ARC-CON-11** — the contract publishes `GET /{resources}/{id}/impact?action=<verb>`, whose response is `ActionImpactSchema` from `@turystack/fields` (the shape: `action`, `reversible`, `notice`, `impacted[{ kind, count, sample[{ id, label }] ≤ 20 }]`, `blocking[{ code, count }]`); the `~sdk` read (`deleteUser.impact({ user_id: user.user_id })`, the options the generator writes from `x-impact`) is read by `useQuery`, enabled only while the dialog is open and wrapped in `useDataOutcome`. react-ui's `ActionImpact` takes that outcome as `impact` and paints every state: a skeleton and an inert confirm (`labels.actionImpact.pending`) while pending; an `Alert` with a retry and an inert confirm on `error`; the reason on `denied`; the blockers with confirm inert on the first one; each kind's total with its sample in a bounded scroll and `+N more`; the `notice` as one `Alert` line; and `acknowledge` mode when `reversible` is `false`. The product passes `action` (the verb it asked — a read answering another verb blocks like a failed one), `kindLabel(kind, count)` from its own copy and `blockingLabel(code, count)` as `errorText.reasonOf({ allowed: false, reason: code })` — the blocker code is a catalogue code read through the one lookup (`ERR-9`), never re-keyed by hand. Confirm is offered only by an `empty` read or a settled `success` with no blocker: a refresh in flight holds it on `labels.actionImpact.pending`, and a blank label or reason falls back to react-ui's own sentence, so the block never depends on a string being non-empty. `Confirm` itself takes no impact: its `content` stays for other cases.
- **ARC-CON-10** — TanStack Query: `onMutate` cancels the query, takes a snapshot (`getQueryData`) and returns it as context; `onError` restores it (`setQueryData(queryKey, context.previous)`); an accepted write marks the read stale by itself (02-sdk.md), and `onError` invalidates it too — the final truth comes from the server.

### ✅ How to do it

**Scenario 1 — a query-backed list, with the five outcomes derived once:** `[ARC-ERR-8, UST-2, UST-3, UST-4, UST-5, UST-10, UST-11]`
```tsx
// src/features/invoices/components/invoice-list/invoice-list.types.ts
import type { ListInvoicesQuery } from '@/~sdk/invoice/list-invoices'

export type InvoiceListProps = {
  params: ListInvoicesQuery
  onCreate?: () => void
  onPageChange: (page: number) => void
  onLimitChange: (limit: number) => void
}
```
```tsx
// src/features/invoices/components/invoice-list/invoice-list.tsx
import { useDataOutcome } from '@turystack/react-hooks'
import { Button, EmptyState, List } from '@turystack/react-ui'

import { useListInvoices } from '@/~sdk/invoice/list-invoices'

import { InvoiceCard } from '@/features/invoices/components/invoice-card/invoice-card'

import type { InvoiceListProps } from './invoice-list.types'

export function InvoiceList({
  onCreate,
  onLimitChange,
  onPageChange,
  params,
}: InvoiceListProps) {
  const query = useListInvoices(params)
  const outcome = useDataOutcome({
    query,
    select: (page) => page.data,
  })

  return (
    <List
      emptySection={
        // empty: intentional — copy + next action, and the only one of the five
        // that carries wording of this screen's own
        <EmptyState
          action={<Button onClick={onCreate}>New invoice</Button>}
          description="Create the first invoice to get started"
          title="No invoices around here"
        />
      }
      itemKey="invoice_id"
      outcome={outcome}
      pagination={
        // partial: the mode the contract returned, never one of our own
        query.data?.meta.mode === 'page'
          ? {
              mode: 'offset',
              onPageChange,
              // one event: the caller writes { limit, page: 1 } at once
              onRowsPerPageChange: onLimitChange,
              page: query.data.meta.page,
              rowsPerPage: query.data.meta.limit,
              total: query.data.meta.total_items,
            }
          : undefined
      }
      renderItem={(invoice) => <InvoiceCard invoice={invoice} />}
    />
  )
}
```

Loading, error and denied are not absent from this component — they are decided
by the primitive, from the same value, in the order `UST-10` fixes. What stayed
is the only decision that was ever this screen's: what its empty state says.

For a surface that is neither a table nor a list — a panel, a card, a section of
a sheet — `Loaded` takes the same value: `[UST-10, UST-11]`

```tsx
// src/features/organizations/components/organization-contract-panel/…tsx
const query = useGetContract({ organization_id: organizationId })
const outcome = useDataOutcome({ query })

return (
  <Loaded outcome={outcome} size="sm">
    {(contract) => <ContractSummary contract={contract} />}
  </Loaded>
)
```

A confirmation that reads its blast radius before offering the button
(`ARC-CON-11`) takes the same value: `ActionImpact` paints the five states of
the impact read, with the confirm inert until it can be trusted (Scenario 7).
Only where nothing paints it for you is the union read directly — a `switch` on
`outcome.status` with no `default`, so the compiler asks for the branch you left
out. `[UST-10, ARC-CON-11]`

**Scenario 2 — mutation with pending, feedback and a destructive `Confirm` (an invoice drags nothing along: radius-free case):** `[UST-6, UST-7]`
```tsx
// src/features/invoices/components/invoice-delete/invoice-delete.tsx
import { useDisclosure } from '@turystack/react-hooks'
import { Button, Confirm, toast } from '@turystack/react-ui'

import { useErrorText } from '@turystack/react-i18n'
import { useDeleteInvoice } from '@/~sdk/invoice/delete-invoice'

import type { InvoiceDeleteProps } from './invoice-delete.types'

export function InvoiceDelete({ invoice, onSuccess }: InvoiceDeleteProps) {
  const errorText = useErrorText()
  const confirm = useDisclosure()
  const { isPending, mutateAsync } = useDeleteInvoice()

  async function handleConfirm() {
    try {
      await mutateAsync({ invoice_id: invoice.invoice_id })
    } catch (error) {
      // a rejection keeps the Confirm open and shows this text INSIDE it —
      // never a toast behind a dialog that already closed
      throw new Error(errorText(error))
    }
    toast.success('Invoice deleted') // success ALWAYS surfaced
    onSuccess?.() // list invalidation: see 02-sdk.md
  }

  return (
    <>
      {/* pending disables the trigger; beside the page's other actions it is
          never the filled destructive — that one lives inside the dialog */}
      <Button loading={isPending} onClick={confirm.on} variant="outline">
        Delete invoice
      </Button>
      {/* the consequence and whether it comes back — never "Are you sure?" */}
      <Confirm
        confirmProps={{ variant: 'destructive' }}
        confirmText="Delete invoice"
        description="The invoice and its PDF disappear for everyone in the organization. This cannot be undone."
        onClose={confirm.off}
        onConfirm={handleConfirm}
        open={confirm.value}
        title="Delete invoice?"
      />
    </>
  )
}
```

**Scenario 3 — optimistic update with a defined rollback:** `[ARC-CON-10]`
```tsx
// src/features/notifications/components/notification-item/notification-item.tsx — mutation excerpt
import { useQueryClient } from '@tanstack/react-query'
import { toast } from '@turystack/react-ui'

import { listNotifications } from '@/~sdk/notification/list-notifications'
import { useReadNotification } from '@/~sdk/notification/read-notification'

import type { NotificationItemProps } from './notification-item.types'

export function NotificationItem({ notification, params }: NotificationItemProps) {
  const errorText = useErrorText()
  const queryClient = useQueryClient()
  const queryKey = listNotifications.key(params)

  const { mutate } = useReadNotification({
    onMutate: async (variables) => {
      await queryClient.cancelQueries({ queryKey })
      const previous = queryClient.getQueryData(queryKey) // snapshot = the rollback
      queryClient.setQueryData(queryKey, (current) =>
        current
          ? {
              ...current,
              data: current.data.map((item) =>
                item.notification_id === variables.notification_id
                  ? { ...item, read_at: new Date().toISOString() }
                  : item,
              ),
            }
          : current,
      )
      return { previous }
    },
    onError: (error, _variables, context) => {
      queryClient.setQueryData(queryKey, context?.previous) // DEFINED rollback
      toast.error(errorText(error))
      // no answer may hide a write that landed: the truth comes from the server.
      // An accepted write needs nothing here, the SDK marks its tag stale
      queryClient.invalidateQueries({ queryKey })
    },
  })

  // ...
}
```

**Scenario 4 — choosing feedback by continuity:** `[UST-2]`

| Case | Implementation |
|---|---|
| First load of a list, table or chart | `Skeleton` in the final shape |
| List pagination that swaps every card/item | `Skeleton` of the next items |
| Table filter, sort or pagination with the previous data preserved | `<Table loading />` |
| Filter on an already rendered chart | `LoadingOverlay` over the previous chart |
| Subscription/real-time event | update the cache and render in-place, with no loading state |

**Scenario 5 — what the state rules out leaves, what someone can unlock explains itself:** `[ARC-ERR-9, UST-8]`
```ts
// src/support/action-offer/action-offer.ts
import type { ActionMenuItem } from '@turystack/react-ui'

import type { Verdict } from '@/~sdk/types/verdict'

// who may, plan and limit: unlocked with the record as it is, so the action stays
const EXPLAINED_CODES: ReadonlySet<string | null> = new Set([
  'billing.plan_feature_missing',
  'billing.seats_exhausted',
  'iam.role_above_yours',
])

export type OfferedAction = ActionMenuItem & {
  verdict?: Verdict // the record's `can`; without it, no rule blocks the action
}

export function isActionOffered({ allowed, reason }: Verdict): boolean {
  return allowed || EXPLAINED_CODES.has(reason)
}

export function offeredActions(actions: OfferedAction[]): ActionMenuItem[] {
  return actions
    .filter(({ verdict }) => verdict === undefined || isActionOffered(verdict))
    .map(({ verdict: _, ...action }) => action)
}
```
```tsx
// src/features/orders/components/order-actions/order-actions.tsx
import { useErrorText } from '@turystack/react-i18n'
import { ActionMenu, useProtected } from '@turystack/react-ui'
import { useTranslations } from 'use-intl'

import { Permission } from '@/~sdk/types/permission'

import { offeredActions } from '@/support/action-offer/action-offer'

import type { OrderActionsProps } from './order-actions.types'

export function OrderActions({ onExport, onShip, onView, order }: OrderActionsProps) {
  const t = useTranslations('sales.orders')
  const { reasonOf } = useErrorText()
  const ship = useProtected([Permission.ORDER_SHIP])

  return (
    <ActionMenu
      actions={offeredActions([
        { id: 'view', label: t('viewDetails'), onSelect: () => onView(order) },
        {
          // shipped (sales.order_already_shipped) → gone, whoever is looking;
          // open and no permission → inert, with the permission's reason
          disabledReason: ship.reason ?? reasonOf(order.can.ship),
          id: 'ship',
          label: t('ship'),
          onSelect: () => onShip(order),
          verdict: order.can.ship,
        },
        {
          // the plan lacks it (billing.plan_feature_missing) → inert, with the
          // dictionary's sentence for the code
          disabledReason: reasonOf(order.can.export),
          id: 'export',
          label: t('export'),
          onSelect: () => onExport(order),
          verdict: order.can.export,
        },
      ])}
      ariaLabel={t('optionsOf', { number: order.number })}
    />
  )
}
```

The rule is not here: the domain's guard decided it, the read carried it and
this component renders what arrived. The menu of the row and the footer of the
panel receive the same list, so nothing is offered in one and gone in the other.
When the reason has an exit, it sits next to the inert control (`Compare
plans`), chosen by the code (`ARC-ERR-6`), never by re-deriving the rule from
`order.status`. A code nobody listed reads as state, and its action disappears:
that is why a new code that explains a permission, a plan or a limit enters the
list in the change that creates it, with a test per listed code.

**Scenario 6 — a denied read surface: reason in place of the content:** `[ARC-ERR-9, UST-9, UST-10, UST-11]`
```tsx
// src/features/reports/components/report-list/report-list.tsx
import { useDataOutcome } from '@turystack/react-hooks'
import { Button, Table, Unavailable } from '@turystack/react-ui'

import { useListReports } from '@/~sdk/report/list-reports'

import type { ReportListProps } from './report-list.types'

export function ReportList({ columns, onRequestAccess, params }: ReportListProps) {
  // `denied` is decided BEFORE `error`, from the app's one list of denial codes
  // (useDataOutcomeConfig of @turystack/react-i18n, given to DataOutcomeContext at the root — 11-error-handling.md);
  // its reason is the dictionary's text for the code, so no retry is ever offered
  const query = useListReports(params)
  const outcome = useDataOutcome({
    query,
    select: (page) => page.data,
  })

  return (
    <Table
      columns={columns}
      // Table already draws Unavailable on a denied read; deniedSection adds
      // the title and the way out. The denial goes in the body: header and
      // toolbar stay, so the screen does not shrink for whoever lacks access
      deniedSection={
        outcome.status === 'denied' ? (
          <Unavailable
            action={<Button onClick={onRequestAccess}>Request access</Button>}
            reason={outcome.reason}
            size="sm"
            title="You do not have access to these reports"
            variant="plain"
          />
        ) : undefined
      }
      itemKey="report_id"
      outcome={outcome}
    />
  )
}
```

**Scenario 7 — destructive with a blast radius before the confirm:** `[ARC-CON-11, UST-6, UST-8, UST-11]`
```tsx
// src/features/users/components/user-delete/user-delete.tsx
import { useQuery } from '@tanstack/react-query'
import { useDataOutcome, useDisclosure } from '@turystack/react-hooks'
import { ActionImpact, Button, toast } from '@turystack/react-ui'
import { useTranslations } from 'use-intl'

import { useErrorText } from '@turystack/react-i18n'
import { deleteUser, useDeleteUser } from '@/~sdk/user/delete-user'

import type { UserDeleteProps } from './user-delete.types'

export function UserDelete({ onSuccess, user }: UserDeleteProps) {
  const t = useTranslations('users')
  const errorText = useErrorText()
  const confirm = useDisclosure()
  // GET /users/{user_id}/impact?action=delete — a READ OF THE BACKEND, fired
  // only while the dialog is open, never counted here
  const query = useQuery({
    ...deleteUser.impact({ user_id: user.user_id }),
    enabled: confirm.value,
  })
  const impact = useDataOutcome({ query })
  const { mutateAsync } = useDeleteUser()

  // a kind is a string the API sends: name the ones this screen knows (the
  // message keys stay checked by tsc); any other reads as a general word —
  // with `undefined`, ActionImpact writes the kind itself (`team_membership`)
  function kindLabel(kind: string, count: number) {
    switch (kind) {
      case 'organization':
        return t('kinds.organization', { count })
      case 'team':
        return t('kinds.team', { count })
      default:
        return t('kinds.other', { count }) // "3 records", never the key (TXT-9)
    }
  }

  async function handleConfirm() {
    try {
      await mutateAsync({ user_id: user.user_id })
    } catch (error) {
      // a rejection keeps the dialog open and shows this text
      throw new Error(errorText(error))
    }
    toast.success(t('deleted'))
    onSuccess?.()
  }

  return (
    <>
      {/* the trigger is never the filled destructive: that one is the confirm's */}
      <Button onClick={confirm.on} variant="outline">{t('delete')}</Button>
      {/* ActionImpact, not Modal or Confirm: the radius is READ before the
          decision, and every state of that read is painted by the primitive */}
      <ActionImpact
        // the verb asked: a read answering another verb is not confirmable
        action="delete"
        // a blocker is a catalogue code, read through the one lookup:
        // billing.open_invoice → billing.errors.open_invoice, never the code
        blockingLabel={(code) =>
          errorText.reasonOf({ allowed: false, reason: code })
        }
        confirmProps={{ variant: 'destructive' }}
        confirmText={t('delete')}
        description={t('deleteDescription')}
        impact={impact}
        kindLabel={kindLabel}
        onClose={confirm.off}
        onConfirm={handleConfirm}
        open={confirm.value}
        title={t('deleteTitle', { name: user.name })}
      />
    </>
  )
}
```

The impact's shape comes from the contract like everything else (see
02-sdk.md) — `ActionImpact` renders what it received and counts nothing on its
own. It holds confirm inert, with the reason, while the read is pending, after
it failed, while it refreshes, while `blocking` is non-empty and when the read
answers another verb than `action`; it shows `150 organizations` from `count`,
never the length of the twenty-name `sample`; and an irreversible action
unlocks only after the statement is ticked. What blocks is the read's
structure, never the text: a label that comes back blank reads react-ui's
own `actionImpact.blockerFallback`, so confirm cannot go live by accident.
`reasonOf` formats with no values, so a blocker sentence that names the count
(`{count, plural, …}`) reads through `errorText` instead, with the count as
metadata — `blockingLabel={(code, count) => errorText({ code, message: '',
metadata: { count } })}`; a code the dictionary lacks then comes back `''`,
which falls back the same way.

### ❌ Never do

```tsx
// ❌ [UST-14] an outcome read by hand, field by field, endpoint by endpoint
window.location.href = response.redirect_to          // followNextAction(response, { navigate, open, origins })
const [left, setLeft] = useState(60)                 // useResendCountdown(dispatch) — the server said when
if (response.status === 202) toast.success('Done')   // follow the operation's poll until it ends
toast.success('Saved')                               // and the warnings: useWarningText() beside it

// ❌ [ARC-ERR-8] happy-path-only: zero branches — a white box for whoever has no data
export function InvoiceList({ params }: InvoiceListProps) {
  const { data } = useListInvoices(params)
  return <>{data?.data.map((invoice) => <InvoiceCard invoice={invoice} key={invoice.invoice_id} />)}</>
}

// ❌ [UST-2] a generic spinner with a known shape — flash + layout shift on the swap
if (isPending) {
  return <Loader />
}

// ❌ [UST-2] a skeleton wipes a useful table during pagination/refetch
if (isFetching) {
  return <UserTableSkeleton />
}

// ❌ [UST-2] a real-time event treated as a new blocking request
return <Table loading={lastEventIsBeingApplied} />

// ❌ [UST-11, UST-3] silent fallback: a failed or pending read turns into a FALSE empty,
// which is the one screen the user cannot tell apart from the truth
const invoices = data?.data ?? []
if (invoices.length === 0) {
  return <Typography>No invoices</Typography>
}

// ❌ [UST-10] the five branches restated by hand — this one puts `error` before
// `denied`, so every denial is offered a retry that can never work
if (isPending) return <Skeleton />
if (error) return <Alert variant="destructive">…</Alert>
if (isDenial(error)) return <Unavailable reason={errorText(error)} /> // unreachable

// ❌ [UST-10] the order restated correctly, and still wrong: the next screen
// restates it again, and that is the one that gets it backwards
if (isPending) return <Skeleton />
if (isDenied) return <Unavailable reason={errorText(error)} />
if (error) return <Alert variant="destructive">…</Alert>

// ❌ [UST-11] the outcome derived and then thrown away to feed the old prop
const outcome = useDataOutcome({ query })
<Table items={outcome.status === 'success' ? outcome.data : []} … />

// ❌ [UST-4] a dead-end error with a hand-rewritten message (see 11-error-handling.md)
if (error) {
  return <Typography>Something went wrong</Typography>
}

// ❌ [UST-5] an optional field rendered raw — partial not designed
<Typography>{formatDate(invoice.paid_at)}</Typography> // paid_at null → "Invalid Date" on screen

// ❌ [UST-6, UST-7] destructive with no Confirm, no pending, no feedback —
// a guaranteed double-fire and the user never knows whether it worked
<Button onClick={handleDelete} variant="destructive">Delete</Button>
// where handleDelete calls mutate() directly, with no loading, toast or confirmation

// ❌ [UST-7] undo instead of confirmation — a 5-second toast is not a decision,
// and the revoked session or the sent e-mail does not come back
deleteUser.mutate({ user_id: user.user_id })
toast('User deleted', { action: { label: 'Undo', onClick: handleRestore } })

// ❌ [UST-7] a question and a "Yes" — the copy says nothing about what happens
<Confirm confirmText="Yes" description="Are you sure?" title="Confirm" />

// ❌ [UST-6] the confirmed action's failure as a toast — the dialog closed, the error floats behind it
onError: (error) => toast.error(errorText(error))

// ❌ [UST-10] a missing record offered a retry — retrying finds nothing again
if (error) return <Alert variant="destructive"><Alert.Action><Button onClick={refetch}>Try again</Button></Alert.Action></Alert>
// ✅ not_found → "This invoice no longer exists or is not in this organization" + "Back to invoices"

// ❌ [UST-12] offline treated as an error per request — the list the person was reading vanishes
if (!navigator.onLine) return <Alert variant="destructive">Something went wrong</Alert>

// ❌ [UST-12] a stale balance shown as current while offline — it should read "—"
<Stat label="Balance" value={formatMoney(account.balance)} />

// ❌ [UST-12] a write queued offline and replayed on reconnect — sent behind the person's back
const createInvoice = useCreateInvoice({ networkMode: 'offlineFirst', retry: 3 })

// ❌ [UST-12, PRF-5] the network came back, so every read on screen asks again by itself
new QueryClient({ defaultOptions: { queries: { refetchOnReconnect: true } } })

// ❌ [UST-13] the scan button hidden because the camera permission was denied — and the prompt fired again
{cameraAllowed && <Button onClick={handleScan}>Scan receipt</Button>}

// ❌ [UST-8] native: a blocked control that ignores the tap — the reason never opens
Button("Promote") { promote() }.disabled(!member.can.promote.allowed)

// ❌ [ARC-CON-10] optimistic with no rollback — the mutation failed and the cache lies forever
onMutate: (variables) => {
  queryClient.setQueryData(queryKey, next)
}

// ❌ [ARC-ERR-9] the record's state shown as an inert action on every paid invoice —
// the status already says it; `offeredActions` takes it out
<Button disabledReason={reasonOf(invoice.can.pay)}>Pay</Button>

// ❌ [ARC-ERR-9] the state compared at the call site — a second copy of the rule;
// the filter reads `invoice.can.update`
{invoice.status === 'draft' && <Button onClick={handleEdit}>Edit invoice</Button>}

// ❌ [ARC-ERR-9] a second list of codes, in the screen that needed one
const exportHidden = order.can.export.reason !== 'billing.plan_feature_missing'

// ❌ [ARC-ERR-9] a commercial block erased: the customer concludes the product does
// not do it, and nobody ever finds out (this is the expensive one)
{organization.contract_tier !== 'minimum' && (
  <Button onClick={handleUpdateLimit}>Raise credit limit</Button>
)}

// ❌ [UST-8] the business rule re-derived in the component — the day tiers change,
// the screen keeps blocking by the old rule and nothing fails loud (ARC-DEL-1)
const creditLimitBlocked = organization.contract_tier === 'minimum' || organization.seats < 10

// ❌ [UST-8] the verdict ignored and its rule re-derived from the entity's fields —
// member.can.promote already says it, with the reason the domain stands behind
<Button disabledReason={member.role === 'owner' ? t('members.above') : undefined}>Promote</Button>

// ❌ [UST-8] the verdict's reason rendered raw — the reader sees
// "iam.role_above_yours"; it is a code, reasonOf turns it into words
<Button disabledReason={member.can.promote.reason ?? undefined}>Promote</Button>

// ❌ [UST-8] a second lookup for verdicts beside useErrorText — two words for one code
const reason = member.can.promote.allowed ? undefined : t(`iam.errors.${member.can.promote.reason}`)

// ❌ [UST-8] inert with no reason — the screen becomes a puzzle
<Button disabled={full}>Invite member</Button>

// ❌ [UST-8] the reason in a title attribute — mouse-only, after a delay, never
// on keyboard focus or touch, and screen readers announce it inconsistently
<button disabled title="All 10 seats of the plan are in use">Invite member</button>

// ❌ [ARC-ERR-9] a limit removing the control — nothing to read, nothing to reach
{seatsReason === undefined && <Button onClick={handleInvite}>Invite member</Button>}

// ❌ [UST-8] a generic reason that explains nothing
<Button disabledReason="Not available">Invite member</Button>

// ❌ [UST-8] Tooltip over a disabled control — `disabled` drops it from the tab
// order and swallows pointer events, so the reason reaches the mouse at best
// (a wrapper) and keyboard and screen reader never
<Tooltip content="All 10 seats of the plan are in use">
  <Button disabled>Invite member</Button>
</Tooltip>

// ❌ [UST-8] the reason leaking data behind the permission (ARC-SEC-3)
<Button disabledReason="You cannot see the 42 invoices of Acme Corp">Export</Button>

// ❌ [UST-9] a denied read rendered as an error with retry — a button that fails forever
if (error) {
  return <Alert variant="destructive"><Alert.Action><Button onClick={refetch}>Try again</Button></Alert.Action></Alert>
}

// ❌ [UST-9] denial collapsed into empty — the user believes the data was lost
if (outcome.status === 'denied') {
  return <Typography>No reports found</Typography>
}

// ❌ [UST-9] the whole surface vanishing — two accounts, two different screens, same build
{canReadReports && <ReportTable reports={reports} />}

// ❌ [UST-9] an app-local copy of the denied card — react-ui ships Unavailable, and
// Table/List/Select/Loaded already draw it; a second card drifts from the first
// src/ui/unavailable/unavailable.tsx
export function Unavailable(props: EmptyStateProps) {
  return <EmptyState {...props} bordered="dashed" />
}

// ❌ [ARC-CON-11] destructive confirm with no radius: "Delete user?" and 3 teams lose their admin
<Confirm description="This action cannot be undone." title="Delete user?" onConfirm={handleDelete} />

// ❌ [ARC-CON-11] radius counted in the client — it sees the loaded page, not the 4,300 rows
const affected = users.filter((item) => item.manager_id === user.user_id).length

// ❌ [ARC-CON-11] confirm available while the impact is still unknown (or failed to load)
<Button onClick={handleConfirm} variant="destructive">Delete user</Button>

// ❌ [ARC-CON-11, COM-8] the impact painted by hand in a Modal — compose ActionImpact
<Modal open={confirm.value}>
  <UserDeleteImpact impact={impact.data} loading={impact.isPending} />
</Modal>

// ❌ [TXT-9] no words for the kinds — "3 team_membership" in front of the person deciding
<ActionImpact action="delete" impact={impact} … />

// ❌ [ARC-CON-11] the sample's length shown as the total — 20 is a page, 150 is the radius
<Typography>{`${entry.sample.length} organizations`}</Typography>
```
