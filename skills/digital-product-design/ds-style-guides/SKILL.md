---
name: ds-style-guides
description: Writes and reviews style guides that sit inside a design system — visual/front-end style guides (color, type, grid, components), brand style guides (logo, palette, imagery) and content style guides (voice, tone, grammar, formatting). Use when someone asks for a style guide, UI style guide, content or editorial guidelines, voice and tone rules, "brand guidelines for the app", a front-end style guide, or is confused about style guide vs design system vs pattern library.
---

# Style guides

NN/g defines a style guide as "a piece of documentation that contains specific implementation
guidelines, visual references, and design principles for creating interfaces or other designs".
A design system is the parent; style guides, component libraries and pattern libraries are children.
Each style guide focuses on one need: **content**, **brand**, or **front-end/visual**. Clarify which one
is being asked for before writing — mixing all three into one document is a common cause of
unusable guides.

## Decide the type

| Type | Covers (per NN/g) | Usual owner | Change rate |
|---|---|---|---|
| Content | tone of voice, grammar and spelling (abbreviations, capitalisation, numbers, dates, punctuation), formatting (bold, subheadings, bullets) | content strategists | evolves with product |
| Brand | color palettes and accessible combinations, typography, logos (variants, sizing, spacing, color), imagery | brand/marketing or agency | rarely, except at rebrand |
| Front-end / visual | responsive layout/grid, product color palette, type styles, common UI components, code snippets | UX with engineering | continuously |

## Method

1. **Define audience and job.** Who opens it, while doing what? (A developer styling a form; a writer
   drafting an error message.) Organise by that task, not by the author's taxonomy.
2. **State principles first** — a few memorable, actionable value statements (NN/g: memorable and
   distinctive, reflective of brand values, general but actionable). Every later rule should trace to one.
3. **Write rules as decisions with examples.** Each rule: the rule, why, a do and a don't, and the token
   or component that implements it. Rules without a "why" get ignored or argued.
4. **Content guide specifics.** Voice (constant personality) vs tone (varies by situation: success,
   error, empty state). Give a tone matrix per message type, a word list (use / avoid), and mechanics
   (capitalisation, numbers, dates). Consistent tone matters: NN/g's consistency heuristic cites a hotel
   site whose friendly homepage clashed with a "robotic" error message.
5. **Visual guide specifics.** Reference tokens rather than raw hex values (ds-design-tokens), show the
   type scale with use cases, the grid and spacing (ds-grid-systems), and link each component to the
   library entry rather than duplicating it.
6. **Brand guide specifics.** Logo clear space, minimum size and approved color pairings stated as
   measurable rules (GOV.UK's brand guide, for example, defines clear space by the wordmark dot and
   gives minimum widths in pixels). See ds-branding-consistency.
7. **Make it findable and maintained.** Publish on the design system site; add owner and
   "last reviewed" dates (GOV.UK pages carry a review date); log changes.

## Output template

```markdown
# <Product> <Content | Visual | Brand> Style Guide   v<x.y> · owner <team> · reviewed <date>

## Principles
1. <Principle> — <one-line meaning> — <how it shows up>

## <Section, e.g. Voice and tone | Color | Typography | Logo>
### Rule: <imperative rule>
Why: <reason, linked to a principle or user need>
Do: <example>          Don't: <counter-example>
Implements with: <token / component / pattern name>

## Quick reference
| Situation | Guidance | Example |

## Changelog
| Date | Change | Reason |
```

## Review checklist

- [ ] Type of guide is explicit (content, brand or front-end) and the audience is named.
- [ ] Principles are few, specific and referenced by later rules.
- [ ] Every rule has a reason and at least one do/don't example.
- [ ] Visual rules point to tokens/components, not raw values that will drift.
- [ ] Accessibility is built into rules (contrast pairs, link styling, plain language).
- [ ] Owner, version and review date are present; there is a changelog.
- [ ] No contradictions with the component library or brand guide.

## Common mistakes

- Calling a style guide a design system (or vice versa) and scoping the work wrongly.
- Pretty pages of swatches with no usage rules.
- Duplicating component documentation inside the style guide so the two drift apart.
- Vague voice adjectives ("friendly, professional") with no examples of what they mean in an error,
  success and empty state.
- Never revisiting it — NN/g notes front-end and content guides need ongoing maintenance.

## Related skills

ds-documentation, ds-branding-consistency, ds-design-tokens, ds-grid-systems, ds-component-libraries,
ui-typography, ui-color-theory, ui-visual-design, ui-accessibility.
