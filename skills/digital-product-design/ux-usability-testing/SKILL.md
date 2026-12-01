---
name: ux-usability-testing
description: Plan, script, run and report usability tests — test plans, participant criteria, task scenarios, moderator scripts, observation sheets, severity-rated findings — for prototypes or live products, moderated or unmoderated. Use whenever someone asks for a "usability test", "test script", "user testing", "task scenarios", "think-aloud study", "test our prototype with users", "usability report", or wants to know if people can use a design.
---

# UX Usability Testing

Produce a usability test plan and moderator script (and, when data exists, a findings report). Usability testing means observing people attempting realistic tasks with an interface to identify problems and opportunities (NN/g). No designer can reliably predict how people will interact with a design without observing them.

## Principles

- **Four elements:** facilitator, tasks, design, participant (NN/g).
- **Qualitative vs quantitative.** Qual finds problems and why (most common); quant measures success, time on task, and compares designs (NN/g).
- **Small, iterative rounds.** ~5 participants per user group for a qualitative test; for several distinct groups, 3–4 each. Spend extra budget on more rounds, not bigger ones (NN/g, Nielsen). Quantitative studies need at least ~20.
- **Tasks drive validity.** Realistic, actionable, with no clues or interface words, but specific enough to act on (NN/g task scenarios).
- **Observe behaviour; stay quiet.** Interrupt only to probe something interesting, rescue a fully stuck participant, or explore an opinion with open questions ("What makes you say that?") (GOV.UK).
- **Include disabled participants** and assistive-technology users, ideally on their own devices. Don't generalise from one person's experience to all people with that disability; combine with WCAG conformance review (W3C WAI, GOV.UK).

## Method

1. **Define goals and research questions** with the team; agree user types and which parts of the product to focus on (GOV.UK).
2. **Choose format:** moderated (in-person or remote) for depth; unmoderated for speed/scale; qual vs quant.
3. **Recruit:** actual or likely users; screener; incentives; consent; accessibility arrangements; 30–60 min sessions; at most ~6 one-hour sessions per day with ≥15 min breaks (GOV.UK).
4. **Write task scenarios** from top user goals:
   - Realistic: "Buy a pair of shoes for less than $40", not "Buy orange Nike shoes".
   - Actionable: ask them to *do* it, not describe how.
   - No clues: avoid UI labels and step descriptions ("Find a way to get event updates by email", not "Sign up for the newsletter").
   - Specific when needed: "Book next Tuesday at 10am with Dr. Petersen" (NN/g).
   - Define success criteria per task; order tasks logically; personalise where possible.
5. **Write the moderator script** (template below); pilot it with a colleague.
6. **Set up observation:** note-taker, rolling issues log, observers relay questions without interrupting; debrief after each session (digital.gov).
7. **Run sessions:** settle the participant, "we're testing the design, not you", consent to record, think-aloud, read tasks aloud, stay neutral.
8. **Analyse:** for each issue record task, evidence (how many participants, quotes), severity, likely cause, recommendation. Hold a collaborative synthesis session.
9. **Report and iterate:** prioritise fixes, retest in the next round.

## Output template

```markdown
# Usability test plan: <product / feature>
## Goals and research questions
## What's being tested (prototype link / build / competitor)
## Method: moderated|unmoderated, remote|in-person, qual|quant; session length
## Participants
| Group | # | Screener criteria | Accessibility needs |
## Tasks
| # | Scenario (as read to participant) | Success criteria | Research question | Max time |
## Moderator script
### Welcome (2 min) — who we are; testing the design not you; no wrong answers; think aloud; consent to record; right to stop
### Warm-up (3 min) — questions about their context
### Tasks — read each aloud; follow-up prompts: "What are you looking for?", "What did you expect to happen?"
### Debrief (5 min) — overall impressions; anything confusing; thank; next steps
## Roles and logistics (moderator, note-taker, observers, tools, recording, data storage)
## Observation sheet
| Participant | Task | Success (Y/partial/N) | Path / errors | Quotes | Notes |
## Findings (after sessions)
| # | Issue | Task | Evidence (n/N, quotes) | Severity (high/med/low) | Recommendation |
## What worked well
## Next round
```

## Quality checklist

- [ ] Research questions map to tasks.
- [ ] Tasks are realistic, actionable, clue-free, with success criteria.
- [ ] Participant numbers fit method (≈5 per group qual; ≥20 quant).
- [ ] Script reassures participants and requests consent before recording.
- [ ] Facilitator prompts are neutral and non-leading.
- [ ] Disabled participants / AT users included or a dedicated round planned.
- [ ] Findings cite evidence and severity; positives noted too.
- [ ] Personal data storage defined.

## Common mistakes

- Tasks that use the interface's own labels or describe the steps.
- Asking "would you use this?" or "do you like it?" instead of observing.
- Helping participants too early, or explaining the design.
- One big test at the end instead of iterative rounds.
- Reporting opinions as findings; reporting percentages from 5 users as statistics.
- Ignoring accessibility, or over-generalising from one AT user.

## Related skills

- ux-user-research — overall research planning and recruitment
- ux-prototyping — preparing what you test
- ux-interaction-design — heuristic review before testing
- ux-information-architecture — tree tests for navigation-only questions
- `ui-visual-design`, `ui-accessibility`, `ds-component-states` — fixing visual or component-level issues found

See `references/sources.md`.
