---
name: ds-branding-consistency
description: Keeps brand expression consistent across products, platforms and teams through the design system — translating brand attributes into tokens, components, content and logo rules, auditing screens for brand drift, and setting up multi-brand or sub-brand architectures. Use when someone asks for a brand consistency audit, "our apps don't feel like one brand", applying brand guidelines to UI, logo usage rules in product, multi-brand or white-label design systems, or mapping brand values to UI decisions.
---

# Branding consistency

NN/g separates **Brand** (the promise of what a company stands for) from **branding** (the controlled
manifestation of that identity through logo and guidelines). Designers are "brand reinforcers"; users
interpret the brand from every experience. Design systems are how branding stays consistent at
scale: NN/g notes that without one, siloed teams produce visual inconsistency and experiences "that seem
fragmented or unrelated to the brand".

## Method

1. **Collect the brand core.** Brand promise and brand attributes (the personality traits). If the
   brand book only lists adjectives, extend each into "is / is not" pairs and examples — NN/g cites
   Mailchimp doing exactly this to narrow each attribute.
2. **Map attributes to system levers.** For each attribute, state how it shows up in: color roles,
   typography, shape/radius, motion, imagery/illustration, iconography, voice and tone, and which
   components carry it most (headers, empty states, onboarding). Keep accessibility and usability
   above expression.
3. **Encode, don't describe.** Brand decisions live as tokens (brand primitives → semantic roles),
   component variants, content guidelines and asset libraries — not only in a PDF. See ds-design-tokens
   and ds-style-guides.
4. **Define logo and asset rules measurably.** Clear space, minimum size, approved colour pairings
   and placement. Example of measurable rules: GOV.UK sets clear space by the wordmark dot and minimum
   widths (wordmark 50px, crown 16px), with specific colour pairings per background.
5. **Decide what is shared and what may flex.** In multi-brand systems keep structure shared and let
   brand vary through tokens. Clearleft's multi-brand approach shared grid and spacing across brands
   ("the core of a brand's visual language comes from colour and font, not space") and documented each
   token in four parts: brand theme, token (never changes across themes), role (cannot change between
   themes), value (changes per brand).
6. **Audit for drift.** Sample key screens per product/platform and score each against the rules
   (template). Classify findings: off-token values, off-brand components (local forks), voice/tone
   breaks, logo misuse, inconsistent patterns. NN/g's consistency layers are a useful lens: visual,
   page and button layout, user-entered data formatting, and content tone.
7. **Fix at the source.** Prefer changing a token or component over patching screens; route requests
   through governance so fixes propagate (ds-governance).

## Output template — brand consistency audit

```markdown
# Brand consistency audit — <products / platforms> — <date>

## Brand core
- Promise: …
- Attributes: <attribute> — is: … / is not: …

## Attribute → system mapping
| Attribute | Color | Type | Shape/motion | Imagery/icons | Voice | Carrier components |

## Findings
| # | Screen / product | Layer (visual, layout, data, content, logo) | Issue | Rule broken | Severity | Fix at (token / component / content / asset) |

## Shared vs flexible (multi-brand)
| Decision | Shared across brands | Brand-specific | Guardrail (e.g. contrast ≥4.5:1) |

## Recommendations (ordered by reach)
```

## Review checklist

- [ ] Brand attributes are expressed as concrete, testable rules, not adjectives only.
- [ ] Every brand visual decision is a token, component or asset in the system.
- [ ] Logo rules include clear space, minimum size and colour pairings.
- [ ] Voice and tone rules exist for success, error and empty states.
- [ ] Multi-brand: structural tokens shared; brand tokens fenced by accessibility guardrails.
- [ ] Audit findings name the source to fix, not just the screen.
- [ ] Consistency is checked across platforms (web, iOS, Android) and channels.

## Common mistakes

- Treating brand as the logo and colour only; tone of voice inconsistencies confuse users too.
- Over-consistency: NN/g shows Google's Mail/Calendar/Drive icons became harder to tell apart when
  made too similar — consistency must not erase distinctions users rely on.
- Copying brand palette roles ("primary/secondary") straight into UI and failing contrast
  for some brands.
- Fixing drift screen by screen instead of in tokens/components.

## Related skills

ds-theming, ds-design-tokens, ds-style-guides, ds-governance, ui-visual-design, ui-color-theory,
ui-typography, ui-iconography.
