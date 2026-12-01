---
name: ui-color-theory
description: Build or review an interface color palette — harmony choice, brand/neutral/semantic colors, tonal ramps, color roles, light and dark themes, and WCAG contrast checks. Trigger on "pick colors", "color palette", "brand colors for the app", "dark mode colors", "is this accessible color-wise", "semantic colors for success/error", "60-30-10", or any CSS/design-token color work, even when the user only says the UI "feels too busy" or "flat".
---

# UI Color Theory

Color in UI does three jobs: sets brand tone, directs attention, and encodes meaning (status, interactivity). It fails when there are too many colors, when one color means two things, or when contrast is too low to read. Work from roles and contrast pairs, not from individual swatches.

## Method

1. **Collect inputs.** Brand colors, platform(s), whether light and dark themes are needed, existing tokens (`ds-theming`), content type (photo-heavy vs data-heavy), and audience/culture (color meaning varies by culture — e.g., red = danger in some, positive in others; NN/g notes little research supports universal emotional effects).
2. **Describe color in HSL/value terms.** Hue = which color; saturation = purity/vividness; value/lightness = light–dark. Hierarchy comes mostly from differences in **value and saturation**, not hue (NN/g).
3. **Choose a harmony** as the template: monochromatic (easiest, start here if inexperienced), analogous (low contrast), complementary (high contrast), split-complementary (softer complementary), triadic (three hues 120° apart). Start with 2–3 colors; more colors make hierarchy harder.
4. **Define roles, not swatches.** Minimum set:
   - **Neutral/surface** (backgrounds, cards, borders, text)
   - **Primary/accent** (main actions, active states) — reserved, not decorative
   - **Secondary/tertiary** (optional, lower emphasis)
   - **Semantic**: error, warning, success, info (keep red for errors/warnings)
   - **On-colors**: the text/icon color that sits on each fill (Material 3's "on-primary", "on-surface" pattern)
5. **Generate tonal ramps** for each hue (e.g., 10–13 steps light→dark, as Material's tonal palettes do) so you can pick accessible pairs per theme instead of hand-tweaking.
6. **Apply proportion — the 60-30-10 rule** (NN/g): ~60% dominant (usually neutral), ~30% secondary, ~10% accent reserved for what must stand out, typically the primary call to action.
7. **Check every foreground/background pair** with a contrast checker (WCAG relative luminance ratio):
   - Body text ≥ 4.5:1; large text (≥ 24 px, or ≥ ~18.7 px bold) ≥ 3:1; AAA body ≥ 7:1.
   - UI component boundaries, focus rings, meaningful icons/graph parts ≥ 3:1 against adjacent colors.
   - Check every state (hover, pressed, focus, selected) — each is evaluated independently. Ratios can't be rounded up (4.47:1 fails).
8. **Never rely on color alone** (WCAG 1.4.1): pair status colors with icons/text; keep link underlines or another non-color cue in body text.
9. **Dark theme.** Remap roles, don't invert: lighter tones become fills, desaturate bright accents, re-check every pair. Apple HIG: test light, dark and increased-contrast modes, and under different lighting/devices.
10. **Consistency rule.** One color = one meaning across the product (Apple HIG, NN/g). Document forbidden uses.

## Output template

```markdown
# Color system — <product>
Harmony: <monochromatic/analogous/…> from brand <hex>. Proportion: 60 neutral / 30 secondary / 10 accent.

## Roles (light | dark)
| Role | Light | Dark | Use | Never use for |
|---|---|---|---|---|
| surface | #FFFFFF | #121212 | page bg | — |
| on-surface | #1C1B1F | #E6E1E5 | body text | — |
| primary | … | … | primary CTA, active | decoration |
| on-primary | … | … | text on primary | — |
| error / on-error | … | … | validation | brand moments |

## Contrast matrix
| Foreground | Background | Ratio | Requirement | Pass |
|---|---|---|---|---|
| on-surface | surface | 15.8:1 | 4.5:1 text | ✅ |
| primary (border) | surface | 3.4:1 | 3:1 non-text | ✅ |

## Non-color cues: error = icon + message; links underlined in body copy; …
```
Compute ratios with a real tool/formula; never guess. Mark any pair you could not compute.

## Quality checklist
- [ ] Palette starts from ≤ 3 hues plus neutrals; harmony named
- [ ] Every color has a role and a "never use for" note
- [ ] Accent reserved (~10%) for primary actions/critical emphasis
- [ ] All text pairs ≥ 4.5:1 (large ≥ 3:1); all non-text UI pairs ≥ 3:1; all states checked
- [ ] Status never conveyed by color alone
- [ ] Light and dark (and high-contrast if supported) verified separately

## Common mistakes
- Picking pretty swatches first and checking contrast last.
- Brand blue for buttons *and* non-interactive headings — users can't tell what is clickable.
- Mid-gray placeholder/caption text below 4.5:1.
- Bright saturated accents everywhere — nothing stands out; vibrating complementary pairs at equal value.
- Inverting the light theme to get dark mode.

## Related skills
`ds-theming`, `ds-design-tokens`, `ui-accessibility`, `ui-visual-hierarchy`, `ui-visual-design`; data viz color needs separate categorical/sequential palettes.
