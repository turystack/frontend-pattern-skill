# Content & i18n

**Concept.** Copy is part of the contract, not decoration. The interface reads in ONE language at a time — the reader's active locale — and every UI string follows it, on web and on native alike; a placeholder steers the action, a button starts with a verb, empty/error text says what the user does now — never only what happened — and a date, a number or a plural is written by the platform for the reader's locale and region, never assembled by hand.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · React ·
> TanStack · @turystack. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-frontend-pattern` › *How
> a section is written*.

---

**Rules defined here:** `TXT-1` · `TXT-2` · `TXT-3` · `TXT-4` · `TXT-6` ·
`TXT-7` · `TXT-8` · `TXT-9` · `TXT-10` · `TXT-L1` · `TXT-L2` — the law is the *Invariants* table below; every ❌ item cites the id
it violates.

**Retired ids:** `TXT-5` — retired, not renumbered. It said an API error
arrives translated from the backend and is shown as it came; the backend
translates only what it sends (emails), so the client translates the error by
its code — that law is `TXT-6`. The number is never reused.

## 🌐 Generic pattern (portable — stack-independent)

**TXT-1 — one language at a time.** The interface reads in the reader's active locale and **every** UI string follows it — title, button, placeholder, empty, error, toast. A string stranded in another language is a violation, not a detail: the interface never mixes languages, so visible text comes from the locale's dictionary, never written inline where only one language can live. Code identifiers (variables, props, an error's `code`) follow the code's own convention and are never shown to the user. **[TXT-1]**

**TXT-2 — a placeholder declares intent, never an option.** A filter/search/select placeholder steers the action: `Filter by organization`, `Search by name or email`. Never text that looks like a selected option (`All organizations`) nor an empty label (`Select`) — the "all/none" state belongs to the control's clear, not to the placeholder. **[TXT-2]**

**TXT-3 — empty and error steer the next action.** Empty/error copy comes in a pair: what happened + what to do now (CTA). `No data` on its own is a dead end; `No users yet` + a `Create user` button is a path. **[TXT-3]**

**TXT-4 — buttons are verb-first; sentence case.** Every button starts with the verb of the action (`Create user`, `Save changes`, `Try again`). Titles, labels and buttons use sentence case (`Edit user profile`), never Title Case. The dictionary always holds the sentence-case words: a button that renders in capitals does so because its component's style says so (a platform's label style), never because the words were written in capitals — the same entry then reads right in a screen reader, in a toast and in every other place it lands. **[TXT-4]**

**TXT-6 — an API error's text comes from the dictionary, by its code.** The API sends a stable `code`; the words the reader sees are the dictionary's entry for that code, in the active locale. The text is never hand-written at the call site, and never pieced together from the API's own `message`. The full consumption law (translate by code, branch only by code) belongs to 11-error-handling.md (`ERR-9`). **[TXT-6]**

**TXT-7 — the project's name, in text a person reads, is a proper noun.** Wherever a human reads it — a health message, an API's title — the project's name is written in Title Case: `Acme is healthy`. The product a person uses is named by its brand, never by the project: a page `<title>` is `<brand> · Console`, written from `packages/brand` at build, and a sentence that names the product says `{brand}` (`ARC-TOP-11`). The lowercase slug stays only where it is an identifier: a package scope (`@acme/web-ui`), a host (`acme.localhost`), a database, a test address. Sentence case (`TXT-4`) is about the words around it; a name is capitalized in any case. **[TXT-7]**

**TXT-8 — dates, numbers and plurals are written by the platform, for the reader.** A date, a time, an amount, a count or a file size is formatted by the platform's formatter for the active locale, under the reader's region and 12/24-hour setting — never a pattern written in the code (`dd/MM/yyyy`, `h:mm a`), never a number glued to a currency symbol, never `count === 1 ? … : …`. A moment — any `*_at` value: created, invited, last active, expires — is read as a timestamp (ux-pattern D22): relative up to a week ("5 minutes ago", "yesterday", "3 days ago"), then the short date ("Nov 20", the year only when it is not this one), live once a minute, with the exact date and time in the reader's zone on hover and focus; a business day without a time (a birthday, a due day, `*_on`) stays an absolute date, because "in 3 days" names another day in another zone. A plural is the dictionary's plural form for the locale (ICU on web, the app's words' plural variations on native): languages disagree on how many forms there are, and a ternary knows only English's two. **[TXT-8]**

**TXT-9 — what the API answers untranslated is said by its key.** A closed set whose words the API does not translate — the permission catalogue the product keeps in its code (`console:role.update`, stored as plain text), a status, a kind — is said from the app's dictionary by its key (`iam.shippedPermissions.<audience>.<resource>.<action>`, `<domain>.statuses.<status>`); a key the dictionary does not word yet shows the words the API sent, when it sent any, and otherwise a general word (`records`, `Changed`) — never the key itself, which is code (`team_membership`). A field the API answers translated is never one of these: its words follow `TXT-10`. **[TXT-9]**

**TXT-10 — what the API answers translated is shown as it came.** A field the database stores as translated content (`i18nText`: a role's name and description, a policy's name, an event kind's name, a term's text — the seeded ones included) leaves the API already in the reader's language: the API resolves it by `x-locale`, else the signed-in person's locale, else `Accept-Language` — the SDK names the active locale on every request (`x-locale`, beside `Accept-Language`), so the answer follows the screen even while the session still carries the person's previous locale. The screen shows that field as it came (`role.name`, `role.description`) — the app's dictionary never holds a second copy of a row's words by its key (`iam.shippedRoles.<key>`), never re-translates it, and never overrides it for "the ones the product ships". A search sends the term alone: the API reads it against the same locale's text, so "Propri" finds the owner under pt-BR and "Own" under en. Switching the language reads those answers again — every cached query is invalidated and the next requests name the new language — so a screen never shows the interface in one language and the data in another. The mocks the Design runs on answer the same way (`MockContext.locale`). Only what the API does not translate — a closed enum, a code catalogue — keeps its label in the dictionary (`TXT-9`). **[TXT-10]**

**TXT-L2 — the libraries' error messages come from the library that owns their codes.** The words for an error a Turystack library raises (`access`, `database`, `i18n`, `oauth`, `rate_limit`, `social_auth`, `validation`) ship in `@turystack/react-i18n`, the same package that already owns the component messages. The app keeps only what is its own: `src/i18n/<locale>/app` (the app's copy) and `src/i18n/<locale>/<domain>` (the project's domains). A copy of a library's catalogue in every app is four apps × two locales of text nobody updates when the library adds a code. **[TXT-L2]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| TXT-1 | One language at a time — the active locale; every UI string comes from its dictionary — zero strings stranded in another language | Same: every string from the app's words (String Catalog · registered maps) read through native-i18n's `TuryWords` (`text(key)`; counted: `text(key, count:)`) | constitutional | `manual` | Scenarios 0–4 / ❌ |
| TXT-2 | A placeholder declares intent (`Filter by…`), never an option (`All…`) nor an empty label (`Select`) | Same | constitutional | `manual` | Scenario 1 / ❌ |
| TXT-3 | Empty/error in a pair: what happened + the CTA for what to do now | Same | constitutional | `manual` | Scenario 2 / ❌ |
| TXT-4 | Buttons verb-first; titles/labels/buttons in sentence case — the dictionary holds sentence case; capitals are a component style, never the words | Same: the words in sentence case; a Material label style that uppercases is the component's | constitutional | `manual` | Scenarios 2–3 / ❌ |
| TXT-6 | API error text is the dictionary's entry for the error's `code`; never hand-written, never rewritten from `message` | Same: native-i18n's entry for `ApiError.code` · `ApiException.code` | constitutional | `manual` | Scenario 2 / ❌ (consumption law in 11-error-handling.md, `ERR-9`) |
| TXT-8 | Dates, times, numbers, money and sizes from the platform formatter under the active locale and the reader's region and 12/24 h; plurals from the dictionary's plural forms; never a hand pattern or a count ternary | Same: native-ui's `TuryFormatterText` over `FormatStyle` · `DateTimeFormatter`/`NumberFormat`, under the system region and 12/24 h; plurals from the app's words' plural variations (String Catalog · `<plurals>`) in native-i18n's locale | constitutional | `manual` | Scenario 5 / ❌ |
| TXT-7 | The project's name in human text is Title Case (`Acme is healthy`), the product's by its brand (`<brand> · Console`, `{brand}`); the lowercase slug only as an identifier (scope, host, database) | Same | constitutional | `gate:project-name-case` | ❌ |
| TXT-9 | A code catalogue the API answers untranslated (permissions, a status, a kind) is said from the dictionary by its key; a key it does not word yet reads as the API's words or a general one, never the key | Same | constitutional | `gate:impact-kind-named` · `manual` | ❌ |
| TXT-10 | A translatable field the API answers (`i18nText`, seeded rows included) is shown as it came — no dictionary entry re-words a database row by its key; a search sends the term alone; the Design's mocks answer in the request's locale | Same | constitutional | `gate:ui-content-mirror` · `manual` | `gate:ui-content-mirror` finds a catalogue that re-words seeded rows; native catalogues, the search and the mocks are `manual` / ❌ |
| TXT-L1 | Primitives' internal strings are the component messages, mounted once at the root (`I18nProvider` → `TuryProvider messages`) — never per usage | native-ui's labels come from native-i18n, mounted once at the root (`TuryProvider`) | stack lint | `manual` | Scenario 4 / ❌ |
| TXT-L2 | The Turystack libraries' error messages come from `@turystack/react-i18n`; the app keeps only `i18n/<locale>/app` and `i18n/<locale>/<domain>` | Library error words come from native-i18n; the app keeps only its own words | stack lint | `manual` | Mechanisms / ❌ |

---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated. **Never copy a comment into the code**: feature, route and screen code carries none, and doc comments live only on reusable code (`STR-12`).

**Mechanisms per rule:**

- **TXT-1** — the app's text is use-intl messages in ICU (`{name}`, `{count, plural, one {# user} other {# users}}`): one folder per locale and, inside it, one namespace per domain (`src/i18n/<locale>/<domain>/index.ts`), plus `app` for layout text no domain owns. The base `en` is `as const`; every other locale `satisfies LocaleMessages<typeof en>` (`@turystack/i18n`), so a missing or extra key fails `tsc` in that file. `src/i18n/use-intl.d.ts` registers `Locale` and `Messages` in the `AppConfig` of `'use-intl/core'` — always there, never in `'use-intl'`: the core is the one module both the web and the API import (the server never loads `'use-intl'`), so one registration convention serves both — and from there use-intl types every key and parameter — no generator, no build step. `satisfies` is the completeness check — a missing key, an extra key or a value that is not a string fails `tsc` (`pnpm typecheck`), never a test; there is no `src/i18n/messages.test.ts` (`gate:no-structure-test` refuses one). What a type cannot read — invalid ICU (a plural left open), another argument (`{org}` written for `{organization}`), a key with a `.` (use-intl reads it as nesting) — is `gate:messages-match-base`: on every Pattern Gates it runs `checkMessages` (`@turystack/i18n`) on each namespace of each other locale against the base's, in every app and package with a catalogue (`packages/oauth-clients` among them). Components read through `const t = useTranslations('users')`, then `t('title')`; a wrong key, a missing parameter or a missing `count` fails `tsc`. The root loads the active locale's messages before the first render and hands them to a controlled `IntlProvider`; switching awaits `loadMessages(next)`, then sets locale and messages together. Review sweeps the JSX for any visible literal; identifiers (an error's `code`, prop names, routes) follow code convention, never visible to the user. Examples elsewhere in this skill write copy as English literals for readability; in an app every one of them is a `t('<key>')` call.
- **TXT-2** — toolbar placeholders follow `Filter by <dimension>` / `Search by <fields>`; the "all options" state is the control's cleared value (single-select at `null`), never the text. The toolbar's structural contract (whole search object, `onChange`) belongs to 06-data-surfaces.md — only the copy law lives here.
- **TXT-3** — the surface's five realities (loading/empty/error/partial/success) are the law of 07-ui-states-and-feedback.md; the copy of each one follows TXT-3: state the fact + steer. A list empty state always considers a creation CTA; an error always offers the way out (`Try again`).
- **TXT-4** — verb-first applies to buttons, action menu items and empty-state CTAs. Sentence case applies to page/modal/sheet titles, field labels and table columns.
- **TXT-6** — every API error body is the `Exception` model (`{ status_code, code, message, ...metadata }`), carried by the `ApiError` the SDK's client throws and read with `apiExceptionOf(error)` of `@turystack/react-i18n`. The text shown is `errorText(error)` from `useErrorText()` of `@turystack/react-i18n` — one implementation for every app, never a `src/i18n/use-error-text.ts` copied per app (`STR-8`): the entry for the exception's `code` in the namespace of the domain that owns it (`user.errors.email_already_taken`), or the exception's `message` when that entry is missing, fails to format or is a group — never the key. The `code` also decides **where** to show it (e.g. `setError('email', { message: errorText(error) })`). Full law in 11-error-handling.md (`ERR-9`).
- **TXT-8** — web: the formatters of `@turystack/react-ui` (`DateText`, `MoneyText`, `NumberText`…) under the app's one `FormatProvider`, whose `locale` is use-intl's active locale and whose `timeZone` is the reader's; every `*_at` value is `DateText variant="timestamp"` (gated in the CLI's `web-laws`: "reads every moment (an _at value) as a timestamp"); a value inside a sentence is an ICU argument (`{count, plural, …}`, `{amount, number, ::currency/BRL}`) formatted by use-intl. The math under a value those components do not cover — an amount in minor units to its currency's scale, a byte count to a size — is `@turystack/units` (`fromMinor`, `formatMoney`, `formatBytes`), never `total / 100`, `toFixed(2)` or `size / 1024 / 1024` written in the screen (`turystack-backend-pattern` › `PRJ-12`). Native: `TuryFormatterText(kind:value:)` (native-ui) writes through the platform formatters — `FormatStyle` on iOS, `DateTimeFormatter.ofLocalizedDateTime` · `NumberFormat` on Android — so the system region and the 12/24-hour setting apply without the app reading them; a plural is a plural variation of the app's words — the String Catalog's (`String(localized: "orders.count \(count)")`, iOS) · a `<plurals>` resource (`pluralStringResource`, Android) — resolved in the locale native-i18n resolves (`TuryFormat.locale`, else the system's). A counted sentence reads through native-i18n's `TuryWords.text(key, count:)` (Kotlin `text(key, count)`): the String Catalog's plural variations, or a registered ICU plural message (`{count, plural, =0 {…} one {# …} other {# …}}`), category by the platform's CLDR rules in native-i18n's locale; react-i18n's counted labels are `labels.<group>.<name>(count)`.
- **TXT-7** — `healthMessage: 'Acme is healthy'`: the generator writes the project's name through its Title Case helper, never the raw slug. The tab's title is the brand's: `index.html` holds none, and the app's Vite plugin `brandTitle('Console')` injects `<title>${brandData.name} · Console</title>` from `@acme/brand/brand.json`; the app's part is in Title Case the same way.
- **TXT-L2** — `src/i18n/<locale>/` holds `app/` and one folder per project domain (`iam/`); the messages for `rate_limit.*`, `oauth.*`, `validation.*`… load from `@turystack/react-i18n`. Each app owns its catalogue: a domain's namespace reads the same in every app the day `turystack add domain` writes it, and stays in each — every app translates it as its own, so `STR-8` does not judge a locale's barrel nor a namespace folder (`src/i18n/<locale>/<domain>/`).
- **TXT-L1** — react-ui has internal strings (`Select`'s empty, `Table`'s `noData`, `Confirm`'s buttons, `PasswordInput`'s strength…). They are the component messages of `@turystack/react-i18n`, served **once** at the root: `I18nProvider` (it reads the locale from use-intl's `useLocale()`, so it sits inside the `IntlProvider` that owns it) around `TuryProvider messages={useComponentMessages()}`. A changed message is `defineComponentMessages(componentMessages['pt-br'], { … })` passed to that `I18nProvider`'s `componentMessages`, declared at module scope — never a second provider, never an override per usage.

### ✅ How to do it

**Scenario 0 — the messages, typed once, owned by a controlled `IntlProvider`:** `[TXT-1]`
```ts
// src/i18n/en/users/index.ts — the base locale is the contract
export default {
  empty: 'No users yet',
  searchPlaceholder: 'Search by name or email',
  count: '{count, plural, one {# user} other {# users}}',
} as const
```
```ts
// src/i18n/pt-br/users/index.ts — a missing or invented key fails tsc here
import type { LocaleMessages } from '@turystack/i18n'

import type en from '../../en/users/index.js'

export default {
  empty: 'Nenhum usuário ainda',
  searchPlaceholder: 'Buscar por nome ou e-mail',
  count: '{count, plural, one {# usuário} other {# usuários}}',
} satisfies LocaleMessages<typeof en>
```
```ts
// src/i18n/index.ts + src/i18n/use-intl.d.ts — one loader per locale; one registration types every t()
import type en from './en/index.js' // { app, users, … }: one namespace per domain

export const locales = ['en', 'pt-br'] as const
export const baseLocale = 'en'
export type Locale = (typeof locales)[number]
export type Messages = typeof en

export async function loadMessages(locale: Locale): Promise<Messages> {
  return (await import(`./${locale}/index.ts`)).default
}

declare module 'use-intl/core' {
  interface AppConfig {
    Locale: Locale
    Messages: Messages
  }
}
```
```ts
// src/i18n/pt-br/users/index.ts — tsc fails on a missing key, an extra key or a value that is not a string
import type { LocaleMessages } from '@turystack/i18n'

import type en from '../../en/users/index.js'

export default {
  title: 'Usuários',
  welcome: 'Boas-vindas, {name}',
} satisfies LocaleMessages<typeof en>
```
```tsx
// src/app.tsx — the app's state owns the locale; switching loads first, then sets both
const timeZone = Intl.DateTimeFormat().resolvedOptions().timeZone // without it use-intl reports ENVIRONMENT_FALLBACK

export function App(initial: { locale: Locale; messages: Messages }) {
  const [intl, setIntl] = useState(initial)

  async function switchLocale(next: Locale) {
    setIntl({ locale: next, messages: await loadMessages(next) })
  }

  return (
    <IntlProvider locale={intl.locale} messages={intl.messages} timeZone={timeZone}>
      <RouterProvider context={{ switchLocale }} router={router} />
    </IntlProvider>
  )
}
```

**Scenario 1 — intent-driven toolbar placeholders:** `[TXT-1, TXT-2]`
```tsx
import { Flex, Input } from '@turystack/react-ui'
import { useTranslations } from 'use-intl'

import { OrganizationSelect } from '@/features/organizations/components/organization-select/organization-select'
import type { ListUsersParams } from '@/~sdk/user/list-users'

// users-toolbar.types.ts holds the contract: UsersToolbarProps = { value: ListUsersParams; onChange: (value: ListUsersParams) => void }
import type { UsersToolbarProps } from './users-toolbar.types'

export function UsersToolbar({ value, onChange }: UsersToolbarProps) {
  const t = useTranslations('users')

  function handleSearchChange(search: string | null) {
    onChange({ ...value, page: 1, search: search ?? undefined })
  }

  function handleOrganizationChange(organizationId: string | null) {
    onChange({ ...value, organization_id: organizationId ?? undefined, page: 1 })
  }

  return (
    <Flex gap="sm" wrap="wrap">
      {/* dictionary text that declares the intent and the fields it covers */}
      <Input
        debounce
        onChange={handleSearchChange}
        placeholder={t('searchPlaceholder')} // en: 'Search by name or email'
        value={value.search}
      />
      {/* "Filter by…" — the "all" state is the cleared value (null), not the text */}
      <OrganizationSelect
        mode="single"
        onChange={handleOrganizationChange}
        placeholder={t('organizationFilter')} // en: 'Filter by organization'
        value={value.organization_id}
      />
    </Flex>
  )
}
```

**Scenario 2 — empty and error that steer the next action:** `[TXT-3, TXT-4, TXT-6]`
```tsx
const t = useTranslations('users')
const tApp = useTranslations('app')
const errorText = useErrorText()

if (users.isError) {
  return (
    <Alert variant="destructive">
      {/* the dictionary's text for the error's code — never written here */}
      <Alert.Description>{errorText(users.error)}</Alert.Description>
      {/* the error offers the way out, verb-first */}
      <Alert.Action>
        <Button onClick={handleRetry} variant="outline">
          {tApp('tryAgain')}
        </Button>
      </Alert.Action>
    </Alert>
  )
}

if (users.data.data.length === 0) {
  return (
    <Flex align="center" direction="column" gap="sm">
      {/* states the fact + steers: empty is never a dead end */}
      <Typography variant="muted">{t('empty')}</Typography>
      {/* verb-first CTA, sentence case — en: 'Create user' */}
      <Button onClick={handleCreate}>{t('create')}</Button>
    </Flex>
  )
}
```

**Scenario 3 — verb-first buttons and sentence-case titles:** `[TXT-1, TXT-4]`
```tsx
<Modal.Content>
  <Modal.Header closable>
    {/* sentence case — en: 'Edit user profile', never "Edit User Profile" */}
    <Modal.Header.Title>{t('editProfile')}</Modal.Header.Title>
  </Modal.Header>
  <Modal.Body>
    <UserProfileForm mode="edit" onSuccess={close} userId={userId} />
  </Modal.Body>
  <Modal.Footer>
    <Button onClick={close} type="button" variant="ghost">
      {tApp('cancel')}
    </Button>
    {/* verb first: the action the click performs — en: 'Save changes' */}
    <Button form="user-profile-form" type="submit">
      {tApp('saveChanges')}
    </Button>
  </Modal.Footer>
</Modal.Content>
```

**Scenario 4 — primitives' internal strings, once, at the root:** `[TXT-L1, TXT-1]`
```tsx
// src/routes/__root.tsx — the app's single TuryProvider (see 04-routes-app-shell.md),
// fed by the component messages of the locale the IntlProvider above it holds (main.tsx)
import {
  componentMessages,
  defineComponentMessages,
  I18nProvider,
  useComponentMessages,
} from '@turystack/react-i18n'
import { TuryProvider } from '@turystack/react-ui'

// module scope: an inline object would be a new message set on every render
const appComponentMessages = {
  'pt-br': defineComponentMessages(componentMessages['pt-br'], {
    editableText: { save: 'Gravar' },
  }),
}

function RootLayout() {
  // no locale prop: I18nProvider reads use-intl's useLocale()
  return (
    <I18nProvider componentMessages={appComponentMessages}>
      <Shell />
    </I18nProvider>
  )
}

function Shell() {
  return (
    <TuryProvider messages={useComponentMessages()}>
      <Outlet />
    </TuryProvider>
  )
}
```

**Scenario 5 — the platform writes the date, the amount and the plural:** `[TXT-8, TXT-1]`
```tsx
// web — the formatter follows FormatProvider (locale, time zone); the plural is ICU
<DateText value={order.created_at} variant="timestamp" /> // "5 minutes ago"; the exact instant on hover/focus
<DateText value={order.due_on} /> // a business day: an absolute date
<MoneyText value={order.total} />
<Typography>{t('count', { count: orders.meta.total_items })}</Typography> // en: '{count, plural, one {# order} other {# orders}}'
```
```swift
// iOS — the system region and 12/24 h apply; the plural is the String Catalog's variation
TuryFormatterText(kind: .dateTime, value: order.createdAt)
TuryFormatterText(kind: .money, value: order.total)
Text(TuryWords.current.text("orders.count", count: count) ?? "") // the plural variation for the locale
```

### ❌ Never do

```tsx
// ❌ [TXT-1] a visible literal: one language only, stranded the moment the locale changes
<Button type="submit">Enviar</Button>

// ❌ [TXT-2] option-as-placeholder: looks like a selected value, does not steer the action
<OrganizationSelect placeholder="All organizations" />

// ❌ [TXT-2] empty label that does not say what the control filters
<StatusSelect placeholder="Select" />

// ❌ [TXT-3] dead end: states the fact and abandons the user
<Typography variant="muted">No data</Typography>

// ❌ [TXT-6] the API error's text hand-written at the call site — skips the code
if (users.isError) {
  return <Typography>Something went wrong, try again</Typography>
}

// ❌ [TXT-6] a private map of codes beside the component — the words for a code
// live in the domain's namespace of src/i18n, once, in every locale
const errorMessages: Record<string, string> = {
  'user.not_found': 'User not found',
}

// ❌ [TXT-7] the slug in text a person reads — and a tab named by the project, not the brand
<title>acme · console</title>
const healthMessage = `${project} is healthy`

// ❌ [TXT-9] the key as the last resort — the person reads `team_membership`
const label = kind in KINDS ? t(`kinds.${kind}`) : kind

// ❌ [TXT-10] a database row re-worded by the app's dictionary, by its key — the API already
// answered `role.name` in the reader's language; this copy drifts from the seed and the database
const t = useTranslations('iam.shippedRoles')
<Identity title={t(`${role.key}.name`)} description={t(`${role.key}.description`)} />
useListRoles({ search: term, search_key: keysMatching(term) })
// should be: <Identity title={role.name} description={role.description ?? undefined} />
// and useListRoles({ search: term }) — the API searches the reader's locale

// ❌ [TXT-L2] a library's catalogue copied into the app
// src/i18n/en/rate-limit/index.ts, src/i18n/en/oauth/index.ts …

// ❌ [TXT-4] noun first and Title Case
<Button>New User</Button>
// should be: <Button>Create user</Button>

// ❌ [TXT-4] capitals written into the dictionary — the screen reader spells it, the toast shouts it
export default { save: 'SAVE CHANGES' } as const

// ❌ [TXT-8] a date pattern and a currency glued by hand — wrong in every other locale and region
<Typography>{format(order.created_at, 'dd/MM/yyyy HH:mm')} · R$ {order.total.toFixed(2)}</Typography>

// ❌ [TXT-8] a count ternary — knows only English's two plural forms
<Typography>{count === 1 ? '1 order' : `${count} orders`}</Typography>

// ❌ [TXT-L1] a second provider to "tweak" a message locally — component messages are served once,
// at the root (which is also law: TuryProvider mounts ONCE)
<TuryProvider messages={{ table: { empty: 'No records' } }}>
  <UsersTable />
</TuryProvider>
```
```swift
// ❌ [TXT-8] a fixed pattern ignores the reader's region and 12/24 h setting
let formatter = DateFormatter(); formatter.dateFormat = "dd/MM/yyyy h:mm a"

// ❌ [TXT-8, TXT-1] a plural by ternary, in one language
Text(count == 1 ? "1 order" : "\(count) orders")
```
