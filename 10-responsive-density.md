# Responsive & Density

**Concept.** The surface decides the width it is built for. A management app — back office, CRM, admin, console — is a desktop tool: designed for a wide window, fluid above it, and never morphed into a phone layout, because the phone is the native app. A public surface — landing, checkout, public profile or share page, auth — is reached from any device, so it is responsive and built mobile-first. Either way breakpoints come from tokens, text scales with the reader's setting (`ACC-9`), and density is a decision: the container (Confirm, Modal, Sheet, route) is sized by the content, not by habit.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · React ·
> TanStack · @turystack. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-frontend-pattern` › *How
> a section is written*.

---

**Rules defined here:** `RSP-1` · `RSP-2` · `RSP-3` · `RSP-4` · `RSP-5` ·
`RSP-L1` — the law is the *Invariants* table below; every ❌ item cites the id
it violates.

**Retired ids:** `RSP-6` — retired, not renumbered: text that scales with the
reader is one law, `ACC-9` in 08-accessibility.md.

## 🌐 Generic pattern (portable — stack-independent)

**RSP-1 — the surface decides the width: management is desktop-only, public is mobile-first.** A management web app (back office, CRM, admin, console) is designed for a window of at least 1280 px and is fluid above it: no layout morphing by width, no phone variant, no "mobile mode" — the person on a phone uses the native app. A public web surface (landing page, checkout, public profile or share page, the auth pages) is responsive and built mobile-first: the narrow layout is the base and width is progressive enhancement. The project declares which of its surfaces are public; everything else is management. Making a management screen "responsive" spends effort on a layout nobody is meant to use, and doubles every screen's states; building a public page desktop-first forgets the phone that most of its visitors hold. **[RSP-1]**

**RSP-2 — breakpoint by token, never raw px.** Every breakpoint comes from the design system tokens. A media query with an invented px value (`min-width: 900px`) creates a phantom breakpoint no other component knows about — the layout breaks at different points across screens. **[RSP-2]**

**RSP-3 — wide content defines its own overflow.** Every wide surface (table, toolbar, card grid) explicitly declares what happens when it is wider than its container. A table never squeezes or stacks: every column declares its width and truncation, the table's container scrolls horizontally, and the identity column (the record's name) stays pinned so a scrolled row still says whose it is. A fixed px width that overflows the page is banned — what scrolls is the content's container, never the page. **[RSP-3]**

**RSP-4 — touch target respects the minimum.** Every interactive target on a screen keeps the design system's minimum touch area — 44 × 44 pt on iOS, 48 × 48 dp on Android, and the token minimum on the web, never under 24 × 24 px and read as 44 px on a public surface because it is touched on a phone — even when the visible icon is small. Shrinking the hit area to "make it fit" is banned. The one exception is a system control whose own height is smaller — the 32 pt segmented control — which keeps the system's, declared in its contract (`AXS-7`). This is the screen's side; the primitive that guarantees the area by construction is `turystack-frontend-primitives-pattern` › `AXS-7`, and a screen keeps it by composing the primitive instead of drawing its own tappable. **[RSP-4]**

**RSP-5 — container sized by density.** The container of an interaction is chosen by the weight of the content: confirmation → confirmation dialog; short form → modal; detail/vertical column → sheet; dense multi-section editing → dedicated route. Dense content squeezed into a small container (or a lone field lost in a giant one) is a violation. **[RSP-5]**

### Invariants (the law the gates enforce)

| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| RSP-1 | Management web apps are desktop-only (≥ 1280 px, fluid above, no morphing, no phone variant); public surfaces (declared by the project) are responsive and mobile-first | The native app is the phone: phone first, the size class (`horizontalSizeClass` · `WindowSizeClass`) is enhancement | constitutional | `manual` | Scenario 1 / ❌ |
| RSP-2 | Breakpoints only from design system tokens; raw px in a media query is banned | Size classes only; no raw point or dp thresholds | constitutional | `grit:no-raw-breakpoint` | ❌ |
| RSP-3 | Wide content declares its overflow: a table's columns declare width + truncation, its container scrolls horizontally, the identity column stays pinned; no fixed width past the page | Same: wide content scrolls inside its container; no fixed width past the screen | constitutional | `manual` | Scenario 2 / ❌ |
| RSP-4 | Touch target keeps the design system minimum — web token minimum, never under 24 × 24 px, 44 px on a public surface; the hit area never shrinks; the primitive side is `AXS-7` | Same: 44 × 44 pt (iOS) · 48 × 48 dp (Android) at least, except a system control whose own height is smaller (the 32 pt segmented control — `AXS-7`) | constitutional | `manual` | Scenario 2 / ❌ |
| RSP-5 | Container chosen by density: Confirm → Modal → Sheet → dedicated route | Same ruler: confirm → sheet → pushed screen | constitutional | `manual` | Scenario 3 / ❌ (ruler applied in 06-data-surfaces.md) |
| RSP-L1 | `useIsMobile` never in a management app; on a public surface only for a structural switch CSS cannot express — visual variation stays in the primitives' CSS | web only | stack lint | `manual` | Scenario 1 / ❌ |

---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated. **Never copy a comment into the code**: feature, route and screen code carries none, and doc comments live only on reusable code (`STR-12`).

**Mechanisms per rule:**

- **RSP-1** — the project lists its public surfaces where the apps are declared: an app (or a route group) is public or management, never both. A management app (`apps/console`, `apps/backoffice`) composes the `@turystack/react-ui` inventory as it ships and adds no width logic of its own: no `useIsMobile`, no `max-*` override, no "card list on small screens". A public app or route group (`apps/auth`, a landing, a checkout, a share page) is laid out from the narrow width up with react-ui's own props; a primitive it has in `src/ui/`, because the person asked for one, starts from a narrow-base `tv()` and widens with a token prefix — never a wide base with a `max-*` override.
- **RSP-2** — the only legal breakpoints are the Tailwind preset tokens (`sm:`/`md:`/`lg:`…) inside `tv()` (lib or `src/ui/`) and the single breakpoint encapsulated by `useIsMobile`. An arbitrary `min-[900px]:`, loose `@media` in CSS and manual `window.matchMedia` are banned.
- **RSP-3** — `Table`: every column declares `width` + truncation and the table container scrolls horizontally (the column law is in 06-data-surfaces.md); the identity column takes `sticky: 'left'` and the actions column `sticky: 'right'` with `fixedWidth`; toolbar: `Flex wrap="wrap"` declares where the filters go when they outgrow the row; page: max width via `Container`, never a fixed width. There is no `className`/`style` in the app — if a react-ui primitive does not behave the way you need, solve it with what react-ui has and tell the person what is missing (`turystack-harness` › `HRN-27`) — never a change to react-ui, never a workaround.
- **RSP-4** — touch target = use the primitives' sizes: even `Button`'s `size="icon-sm"` keeps the design system's minimum hit area. A raw clickable icon is a double violation — of RSP-4 and of name/semantics (see 08-accessibility.md). On native, native-ui's controls keep 44 pt · 48 dp; a custom tappable view adds `.contentShape` + a 44 pt frame · `Modifier.minimumInteractiveComponentSize()`.
- **RSP-5** — the density ruler in this stack: `Confirm` to confirm a destructive action; `Modal` for a short form (up to ~2 fields/1 section); `Sheet side="right"` for a record detail/vertical column; a dedicated route for dense multi-section editing. The ruler applied to tables and detail sheets is in 06-data-surfaces.md.
- **RSP-L1** — in a management app, `useIsMobile` does not appear (`RSP-1`). On a public surface, `useIsMobile` (`@turystack/react-ui`) comes in **only** when the switch is structural — a different component tree per viewport (the checkout's order summary as a side column vs a collapsible block above the form). Gap, padding, direction, columns: the primitives' CSS handles it, and CSS neither re-renders nor flickers on resize.

### ✅ How to do it

**Scenario 1 — management stays one tree; a public surface switches structure with `useIsMobile`:** `[RSP-1, RSP-L1]`
```tsx
// apps/backoffice — management: one toolbar for every width; the table scrolls
export function UsersFilters({ value, onChange }: UsersFiltersProps) {
  {/* desktop-only: no viewport branch, no phone variant */}
  return <UsersToolbar onChange={onChange} value={value} />
}
```
```tsx
// apps/store — a public checkout route, declared public by the project
import { useIsMobile } from '@turystack/react-ui'

// checkout-summary.types.ts holds the contract
import type { CheckoutSummaryProps } from './checkout-summary.types'

export function CheckoutSummary({ cart }: CheckoutSummaryProps) {
  const mobile = useIsMobile()

  {/* public and mobile-first: a different tree per viewport — what CSS cannot express */}
  if (mobile) {
    return <CartSummaryCollapsible cart={cart} />
  }

  return <CartSummaryColumn cart={cart} />
}
```

**Scenario 2 — wide content with a declared overflow:** `[RSP-3, RSP-4]`
```tsx
const actionsColumn = useRowActionsColumn<User>((user) => <UserRowActions user={user} />)
const columns: TableColumns<User> = [
  {/* every column declares width; the Table container scrolls horizontally
      and the identity column stays pinned — the page never overflows (column law in 06-data-surfaces.md) */}
  { key: 'name', label: 'Name', selector: (user) => user.name, sticky: 'left', width: 220 },
  { key: 'email', label: 'Email', selector: (user) => user.email, width: 260 },
  // the row actions: the one "Options" column (useRowActionsColumn), pinned
  // right, the "…" centred — minimum hit area guaranteed by the primitive
  actionsColumn,
]

return (
  <Flex direction="column" gap="md">
    {/* the toolbar declares where its filters go when they outgrow the row */}
    <Flex gap="sm" wrap="wrap">
      <UsersToolbar onChange={handleSearchChange} value={search} />
    </Flex>
    <Table columns={columns} itemKey="user_id" items={users.data.data} />
  </Flex>
)
```

**Scenario 3 — container chosen by density:** `[RSP-5]`
```tsx
{/* destructive confirmation → Confirm; the copy states the consequence */}
<Confirm
  confirmText="Remove user"
  description={`${user.name} loses access to this organization right away. This cannot be undone.`}
  onClose={removeDisclosure.off}
  onConfirm={handleRemove}
  open={removeDisclosure.value}
  title="Remove user"
/>

{/* record detail (vertical reading column) → side Sheet, opened from the address:
    the row navigates to ?resourceId=…, closing navigates it away — in the
    app this Sheet lives inside the {Entity}DeepLink (04-routes-app-shell.md, Scenario 5) */}
<Sheet onChange={handleDetailChange} open={search.resourceId === userId} side="right">
  <Sheet.Header closable>
    <Sheet.Title>User details</Sheet.Title>
  </Sheet.Header>
  <Sheet.Body>
    <UserDetail userId={userId} />
  </Sheet.Body>
</Sheet>

{/* dense multi-section editing → dedicated route, never an overlay */}
<Button asChild variant="outline">
  <Link params={{ userId }} to="/users/$userId/edit">
    Edit user
  </Link>
</Button>
```

### ❌ Never do

```tsx
// ❌ [RSP-1, RSP-L1] a management app morphing for a phone — the phone is the native app
const mobile = useIsMobile()
if (mobile) {
  return <UsersFiltersSheet onChange={onChange} value={value} />
}

// ❌ [RSP-1] a "card list on small screens" in a back-office table — a second layout nobody is meant to use
return mobile ? <UserCards users={users} /> : <Table columns={columns} items={users} />

// ❌ [RSP-3] fixed px width in an app-local primitive — overflows any smaller window
const styles = tv({
  slots: {
    root: 't:w-[960px] t:p-4',
  },
})

// ❌ [RSP-3] a wide table with no pinned identity — scrolled right, the row no longer says whose it is
{ key: 'name', label: 'Name', selector: (user) => user.name, width: 220 }

// ❌ [RSP-2] phantom breakpoint with raw px instead of the design system token
const styles = tv({
  slots: {
    root: 't:min-[900px]:flex-row',
  },
})

// ❌ [RSP-1] a public page built desktop-first: wide base "fixed" for narrow with max-*
const styles = tv({
  slots: {
    root: 't:flex-row t:max-md:flex-col',
  },
})

// ❌ [RSP-L1] viewport hook for a purely visual variation — that is primitive CSS
const mobile = useIsMobile()
return <Flex gap={mobile ? 'sm' : 'lg'}>{children}</Flex>

// ❌ [RSP-2] re-implementing the breakpoint by hand — useIsMobile already encapsulates the token
const [narrow, setNarrow] = useState(window.matchMedia('(max-width: 900px)').matches)

// ❌ [RSP-4] shrunken hit area: raw clickable icon (also violates 08-accessibility.md)
<Trash2 onClick={handleRemove} size={16} />

// ❌ [RSP-5] dense multi-section editing squeezed into a Modal — density asks for a dedicated route
<Modal onChange={close} open={opened}>
  <Modal.Content>
    <Modal.Body>
      <OrderFullEditForm orderId={orderId} />
    </Modal.Body>
  </Modal.Content>
</Modal>
```
