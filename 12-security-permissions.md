# Security & Permissions

**Concept.** Everything that reaches the client is public. Visual permission
shapes the UX; real authorization stays in the backend. And because the client
was never the protection, the choice of *how* it reacts is free to be the useful
one: it **states** the denial instead of erasing it.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · React ·
> @turystack. The split, `XXX-n` versus `XXX-Ln`, and why an `ARC-…` law is
> cited and never restated: `turystack-frontend-pattern` › *How a section is
> written*.

---

**Rules defined here:** `PRM-1` · `PRM-2` · `PRM-3` · `PRM-4` · `PRM-5` ·
`PRM-6` — the law is the *Invariants* table below; every ❌ item cites the id
it violates.

**Retired ids:** `PRM-7` — retired, not renumbered: offline is one law,
`UST-12` in 07-ui-states-and-feedback.md.

## 🌐 Generic pattern (portable — stack-independent)

**PRM-1 — one primitive decides visibility, everywhere.**

A permission check written inline is a check nobody can change centrally: the
day the denial's shape changes — inert instead of hidden, a reason instead of
silence — every inline check has to be found. One primitive means one place.
**[PRM-1]**

**PRM-2 — denial is stated, not erased.**

Without the permission the action stays on screen, inert, carrying its reason;
a denied read surface renders the reason in place of the content. Erasing the
affordance teaches the user the capability does not exist, which is false, and
leaves them with nothing to ask for. This is the law of what is **inside** a
page; the entry that leads to a page follows `PRM-8`. What the record's state
rules out is another matter: canceling a paid invoice is offered to nobody, so
it leaves the surface (`ARC-ERR-9`), while refunding that invoice stays, inert
with its reason, for who lacks the permission. **[PRM-2]**

**PRM-3 — a protected page decides at the route boundary.**

No session → redirect to authentication, carrying the return path so sign-in
lands the person back where they were going (`RTE-7`). A session without the
permission → the denied screen at that address. Deciding inside the page means
protected content renders first; redirecting a permitted-but-unauthorized user
destroys the address they were sent. **[PRM-3]**

**PRM-4 — the reason names the permission, never the data.**

The text says which permission is missing, taken from the product catalogue. It
never quotes the record, the amount or the name behind the wall — a reason that
leaks the content defeats the denial it explains. **[PRM-4]**

**PRM-5 — another organization's record is not found, not denied.**

The backend answers a record outside the caller's organization with
`not_found` (404), exactly as it answers a record that does not exist, so the
response is no oracle for what other tenants hold. The UI keeps that promise:
it renders the not-found state — never the denied surface, never "you do not
have access to this order" — and never probes another way to tell the two
apart. A screen that says "denied" for a foreign id has rebuilt the oracle the
backend removed. **[PRM-5]**

**PRM-6 — a row's actions read that row's verdict.**

Every record of a list carries its `can` verdicts, decided by the backend for
that record. A row menu renders each item from its own row's verdict — gone
when that row's state rules it out, inert with the reason when the plan, a
limit or the person's role does (`ARC-ERR-9`) — so two rows of the same list
can differ. One verdict for the whole list, a per-row fetch to ask, or the rule
re-derived from the row's status are three ways of disagreeing with the
authority that will refuse the write. The menu that carries those items — its
trigger, order and divider — is `TBL-5` in 06-data-surfaces.md. **[PRM-6]**

**PRM-8 — a page is offered to whoever holds one of its permissions.**

The rule is mechanical and leaves nothing to decide per page:

1. The permissions of a page are those of **every** section and action it
   shows, also the ones another page shows too. Only a read that merely fills
   the options of a field stays out.
2. The menu entry, the tab and every link to the page exist for who holds **at
   least one** of them. Who holds none does not see them, and a menu group left
   empty goes with them. The address typed by hand answers with the denied
   screen (`PRM-3`).
3. Inside, every tab, section and action is there. One the person may not use
   states its reason (`PRM-2`, `UST-9`), and a denied section makes no request.
4. What the record's state rules out is there for nobody (`ARC-ERR-9`).

Tying the page to one chosen permission — usually the list's read — leaves
another permission granted and unreachable: a person who may sell and may not
read invoices never finds the sale. So every permission of the audience leads
to at least one page. **[PRM-8]**

### Invariants (the law the gates enforce)

| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| PRM-1 | A conditional action/section uses the `Protected` primitive; no inline check | Same, with native-ui's `TuryProtected` | constitutional | `grit:no-inline-permission-check` | Permission surfaces / ❌ |
| PRM-2 | Inside a page, a denied action stays visible and inert with its reason and a denied surface renders the reason card. Erasing is banned; the page's own entry follows `PRM-8` | Same; a tap on the inert control reveals the reason, and the reason is read with its accessibility label · content description (`UST-8`), never only a hint | constitutional | `test:denial-visible` | Permission surfaces / ❌ |
| PRM-3 | A protected page decides at the route boundary: no session → login with the return path (`RTE-7`); no permission → denied screen | Same, at the root view and at the screen | constitutional | `gate:auth-gate-placement` | Permission surfaces / ❌ |
| PRM-4 | The reason names the missing permission from the catalogue, never the data behind it | Same | constitutional | `manual` | Permission surfaces / ❌ |
| PRM-5 | A record outside the caller's organization is `not_found`: the UI renders the not-found state, never the denied one, and never probes to tell them apart | Same | constitutional | `manual` | Permission surfaces / ❌ |
| PRM-6 | Every list record carries `can`; each row's menu items render from that row's verdict (gone by its state; inert with the reason by plan, limit or role); never one list-wide verdict, a per-row fetch or a rule re-derived from status; the menu's shape is `TBL-5` | Same: the row's menu reads the row's `can` | constitutional | `manual` | Permission surfaces / ❌ |
| PRM-8 | A page, its menu entry, its tab and its links exist for who holds **any one** of the permissions of all its sections and actions, and for nobody else; inside, every part is there and applies `PRM-2`/`UST-9` on its own, and a denied section makes no request; every permission of the audience opens at least one page. The list is `PAGE_PERMISSIONS` in `src/support/page-permissions/page-permissions.constants.ts`: each address with the literal keys of its sections and actions; a page that runs a write asking for a permission is always in it | Same: the tab bar and the screen read the same list, `enum AccessPage` in `Support/AccessPage.swift` · `support/AccessPage.kt`, in both systems. An app that ends the denied read on the device keeps the map `ReadAccess.permissions` (`Support/ReadAccess.swift` · `support/ReadAccess.kt`), the same in both: the path of each read, as the OpenAPI document writes it → the permission of its `@ACL`; a read several permissions open has no row | constitutional | `gate:page-permissions-complete` · `test:permission-opens-page` | Permission surfaces / ❌ |

Ids are stable across versions; a gap is a law that moved to the constitution.

## Governed by the constitution

These laws live in `turystack-architecture-pattern` and are not restated here.
What follows in this section is how the Turystack frontend expresses them.

| ID | Law | How this stack expresses it | Mobile (iOS · Android) |
|---|---|---|---|
| `ARC-SEC-1` | Scope of the authenticated context. | session from `@acme/oauth-clients`, never a UI field | the session from the app's auth module, never a field |
| `ARC-SEC-2` | The backend revalidates; blocked UI is never enforcement. | `Protected` is UX; the `403` remains the protection | `TuryProtected` is experience; the `403` is the protection |
| `ARC-ERR-9` | A block of permission, plan or limit is stated; what the record's state rules out leaves. | `Protected` makes it inert + reason; a denied surface renders react-ui's `Unavailable`; business blocks arrive as `<entity>.can.<verb>` verdicts, read by `offeredActions` and `reasonOf` (07-ui-states-and-feedback.md) | same, with `TuryProtected` and the `can` verdicts |
| `ARC-SEC-10` | Untrusted data neutralized on output. | React escapes text by default; rich HTML only via a dedicated sanitizer | SwiftUI `Text` · Compose `Text` render plain text; rich text only through a sanitizer |
| `ARC-SEC-11` | A credential has a single owner. | `@acme/oauth-clients` is the owner; no app reads storage or a token | the auth module owns the token (Keychain · Keystore) and gives it to `BearerAuthMiddleware` |
| `ARC-SEC-12` | Permission comes from a single backend catalogue. | permission ids from the session/SDK contract, never a string per feature | same |
| `ARC-SEC-7` | Secrets out of bundle, log and telemetry. | `VITE_` is public by construction | the app binary is public: no secret in `Info.plist`, `BuildConfig` or resources |

---

## 🛠️ Project-specific (TypeScript · React · @turystack)

### Public configuration

A `VITE_` prefix means the value ships in the bundle and is public. On native
there is no Expo and no such prefix: every value compiled into the app binary —
`Info.plist`, `BuildConfig`, resources — is public the same way. Validate the configuration at boot, but never put a secret in it. An operation
that requires a secret belongs to the backend and is consumed through the SDK.

### Auth ownership

On the web, one package owns the session: `@acme/oauth-clients`.
It performs the redirect, the PKCE exchange and the refresh, and it exposes
`AuthProvider` and `useSession`. An application wraps its tree and writes
nothing else — no storage access, no token, no callback route of its own.

The tokens are httpOnly cookies, so there is no token in the page to own. What
the page keeps is one non-sensitive value: when the session expires. Reading it
**synchronously at boot** — not in an effect — is what decides the first render,
and it is why a protected screen never flashes a login form and a signed-in
person never sees a redirect they did not ask for.

On the web, signing in happens in one application, `apps/auth`. A web
application that grows its own login form has forked the flow, and the fork will be the one that
misses the next security fix.

The native app signs people in on its own screens and shares nothing of the
web's: no `apps/auth`, no browser, no redirect, no PKCE, no cookie. Its auth
module talks to the API:

1. `POST /api/v1/auth/transactions` starts the sign-in with the app's
   `client_id` and answers a `transaction_id`;
2. every step — password, code, social, sign-up, recovery, invitation — posts to
   the auth endpoints with that `transaction_id`;
3. the last one answers `next_action` with `type: 'session'`: the access token,
   the refresh token and when they expire;
4. `POST /api/v1/auth/session:refresh` rotates them, and signing out always
   sends the refresh token.

Apple and Google sign in through the system's own sheet, and the app posts the
credential it receives. The auth module keeps the tokens in the Keychain or the
Keystore and is their only owner (`ARC-SEC-11`): no screen, log or web view
reads one. The API refuses to finish in a browser a sign-in an app started. A
checkout is still the web's.

### Permission surfaces

`Protected` has two shapes, one per kind of thing being protected — an **action**
you cannot fire, and a **surface** you cannot read.

```tsx
// action → stays on screen, inert, with the reason within reach
<Protected permissionIds={[Permission.ORDER_UPDATE]}>
  {({ loading, reason }) => (
    <Button disabledReason={reason} loading={loading} onClick={handleEdit}>
      Edit order
    </Button>
  )}
</Protected>

// surface → the reason takes the content's place, in the empty state's shape
<Protected
  fallback={
    <Unavailable
      reason="Ask an administrator for the Read reports permission."
      title="You do not have access to these reports"
    />
  }
  permissionIds={[Permission.REPORTS_READ]}
>
  <ReportTable reports={reports} />
</Protected>
```

An action takes the **renderer** form: `Protected` always renders it and hands
it `{ enabled, loading, reason }`. `reason` is set only when the permission is
known to be missing, and it is react-ui's generic component message `protected.denied`;
when the catalogue has the sentence that names the permission (`PRM-4`), use it
instead: `disabledReason={reason && 'Requires the Update orders permission'}`. The control's `disabledReason` does the rest — inert, still reachable by
keyboard, tooltip on hover and focus, announced as its description (`UST-8`).
A plain child with no `fallback` is **removed** when denied, so it is never the
shape for an action. A read surface takes `fallback`: the child is replaced by
`Unavailable` from `@turystack/react-ui` (`UST-9` in
07-ui-states-and-feedback.md) — never `null`, never a plain empty state and
never an app-local copy of the card. A business rule is not a permission: it
arrives as the entity's verdict (`order.can.ship`) and reads through `reasonOf`
(`UST-8`), never through `Protected`.

- Gate each action at its point of use.
- A row action reads its own row's verdict (`PRM-6`): every list record
  carries `can`, so `reasonOf(order.can.cancel)` sits on that row's menu item,
  next to the `Protected` renderer that carries the permission. The record's
  state is read first and may take the item out; of what stays, when both say
  no the permission's reason is shown, because it is the one the person can act
  on first. The menu itself is
  `TBL-5` (Scenario 3 of 06-data-surfaces.md).
- Row action, tab inside a page and section use the same primitive: denied,
  they stay, inert with the reason. The navigation item is the exception: it
  reads the page's list and does not exist for who holds none of it (`PRM-8`).
- A whole route/screen is checked at the router boundary (`PRM-3`): missing
  session redirects to login with the return path (that is authentication, not
  denial — `RTE-7`, and the sign-in brings the person back there); a session
  lacking the permission renders the denied screen at the route, so the address
  keeps working and the reason is on screen.
- Permission loading is an explicit state: `<ProtectedProvider
  loading={profile.isLoading} permissions={profile.data?.permissions ?? []}>`
  (`isLoading`, not `isPending`: a disabled query stays pending forever).
  Unknown is not denied. While `loading`, a guarded node renders nothing —
  neither the child nor its fallback — and a renderer gets `loading: true`,
  `enabled: false` and no `reason`, which goes to the control's own `loading`.
  So the screen never flashes protected content, nor a denial at someone who
  holds the permission. Without `loading`, an empty list means nothing is held.

- Another organization's record (`PRM-5`): `<entity>.not_found` reaches the
  read's `not_found` outcome (`UST-10`) and the screen renders the not-found
  state of `07-ui-states-and-feedback.md`, worded as "this record does not exist
  or is not in this organization" — the same words for a foreign id and a
  deleted one, with the way back to the collection. `not_found` is never added
  to the denial list (`11-error-handling.md`, `ERR-8`).

### Disabled reason on native

A touch screen has no hover, so the inert control reveals its reason on tap
(the tap that would have acted), in the system's popover on iOS or a
persistent plain tooltip on Android (a menu item shows it as its second line
instead), and the reason is folded into the control's
accessibility label · content description with the value "Unavailable", so
VoiceOver and TalkBack read it with the name — never only as a hint, which a
person can switch off (`UST-8`, `ACC-8`). `TST-4` asserts it on both
platforms.

### Offline

Offline is not a permission question, and its law is `UST-12` in
07-ui-states-and-feedback.md: loaded content stays, dated; writes are inert
with `No connection`; nothing is queued or resent automatically. The one
security consequence lives here: what the cache keeps on screen while offline
is what the session was already allowed to read, and an inert write stays
behind its `Protected` gate as well — whichever reason applies is the one
shown. A session that expired while offline still ends at the authenticated
boundary once the network returns (`RTE-7`).

### Untrusted content and data

React escapes text by default. Legitimate rich HTML uses dedicated
sanitization before any API equivalent to `dangerouslySetInnerHTML`.
Telemetry uses code, status, route and low-cardinality dimensions — never a form
payload or a token.

### ❌ Never do

```typescript
// ❌ [ARC-SEC-7] a secret in a public-by-construction variable
const secret = import.meta.env.VITE_STRIPE_SECRET_KEY

// ❌ [ARC-SEC-11] a second owner for the credential
localStorage.setItem('accessTokenCopy', token)

// ❌ [PRM-1, ARC-SEC-12] inline check with a permission string written by hand
permissions.includes('order.update')

// ❌ [ARC-SEC-7] a credential in the console
console.log({ token })
```

- `[ARC-SEC-2]` Calling a privileged provider directly from the client, or treating `<Protected>` as a replacement for the backend's `403`.
- `[PRM-2]` Erasing an action, a tab or a section inside a page because the permission is missing.
- `[PRM-8]` An inert menu entry, or a link, to a page the person holds no permission of; leaving a permission out of the page's list because another page also has it.
- `[ARC-ERR-9]` Showing, inert, an action the record's state rules out (canceling a paid invoice).
- `[PRM-4]` Leaving a control inert with no reason, or with a generic one (`Not available`).
- `[PRM-3]` Redirecting away from a page the session may not read, instead of showing the denied screen.
- `[PRM-4]` Putting the protected data into the reason text.
- `[ARC-SEC-10]` Injecting user HTML without sanitization.
- `[PRM-3]` Rendering protected content while the session is still loading.
- `[PRM-5]` Rendering "You do not have access" for another organization's id, or calling a second endpoint to find out whether it exists.
- `[PRM-6]` Deciding a row menu from one list-wide flag, fetching a verdict per row, or re-deriving `can` from `row.status`.
- `[PRM-2]` A native inert control whose reason no tap or screen reader reaches.
- `[ARC-SEC-11]` A native app that signs in through the web — `apps/auth`, `ASWebAuthenticationSession`, Custom Tabs, a web view — or keeps a token outside the Keychain or the Keystore.
- `[ARC-SEC-11]` A native checkout.
