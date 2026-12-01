---
name: ui-visual-hierarchy
description: Establish or fix visual hierarchy so users see the most important thing first — using size/scale, weight, color and contrast, position, grouping and whitespace. Use for "nothing stands out", "users miss the CTA", "make the primary action obvious", "too busy", ranking emphasis on a dashboard, landing page or form, or any screen critique about where the eye goes, even if the user never says "hierarchy".
---

# UI Visual Hierarchy

Visual hierarchy is the order in which people notice things. A clear hierarchy guides the eye to the most important elements; a flat one makes people scan everything with equal effort. Hierarchy is relative — an element is only emphasized compared with its neighbors — so adding emphasis often means removing it elsewhere.

## Method

1. **Define the intended order.** From the screen's purpose, write the 3–5 things a user must notice, in order (e.g., 1 page title, 2 key metric, 3 primary action, 4 secondary actions, 5 metadata). Exactly one primary action per view where possible.
2. **Observe the actual order.** Squint/blur test or describe first fixations. Mismatches between intended and actual order are the findings.
3. **Apply the hierarchy levers** (NN/g) — use the fewest needed:
   - **Scale:** bigger reads as more important. Use about 3 sizes; limit "big" elements to about 2. (Web example from NN/g: body 14–16 px, subheads 18–22 px, headings larger.)
   - **Color & contrast:** it's the contrast in value and saturation against surroundings that advances an element, not the hue. Bright/saturated for important, muted for less. Reserve warm bright red for errors/warnings. No more than ~3 contrast treatments.
   - **Type weight/style:** bold or a distinct style signals importance; don't stack bold + italic + caps.
   - **Position:** top and leading side are seen first in reading order (Apple HIG); place primary content and actions where the eye starts or where the task ends (e.g., bottom of a form).
   - **Grouping & whitespace:** proximity and common regions create chunks; extra space around an element isolates and emphasizes it.
4. **Build an emphasis ladder for actions:** primary (filled, accent color) → secondary (tonal/outlined) → tertiary (text button) → destructive (distinct, not the most prominent unless it is the task). Same level = same treatment everywhere.
5. **De-emphasize to emphasize.** Reduce weight, size or contrast of metadata, labels and chrome before enlarging the hero element. But keep de-emphasized text ≥ 4.5:1 contrast (≥ 3:1 if large) — hierarchy may never cost legibility.
6. **Don't rely on color alone.** People with color-vision deficiencies may miss color-only hierarchy (NN/g, WCAG 1.4.1); pair color with size, weight or position.
7. **Preserve hierarchy under change.** When text size increases (Dynamic Type, zoom) or the layout reflows, the relative order must hold (Apple HIG).
8. **Re-test** the intended vs actual order after changes.

## Output template

```markdown
# Hierarchy review — <screen>
Intended order: 1 … 2 … 3 … · Observed order: 1 … 2 … 3 …

| Element | Intended rank | Current treatment | Issue | Change |
|---|---|---|---|---|
| "Start trial" CTA | 1 | outlined, gray, below fold | competes with 4 equal buttons | filled accent, move above fold, demote others to text buttons |

Levers used: scale (3 sizes: 32/20/16) · contrast · position · spacing
Action ladder: primary … / secondary … / tertiary … / destructive …
Legibility check: smallest de-emphasized text = <ratio>:1 (≥ 4.5:1)
```

## Quality checklist
- [ ] Intended order written down before changing anything
- [ ] One primary action per view, visually unique
- [ ] ≤ ~3 type sizes and ≤ ~3 contrast treatments in the view
- [ ] Emphasis comes from at least two cues (not color alone)
- [ ] De-emphasized text still ≥ 4.5:1 (large ≥ 3:1)
- [ ] Hierarchy holds at 200% text size and at small breakpoints

## Common mistakes
- Making everything bold/large/colored — nothing stands out.
- Several buttons with identical primary styling.
- Fixing hierarchy only by adding color, failing users with color-vision deficiency.
- All-caps or uniformly sized text blocks that give the eye no entry point.
- Low-contrast gray "secondary" text that fails WCAG.

## Related skills
`ui-visual-design`, `ui-typography`, `ui-color-theory`, `ui-layout-composition`, `ui-spacing-alignment`; UX side: `ux-interaction-design`, `ux-information-architecture`.
