# Testing

**Concept.** Two levels by the nature of the test: **unit** (pure logic — `support` utilities, hooks, mappers) and **component** (render + interaction as the user sees and uses it: role, accessible name, user-event). The component level gives teeth to this constitution's UX laws: render smoke, the five states, permission as an inert control carrying its reason, clean `axe`. A route is neither: it composes and holds no logic, so it carries no unit test and is proved by its E2E — one file per page route. Every other file with behaviour has its test and clears 85 % on its own. A test asserts the **observable contract** — never the implementation.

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
  - [❌ Never do](#never-do)

**Rules defined here:** `TST-1` · `TST-2` · `TST-3` · `TST-4` · `TST-5` · `TST-6` · `TST-7` · `TST-8` · `TST-9` · `TST-15` · `TST-16` · `TST-17` · `TST-18` · `TST-24` · `TST-L1` · `TST-L2` — the law itself is the *Invariants* table below; every ❌ item cites the id it violates.

---

## 🌐 Generic pattern (portable — stack-independent)

**TST-1 — two levels by the nature of the test.** **Unit** tests pure logic with no render: a `support` utility, a hook, a mapper — input → output, with no infrastructure mocking. **Component** tests render + interaction with the data dependencies mocked at the boundary. The levels are not interchangeable: extractable logic is not tested through a render. **[TST-1]**

**TST-2 — render smoke mandatory in a data-bearing component.** Every component that receives or loads data from the API — in `features/`, `ui/`, `layouts/` or `packages/web-ui` — has at least one test that mounts it without crashing using a minimal fixture and finds an element by semantics. That is the floor: it proves the props contract really mounts. A page is not such a component: it is composed in its route (`RTE-10`), and its proof is the E2E (`TST-9`), not a render test per screen. **[TST-2]**

**TST-3 — an async component tests the five realities, and the states beside them.** Mount with pending, empty list, error, partial data and success — one fixture per state — and assert **intentional non-empty DOM per branch**. Three more fixtures join them where they apply: a read by id mounts **not found** (the reason and the way back to the collection, no retry — `UST-10`); a screen that writes mounts **offline** (content kept, writes inert with `No connection`, network-only numbers `—` — `UST-12`); and every screen renders once at the **largest text size** with each value whole (`ACC-9`). This is the render contract behind `07-ui-states-and-feedback.md`: the test is what proves no state was left implicit. **[TST-3]**

**TST-4 — permission = present, inert and explained.** A permission gate is tested by asserting the element **exists and is inert** without the permission — on the web `aria-disabled="true"` and still focusable, never the `disabled` attribute (`UST-8`) — plus the reason being reachable (its text is the control's accessible description, on web and on native alike) — and usable with it. Asserting absence is the failure now: the law states the denial, it does not erase it (`PRM-2`, `ARC-ERR-9`). What the record's **state** rules out is the opposite case, with one record of each: the action is absent from the record whose `can` refuses it by state, and present and inert, with its reason, on the one a plan or a limit blocks (`ARC-ERR-9`). A denied read surface is tested the same way: the reason card is in the DOM, and no `Try again` control exists next to it. **[TST-4]**

**TST-5 — semantics, not implementation.** Query by role and accessible name; interact through real user events (click, typing, keyboard); never assert on a CSS class, internal DOM structure or internal state. Refactoring the visuals must not break a test. **[TST-5]**

**TST-6 — clean `axe` in component tests.** The component test runs axe on the rendered state and fails on any violation (see `08-accessibility.md`). Accessibility has a gate, not an opinion. **[TST-6]**

**TST-7 — mock at the boundary the component consumes.** The data dependency is replaced at the exact boundary the component uses — the SDK hook — never at layers below it (HTTP interception) in a component test. Mocking below couples the test to the transport and lies about the contract. **[TST-7]**

**TST-8 — one harness for every package: `@turystack/react-testing`.** The providers a spec mounts under — the theme, the messages, the query client, the router, the permissions — are the same in every project, so they live once, in `@turystack/react-testing`: `renderWithProviders`, `renderHookWithProviders`, `apiFailure`, `networkFailure`, `configureTestHarness`. Each package configures it once, in the `vitest.setup.ts` at its root, with its own catalogue and messages (and, in a product app, a `wrapper` with its session); no package keeps a copy of the harness, no spec re-declares a wrapper, and no file imports `render`/`renderHook` from Testing Library. What stays in the package is the project's — messages, the session, fixtures — in `vitest.setup.ts` and `src/support/test/`. **[TST-8]**

**TST-9 — a route is proved by its E2E, never by a unit test.** A route holds no logic (`ARC-DEL-1`): it reads the router, wires callbacks and composes the feature's pieces (`RTE-10`). A unit test of it would mount the same pieces their own tests already mount, under a mocked router that proves nothing about the real one. So `routes/` carries no `.test` at all, and every **page** route has exactly one E2E file, its path mirroring the route's below the layout: `routes/_app/settings/members.tsx` → `e2e/settings/members.e2e.test.ts`, `routes/_app/index.tsx` → `e2e/index.e2e.test.ts`. The technical routes — `__root`, `_app`, `_auth`, `callback` — have no file of their own: signing in to any page exercises them. The pieces the page composes keep their own tests in their folders (`TST-2`, `TST-3`). **[TST-9]**

**TST-15 — a test states a behaviour of the product, and fails when it regresses.** The name is what a person does and sees on the screen, in the product's words — "a member without role.update sees Rename inert, with the reason" — given and when in the `describe` and the arrange, then in the `it`. The assertion is what the user sees and can reach: a role and its accessible name, the text, the state of a control, the screen the router lands on. Never the call the code made, never a snapshot of a large tree, a getter, a type or a constant. A test that cannot fail for a real regression is not written. The same id as the backend's: one law across the stack. **[TST-15]**

```tsx
// ✓ what the person sees
it('a member without role.update sees Rename inert, with the reason', async () => {
  renderWithProviders(<RoleRow role={role} />, { permissions: [] })

  expect(screen.getByRole('button', { name: 'Rename' })).toHaveAttribute('aria-disabled', 'true')
})

// ✗ the code's names and its calls
it('should call useRenameRole', () => {
  expect(mutate).toHaveBeenCalled()
})
```

**TST-16 — an asynchronous flow is waited on by its effect, never for a time.** What a click starts and the screen shows later — a toast, the list with the new row, the page after a redirect — is awaited by what appears: `findBy…` and `waitFor` in a component test, the web-first assertion (`await expect(locator).toBeVisible()`) in a Playwright E2E, a bounded read with backoff of the API or the test audience when the effect is on the server. Never a real wait — `setTimeout`, `sleep`, `delay`, `page.waitForTimeout`, a timer of `node:timers/promises` — in a test or in a helper one calls (an app's `e2e/`, a package's `src/e2e/`, `src/support/test/`, a setup): a helper that sleeps hides the sleep from every test that calls it. A unit or component test whose code under test runs a timer (a renewal, a debounce) drives it with fake timers (`vi.useFakeTimers` + `vi.advanceTimersByTime`), since there the time is an input and nothing is waited for; an E2E suite never fakes its clock — a stage's is real. Crossing to the API does not make a flow critical: only the most critical ones — the sign-in, the action that makes money — are tagged `@smoke` in the E2E (`TST-17`). The same id as the backend's. **[TST-16]**

**TST-17 — one E2E suite, two targets.** A web app has one E2E suite, in a browser, the same law as the API's: one file per page route at the mirrored path (`TST-9`), `e2e/<route path>.e2e.test.ts` (the suffix of every E2E file in the repository), in the app's `e2e/` beside `src/`, never inside it, the app's own site signed into through the sign-in app as a person is, every selector a role and a name read from the messages. Only the most critical cases — the sign-in, the operation that makes money, the screen nobody works without — are tagged, since they are what a person waits for in every pull request; most pages have none. Such a case carries the Playwright tag `@smoke` (`test('…', { tag: '@smoke' }, …)`), the web's `smoke(…)`. The same files run on both targets:

| Script | Project | Target | Cases | When |
|---|---|---|---|---|
| `test:e2e:smoke` | `local-smoke` | the API's own local target (`pnpm e2e:serve`, the disposable database migrated and seeded, as its `test:e2e`) and the built sites behind `vite preview` | the `@smoke` cases | every pull request, every push to the base branch (`E2E Tests · <app>`) |
| `test:e2e` | `local` | the same local target | every case | every night (`E2E Tests · <app>` of the Nightly) |
| `test:smoke` | `stage-smoke` | the stage just deployed (`API_URL`, `TEST_API_KEY`, `STAGE`, each site's address) | the `@smoke` cases | after every deploy, `prd` included (`E2E Smoke · <app>`) |
| `test:e2e:full` | `stage-full` | the stage `dev` | every case | every night (`E2E Full · <app>`) |

A case writes in `prd` as anywhere: what a run writes is `is_test` and does not exist outside it. Only a case whose effect no mark holds — a card charged — is `runIf(outsideProduction())(…)`. Every audience runs the same way on every target, the backoffice included: its platform operator is one more person the test API hands the run (`POST /test/runs/{id}/operators`, on the address of the run, removed in the cleanup), on the local target and on `dev`, `stage` and `prd` alike — no file is kept for the local target only. The browser marks its traffic as the run's: Playwright sends `x-test-run-id` and `x-api-key` (`extraHTTPHeaders`) to the API's origin only, never to a site or a third party, so every row the case creates is born `is_test`. On the local target the e-mails are the real templates on the real path: the API publishes, the e-mail worker on the local emulator (Floci, `pnpm infra:local`) renders and sends them through Floci's SES, and the test inbox answers a message once Floci holds it, so a code or a link is read from the message a person would get. The same id as the backend's. **[TST-17]**

**TST-24 — a case is proved once, at the cheapest level that can be wrong.** The browser is the most expensive test there is, so it keeps only what a component test cannot see: that the screen talks to the real API and the person gets to the end. A page's E2E is its main path — arrive, do the thing the page exists for, see it done after a reload — and, when the page moves money or is where a person is refused entry, that refusal: one to three cases. The states (empty, error, denied), a field's validation, a filter in the address, a disabled control and its reason belong to the component's test (`TST-3`). A path that crosses pages is a journey, and a page a journey already walks through needs no case that repeats it. The test of a state moves to the component before its E2E leaves, never after. The same id as the backend's: one law across the stack. **[TST-24]**

**TST-18 — every business file has its test, and each clears 85 % on its own.** A file with behaviour — a component, a hook, a helper of `apps/<spa>/src/features/**`, a piece or helper of `packages/web-ui/src`, a `support/` function — has its own `*.test.ts(x)` beside it, and its lines are ≥ 85 % covered **by that file's unit tests**, never by an average across the app. The E2E never counts toward it: it runs the code without asserting on each line. Out of the scope, because something else proves them: routes (`TST-9`), the generated code (`~sdk/`, `routeTree.gen.ts`), pure types (`*.types.ts`), `main.tsx`, `router.tsx`, configs and an empty `ui/` or `hooks/`. **[TST-18]**

> Tests of a **UI primitive** (prop contract, controlled/uncontrolled pair, modes, value delivered in `onChange`) belong to the **frontend-primitives-pattern** skill — this section covers the app: support, hooks and business components. The full API pyramid (integration/e2e) belongs to the backend (see the backend-pattern skill).

### Invariants (the law the gates enforce)


| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| TST-1 | Two distinct levels: unit (pure logic, no render) and component (render + interaction, data mocked at the boundary) | Same: unit (Swift Testing · JUnit) and component (the native harness, a UI test) | constitutional | `gate:test-levels` | Scenarios 1–2 |
| TST-2 | Every data-bearing component (`features/`, `ui/`, `layouts/`, `packages/web-ui`) has a render smoke (mounts without crashing + finds an element by semantics); a page is proved by its E2E (`TST-9`), not by a render test | Same | constitutional | `gate:render-smoke` | Scenario 2 / ❌ |
| TST-3 | An async component tests the five states (loading/empty/error/partial/success) with intentional DOM per branch, plus not-found for a read by id, offline for a screen that writes, and the largest text size | Same | constitutional | `test:five-outcomes` | Scenario 2 / ❌ |
| TST-4 | A permission gate asserts present + inert (`aria-disabled`, still focusable) + a reachable reason (its accessible description); absence in the DOM is the violation, except for what the record's state rules out | Same: the control exists, is announced unavailable, and its accessibility label · content description carries the reason — never only a hint (`UST-8`) | constitutional | `test:denial-visible` | Scenario 3 / ❌ |
| TST-5 | Query by role/accessible name + user-event; never class/internal structure/internal state | Same: by accessibility label and role · semantics, never by internal state | constitutional | `grit:no-implementation-query` | Scenarios 2–4 / ❌ |
| TST-6 | `axe` runs clean in component tests | Same: the accessibility audit (`ACC-7`) | constitutional | `test:axe-clean` | Scenario 4 |
| TST-7 | Answer at the SDK operation boundary; never intercept HTTP in a component test | Mock at the native-molda transport (`StubTransport` of the native harness); a component of `mobile-ui` takes fields and needs no mock | constitutional | `gate:mock-boundary` | Scenario 2 / ❌ |
| TST-8 | One harness for every package: `@turystack/react-testing` (`renderWithProviders`, `apiFailure`…), configured once in each package's root `vitest.setup.ts`; no file imports `render`/`renderHook` from Testing Library — nor the module as a namespace, nor from a subpath such as `/pure` —, no spec re-declares a wrapper; the project's session and fixtures sit in `vitest.setup.ts` and `src/support/test/` | One native harness: `native-testing` `ios/NativeTesting` · `android/nativetesting` (native-ui theme and locale, `StubTransport`, `apiFailure`) | constitutional | `gate:harness-from-react-testing` · `gate:shared-harness` | Scenario 3 / ❌ |
| TST-9 | `src/routes/` carries no `.test`; every page route has one E2E at the mirrored path (`routes/_app/settings/members.tsx` → `e2e/settings/members.e2e.test.ts`); `__root`, `_app`, `_auth` and `callback` have none of their own; a flow across pages is in `e2e/journeys/`, the layout's own in `e2e/shell/` | Same when the native E2E exists: a screen is proved by its UI test, never by a unit test of the screen | constitutional | `gate:route-no-unit-test` · `gate:route-e2e` | Scenario 5 / ❌ |
| TST-15 | A test is named for a behaviour of the product, in English (`turystack-architecture-pattern` › `ARC-TST-10`), and asserts what the user sees; never `should …` / `calls …`, never a bare mock-was-called, a large snapshot, a getter, a type or a constant | Same: the name a person confirms on the screen; assert on what the accessibility tree exposes | constitutional | `gate:test-name-behaviour` · `manual` | ✓/❌ |
| TST-16 | An asynchronous flow is waited on by its effect — `findBy`/`waitFor`, the web-first assertion, a bounded read with backoff — never a fixed wait, in any test or test helper; fake timers only where a unit or component test drives a timer, never in E2E; only the most critical flows are tagged `@smoke` | Same: `XCUIElement.waitForExistence(timeout:)` · `waitUntil` of Compose, never `sleep`/`Thread.sleep` | constitutional | `gate:e2e-no-sleep` | ✓/❌ |
| TST-17 | One E2E suite, two targets: `e2e/<route path>.e2e.test.ts` outside `src/`, only the most critical cases tagged `@smoke` (`{ tag: '@smoke' }`); `test:e2e:smoke` runs those on the local target (project `local-smoke`) in every pull request, `test:e2e` every case there (`local`) at the Nightly, `test:smoke` the `@smoke` cases on a stage after each deploy (`stage-smoke`), `test:e2e:full` every case at the Nightly (`stage-full`); the backoffice operator comes from the test API on every target; `x-test-run-id` + `x-api-key` go to the API origin only; the local e-mails are the real templates, sent through the local emulator's SES and read once it holds them | Same law when the native E2E exists (XCUITest · Compose UI tests against the local target in the pull request, the stage after each deploy); until then the API's suite covers the contract the app uses (roadmap 29 §3) | constitutional | `gate:e2e-outside-src` · `manual` | Scenario 5 / ❌ |
| TST-24 | A case is proved once, at the cheapest level that can be wrong: a state, a validation, a filter, a denial in the component's test; in the browser, a page's main path on the real API and the journeys, one to three cases per page | Same | constitutional | `manual` | Scenario 5 / ❌ |
| TST-18 | Every business file (`apps/<spa>/src/features/**`, `packages/web-ui/src`, `support/`) has its own test and ≥ 85 % of its lines from unit tests alone; routes, `~sdk/`, `routeTree.gen.ts`, `*.types.ts`, `main.tsx`, `router.tsx` and configs stay out; the E2E never counts | Same: every `Features/` · `features` file and every `packages/mobile-ui` piece, from its unit and UI tests | constitutional | `gate:business-file-tested` | ✓/❌ |
| TST-L1 | Vitest + Testing Library + user-event; `.test.ts`/`.test.tsx` colocated with the file it tests (never under `routes/`); `vitest.setup.ts` at the app root | Swift Testing · JUnit and Compose UI test; tests in the package's `Tests/` · `src/test/` | stack lint | `gate:test-file-placement` | Scenarios 1–4 / ❌ |
| TST-L2 | The SDK operation answered with `answerWith(operation, answer)` of `@acme/web-ui/testing` | web only | stack lint | `manual` | Scenarios 2–3 |

---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated. **Never copy a comment into the code**: feature, route and screen code carries none, and doc comments live only on reusable code (`STR-12`).

**Mechanisms per rule:**

- **TST-1** — Vitest with the `jsdom` environment; unit in `.test.ts` next to the
  file (`src/features/users/support/normalize-user-search/normalize-user-search.test.ts`);
  hooks with Testing Library's `renderHook`; components in `.test.tsx` inside the
  component's folder.
- **TST-2 / TST-3** — fixtures **typed by the `~sdk` types** (`makeUser(overrides)`) — never a hand-written shape (see `02-sdk.md`). The five states come out of what `answerWith(listUsers, …)` answers: a promise that never settles · `data: []` with `meta` · a rejection with `apiFailure(...)` from `@turystack/react-testing` · partial data (missing optional) · full data. The mock stays at the **SDK operation**, not at the hook nor at `useDataOutcome`: the query, its key, its retry and the derivation are part of what the component promises, and mocking them would test the fixture instead of the screen. The asserted error is the dictionary's text for the fixture's `code`, not its `message` — the harness mounts the base locale, so the assertion proves the translation ran (see `11-error-handling.md`, `ERR-9`). Since `UST-10` moved the branch order into the derivation, what these five fixtures now prove is what each outcome *renders* — the order itself is proved once, in the hook's own tests. Not found is a rejection with an `apiFailure(...)` whose code is the resource's `<module>.not_found`; offline is the same mount with `onlineManager.setOnline(false)` and a write control asserted inert with its reason; the largest text size is a native UI test at `.accessibility5` · font scale 2.0; on the web, where jsdom lays nothing out, it is the `manual` review of the screen at 200 % text zoom.
- **TST-4** — the harness's `renderWithProviders(ui, { permissions })` mounts `ProtectedProvider` with the permissions given; assert with `screen.getByRole(...)` → `toHaveAttribute('aria-disabled', 'true')` and focus reaching it (`userEvent.tab()` → `toHaveFocus()`) **plus** the reason (`toHaveAccessibleDescription(reason)`). Never `toBeDisabled()`: react-ui's `disabledReason` sets `aria-disabled`, not `disabled`, so that matcher fails on a correct control (`button.test.tsx`). A denied surface: `getByText` on the reason card and `queryByRole('button', { name: 'Try again' })` → `not.toBeInTheDocument()`.
- **TST-5** — `screen.getByRole('button', { name: 'Save' })` + `await userEvent.click(...)`; `data-testid` only where there is no natural semantics (e.g. `Skeleton`).
- **TST-6** — `axe` from `vitest-axe`: `expect(await axe(container)).toHaveNoViolations()` on the success state (the densest one).
- **TST-7** — `answerWith(listUsers, answer)` in the spec, with the operation imported from `@/~sdk/user/list-users`; no MSW/HTTP interception in a component test. The answer receives the params the screen sent, so a `vi.fn()` asserts them.
- **TST-8** — the harness is `@turystack/react-testing`: `renderWithProviders(ui, { permissions, locale, router })` mounts the locale and messages, `@turystack/react-ui`'s provider, a fresh query client, a memory router when asked, the package's `wrapper`, the permissions and `DataOutcomeContext` with `useDataOutcomeConfig({ denialCodes })` — the denial list of `11-error-handling.md`. The package's root `vitest.setup.ts` calls `configureTestHarness({ catalog, messages, denialCodes, wrapper })` once — a product app's `wrapper` holds its test session; the fixtures stay in `src/support/test/fixtures/` (never `src/test/`, `STR-7`). A spec that rejects a call rejects it with `apiFailure(status, code, message)` — the API's status and body, which `answerWith` turns into the refusal the SDK's client raises as an `ApiError` — or `networkFailure()` for a request with no answer, both from `@turystack/react-testing`; never an error shaped by hand, so the screen reads the code through `apiExceptionOf` the way it does in the app.
- **TST-L1** — `vitest.config.ts` is `web()` from `@turystack/frontend-config/vitest`, with the suffixes in `include`; colocated file: `user-list/user-list.test.tsx` next to `user-list.tsx`. The preset unmounts every render after each test (Testing Library's `cleanup`, wired as a setup file — `globals` stays off), so no test sees another's DOM and no spec calls `cleanup` itself; an app's own `setupFiles` run after it, from `vitest.setup.ts` at the app's root (`STR-7`).
- **TST-9** — the gates map each file of `src/routes/` to its E2E: drop the pathless layout segments (`_app/`, `_auth/`), keep the rest, `.tsx` → `.e2e.test.ts` under the app's `e2e/`. `routes/_app/settings/members.tsx` → `e2e/settings/members.e2e.test.ts`; `routes/_app/users/$userId.tsx` → `e2e/users/$userId.e2e.test.ts`. A flow that crosses pages (a sale, then its pickup) lives in `e2e/journeys/`; what the layout puts over every page (the settings window, the menu, the language, the session) in `e2e/shell/`.
- **TST-18** — `web()` of `@turystack/frontend-config/vitest` reads the scope from the same list the runner's `business-file-tested` reads, into `coverage.include`/`exclude`, with a per-file threshold of 85; nobody keeps a second list in the app.
- **TST-17** — `playwright.config.ts` is `playwrightE2eConfig({ app, environmentFiles, locale, localTarget: { api: { folder: '../api', script: 'e2e:serve' }, sites }, root })` of `@turystack/react-testing/e2e/config`: projects `local`, `local-smoke` and `stage-smoke` (both `grep: /(?:^|\s)@smoke(?=\s|$)/` — the tag itself, never `@smoke-later`) and `stage-full`, one target per run. On `local` it picks free ports, starts the API's local target and `vite preview` of each site through Playwright's `webServer`, and points the run at them; on a stage it reaches what is deployed. The config sets `extraHTTPHeaders` with the run's `x-test-run-id` and the stage's `TEST_API_KEY` as `x-api-key`, scoped to the API's origin. `test(name, { tag: '@smoke' }, body)` for one of the most critical cases — the tag on the case itself, so its report and its file's tenant stay the file's — `runIf(outsideProduction())`, `test` with `tenant`, `run` and `stage`, the platform operator (handed by the test API's `POST /test/runs/{id}/operators`, on every target) and the run's mailbox — `run.lastMessage(to, template)` (`GET /test/runs/{id}/messages`), where a browser case reads the code or the link the person would have received, never from the page — come from `@turystack/react-testing/e2e`; an address the case makes up stays the run's by keeping its prefix (`tenant.email.replace('@', '-new@')`); the sign-in (`signIn`, `signInHeading`) from `@acme/oauth-clients/e2e`, the words of the sign-in screen's owner (`STR-11`).
- **TST-L2** — `answerWith` plus `answeringFetch`, which `vitest.setup.ts` gives `configureClient` as its `fetch`: the hook, the query options and the client run for real, and only the answer is the spec's. No query result is stubbed by hand.

### ✅ How to do it

**Scenario 1 — unit: pure support logic, no render:** `[TST-1, TST-L1]`
```tsx
// src/features/users/support/normalize-user-search/normalize-user-search.test.ts
import { describe, expect, it } from 'vitest'

import { normalizeUserSearch } from './normalize-user-search'

describe('normalizeUserSearch', () => {
  it.each([
    { expected: 'Ana', input: '  Ana  ' },
    { expected: undefined, input: '   ' },
  ])('normalizes "$input"', ({ expected, input }) => {
    expect(normalizeUserSearch(input)).toBe(expected)
  })
})
```

**Scenario 2 — async component: mock at the hook boundary + five states + real interaction:** `[TST-1, TST-2, TST-3, TST-5, TST-7, TST-8, TST-L1, TST-L2]`
```tsx
// src/features/users/components/user-list/user-list.test.tsx — colocated with the component
import { screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { describe, expect, it, vi } from 'vitest'

// the one harness — never render from Testing Library
import { apiFailure, renderWithProviders } from '@turystack/react-testing'

import { answerWith } from '@acme/web-ui/testing'

import { type ListUsersData, listUsers } from '@/~sdk/user/list-users'
import type { User } from '@/~sdk/types/user'

import { UserList } from './user-list'

// fixture typed by the ~sdk type — never a hand-written shape (see 02-sdk.md)
const makeUser = (overrides?: Partial<User>): User => ({
  email: 'ana@company.com',
  first_name: 'Ana',
  last_name: 'Souza',
  phone: '+55 11 99999-0000',
  status: 'active',
  user_id: 'usr_00VTzkOEyE9SeFK6Zu8GaYEK',
  ...overrides,
})

const makeUsersPage = (users: User[]): ListUsersData => ({
  data: users,
  meta: {
    limit: 10,
    mode: 'page',
    page: 1,
    total_items: users.length,
    total_pages: 1,
  },
})

describe('UserList', () => {
  it('shows the skeleton while the users load', () => {
    // answered at the operation: the hook and the client run for real
    answerWith(listUsers, () => new Promise(() => {}))

    renderWithProviders(<UserList search={{ limit: 10, page: 1 }} />)

    // testid only because Skeleton has no natural role
    expect(screen.getByTestId('user-list-skeleton')).toBeInTheDocument()
  })

  it('says there are no users, never a blank screen', async () => {
    answerWith(listUsers, () => makeUsersPage([]))

    renderWithProviders(<UserList search={{ limit: 10, page: 1 }} />)

    expect(await screen.findByText('No users found')).toBeInTheDocument()
  })

  it('shows the text for the error code, not the raw message', async () => {
    answerWith(listUsers, () => {
      throw apiFailure(422, 'user.list_failed', 'Failed to list users')
    })

    renderWithProviders(<UserList search={{ limit: 10, page: 1 }} />)

    expect(await screen.findByRole('alert')).toHaveTextContent(
      'Could not load users.',
    )
  })

  it('shows a dash for a user with no phone', async () => {
    answerWith(listUsers, () => makeUsersPage([makeUser({ phone: undefined })]))

    renderWithProviders(<UserList search={{ limit: 10, page: 1 }} />)

    expect(await screen.findByRole('cell', { name: '—' })).toBeInTheDocument()
  })

  it('opens the user the person picks', async () => {
    const user = makeUser()
    const onUserSelect = vi.fn()
    answerWith(listUsers, () => makeUsersPage([user]))

    renderWithProviders(
      <UserList onUserSelect={onUserSelect} search={{ limit: 10, page: 1 }} />,
    )
    await userEvent.click(await screen.findByRole('button', { name: 'Ana Souza' }))

    expect(onUserSelect).toHaveBeenCalledWith(user)
  })
})
```

**Scenario 3 — permission: present, inert and explained, via the shared harness:** `[TST-4, TST-5, TST-8]`
```tsx
// src/features/users/components/user-actions/user-actions.test.tsx
import { screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { expect, it } from 'vitest'

// the one harness, configured in vitest.setup.ts — never re-declare a wrapper per spec
import { renderWithProviders } from '@turystack/react-testing'

import { makeUser } from '@/support/test/fixtures/user'

import { UserActions } from './user-actions'

it('blocks Delete without permission and says why', async () => {
  renderWithProviders(<UserActions user={makeUser()} />, {
    permissions: ['users.read'],
  })

  const deleteButton = screen.getByRole('button', { name: 'Delete' })

  // present and inert — never absent; aria-disabled, never the disabled attribute
  expect(deleteButton).toHaveAttribute('aria-disabled', 'true')
  await userEvent.tab()
  expect(deleteButton).toHaveFocus() // still in the tab order
  expect(deleteButton).toHaveAccessibleDescription(/Delete users permission/) // the reason is reachable
})

it('enables Delete with permission', () => {
  renderWithProviders(<UserActions user={makeUser()} />, {
    permissions: ['users.read', 'users.delete'],
  })

  expect(screen.getByRole('button', { name: 'Delete' })).not.toHaveAttribute('aria-disabled')
})
```
```tsx
// src/features/reports/components/report-list/report-list.test.tsx
import { screen } from '@testing-library/react'
import { expect, it, vi } from 'vitest'

import { apiFailure, renderWithProviders } from '@turystack/react-testing'

import { answerWith } from '@acme/web-ui/testing'

import { listReports } from '@/~sdk/report/list-reports'

// the app's fixtures live in src/support/test/ — never re-declared per spec
import { reportColumns } from '@/support/test/fixtures/report'

import { ReportList } from './report-list'

it('renders the reason card, with no retry, on a denied read', async () => {
  // the ACL guard's 403 — denied because the app's one list says so (11-error-handling.md)
  answerWith(listReports, () => {
    throw apiFailure(403, 'access.forbidden', 'Forbidden')
  })

  renderWithProviders(
    <ReportList
      columns={reportColumns}
      onRequestAccess={vi.fn()}
      params={{ limit: 10, page: 1 }}
    />,
    { permissions: [] },
  )

  expect(await screen.findByText(/do not have access/i)).toBeInTheDocument()
  expect(
    screen.queryByRole('button', { name: 'Try again' }), // retry would fail forever
  ).not.toBeInTheDocument()
})
```

**Scenario 4 — clean axe on the rendered state:** `[TST-5, TST-6]`
```tsx
it('has no accessibility violations', async () => {
  answerWith(listUsers, () => makeUsersPage([makeUser()]))

  const { container } = renderWithProviders(<UserList search={{ limit: 10, page: 1 }} />)
  await screen.findByRole('button', { name: 'Ana Souza' })

  expect(await axe(container)).toHaveNoViolations()
})
```

**Scenario 5 — a page route, proved by its E2E at the mirrored path:** `[TST-9, TST-16, TST-17]`
```ts
// apps/console/e2e/settings/members.e2e.test.ts — proves src/routes/_app/settings/members.tsx
import { expect, siteOrigin, test } from '@turystack/react-testing/e2e'

import messages from '@/i18n/en/index'

import { signIn } from '@acme/oauth-clients/e2e'

const { iam } = messages

test('the owner opens Members and finds themself in the list', { tag: '@smoke' }, async ({ page, stage, tenant }) => {
  await page.goto(`${siteOrigin(stage, 'console')}/settings/members`)
  await signIn(page, tenant)

  await expect(page.getByRole('heading', { name: iam.members.title })).toBeVisible()
  await expect(page.getByRole('row', { name: new RegExp(tenant.email) })).toBeVisible()
})
```

No `routes/_app/settings/-members.test.tsx` exists beside it: the pieces the
page composes (`MemberList`, `MemberInviteForm`) carry their own unit tests,
and the route is only what this file proves on the real API.

### Mobile (Swift · Kotlin)

The native harness is `@turystack/native-testing`: `ios/NativeTesting` (SwiftPM) and
`android/nativetesting` (Gradle), each depended on by path (`TST-8`).

- **Mount** — `mountWithProviders(view, locale:, permissions:)` (iOS) ·
  `compose.setContentWithProviders(locale = …) { … }` (Android) mount the screen
  under native-ui's `TuryProvider`, theme and locale, as the app's root does.
- **Transport** — `StubTransport` is native-molda's `HTTPTransport` · `HttpTransport`:
  it answers by method and path and records what was sent (`TST-7`).
- **Refusal** — `apiFailure(status:code:message:)` is the `MoldaError.api` ·
  `ApiException` the generated client throws, read from the real error body;
  `networkFailure()` is a request with no answer.
- A component of `packages/mobile-ui` takes fields and events, so its test mounts it
  with values and asserts what the event received: no transport at all.
- **Scenarios** (`STR-15`) — the E2E of every native app is in
  `packages/mobile-ui/e2e/<app>/`, one folder per feature, what they share in
  `common/`; a list of what is still not covered stays out of git
  (`turystack-harness` › `HRN-60`).
- **Permission** (`TST-4`) — the inert control is found by its name, asserted
  unavailable, and its accessibility label · content description asserted to
  carry the reason (`XCUIElement.label` in a UI test ·
  `assert(hasContentDescription(reason, substring = true))`) — never only a
  hint (`UST-8`).
- **Accessibility** (`TST-6`) — the UI test runs the platform audit (`ACC-7`):
  `try app.performAccessibilityAudit()` · the Compose accessibility checks, and
  the screen is also exercised at XXL and the largest accessibility size
  (`ACC-9`).

### ❌ Never do

```tsx
// ❌ [TST-5] asserting implementation — class/internal structure break on a visual refactor
expect(button.className).toContain('bg-primary')
expect(container.querySelector('div > span > svg')).toBeTruthy()

// ❌ [TST-5] synthetic dispatch instead of a real user event
fireEvent.click(screen.getByRole('button'))

// ❌ [TST-15] named for the code, asserting the call
it('should call useRenameRole', () => { expect(mutate).toHaveBeenCalled() })

// ❌ [TST-16] a time instead of the effect
await page.waitForTimeout(2000)

// ❌ [TST-7] intercepting HTTP in a component test (the mock goes at the hook boundary)
server.use(http.get('/api/users', () => HttpResponse.json({ data: [] })))

// ❌ [TST-4] permission tested as absence — the law is present + inert + reason
// (see 12-security-permissions.md)
expect(screen.queryByRole('button', { name: 'Delete' })).not.toBeInTheDocument()

// ❌ [TST-4] inert asserted with no reason — passes on a control nobody can understand
expect(screen.getByRole('button', { name: 'Delete' })).toHaveAttribute('aria-disabled', 'true')

// ❌ [TST-4, UST-8] toBeDisabled() — asserts the disabled attribute, which an inert
// control with a reason must not carry (it would take no focus and hide the reason)
expect(screen.getByRole('button', { name: 'Delete' })).toBeDisabled()

// ❌ [TST-3] async component on the happy path only — loading/empty/error/partial missing
it('renders users', () => {})

// ❌ [TST-2] data-bearing component with no mount test at all
// user-list/ with no user-list.test.tsx

// ❌ [TST-8] provider wrapper duplicated in the spec, or render imported from Testing Library (it comes from @turystack/react-testing)
const wrapper = ({ children }: PropsWithChildren) => (
  <Provider>{children}</Provider>
)

// ❌ [TST-8] a refusal shaped by hand — no status, no metadata, not what the client raises;
// reject with apiFailure(409, 'user.email_already_taken', 'Taken') from @turystack/react-testing
create.mockRejectedValue({ code: 'user.email_already_taken', status_code: 409 })

// ❌ [TST-24] a state, a validation or a filter in the browser — the component's test proves it (TST-3)
test('shows the empty state when there are no members', async ({ page }) => {})
test('refuses an invalid e-mail', async ({ page }) => {})

// ❌ [TST-17] the smoke chosen by file name, a suite only a stage can run, or an operator case kept off the stages
// e2e/console.smoke.e2e.ts · test.skip(stage.stage !== 'local', …) · localTargetOnly: ['e2e/organizations.e2e.test.ts']

// ❌ [TST-17] the run's headers on every request — they reach the sites and third parties
// use: { extraHTTPHeaders: { 'x-test-run-id': run.id } } with no origin scope

// ❌ [TST-17, TST-9] the suite inside src/, or a flow file outside `e2e/journeys/` and `e2e/shell/`
// src/e2e/members.e2e.test.ts · e2e/password.e2e.test.ts for routes/_app/settings/security.tsx

// ❌ [TST-L1] wrong suffix / test far from the file it tests
// src/__tests__/user-list.spec.tsx

// ❌ [TST-9] a unit test under routes/ — the page is proved by e2e/profile.e2e.test.ts
// src/routes/_app/profile.test.tsx · src/routes/_app/-profile.test.tsx

// ❌ [TST-9] a page route with no E2E at its mirrored path
// routes/_app/settings/members.tsx with no e2e/settings/members.e2e.test.ts

// ❌ [TST-18] a business file with no test, or one held up by the app's average or by the E2E
// features/users/support/user-initials/user-initials.ts with no user-initials.test.ts
```

> Nothing here is deferred: a business file lands with its test (`TST-18`) and a page route with its E2E (`TST-9`), in the same change. `pnpm typecheck` + `pnpm check` are where the ladder starts, not where it may stop.
