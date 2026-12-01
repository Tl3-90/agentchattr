---
name: ds-grid-systems
description: Defines and reviews layout grid systems for a design system — base unit, columns, gutters, margins, breakpoints, fluid vs fixed behaviour, panes and spacing scale — producing a grid spec table, tokens and Figma/CSS guidance. Use when someone asks to set up a layout grid, column grid, 12/16-column grid, breakpoints, responsive layout rules, 8px grid, gutters and margins, or reviews layouts that do not align across screens.
---

# Grid systems

A grid makes alignment a system decision instead of a per-screen guess: key lines reduce cognitive
load and reinforce consistent alignments (Carbon). Define it once, tokenise it, and give layout rules
for each breakpoint.

## Reference grids (use as calibration, not as a default to copy)

**Carbon 2x Grid** (verified on two fetch paths): 8px *mini unit*; 16-column grid with five
breakpoints; padding 16px at all standard breakpoints; total gutter 32px in the default (wide) mode.

| Breakpoint | Width (px/rem) | Columns | Margin |
|---|---|---|---|
| Small | 320 / 20 | 4 | 0 |
| Medium | 672 / 42 | 8 | 16px |
| Large | 1056 / 66 | 16 | 16px |
| X-Large | 1312 / 82 | 16 | 16px |
| Max | 1584 / 99 | 16 | 24px |

Carbon gutter modes: wide (32px, default; required for labelled inputs such as fields and dropdowns),
narrow (16px; container hangs into gutter to align type inside and outside containers), condensed
(1px; for dashboards/tiles, with borders). Rule in every mode: type never hangs into the gutter.
Fluid grids divide by two; fixed grids multiply by two; aspect ratios 1:1, 2:1, 2:3, 3:2, 4:3, 16:9.

**Material 3 breakpoints** (dp): compact <600, medium 600–839, expanded 840–1199, large 1200–1599,
extra-large ≥1600. Panes: 1 at compact/medium (2 only for low-density content at medium), 2 at expanded
and large, up to 3 at extra-large. Adjust margins and type to keep 40–60 characters per line.

## Method

1. **Pick the base unit** (commonly 4 or 8px) and derive the spacing scale from it; publish both as
   tokens (ds-design-tokens). Carbon's fixed scale: 8, 16, 24, 32, 48, 64, 80.
2. **Choose breakpoints from content and usage data**, not device names. Material: "Design for
   breakpoints instead of specific devices" because window size changes (multi-window, foldables,
   orientation).
3. **Set columns, gutters, margins per breakpoint.** Decide fluid columns (content scales) vs fixed
   boxes (more items appear) per layout type — Carbon: if users want to see more items, tile fixed
   boxes; if they want more within each item, scale boxes on fixed column counts.
4. **Define the max-width behaviour** above the largest breakpoint (centred with growing margins,
   or add columns).
5. **Write adaptation rules** using Material's five questions for each breakpoint change: what to
   reveal, how to divide (panes), what to resize, what to reposition, what to swap (e.g. navigation bar
   → navigation rail; only functionally equivalent components).
6. **Define grid influencers**: side navigation and panels that push or overlay content and how the
   column count responds (Carbon calls these grid influencers).
7. **Ship it**: Figma layout grids per breakpoint, CSS grid/utility classes or layout components, and
   a page on the doc site with do/don't examples.

## Output template — grid spec

```markdown
# Layout grid — <system>  base unit: 8px

| Breakpoint | Min width | Columns | Gutter | Margin | Max content width | Panes | Nav pattern |
|---|---|---|---|---|---|---|---|

## Spacing scale tokens
| Token | Value | Typical use |

## Behaviour
- Fluid vs fixed: …   - Above max: …   - Grid influencers: …
## Adaptation rules (per breakpoint change)
| From → To | Reveal | Divide | Resize | Reposition | Swap |
## Do / Don't
```

## Review checklist

- [ ] Base unit and spacing scale are tokens; layouts use them exclusively.
- [ ] Every breakpoint lists columns, gutter, margin; values are multiples of the base unit.
- [ ] Breakpoints justified by content/usage; tested at each boundary.
- [ ] Text measure stays readable (about 40–60 characters per line per Material guidance).
- [ ] Rules for panels/navigation that change available width are defined.
- [ ] Adaptation rules say what is revealed, divided, resized, repositioned or swapped.
- [ ] Figma grids and code grid match exactly.

## Common mistakes

- Copying a 12-column grid without checking content needs (Carbon notes legacy 12-column products and
  supports three-column groupings, but recommends refactoring toward the 2x grid).
- Breakpoints named after devices ("iPad") that age badly.
- Type hanging into gutters; inconsistent container padding.
- Designing only the smallest and largest layout; the medium range breaks.
- Grid in Figma that does not exist in code.

## Related skills

ui-layout-composition, ui-spacing-alignment, ds-design-tokens, ds-style-guides, ux-wireframing.
