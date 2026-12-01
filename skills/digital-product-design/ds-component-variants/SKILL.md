---
name: ds-component-variants
description: Designs and reviews component variant APIs — the properties and values (variant/emphasis, size, tone, shape, icon, state) shared by Figma component sets and code props — so design and code use the same names, defaults and allowed combinations. Use when someone asks to set up Figma variants or component properties, define props for a Button/Card/Input, "too many variants", variant explosion, primary/secondary/ghost/danger styles, size scales, or to align design and code component APIs.
---

# Component variants

Figma: variant properties are "the variable aspects of our component" (size, state, color) and
values are the options for each; every variant in a set is a unique combination, and you do not need a
component for every possible combination. Nathan Curtis argues the API (anatomy, property names, option
names, defaults) should be "as similar as possible in code *and* design tools", agreed before or early
in production. Treat a variant set as a public API.

## Method

1. **Start from purpose, not looks.** List the jobs the component does. Each distinct job that needs a
   different visual emphasis becomes a value of one *emphasis/variant* property. Carbon's Button, for
   example: primary (principal call to action, once per screen), secondary (paired with primary, the
   negative action), tertiary, ghost (least pronounced), danger (destructive). Material 3 buttons
   expose color styles (elevated, filled, tonal, outlined, text), five sizes (XS–XL), two shapes
   (round, square) and a default vs toggle variant.
2. **Separate axes.** Typical independent properties: `variant`/`emphasis`, `size`, `tone`/`intent`
   (neutral, critical, success), `shape`, `icon` (none/leading/trailing/only), `fullWidth`.
   One concept per property — do not encode size into the variant name (`primaryLarge`).
3. **Classify each property** (Curtis's split): *design and code* (shared), *design only* (e.g. a
   `State` property in Figma to preview hover/focus/error), *code only* (`ariaLabel`, `id`,
   `onClick`, `errorText`). Interaction states are usually triggered by interaction in code, not a prop.
4. **Choose names and defaults together.** Use the same property and option names in Figma and code,
   lower-camel or consistent casing, and an explicit default (`size: medium`). Booleans for on/off
   (`required: false`), enums for 3+ options.
5. **Prune the matrix.** Multiply the values; remove combinations that are invalid (danger + ghost if
   not supported) and document the rule. Prefer Figma boolean, instance-swap and text properties
   over extra variants where the choice is content (icon, label) rather than style.
6. **Map each variant to tokens** — variant values switch *which semantic tokens* apply
   (ds-design-tokens), never raw values.
7. **Document usage**: when to use each value, limits (Carbon: one primary button per screen) and
   pairing rules (sizes pair with input heights, e.g. Carbon small buttons with 32px inputs).
8. **Version changes**: renaming a prop or value, or removing one, is a breaking change (major
   version); add new values as minor (ds-governance).

## Output template — variant API

```markdown
# <Component> API   v<x.y>

| Property | Type | Values | Default | Where (design / code / both) | Notes / tokens switched |
|---|---|---|---|---|---|
| variant | enum | primary, secondary, tertiary, ghost, danger | primary | both | background/text/border tokens |
| size | enum | sm, md, lg | md | both | height, padding, type style |
| icon | enum | none, leading, trailing, only | none | both | icon-only requires ariaLabel |
| fullWidth | boolean | true/false | false | both | |
| State | enum | default, hover, focus, pressed, disabled | default | design only | code derives from interaction |
| ariaLabel | string | – | – | code only | required when icon = only |

## Invalid combinations
- <variant=ghost + size=xl>: not supported because …

## Usage rules
- <one primary per view>, <danger only for destructive actions> …

## Figma ↔ code mapping
| Figma property/value | Code prop/value |
```

## Review checklist

- [ ] Each property represents one concept; no compound names.
- [ ] Names, values and defaults match between Figma and code (mapping table present).
- [ ] Every enum value has a documented purpose and usage rule.
- [ ] Invalid combinations are listed and blocked.
- [ ] Content choices use boolean/instance-swap/text properties instead of new variants.
- [ ] Each value maps to semantic tokens.
- [ ] Accessibility props required by certain values are enforced (icon-only → label).

## Common mistakes

- Variant explosion: every size × state × icon × theme baked as separate components.
- Visual names (`blue`, `big`) instead of intent (`primary`, `lg` on a documented scale).
- Divergent vocabularies (`type` in Figma, `kind` in code, `appearance` in docs).
- Using a variant to represent theme or dark mode — that belongs to tokens/modes (ds-theming).
- Silent renames that break consumers.

## Related skills

ds-component-states, ds-component-specifications, ds-component-libraries, ds-design-tokens,
ds-theming, ds-governance.
