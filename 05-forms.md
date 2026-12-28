# Forms

**Concept.** A form is a business component: it validates with the Zod schema from `~sdk`, submits through the generated mutation and emits success to the parent. The form knows fields and errors; navigation, flow reset and the destination of the result belong to whoever mounts it.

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

**Rules defined here:** `FRM-1` · `FRM-2` · `FRM-3` · `FRM-4` · `FRM-5` · `FRM-6` · `FRM-7` · `FRM-8` · `FRM-9` · `FRM-10` · `FRM-11` · `FRM-12` · `FRM-13` · `FRM-14` · `FRM-15` · `FRM-16` · `FRM-L1` · `FRM-L2` — the law itself is the *Invariants* table below; every ❌ item cites the id it violates.

---

## 🌐 Generic pattern (portable — stack-independent)

**FRM-1 — schema and types come from the API contract.** A form that maps an endpoint validates with the schema imported from the generated SDK — `postAuthSignUpSchema.omit({ transaction_id: true }).extend({ … })`, where the `.extend` holds only what exists in the form alone (a password confirmation, an accepted-terms box). Redeclaring the shape by hand — a `z.object(` in a component, a hand-written interface for an API payload — is banned. The form values are typed by **inference** (`z.infer`), never by a manual type. A rule the SDK schema lacks is fixed at its origin, the contract's field schema, not rewritten in the form. `packages/web-ui` has no SDK: its forms validate each field with the `@turystack/fields` schema the contract is built from (`PersonNameSchema`, `PasswordSchema`). **[FRM-1]**

**FRM-2 — a form is a feature piece, never inline in the route.** A form lives
in the app's `src/features/{feature}/components/{entity}-{name}-form/`, or in
`packages/web-ui` when it is a piece of the user's account several apps render the
same way (`UserNameSetting`, `UserPasswordSetting`). Routes orchestrate; they do
not render fields nor instantiate form state. A form carries domain meaning, so
it never lives in an app's `src/ui/` primitives. **[FRM-2]**

**FRM-3 — one component owns the form instance.** A single form-state instance per form, created in a single component. A form with multiple sections shares the instance through context (provider), never by prop-drilling `register`/`control`. **[FRM-3]**

**FRM-4 — create/edit is ONE component.** A domain form is a single one, with `mode="create" | "edit"` — never duplicated `CreateXForm` + `EditXForm`. Conditionals only on the fields whose presence differs between the SDK's create/update schemas. **[FRM-4]**

**FRM-5 — initial values go in at construction.** `defaultValues` is passed straight into the form's creation; never synced afterwards through an effect (post-mount `reset`) nor wrapped in memoization without a measured expensive computation. Async data → the form only mounts once the data exists. **[FRM-5]**

**FRM-6 — submission only through the generated mutation.** The submit calls the SDK's mutation hook; a manual `fetch`/HTTP client inside a form is banned. The hook already handles auth, error normalization and cache invalidation. **[FRM-6]**

**FRM-7 — submit gated while in flight.** The submit button disables while the form **or** the mutation is in flight: `formState.isSubmitting || mutation.isPending`. **[FRM-7]**

**FRM-8 — field name = schema key.** No remapping at the field layer: if the API expects `price_in_cents`, the field is `price_in_cents` — the schema's spelling reaches `register` untouched. **[FRM-8]**

**FRM-9 — form-wide server error above the form.** An error that affects the whole form renders **above** the form element; a field error sits next to the field. A form-wide error never shows up after the fields or in the footer. **[FRM-9]**

**FRM-10 — success belongs to the parent.** The form exposes `onSuccess?: (result) => void` and calls it when the mutation completes. Flow reset, navigation and the destination toast belong to whoever mounts it; a form never imports navigation. **[FRM-10]**

**FRM-11 — API error: text by `code`, branch only on `code`.** Default path: a form-wide error with the error's translated text — the dictionary's entry for the error's code (`ERR-9`). Branch on `apiExceptionOf(error)?.code` only for a non-default reaction (targeting a specific field, changing the flow) — never on the message. Never a literal written in the form for an API error. Full contract in 11-error-handling.md. **[FRM-11]**

**FRM-12 — every field shows what to type, and does not recite its rule.** Every field has a placeholder: an example of the format, never the label repeated (`ana@empresa.com.br`, not `Email`). A rule is carried by the **control** before it is words: a mask, a stepper with its limits, a strength meter for a password, a slug normalized as it is typed, the availability of a unique name (`COM-10`). What the control cannot carry is said by the error, when the person errs, in a sentence that states the rule. A line under the field that recites the validation (`Up to 80 characters`, `Lowercase letters and hyphens`) is noise on every field for the one time it matters: `Form.Field description` is only for a **consequence** the person cannot see and would regret (`Shared links stop working`). A field that is a concept of the product — a workspace's mode, a role and its permissions, how long an invitation lasts — carries a `tooltip`. All of it comes from the app's dictionary, in every locale it ships. The gate proves the placeholder; whether a description recites a rule or states a consequence stays review. **[FRM-12]**

**FRM-13 — a dirty form guards every way out.** A form inside something the person can leave — a sheet, a modal, an edit page — asks before discarding what they typed, on **every** exit: the close button, Escape, a click outside, the browser's back and a route change on the web; on native, the swipe that dismisses a sheet and the back gesture or button, which are blocked while the form is dirty and turned into the same question. A pristine form, or one that just saved, leaves without asking. An exit the guard does not cover is the one the person takes. **[FRM-13]**

**FRM-14 — the keyboard never hides the field or the action, and it is the right keyboard.** Each field asks for the keyboard of its content — e-mail, number, decimal, phone, URL, one-time code — and for the autofill it can take (e-mail, new password, one-time code), so a code from SMS and a saved password arrive without typing. The return key moves to the next field and submits on the last. On touch screens the focused field scrolls into view above the keyboard, and a footer call to action rides above the keyboard while it is open (and above the home indicator when it is not, `RTE-8`) — a submit the keyboard covers is a form that cannot be sent. On the web the same law is the input's `inputMode` and `autoComplete`, and Enter submits the form. **[FRM-14]**

**FRM-15 — "none" is a choice the person sees, never an empty field.** Where a field may hold no value on purpose — free, no limit, no fee, no end date — a switch says so by name (`Free`, `No limit`). On, the field and what depends on it leave the screen and the form sends the contract's `null` or zero; off, the field comes back with what it held, and is required. An instruction to leave the field blank asks the person to learn a code, and a blank left by distraction reads the same as the decision. **[FRM-15]**

**FRM-16 — a long form keeps a draft.** What takes minutes to type is not lost to a reload, a closed tab or an expired session: the form keeps it on the device, under a key the address carries. The key is born with the first change and dies on submit or discard, so a link without it opens an empty form and two tabs hold two drafts. **Use it** where a form creates something in several sections, or in more than about eight fields. **Do not** in a short dialog, in an edit (the record may have changed under the draft), in sign-in, payment or a code, nor where what costs to redo is not the text (files do not come back). A restored form says so and offers to start over; the draft belongs to one person in one organization, expires, and is erased on submit, on discard and at sign-out; a secret, a card or a file is never in it, and personal data the form can ask for again stays out. It does not replace the question before leaving (`FRM-13`): leaving without saving erases it. **[FRM-16]**

**FRM-L1 — spread a compatible field.** When the field's contract matches the input primitive, spread it (`{...form.register('name')}` / `{...field}`); never repeat `name`/`onChange`/`onBlur`/`value` by hand. Unwrap manually only when the component's contract requires value normalization. **[FRM-L1]**

**FRM-L2 — client-side validation is composed onto the SDK schema, never written beside it.** The generated schema carries only what OpenAPI can express, so a body the API rejects for a blank name still submits from the browser. The form closes that gap by composing `@turystack/fields` **on top of** the SDK schema — `schema.extend({...})` for a stronger field or a client-only one (`passwordConfirmation`, terms acceptance) — a client-only field is still a field a human types, so it is still a field schema, plus the cross-field refinements. Replacing the SDK schema with a hand-written one is still `FRM-1`. A form with no endpoint at all — a local filter — validates entirely with `@turystack/fields`. **[FRM-L2]**

> Two neighboring laws apply to every form and live in their own sections: fields and layout compose the design system's form primitives, never raw HTML — consumption law in 03-components-client-state.md; a field the backend constrains to be unique is not validated by the form but by its own `{Entity}{Field}Input`, which owns the contract's availability read — law in `COM-10`, and the form's part of it is mapping the verdict to `setError`/`clearErrors` and adding `checking` to the `FRM-7` gate.

### Invariants (the law the gates enforce)


| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| FRM-1 | Form schema and types come from `~sdk` (`.omit`/`.extend` only for what exists in the form alone); values by `z.infer`; `z.object(` in features/, ui/, layouts/ or `packages/web-ui` banned — there, per field from `@turystack/fields` | The draft's type is the generated request type; checked with native-molda's `Validation.safeParse` (the Zod twin) | constitutional | `gate:no-hand-written-form-schema` | Scenario 1 / ❌ |
| FRM-2 | Form lives in `features/{feature}/components/{entity}-{name}-form/`, or in `packages/web-ui` when it is a shared account piece; never inline in a route, never in the app's `ui/` | Same: `Features/<Subject>/Components/<Entity><Name>Form`, or `packages/mobile-ui` for a shared account piece | constitutional | `manual` | Scenario 2 / ❌ |
| FRM-3 | One component owns `useForm`; multi-section via `FormProvider`, never prop-drilling `register`/`control` | One screen model owns the draft; a section receives bindings, never a copy | constitutional | `manual` | Scenario 3 |
| FRM-4 | Create/edit = one component with `mode`; conditional only on a field that differs between schemas | Same | constitutional | `manual` | Scenario 1 / ❌ |
| FRM-5 | `defaultValues` straight into construction; no `useEffect`+`reset`, no `useMemo` | The draft starts from the loaded value when the model is made; nothing re-fills it over what the person typed | constitutional | `grit:no-reset-effect` | Scenario 1 / ❌ |
| FRM-6 | Submission only through the SDK's generated mutation; never `fetch` | Submission only through the generated mutation (`Mutation.perform`), run by the screen | constitutional | `gate:no-fetch-outside-client` | Scenario 1 / ❌ |
| FRM-7 | Submit disabled while `isSubmitting \|\| isPending` | Same | constitutional | `manual` | Scenario 1 / ❌ |
| FRM-8 | Field name = SDK schema key; no remapping | Field name = the generated property; issues read by its path (`issues(for: "name")` · `issuesFor("name")`) | constitutional | `manual` | Scenario 1 / ❌ |
| FRM-9 | Form-wide error above the `<Form>`; field error next to the field | Same | constitutional | `manual` | Scenario 1 / ❌ |
| FRM-10 | Success emitted to the parent via `onSuccess?`; the form never navigates | Success goes to the screen through an `async` event; the form never navigates | constitutional | `grit:no-navigate-in-form` | Scenarios 1–2 / ❌ |
| FRM-11 | API error shown as its translated text (`errorText`, `ERR-9`); branch only on `apiExceptionOf(error)?.code` | Same: native-i18n's text for `ApiError.code` · `ApiException.code`; branch only on the code | constitutional | `grit:no-branch-on-message` | Scenario 1 / ❌ |
| FRM-12 | Every field has a placeholder showing the format (never the label); the rule lives in the control and, when broken, in the error — never recited under the field; a description only for a consequence, a tooltip for a product concept; all from i18n | Same | constitutional | `gate:field-placeholder` · `manual` | Scenario 1 / ❌ |
| FRM-13 | A dirty form in a dismissible container asks before every exit (close, Escape, outside click, back, route change); a pristine or just-saved form leaves freely | Same, and the sheet's swipe-to-dismiss and the back gesture are blocked while dirty and ask the same question (`interactiveDismissDisabled` · `BackHandler`) | constitutional | `manual` | Mechanisms / ❌ |
| FRM-14 | Each field asks for its keyboard and autofill (`inputMode`, `autoComplete`); return moves to the next field and submits on the last; the focused field and the footer action stay above the keyboard | Same: `keyboardType` · `textContentType` · `KeyboardOptions`; the focused field and the footer action ride above the keyboard (`safeAreaInset` · `imePadding`) | constitutional | `manual` | Scenario 1 / ❌ |
| FRM-15 | A field that may hold nothing on purpose has a named switch (`Free`, `No limit`); on, the field leaves the screen and the contract's empty value is sent; never `leave it blank for…` | Same, with `TurySwitch` | constitutional | `gate:none-is-a-switch` · `manual` | Mechanisms / ❌ |
| FRM-16 | A long creation form keeps a draft on the device under a key in the address: per person and organization, expiring, erased on submit, discard and sign-out, never a secret, a card or a file; the restored form says so and offers to start over; never in a short dialog, an edit, sign-in or payment | Same: kept by the app, its key in the navigation state | constitutional | `manual` | Mechanisms / ❌ |
| FRM-L1 | Spread of a compatible RHF field; manual wiring banned | web only (React Hook Form) | stack lint | `manual` | Scenario 1 / ❌ |
| FRM-L2 | Client-side rules composed onto the SDK schema with `@turystack/fields`; never a parallel hand-written schema | Client rules added on top of the generated validation; never a parallel validator | stack lint | `manual` | Scenario 4 / ❌ |

---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated. **Never copy a comment into real code**: feature, route and screen code carries none, and doc comments live only on reusable code (`STR-12`).

**Mechanisms per rule:**

- **FRM-1** — the generator writes a Zod schema per operation a form fills, in `<operation>.schema` (`createUserSchema`, `updateUserSchema`); resolver = `standardSchemaResolver(schema)` from `@hookform/resolvers/standard-schema`; values = `z.infer<typeof schema>`. A schema missing after `api:generate` = **backend blocker** (see 02-sdk.md). A form with no endpoint (e.g. a purely local filter) may have its own Zod — an API payload, never.
- **FRM-1** (sign-up) — `const signUpFormSchema = postAuthSignUpSchema.omit({ transaction_id: true }).extend({ password_confirmation: RequiredStringSchema() })`; the `transaction_id` is the flow's, not the user's, and the confirmation exists only in the form.
- **FRM-2** — the `src/features/users/components/user-form/` folder with
  `user-form.tsx`, `user-form.types.ts` (`STR-9`); the route imports
  `@/features/users/components/user-form/user-form`. A form knows the domain → feature (or `packages/web-ui` for a
  shared account piece), never the app's `src/ui/`.
- **FRM-12** — `<Form.Field label={t('password.label')}>` around `<PasswordInput placeholder={t('password.placeholder')} showStrength … />`: the meter is the rule, the error is its sentence; `description` and `tooltip` only in the two cases of the law. The keys exist in every locale file.
- **FRM-15** — a react-ui `Switch` beside the field's label, its state in the form (`is_free`), and the submit maps it to the contract (`price: values.is_free ? null : values.price`); the field renders under `!isFree` and keeps its value in the form, so turning the switch off brings it back.
- **FRM-16** — `useFormDraft` of `@turystack/react-ui`, in the component that owns `useForm`: `const draft = useFormDraft({ draftKey, form, name: 'event', omit: ['document', 'photos'], onDraftKeyChange, scope: [userId, organizationId] })`. The route owns the key like any search param (`draft`, optional) and writes it with `replace: true`; the leave guard compares the path, so the key changing never asks. It restores with `keepDefaultValues`, so the form is dirty and `FRM-13` holds. `draft.restored` shows one line with `draft.discard` behind `Start over`; `draft.clear()` runs after the write succeeds, before `onSuccess`, and in the `onProceed` of `useUnsaved`; `clearFormDrafts()` runs at sign-out. Raise `version` when the values change shape; `enabled: mode === 'create'` where one form does both. This restore is the one `reset` after mount `FRM-5` allows, and it is the hook's.
- **FRM-3** — the owner renders `<FormProvider {...form}>`; each section consumes it with `useFormContext<Values>()`.
- **FRM-4** — `mode` discriminates the props (`{ mode: 'edit'; userId: string }`), picks schema and mutation; a create-only field renders under `props.mode === 'create'`.
- **FRM-5** — edit with async data: the parent only mounts the form once the query has resolved (Skeleton before that — see 07-ui-states-and-feedback.md); the form is born with `defaultValues` ready.
- **FRM-6** — the SDK's mutation hooks (`useCreateUser`, `useUpdateUser`; a custom method comes generated too: `usePayInvoice`, never a manual URL). What a write makes stale is declared in the config (02-sdk.md).
- **FRM-7** — `const submitting = form.formState.isSubmitting || mutation.isPending`; `<Button disabled={submitting} loading={submitting} type="submit">`. A form with a uniqueness-checked field adds that field's `checking` status to the same expression (`COM-10`) — otherwise the user submits before the verdict lands.
- **FRM-8** — `register` uses the schema's exact key; format conversion happens in the input primitive (`CurrencyInput`, `MaskInput`…), never by renaming the field.
- **FRM-9** — `<Alert variant="destructive">` with `errors.root.message` **before** the `<Form>`; field error via the `error` prop of `Form.Field`.
- **FRM-10** — `onSuccess?.(result)` inside the mutation's `onSuccess`; the route turns it into `navigate` (see 04-routes-app-shell.md). A form never imports `useNavigate`/`Route`.
- **FRM-11** — every API error body is the `Exception` model `{ status_code, code, message, ...metadata }` with a stable snake_case `code` — a key from the exceptions catalogue (`order.not_found`), which is a namespace of its own and not a model field. Default: `form.setError('root', { message: errorText(error) })`, with `errorText` from the app's `useErrorText()`; branch on `apiExceptionOf(error)?.code` (`@turystack/react-i18n`) only for a non-default reaction (`setError('email', …)`). Full contract in 11-error-handling.md.
- **FRM-L1** — `<Input {...form.register('name')} />`; `Controller` only when the primitive requires a controlled value, and even then `<Select {...field} />` spreading the field.
- **FRM-L2** — `createUserSchema.extend({ document: CpfSchema(), passwordConfirmation: RequiredStringSchema() }).superRefine(MatchFieldRefine('password', 'passwordConfirmation'))`; the resolver keeps taking one schema. Client-side messages resolve from `FieldIssueCode` through the app's own table — that is **not** `FRM-11`, which governs the message the **server** sent and forbids rewriting it. A validation error that never reached the API has no server message to preserve.
- **Composition** — fields use `Form` / `Form.Field` / `Form.FieldSet` from `@turystack/react-ui`: `label`, `description` and `error` are props of `Form.Field`; never raw `<form>`/`<label>` (see 03-components-client-state.md).
- **Actions of a long form** — a page form that scrolls puts them in `FloatingBar` from `@turystack/react-ui`, the last child **inside** the `<Form>`: Cancel in `leftSection`, `<Button type="submit">` in `rightSection`. The fields scroll behind it and a focused one stops above it (`FRM-14`); it goes after the cards, never inside a `Card`, which would hold it. A form that fits without scrolling keeps its plain footer.
- **FRM-13** — a Sheet/Modal/edit page with a form wires `useUnsaved` fed by `form.formState.isDirty`; the hook covers the container's close, Escape, the outside click, the browser's `beforeunload` and the router's navigation block. On native the screen passes the draft's dirty flag to the sheet (`interactiveDismissDisabled(dirty)` · a `BackHandler(enabled = dirty)` and the sheet's `confirmValueChange`), and every blocked exit opens the same discard question.
- **FRM-14** — `<Input autoComplete="email" inputMode="email" />`, `<Input autoComplete="one-time-code" inputMode="numeric" />` for a code typed in one field, `<PasswordInput autoComplete="new-password" />` on sign-up and `current-password` on sign-in. A react-ui input that cannot take the hint its content needs is a gap to report to the library, never a raw `<input>` beside it (`COM-5`). On native the field primitives take `keyboardType`/`textContentType` (iOS) and `KeyboardOptions(keyboardType, imeAction)` (Android); the footer action is placed in `safeAreaInset(edge: .bottom)` · with `imePadding()`, so it moves with the keyboard.

### ✅ How to do it

**Scenario 1 — single create/edit form with `mode`:** `[FRM-1, FRM-4, FRM-5, FRM-6, FRM-7, FRM-8, FRM-9, FRM-10, FRM-11, FRM-12, FRM-14, FRM-L1]`

```ts
// src/features/users/components/user-form/user-form.types.ts
import type { z } from 'zod'

import type { createUserSchema } from '@/~sdk/user/create-user.schema'
import type { User } from '@/~sdk/types/user'

// values inferred from the ~sdk schema — never a hand-written interface
export type UserFormValues = z.infer<typeof createUserSchema>

// the contract has its own file; mode discriminates the props
export type UserFormProps = {
  defaultValues?: Partial<UserFormValues>
  onCancel?: () => void
  onSuccess?: (user: User) => void
} & ({ mode: 'create' } | { mode: 'edit'; userId: string })
```

```tsx
// src/features/users/components/user-form/user-form.tsx
import { standardSchemaResolver } from '@hookform/resolvers/standard-schema'
import { Alert, Button, Flex, Form, Input, PasswordInput } from '@turystack/react-ui'
import { useForm } from 'react-hook-form'

import { apiExceptionOf, useErrorText } from '@turystack/react-i18n'
import { useTranslations } from 'use-intl'

import { useCreateUser } from '@/~sdk/user/create-user'
import { useUpdateUser } from '@/~sdk/user/update-user'
import { createUserSchema } from '@/~sdk/user/create-user.schema'
import { updateUserSchema } from '@/~sdk/user/update-user.schema'
import type { User } from '@/~sdk/types/user'


import type { UserFormProps, UserFormValues } from './user-form.types'

export function UserForm(props: UserFormProps) {
  const { defaultValues, onCancel, onSuccess } = props

  const t = useTranslations('users.form')
  const errorText = useErrorText()
  const form = useForm<UserFormValues>({
    // defaultValues straight into construction — no useEffect+reset, no useMemo
    defaultValues: {
      email: defaultValues?.email ?? '',
      name: defaultValues?.name ?? '',
      password: '',
    },
    // schema from ~sdk; the mode picks create vs update
    resolver: standardSchemaResolver(
      props.mode === 'create' ? createUserSchema : updateUserSchema,
    ),
  })

  function handleSuccess(user: User) {
    // the form only emits; flow reset and navigation belong to the parent
    onSuccess?.(user)
  }

  function handleError(error: unknown) {
    // the code's translated text; branch only on the code (see 11-error-handling.md)
    if (apiExceptionOf(error)?.code === 'user.email_already_taken') {
      form.setError('email', { message: errorText(error) })
      return
    }
    form.setError('root', { message: errorText(error) })
  }

  // generated mutations only; hooks always at the top — the mode branch
  // happens in the handler, never in the hook call (see 03-components-client-state.md)
  const createUser = useCreateUser({
    onError: handleError,
    onSuccess: handleSuccess,
  })
  const updateUser = useUpdateUser({
    onError: handleError,
    onSuccess: handleSuccess,
  })

  function handleSubmit(values: UserFormValues) {
    if (props.mode === 'create') {
      createUser.mutate({ body: values })
      return
    }
    updateUser.mutate({ body: values, user_id: props.userId })
  }

  // in-flight gate — form OR mutation
  const submitting =
    form.formState.isSubmitting || createUser.isPending || updateUser.isPending
  const rootError = form.formState.errors.root

  return (
    <>
      {rootError && (
        // form-wide error ABOVE the <Form>; a field error stays in the Form.Field
        <Alert variant="destructive">
          <Alert.Content>
            <Alert.Description>{rootError.message}</Alert.Description>
          </Alert.Content>
        </Alert>
      )}
      <Form onSubmit={form.handleSubmit(handleSubmit)}>
        <Form.Field
          error={form.formState.errors.name?.message}
          label={{ content: t('name.label'), required: true }}
          name="name"
        >
          {/* register spread with the schema's exact key; the format, not the label */}
          <Input
            id="name"
            placeholder={t('name.placeholder')}
            {...form.register('name')}
          />
        </Form.Field>

        <Form.Field
          error={form.formState.errors.email?.message}
          label={{ content: t('email.label'), required: true }}
          name="email"
        >
          {/* the e-mail keyboard and its autofill */}
          <Input
            autoComplete="email"
            id="email"
            inputMode="email"
            placeholder={t('email.placeholder')}
            type="email"
            {...form.register('email')}
          />
        </Form.Field>

        {props.mode === 'create' && (
          // conditional only on a field that differs between createUserSchema and updateUserSchema
          // the strength meter carries the rule; the error says it when broken
          <Form.Field
            error={form.formState.errors.password?.message}
            label={{ content: t('password.label'), required: true }}
            name="password"
          >
            <PasswordInput
              id="password"
              placeholder={t('password.placeholder')}
              showStrength
              {...form.register('password')}
            />
          </Form.Field>
        )}

        <Flex gap="sm" justify="end">
          <Button onClick={onCancel} type="button" variant="ghost">
            {t('cancel')}
          </Button>
          <Button disabled={submitting} loading={submitting} type="submit">
            {t('save')}
          </Button>
        </Flex>
      </Form>
    </>
  )
}
```

**Scenario 2 — the route mounts the form and owns navigation:** `[FRM-2, FRM-10]`
```tsx
// src/routes/_app/users/new.tsx — the page shell (Page, breadcrumbs) is in 04-routes-app-shell.md
import { createFileRoute } from '@tanstack/react-router'

import { UserForm } from '@/features/users/components/user-form/user-form'
import type { User } from '@/~sdk/types/user'

export const Route = createFileRoute('/_app/users/new')({
  component: NewUserPage,
})

function NewUserPage() {
  const navigate = Route.useNavigate()

  function handleCancel() {
    navigate({ to: '/users' })
  }

  function handleSuccess(user: User) {
    // the form emitted; the route decides the destination
    navigate({ params: { userId: user.user_id }, to: '/users/$userId' })
  }

  // the route has no useForm and no fields — it only orchestrates
  return <UserForm mode="create" onCancel={handleCancel} onSuccess={handleSuccess} />
}
```

**Scenario 3 — multi-section form via `FormProvider`:** `[FRM-1, FRM-3]`
```tsx
// src/features/organizations/components/organization-form/organization-form.tsx — the single owner of the instance
import { standardSchemaResolver } from '@hookform/resolvers/standard-schema'
import { Form } from '@turystack/react-ui'
import { FormProvider, useForm } from 'react-hook-form'

import { createOrganizationSchema } from '@/~sdk/organization/create-organization.schema'

// OrganizationFormValues = z.infer<typeof createOrganizationSchema>, in the types file
import type {
  OrganizationFormProps,
  OrganizationFormValues,
} from './organization-form.types'

export function OrganizationForm({ onSuccess }: OrganizationFormProps) {
  const form = useForm<OrganizationFormValues>({
    defaultValues: { city: '', legal_name: '', trade_name: '' },
    resolver: standardSchemaResolver(createOrganizationSchema),
  })

  return (
    // there is a single instance; sections consume it by context, never by prop-drilling
    <FormProvider {...form}>
      <Form onSubmit={form.handleSubmit(handleSubmit)}>
        <OrganizationIdentitySection />
        <OrganizationAddressSection />
        ...
      </Form>
    </FormProvider>
  )
}
```
```tsx
// src/features/organizations/components/organization-form/organization-address-section.tsx
import { Form, Input } from '@turystack/react-ui'
import { useFormContext } from 'react-hook-form'

import type { OrganizationFormValues } from './organization-form.types'

export function OrganizationAddressSection() {
  const form = useFormContext<OrganizationFormValues>()

  return (
    <Form.FieldSet legend="Address">
      <Form.Field
        error={form.formState.errors.city?.message}
        label={{ content: 'City', required: true }}
        name="city"
      >
        <Input
          id="city"
          placeholder="São Paulo"
          {...form.register('city')}
        />
      </Form.Field>
    </Form.FieldSet>
  )
}
```

**Scenario 4 — the SDK schema strengthened for the browser:** `[FRM-1, FRM-L2, FRM-8, FRM-9]`

```tsx
import {
  MatchFieldRefine,
  MustAcceptSchema,
  PasswordSchema,
  RequiredStringSchema,
} from '@turystack/fields'
import { CpfSchema } from '@turystack/fields/br'
import { standardSchemaResolver } from '@hookform/resolvers/standard-schema'
import { z } from 'zod'

import { createUserSchema } from '~sdk'

// the payload shape still comes from the SDK — this composes onto it,
// it does not redeclare it
const formSchema = createUserSchema
  .extend({
    // OpenAPI cannot express a CPF check digit, so the browser would
    // otherwise post an invalid document and learn about it from a 422
    document: CpfSchema(),
    password: PasswordSchema(),
    // client-only: never leaves the browser, so it has no SDK counterpart
    acceptedTerms: MustAcceptSchema(),
    // still a field a human types, so it is still a field schema —
    // z.string() accepts '   ' and reports `too_small` instead of `required`
    passwordConfirmation: RequiredStringSchema(),
  })
  .superRefine(MatchFieldRefine('password', 'passwordConfirmation'))

type Values = z.infer<typeof formSchema>

const form = useForm<Values>({ resolver: standardSchemaResolver(formSchema) })

// the error sits next to its field — MatchFieldRefine reports on
// passwordConfirmation, not on the form root
<Form.Field error={form.formState.errors.passwordConfirmation?.message} label={t('password_confirmation.label')}>
  <PasswordInput placeholder={t('password_confirmation.placeholder')} {...form.register('passwordConfirmation')} />
</Form.Field>
```

The submit sends only what the endpoint declares: strip the client-only keys
(`passwordConfirmation`, `acceptedTerms`) at the mutation call, never by making
the form's shape diverge from the SDK's.

### ❌ Never do

```tsx
// ❌ [FRM-1] redeclaring the schema the ~sdk already exports
const createUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1),
})

// ❌ [FRM-L2] hand-rolled field rules in a form — each one has a case it misses
name: z.string().min(1)        // '   ' submits; use RequiredStringSchema()
price: z.coerce.number()       // '' becomes 0; use MoneySchema()
birth_date: z.coerce.date()     // the day moves in a negative-offset zone; use DateOnlySchema()
document: z.string().length(11) // 111.111.111-11 passes; use CpfSchema()

// ❌ [FRM-L2] a second schema beside the SDK's instead of composing onto it
const clientSchema = z.object({ ...everythingAgain })  // use createUserSchema.extend({...})

// ❌ [FRM-L2] matching a validation message instead of its code
if (error.message.includes('Too small')) { /* breaks on the next zod release */ }

// ❌ [FRM-1] a hand-written z.object( in a feature component — the SDK's schema exists (signUpSchema)
const signUpSchema = z.object({ email: z.email(), password: z.string() })

// ❌ [FRM-12] no placeholder, or a placeholder that repeats the label
<Input {...form.register('email')} />
<Input placeholder="Email" {...form.register('email')} />

// ❌ [FRM-12] the validation recited under the field — the control and the error carry it
<Form.Field description="Up to 80 characters" label={t('name.label')}>…</Form.Field>

// ❌ [FRM-15] a code to learn — the switch "No limit" says it, and the field leaves the screen
<Form.Field description="Leave it blank for no limit" label={t('limit.label')}>…</Form.Field>

// ❌ [FRM-1] hand-written interface for API form values — the type is inferred from the schema
interface UserFormValues {
  email: string
  name: string
}

// ❌ [FRM-2] useForm inside the route file — a route orchestrates, it does not render fields
function UsersNewPage() {
  const form = useForm<UserFormValues>({ resolver: standardSchemaResolver(createUserSchema) })
  return <Form onSubmit={form.handleSubmit(handleSubmit)}>...</Form>
}

// ❌ [FRM-4] one component per mode — duplication that drifts apart
export function CreateUserForm() { ... }
export function EditUserForm() { ... }

// ❌ [FRM-5] defaultValues synced through an effect
useEffect(() => {
  form.reset(user)
}, [user])

// ❌ [FRM-5] useMemo just to stabilize simple defaultValues
const defaultValues = useMemo(() => ({ name: user.name }), [user])

// ❌ [FRM-6] manual fetch in the submit — the generated mutation is the only door
function handleSubmit(values: UserFormValues) {
  fetch('/api/users', { body: JSON.stringify(values), method: 'POST' })
}

// ❌ [FRM-8] remapping the field name — the API expects price_in_cents
<Input {...form.register('price')} />

// ❌ [FRM-10] a form navigating on its own — success belongs to the parent
const navigate = useNavigate()
const createUser = useCreateUser({
  onSuccess: () => navigate({ to: '/users' }),
})

// ❌ [FRM-11] a literal in the form for an API error — the code's text lives in the dictionary
if (apiExceptionOf(error)?.code === 'user.email_already_taken') {
  form.setError('email', { message: 'This email is already in use.' })
}

// ❌ [FRM-L1] manual wiring where the spread does the job
<Input
  name="name"
  onBlur={() => form.trigger('name')}
  onChange={(event) => form.setValue('name', event.target.value)}
  value={form.watch('name')}
/>

// ❌ [FRM-13] the guard wired to the close button only — Escape, the outside click
// and the back button still throw away what was typed
<Sheet onChange={handleClose} open={open}>…</Sheet> // handleClose asks; nothing else does

// ❌ [FRM-13] native: a sheet with a dirty draft that a swipe down discards in silence
.sheet(isPresented: $editing) { OrderForm(model: model) } // no interactiveDismissDisabled(model.dirty)

// ❌ [FRM-16] a draft by hand — no owner, no expiry, the password in plain text, two tabs over one key
useEffect(() => localStorage.setItem('event-form', JSON.stringify(form.watch())))

// ❌ [FRM-14] a code field with the full keyboard and no autofill — the SMS code has to be typed
<Input placeholder="123456" {...form.register('code')} />

// ❌ [FRM-14] native: the submit pinned to the bottom with no keyboard inset — the keyboard covers it

// ❌ [FRM-7, FRM-9] submit with no in-flight gate and a form-wide error after the fields
<Form onSubmit={form.handleSubmit(handleSubmit)}>
  ...
  {rootError && <Alert variant="destructive">...</Alert>}
  <Button type="submit">Save</Button>
</Form>
```
