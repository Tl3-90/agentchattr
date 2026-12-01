---
name: ux-journey-mapping
description: Create user/customer journey maps — actor, scenario, phases, actions, thoughts, emotions, pain points and owned opportunities — for current-state diagnosis or future-state design. Use whenever someone asks for a "journey map", "customer journey", "end-to-end experience", "map the experience across channels", "where users drop off or get frustrated", or wants to align teams around the user's experience, even if they call it an experience timeline.
---

# UX Journey Mapping

Produce a research-grounded journey map that tells one actor's story through one scenario and ends in owned, measurable opportunities. A journey map is a visualization of the process a person goes through to accomplish a goal (NN/g).

## Principles

- **Tie it to a business goal.** Maps not aligned to a known goal don't produce applicable insight (NN/g, Kaplan).
- **One actor, one scenario per map.** Different actors (e.g., student vs. faculty) need separate maps for a coherent narrative (NN/g).
- **Base it on truth.** Real (current-state) maps must be grounded in qualitative research; anticipated (future-state) maps may use assumptions but must label them. Quantitative data supports but cannot build the story.
- **Synthesise before you visualise.** Jumping to a pretty graphic produces beautiful but flawed maps.
- **The activity matters as much as the artefact.** Build it collaboratively; keep it a living document.
- **Right tool for scope.** Journey map = one actor across channels over time. Use a user flow for one task in one product (ux-user-flows), a service blueprint to add backstage processes, an experience map for a generic human experience.

## Method

1. **Frame the map.** Answer: What business goal does it support? Who will use it? Who is it about and what experience? How will it be shared? Is it diagnosing the current experience or designing a new one? (NN/g)
2. **Gather evidence.** Collect existing research, analytics, support logs. Fill gaps with context methods — field studies, diary studies, interviews (NN/g). If no research exists, say so and mark the map "assumption-based (hypothesis)" with a validation plan.
3. **Define the actor and scenario.** Actor aligned to a persona; scenario with goal and expectations (e.g., "switch mobile plan to save money; expects to easily compare plans").
4. **Define phases.** 4–8 high-level stages natural to the scenario (e.g., research → compare → book → prepare → use → get support).
5. **Fill each phase:**
   - **Actions** — narrative of key steps (not a click log).
   - **Touchpoints / channels** — where the action happens.
   - **Mindsets** — thoughts, questions, information needs; ideally direct quotes.
   - **Emotions** — one line rising/falling across phases (e.g., −2…+2) with the cause.
   - **Pain points** — with evidence source.
6. **Derive opportunities.** For each major low point: what to change, who owns it, how success will be measured (NN/g). Prioritise by user impact and effort.
7. **Review and share.** Walk stakeholders through it; capture disagreements as research questions.

## Output template

```markdown
# Journey map: <actor> — <scenario>
**Type:** current-state | future-state  **Evidence base:** <studies, n, dates> | assumptions flagged ⚠
**Business goal:** ...   **Audience for this map:** ...
## Actor
Persona summary, context, relevant constraints (devices, access needs)
## Scenario and expectations
Goal: ... Expectations: ...
## Journey
| Phase | 1. ... | 2. ... | 3. ... |
|---|---|---|---|
| Actions | | | |
| Touchpoints / channels | | | |
| Thoughts / questions (quotes) | | | |
| Emotion (−2…+2) + why | | | |
| Pain points (evidence) | | | |
| Opportunities | | | |
## Emotional curve
Phase 1 (+1) → Phase 2 (−2: reason) → ...
## Prioritised opportunities
| # | Opportunity | Phase | Owner | Success metric | Impact | Effort |
## Assumptions and open questions
## Next steps (research to validate, flows to design)
```

## Quality checklist

- [ ] Single actor and single scenario.
- [ ] Business goal and map users stated.
- [ ] Evidence cited per pain point; assumptions visibly flagged.
- [ ] Thoughts phrased in users' words, not company jargon.
- [ ] Emotion line explains *why* it moves.
- [ ] Covers off-product channels (email, phone, in-person) where relevant.
- [ ] Every key low point has an opportunity with owner and metric.

## Common mistakes

- Mapping the company's process (inside-out) instead of the user's experience.
- Blending several personas into one "average" actor.
- Granular click-by-click steps — that belongs in a user flow.
- Invented emotions and quotes presented as research.
- No ownership, so nothing changes.
- Treating the map as finished; it should evolve with research.

## Related skills

- ux-user-research — collect journey evidence
- ux-user-flows — zoom into in-product tasks within a phase
- ux-usability-testing — validate opportunities
- ui-* skills — when opportunities become interface work

See `references/sources.md`.
