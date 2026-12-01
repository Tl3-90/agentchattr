---
name: ux-user-research
description: Plan and run user research for digital products — research plans, research questions, method selection, recruitment criteria, interview discussion guides, and synthesis of findings. Use whenever someone asks to "plan user research", "write a research plan", "interview users", "write a discussion guide", "figure out what users need", "validate assumptions", run a discovery phase, or decide between interviews, surveys, field studies, diary studies or analytics — even if they never say "research".
---

# UX User Research

Produce a research plan (and, when asked, a discussion guide or findings summary) that answers the team's real questions with the least effort and the strongest evidence. Research exists to change decisions; a plan that cannot change a decision is waste.

## Core principles (why the method matters)

- **Say vs. do.** Attitudinal methods capture what people *say*; behavioral methods capture what they *do*, and the two often differ. Prefer behavioral evidence for design decisions (NN/g, Rohrer).
- **Qual answers why; quant answers how many.** Qualitative methods observe directly and explain causes or fixes; quantitative methods measure indirectly and size problems. Pick by the question, not by habit.
- **Interviews cannot answer UI questions.** Users misremember the past and mispredict the future. Never ask "would you use feature X?" or "should the button be red?" — watch them use a design instead (NN/g, Nielsen).
- **Research early and continuously.** Earlier findings have more impact; keep some budget for later rounds. Several small rounds beat one big one.

## Method

1. **Capture the decision and context.** Record: product, stage (discovery / alpha / beta / live), the decision the research must inform, deadline, constraints (budget, access to users, ethics, data protection).
2. **Turn assumptions into research questions.** List team assumptions and rewrite each as a neutral question ("Do small-business owners reconcile invoices weekly?" not "Users want auto-reconcile"). Prioritise: highest-risk, highest-uncertainty first (GOV.UK: run a workshop to capture and prioritise).
3. **Identify user groups.** Name each segment by behaviour and context, not demographics alone. Include disabled users and people who need support in every round when the audience is broad; otherwise plan dedicated rounds (GOV.UK).
4. **Map each question to a method.** Use the selection table below. For each question, state *how* it will be answered: observation, interview question, analytics/log, or questionnaire (GOV.UK research blog).
5. **Plan rounds.** Each round answers specific questions with specific groups. Typical qualitative round: 4–8 participants per method such as interviews, contextual research or usability testing (GOV.UK); 5 per user group for a qualitative usability test (NN/g). Surveys, A/B tests and benchmarks need far more (hundreds). Need more people? Add rounds, don't enlarge them.
6. **Define recruitment.** Screener criteria (must-have behaviours, exclusions), incentives, accessibility needs, consent and data storage.
7. **Write the discussion guide** (when interviews are included) — see template.
8. **Define outputs and sharing.** Who observes (aim for every team member to watch sessions regularly), how findings feed the backlog, where raw data lives.

### Method selection

| Question type | Good fit | Why |
|---|---|---|
| What are users' goals, context, workarounds? | Field study / contextual inquiry, diary study, in-depth interview | Natural context reveals real behaviour |
| How do people think about a problem space? | Interviews using critical-incident prompts | Specific recalled episodes are vivid and concrete |
| Can people use this design? | Qualitative usability test (see ux-usability-testing) | Behaviour on a concrete artefact |
| How do people group/label content? | Card sort, tree test (see ux-information-architecture) | Mental models of structure |
| How many / how often / how much? | Survey, analytics, search logs, A/B test | Indirect measurement at scale |
| Where are the biggest pain points across channels? | Journey research feeding ux-journey-mapping | Holistic, over-time view |

## Interview guidance (GOV.UK Service Manual; NN/g)

- One participant at a time (pairs if they genuinely use the service together); 30 min–2 h.
- Structure: intro script and consent → warm-up → topics with starter + follow-up questions → wrap-up.
- Ask open, neutral questions: "How do you…?", "What are the different ways you…?", "Tell me about the last time you…". Follow up: "You said… when/why/who was that?", "Can you tell me more about…?"
- Ask for specific stories (critical incidents), not "what do you usually do" — the latter yields idealised workflows.
- Beware the query effect: people will invent opinions about anything you ask. Weight what they did over what they think.
- Talk less. Don't follow the guide rigidly; chase surprising threads.
- Pilot the guide on a colleague before fieldwork.

## Output template

```markdown
# Research plan: <project>
## Context and decision
- Product / stage / decision this informs / deadline
## Research questions (prioritised)
| # | Question | Assumption it tests | Priority |
## User groups and recruitment
| Group | Screener must-haves | Exclusions | # per round | Accessibility needs |
## Methods
| Research question | Method | How answered (observe / ask / log / survey) | Round |
## Rounds and schedule
| Round | Dates | Method | Groups | Questions covered |
## Ethics and data
- Consent, recording, storage, retention, incentives
## Roles
- Facilitator, note-taker, observers
## Outputs
- Findings format, where stored, how they enter the backlog, readout date
## Appendix: Discussion guide
- Intro script (who we are, purpose, recording, right to stop)
- Warm-up questions
- Topic 1: starter question / follow-ups / what we listen for
- ...
- Wrap-up: anything else? thank, explain next steps
```

When synthesising findings, structure each insight as: observation (with evidence count and quote) → interpretation → implication for design → confidence.

## Quality checklist

- [ ] Every research question links to a decision and to a method.
- [ ] No question asks users to predict future behaviour or choose UI details.
- [ ] Behavioural methods used wherever the question is about design.
- [ ] Sample sizes match the method (qual small rounds; quant large samples).
- [ ] Inclusive recruitment stated (disabled users, assistive tech, support needs).
- [ ] Consent, recording and personal-data handling specified.
- [ ] Guide piloted; questions open and non-leading.
- [ ] Findings plan names who acts on results.

## Common mistakes

- Using one familiar method for everything (usually surveys or interviews).
- Leading questions ("Wouldn't it be easier if…?") and feature wish-list interviews.
- Treating opinions or focus-group consensus as validation of a design.
- One large late study instead of small, early, repeated rounds.
- Research the team cannot act on, or findings that never reach the backlog.
- Generalising from one or two participants (especially for accessibility findings).

## Related skills

- ux-usability-testing — evaluate designs with users
- ux-journey-mapping — synthesise research into a journey map
- ux-information-architecture — card sorting and tree testing
- ux-prototyping — artefacts to put in front of users
- `ds-design-patterns`, `ds-governance` — when findings affect shared components or patterns

See `references/sources.md` for sources.
