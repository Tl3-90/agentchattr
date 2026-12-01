---
name: ux-prototyping
description: Plan and build UX prototypes — choose fidelity (paper, clickable, Wizard of Oz, coded HTML), scope what must work, write the prototype spec and test setup, and build simple clickable HTML prototypes. Use whenever someone asks to "prototype", "make it clickable", "build a test prototype", "Figma prototype plan", "Wizard of Oz", "paper prototype", "proof of concept for users", or wants to try a design with users before engineering builds it.
---

# UX Prototyping

Produce a prototype plan (and, if asked, the prototype itself) sized to answer a specific design question with the least effort. A UI prototype is a hypothesis — a candidate solution you test by watching users work with it (NN/g).

## Principles

- **Prototype before you build.** Ripping up code is expensive; ripping up a prototype is not. Testing only finished products is uninformed and risky (NN/g). Make several, discard those that test badly (GOV.UK).
- **Fidelity has three dimensions** — interactivity, visuals, content — set each independently based on the question (NN/g).
- **Low fidelity when exploring:** fast, easy to change between sessions, users give more candid negative feedback, designers less attached, stakeholders see it's unfinished (NN/g).
- **High fidelity when realism matters:** realistic response timing, testing specific components, visual hierarchy, legibility; users behave more naturally; fewer facilitator errors (NN/g). Coded prototypes are most realistic for research (GOV.UK).
- **Scope depth deliberately:** horizontal (all menus, no depth), T (one area deep), M (a few areas deep), semi-complete (NN/g). Add distractor tasks so users don't notice they're always sent to the same area.
- **Prototype code is not production code.** It need not be secure or scalable — don't copy it into production; password-protect published prototypes so the public can't mistake them for the real service (GOV.UK).

## Method

1. **State the question** the prototype must answer (e.g., "Can first-time users complete booking without help?", "Which of two navigation models do users understand?").
2. **Choose fidelity per dimension** using the table below.
3. **Choose the build approach:**
   - Paper / sketch with a human "computer" — earliest exploration.
   - Wizard of Oz — a hidden person produces system responses; useful for AI or complex logic before it exists (NN/g).
   - Clickable (design tool) — linked screens for navigation and flow tests.
   - Coded HTML — real inputs, validation, errors, devices (GOV.UK, Companies House).
4. **Scope it:** list tasks, screens and states that must work; choose horizontal/T/M/semi-complete; list what is faked and what is out of scope.
5. **Prepare data:** realistic content and dummy data/personas so tasks feel real.
6. **Plan the session handling:** how the facilitator explains the prototype medium (not the design), and what to say for unbuilt areas — "That isn't working. What were you expecting to happen?" then offer the closest page (NN/g).
7. **Build** (if asked): a single self-contained HTML file with linked states is usually enough; include error and success states for tested tasks.
8. **Pilot** the prototype with a colleague against every task, then hand to ux-usability-testing.

| Question | Interactivity | Visuals | Content |
|---|---|---|---|
| Is the concept/flow right? | Low (paper, WoZ) | Low | Summary |
| Can users navigate the structure? | Medium (clickable menus) | Low–mid | Real labels |
| Do specific components/forms work? | High | Mid–high | Real |
| Will this convince stakeholders / final validation? | High | High | Real |

## Output template

```markdown
# Prototype plan: <feature>
## Design question(s) and hypotheses
## Fidelity choice
| Dimension | Level | Why |
## Build approach and tool
## Scope (horizontal / T / M / semi-complete)
| Task | Screens & states that must work | Faked / out of scope |
## Distractor tasks (if partial scope)
## Content and test data (personas, dummy records)
## Facilitator notes (explain medium; responses for unbuilt paths)
## Risks & limitations of this prototype
## Handoff to testing (link to test plan)
```

If building, deliver a single HTML file: semantic markup, visible focus, all tested states reachable, a banner noting "Prototype — not a real service".

## Quality checklist

- [ ] One clear design question per prototype.
- [ ] Fidelity chosen per dimension with a reason.
- [ ] Every test task can be completed end to end (including errors).
- [ ] Unbuilt areas have a planned facilitator response.
- [ ] Realistic content and data.
- [ ] Prototype labelled and access-protected if published.
- [ ] Piloted before sessions.

## Common mistakes

- Polishing visuals before the flow is validated.
- Over-building: every link working when only two tasks are tested.
- Slow "human computer" responses that break user flow.
- Facilitator explaining the design during the test.
- Shipping prototype code to production.

## Related skills

- ux-wireframing — the screens you link
- ux-user-flows — the paths to make work
- ux-interaction-design — states and feedback to simulate
- ux-usability-testing — run the sessions
- `ui-visual-design`, `ds-component-libraries` — high-fidelity visuals and real components

See `references/sources.md`.
