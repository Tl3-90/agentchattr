---
name: ds-component-specifications
description: Produces and reviews component specifications (spec sheets) for design-to-engineering handoff — anatomy, properties, layout and spacing, text wrapping/overflow, behaviour, motion, accessibility (focus order, screen reading), component tokens and version history — for multi-platform builds. Use when someone asks for a component spec, redlines, handoff spec, build spec, anatomy diagram notes, "spec this component for iOS/Android/web", or reviews a spec that leaves developers guessing.
---

# Component specifications

Nathan Curtis: specs are about *how to make* a component; design guidelines are about *how to use* it.
"Understanding design intent shouldn't be a treasure hunt" — pointing developers at a Figma component
and its Inspect panel hides behaviour, code-only properties and accessibility. Specs matter more as
builds span platforms (one design, many teams), components grow more complex, themes need token
mappings, and systems outlive rebrands and replatforms.

## What a spec contains (Curtis's sections)

1. **Anatomy** — parts itemised and named, visual attributes, nested component properties.
2. **Properties** — each property and option, default vs alternatives, visual differences; non-visual
   props for code, accessibility and content in a table.
3. **Layout and spacing** — padding, gaps, direction, alignment per element; **text wrapping /
   overflow** (long strings, truncation, large images); responsiveness, sizing, touch targets.
4. **Behaviour** — events (`click`, `mousedown`, `drag`, keyboard) and resulting state changes.
5. **Motion** — transitions between states (duration/easing tokens).
6. **Accessibility** — screen reading per element (reading format, example, role), focus order,
   announced order, alternative text.
7. **Component tokens** — each token with description, alias (usually to a semantic token), design-tool
   style name, default value.
8. **Version history** — what changed, when, so readers know what moved since they last looked.

## Method

1. **Agree the API first** (anatomy names, property names/options, defaults) with engineering —
   see ds-component-variants. Draft in a visible, shared tool, start from a template, critique as a group
   (Curtis: 15–60 minutes per component) and allow async review.
2. **Name every element** in the anatomy exactly as it will appear in code and in Figma layers.
3. **Spec every property option** with the tokens it switches.
4. **Measure with tokens**, never raw numbers: spacing `space.200`, radius `radius.medium`.
5. **Stress the content**: min/max widths, long and translated labels, missing optional parts, RTL.
6. **Specify states** by linking the state matrix (ds-component-states) and noting state-specific tokens.
7. **Write accessibility requirements as auditable statements** ("Icon-only button exposes
   `aria-label` from `label` prop"; "Focus moves to first invalid field on submit").
8. **Note platform differences** (web/iOS/Android) where behaviour or units differ (px vs pt vs dp).
9. **Version the spec** and log changes each time a branch that changes it is merged.
10. **Pair with a testing plan**: content, accessibility, cross-browser/device, responsive,
    functionality, stress-test examples (from Frost's governance testing list).

## Output template — spec sheet

```markdown
# <Component> specification   v<x.y> · status <draft|approved> · platforms <web, iOS, Android>

## 1. Anatomy
| # | Element | Required | Description | Tokens / nested props |
## 2. Properties
| Property | Options (default) | Visual change | Tokens switched | Code-only? |
## 3. Layout & spacing
| Element | Padding | Gap | Alignment | Sizing (hug/fill/fixed) | Min/max |
### Text wrapping / overflow
### Responsiveness & touch target (min target size per platform)
## 4. Behaviour
| Event / key | From state | To state | Result |
## 5. Motion
| Transition | Duration token | Easing token |
## 6. Accessibility
| Element | Role | Reading format | Example announcement |
Focus order: … · Announced order: … · Alt text: …
## 7. Component tokens
| Token | Description | Alias | Figma style/variable | Default value |
## 8. Platform notes
## 9. Version history
| Version | Date | Change | Author |
```

## Review checklist

- [ ] Every anatomy element has one name shared by design layers and code.
- [ ] All property options are specced, with defaults and token changes.
- [ ] Spacing and sizes reference tokens; no orphan pixel values.
- [ ] Overflow, truncation, wrapping and RTL are specified.
- [ ] Behaviour covers pointer, keyboard and touch.
- [ ] Accessibility statements are testable (roles, names, focus order, announcements).
- [ ] Component tokens alias semantic tokens and list defaults.
- [ ] Version history exists and the current version is marked.

## Common mistakes

- Handing over only the visual default; states, overflow and keyboard behaviour left implicit.
- Mixing usage guidance into specs and delaying handoff (Curtis: save guidelines for nearer release).
- Specs in a private file; Curtis recommends one org-visible "core specifications" file, one component
  per page, with few editors of the main branch.
- Raw hex/px values that bypass tokens and break theming.

## Related skills

ds-component-variants, ds-component-states, ds-design-tokens, ds-documentation, ui-accessibility,
ui-spacing-alignment, ux-prototyping.
