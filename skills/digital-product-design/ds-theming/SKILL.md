---
name: ds-theming
description: Plans and implements theming for a design system — light/dark and high-contrast modes, density, brand or white-label themes — by swapping values behind stable semantic tokens, with a mode-by-token mapping, contrast checks and CSS/Figma implementation notes. Use when someone asks for dark mode, a theme switcher, color modes, white-label or per-customer themes, high-contrast themes, Figma variable modes, CSS custom property themes, or reviews a theme that breaks contrast.
---

# Theming

Atlassian: "A theme is a collection of token values designed to achieve a certain look or style.
Themes are how we switch color schemes and styles everywhere using a single set of tokens." Light,
dark and high-contrast modes are themes; so are non-color themes such as compact/comfortable density,
reduced motion or custom typography. The core technique everywhere (Material, Primer, Salesforce
SLDS 2, Carbon) is the same: components reference **semantic** tokens whose values change per theme;
component code does not change.

## Method

1. **Define theme axes.** List independent dimensions: color mode (light / dark / system),
   contrast (default / high), brand (A / B), density (comfortable / compact). Each axis is a
   mode/context; avoid a combinatorial file per combination by layering axes.
2. **Lock the semantic vocabulary.** Name tokens by purpose so they survive every theme: SLDS 2 uses
   names that "describe an element's purpose rather than its appearance" — `surface-1`, `on-surface-1`,
   `surface-container-1`, `accent`, `on-accent`. Material uses role pairs (`secondary-container` /
   `on-secondary-container`). Always define backgrounds with their paired foreground ("on") token.
3. **Map primitives per theme.** For each semantic token, choose the primitive per mode (table below).
   Material: the system token is "where theming occurs" — it points to different reference tokens per
   context. Primer inverts its neutral scale for dark so light and dark can share functional tokens.
4. **Handle surfaces and elevation.** Dark themes are not inverted light themes. Carbon's dark themes
   step layers one shade lighter with each added layer (e.g. Gray 100 background, layers Gray 90 → 80
   → 70), while light themes alternate White and Gray 10.
5. **Check contrast per theme, per pair.** WCAG AA: 4.5:1 normal text, 3:1 large text and non-text UI
   (SLDS 2 restates these for both modes). Primer's high-contrast themes target at least 7:1 for most
   text and interactive elements. Recheck focus rings and state colours in every theme.
6. **Implement.** Web: CSS custom properties, values switched by a class/attribute or
   `prefers-color-scheme`; SLDS 2 rule: consume global hooks read-only, never reassign them, and keep
   background/foreground hooks paired. Figma: variables with one mode per theme. Tokens: DTCG files per
   mode or `$extensions` mode data, built by Style Dictionary (ds-design-tokens).
7. **Brand themes.** Give brands control of brand primitives and a limited set of brand semantics
   (accent, display font); keep structural tokens (spacing, grid) shared (ds-branding-consistency).
8. **QA checklist per theme** (adapted from SLDS 2): surface hierarchy legible, all text sizes readable,
   icons and borders visible, status and links not colour-only; data visualisations use patterns or
   labels too.

## Output template — theme mapping

```markdown
# Theme spec — <system>   axes: mode {light, dark}, contrast {default, high}

| Semantic token | Role / pair | Light | Dark | High contrast (light) | Contrast vs pair (L / D / HC) |
|---|---|---|---|---|---|
| color.surface.default | page bg / on: color.text.default | neutral.0 | neutral.950 | neutral.0 | – |
| color.text.default | body text | neutral.900 | neutral.50 | neutral.1000 | <computed> / <computed> / <computed> |
| color.border.focused | focus ring | blue.600 | blue.300 | blue.800 | ≥3:1 vs adjacent |

## Switching mechanism
- Web: `[data-theme="dark"]` sets custom properties; default follows `prefers-color-scheme`.
- Figma: collection "Color" with modes Light / Dark / HC.
## Exceptions and component overrides
## QA results per theme
```
Compute every ratio from the actual resolved values; never estimate.

## Review checklist

- [ ] Components reference only semantic tokens; no theme-specific code paths.
- [ ] Every background token has a paired foreground token, tested per theme.
- [ ] Text 4.5:1 (large 3:1), UI/focus 3:1 in every theme; high-contrast target defined if offered.
- [ ] Elevation/surface layering defined for dark mode, not just inverted.
- [ ] Theme switching mechanism and default (system preference) are specified.
- [ ] Brand themes cannot override structural or accessibility-critical tokens.
- [ ] Images, illustrations, charts and shadows reviewed per theme.

## Common mistakes

- Picking a semantic token because its colour "matches" in light mode — Atlassian warns this breaks
  other themes.
- Using pure inversion for dark mode; shadows and elevation then stop working.
- Redefining global tokens inside a component to "fix" one theme.
- Forgetting non-color themes (density, motion) until late.
- Shipping a brand theme that fails contrast because the brand colour was dropped straight into an
  accent role (Clearleft's multi-brand lesson: relationships that pass for one palette may fail for another).

## Related skills

ds-design-tokens, ds-branding-consistency, ds-component-states, ui-color-theory, ui-accessibility,
ui-visual-design.
