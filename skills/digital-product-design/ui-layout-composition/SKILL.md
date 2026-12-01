---
name: ui-layout-composition
description: Plan or critique screen layout and composition — grids, columns, panes, regions, content order, balance, grouping and whitespace. Use when asked to "lay out this page", "wireframe the dashboard", "fix this cluttered screen", "what grid should we use", design a landing page structure, arrange cards/panels, or review whether a layout reads well, including layout described in prose, Figma notes or HTML/CSS.
---

# UI Layout and Composition

Layout decides where things go; composition decides how the arrangement feels and reads. A good layout makes the reading order obvious, groups related things, and survives different window sizes. Work from content priority to structure, then to the grid.

## Method

1. **Inventory and rank content.** List every element on the screen and rank by importance to the primary task. Apple HIG: people view content in reading order (top to bottom, leading to trailing), so the most important items go near the top and leading side. Mirror for RTL.
2. **Choose a layout pattern** that fits the task: single column (reading, forms, mobile), list–detail (email, settings), feed, dashboard/cards, supporting pane. Material 3 frames layouts as panes: typically 1 pane on compact windows, 1–2 on medium, 2 on expanded/large, up to 3 on extra-large.
3. **Set the grid.** Columns + gutters + margins. Grids adapt: column count, width and spacing change at breakpoints (Material 3). Common choices: 4 columns on phones, 8 on tablets, 12 on desktop; compact window margins 16dp in Material 3. There is no single ideal gutter — narrow for dense content, wide for airy/editorial (NN/g). Elements may span several columns.
4. **Place structure first, content second** (Material 3 order): bars and rails at the edges → panes → content inside panes. Align key content to consistent "rulers" (title line, content line) so screens share focal points.
5. **Group with proximity and regions.** Space within a group < space between groups. Use containers (cards, borders, backgrounds) only when whitespace alone is not enough — they add clutter (NN/g). Use indentation to show subordination (Apple HIG).
6. **Compose for balance and focus.** Distribute visual weight across an axis (symmetric for calm/formal, asymmetric for dynamic). Give the primary element the most space or the strongest position. Use whitespace deliberately; crowding kills hierarchy.
7. **Use progressive disclosure** for secondary content (disclosure, menus, tabs) instead of showing everything (Apple HIG).
8. **Plan adaptation** for each breakpoint: what to reveal, divide, resize, reposition or swap (Material 3's five questions). Hand detailed breakpoint work to `ui-responsive-design`.
9. **Check reading and focus order.** Visual order must match DOM/tab order (WAI-ARIA APG); don't reorder visually with CSS in ways that break keyboard flow.

## Output template

```markdown
# Layout spec — <screen>
Primary task: … · Pattern: list–detail · Priority order: 1 … 2 … 3 …

## Grid
| Breakpoint | Columns | Gutter | Margin | Panes |
|---|---|---|---|---|
| Compact (<600) | 4 | 16 | 16 | 1 |
| Medium (600–839) | 8 | 24 | 24 | 1–2 |
| Expanded (840+) | 12 | 24 | 24–32 | 2 |

## Regions (top→bottom, leading→trailing)
- Header/app bar: … (cols 1–12)
- Primary pane: … (cols 1–8) — contains …
- Supporting pane: … (cols 9–12)

## Grouping & whitespace: intra-group 8–12, inter-group 24–32 (from spacing scale)
## Adaptation notes: reveal/divide/resize/reposition/swap per breakpoint
## Reading/focus order: 1 → 2 → 3 (matches DOM)
```
Add an ASCII wireframe when helpful.

## Quality checklist
- [ ] Content ranked; most important item top/leading and largest
- [ ] Explicit grid (columns, gutters, margins) per breakpoint
- [ ] Every element aligns to the grid or a shared ruler
- [ ] Intra-group spacing clearly smaller than inter-group spacing
- [ ] Containers used only where whitespace grouping fails
- [ ] Visual order = DOM/tab order; works RTL
- [ ] Adaptation defined for at least compact, medium and expanded widths

## Common mistakes
- Starting from a 12-column grid and filling it, instead of from content priority.
- Equal spacing everywhere, so nothing groups.
- Boxing every group in a card ("card soup").
- Centering everything; ragged alignments with many slightly different left edges.
- CSS order/grid placement that diverges from DOM order, scrambling keyboard focus.

## Related skills
`ds-grid-systems`, `ui-spacing-alignment`, `ui-visual-hierarchy`, `ui-responsive-design`, `ui-visual-design`; UX side: `ux-information-architecture`, `ux-wireframing`.
