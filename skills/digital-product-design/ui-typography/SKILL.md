---
name: ui-typography
description: Design or review interface typography — typeface choice, type scale, sizes, weights, line height, line length, fluid/responsive type and text tokens. Use whenever the request mentions fonts, type scale, headings, body text size, readability, "text looks cramped/too small", line-height, letter-spacing, clamp() font sizes, Dynamic Type, or producing a typography spec or CSS for a product, even if typography is only part of a bigger UI task.
---

# UI Typography

Most interface content is text, so type decisions drive readability, hierarchy and perceived quality more than any other visual layer. The goal is a small, systematic set of text styles that stays legible when users zoom, change system text size, or override spacing.

## Method

1. **Gather constraints.** Platform(s), brand fonts, languages/scripts (accents, CJK, RTL need room), content density (marketing page vs data table), and whether a design system already defines text tokens (`ds-theming` and the `ds-design-tokens`).
2. **Choose typefaces.** Prefer one family (two at most: e.g., a display face plus a text face). Apple HIG: minimise typefaces — mixing many obscures hierarchy. Check the family has the weights you need and good small-size legibility; avoid very light weights (Ultralight/Thin/Light) for UI text.
3. **Set the body size first.** Everything else derives from it.
   - Web: 16 px (1rem) is the usual floor for body; Butterick's range for web body text is 15–25 px. Never go below the user's default (1rem) for body.
   - iOS: body 17 pt default, 11 pt minimum. macOS 13 pt default / 10 pt minimum (Apple HIG).
4. **Build the scale.** Define roles, not arbitrary sizes. A compact role set: display, headline, title, body, label (Material 3's five roles, each in L/M/S). Pick a ratio (e.g., 1.2–1.333) or adopt a platform scale. Apple's iOS default scale is a good reference: Large Title 34/41, Title 1 28/34, Title 2 22/28, Title 3 20/25, Headline 17/22 semibold, Body 17/22, Callout 16/21, Subhead 15/20, Footnote 13/18, Caption 12/16 (size/leading in pt). Within any one view, use about 3 sizes for clear hierarchy (NN/g).
5. **Line height.** Body 1.2–1.45× size per Butterick (120–145%); 1.5 is a safe web default for long-form text. Headings tighter (≈1.1–1.3). Use unitless `line-height` in CSS so it scales with font-size (web.dev). Long lines need more leading; short lines tolerate less.
6. **Line length (measure).** Average 45–90 characters including spaces (Butterick); Bringhurst's 45–75 with ~66 ideal is quoted by web.dev. Enforce with `max-width: 65ch`-style limits on text containers.
7. **Make it fluid but resizable (web).** Use `clamp(min, preferred, max)` with a rem floor, e.g. `font-size: clamp(1rem, 0.75rem + 1.5vw, 2rem)`. Never size text in pure `vw` — it breaks user zoom (WCAG failure F94).
8. **Spacing and details.** Paragraph spacing or first-line indent, not both. All-caps only for short labels (< 1 line) with ~5–12% extra letter-spacing. Bold/italic sparingly and not combined. Kerning on. Left-align body text; center only short blocks.
9. **Verify accessibility.** Contrast ≥ 4.5:1 for body, ≥ 3:1 for large text (≥ 18 pt / 24 px, or ≥ 14 pt / ~18.7 px bold). Text must survive 200% resize (1.4.4) and user overrides of line-height 1.5×, paragraph spacing 2×, letter-spacing 0.12×, word-spacing 0.16× (1.4.12) — so no fixed-height text containers.
10. **Deliver as tokens.** Each style = family, size, line-height, weight, letter-spacing, plus usage notes.

## Output template

```markdown
# Typography spec — <product>
Typefaces: <primary> (weights …), <secondary/mono> · fallback stack: …
Base: body = 16px / 1rem, line-height 1.5, measure max 65ch

| Token | Size (rem/px) | Line height | Weight | Tracking | Use |
|---|---|---|---|---|---|
| display-lg | clamp(2.25rem, 1.5rem + 3vw, 3.5rem) | 1.1 | 700 | -0.01em | Hero only |
| headline | … | 1.2 | 600 | 0 | Page title |
| title | … | 1.3 | 600 | 0 | Section/card title |
| body | 1rem | 1.5 | 400 | 0 | Paragraphs |
| label | 0.875rem | 1.4 | 500 | 0.01em | Buttons, form labels |
| caption | 0.75rem | 1.4 | 400 | 0 | Metadata (check contrast) |

Rules: paragraph spacing …; links …; all-caps …; numerals (tabular for data) …
Accessibility checks: contrast per style/background, 200% zoom, text-spacing override.
```
Include CSS custom properties when the user works in code.

## Quality checklist
- [ ] ≤ 2 families; no ultra-light weights for UI text
- [ ] Body ≥ 16 px (web) / 17 pt (iOS default); nothing below platform minimums
- [ ] Body line-height 1.2–1.5 (unitless in CSS); measure 45–90 characters
- [ ] Fluid sizes use clamp() with a rem minimum; no pure-vw font sizes
- [ ] Every style meets 4.5:1 (or 3:1 if large) on its intended backgrounds
- [ ] Layout survives 200% text resize and WCAG 1.4.12 spacing overrides
- [ ] Each token has a documented role/usage

## Common mistakes
- Too many sizes ("14, 15, 16, 17, 18…") — hierarchy disappears.
- Light gray, thin, small caption text that fails contrast.
- Full-width paragraphs on desktop (100+ characters per line).
- `px` everywhere and fixed-height containers that clip when users enlarge text.
- Long passages in all caps or centered.

## Related skills
`ui-visual-hierarchy`, `ui-responsive-design`, `ui-accessibility`, `ui-spacing-alignment`; `ds-theming` and `ds-design-tokens`; UX side: `ux-information-architecture`.
