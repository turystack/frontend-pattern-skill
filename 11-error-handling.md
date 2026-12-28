# Error Handling

**Concept.** The frontend does not invent errors: it consumes the single `Exception` contract the backend publishes — translating it by `code` into the reader's locale, branching only on `code` — and guarantees that no failure disappears: every thrown or rejected error becomes visible feedback (field, the open surface, toast or boundary). The web and the native client read the same code from their own typed error, so a failure says the same thing on both.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · React ·
> TanStack · @turystack. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-frontend-pattern` › *How
> a section is written*.

---

**Rules defined here:** `ERR-6` · `ERR-7` · `ERR-8` · `ERR-9` · `ERR-10` · `ERR-11` · `ERR-12` · `ERR-L1` — the
law is the *Invariants* table below; every ❌ item cites the id it violates.

**Retired ids:** `ERR-1` · `ERR-2` · `ERR-3` · `ERR-4` · `ERR-5` — retired, not
renumbered. A review or commit citing one points at a rule that no longer
exists; the number is never reused. `ERR-2` said the API message arrives
translated and is rendered as it came; the backend translates only what it
sends (emails), so its meaning flipped into `ERR-9` — the client translates by
code — and its gate moved with it.

## 🌐 Generic pattern (portable — stack-independent)

**ARC-ERR-2 — single `Exception` contract.** Every API error body is one single model: `{ status_code, code, message, ...metadata }`. The client consumes **one** error type derived from the contract — never an error shape invented per endpoint, never an ad-hoc parse of the body. **[ARC-ERR-2]**

**ERR-9 — the client translates an API error by its `code`.** The backend never translates an error: it sends a stable `code` plus a human `message` in the catalogue's own language. The words the reader sees are the dictionary's entry for that `code`, in the active locale, with the error's metadata as parameters. One function turns a code into words, so every surface says the same thing for the same failure. `message` is shown only for a code the dictionary has no entry for — a missing translation, never the plan — and it is never edited, concatenated or replaced with a literal written at the call site. **[ERR-9]**

**ARC-ERR-6 — branch only on `code`.** A special reaction to an error (targeting a field, changing flow, retrying, suppressing a toast) branches exclusively on the exception's `code` — a stable `snake_case` key prefixed by module (`order.not_found`). That key comes from the exceptions catalogue and is a namespace of its own: it names a failure, never a field, so it is unrelated to how the contract spells the data. The default path of a mutation is a form root error or a toast, always showing the error's translated text (`ERR-9`). **[ARC-ERR-6]**

**ARC-ERR-7 — an error never vanishes.** Every thrown/rejected error has a visible outcome: inline feedback, toast or boundary. An error with no display surface is a bug, not a "rare case". **[ARC-ERR-7]**

**ARC-ERR-7 — no swallowed `catch`.** An empty `catch` (or error callback), or one that only logs, is banned. Handling = displaying, reacting, or re-throwing to the layer that displays. **[ARC-ERR-7]**

**ERR-6 — a boundary per route subtree.** Every route subtree is covered by an error boundary; the mandatory minimum is the boundary at the root. A render error never takes the app down to a white screen. **[ERR-6]**

**ERR-7 — expected ≠ unexpected.** An expected business error (`Exception` 4xx) → inline/field feedback at the point of the action. An unexpected failure (5xx, network) → toast + boundary + report to observability (see `14-telemetry.md`). Generic product copy is only legitimate when **no** `Exception` exists (network failure, render error) — there is no code to translate there; that copy still comes from the dictionary (`TXT-1`). **[ERR-7]**

**ERR-8 — a denial is not the generic error path.** An `Exception` whose code means "you may not" is carved out of `ERR-7`: on a **read** it renders the denied surface (`UST-9`) instead of an alert with retry, because retrying is not a way out; on a **mutation** it means an action was offered that should have been inert with its reason (`UST-8`) — the toast is the fallback, and the real fix is upstream, in the permission gate. The carve-out is by `code`, never by the HTTP status (`statusOf(error)`) scattered through components (`ARC-ERR-6`). The codes that mean "this does not exist" are a second list, beside it and never inside it: each resource's `<module>.not_found` and the framework's `NOT_FOUND` (plus an HTTP 404 and any extra code the app passes once as `useDataOutcomeConfig({ notFoundCodes })`) decide the `not_found` outcome of a read by id (`UST-10`), ahead of `error` like a denial, with the way back to the collection — react-ui's `notFoundAction` on `Loaded`, `Table` and `List` (`RTE-9`) — instead of a retry. A record of another organization answers `not_found` exactly like a record that does not exist, so it lands in that list, never in the denial one — the screen never tells the reader the record exists behind a wall (`PRM-5`). **[ERR-8]**

**ERR-10 — an error stays where the person is looking.** A mutation fired from an open Confirm, Modal or Sheet that fails shows its error inline in that surface, which stays open with what the person typed or chose; a toast is for a failure with no surface left open (a row action fired straight from the list, a background save). Closing the dialog and toasting behind it makes the person re-open it, re-type it and hope — the failure moved away from the thing it was about. **[ERR-10]**

**ERR-11 — a step the person still owes opens its screen, wherever it is found.** The API names the steps a person must take before using the product (`required_actions`, ordered: the first is the one to open) in two places: the profile read and sign-in response, before anything is refused; and the `403 access.required_action` any route answers while one is pending. Both are read by one function and lead to the same place: the screen the app maps for the first kind. It is neither a denial (`ERR-8`) — nothing is forbidden, something is owed — nor a toast, because a toast over a dead end leaves the person nowhere to go. The kinds are the product's closed set; a kind the app does not map is a defect in the app's map, never a reason to let the person through. **[ERR-11]**

**ERR-12 — a refusal that passes with time says when.** A `429` carries its wait (`retry_after`, `retry_at`, `Retry-After`). The screen says it — `Try again in 40 seconds` — and the action that hit it stays inert with that reason until the wait ends (`UST-8`), then wakes by itself. A generic "try again later", or a button that keeps hitting the same refusal, is the wait thrown away. **[ERR-12]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| ERR-6 | Route subtree under an error boundary; the root at minimum | web only (no render boundary): an unexpected failure reaches the screen's error state | constitutional | `gate:error-boundary` | Scenario 3 / ❌ |
| ERR-7 | Expected 4xx → inline/field; 5xx/network → toast + boundary + report | Same: `isUnexpected` → toast + report; a 4xx → inline or field | constitutional | `manual` | Scenarios 3–4 |
| ERR-8 | A code in the app's one denial list → denied surface on a read, never an alert with retry; on a mutation it signals a missing gate; not-found codes (`<module>.not_found`, `NOT_FOUND`) are a separate list → the `not_found` outcome, never a denial (`PRM-5`) | Same, by `ApiError.code` · `ApiException.code` | constitutional | `manual` | Scenario 5 / ❌ (law in 07-ui-states-and-feedback.md) |
| ERR-9 | An API error's text is the dictionary's entry for its `code` (one `errorText`), read from the typed client error (`apiExceptionOf`); `message` only for a code with no entry; never a literal at the call site | Same: the code read from `MoldaError.api(ApiError)` · `ApiException`, its text native-i18n's `TuryErrorText`; `message` only for a code with none | constitutional | `grit:no-rewrite-api-message` | Scenarios 1–2 / ❌ |
| ERR-10 | A mutation failing inside an open Confirm/Modal/Sheet shows its error inline there and keeps it open with the input; a toast only when no surface stays open | Same: inside the open sheet or confirmation dialog; a toast (snackbar) only when none stays open | constitutional | `manual` | Scenario 6 / ❌ |
| ERR-11 | `required_actions` from the profile/sign-in and the `403 access.required_action` of any route are read by one function and open the screen the app maps for the first pending kind; never a toast, never the denied surface; an unmapped kind is the app's defect | Same, when native-i18n ships the reader: the kind read from the profile or from `ApiError.metadata`, mapped to a screen once | constitutional | `manual` | ERR-11 / ❌ |
| ERR-12 | A `429` says its wait from `retry_after` (one helper, translated) and keeps the action inert with that reason until it ends; never "try again later" with no time, never a retry loop against the wait | Same: the wait read from the error's `retry_after` or `Retry-After` | constitutional | `manual` | ERR-12 / ❌ |
| ERR-L1 | An error outside the SDK is `unknown`: narrow before touching `.message`; never a blind cast | Same: `any Error` · `Throwable` narrowed to `MoldaError` · `MoldaException` before it is read | stack lint | `grit:no-blind-error-cast` | ❌ |

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows in this section is how the Turystack frontend expresses them.

| ID | Law | How this stack expresses it | Mobile (iOS · Android) |
|---|---|---|---|
| `ARC-ERR-2` | The code is the contract; the message is human. | translate by the code (`errorText`); the body's `message` is the human fallback for a code with no entry; branch on `apiExceptionOf(error)?.code` | branch on the typed error's code — `case MoldaError.api(let error)` → `error.code` · `(error as? ApiException)?.code`; translate by the code through native-i18n; `message` is the fallback |
| `ARC-ERR-5` | Internal detail never reaches the client. | no stack, no internal id, no raw payload rendered to the user | same |
| `ARC-ERR-6` | The consumer branches on code, never on message. | the denial carve-out is by `code`, never by `statusOf(error)` scattered around | by `ApiError.code`, never by `status` scattered around |
| `ARC-ERR-7` | Every error becomes visible feedback or a propagated failure. | expected 4xx → inline/field; 5xx/network → toast + boundary + report | same split, by `isUnexpected` |
| `ARC-ERR-9` | A denial is stated, on a surface of its own (`ERR-8`). | a denial renders its own surface instead of an alert with retry (`ERR-8`) | same |


---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated. **Never copy a comment into the code**: feature, route and screen code carries none, and doc comments live only on reusable code (`STR-12`).

**Mechanisms per rule:**

- **ARC-ERR-2** — this file is the consumer mirror of **Error Handling** from the `backend-pattern` skill: there the catalogue (`createExceptions` from `@turystack/exceptions`) produces the codes; `Server.create`'s `AppErrorTransform` serializes every error as `{ status_code, code, message, ...metadata }` and registers the **`Exception`** model in the OpenAPI `components.schemas`. The SDK then types each operation's `error.code` with the codes its route declares and joins them all in `~sdk/types/error-code` (the existence of the symbol is law in `02-sdk.md`). Every body carries a `code`: the catalogue code of a domain exception (`order.already_paid`, with a human English `message` derived from it), `validation.invalid_payload` on a schema failure, `access.unauthorized`/`access.forbidden` from the access guards, or an upper-case category code (`CONFLICT`, `NOT_FOUND`) for an error no catalogue names. Metadata per category: `errors[]` (400, validation issues with `path`), `resource_id`/`resource_ids` (404) — the wire is `snake_case`, envelope (`status_code`) and metadata included. A refusal reaches the app as the `ApiError` of `@turystack/react-query-sdk/runtime`. It is read in one place, `apiExceptionOf(error)` of `@turystack/react-i18n`, into an `ApiException` whose properties are camelCase like any app code — `code`, `message`, `metadata` and `status`, — so a component never reads `error.response.data` by hand, and an error a library raises in the same shape reads the same way. A failure with no answer (the network, the deadline) carries no exception. `statusOf(error)` gives the status alone. The API may also expose the union of all possible codes (each domain's `<Name>ExceptionCode` in the backend) — when exposed, the branch on `code` becomes exhaustive in the type system.
- **ERR-9** — the words live in the use-intl messages, in the namespace of the domain that owns the code: the code's prefix is the domain's module (`ARC-ERR-1`), so `user.email_already_taken` is `errors.email_already_taken` in `src/i18n/<locale>/user/index.ts`, read as `t('user.errors.email_already_taken')`. A category code has no prefix (`CONFLICT`, `FORBIDDEN`): its words are the app's own, `app.errors.<code in lower case>` (`app.errors.conflict`). Every app uses the one `useErrorText()` of `@turystack/react-i18n` (Scenario 0) that returns `errorText(error)`: the entry for the code, with the error's metadata as ICU parameters, or the exception's `message` when the messages have none; for something that is not an `Exception` at all (a network failure), the generic `app.errors.unexpected`. The same hook carries `reasonOf(verdict)` (`const { reasonOf } = useErrorText()`): a verdict an entity publishes as `<entity>.can.<verb>` — `{ allowed, reason }`, typed by that shape — reads `undefined` while allowed, else the entry for its `reason` code through the same lookup, so it drops straight into `disabledReason` (`UST-8` in 07-ui-states-and-feedback.md). A verdict carries no message, so a code with no entry (or a denial without a code) reads `app.errors.unprocessable_entity` — the words of the refusal the action would meet if tried — never `app.errors.unexpected`, because nothing failed, and never the code. It builds its own translator — `createTranslator` over `useLocale()`, `useMessages()` and `useTimeZone()`, memoized — whose `onError` flags the call, because use-intl answers any failure with the key itself (`user.errors.nope`): a missing key, a message that fails to format (`At most {max} users` with no `max` in the metadata) and a key that names a group instead of a message all fall back to the exception's `message`. `t.has` alone catches only the first. The code arrives at run time, so this is the one place a key is not checked by `tsc`; the active locale's messages — all its namespaces, never another locale's — are loaded before the first render, so a namespace is never missing. The backend translates only what it sends to a person — emails, through `@turystack/nestjs-i18n` — never an error.
- **ERR-9 / ARC-ERR-6** — in the SDK's mutation hooks, `onError` receives the `ApiError`, and `apiExceptionOf(error)?.code` is the code to branch on. In a form, the default is `form.setError('root', { message: errorText(error) })` rendered as an `Alert` above the `<Form>` (layout is law in `05-forms.md`); outside a form, `toast.error(errorText(error))` (`toast` from `@turystack/react-ui`). Branching on `code` covers the rest: `setError('email', ...)`, redirecting, retrying.
- **ARC-ERR-7 / ARC-ERR-7** — a query with an error lands in the screen's `error` reality (matrix of the five realities — see `07-ui-states-and-feedback.md`); a mutation always declares a destination for the error (`onError` → root/toast). A local `try/catch` only exists when there is a local reaction; with no reaction, you do not capture — let it propagate to the boundary.
- **ERR-6** — TanStack Router: `errorComponent` in `__root.tsx` is the minimum; subtrees with their own recovery declare `errorComponent` on the parent route (`createFileRoute('/_app/orders')({ errorComponent })`). This boundary catches a **render** error, and it is the floor, not the destination of a failed **read**: a table whose request failed renders its failure inside itself (`UST-11`), so the route around it stays on screen with its filters, its toolbar and whatever the user had typed. A read that takes the whole page down is a missing outcome, not a working boundary.
- **ERR-8** — which codes mean "you may not" is one list: the libraries' (`LIBRARY_DENIAL_CODES` of `@turystack/react-i18n`) plus the app's own, passed once to `useDataOutcomeConfig({ denialCodes })` (Scenario 5): `access.forbidden` (the ACL guard's 403), the `iam` catalogue's own refusals (`iam.out_of_scope`, `iam.organization_suspended`, `iam.membership_suspended`, `iam.backoffice_role_outside_platform`), the category `FORBIDDEN` (a bare Nest `ForbiddenException`, or a `ForbiddenError` thrown on its own) and each domain's own refusals (`report.not_in_contract`). No single code covers them, so a branch on one of them (`apiExceptionOf(error)?.code === 'FORBIDDEN'`) misses the guard's `access.forbidden` and never fires. The root hands the resulting config to `DataOutcomeContext`, so `useDataOutcome` decides `denied` **before** `error` on every read (Scenario 6 of `07-ui-states-and-feedback.md`), with the dictionary's text for the code as the reason. On a mutation, `toast.error(errorText(error))` stays as the fallback and the missing `<Protected>` around the trigger is the actual defect.
- **ERR-10** — `Confirm` keeps itself open on a rejected `onConfirm` and shows the rejection's message, so the handler awaits the mutation and rethrows its translated text (Scenario 6); a `Modal` or `Sheet` with a form renders the root `Alert` inside its body (`05-forms.md`). The mutation hook's `onError` does not toast when the surface stays open — one failure, one place.
- **ERR-7** — the split is `isUnexpected(error)` of `@turystack/react-i18n`, never a status compared at the call site. `false` is a 4xx (`statusOf(error)`, from `response.status`; the body sends the same number as `status_code`) = expected business error → inline/field with `errorText(error)`; the denial carve-out is `ERR-8`. `true` is a 5xx or no answer at all (a network failure, a timeout) = unexpected → toast/boundary + report (the report mechanics belong to `14-telemetry.md`). With no `Exception` (network, render) there is no code — generic product copy from the dictionary is legitimate there, and only there.
- **ERR-11** — the app declares its map once, beside its routes: `REQUIRED_ACTION_ROUTES = { organization_setup: '/organization/setup', accept_terms: '/terms' }`. `requiredActionRouteOf(source, REQUIRED_ACTION_ROUTES)` of `@turystack/react-i18n` reads `required_actions` from whatever it is handed — the profile, the sign-in response, an error (`isRequiredActionError(error)`, code `REQUIRED_ACTION_CODE` = `access.required_action`) or the list itself (`requiredActionsOf`) — and answers the route of the first pending kind the map holds. It is read in two places and nowhere else: the authenticated layout, after the profile loads (a `<Navigate>` to that route), and the query client's global `onError` (`QueryCache`/`MutationCache` of the app's client), which navigates instead of letting the read paint an error. `access.required_action` is not in `LIBRARY_DENIAL_CODES` and never goes into `denialCodes` (`ERR-8`). The resolving screen's own routes are the ones the API runs while the step is pending.
- **ERR-12** — `errorText.retryAfterOf(error)` (the same `useErrorText()`) answers the sentence — `Try again in 40 seconds.` — or `undefined` when the error carries no wait; it reads `retry_after`, then `retry_at`, then the `Retry-After` header (`retryAfterOf(error)` gives the seconds alone). The form shows it under the root error; the trigger takes it as `disabledReason` and counts down with `useResendCountdown({ resend_available_at: retryAt })` of `@turystack/react-hooks`, waking when it reaches zero. The query client never retries a `429` whose wait is longer than its own ceiling.
- **ERR-L1** — an error coming from the SDK is read through `apiExceptionOf`, which narrows it by shape and answers `undefined` when it carries no exception; an error captured outside the SDK (`catch` in a util, browser API) is `unknown` — narrow (`instanceof Error`, guard) before touching any field; a blind `as Exception` is banned.

### ✅ How to do it

**Scenario 0 — the one place a code becomes words:** `[ERR-9, ARC-ERR-2, ERR-7]`
```tsx
// any surface — every error becomes words through the library's useErrorText
import { useErrorText } from '@turystack/react-i18n'

const errorText = useErrorText()

toast.error(errorText(error))
```

`useErrorText()` is the library's, never a `src/i18n/use-error-text.ts` copied
into each app (`STR-8`, `TXT-L2`): it maps `user.email_already_taken` to
`user.errors.email_already_taken`, a category code (`CONFLICT`) to
`app.errors.conflict`, passes the metadata as ICU values, falls back to
the exception's `message` when the entry is missing or fails to format — never the key —
and carries `reasonOf(verdict)` for `disabledReason`. What stays in the app is
the words, in the namespaces it owns:
```ts
// src/i18n/en/user/index.ts — the user domain's namespace holds its error texts
export default {
  errors: {
    email_already_taken: 'This email is already in use',
    not_found: 'This user no longer exists',
  },
} as const
```
```ts
// src/i18n/en/app/index.ts — the app's own namespace: category codes and the no-code copy
export default {
  errors: {
    conflict: 'This conflicts with the current state. Review it and try again.',
    forbidden: 'You do not have access to this.',
    unexpected: 'Something went wrong. Try again in a moment.',
    unprocessable_entity: 'This cannot be done in its current state.',
  },
} as const
```

**Scenario 1 — form mutation: default `root`, branch only on `code`:** `[ARC-ERR-2, ERR-9, ARC-ERR-6]`
```tsx
// src/features/users/components/user-form/user-form.tsx — the text comes from the dictionary
// by code; the stable code also decides the destination (field vs root)
import { standardSchemaResolver } from '@hookform/resolvers/standard-schema'
import { useForm } from 'react-hook-form'
import type { z } from 'zod'

import { Alert, Button, Form, Input } from '@turystack/react-ui'

import { apiExceptionOf, useErrorText } from '@turystack/react-i18n'
import { useCreateUser } from '@/~sdk/user/create-user'
import { createUserSchema } from '@/~sdk/user/create-user.schema'

import type { UserFormProps } from './user-form.types'

type UserFormValues = z.infer<typeof createUserSchema>

export function UserForm({ onSuccess }: UserFormProps) {
  const errorText = useErrorText()
  const form = useForm<UserFormValues>({
    defaultValues: { email: '', name: '' },
    resolver: standardSchemaResolver(createUserSchema),
  })

  function handleError(error: unknown) {
    // branch on the catalogue code, never on the message
    if (apiExceptionOf(error)?.code === 'user.email_already_taken') {
      form.setError('email', { message: errorText(error) })
      return
    }
    form.setError('root', { message: errorText(error) })
  }

  const mutation = useCreateUser({
    onError: handleError,
    onSuccess,
  })

  function handleSubmit(values: UserFormValues) {
    mutation.mutate({ body: values })
  }

  const submitting = form.formState.isSubmitting || mutation.isPending

  return (
    <>
      {form.formState.errors.root && (
        <Alert variant="destructive">
          <Alert.Description>{form.formState.errors.root.message}</Alert.Description>
        </Alert>
      )}
      <Form onSubmit={form.handleSubmit(handleSubmit)}>
        <Form.Field error={form.formState.errors.name?.message} label="Name">
          <Input {...form.register('name')} />
        </Form.Field>
        <Form.Field error={form.formState.errors.email?.message} label="Email">
          <Input type="email" {...form.register('email')} />
        </Form.Field>
        <Button disabled={submitting} loading={submitting} type="submit">
          Save
        </Button>
      </Form>
    </>
  )
}
```

**Scenario 2 — action outside a form: toast with the translated error:** `[ARC-ERR-2, ERR-9, ARC-ERR-7]`
```tsx
// src/features/invoices/components/invoice-actions/invoice-actions.tsx — custom method already generated
// by the SDK; the error ALWAYS has a visible destination
import { toast } from '@turystack/react-ui'

import { useErrorText } from '@turystack/react-i18n'
import { usePayInvoice } from '@/~sdk/invoice/pay-invoice'

export function useInvoicePay(onSuccess?: () => void) {
  const errorText = useErrorText()

  function handleError(error: unknown) {
    toast.error(errorText(error))
  }

  function handleSuccess() {
    toast.success('Invoice paid.')
    onSuccess?.()
  }

  return usePayInvoice({
    onError: handleError,
    onSuccess: handleSuccess,
  })
}
```

**Scenario 3 — boundary at the root: an unexpected failure never becomes a white screen:** `[ARC-ERR-7, ERR-6, ERR-7]`
```tsx
// src/routes/__root.tsx — mandatory minimum coverage; subtrees with their own
// recovery declare their errorComponent on the parent route
import { createRootRoute, type ErrorComponentProps } from '@tanstack/react-router'

import { Alert, Button } from '@turystack/react-ui'

export const Route = createRootRoute({
  component: RootLayout,
  errorComponent: RootError,
})

function RootError({ reset }: ErrorComponentProps) {
  return (
    <Alert variant="destructive">
      <Alert.Title>Something went wrong</Alert.Title>
      <Alert.Description>
        {/* unexpected error: there is NO Exception here — product copy (from the dictionary) is legitimate */}
        Reload the page or try again.
      </Alert.Description>
      <Alert.Action>
        <Button onClick={reset} variant="outline">
          Try again
        </Button>
      </Alert.Action>
    </Alert>
  )
}
```

**Scenario 4 — failure outside the SDK: visible local reaction, never silence:** `[ARC-ERR-7, ARC-ERR-7, ERR-7]`
```tsx
// src/features/invoices/components/invoice-number/invoice-number.tsx — a browser API fails with no
// Exception: the catch exists BECAUSE there is a local reaction, and the reaction is visible
import { Button, toast } from '@turystack/react-ui'

export function InvoiceNumberCopy({ number }: InvoiceNumberCopyProps) {
  async function handleCopy() {
    try {
      await navigator.clipboard.writeText(number)
      toast.success('Number copied.')
    } catch {
      toast.error('Could not copy the number.')
    }
  }

  return (
    <Button onClick={handleCopy} variant="ghost">
      Copy number
    </Button>
  )
}
```

**Scenario 5 — one list of denial codes, handed to every read:** `[ERR-8, ARC-ERR-6, ERR-9]`
```tsx
// src/support/denial-codes.ts — the project's refusals; the libraries' come with @turystack/react-i18n
export const PROJECT_DENIAL_CODES = [
  'iam.backoffice_role_outside_platform',
  'iam.membership_suspended',
  'iam.organization_suspended',
  'iam.out_of_scope',
  'report.not_in_contract',
] as const
```
```tsx
// layouts/root-layout/root-layout.tsx — `denied` comes before `error` on every read
import { DataOutcomeContext } from '@turystack/react-hooks'
import { useDataOutcomeConfig } from '@turystack/react-i18n'

import { PROJECT_DENIAL_CODES } from '@/support/denial-codes'

export function RootLayout({ children }: RootLayoutProps) {
  const outcomeConfig = useDataOutcomeConfig({ denialCodes: PROJECT_DENIAL_CODES })

  return (
    <DataOutcomeContext value={outcomeConfig}>{children}</DataOutcomeContext>
  )
}
```

`LIBRARY_DENIAL_CODES` already holds `access.forbidden` (the ACL guard's 403)
and the category `FORBIDDEN`; the app adds only its own.

**Scenario 6 — a failure inside the open Confirm stays there:** `[ERR-10, ERR-9]`
```tsx
// src/features/users/components/user-delete/user-delete.tsx — Confirm stays open on a
// rejected onConfirm and shows the rejection's message: the translated text
const errorText = useErrorText()
const removal = useDeleteUser()

async function handleConfirm() {
  try {
    await removal.mutateAsync({ user_id: user.user_id })
  } catch (error) {
    throw new Error(errorText(error))
  }
}

<Confirm
  confirmText="Delete user"
  description={`${user.name} loses access right away. Deleting cannot be undone.`}
  onClose={onClose}
  onConfirm={handleConfirm}
  open={open}
  title="Delete user"
/>
```

### Mobile (Swift · Kotlin)

The generated client throws one typed error; the code is read from it, never
from a status or a message (`ERR-9`, `ARC-ERR-6`):

```swift
// errorText is the app's TuryErrorText (native-i18n), resolved once for the locale
do {
  try await api.users.deleteUser(userId: user.userId)
} catch {
  if case MoldaError.api(let apiError) = error, apiError.code == "user.has_open_orders" {
    confirmation.showsOpenOrders = true // a special reaction branches on the code, never the status
  }
  confirmation.error = errorText(error) // inline: the dialog stays open
}
```
```kotlin
try {
  api.users.deleteUser(userId = user.userId)
} catch (error: ApiException) {
  confirmation.error = errorText(error) // branch on error.code when the code decides; inline
}
```

### ❌ Never do

```tsx
// ❌ [ERR-11] a pending step read as a denial or a toast — the person lands nowhere
useDataOutcomeConfig({ denialCodes: ['access.required_action'] })
toast.error(errorText(error))                       // on access.required_action: navigate to requiredActionRouteOf(error, REQUIRED_ACTION_ROUTES)

// ❌ [ERR-12] a 429 with its wait thrown away
toast.error('Try again later')                      // errorText(error) + errorText.retryAfterOf(error), trigger inert until it ends

// ❌ [ERR-9] a literal at the call site — one language, and a second wording for the code
if (apiExceptionOf(error)?.code === 'user.email_already_taken') {
  form.setError('email', { message: 'Email is already in use.' })
}
form.setError('root', { message: 'Could not save.' })

// ❌ [ERR-9] the catalogue's message rendered straight — the reader's locale never applied
toast.error(apiExceptionOf(error)?.message)

// ❌ [ARC-ERR-6, ARC-ERR-2] the body read by hand — `apiExceptionOf(error)?.code` is the one
// reading, the same for the API's refusal and a library's error
if (error.response?.data.code === 'user.email_already_taken') {
  form.setError('email', { message: errorText(error) })
}

// ❌ [ERR-9] a second translator for codes beside the one useErrorText — two words for one failure
const messages: Record<string, string> = { 'user.not_found': 'User not found' }

// ❌ [ARC-ERR-6] branching on the message — text changes; the stable contract is the code
if (apiExceptionOf(error)?.message.includes('already taken')) {
  form.setError('email', { message: errorText(error) })
}

// ❌ [ARC-ERR-2] error shape invented per endpoint / ad-hoc parse of the body
// (on top of violating 02-sdk: fetch outside the SDK)
const body = (await response.json()) as { error: string }
toast.error(body.error)

// ❌ [ERR-8] denial routed through the generic error path — a retry that fails forever
if (error) {
  return <Alert variant="destructive"><Alert.Action><Button onClick={handleRetry}>Try again</Button></Alert.Action></Alert>
}

// ❌ [ERR-8, ARC-ERR-6] denial detected by status scattered in the component
if (statusOf(error) === 403) {
  return <Unavailable reason={errorText(error)} />
}

// ❌ [ERR-8] denial detected by one code — the ACL guard answers `access.forbidden`,
// a domain answers its own code, so this branch never fires; read the outcome's `denied` (Scenario 5)
if (apiExceptionOf(error)?.code === 'FORBIDDEN') {
  return <Unavailable reason={errorText(error)} />
}

// ❌ [ARC-ERR-7] swallowed catch — the error disappears with no feedback at all
try {
  await mutation.mutateAsync({ body: values })
} catch {}

// ❌ [ARC-ERR-7, ARC-ERR-7] "handling" = only logging — nothing visible to the user
const mutation = useDeleteUser({
  onError: (error) => console.log(error),
})

// ❌ [ERR-L1] blind cast from unknown — outside the SDK nobody guarantees the shape
try {
  await navigator.clipboard.writeText(number)
} catch (error) {
  toast.error((error as Exception).message)
}

// ❌ [ERR-10] the dialog closes and the failure toasts behind it — the person re-opens and re-types
async function handleConfirm() {
  onClose()
  removal.mutate({ user_id: user.user_id }, { onError: (error) => toast.error(errorText(error)) })
}

// ❌ [ERR-8, PRM-5] another organization's record answered as denied — `not_found` is not a denial
const outcomeConfig = useDataOutcomeConfig({ denialCodes: [...PROJECT_DENIAL_CODES, 'user.not_found'] })

// ❌ [ERR-6] app with no boundary at all — __root.tsx with no errorComponent and no
// route in the subtree defining its own: any render error becomes a white screen
export const Route = createRootRoute({
  component: RootLayout,
})
```
