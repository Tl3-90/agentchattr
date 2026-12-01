---
name: ui-iconography
description: Create, choose or audit interface icons — icon style, grid and keylines, sizes, stroke weight, optical alignment, states (outline/filled), labels and accessible names, and touch targets. Use when someone asks for an icon set, "which icons should we use", icon guidelines, SF Symbols / Material Symbols decisions, icon-only buttons, toolbar or tab bar icons, or reviews icons that "look inconsistent" or "too thin".
---

# UI Iconography

Interface icons compress meaning into a tiny space, so they only work when they are instantly recognizable, visually consistent, and backed by text where meaning is not obvious. Treat icons as a system with rules, not as individual drawings.

## Method

1. **Decide the source.** Prefer the platform system set (SF Symbols on Apple platforms; Material Symbols on Android/web) — they match system typography and come with weights and scales. Use custom icons only for concepts the set lacks, and draw them on the same grid.
2. **Pick one style** and stick to it: outlined (light, good in dense UIs), rounded (pairs with curved brand forms/heavier type), sharp (crisp at small sizes) — Material Symbols' three styles. Don't mix styles in one surface.
3. **Set sizes.** Material 3 standard icon = 24×24dp; optical sizes 20dp (dense/desktop), 40dp and 48dp (with display/headline type, larger screens). Use variable optical size (or size-specific drawings) so strokes don't get heavy when scaled up.
4. **Set stroke and corners.** Material default stroke 2dp (weight 400), corner radius 2dp. Apple HIG: keep size, level of detail, stroke weight and perspective consistent across all icons, and generally match icon weight to adjacent text weight.
5. **Draw on a grid with keylines.** Keep content inside the live area; let only heavy shapes extend into padding; nothing outside the trim area. Apply optical corrections rather than distortions.
6. **Optically center.** Asymmetric icons (e.g., download, play) look off when geometrically centered — add padding in the asset so geometric centering of the asset gives optical centering (Apple HIG).
7. **Design states.** Use fill (Material fill axis 0→1) or weight/grade to show selected/active; Apple HIG: only provide a selected variant when the system component doesn't do it for you. Grade −25 for light icons on dark backgrounds compensates for visual bleed (Material).
8. **Label and name.** Pair abstract or critical icons with visible text labels (Material: complex or key-action icons below 20dp need a label). Every icon-only control needs an accessible name (`aria-label`, accessibility label); decorative icons are hidden from assistive tech (`aria-hidden="true"`). Include text inside icons only when essential, and localize it.
9. **Size the target, not just the glyph.** Material: a 24dp icon gets a 48dp target by default (can be denser for mouse/keyboard UIs). WCAG 2.2 floor: target ≥ 24×24 CSS px or adequately spaced (2.5.8); 44×44 CSS px is the AAA enhanced level (2.5.5).
10. **Check contrast.** Icons needed to understand content or operate a control ≥ 3:1 against adjacent colors (WCAG 1.4.11). Icons accompanied by a text label that carries the meaning are exempt from that requirement.
11. **Check meaning and inclusion.** Use familiar metaphors directly tied to the action; avoid culture-specific gestures, gendered figures, or hardware replicas that date quickly (Apple HIG). Test unfamiliar icons with users.
12. **Ship as vectors** (SVG/PDF or icon font/variable font), named by meaning (`icon-delete`, not `icon-trash-red`).

## Output template

```markdown
# Icon guidelines — <product>
Source: Material Symbols Outlined (custom additions on same 24dp grid)
Sizes: 20 (dense), 24 (default), 40/48 (display) · Stroke: 2dp / wght 400 · Corners: 2dp
States: default fill 0 · selected fill 1 · disabled: 38% opacity + not focusable/aria-disabled pattern

| Concept | Icon | Label rule | Accessible name | Target |
|---|---|---|---|---|
| Delete | delete | visible label in menus; icon-only in rows | "Delete <item>" | 48×48 |

Do/Don't: …
Audit findings: inconsistent stroke (…), missing names (…), targets < 24px (…)
```

## Quality checklist
- [ ] One icon family and style per surface; consistent stroke, corner, perspective
- [ ] Standard size defined (e.g., 24dp) with explicit alternates
- [ ] Every interactive icon has an accessible name; decorative icons hidden
- [ ] Abstract/critical icons have visible labels
- [ ] Targets ≥ 24×24 CSS px (or spaced per 2.5.8); touch UIs aim for 44–48
- [ ] Meaningful icons ≥ 3:1 against adjacent colors
- [ ] Selected/active state differs by more than color alone (fill/weight)

## Common mistakes
- Mixing outlined and filled icons from different libraries in one toolbar.
- Scaling a 24px icon to 48px without optical-size adjustment — clumsy heavy strokes.
- Icon-only buttons with no accessible name, or a tooltip as the only label.
- Hit area equal to the 16–20px glyph.
- Using an obscure metaphor (e.g., a floppy-like glyph for "sync") without a label.

## Related skills
`ui-visual-design`, `ui-accessibility`, `ui-microinteractions` (animated icon state changes), `ds-component-libraries`, `ds-governance`.
