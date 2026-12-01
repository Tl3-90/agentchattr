---
name: ui-microinteractions
description: Design or review microinteractions — small single-purpose moments like toggles, likes, pull-to-refresh, inline validation, copy-to-clipboard, button loading states, swipe actions and notifications — using the trigger / rules / feedback / loops & modes model. Use when asked to "add delight", "design the like button", spec component states and feedback, "what happens when I tap this", inline form validation behavior, or undo/confirmation toasts.
---

# UI Microinteractions

A microinteraction is a trigger–feedback pair around one small task: the trigger is a user action or a system condition, and the feedback is a narrowly targeted, usually visual change near the trigger (NN/g). They carry system status, prevent errors and express brand. A button with no feedback is not a microinteraction — it's a gap.

## Method

1. **Name the single purpose.** One microinteraction = one job (toggle a setting, save an item, confirm a copy). If it needs several steps, it's a flow — use UX flow skills instead.
2. **Define the four parts** (Saffer's model, as summarized by IxDF):
   - **Trigger** — user (tap, click, swipe, keyboard, voice) or system (a condition is met: new message, upload finished). User triggers must look interactive and be reachable by keyboard.
   - **Rules** — what happens and in what order; constraints; edge cases (offline, error, double-tap, permission denied).
   - **Feedback** — how the user learns the rule ran: visual first, plus text/state for assistive tech; haptic or sound as optional reinforcement. Place feedback close to the trigger.
   - **Loops & modes** — does it repeat, change over time, or behave differently after the first time (e.g., hints shown only to new users)? Avoid hidden modes; if a mode exists, show it.
3. **Design every state**: idle/enabled, hover, focus, pressed, loading/in-progress, success, error, disabled, selected (NN/g button states + loading/selected). Each must be visually distinct and accessible: component states ≥ 3:1 non-text contrast, focus visible (WCAG 1.4.11, 2.4.7).
4. **Time it.** Feedback starts within 0.1 s of the action; simple feedback animation about 100 ms (NN/g: Material's switch combines thumb move, color change and halo in ~100 ms). Over ~1 s of waiting → show progress; long waits → determinate progress where possible.
5. **Support error prevention and recovery.** Prefer undo over confirmation for reversible actions (e.g., "Task completed · Undo" toast, as NN/g's Asana example shows); use inline validation after the user leaves a field, not on every keystroke.
6. **Make it accessible.** Status changes announced to screen readers (e.g., `aria-live="polite"` region or role="status" for toasts; `aria-pressed`/`aria-checked` for toggles); don't convey state with color alone; motion respects `prefers-reduced-motion`; toasts with actions stay long enough or until dismissed (timing in `ui-accessibility`).
7. **Keep delight proportional.** Brand flourishes (a celebratory animation) only on infrequent, meaningful moments and never blocking the next action; frequent interactions get subtle, fast feedback (Apple HIG: avoid motion on frequent interactions).
8. **Spec it** in a table developers can implement and QA can test.

## Output template

```markdown
# Microinteraction: <name> (e.g., Save to wishlist)
Purpose: one sentence · Platform(s): …

| Part | Spec |
|---|---|
| Trigger | Tap/click heart icon button (48×48 target), Enter/Space when focused; aria-pressed |
| Rules | Optimistic toggle; POST; on failure revert + error toast; debounce double taps 300ms |
| Feedback | Icon fill 0→1 + scale 1→1.15→1, 100ms + 150ms, ease-out; label "Saved"; live region "Added to wishlist" |
| Loops & modes | First save shows one-time hint "Find saved items in Wishlist"; never again |

## States
| State | Visual | Text/ARIA | Notes |
|---|---|---|---|
| Default | outline heart, on-surface | aria-pressed=false, "Save <item>" | |
| Hover / Focus | tonal bg / 2px focus ring ≥ 3:1 | — | |
| Loading | … | aria-busy | only if > 300ms |
| Success | filled heart, primary | aria-pressed=true | |
| Error | revert + toast | role=status | Undo / Retry |
| Disabled | … | aria-disabled | why disabled is explained |

Reduced motion: fill change only, no scale.
Test cases: rapid double tap, offline, keyboard only, screen reader announcement.
```

## Quality checklist
- [ ] Single purpose; trigger, rules, feedback, loops/modes all specified
- [ ] All states designed incl. loading, error and disabled
- [ ] Feedback begins ≤ 100 ms; simple feedback ~100 ms; progress shown for long waits
- [ ] Keyboard operable; state exposed via ARIA; changes announced
- [ ] State not shown by color alone; focus visible; non-text contrast ≥ 3:1
- [ ] Reduced-motion variant; delight never blocks the next action
- [ ] Reversible actions offer undo

## Common mistakes
- No feedback on tap, so users tap again (duplicate submissions).
- Success/error shown only by color change.
- Toasts that vanish before screen-reader users or slow readers can act on "Undo".
- Inline validation that shouts errors while the user is still typing.
- Long celebratory animations on actions repeated dozens of times a day.

## Related skills
`ui-motion-animation`, `ui-accessibility`, `ui-iconography`, `ui-visual-design`; `ds-component-states`, `ds-component-specifications`; UX side: `ux-interaction-design`, `ux-user-flows`.
