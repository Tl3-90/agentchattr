---
name: ds-component-libraries
description: Plans, structures, audits and grows a UI component library (design kit plus coded components) — inventory, atomic-design hierarchy, naming, component catalog entries, release outputs and adoption. Use when someone asks to build or clean up a component library, Figma library, Storybook, React/Vue/web-component kit, "list the components we need", interface inventory, atoms/molecules/organisms, or wants to decide what belongs in the shared library versus a one-off.
---

# Component libraries

A component library houses predetermined, reusable UI elements and is a one-stop shop for designers
and developers to learn about and implement them (NN/g). It is one part of a design system, next to
style guides and pattern libraries: components specify individual UI elements; patterns specify
groupings and layouts (see ds-design-patterns).

## Method

1. **Run an interface inventory.** Screenshot or list every UI element across the product(s) and
   group by kind (buttons, inputs, cards, navigation…). Count variants of the same thing — the
   duplicates are the consolidation backlog.
2. **Structure with atomic design** as a mental model, not a build order. Brad Frost's five stages:
   - *Atoms* — basic elements that cannot be broken down without losing meaning (label, input, button).
   - *Molecules* — relatively simple groups of atoms functioning as a unit (label + input + button =
     search form).
   - *Organisms* — relatively complex components of molecules/atoms/organisms forming a distinct
     section (header, product grid).
   - *Templates* — page-level objects placing components in a layout and showing content structure.
   - *Pages* — templates with real representative content; this is where you test the system.
   Frost stresses that atomic design "is not a linear process". Use the terms internally only if the
   team finds them helpful; many libraries expose plain names (Button, Card) to consumers.
3. **Decide scope with a rule.** A component enters the shared library when it serves more than one
   product or team; one-offs ("snowflakes" in Frost's governance process) stay in the product backlog
   but are tracked so they can be promoted later.
4. **Name once, everywhere.** One name per component across Figma, code and docs; NN/g lists a
   "specific and unique UI component name" first among library entry contents, to avoid
   designer/developer miscommunication. Align layer/prop names too (ds-component-variants).
5. **Write a catalog entry per component** (template below), following NN/g's list: name,
   description with do/don't, attributes (customisable properties), states, code snippets, and the
   frameworks that implement it.
6. **Build in a workshop environment** (e.g. Storybook) with stress-test examples: long and
   internationalised text, empty data, every state and variant.
7. **Release more than code.** Nathan Curtis lists the outputs a system releases: component library
   code (CSS/HTML and/or framework components), design tokens, design toolkits (Figma libraries),
   icons/fonts, documentation site. Version and announce each (ds-governance).
8. **Measure adoption** qualitatively and by usage counts (instances in Figma, imports in code) and feed
   gaps back into the roadmap.

## Output template — library plan / catalog

```markdown
# <System> component library — v<x.y>

## Inventory summary
| Category | Found in product | Variants found | Proposed component | Priority |
|---|---|---|---|---|

## Catalog
### <ComponentName>   (level: atom | molecule | organism)   status: draft | beta | stable | deprecated
- Purpose / when to use · when not to use
- Anatomy: <parts>
- Properties (variants): <prop: values (default)>
- States: enabled, hover, focus, pressed, disabled, error, loading … (ds-component-states)
- Tokens used: <semantic tokens>
- Accessibility: role, keyboard, focus order, label requirements
- Code: package, import, framework(s); Figma: library + component key
- Owner · Version introduced · Changelog link

## Not in the library (product-owned)
| Item | Product | Reason | Revisit date |
```

## Review checklist

- [ ] Every component has a single name used identically in design, code and docs.
- [ ] Each entry lists purpose, anatomy, properties, states, tokens, accessibility and code location.
- [ ] No two components solve the same problem; overlaps are merged or one is deprecated.
- [ ] Components consume semantic tokens only — no hard-coded values.
- [ ] Workshop stories cover edge content (long text, translations, empty, overflow).
- [ ] Library status per component is visible (draft/beta/stable/deprecated).
- [ ] Release outputs (code, Figma kit, tokens, docs) share a version and changelog.

## Common mistakes

- Building atoms in isolation and hoping pages work — Frost: test at the page level with real content.
- Treating the Figma kit as the library while code diverges (or the reverse).
- Accepting every one-off into the core library, bloating it; or rejecting all of them without a
  path for promotion.
- Missing states and edge content in the catalog, so QA finds them late.
- No owner per component, so issues go unanswered.

## Related skills

ds-design-patterns, ds-component-variants, ds-component-states, ds-component-specifications,
ds-documentation, ds-governance, ds-design-tokens, ui-accessibility.
