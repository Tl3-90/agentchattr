---
name: ux-information-architecture
description: Design and evaluate information architecture — content inventories, sitemaps, navigation hierarchies, category labels, taxonomies, card sorting and tree testing plans. Use whenever someone asks to "organize content", "restructure the navigation", "create a sitemap", "fix findability", "name menu categories", "run a card sort", "tree test our menu", or says users "can't find" things, even if they never mention IA.
---

# UX Information Architecture

Produce an IA proposal (structure + labels + evidence plan) that matches how users think about the content, not how the organisation is structured. IA is the underlying structure; navigation is the visible UI that exposes it — design the structure first, then the navigation (NN/g IA study guide).

## Principles

- **Users' mental models, not the org chart.** A classic mistake is structuring content around departments (NN/g, Nielsen). Ground groupings in research.
- **Generate, then evaluate.** Card sorting is *generative* (ideas for groupings and labels); tree testing is *evaluative* (can people find things in a proposed tree?). Card sorting never yields the final structure by itself — always tree-test the hierarchy it suggests (NN/g).
- **Information scent.** Labels must predict what is behind them. Vague labels ("Other", "Resources", "Misc") get avoided.
- **Breadth vs. depth is a trade-off, not a rule.** The "3-click rule" is false; clear scent matters more than click count. Search does not replace navigation.
- **Polyhierarchy sparingly.** Cross-list genuinely ambiguous items; verify the need with tree-test data.

## Method

1. **Define scope and goals.** Product, audiences, top user tasks, business goals, platforms.
2. **Inventory content.** List items (pages, features, objects) with owner, usage (analytics), and search terms users struggle with. Select a representative card set from this: high-use items, hard-to-find items, and coverage of all areas (digital.gov ONRR case).
3. **Run an open card sort (generative).**
   - 30–50 cards; avoid repeating words across labels (participants group on shared words) (NN/g).
   - Qualitative (moderated, think-aloud): at least 15 participants; quantitative (unmoderated): 30–50 (NN/g). Recruit representative users per audience.
   - Instruct: group sizes vary, no set number of groups, rearrange freely, set aside unclear cards.
   - Pilot first; allow enough session time (setup can eat 10–15 min remotely).
4. **Analyse.** Normalise similar group names, look at co-occurrence/similarity, analyse audiences separately, and — crucially — use participants' reasons, not just numbers (NN/g: don't design purely from similarity scores).
5. **Draft 1–3 candidate trees.** Top-level categories, sub-levels down to the items you will test, and labels in users' language. Note polyhierarchy candidates.
6. **Tree test (evaluative).**
   - Tasks: key business/user resources, "sleight-of-hand" tasks probing a parent label, known problem areas, label comparisons, plus a warm-up (NN/g).
   - Never reuse the label's words in the task; keep tasks short with light context.
   - Define correct answer(s) per task. Compare alternative label sets between-subjects.
   - Pilot with a few moderated sessions before unmoderated launch.
7. **Interpret.** Success rate, directness (no backtracking), time, first click, destination. Benchmarks from Albert & Tullis' review of 98 studies: <40% poor, 41–60 fair, 61–80 good, 80–90 very good, >90 excellent; mission-critical tasks should aim for >90%. Your own previous data is the best reference (NN/g).
8. **Iterate and specify.** Fix labels/locations, retest if major changes, then hand off sitemap + navigation model.

## Output template

```markdown
# Information architecture: <product>
## Goals, audiences, top tasks
## Content inventory (summary)
| Item | Type | Usage signal | Notes |
## Proposed hierarchy (sitemap)
- Home
  - Category A (label rationale)
    - Sub A1
      - Item ...
## Labelling decisions
| Label | Rejected alternatives | Evidence |
## Polyhierarchy
| Item | Primary location | Also listed under | Evidence |
## Research plan
### Card sort: type, cards (#), participants (#/audience), tool, instructions
### Tree test: tree version(s), tasks with correct answers, success targets per task
## Results / success criteria
| Task | Target success | Actual | Directness | First click | Action |
## Navigation implications (global, local, utility, search)
## Open questions
```

## Quality checklist

- [ ] Structure reflects user research, not departments.
- [ ] Card set representative; no shared-word bias.
- [ ] Participant numbers fit the method (≥15 qual card sort; 30–50 quant).
- [ ] Every proposed tree tested; tasks don't contain label words.
- [ ] Success targets set per task, higher for critical tasks.
- [ ] Labels are specific; no catch-all "Other".
- [ ] Audiences analysed separately when they differ.

## Common mistakes

- Treating card-sort clusters as the final menu.
- Closed card sorts to "validate" a structure (use tree testing instead).
- Testing only top-level labels; tree must go down to the tested items.
- Expecting 100% tree-test success — the stripped tree lacks search and visual cues.
- Too-short sessions or too many cards causing fatigue.

## Related skills

- ux-user-research — recruiting and planning rounds
- ux-user-flows — task paths through the structure
- ux-wireframing — turning the IA into navigation layouts
- ui-layout-composition — visual placement of navigation
- `ds-design-patterns`, `ds-component-libraries` — navigation patterns and components

See `references/sources.md`.
