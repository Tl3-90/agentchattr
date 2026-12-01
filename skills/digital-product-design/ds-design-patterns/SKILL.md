---
name: ds-design-patterns
description: Identifies, writes up and reviews reusable design patterns for a design system — task- and page-level solutions such as forms asking for dates or addresses, validation and error recovery, check-answers, empty states, pagination, breadcrumbs, progress — built from library components. Use when someone asks for a pattern library entry, "how should we handle X across the product", a reusable flow solution, pattern documentation, or wants to know whether something is a component or a pattern.
---

# Design patterns

NN/g: "Design patterns are standardized, reusable solutions for common design problems." GOV.UK:
"Patterns are best practice design solutions for specific user-focused tasks and page types" that
"often use one or more components and explain how to adapt them to the context". A component is a
reusable UI element; a pattern is a reusable *solution* that combines components, content and
behaviour for a task. Keep the distinction explicit — it decides where the documentation lives.

## Component or pattern?

| Question | Component | Pattern |
|---|---|---|
| Is it one UI element with props and states? | yes | no |
| Is it about a user task or page type ("ask for a date", "recover from errors")? | no | yes |
| Does it need guidance on content, order, validation, and when to use which component? | rarely | yes |
| Shipped as code? | as a package | as examples/recipes, sometimes templates |

GOV.UK groups patterns three ways — *Ask users for…* (addresses, dates, email, passwords, payment
details), *Help users to…* (check answers, recover from validation errors, navigate a service),
and *Pages* (confirmation, page not found, service unavailable). Use a similar task-first taxonomy.

## Method

1. **Find candidates from evidence.** Look for the same problem solved differently in several places
   (support tickets, audits, an inventory of flows). GOV.UK's contribution guidance: "Start with what
   exists" — collect examples already in use, inside and outside the organisation.
2. **Frame the problem as a user task**, not a widget: "Ask users for a date of birth", not "date input".
3. **Compare existing solutions** against usability heuristics and research; pick or synthesise one.
   Note why alternatives were rejected.
4. **Specify the pattern** (template below): when to use, when not, how it works step by step, which
   components and variants it uses, content guidance, validation and error messages, accessibility,
   variations (NN/g: patterns need clear documentation, practical examples, and guidance on variations
   and customisation).
5. **Test it in context** with realistic prototypes or a live service before publishing; record the
   research.
6. **Publish with coded examples** where possible and link from each component it uses back to the
   pattern.
7. **Review periodically**; patterns change as research accumulates — keep a "research on this pattern"
   and "recent changes" section, as GOV.UK pages do.

## Output template — pattern page

```markdown
# <Task-based pattern name, e.g. "Ask users for dates">
Status: experimental | stable · Owner · Last reviewed <date>

## When to use this pattern
## When not to use this pattern
## How it works
1. <step with rationale>
## Components used
| Component | Variant / props | Notes |
## Content
- Labels, hint text, button text; example copy
## Validation and error messages
| Condition | Message | Placement |
## Accessibility
- Keyboard, focus management, announcements, labelling
## Variations
| Context | Change | Why |
## Examples
- Coded example link · Figma example link
## Research on this pattern
## Recent changes
```

## Review checklist

- [ ] Named after a user task or page type, not after a widget.
- [ ] States clearly when to use and when not to use it.
- [ ] Every component it uses exists in the library (or is flagged as a gap).
- [ ] Includes content, error messages and accessibility guidance, not only layout.
- [ ] Variations are bounded and justified.
- [ ] Evidence/research and change history are recorded.
- [ ] Consistent with platform and domain conventions (NN/g consistency heuristic: internal and external).

## Common mistakes

- Documenting a pattern as a static screenshot with no rationale or content guidance.
- Duplicating component docs instead of linking to them.
- Inventing a novel pattern where a well-known convention exists — external consistency lowers
  learning cost.
- Letting product teams fork the pattern silently; route changes through ds-governance.

## Related skills

ds-component-libraries, ds-documentation, ds-governance, ux-interaction-design, ux-user-flows,
ux-information-architecture, ui-accessibility.
