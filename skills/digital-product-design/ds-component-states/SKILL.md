---
name: ds-component-states
description: Defines, specifies and audits component interaction and data states — enabled, hover, focus, pressed, dragged, selected, disabled, read-only, error, loading, empty — as a state matrix with tokens, combinations, behaviour and WCAG checks. Use whenever someone asks for a state matrix, hover/focus/disabled styles, "what states does this component need", focus ring design, state layers, error or loading states for a component, or reviews a component that only has a default look.
---

# Component states

Material 3: "States show the interaction status of a component or UI element." Missing states are
the most common gap between a design file and shippable UI, and several of them carry accessibility
obligations. Produce a state matrix for every interactive component.

## State vocabulary

| State | Meaning (sources: Material 3, Carbon) |
|---|---|
| Enabled | Default, interactive styling. |
| Hover | Cursor pauses over the element. Pointer only; low-emphasis. Only one hover at a time. |
| Focus | Element highlighted via keyboard or voice; needs a visible focus indicator. Only one focus at a time. |
| Pressed | User-initiated tap/click via cursor, keyboard or voice; high-emphasis. |
| Dragged | Element being moved. |
| Selected / activated / on | Persistent choice (chip, tab, checkbox). Combines with hover/focus. |
| Disabled | Not interactive: cannot be focused, dragged or pressed, does not react to hover (M3). Carbon: not focusable, not read by screen readers. |
| Read-only | Value visible and focusable/readable but not editable (Carbon distinguishes it from disabled). |
| Error / invalid | Input fails validation; needs text, not colour alone. |
| Loading / busy, Empty, Skeleton | Data states for containers and async actions. |

Not every component inherits every state: Material says hover and focus belong to action, selection
and input components, not whole containers like app bars or dialogs — the actionable children get them.

## Method

1. **List states per component** using the vocabulary; mark which are interaction states (transient)
   and which are data/validation states (persistent).
2. **Define allowed combinations.** Hover can combine with focused, selected, activated or pressed
   (M3); selected+focus, error+focus, error+hover are common. Write out each valid combination;
   mark impossible ones (disabled+hover).
3. **Choose a systematic visual method.** Material uses *state layers*: a semi-transparent overlay in
   the content ("on") colour with a fixed opacity per state — hover 8%, focus 10%, pressed 10%,
   dragged 16% — and 38% for disabled. Alternatives: dedicated tokens per state
   (`color.background.brand.hovered`, `.pressed`), as Atlassian and Primer (rest/hover/active) do.
   Pick one method system-wide and express it as tokens.
4. **Specify the focus indicator** explicitly: shape, thickness, offset, colour token. WCAG 2.4.7
   requires a visible keyboard focus indicator; WCAG 1.4.11 requires visual information that
   identifies components *and their states* to reach 3:1 against adjacent colours (inactive/disabled
   components are exempt). Test the ring on every surface colour, including dark mode.
5. **Do not rely on colour alone** for error, selected or required (WCAG 1.4.1); add icon, text,
   weight or shape.
6. **Write behaviour per state:** trigger event, transition/motion, what assistive tech announces
   (`aria-disabled`, `aria-invalid`, `aria-pressed`, `aria-busy`), and keyboard behaviour.
7. **Challenge disabled states.** GOV.UK: "Disabled buttons have poor contrast and can confuse some
   users, so avoid them if possible." Prefer enabled + validation message, or explain why unavailable.
   Material: if a FAB's action is unavailable, the FAB should not appear.
8. **Build and test** every state in the workshop (Storybook) and in Figma variants (ds-component-variants).

## Output template — state matrix

```markdown
# <Component> — state matrix   (variant: <name>)

| State | Container | Label/icon | Border/focus ring | Token(s) | Trigger | A11y attribute / announcement | Notes |
|---|---|---|---|---|---|---|---|
| Enabled | | | | | – | | |
| Hover | | | | | pointer over | – | pointer only |
| Focus (keyboard) | | | ring 2px, offset 2px | color.border.focused | Tab | – | ≥3:1 vs adjacent |
| Pressed | | | | | mousedown / Space / Enter | aria-pressed (toggles) | |
| Selected | | | | | | aria-selected / aria-checked | not colour-only |
| Disabled | | | | | – | disabled / aria-disabled | consider avoiding |
| Error | | | | | validation | aria-invalid + message id | icon + text |
| Loading | | | | | async start | aria-busy | keep width stable |

## Valid combinations
- Selected + Hover, Selected + Focus, Error + Focus …
## Not applicable / impossible
- Disabled + Hover/Focus/Pressed
## Contrast checks
| State | Foreground | Background/adjacent | Ratio | Pass (4.5:1 text, 3:1 non-text) |
```

## Review checklist

- [ ] Every interactive state is defined; none left to engineering guesswork.
- [ ] Focus indicator is visible, specified, and ≥3:1 against adjacent colours in all themes.
- [ ] State changes that convey meaning meet 3:1 (non-text) / 4.5:1 (text) and are not colour-only.
- [ ] Disabled vs read-only distinction is deliberate; disabled use is justified.
- [ ] Combination rules are listed, including impossible ones.
- [ ] Each state maps to tokens (or a state-layer rule), not one-off hex values.
- [ ] Announcements and ARIA attributes are listed per state.

## Common mistakes

- Designing hover but not focus, or removing the browser focus outline without a replacement.
- Using reduced opacity for disabled text and then also for read-only fields that must stay readable.
- Error shown only by a red border.
- Hover-dependent information on touch devices.
- Loading states that change button width and shift layout.

## Related skills

ui-accessibility, ds-component-variants, ds-component-specifications, ds-design-tokens, ds-theming,
ux-interaction-design, ui-color-theory.
