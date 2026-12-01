---
name: ds-design-tokens
description: Designs, writes, audits and migrates design tokens — named design decisions for color, spacing, type, radius, elevation and motion — in the W3C Design Tokens Community Group (DTCG) JSON format with $value/$type, aliases and tiers (primitive, semantic, component). Use whenever someone mentions design tokens, tokens.json, Style Dictionary, Figma variables, CSS custom properties for a design system, "hardcoded hex values", token naming, or asks to set up a token architecture or dark-mode-ready color tokens.
---

# Design tokens

Tokens replace hard-coded values with named, purpose-driven decisions so that design files and code
point at the same thing. Material Design calls them "small, reusable design decisions"; Atlassian
calls them "name and value pairings that represent small, repeatable design decisions". The payoff is
a single source of truth: change a value once and every product, theme and platform follows.

## When tokens help (and when they do not)

Material 3 is explicit: tokens help most when a product is being redesigned or built from scratch,
spans several products or platforms, or needs easy style updates later. They help less for an app with
hard-coded values unlikely to change in the next year or two, or a product with no design system.
Say so if the request falls in the second group — recommend a small primitive set first.

## Method

1. **Inventory.** List every raw value in use (colors, font sizes, spacing, radii, shadows, durations).
   Group duplicates and near-duplicates; note where each is used.
2. **Choose tiers.** Use three tiers, which match Material 3 (reference / system / component),
   Primer (base / functional / component-pattern) and common practice:
   - *Primitive / reference* — raw values (`color.blue.600`). Never used directly in UI.
   - *Semantic / system* — purpose (`color.text.default`, `color.background.danger`). Point to primitives.
     This is where theming happens: a semantic token points to different primitives per theme.
   - *Component* — optional, scoped (`button.primary.background`). Point to semantic tokens; keep few
     (Primer: "these tokens are limited and functional tokens are preferred").
3. **Name by meaning, not appearance.** Use a fixed order from general to specific. Atlassian's
   pattern is *foundation → property → modifier* (`color.icon.success`); Material's is
   *system → class → role* (`md.sys.color.on-secondary`). Pick one grammar and document it.
   Modifiers cover role, emphasis and interaction state (`.hovered`, `.pressed`, `.disabled`).
4. **Write DTCG JSON** (see template). Rules from the DTCG Format Module (2025.10):
   - An object with `$value` is a token; any other object is a group.
   - `$type` is set on the token or inherited from the nearest parent group; if neither exists the token
     is invalid — tools must not guess the type from the value.
   - Aliases use curly braces `{group.token}` and resolve to the target's `$value`; JSON Pointer
     `$ref` is also supported for property-level references.
   - Names must not start with `$` and must not contain `{`, `}` or `.`.
   - Types: `color`, `dimension` (`{value, unit}` with `px` or `rem`), `fontFamily`, `fontWeight`,
     `duration` (`ms`/`s`), `cubicBezier`, `number`, plus composites `strokeStyle`, `border`,
     `transition`, `shadow`, `gradient`, `typography`.
   - Colors in 2025.10 are objects: `{"colorSpace": "srgb", "components": [r,g,b], "hex": "#…"}`.
   - Use `$description` for intent, `$deprecated` (true or a string naming the replacement) when retiring,
     `$extensions` with reverse-domain keys for tool data. File extension `.tokens` or `.tokens.json`.
5. **Add modes/contexts.** Material calls them contexts (dark theme, dense layouts, RTL, form factor).
   Keep one semantic name set and swap the values behind it per mode (see ds-theming).
6. **Plan the build.** Translate with a tool such as Style Dictionary: one platform config per output
   (`css`, `ios`, `android`), `transformGroup` + `files`; it auto-detects DTCG `$`-prefixed files
   (`usesDtcg`), and `outputReferences` keeps aliases as `var(--…)` references in CSS output.
7. **Document and govern.** Each token needs a description, an owner, and a deprecation path
   (ds-governance). Publish a token table on the doc site (ds-documentation).

## Output template

```json
{
  "color": {
    "$type": "color",
    "blue": {
      "600": { "$value": { "colorSpace": "srgb", "components": [0.05, 0.4, 0.85], "hex": "#0d66d9" } }
    },
    "neutral": {
      "0":   { "$value": { "colorSpace": "srgb", "components": [1, 1, 1], "hex": "#ffffff" } },
      "900": { "$value": { "colorSpace": "srgb", "components": [0.09, 0.1, 0.12], "hex": "#17191f" } }
    },
    "text":       { "default": { "$value": "{color.neutral.900}", "$description": "Body text on default surfaces" } },
    "background": { "brand":   { "$value": "{color.blue.600}", "$description": "Primary action fill" } }
  },
  "space": {
    "$type": "dimension",
    "100": { "$value": { "value": 8,  "unit": "px" } },
    "200": { "$value": { "value": 16, "unit": "px" } }
  },
  "motion": {
    "duration": { "short": { "$type": "duration", "$value": { "value": 150, "unit": "ms" } } }
  }
}
```

Accompany the JSON with a short table: `token | tier | value/alias | purpose | owner | status`.

## Review checklist

- [ ] Every token has a resolvable `$type` (own or inherited) and a `$value` that matches the type.
- [ ] No component or screen references a primitive directly; semantic tokens sit in between.
- [ ] Names describe purpose; no names like `blue-button` or `red-text` at the semantic tier.
- [ ] Name grammar is consistent and documented; no names differing only by case.
- [ ] Aliases resolve with no cycles; no forbidden characters in names.
- [ ] Every semantic text/background pair is checked for contrast in every mode (ui-accessibility).
- [ ] Deprecated tokens carry `$deprecated` with a pointer to the replacement.
- [ ] Spacing/size scale is a deliberate progression (for example multiples of 4 or 8), not ad hoc.

## Common mistakes

- Picking a token "because the colour looks right" — Atlassian warns this breaks other themes.
- Exploding component tokens for every property; prefer semantic tokens and add component tokens only
  where theming needs a separate hook.
- Mixing legacy `value`/`type` keys with DTCG `$value`/`$type` in one file.
- Writing dimensions as bare strings (`"16px"`) when the target is DTCG 2025.10 (`{value, unit}`).
- Treating tokens as the whole system: tokens without component specs and usage guidance do not
  make a design system.

## Related skills

ds-theming (modes, dark mode), ds-branding-consistency (brand layer), ds-component-specifications
(component token tables), ds-governance (deprecation), ui-color-theory, ui-typography, ui-accessibility.
