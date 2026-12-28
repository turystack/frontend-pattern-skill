# Accessibility

**Concept.** Accessibility is not final polish — keyboard, screen reader and focus are part of the contract of every interactive element, in every layer. Half the law is mechanical (a11y lint + axe in component tests); the rest is review judgment about focus and motion.

> **How to read this file.** 🌐 Generic pattern is the portable law; 🛠️
> Project-specific is that same law expressed as code in TypeScript · React ·
> TanStack · @turystack. The split, `XXX-n` versus `XXX-Ln`, and why an
> `ARC-…` law is cited and never restated: `turystack-frontend-pattern` › *How
> a section is written*.

---

**Rules defined here:** `ACC-1` · `ACC-2` · `ACC-3` · `ACC-4` · `ACC-5` ·
`ACC-6` · `ACC-8` · `ACC-7` · `ACC-9` — the law is the *Invariants* table below; every ❌
item cites the id it violates.

## 🌐 Generic pattern (portable — stack-independent)

**ACC-1 — universal accessible name.** Every interactive element has an accessible name: visible text, an associated label or an explicit name — `ariaLabel` on the web, `accessibilityLabel` on iOS, `contentDescription` on Android. An icon-only button with no name does not ship — the name describes the action together with its target ("Delete user", not "Delete"; "Options for Ana Souza", not "Options" repeated down fifty rows). **[ACC-1]**

**ACC-2 — real control, never a clickable container.** Click/keyboard interaction lives in a genuinely semantic control (button, link, menu item) — never a click handler on a `div`/`span`. A real control delivers focus, keyboard and semantics for free; a clickable container delivers none of the three. **[ACC-2]**

**ACC-3 — input with an associated label.** Every input is programmatically associated with a label. A placeholder is not a label: it disappears as you type and a screen reader does not announce it as the field name. **[ACC-3]**

**ACC-4 — focus order is reading order.** The order assistive technology and the keyboard move through a screen follows the order it is read in. On the web positive `tabindex` is banned; on native neither `accessibilitySortPriority` nor `traversalIndex` overrides the system's order. If the order is wrong, the fix is reordering the structure, never hijacking the sequence with a manual index. **[ACC-4]**

**ACC-5 — focus in an overlay: trap, order and restore.** An overlay (modal, sheet, menu) traps focus while open, opens at a predictable point and returns focus to the element that opened it when it closes. The overlay primitive is what implements this — the law in the app is not to fight it. **[ACC-5]**

**ACC-6 — motion respects the system's reduced-motion setting.** Every non-essential animation reduces or turns off when the user asked for less motion in their system — `prefers-reduced-motion` on the web, Reduce Motion on iOS, the animator duration scale (Remove animations) on Android. The app adds no switch of its own that ignores it. **[ACC-6]**

**ACC-8 — an inert control's reason is reachable without a mouse.** A control disabled with a stated reason (`UST-8`) only satisfies the law if the reason reaches everyone: the control stays reachable by assistive technology — focusable on the web (`aria-disabled`, not the `disabled` attribute, which takes no focus and fires no pointer event), still an element VoiceOver · TalkBack land on and announce as unavailable on native —, the reason shows on keyboard focus as well as hover on the web and on a tap on native, and it is read together with the control — the accessible description on the web, part of the accessibility label · content description on native, never only a hint a person may have switched off — and never a visual-only tooltip or a bare `title`. The test is blunt: reaching the control by keyboard or by a screen reader's swipe has to surface the reason. **[ACC-8]**

**ACC-9 — text scales with the reader, and the largest size clips nothing that matters.** Text follows the reader's text-size setting up to the largest size the platform offers — Dynamic Type's accessibility sizes on iOS, the font scale on Android, the browser's text size and 200 % zoom on the web. At that size no value, date, amount or status is cut, ellipsized or overlapped: the row grows, the line wraps, a horizontal arrangement stacks. Truncation stays only for text whose whole version is one tap away (a long name opening its detail). A fixed size or a fixed height around text is the usual cause. A screen is checked at XXL and at the largest size before it ships; one that only works at the default size excludes the people who changed it. This is the screen's law; the component's side — every type token scales, a label wraps — is `turystack-frontend-primitives-pattern` › `AXS-8`. The touch target's size is `RSP-4`'s law. **[ACC-9]**

**ACC-7 — clean axe as the mechanical floor.** A component test of an interactive surface runs axe and passes with no violations. The mechanical floor does not replace ACC-5 (focus is judgment above the lint), but nothing ships below it. **[ACC-7]**

### Invariants (the law the gates enforce)


| ID | Law (one line) | Mobile (iOS · Android) | Class | Gate | Detector (🛠️) |
|---|---|---|---|---|---|
| ACC-1 | Every interactive element has an accessible name; icon-only demands an explicit name | Same: `accessibilityLabel` · `contentDescription`, required on icon-only controls | constitutional | `test:axe-clean` | Scenarios 1, 3 / ❌ |
| ACC-2 | Click/keyboard live in a real control (button, link, menu item); never `div`/`span` with a handler | Same: a `Button`, never `onTapGesture` · `clickable` on a plain view | constitutional | `biome:a11y` | Scenario 1 / ❌ |
| ACC-3 | Every input programmatically associated with a label; a placeholder is not a label | Same: the field's label is its accessibility label; a placeholder is not | constitutional | `biome:a11y` | Scenario 2 / ❌ |
| ACC-4 | Positive `tabindex` banned; focus order = reading order | Same: no `accessibilitySortPriority` · `traversalIndex` overriding the system's order | constitutional | `biome:a11y` | ❌ |
| ACC-5 | An overlay traps focus, opens at a predictable point and restores to the trigger on close | Same for a custom overlay; the system sheet already does it | constitutional | `manual` | Scenario 3 / ❌ |
| ACC-6 | Non-essential motion respects the system setting (`prefers-reduced-motion`) | Same: Reduce Motion (`accessibilityReduceMotion`) · the animator duration scale | constitutional | `manual` | ❌ |
| ACC-8 | The reason of an inert control is reachable by keyboard and screen reader and read with it (accessible description) | Same: the control stays an accessibility element announced unavailable; a tap opens the reason; the reason is read with its label · content description, never only as a hint | constitutional | `test:denial-visible` | ❌ (law in 07-ui-states-and-feedback.md) |
| ACC-9 | Text scales with the reader's setting; at the largest size (200 % on the web) no value, date, amount or status is clipped, ellipsized or overlapped; truncation only where the whole text is one tap away; checked at XXL and the largest size | Same at Dynamic Type's accessibility sizes · the largest font scale: rows grow, lines wrap, rows stack; previews and UI tests at `.xxLarge` and `.accessibility5` · font scale 2.0 | constitutional | `manual` | Scenario 4 / ❌ |
| ACC-7 | An interactive surface passes axe clean in a component test | Same in a UI test: the accessibility audit (`performAccessibilityAudit` · Compose accessibility checks) is clean | constitutional | `test:axe-clean` | (mechanics in 13-testing.md) |

---

## 🛠️ Project-specific (TypeScript · React · TanStack · @turystack)

> Code that implements the rules above in this stack. **Swapping stacks rewrites only this part.** Each block inherits the id of the rule it demonstrates.
>
> **⚠️ Comments in the examples are didactic** — they explain the rule being demonstrated. **Never copy a comment into the code**: feature, route and screen code carries none, and doc comments live only on reusable code (`STR-12`).

**Mechanisms per rule:**

- **ACC-1** — the primary source of the accessible name is the control's **visible text** (`<Button>Edit</Button>`, `leftSection` + label). An icon-only control (`size="icon-*"`) needs the explicit name: wrap it with `Tooltip content="…"` (the visible affordance) and name it with `Button`'s `ariaLabel` (`<Button ariaLabel="Edit order" size="icon-sm"><Pencil /></Button>`) — never ship an icon-only button with no name. Icons (`lucide-react`) inside a primitive are decorative — the name comes from the text/Tooltip, never from the icon.
- **ACC-2** — composing the react-ui inventory (`Button variant="ghost"`, `DropdownMenu.Item`, `Tabs`) delivers semantics, focus and keyboard for free. A clickable `div` is a double violation: of ACC-2 and of the composition law (raw HTML where a primitive exists — see 03-components-client-state.md).
- **ACC-3** — `Form.Field` with `name` + `label` wires `htmlFor` to the registered input automatically (see 05-forms.md); a field outside a form uses an explicit `Label htmlFor`. Placeholder copy has its own law in 09-content-i18n.md.
- **ACC-1** (native) — native-ui's icon-only controls take a required label (`TuryIconButton(label:)`) that becomes `accessibilityLabel` · `contentDescription`; a decorative image is hidden from assistive technology.
- **ACC-4** — Biome's a11y domain (`@turystack/frontend-config`) flags positive `tabindex`; the fix is always to reorder the JSX. Native: reorder the views; `.accessibilitySortPriority` · `Modifier.semantics { traversalIndex }` stay out of app code.
- **ACC-5** — react-ui's `Modal`, `Sheet`, `DropdownMenu` and `Popover` already implement trap + restore (Radix underneath). In the app: dismissible always through those primitives, never a positioned `div`; zero manual focus management (`document.querySelector(...).focus()`, competing `autoFocus`) on top of the primitive.
- **ACC-6** — animation lives inside the primitives' `tv()`, and every motion has a `motion-reduce:` counterpart. Native: an app animation reads `@Environment(\.accessibilityReduceMotion)` · the system's animator scale and drops to a cross-fade or none. A product consumes react-ui's motion as it ships; a project primitive in `src/ui/` or `packages/web-ui` carries the counterpart in its own `tv()` (skill `frontend-primitives-pattern`).
- **ACC-8** — `<Button disabledReason={blockedReason}>`, and the same prop on every react-ui control that can be blocked (the list is in 07-ui-states-and-feedback.md). The control keeps `aria-disabled` and its place in the tab order, refuses activation, opens the tooltip on hover **and** on focus (Escape closes it), and points `aria-describedby` at the reason, so a screen reader hears it on focus. If the reason appears while the control holds focus, focus stays put. Never a `title` attribute, never `<Tooltip>` around a `disabled` control: `disabled` takes it out of the tab order. A blockable control that lacks `disabledReason` is a gap to close in the lib (see 03-components-client-state.md).
- **ACC-8** (native) — native-ui controls take `disabledReason`, keep their tap to open the reason (`TuryDisabledReasonPopover` · a persistent plain tooltip; a menu item shows it as its second line) and fold it into the accessibility label with the value "Unavailable"; never `.disabled(true)`, which VoiceOver skips the reason of.
- **ACC-9** — on the web, react-ui sizes text in `rem` from the tokens and rows by content, so the browser's text size scales them; a fixed `height` around text in a project primitive is the defect, and a screen is checked at 200 % text zoom. On native, text uses the system's text styles (`.font(.body)` · `MaterialTheme.typography`), never a fixed point size, and a row with a value beside a label switches to stacked under `dynamicTypeSize.isAccessibilitySize` · a large `fontScale` (`ViewThatFits` where it fits). Every screen's preview runs at `.xxLarge` and `.accessibility5` · `fontScale = 2f`, and the UI test renders the screen at the largest size and checks that each value is fully visible.
- **ACC-7** — the component test renders the surface and runs axe with no violations; setup, scope and tooling in 13-testing.md.

### ✅ How to do it

**Scenario 1 — actions with an accessible name, in real controls:** `[ACC-1, ACC-2]`
```tsx
import { Button, DropdownMenu } from '@turystack/react-ui'
import { Ellipsis, Pencil, Trash2 } from 'lucide-react'

// user-row-actions.types.ts holds the contract: UserRowActionsProps = { user: User; onEdit: () => void; onRemove: () => void }
import type { UserRowActionsProps } from './user-row-actions.types'

export function UserRowActions({ onEdit, onRemove, user }: UserRowActionsProps) {
  return (
    <DropdownMenu>
      {/* icon-only ⋯: the explicit name says what and for whom */}
      <DropdownMenu.Trigger asChild>
        <Button ariaLabel={`Options for ${user.name}`} size="icon-sm" variant="ghost">
          <Ellipsis />
        </Button>
      </DropdownMenu.Trigger>
      {/* menu items are real controls — focus, keyboard and semantics for free */}
      <DropdownMenu.Content>
        <DropdownMenu.Item onClick={onEdit}>
          <Pencil />
          Edit
        </DropdownMenu.Item>
        <DropdownMenu.Separator />
        <DropdownMenu.Item onClick={onRemove} variant="destructive">
          <Trash2 />
          Delete
        </DropdownMenu.Item>
      </DropdownMenu.Content>
    </DropdownMenu>
  )
}
```

**Scenario 2 — input always wired to a label via `Form.Field`:** `[ACC-3]`
```tsx
// inside an RHF+Zod form (full contract in 05-forms.md)
<Form onSubmit={form.handleSubmit(handleSubmit)}>
  {/* Form.Field wires htmlFor="email" to the registered input — programmatic label */}
  <Form.Field
    error={form.formState.errors.email?.message}
    label="Email"
    name="email"
  >
    <Input type="email" {...form.register('email')} />
  </Form.Field>
</Form>
```

**Scenario 3 — overlay with focus handled by the primitive:** `[ACC-5, ACC-1]`
```tsx
import { useDisclosure } from '@turystack/react-hooks'
import { Button, Modal } from '@turystack/react-ui'

export function UserInviteModal() {
  const invite = useDisclosure()

  return (
    <>
      <Button onClick={invite.on}>Invite user</Button>
      {/* Modal traps focus while open and returns it to the trigger on close —
          zero manual focus management in the app */}
      <Modal onChange={invite.off} open={invite.value}>
        <Modal.Content>
          <Modal.Header closable>
            <Modal.Header.Title>Invite user</Modal.Header.Title>
          </Modal.Header>
          <Modal.Body>
            <UserInviteForm onSuccess={invite.off} />
          </Modal.Body>
        </Modal.Content>
      </Modal>
    </>
  )
}
```

**Scenario 4 — text that scales, checked at the largest size:** `[ACC-9]`
```swift
// system text styles; the row stacks when the reader's size needs it
struct OrderRow: View {
  let order: Order
  @Environment(\.dynamicTypeSize) private var size

  var body: some View {
    let layout = size.isAccessibilitySize ? AnyLayout(VStackLayout(alignment: .leading)) : AnyLayout(HStackLayout())
    layout {
      Text(order.customerName).font(.body)
      Spacer(minLength: 0)
      TuryFormatterText(kind: .money, value: order.total)
    }
  }
}

#Preview("XXL") { OrderRow(order: .fixture).dynamicTypeSize(.xxLarge) }
#Preview("AX5") { OrderRow(order: .fixture).dynamicTypeSize(.accessibility5) }
```
```kotlin
// typography from the theme, never a fixed sp; previewed at 2.0 font scale
@Preview(fontScale = 2f)
@Composable
fun OrderRowLargestPreview() = OrderRow(order = Order.fixture)
```

### ❌ Never do

```tsx
// ❌ [ACC-2] clickable container — no semantics, no keyboard, no focus
<div onClick={handleOpen}>View details</div>

// ❌ [ACC-1] icon-only button with no accessible name
<Button size="icon-sm" variant="ghost">
  <Trash2 />
</Button>

// ❌ [ACC-3] placeholder playing the role of a label — input with no associated label
<Input placeholder="Email" {...form.register('email')} />

// ❌ [ACC-4] positive tabindex hijacks focus order — reorder the JSX
<Input tabIndex={2} {...form.register('name')} />

// ❌ [ACC-5] manual focus management on top of the primitive (Modal already does trap/restore)
useEffect(() => {
  document.querySelector<HTMLInputElement>('#email')?.focus()
}, [opened])

// ❌ [ACC-5] homemade overlay with no trap/restore instead of Modal/Sheet
{opened && <div>{children}</div>}

// ❌ [ACC-1] native: an icon-only button with no label — VoiceOver reads "button"
Button { share() } label: { Image(systemName: "square.and.arrow.up") }

// ❌ [ACC-4] native: the reading order rewritten by hand
.accessibilitySortPriority(10)

// ❌ [ACC-8] native: a blocked control taken out of reach — no tap, no reason, nothing announced
Button("Ship order") { ship() }.disabled(true)

// ❌ [ACC-9] a fixed height around a value — at the largest text size the amount is cut
<Flex style={{ height: 40 }}><Typography truncate>{formatMoney(invoice.total)}</Typography></Flex>
Text(invoice.total).font(.system(size: 15)).lineLimit(1) // a fixed size ignores Dynamic Type

// ❌ [ACC-6] motion with no reduced-motion counterpart in an app-local primitive's tv()
const styles = tv({
  slots: {
    root: 't:animate-bounce',
  },
})
// should carry t:motion-reduce:animate-none alongside
```
```swift
// ❌ [ACC-9] a fixed point size and a fixed height — clipped at the reader's size
Text(order.customerName).font(.system(size: 15)).frame(height: 20).lineLimit(1)
```
```kotlin
// ❌ [ACC-9] a hard-coded sp with one line — the largest font scale cuts it
Text(order.customerName, fontSize = 15.sp, maxLines = 1, modifier = Modifier.height(20.dp))
```
