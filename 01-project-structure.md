# Project Structure & Ownership

**Concept.** The tree reflects real owners. A folder is born when it holds code;
there is no generic zone to receive what has not been modeled yet.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as tree and the imports in
> TypeScript · React · TanStack · @turystack. The split, `XXX-n` versus
> `XXX-Ln`, and why an `ARC-…` law is cited and never restated: `turystack-
> frontend-pattern` › *How a section is written*.

---

**Rules defined here:** `STR-1` · `STR-2` · `STR-3` · `STR-4` · `STR-5` ·
`STR-6` · `STR-7` · `STR-8` · `STR-9` · `STR-10` · `STR-11` · `STR-12` · `STR-13` · `STR-14` · `STR-15` · `STR-L1` — the law is the *Invariants*
table below; every ❌ item cites the id it violates.

## 🌐 Generic pattern (portable — stack-independent)

**STR-1 — three infrastructure owners are mandatory in every app.**

Every frontend has exactly one place for the product shell, one for transport
and cache configuration, and one for the generated contract. They exist from day
one because every app eventually needs them, and a second one born later is a
fork of behavior the whole app depends on. **[STR-1]**

**STR-2 — an import names the file, and the folder says what a feature offers.**

Same folder → relative import. Anywhere else → the alias, down to the file that
defines the name. Another feature is reached by its components and its hooks
alone: `components/<name>/<name>`, `hooks/<name>/<name>` and the `.types` beside
them — never its `support/`, never a second file inside a component's folder. A
helper two features need has no feature for an owner and goes to the app's
`support/`. Routes and layouts compose the features, so they also read a list's
shape or a search type from a feature's `support/`. **[STR-2]**

**STR-3 — an app has no index file; a package has an entry.**

An index makes one name cost a module's worth of files: the dev server serves
every file it re-exports, and the bundler has to prove the rest is unused. On a
screen of a real console the indexes and what they dragged in were more than half
of the files it loaded. An app publishes to nobody, so it keeps none and
re-exports nothing: whoever needs a name imports it from where it is defined. A
package (`packages/*`, a library) does have consumers, so it keeps its entry,
which only re-exports. **[STR-3]**

**STR-4 — a scaffolded folder is a reservation, not a feature.**

A canonical root folder may exist empty and tracked before it has code, because
its position is part of the app's shape. What it must never contain is an
invented feature, layout, permission or telemetry provider written only to make
the folder look inhabited. Real code arrives → the placeholder goes. **[STR-4]**

**STR-5 — a condition never waits for a call.**

No awaited call sits inside a condition — `if`, `while`, a ternary's test. Its result gets a name first, and the condition reads the name (Fowler's
*Extract Variable*): a request hidden in the test is a step nobody sees. A
question its function already names (`user.isActive()`, `can('member:invite')`)
reads in place, in JSX too. **[STR-5]**

**STR-6 — a name is never abbreviated.**

Component, variable, parameter, function, file, folder and type carry the whole
word the context means: `error`, not `e`/`err`; `options`, not `opts`;
`index`, not `i`; `event`, not `evt`/`e`. An abbreviation saves the writer one
second and costs every reader the guess. The idioms of a library we do not
control stay: `t` from i18n, `_` for an unused parameter, `z` from Zod.
**[STR-6]**

**STR-7 — configuration sits at the package root.**

A config file — `*.config.*`, `*.setup.*`, `*.global.*` — lives at the root of
its package, beside the `package.json` that runs it. Hidden in `src/` it is
found only by whoever already knows where it is. There is no `src/test/`: the
test harness is `@turystack/react-testing` (`TST-8`), and what the app
keeps of its own — its fixtures — lives in `src/support/test/`. **[STR-7]**

**STR-8 — a file two apps share has one owner.**

A file identical in two apps is one decision kept twice, and the second copy is
the one nobody updates. It moves to its owner: a Turystack library when it
holds nothing of the project, a package of the project when it does. A file
that reads the app's own generated SDK (`@/~sdk/…` — its hooks, its clients,
the types it registers) is the app's by nature: a package fetches nothing
(`STR-10`) and cannot import an app's `~sdk`, so the binding of two apps to
their own documents may read the same once the operations share their names
(`CTL-15`). **[STR-8]**

**STR-9 — a component's contract always has its own file.**

The props of every component — features, `ui/`, layouts, providers,
`packages/web-ui` — live in `{component}.types.ts`, including a one-line alias. "Only
when non-trivial" is a judgement each author makes differently; "always" is the
one rule that needs no judgement and that a gate can read. **[STR-9]**

**STR-10 — what several apps render the same way is `packages/web-ui`, and it fetches nothing; the theme is `packages/theme`.**

A piece of the user's account that console and backoffice render
alike — `UserNameSetting`, `UserSessionList`, `ApplicationLocaleSwitcher`,
`useUserProfileLocale` — lives once in `packages/web-ui` (`@acme/web-ui`), named
with its whole context (`COM-11`, `STR-6`): `UserSessionList`, never
`SessionList`. It knows no audience and fetches nothing: data comes in by props,
events go out, and a write event returns a `Promise` the piece reads pending and
error from. Each app fetches with its own SDK and registers its types once
(`Register`). The account in the shell is such a piece too — `UserAccount`
(the menu and the settings), `UserAccountWithLanguage` where there is more
than one language — and the app wires its hooks into it in its own layout,
so no account file repeats between apps (`STR-8`). The one exception is `@acme/web-ui/client`: `loadSiteConfig`
and `siteConfig`, the stage's `/config.json`. What a spec shares is in
`@acme/web-ui/testing` (`answerWith`). The theme is a package of its own, `packages/theme`,
holding the project's named themes
(`turystack-frontend-primitives-pattern` › `STY-8`), and each app's `styles.css` imports
the one it wears (`@acme/theme/web`) — never a `theme.css` inside
`packages/web-ui` or an app. Who the product is — its name, its mark, its
logos and its colours — is `packages/brand` (`turystack-architecture-pattern`
› `ARC-TOP-11`): every web app serves its `public/` as its public root
(`publicDir` in `vite.config.ts`) and links `/mark.svg` from `index.html` as
its favicon; a screen reads `brand.name` and `brand.assets.mark` from
`@acme/brand` — the shell's rail and the sign-in header draw that mark with
react-ui's `Image`, never initials — and the theme's build takes the brand's
primary colour into `--primary`. One file each, never a copy per app, never
the name spelled in a component or a locale file: a sentence that names the
product says `{brand}` (`t('title', { brand: brand.name })`), and the tab's
`<title>` is `<brand> · <app>`, written into `index.html` by the app's Vite
plugin from `@acme/brand/brand.json`. On mobile the same piece is a component of
`packages/mobile-ui` (`Components/` · `components/`, over native-ui). There the
rule holds for the component, not for the package, which also carries the
generated clients and the session (`STR-15`): the component takes plain fields, not the SDK object (`UserNameSetting(name:email:onSubmit:)`
on both platforms), returns `async` events, and imports neither the native-molda
client nor its server state. **[STR-10]**

**STR-11 — an app imports no other app.**

An app is a delivery: its own build, its own site, its own deploy. A module
one app reads from another — its message catalogue, a helper of its E2E
suite, a component — couples two builds through a path nobody declared, and
the reader's view of the truth is the one that breaks first. What two apps
need has one owner: a package of the project or a Turystack library. The
sign-in screen's words are the case in point: they live in
`packages/oauth-clients` (`@acme/oauth-clients/i18n`), the sign-in app's
catalogue reads them from there, and every app's E2E suite signs a person in
with the same words (`@acme/oauth-clients/e2e`) — never from
`../../auth/src/i18n`. Every door counts, not only an `import`: another
app's package in `package.json` (by name or by a `workspace:`/`file:`/`link:`
path), a `compilerOptions.paths` target or a project reference into it in a
`tsconfig*.json`, a `resolve.alias` into it in `vite.config.ts`. **[STR-11]**

**STR-12 — a doc comment belongs to reusable code; a law id belongs to no code.**

A doc comment is written for the one who will call the piece without reading
it: what it is for, what it expects, when to reach for it. So it lives on
reusable code — `packages/web-ui`, the other `packages/*`, a Turystack library,
a shared `support/` function — and says how to use it. A feature component, a
route and a screen are read by whoever changes them, and carry none: at most a
one-line *why* where the code cannot say it. A law id (`TST-9`,
`ARC-ERR-9`) is never written in code at all — the skill holds the law, the
gate cites it, and an id in a source file is a reference that rots the day the
law is renumbered. **[STR-12]**

**STR-13 — a blank line between sections.**

Two class members, two import groups, the constructor and the first method
are separated by a blank line. Code glued together hides where one decision
ends and the next begins, and a decorator glued to the line above reads as
part of it. **[STR-13]**

**STR-14 — a feature's root holds its folders, nothing else.**
A feature opens on `components/`, `hooks/` and `support/`; in a package, on its
`index.ts` too. A file left beside them — a list shape, a constant, a route's
search type — is a helper nobody gave an owner, and the next one lands beside it.
It goes to the folder of its concern, `support/<concern>/`. **[STR-14]**

**STR-15 — a project has one native package, `packages/mobile-ui`.**
Everything the native apps share is in it, by feature: the screens' pieces, the
generated clients, the session, the map, the payment. No other
`packages/mobile-*` exists, and the repository has no `android/` or `ios/` at its
root: the Gradle root is `packages/mobile-ui/android`. A piece that has to
compile apart is a module of its own inside the package, SwiftPM and Gradle: two
generated clients repeat names, and a payment or map SDK enters only the app that
uses it. The apps' E2E scenarios are in `packages/mobile-ui/e2e`. **[STR-15]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| STR-1 | Shell, transport/cache and generated contract each have exactly one mandatory owner | Same three owners: the root view under `TuryProvider`, the native-molda client with one `QueryClient`, the generated `<Audience>Api` | constitutional | `manual` | Web tree / ❌ |
| STR-2 | Every import names the file that defines the name: same folder → relative, elsewhere → the alias; from another feature only `components/<name>/<name>` and `hooks/<name>/<name>` (and their `.types`), never its `support/` — routes and layouts may read it | Same boundary, by visibility: a feature's helpers are `private`/`internal`; another module sees only what is `public` | constitutional | `gate:direct-imports` | Web tree / ❌ — the gate reads `src/`, `e2e/` and the configs of every web app, `import()` and `vi.mock` included, and refuses a path that lands on a folder; a test may replace a file of another feature |
| STR-3 | An app has no `index.ts` and no `export … from`; a package's entry only re-exports. Named `index` by another law, and no index: a file route (`routes/`) and the message catalogue (`i18n/`, `TXT-1`) | No barrel files: a package's surface is what it marks `public`; a feature's internals stay `internal` | constitutional | `gate:direct-imports` · `gate:barrel-shape` | Ownership / ❌ — `direct-imports` reads the web apps, `barrel-shape` the packages |
| STR-4 | A scaffolded folder may be empty; it may never hold an invented feature | Same | constitutional | `manual` | Initial scaffold / ❌ |
| STR-5 | No awaited call inside a condition (`if`, `while`, ternary test): the result is named first (Extract Variable); a synchronous question (`user.isActive()`) reads in place, and a `for` header and a `switch` discriminant are not conditions of this law | Same in Swift and Kotlin (`if`, `guard`, `when`, ternary, `?:`, `!`) | constitutional | `gate:call-in-condition` | Naming and conditions / ❌ |
| STR-6 | No name is abbreviated: component, variable, parameter, function, file, folder, type; only `t`, `_`, `z` stay | Same in Swift and Kotlin: types, properties, parameters, files | constitutional | `gate:full-names` · `manual` | Naming and conditions / ❌ — the gate reads the forbidden list (`db`, `timeoutMs`, `deps`, `cwd`, `char` among them) as a word of every declaration, class member, type, path, object key and CSS class (`pageBtn`, `pagination-page-btn`), the `I` prefix and `Param`/`Params` in a type's name, and a collaborator (`*Service`, `*Repository`, `*UseCase`, `*Adapter`…) against its type; an abbreviation off the list is review |
| STR-7 | `*.config.*`, `*.setup.*`, `*.global.*` sit at the package root; no `src/test/` — the harness is `@turystack/react-testing`, the app's fixtures `src/support/test/` | Same: `Package.swift` and `build.gradle.kts` at the package root; the harness is `native-testing` `ios/NativeTesting` · `android/nativetesting` | constitutional | `gate:config-at-root` | Source tree / ❌ |
| STR-8 | A file identical in two or more apps moves to its owner: a Turystack library when generic, a project package when not; what each app owns by nature (`main.tsx`, `router.tsx`, `styles.css`, `routes/**`, the `i18n/` catalogue — its barrels and each `<locale>/<namespace>/` folder, and a file that reads the app's own `@/~sdk`) is not judged | Same between native apps: the copy moves to `packages/mobile-ui` or a Turystack library | constitutional | `gate:no-duplicate-across-apps` | Shared between apps / ❌ |
| STR-9 | Every component's props live in `{component}.types.ts`, a one-line alias included; never a `Props` type in the `.tsx` | The contract is the view's initializer (stored properties · composable parameters), in the component's own file | constitutional | `gate:props-in-types-file` | Files and exports / ❌ |
| STR-10 | What several apps render the same way lives once in `packages/web-ui`, named with its whole context; it fetches nothing — props in, events out (a write returns a `Promise`), types registered by each app (`Register`), the one exception `@acme/web-ui/client`; the theme is `packages/theme`, each app's `styles.css` importing one of its named themes (`STY-8`), and every web app's favicon is `packages/brand`'s `public/mark.svg`, that folder served as the app's `publicDir`, the name and the mark read from `@acme/brand` — a translated sentence says `{brand}`, the tab title is written from `brand.json` at build (`ARC-TOP-11`) | Same for a component of `packages/mobile-ui` (`Components/` · `components/`, over native-ui), not for the whole package (`STR-15`): plain fields in (`UserNameSetting(name:email:onSubmit:)`), `async` events out; no native-molda client, `MoldaQuery`, SDK module or HTTP client | constitutional | `gate:theme-package` · `gate:web-ui-no-request` · `gate:mobile-ui-no-request` · `manual` | Shared between apps / ❌ — `theme-package` refuses a `theme.css` outside `packages/theme`; `web-ui-no-request` refuses, outside `src/client/`, an import of `~sdk`, `axios`, `ky`, SWR, Apollo, React Query or a router, an import that lands in `src/client/` itself, a global `fetch(`, `XMLHttpRequest`, `WebSocket`, `EventSource` and `navigator.sendBeacon`; `mobile-ui-no-request` refuses, in every `.swift`/`.kt` under a `Components/` · `components/` folder of `packages/mobile-ui`, `MoldaRuntime`, `MoldaQuery`, a `<Name>Api` module or `…api` package (a platform or library package such as `com.google.android.gms.common.api` aside), Ktor, OkHttp, Retrofit, Alamofire, `URLSession`, an HTTP client or transport, a door package written by its full name and a URL read in one expression (`URL(…).readText()`, `Data(contentsOf:)`); a copy left in two apps is `STR-8`'s finding and a name with no subject `COM-11`'s; which piece is shared is review |
| STR-11 | An app imports no other app — no relative path into another `apps/<name>/`, no other app's package name — in `src/`, `e2e/` and its configs alike, nor reaches one through its `package.json` dependencies, a `tsconfig*.json` `paths` target or reference, or a Vite `resolve.alias`; what two apps need lives in a package of the project or a Turystack library (the sign-in screen's words: `packages/oauth-clients`, `@acme/oauth-clients/i18n` · `/e2e`) | Same between native apps: what two apps need is `packages/mobile-ui` or a Turystack library | constitutional | `gate:no-cross-app-import` | Shared between apps / ❌ |
| STR-12 | Doc comments only on reusable code (`packages/web-ui`, `packages/*`, libraries, shared `support/`), giving usage context; a feature component, route or screen carries none beyond a one-line why; no law id in any source file | Same: `///` · KDoc only in `packages/mobile-ui` and libraries; no law id in Swift or Kotlin | constitutional | `gate:no-law-id-in-code` · `manual` | Comments / ❌ — the gate refuses a law id in a source file; whether a comment is a needed why is review |
| STR-13 | A blank line between class members, between the constructor and the first member, and between import groups | Same in Swift and Kotlin | constitutional | `gate:section-spacing` | Comments / ❌ |
| STR-14 | A feature's root (`features/<feature>/` of an app or of `packages/web-ui`) holds only folders (`components/`, `hooks/`, `support/`), and in `packages/web-ui` its `index.ts`; its list shape (`<list>.query.ts`), constants (`*.constants.ts`) and route-search types (`*.types.ts`) live in `support/<concern>/` | Same: `Features/<Subject>/` · `features/<subject>/` holds only its folders | constitutional | `gate:feature-root-shape` | Source tree / ❌ — the gate refuses any file at a feature root other than `.gitkeep`, and `index.ts` in a package |
| STR-15 | One native package, `packages/mobile-ui`: no other `packages/mobile-*`, no `android/` or `ios/` at the root of the repository | Organized by feature; the Gradle root is `packages/mobile-ui/android`; what has to compile apart (a generated client, a payment or map SDK) is a SwiftPM and Gradle module inside it; the apps' scenarios are in `packages/mobile-ui/e2e` | constitutional | `gate:one-native-package` · `manual` | Mobile source tree / ❌ — the gate reads the folders; what deserves a module is review |
| STR-L1 | `@turystack/frontend-config` is the source of truth for lint, format and TypeScript; a project never redefines those rules locally | web only | stack lint | `gate:config-extends` | Files and exports / ❌ |

Ids are stable across versions. A gap in the numbering is a law that moved to
the constitution or to the section that owns it.

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows is how the Turystack frontend expresses them.

| ID | Law | How this stack expresses it | Mobile (iOS · Android) |
|---|---|---|---|
| `ARC-LAY-5` | A module is reached by its public surface. | a feature's `components/` and `hooks/`, by file (`STR-2`); a package's entry | the package's `public` surface is the only one another module sees |
| `ARC-LAY-6` | Organization by feature; no global folder of technical type. | `features/{capability}/`, never a global `src/components/` | `Features/<Subject>/` · `features.<subject>`, never a global `Views/` |
| `ARC-LAY-7` | A helper lives with its owner. | `features/{feature}/support/`; root `support/` only when ownerless | `Features/<Subject>/Support/` · `features.<subject>.support`; root `Support/` only when ownerless |
| `ARC-TOP-4` | A folder exists when it has real code. | `.gitkeep` marks a reservation, never a fictional implementation | same |
| `ARC-CTR-4` | A generated artifact is immutable. | `~sdk/` and `routeTree.gen.ts` are never edited | the native-molda output is never edited |

---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

### Where an application lives

Every frontend is an app in `apps/`, and every app answers to exactly one API
audience — `apps/console` consumes `/api/v1/console`, and generates its SDK from
that audience's document and no other. The pairing is the rule: an audience
without an application is a surface nobody consumes, and an application without
an audience is one reaching into a contract that was not written for it.

One application is different. `apps/auth` is the sign-in application, it is the
only one with authentication screens, and every other app redirects to it. What
a product app carries instead is one line:

```tsx
<AuthProvider client="console">
```

Every package the repository owns is scoped by the repository's own name, so
`acme` here stands in for whatever the product is called.

`turystack create` generates three web apps — `apps/auth`, `apps/console` and
`apps/backoffice` — and `packages/web-ui` they share; another audience comes
with `turystack add audience <name>`. Their screens reproduce the Turystack
showcase's audiences (`showcase/src/components/audiences/` in the Turystack
repository, published at tury.dev/showcase), which are written by the
`turystack-ux-pattern` laws and its reference screens:

| Showcase reference | Generated in |
|---|---|
| `audiences/auth` — sign-in, sign-up, code step, forgot password, invite accept, workspace picker, the auth shell | `apps/auth` |
| `audiences/b2b` — the shell, settings, profile, system pages, empty states, forms, details | `apps/console` |
| `audiences/backoffice` — the shell, settings, details, tables, system pages | `apps/backoffice` |
| `audiences/account-settings-modal.tsx` — the account and its sessions in a modal, the same in every shell | `packages/web-ui` |

Only the IAM screens the project has: the showcase's demonstration data (a
CRM, deals, payments, a dashboard) is not generated, and the home page is
empty. Every screen is composed of `@turystack/react-ui` alone — no raw HTML
element (`COM-5`). A piece react-ui lacks is solved with what it has, never with
a `<div>` in the screen, and the person is told (`turystack-harness` › `HRN-27`).

`@acme/oauth-clients` owns the redirect, the PKCE exchange and the session
decision. A product app therefore has no `auth/` of its own: no storage access,
no token, no callback handling. That is `ARC-SEC-11` — a credential has a single
owner — applied across the repository rather than inside one app.

### Initial scaffold

A new application materializes `features/`, `hooks/`, `layouts/`, `routes/`,
`support/`, `telemetry/`, `ui/` and `~sdk/`. Every folder holds a `.gitkeep`;
there is no `api/` — the client is `@turystack/react-query-sdk/runtime`'s, configured
once in `main.tsx` with `configureClient` (`02-sdk.md`, `API-9`). The only
product screen implemented is `routes/index.tsx`, with a centered Welcome
Turystack. `__root.tsx`, `main.tsx` and `router.tsx` are runtime infrastructure,
not example screens.

### Source tree

```text
apps/console/
├── vite.config.ts           # every config at the package root (STR-7)
├── vitest.config.ts
├── vitest.setup.ts          # configureTestHarness from @turystack/react-testing, once (TST-8); never src/test/
├── react-query-sdk.config.ts # the audience's document, and what each write makes stale (ARC-CON-9)
├── playwright.config.ts
├── e2e/                     # outside src/: one file per page route, its path mirrored; journeys/ across pages, shell/ for the layout (TST-9)
│   └── orders.e2e.test.ts   # proves routes/_app/orders.tsx
└── src/
    ├── routes/              # TanStack Router files; a page is composed here (RTE-10); no .test here (TST-9)
    │   ├── __root.tsx
    │   ├── _app.tsx         # authenticated boundary, when it exists
    │   └── _app/
    │       └── orders.tsx   # composes OrderTable, OrderSheet…; reads the router
    ├── features/            # reusable business pieces — never a `*-screen`
    │   ├── account/         # the app's SDK hooks feeding the @acme/web-ui account pieces
    │   └── orders/
    │       ├── components/
    │       │   ├── order-table/
    │       │   │   ├── order-table.tsx
    │       │   │   ├── order-table.types.ts   # always, even a one-line alias (STR-9)
    │       │   │   └── order-table.test.tsx   # no index.ts: a consumer names order-table (STR-3)
    │       │   └── order-form/
    │       └── support/     # optional: orders-private helpers, each in its concern's folder; nothing at the root (STR-14)
    │           └── orders/
    │               ├── orders.query.ts       # the list's shape (LST-3)
    │               ├── orders.query.test.ts
    │               └── orders.constants.ts   # the feature's constants, a route's search type beside them
    │                        # no api/: the client is react-query-sdk's, configured by configureClient (API-9)
    │                        # no auth/: @acme/oauth-clients owns the session
    ├── ui/                  # app-local primitives that emerge in the product
    ├── hooks/               # truly cross-cutting hooks, optional
    ├── layouts/             # mandatory: building the product shells
    │   ├── auth-layout/
    │   └── default-layout/
    ├── i18n/                # its index.ts files declare the catalogue (TXT-1): no re-export, read as @/i18n/index
    │   └── <locale>/
    │       ├── app/index.ts       # the app's own copy
    │       └── <domain>/index.ts  # the project's domain copy; the libs' errors come from @turystack/react-i18n
    ├── support/             # pure cross-cutting utilities, optional
    │   ├── web-ui-register/ # the app's SDK types registered into @acme/web-ui, once (STR-10)
    │   └── test/            # the app's fixtures/ — the harness is @turystack/react-testing (TST-8); never src/test/
    ├── telemetry/           # provider integration, only when selected
    ├── ~sdk/                # mandatory: generated from the contract's OpenAPI, committed, read-only
    ├── main.tsx             # configureClient({ baseURL, locale, session }) once
    ├── router.tsx
    └── styles.css           # @import '@acme/theme/web'
```

### Mobile source tree (Swift · Kotlin)

The same owners in each platform's convention; `hooks/` becomes `ScreenModels/`
(`COM-12`), the rest keeps its name.

```text
apps/store/ios/StoreApp/                  # SwiftUI, native-ui, the native-molda client
├── Features/<Subject>/{Components,ScreenModels,Support}/
├── Layouts/  Support/
└── StoreApp.swift                        # TuryProvider, ClientConfiguration, one QueryClient (STR-1)
apps/store/android/app/src/main/kotlin/com/acme/store/
├── features/<subject>/{components,models,support}/
└── layouts/  support/  MainActivity.kt
packages/mobile-ui/                       # the one native package (STR-15)
├── ios/
│   ├── MobileUI/Sources/MobileUI/        # the shared pieces: plain fields in, async events out (STR-10)
│   │   ├── Features/<Subject>/{Components,ScreenModels,Support}/
│   │   └── Layouts/  Support/
│   └── <Piece>/Package.swift             # what compiles apart: StoreApi, StoreMap
├── android/                              # the Gradle root: settings.gradle.kts, gradlew
│   ├── mobileui/src/main/kotlin/com/acme/mobileui/
│   │   ├── features/<subject>/{components,models,support}/
│   │   └── layouts/  support/
│   └── <piece>/build.gradle.kts
└── e2e/<app>/                            # the scenarios of each app
```

`create` emits `packages/mobile-ui` as these folders only, each held by a
`.gitkeep` (`Features/`, `Layouts/`, `Support/` · `features/`, `layouts/`,
`support/`): no manifest and no piece. `Package.swift` (in `ios/MobileUI/`), the
Gradle root (`android/`) and its module (`android/mobileui/`) arrive with the
project's first native app, with the first piece it shares. The Swift manifest sits in a folder named
after the package: SwiftPM names a package by its folder, and native-ui's is
already `ios`.
The generated client is native-molda's (`<Audience>Api` module · `…api` package), read
from `apps/api/openapi/<audience>.json`; the test harness is `frontend-config`
`ios/` · `android/` (`TST-8`).

### Shared between apps

What two apps would otherwise copy has one owner (`STR-8`), decided by whether
it knows the project:

```text
packages/
├── web-ui/                  # @acme/web-ui — what the web apps render alike; it fetches nothing
│   └── src/
│       ├── features/
│       │   ├── account/                   # user-name-setting, user-session-list, user-account-menu…
│       │   │   ├── components/<component>/  # .tsx, .types.ts (props and events, STR-9), .test.tsx, index.ts
│       │   │   ├── hooks/                 # use-user-profile-locale, use-user-profile-time-zone
│       │   │   ├── support/
│       │   │   └── index.ts
│       │   └── application/               # application-locale-switcher (runs signed out), application-root-error…
│       ├── layouts/                       # the shell the apps compose
│       ├── ui/ · hooks/ · support/        # of more than one subject; support/, never utils/
│       ├── client/                        # @acme/web-ui/client — loadSiteConfig, siteConfig (the one exception)
│       ├── testing/                       # @acme/web-ui/testing — answerWith, answeringFetch: only a spec imports it
│       ├── register.ts                    # interface Register, the least each piece reads
│       └── index.ts
├── theme/                   # @acme/theme — named themes (STY-8): themes/<name>/theme.css, declared in themes.json; each app's styles.css imports one
└── oauth-clients/
    └── src/react/           # renewSession, endSession, transactionQuery (the OAuth route, outside the SDK)
```

`packages/web-ui` holds the pieces of the user's account that console and
backoffice render the same way, and the project primitives the person asked for
that several apps need. It knows no audience and asks the API nothing: each app registers its
SDK's types once, then reads and writes in its own `features/account/` and hands
the piece data and events.

```ts
// apps/console/src/support/web-ui-register/web-ui-register.ts
declare module '@acme/web-ui' {
  interface Register {
    profile: Profile
    session: Session
  }
}
```

```tsx
const updateProfile = useUserProfileUpdate() // the app's SDK mutation, resolved or rejected

<UserNameSetting
  onUpdateProfile={updateProfile} // a write event returns a Promise: the piece shows pending and error
  value={profile.user.name}
/>
```

| Repeated across apps | Owner |
|---|---|
| Transport, its configuration (`configureClient`) and the query cache (`createQueryClient`) | `@turystack/react-query-sdk/runtime` |
| The stage's `/config.json` (`loadSiteConfig`, `siteConfig`) | `@acme/web-ui/client` |
| Answering an operation in a spec (`answerWith`) | `@acme/web-ui/testing` |
| `useErrorText`, `apiExceptionOf`, `isUnexpected`, the denial codes, the libs' error messages | `@turystack/react-i18n` |
| Renewing and ending the session (`renewSession`, `endSession`), `transactionQuery` | `packages/oauth-clients/react` |
| The user's account screens' pieces, the locale switcher | `packages/web-ui` |
| Reading and writing the account (SDK hooks, the cache) | each app's `features/account/` |
| The theme | `packages/theme` |

`layouts/` composes the layout primitives from `@turystack/react-ui` and builds
the product's real shells. The route selects the layout and keeps params, guards
and redirects. `hooks/` is optional: feature hooks stay with the feature; a
truly cross-cutting hook is born in
`hooks/` only if
`@turystack/react-hooks` does not provide it.

`support/` may hold pure, cross-cutting app functions, such as a local formatter
that belongs to no feature and does not yet justify a library. It contains no
HTTP, auth, QueryClient, primitives, business rule or library wrappers; those
owners are already explicit. The one exception is the auth app's
`support/query-client`: `export const queryClient = createQueryClient()`, the
module a route's `beforeLoad` shares with the root, outside React.

Each feature is a boundary, and its folders draw it. Its business components live
in `features/{feature}/components/` and its hooks in `features/{feature}/hooks/`:
that is what another feature may take, by the file that carries the folder's name
(`@/features/orders/components/order-status/order-status`). Helpers, mappers and
pure functions that only make sense inside it live in
`features/{feature}/support/`, private to the feature.

When another feature needs something from `support/`, ask what it is. A phrase or
a price written the same way on two screens is a hook of the feature that owns
the subject. A type a component receives belongs in that component's `.types.ts`.
A pure function about a fact both features read — whether a shipment is late, the
free shelves of a warehouse — has no single owner and moves to the app's
`support/{concern}/`.

There is one import path to each name, so a cycle through an index cannot happen,
and a moved file is a compile error in the files that use it, nowhere else.

`~sdk/` appears in every frontend, and nothing stands between it and the
component: the SDK calls the client of `@turystack/react-query-sdk/runtime`,
which `main.tsx` configures once with `configureClient` (`API-9`). The scaffold asks whether a
specific audience exists, to select the correct OpenAPI surface.

### Ownership

| Code | Owner |
|---|---|
| Component that interprets an entity/flow | `features/{feature}/components/{component}/` |
| Feature-private helper, mapper or hook | `features/{feature}/support/{concern}/` |
| The feature's list shape, constants and route-search types | `features/{feature}/support/{concern}/` — never loose at the feature's root (`STR-14`) |
| What another feature may take | `features/{feature}/components/` and `hooks/`, by file |
| HTTP client | `@turystack/react-query-sdk/runtime`'s, configured once in `main.tsx` with `configureClient` |
| QueryClient, its retry rule and the invalidation | `createQueryClient` of `@turystack/react-query-sdk/runtime`, created once in the root layout |
| What a write makes stale | the SDK's own tag rule, plus `invalidates` of `react-query-sdk.config.ts` |
| Session and the OAuth exchange | `@acme/oauth-clients` — never the app |
| The permissions the signed-in user holds | the app's profile query, handed to `UserPermissionsProvider permissions={…}` |
| Invoice-specific formatter | `features/invoices/support/` |
| Generic formatter already shared | appropriate Turystack library |
| Order-table-specific hook | `features/orders/components/order-table/` |
| Product shell using the library's Layout | `layouts/` mandatory |
| Cross-cutting pure function with no feature owner | `support/{concern}/` optional |
| Product-specific primitive, when the person asked for one (`turystack-harness` › `HRN-27`) | `ui/{primitive}/`; `packages/web-ui/src/ui/` when several apps need it |
| A piece of the user's account several apps render | `packages/web-ui`, with props and events; the app fetches |
| The types `packages/web-ui` reads | each app's `Register` augmentation, `support/web-ui-register/` |
| Test harness (render with providers) | `@turystack/react-testing`, configured in the root `vitest.setup.ts` |
| The app's test pieces (session, fixtures) | `vitest.setup.ts` · `support/test/fixtures/` |
| The theme | `packages/theme` — the app's one named theme (`@acme/theme/web`), imported by `styles.css` |
| Config (`vite`, `vitest`, `react-query-sdk`, setup files) | the package root |
| Telemetry provider | `telemetry/` |

### Files and exports

- File/folder in kebab-case; component export in PascalCase.
- Props always in `{component}.types.ts` — a one-line alias too (`STR-9`):

```ts
// unavailable.types.ts
import type { EmptyStateProps } from '@turystack/react-ui'

export type UnavailableProps = Omit<EmptyStateProps, 'bordered'>
```

- An app has no `index.ts` and no `export … from`; a package's entry contains
  only re-exports (`STR-3`).
- A route imports each piece from its file, one line per file:

```tsx
import { OrderTable } from '@/features/orders/components/order-table/order-table'
import type { OrderTableProps } from '@/features/orders/components/order-table/order-table.types'
import { ordersQuery } from '@/features/orders/support/orders/orders.query'
```

- A test replaces the file, not its folder: `vi.mock` of a folder that has no
  index replaces nothing and says nothing.
- Generated code gets no manual barrel and no edits; `react-query-sdk` writes
  no index.
- Use `@/*` → `src/*` consistently in TypeScript, Vite and tests.

### Naming and conditions

A condition never waits for a call (`STR-5`):

```ts
const accepted = await acceptInvitation(token)

return accepted ? openHome() : openExpired()
```

The condition picks between two states of the record, never whether an action
exists: an action the session may not use stays on screen, inert with its
reason (`PRM-2`), and one the record's state rules out leaves through the app's
one filter over `can` (`ARC-ERR-9`) — neither is the branch of a ternary.

```ts
const userActive = user.isActive()

if (!userActive) {
  return
}
```

A name is whole (`STR-6`): `catch (error)`, `members.map((member) => …)`,
`function handleChange(event: ChangeEvent<HTMLInputElement>)`,
`for (const [index, row] of rows.entries())`. The gate refuses these
declarations — variable, parameter, `catch`: `tx` `ctx` `req` `res` `msg`
`cfg` `conf` `err` `e` `i` `j` `k` `idx` `opts` `val` `obj` `arr` `str` `num`
`fn` `cb` `el` `evt` `ev` `btn` `usr` `pwd` `repo` `svc` `mgr` `tmp`. Whether
a generic `props` should be the component's own name is review.

A variable and a parameter are camelCase, and a snake_case key of the contract
is read where it lives, never destructured (`turystack-backend-pattern` ›
`PRJ-20`): `const totalItems = page.meta.total_items`.

A generic helper comes from `@turystack/utils`, never rewritten in the app
(`turystack-backend-pattern` › `PRJ-22`): `compact([city, region]).join(', ')`,
not `.filter(Boolean)`, and `omit(values, ['invoice_line_ids'])`, not a rest.

### Comments

```tsx
// packages/web-ui/src/features/account/components/user-session-list/user-session-list.tsx
/**
 * The person's open sessions, most recently used first, the current one
 * marked, each with its device and last use, read page after page. Feed it
 * the app's sessions read and its revoke mutation; it shows the revoke as
 * pending and its failure inline, and fetches nothing.
 */
export function UserSessionList({ onRevokeSession, sessions }: UserSessionListProps) {
```

```tsx
// apps/console/src/features/members/components/member-list/member-list.tsx
export function MemberList({ members, onRemove }: MemberListProps) {
```

The first is reusable, so it says how to use it; the second is a feature
piece, and its name and props already say what it is (`STR-12`).

### The library that answers a need

Which library answers a need — a chart, a hook, an icon, a client of the API —
and when a person is asked first is one catalogue: `turystack-harness` ›
`HRN-53`, in its `06-catalog.md`. Open it before writing something by hand
(`ARC-LAY-8`). What this skill decides is where the code belongs, and which of
the pieces it takes:

- **The outcome of a read** is `useDataOutcome` of `@turystack/react-hooks`; what
  paints it is `@turystack/react-ui` — the `outcome` of `Table`, `List` and
  `Select`, or `Loaded` (`07-ui-states-and-feedback.md`).
- **A hook tied to the interface** comes from `@turystack/react-ui`: `useUnsaved`,
  and `useIsMobile` on public surfaces only (`RSP-L1`). Any other generic one
  (`useDisclosure`, `useDebounceValue`…) comes from `@turystack/react-hooks`.
- **What the API and the screen both read** is one definition: the rules of a
  field from `@turystack/fields` (`05-forms.md`), a list's filter, sort and page
  from `@turystack/query-dsl` (`17-list-filters.md`), types, schemas and hooks
  from the generated `~sdk/`, never written by hand (`02-sdk.md`).
- **What `@turystack/react-ui` lacks** is solved with what it has, and the person
  is told what is missing, with a recommendation (`turystack-harness` › `HRN-27`).
  A primitive of the project is built only when they ask, with the
  `turystack-frontend-primitives-pattern` skill. A parallel HTML implementation or
  a `className` escape hatch is a violation, not a workaround. The components of a
  feature, made of react-ui pieces, are ordinary work (`COM-1`).

### ❌ Never do

- `[ARC-LAY-7]` Using `support/`, `utils/` or `helpers/` to avoid choosing an owner.
- `[ARC-LAY-6]` Creating a global `src/components/` or putting a business component in `ui/`.
- `[STR-2]` `import { OrderTable } from '@/features/orders'` or `'@/features/orders/components/order-table'` — a folder is not a file.
- `[STR-2]` `import { ordersQuery } from '@/features/orders/support/orders/orders.query'` in another feature, or `'@/features/orders/components/order-table/order-table-row'` outside `orders`.
- `[STR-3]` An `index.ts` in an app, or `export { monthOf } from './month'` in a file with a name, to shorten an import.
- `[ARC-LAY-8]` Duplicating `useDisclosure`, `useUnsaved`, `useIsMobile` or any hook the library already provides.
- `[STR-4]` Implementing fictional features, layouts, auth, helpers, primitives or telemetry just to fill the scaffold's canonical folders.
- `[STR-1]` Putting params, redirect or permission guard inside the layout component, or configuring a second transport/cache beside `configureClient` and `createQueryClient` of `@turystack/react-query-sdk/runtime`.
- `[STR-2]` Importing `@/routes` inside a component.
- `[ARC-LAY-8]` Copying a utility across web/console instead of extracting it into a library.
- `[ARC-CTR-4]` Editing `~sdk/` or `routeTree.gen.ts` by hand.
- `[STR-L1]` Redefining lint/format/TypeScript rules locally instead of extending `@turystack/frontend-config`.
- `[STR-5]` `if (await isTaken(slug))`, `while (await queue.next())` — the awaited call inside the condition.
- `[ARC-ERR-9]` `canInvite ? <InviteButton /> : null` — a named condition still erases what a permission blocks; it renders inert with its reason (`Protected`, `disabledReason`).
- `[STR-6]` `catch (e)`, `(err) =>`, `opts`, `evt`, `idx`, `i` — any abbreviated name.
- `[STR-7]` `src/test/vitest.setup.ts`, any `src/test/` folder, or a `*.config.*` inside `src/`.
- `[STR-8]` The same `http-client.ts`, `use-error-text.ts` or `name-setting.tsx` byte for byte in two apps.
- `[STR-9]` `type OrderTableProps = …` inside `order-table.tsx`, even as a one-line alias.
- `[STR-10]` `packages/web-ui/theme.css`, a `SessionList` in `packages/web-ui` (the whole context is `UserSessionList`), or the same account piece kept in each app.
- `[STR-10]` A `useQuery`, a `~sdk` hook, `axios`, a router hook or a `fetch(` anywhere in `packages/web-ui` outside `src/client/` — the app fetches and hands the piece data and events.
- `[STR-10]` `import MoldaQuery`, `import StoreApi` or `io.ktor` in a component of `packages/mobile-ui`, or a `UserNameSetting(profile: Profile)` that takes the SDK object instead of `name` and `email`.
- `[STR-12]` `/** Renders the members table (TBL-1). */` on a feature component, `// RTE-10: composed here` in a route, or any law id in a source file.
- `[STR-13]` `constructor(…) {}` with `@Get()` on the next line, or two import groups with no blank line between them.
- `[STR-14]` `features/members/members.query.ts`, `features/platform/platform.constants.ts` or any file beside the feature's folders — it goes to `support/<concern>/`.
- `[STR-15]` `packages/mobile-api`, `packages/mobile-session`, `packages/mobile-maps`, or an `android/` at the root of the repository — each is a module of `packages/mobile-ui`, and its Gradle root is `packages/mobile-ui/android`.
- `[STR-11]` `import signInMessages from '../../auth/src/i18n/en/iam/index'` in `apps/console/e2e/`, or `@acme/auth` in another app's `package.json` — the sign-in screen's words are `@acme/oauth-clients/i18n`, the sign-in helper `@acme/oauth-clients/e2e`.
