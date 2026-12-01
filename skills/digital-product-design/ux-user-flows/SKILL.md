---
name: ux-user-flows
description: Design and document user flows, task flows and wireflows — entry points, steps, decisions, system responses, error and edge paths — for a specific task within a product. Use whenever someone asks for a "user flow", "task flow", "flow diagram", "wireflow", "happy path", "signup/checkout/onboarding flow", "map the steps", or needs to spec how screens connect, even if they just say "how should this work step by step".
---

# UX User Flows

Produce a user flow that shows how a user accomplishes one task in the product: their actions and the system's responses, including decisions, errors and exits. A user flow is the typical or ideal set of steps needed to accomplish a common task with a product (NN/g).

## Principles

- **Micro, not macro.** Flows cover one goal achievable in minutes or hours within one product; multi-channel, long-running experiences belong in a journey map (NN/g). A flow is a deep dive into part of a journey.
- **User actions + system responses.** Every step should show what the user does and what the system shows back (feedback, state change, error). Flows omit emotions.
- **Start from the user's goal and entry context.** Users arrive from different places (search, email link, notification, direct) with different knowledge (IxDF).
- **Fewer choices, fewer problems** — but don't oversimplify to the point of hiding real branches (IxDF).
- **Pick the artefact for the audience.** Flowchart/task diagram for logic; wireflow (wireframes + arrows) for interaction-heavy apps where the same screen changes state (NN/g wireflows).

## Method

1. **Define the task.** User, goal, success criterion, and the product's business goal; check alignment (IxDF).
2. **List entry points** and the user's context at each (what they know, what they expect, device).
3. **Write the happy path** as a numbered list of action → response pairs before drawing anything.
4. **Add decisions and branches:** validation failures, empty states, permissions, existing vs new user, payment declined, offline/timeouts, cancel/back/undo ("emergency exit", Nielsen heuristic 3).
5. **Add exit points:** success state, abandonment, hand-off to another channel.
6. **Diagram it.** Notation (IxDF): oval = start/end, rectangle = step/screen, diamond = decision, parallelogram = user input. In wireflows, arrows must start from the exact hotspot (button/link) that triggers the next node; a node can be the same screen in a new state (NN/g).
7. **Annotate** system feedback, data required at each step, and copy-critical moments.
8. **Review** against heuristics (visibility of status, error prevention, recovery) and with engineering for feasibility; then test it (prototype + usability test).

## Output template

Render diagrams in Mermaid so they stay editable:

~~~markdown
# User flow: <task>
**User / goal:** ...  **Success =** ...  **Business goal:** ...
## Entry points
| Entry | User context | Lands on |
## Happy path
| # | User action | System response / screen state |
## Diagram
```mermaid
flowchart TD
  A([Start: tap "Book"]) --> B[Choose date]
  B --> C{Slot available?}
  C -- Yes --> D[/Enter details/]
  C -- No --> E[Show next available + waitlist]
  D --> F{Valid?}
  F -- No --> G[Inline error, keep input] --> D
  F -- Yes --> H([Confirmation + email])
```
## Alternate, error and edge paths
| Trigger | Response | Recovery |
## Screens / states inventory
| Screen | States (default, loading, empty, error, success) |
## Open questions & assumptions
~~~

## Quality checklist

- [ ] One task, one primary user; success defined.
- [ ] Every user action has a visible system response.
- [ ] All decisions have labelled outcomes (no dangling branches).
- [ ] Errors keep user input and explain how to recover.
- [ ] Cancel/back/undo available where actions are consequential.
- [ ] Entry points beyond the homepage covered.
- [ ] Screen/state inventory ready for wireframing.

## Common mistakes

- Drawing only the happy path.
- Mixing journey-level emotions and channels into a task flow.
- Ambiguous arrows in wireflows (not tied to a specific control).
- Flows organised around system architecture rather than user steps.
- Forcing unnecessary steps (account creation before value) without evidence.

## Related skills

- ux-journey-mapping — the broader context for the flow
- ux-information-architecture — where the flow lives in the structure
- ux-interaction-design — feedback and states at each step
- ux-wireframing — screens for each node
- ux-prototyping — make the flow testable

See `references/sources.md`.
