---
name: ui-responsive-design
description: Design or review responsive and adaptive interfaces — breakpoints, fluid grids, container queries, fluid type with clamp(), reflow, pane layouts, images and touch vs pointer adaptations. Use when asked to "make it work on mobile", "define breakpoints", "tablet layout", "responsive CSS", "adaptive layout for foldables", "it breaks when I zoom", or to spec how a screen changes across phone, tablet and desktop.
---

# UI Responsive Design

Responsive design means one interface that adapts to the space, input and user settings it actually gets — window width (not device type), zoom, text size and pointer type. Design for ranges, not for specific phones.

## Method

1. **Start from content and the smallest window.** Design the compact (single-column) layout first, then ask what each larger window adds. Material 3's questions when crossing a breakpoint: what to **reveal, divide, resize, reposition, or swap**.
2. **Pick breakpoints by window size class, not device.** Material 3 / Android window size classes (dp ≈ CSS px for planning):
   - Compact < 600 · Medium 600–839 · Expanded 840–1199 · Large 1200–1599 · Extra-large ≥ 1600
   Apple: use compact/regular size classes, not device or orientation. Window size changes at runtime (split screen, resizing, folding), so layouts must respond continuously. Add content-driven breakpoints where the design actually breaks.
3. **Choose pane strategy per class** (Material 3 guidance): compact 1 pane, medium 1 (or 2), expanded 1–2, large 2, extra-large up to 3. Navigation shifts accordingly (bottom bar on compact → rail → expanded rail/drawer).
4. **Make the grid fluid.** Columns/gutters/margins change by class (see `ui-layout-composition`, `ds-grid-systems`). Use `fr`, `minmax()`, `%`, and `auto-fit` grids; avoid fixed pixel widths on containers.
5. **Use container queries for components.** Components that appear in different-width slots (cards in a sidebar vs main area) should respond to their container (`@container`, container units), not the viewport (MDN, web.dev). Keep media queries for page-level layout and user preferences.
6. **Make type fluid but zoomable.** `font-size: clamp(1rem, 0.75rem + 1.5vw, 2rem)` — rem floor respects user font settings; never pure `vw` (WCAG F94). Cap line length (~45–90 chars) at wide widths (`ui-typography`).
7. **Guarantee reflow and resize** (WCAG 2.2 AA):
   - 1.4.10 Reflow: no two-dimensional scrolling at 320 CSS px wide (= 1280 px at 400% zoom), except content that needs 2D layout (maps, data tables, diagrams).
   - 1.4.4 Resize Text: text to 200% without loss.
   - 1.4.12 Text Spacing: no clipping with spacing overrides. → no fixed heights; let things wrap.
8. **Adapt to input, not just size.** Use `@media (pointer: coarse)` / `(hover: none)` for touch: no hover-only affordances, larger targets (≥ 24×24 CSS px minimum per 2.5.8; Material default 48dp for touch icons). Keep hover enhancements for fine pointers.
9. **Responsive media.** `max-width: 100%`, `srcset`/`sizes`, `aspect-ratio` to prevent layout shift; art-direct crops with `<picture>` when the focal point would be lost. Scale backgrounds, don't distort aspect ratio (Apple HIG).
10. **Respect user preferences** with media features: `prefers-reduced-motion`, `prefers-color-scheme`, `prefers-contrast`.
11. **Test the extremes:** 320 px, each breakpoint ±1 px, 200%/400% zoom, landscape phone (compact height < 480dp), largest text setting, RTL.

## Output template

```markdown
# Responsive spec — <screen>
| Class (width) | Columns/margins | Panes | Navigation | Key changes (reveal/divide/resize/reposition/swap) |
|---|---|---|---|---|
| Compact <600 | 4 / 16 | 1 | bottom bar | filters → bottom sheet |
| Medium 600–839 | 8 / 24 | 1–2 | rail | … |
| Expanded 840–1199 | 12 / 24 | 2 | rail | list–detail side by side |
| Large ≥1200 | 12 / 32, max content width … | 2–3 | drawer | … |

Component container queries: card → horizontal layout at ≥ 400px container
Fluid type: h1 clamp(…), body 1rem
Input adaptations: coarse pointer → … · Preferences: reduced motion → …
Test matrix: 320px, 600/840/1200 ±1, 200% & 400% zoom, landscape phone, RTL
```
When the user works in code, include the CSS.

## Quality checklist
- [ ] Breakpoints defined by window width ranges, not device names
- [ ] Each class has explicit layout, navigation and pane decisions
- [ ] No horizontal scrolling at 320 CSS px (except 2D content); works at 400% zoom
- [ ] Text resizes to 200%; font sizes use rem/clamp, never pure vw
- [ ] Components that move between slots use container queries
- [ ] No hover-only functionality; touch targets ≥ 24×24 CSS px (aim 44–48 on touch)
- [ ] Images responsive with reserved aspect ratio

## Common mistakes
- Breakpoints named "iPhone/iPad" and hard-coded to devices.
- Desktop layout squeezed down instead of compact-first.
- Fixed-height cards and headers that clip at larger text sizes.
- Hiding essential features on mobile instead of relocating them.
- Viewport units for text; `user-scalable=no` in the viewport meta.

## Related skills
`ui-layout-composition`, `ds-grid-systems`, `ui-typography`, `ui-spacing-alignment`, `ui-accessibility`, `ui-motion-animation` (reduced motion).
