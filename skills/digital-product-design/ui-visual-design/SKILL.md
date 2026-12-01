---
name: ui-visual-design
description: Produce or critique the overall visual design of a screen, page or app — style direction, the five visual principles (scale, hierarchy, balance, contrast, Gestalt), consistency, polish and states. Use whenever someone asks to "make this look better", "review the UI", "visual QA", "design critique", "clean up the look", define a visual style, or judge if a mockup/screenshot/CSS is polished — even if they only say "it looks off". Routes deep work to sibling ui-* skills.
---

# UI Visual Design

Visual design is how an interface looks and how that look communicates. Good visual design is not decoration: it tells people what matters, what belongs together and what they can act on. Use this skill as the umbrella pass; hand off to the specialist ui-* skills when one dimension needs depth.

## When to use
- A full visual critique of a mockup, screenshot, Figma frame description, or HTML/CSS.
- Defining a visual direction (style principles, mood, constraints) for a new product surface.
- Final "polish" passes before handoff.

## Method

1. **Establish context first.** Identify platform (web, iOS, Android, desktop), the primary task of the screen, the audience, and any brand or design-system constraints (check for tokens; see `ds-theming`). Visual decisions are judged against the task, not taste.
2. **Squint test for hierarchy.** Describe the order in which the eye lands on elements. If the primary action or key content is not in the first two fixations, hierarchy is broken (deep dive: `ui-visual-hierarchy`).
3. **Audit the five principles** (NN/g's framework):
   - **Scale** — relative size signals importance. Use about 3 sizes (small, medium, large); make the most important element biggest; keep "big" elements to about 2 so they still stand out.
   - **Visual hierarchy** — created through scale, value, color, spacing and placement together, not one signal alone.
   - **Balance** — distribute visual weight around an axis; symmetric, asymmetric or radial are all valid; area matters, not element count.
   - **Contrast** — difference in value/saturation/size draws attention; if everything is contrasted, nothing stands out. Keep to about 3 contrast treatments.
   - **Gestalt** — proximity, similarity, common region, closure, figure/ground. Related things sit closer together than unrelated things.
4. **Check the system layers** in this order, each a quick pass with a handoff if it fails:
   - Typography: limited sizes/weights, readable body, clear headings → `ui-typography`
   - Color: limited palette, consistent meaning, contrast → `ui-color-theory`
   - Layout/grid alignment → `ui-layout-composition`, `ui-spacing-alignment`
   - Icons consistent in size, stroke and style → `ui-iconography`
5. **Check consistency.** Same component = same look everywhere; same color = same meaning (Apple HIG: avoid using one color to mean different things). List every inconsistency you find.
6. **Check interactive states.** Every control needs distinct enabled, hover, focus, pressed and disabled appearances (NN/g button states), plus loading/selected where relevant. Disabled must still read as disabled, not as low-contrast "secondary".
7. **Run the accessibility floor** (non-negotiable, details in `ui-accessibility`): text contrast ≥ 4.5:1 (≥ 3:1 for large text), UI component boundaries and icons ≥ 3:1, color never the only signal, visible focus indicator.
8. **Prioritise findings** by impact on the task: Blocker (prevents task/accessibility failure) → Major (slows or confuses) → Minor (polish).

## Output template

```markdown
# Visual design review — <screen/product>
**Context:** platform, primary task, audience, constraints
**First impression (squint test):** eye path 1 → 2 → 3; does it match intent?

## Principle audit
| Principle | Verdict | Evidence | Fix |
|---|---|---|---|
| Scale | ✅/⚠️/❌ | … | … |
| Hierarchy | | | |
| Balance | | | |
| Contrast | | | |
| Gestalt / grouping | | | |

## System layers
- Typography: … - Color: … - Layout & spacing: … - Icons: … - States: …

## Findings (prioritised)
1. [Blocker] … → fix …
2. [Major] …
3. [Minor] …

## Style principles (if defining direction)
3–5 short principles, each with a do/don't.
```

## Quality checklist
- [ ] Eye path described and matches the screen's primary task
- [ ] ≤ ~3 type sizes per view for hierarchy; most important element is the largest
- [ ] Palette limited (start from 2–3 colors) with one reserved accent for primary actions
- [ ] Text contrast ≥ 4.5:1; large text ≥ 3:1; non-text UI ≥ 3:1 (WCAG 2.2 AA)
- [ ] All interactive states designed (enabled, hover, focus, pressed, disabled)
- [ ] Every finding has evidence and a concrete fix, ranked by severity

## Common mistakes
- Critiquing taste ("feels dated") without tying it to the task or a principle.
- Using size, color, weight and position all at once on many elements — everything shouts.
- Gray buttons that look disabled when they are not (NN/g).
- Removing focus outlines for aesthetics.
- Polishing one screen in isolation and breaking consistency with the rest of the product.

## Related skills
`ui-visual-hierarchy`, `ui-typography`, `ui-color-theory`, `ui-layout-composition`, `ui-spacing-alignment`, `ui-iconography`, `ui-accessibility`, `ui-microinteractions`; design-system side: `ds-theming`; UX side: `ux-interaction-design`, `ux-usability-testing`.
