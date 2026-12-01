---
name: ui-spacing-alignment
description: Define or audit spacing and alignment — a spacing scale (4/8-based), padding, gaps and margins, density, vertical rhythm, edge alignment and optical alignment. Use when the user says things look "cramped", "uneven", "misaligned", "too much whitespace", asks for a spacing system, spacing tokens, padding values for components, a density setting, or wants a CSS/Figma spacing spec, even if the main request is a broader UI cleanup.
---

# UI Spacing and Alignment

Spacing is the cheapest, most powerful grouping tool: things that are close are read as related (Gestalt proximity). Alignment creates order and makes screens scannable. Both only work if values come from a small, consistent scale.

## Method

1. **Adopt a base unit and scale.** Material 3 measures spacing on an 8dp scale (space100 = 8dp) with a few smaller values (2, 4, 6) for tight component internals. A practical scale: 0, 2, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80. Prefer fewer steps; every value must come from the scale. If a system already exists, use its tokens (`ds-grid-systems`, `ds-design-tokens`).
2. **Separate the three kinds of space** (Material 3):
   - **Padding** — inside an element (container edge → content).
   - **Gap** — between sibling elements in a container or grid (horizontal and vertical gaps; name complex ones by neighbors, e.g., icon-label gap).
   - **Margin** — outside an element, to its parent or screen edge.
   Use padding and gaps before margins; it keeps spacing owned by containers and predictable.
3. **Encode relationships.** Space inside a group < space between groups < space between sections. Example ladder: label→field 4–8, field→field 16, group→group 24–32, section→section 48–64. Heading sits closer to its content than to the content above it (NN/g grouping).
4. **Define density.** Comfortable (touch/mobile) vs compact (mouse/keyboard data UIs). Material allows denser measurements where mouse and keyboard are primary — but never shrink targets below 24×24 CSS px (WCAG 2.5.8) unless spacing compensates.
5. **Set alignment rules.**
   - Pick one primary left (leading) edge per region; align text baselines and left edges, not boxes.
   - Left-align text blocks; reserve centering for short, symmetric content.
   - Indent to show subordination (Apple HIG); keep indents to one or two levels.
   - Numbers in tables right-aligned (and tabular figures) so digits line up.
   - Use logical properties (leading/trailing, `margin-inline-start`) so layouts mirror in RTL.
6. **Optical alignment.** Round or pointed shapes (icons, play triangles, "O" glyphs) look misaligned when mathematically aligned; nudge them so they *look* aligned (Apple HIG optical centering).
7. **Vertical rhythm.** Make line-heights and component heights multiples of the base unit (4 or 8) so stacked elements land on a consistent rhythm.
8. **Leave room for change.** Text can be enlarged 200% and spacing overridden (WCAG 1.4.4, 1.4.12): avoid fixed heights; let containers grow.
9. **Audit method.** Overlay the grid, list every spacing value used, and flag off-scale values, inconsistent same-role spacing, and misaligned edges.

## Output template

```markdown
# Spacing & alignment spec — <product>
Base unit: 8 (with 2/4 for internals). Density: comfortable (default) / compact (data tables)

| Token | Value | Typical use |
|---|---|---|
| space-0.5 | 4 | icon–label gap, label–input |
| space-1 | 8 | chip padding, inline gaps |
| space-2 | 16 | card padding, field-to-field |
| space-3 | 24 | group-to-group, mobile page margin (or 16) |
| space-4 | 32 | section internal |
| space-6 | 48 | section-to-section |

Relationship ladder: inside group < between groups < between sections
Alignment rules: … · RTL: logical properties · Optical tweaks: …
Audit (if reviewing): | Location | Found | Expected token | Fix |
```

## Quality checklist
- [ ] Single base unit; every value on the scale (no 13px, 17px, 22px strays)
- [ ] Padding / gap / margin used for their roles; containers own spacing
- [ ] Intra-group spacing visibly smaller than inter-group spacing
- [ ] One leading edge per region; baselines aligned; numbers right-aligned in tables
- [ ] Density modes keep targets ≥ 24×24 CSS px or properly spaced
- [ ] No fixed-height text containers; layout survives 200% text and text-spacing overrides
- [ ] Logical (leading/trailing) properties for RTL

## Common mistakes
- Identical spacing between everything, so no groups emerge.
- Spacing applied as margins on children in all directions, causing doubled gaps.
- Aligning bounding boxes instead of text baselines/optical edges.
- Too many near-identical values (12/14/15/16) — visual noise and token sprawl.
- Compact density that silently shrinks touch targets.

## Related skills
`ds-grid-systems`, `ui-layout-composition`, `ui-visual-hierarchy`, `ui-typography`, `ui-responsive-design`.
