---
name: ux-wireframing
description: Create low- to mid-fidelity wireframes — screen structure, content hierarchy, layout zones, navigation placement and annotations — as text/ASCII, Mermaid, or HTML skeletons. Use whenever someone asks to "wireframe", "sketch the screens", "lay out a page", "low-fi mockup", "screen structure", "what goes on this page", or wants to explore layout options before visual design, even if they say "mockup" loosely.
---

# UX Wireframing

Produce annotated wireframes that communicate structure, priority and behaviour — not visual style — so the team can evaluate whether users can complete their tasks before investing in polish.

## Principles

- **Structure, placement, hierarchy — not decoration.** Avoid font choices, colour and imagery that distract from structure; lightweight designs are easier to reconfigure (digital.gov).
- **Test against tasks.** Ask continually: "Can users accomplish their task with this wireframe?" (digital.gov).
- **Choose fidelity on purpose** (IxDF):
  - *Low-fi*: boxes and labels, fast exploration of alternatives.
  - *Mid-fi*: more precise components, greyscale to show importance, type weight for hierarchy; the most common level.
  - *High-fi*: real content, pixel-level layout — reserve for late stages (that's closer to ui-* work).
- **Real content beats lorem ipsum.** Placeholder copy hides problems with length, labels and scent; use realistic headings and data.
- **Wireframes don't show behaviour well.** For dynamic apps where one screen changes state, use a wireflow or annotate states (NN/g wireflows).
- Five principles: simplicity, user-centricity, clarity, feedback loop, consistency (IxDF).

## Method

1. **Gather inputs:** user goal and flow (ux-user-flows), IA/navigation (ux-information-architecture), content inventory, constraints (platform, breakpoints, existing design system).
2. **List the patterns needed** (e.g., search, filters, form, table, stepper) and reuse known patterns from the design system (digital.gov; `ds-design-patterns`).
3. **Prioritise content per screen:** rank each element by importance to the primary task; the top 1–3 items get prime position.
4. **Sketch 2–3 alternatives** at low fidelity for key screens; compare against the task.
5. **Refine one direction to mid-fi:** consistent grid/zones, greyscale hierarchy, real labels and representative data, primary action clearly distinguished.
6. **Cover states and breakpoints:** empty, loading, error, long content; mobile and desktop if relevant.
7. **Annotate:** behaviour, content rules (limits, truncation), data sources, accessibility notes (heading order, focus order, labels), open questions.
8. **Review** with team and against scenarios; iterate; hand to ux-prototyping for testing.

## Output template

Use ASCII wireframes in fenced blocks (or HTML skeletons if requested), one per screen/state:

```
+--------------------------------------------------+
| [Logo]   Nav: Plans | Support | Account   [Search]|
+--------------------------------------------------+
| H1: Compare plans                                 |
| [Filter: data ▼] [Price ▼]                        |
| +-----------+ +-----------+ +-----------+          |
| | Plan name | | Plan name | | Plan name |          |
| | $/month   | | $/month   | | $/month   |          |
| | 3 key pts | | 3 key pts | | 3 key pts |          |
| | [Choose]  | | [Choose]  | | [Choose]  |  (1)     |
| +-----------+ +-----------+ +-----------+          |
+--------------------------------------------------+
(1) Primary action per card; opens plan details step.
```

```markdown
# Wireframes: <feature>
## Inputs: user goal, flow link, IA reference, constraints
## Screen inventory
| Screen | Purpose | Primary action | States covered |
## Screen: <name> (fidelity: low/mid)
<ASCII wireframe>
### Annotations
1. ...
### Content priority (1 = highest)
### Accessibility notes (headings, focus order, labels)
### States: empty / loading / error / long content
## Alternatives considered and why rejected
## Open questions
```

## Quality checklist

- [ ] Each screen has one clear primary action.
- [ ] Content prioritised by the user's task, not stakeholder wishes.
- [ ] Realistic labels and data; no lorem ipsum in key places.
- [ ] Empty, loading, error and long-content states shown.
- [ ] Navigation consistent with the IA.
- [ ] Annotations explain behaviour the drawing cannot.
- [ ] Mobile/responsive considered where relevant.
- [ ] No visual styling decisions smuggled in (colours, brand fonts).

## Common mistakes

- Jumping to high fidelity, so feedback focuses on colours instead of structure.
- Single-option wireframes with no explored alternatives.
- Only the happy-path state.
- Wireframes without annotations, leaving engineers to guess behaviour.
- Ignoring existing design-system patterns.

## Related skills

- ui-layout-composition — grids, spacing and visual composition after structure is agreed
- ux-user-flows — screens come from flow nodes
- ux-information-architecture — navigation structure
- ux-interaction-design — states and behaviour to annotate
- ux-prototyping — link wireframes into a testable prototype
- `ds-component-libraries` — reuse design-system components

See `references/sources.md`.
