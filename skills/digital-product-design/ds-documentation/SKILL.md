---
name: ds-documentation
description: Writes, structures and reviews design system documentation — component pages, pattern pages, foundation pages, getting-started guides and doc-site information architecture — serving engineers and designers with intro, live examples, design guidance and code reference. Use when someone asks to document a component, write a usage page, set up a design system site (zeroheight, Storybook docs, Supernova, custom), create a doc template, or audit docs that teams ignore.
---

# Design documentation

Nathan Curtis: "High-quality component documentation is a hallmark of an effective library." Docs
exist to equip practitioners — engineers, designers and everyone else — to use the system efficiently
and effectively. Write for the reader who is mid-task, not for the author.

## Audience and content

- **Audiences, in priority order** (Curtis): engineers (may visit many times a day, often beside the
  code editor), then designers, then product managers, QA, content strategists, researchers.
  If you must trade off, favour those closest to the final product — usually code.
- **Four content types** per component page (Curtis):
  1. *Introduction* — name and a succinct description (required).
  2. *Examples* — variations, states and other dimensions, preferably rendered by code, not static images (required).
  3. *Design reference* — when to use, do's and don'ts, visual/interaction/editorial guidance (recommended).
  4. *Code reference* — API/props and implementation notes (required if code exists).
- **Thread design and code on one page** where possible. Split design/code sites drift: taxonomies
  diverge (`loader` vs `spinner`) and features diverge.
- Carbon requires usage, style, code and accessibility guidance for every component and pattern; GOV.UK
  component pages include when to use, how it works, research on this component, recent changes,
  and how to help improve it.

## Method

1. **Map the site IA**: Getting started (designers, developers), Foundations (color, type, grid, tokens),
   Components, Patterns, Content, Resources (Figma kits, packages), Contribute, Changelog/releases.
2. **Write the page from the template**, starting with examples — they force decisions on naming,
   order and content that the prose then explains.
3. **Lead with decisions, not description.** "When to use / when not to use" at the top; link
   alternatives ("use Select instead when…").
4. **Show, then tell.** Live examples with code, do/don't pairs with one-line reasons.
5. **Document accessibility explicitly**: keyboard interaction, focus order, screen-reader output,
   labelling requirements, and testing status (Carbon publishes per-component accessibility test status).
6. **Expose status and history**: status label, version introduced, recent changes, deprecations.
7. **Add ownership and review dates**; stale docs erode trust (GOV.UK pages show a review date).
8. **Test the docs**: ask a new engineer and designer to complete a task using only the page; fix
   where they stall.

## Output template — component page

```markdown
# <Component>
<One-sentence description of what it is and the job it does.>
Status: stable · Version: 3.2 · Owner: <team> · Last reviewed: <date>
[Figma] [Storybook] [Package] [Source]

## Live example
<default example + code>

## When to use
## When not to use   (→ use <Alternative> instead)

## Variants
| Variant | Purpose | Example |
## Sizes / options
## States   (link to state matrix)
## Anatomy
## Content guidelines
## Do / Don't   (pairs with reasons)
## Accessibility
- Keyboard: … · Screen reader: … · Focus: … · Testing status: …
## Code
| Prop | Type | Default | Description |
## Related components and patterns
## Research and rationale
## Changelog
```

## Review checklist

- [ ] First screen answers "what is it, when do I use it, when not".
- [ ] Examples are live/code-rendered and cover variants, states and edge content.
- [ ] Do/don't pairs include reasons.
- [ ] Accessibility section is specific (keys, roles, announcements), not "this is accessible".
- [ ] Props table matches the shipped code; names match Figma.
- [ ] Status, owner, version and changelog are visible.
- [ ] Design and code guidance live together or are tightly cross-linked with the same names.

## Common mistakes

- Static screenshots that go stale; docs that describe a design no longer in code.
- Guidance hidden below long API tables (or the reverse for engineers) — order by reader task.
- Writing usage guidelines and build specs in one blob; specs are about how to make, guidelines about
  how to use (see ds-component-specifications).
- No changelog, so adopters cannot see what changed.

## Related skills

ds-component-specifications, ds-component-libraries, ds-design-patterns, ds-style-guides,
ds-governance, ui-accessibility.
