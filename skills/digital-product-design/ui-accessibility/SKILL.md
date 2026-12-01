---
name: ui-accessibility
description: Audit or design interface accessibility against WCAG 2.2 AA — contrast, use of color, text resize/reflow/spacing, focus visibility, keyboard operation, target size, motion and flashing, accessible names and states. Use for "accessibility audit", "is this WCAG compliant", "a11y review", "keyboard navigation", "focus styles", "screen reader labels", "touch target size", or whenever a UI deliverable must ship to the public, even if accessibility is not mentioned explicitly.
---

# UI Accessibility (interface level)

Accessible UI lets people with low vision, color-vision deficiency, motor, vestibular, cognitive and other disabilities perceive and operate the interface. WCAG 2.2 Level AA is the usual legal and contractual target. This skill covers what the visual/interaction design controls; content and research accessibility live in `ux-user-research` and `ux-information-architecture`.

## Method

1. **Scope.** List the screens/components, platform, target level (default WCAG 2.2 AA), and inputs (mouse, touch, keyboard, screen reader, voice). For native apps, map web criteria to platform equivalents (W3C's WCAG2Mobile guidance exists).
2. **Perceivable — visual checks:**
   - **1.4.3 Contrast (Minimum):** text ≥ 4.5:1; large text (≥ 18 pt ≈ 24 px, or ≥ 14 pt bold ≈ 18.7 px) ≥ 3:1. Inactive components, decoration and logos exempt. Ratios aren't rounded up.
   - **1.4.11 Non-text Contrast:** component boundaries/indicators needed to identify controls and their states, and meaningful graphic parts ≥ 3:1 against adjacent colors.
   - **1.4.1 Use of Color (A):** color is never the only cue (errors, links in text, chart series, required fields).
   - **1.4.4 Resize Text:** 200% without loss; **1.4.10 Reflow:** no 2D scrolling at 320 CSS px width (except maps/tables/diagrams); **1.4.12 Text Spacing:** survives line-height 1.5×, paragraph 2×, letter 0.12×, word 0.16×.
   - Non-text content has text alternatives; decorative images hidden from AT.
3. **Operable — interaction checks:**
   - **Keyboard:** every function works with keyboard alone; Tab/Shift+Tab between components, arrow keys within composite widgets (tabs, menus, radio groups, listboxes, grids) with a single tab stop per composite (roving tabindex or aria-activedescendant) — WAI-ARIA APG. No positive `tabindex`. Tab order = DOM order = reading order.
   - **2.4.7 Focus Visible (AA):** a visible focus indicator in at least one mode, never time-limited; don't remove outlines (failure F78). Use `:focus-visible` and a two-color ring for all backgrounds (techniques C45, C40). Aim for **2.4.13 Focus Appearance (AAA)**: indicator area ≥ a 2 CSS px perimeter of the component, ≥ 3:1 change between focused and unfocused pixels.
   - **Focus management:** after closing a dialog, return focus to its trigger; after deleting an item, move focus to the next item — focus must never fall to `<body>` (APG). Focus and selection must look different.
   - **2.5.8 Target Size (Minimum, AA):** pointer targets ≥ 24×24 CSS px, or spaced so a 24 px circle on each doesn't overlap another; inline links and UA-default controls exempt. 2.5.5 (AAA) = 44×44.
   - **Motion:** 2.2.2 pause/stop/hide for auto-moving content > 5 s; 2.3.1 no more than 3 flashes per second; 2.3.3 (AAA) interaction-triggered motion can be disabled — honor `prefers-reduced-motion`.
4. **Understandable & Robust — what design must specify:** visible labels for inputs, error messages in text next to the field, consistent navigation and component behavior, accessible names for icon-only controls, ARIA roles/states for custom widgets (follow APG patterns rather than inventing keyboard models).
5. **Test**, don't only inspect: contrast tool on every pair and state; keyboard-only pass; 200% and 400% zoom; text-spacing bookmarklet/CSS; reduced-motion setting on; one screen reader pass (VoiceOver/NVDA/TalkBack); automated scan as a supplement, not a substitute.
6. **Report** each issue with criterion, level, location, evidence, user impact, fix, and priority (Blocker = prevents task for a user group).

## Output template

```markdown
# Accessibility audit — <product/screen> · Target: WCAG 2.2 AA · Date
Scope & method: screens …; tools …; AT tested …

## Summary
Pass X / Fail Y / Needs review Z · Blockers: …

## Issues
| # | SC (level) | Location | Evidence | Impact | Fix | Priority |
|---|---|---|---|---|---|---|
| 1 | 1.4.3 (AA) | Card caption | #9E9E9E on #FFF = 2.7:1 | low-vision users can't read | use #616161 (≥ 4.5:1) | High |
| 2 | 2.4.7 (AA) | Primary nav | outline: none | keyboard users lose place | :focus-visible 2px ring, 2-color | Blocker |
| 3 | 2.5.8 (AA) | Table row icons | 16×16 targets, 4px apart | mis-taps | 24×24 min hit area | Medium |

## Criteria checklist (Pass / Fail / N/A)
1.4.1 · 1.4.3 · 1.4.4 · 1.4.10 · 1.4.11 · 1.4.12 · 2.1.1 keyboard · 2.2.2 · 2.3.1 · 2.4.3 focus order · 2.4.7 · 2.5.8 · names/roles/states
```

## Quality checklist
- [ ] Every text/background pair and every state measured (4.5:1 / 3:1 large / 3:1 non-text)
- [ ] No information by color alone
- [ ] Works at 200% text and 320 CSS px width without 2D scrolling
- [ ] Full keyboard pass completed; logical order; visible focus everywhere
- [ ] Targets ≥ 24×24 CSS px or properly spaced
- [ ] Reduced-motion honored; no flashing > 3/s; auto-motion > 5 s pausable
- [ ] Each issue cites SC number + level, evidence and a concrete fix

## Common mistakes
- Treating an automated scan score as "compliant".
- `outline: none` with no replacement focus style.
- Custom dropdowns/tabs without APG keyboard behavior or ARIA states.
- Placeholder text as the only label; errors shown only in red.
- Checking contrast in the default state only, not hover/focus/disabled-looking states.

## Related skills
`ui-color-theory`, `ui-typography`, `ui-responsive-design`, `ui-motion-animation`, `ui-microinteractions`, `ui-iconography`; `ds-theming` (accessible tokens); UX side: `ux-user-research`, `ux-usability-testing`.
