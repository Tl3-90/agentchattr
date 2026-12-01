---
name: ux-interaction-design
description: Specify how an interface behaves — controls, states, feedback, signifiers, errors, confirmations, undo, loading and response-time handling — and review interactions against usability heuristics. Use whenever someone asks to "design the interaction", "spec component behavior", "what happens when the user clicks", "define states", "error handling", "loading states", "microinteractions", "is this intuitive", or wants a heuristic review of a screen or flow.
---

# UX Interaction Design

Produce an interaction specification (or heuristic review) that makes every action discoverable, every system response visible, and every error preventable or recoverable.

## Principles (and why)

- **Signifiers make affordances discoverable.** An affordance is what an element lets you do; a signifier is the perceivable cue that shows where and how (Norman, via IxDF). Without signifiers people misread or miss actions.
- **Always show system status** with appropriate feedback within a reasonable time (Nielsen heuristic 1). Feedback tells people what's happening, results of actions, and helps avoid mistakes (Apple HIG).
- **Respect response-time limits** (Nielsen): ~0.1 s feels instantaneous (direct manipulation); ~1 s keeps flow — beyond it, show that the system is working; ~10 s is the limit of attention — show percent-done progress and a way to interrupt.
- **Match feedback weight to importance.** Passive inline status for routine information; interrupting alerts only for critical, ideally actionable information. Warn before unexpected irreversible data loss, not before expected outcomes (Apple HIG).
- **Prevent errors first, then help recovery.** Eliminate error-prone conditions or confirm before commit; error messages in plain language, precise, with a constructive fix (heuristics 5 and 9).
- **User control and freedom.** Provide clear exits and undo (heuristic 3).
- **Consistency and standards.** Follow platform conventions; users spend most time in other products (heuristic 4).
- **Recognition over recall; flexibility for experts** (heuristics 6, 7).
- **States are part of the design.** Enabled, disabled, hover, focused, pressed, dragged, selected — applied consistently, with more than one visual indicator for accessibility (Material Design 3).
- **Accessible feedback.** Use more than one channel (text, colour, icon, sound, haptics) so feedback works with screen readers, muted devices or when users look away (Apple HIG).

## Method

1. **Inventory interactive elements** on the screen/flow (from ux-user-flows or wireframes).
2. **For each element define:** purpose, signifier, input methods (pointer, touch, keyboard, voice), states, feedback, and timing.
3. **Define system states per screen:** default, loading, empty, partial, error, success, offline, permission-denied.
4. **Design feedback for each action** using the response-time limits; choose inline vs toast vs dialog by importance.
5. **Design error prevention and recovery:** constraints, sensible defaults, inline validation timing, confirmations only for destructive/irreversible actions, undo where possible.
6. **Check keyboard and assistive-tech behaviour:** focus order, visible focus state, announcements of status changes.
7. **Run a heuristic pass** with the 10 heuristics; ideally 3–5 independent evaluators, narrow scope, 1–2 h each, consolidate afterwards (NN/g). Heuristic review complements but never replaces user testing.

## Output template

```markdown
# Interaction spec: <screen / flow>
## Context
User goal, entry point, platform(s), input methods
## Element behaviour
| Element | Purpose | Signifier | States | Trigger | Feedback (timing) | Keyboard / AT |
## Screen states
| State | When | What user sees | Available actions |
## Feedback & timing
| Action | Expected duration | Feedback (<0.1s / ~1s / >10s) | Cancel? |
## Errors
| Error | Prevention | Message (plain language) | Recovery path |
## Destructive / irreversible actions
| Action | Confirm or undo? | Rationale |
## Heuristic review
| # | Heuristic | Issue | Location | Severity (low/med/high) | Recommendation |
## Open questions
```

## Quality checklist

- [ ] Every interactive element has a visible signifier and focus state.
- [ ] Every action has feedback matched to expected duration.
- [ ] Long operations show progress and can be cancelled.
- [ ] Loading, empty, error and success states defined for each screen.
- [ ] Errors: plain language, precise, constructive; input preserved.
- [ ] Destructive actions have confirm or undo — not both by reflex, not neither.
- [ ] Feedback does not rely on colour alone.
- [ ] Platform conventions followed unless evidence supports deviation.

## Common mistakes

- Designing only the default state.
- Confirmation dialogs for routine actions (they lose impact and get ignored).
- Hover-only affordances on touch devices; hidden gestures without signifiers.
- Error codes or blame-laden messages.
- Disabled buttons with no explanation of what is missing.
- Animations timed to device speed instead of real time.

## Related skills

- ux-user-flows — the steps these interactions live in
- ux-wireframing / ux-prototyping — express and test the behaviour
- ux-usability-testing — validate with real users
- ui-* skills — visual treatment of states
- `ds-component-states`, `ds-component-specifications` — encode states and behaviour in components

See `references/sources.md`.
