---
name: ds-governance
description: Designs and reviews design system governance — contribution model, decision process for new or changed components, roles and responsibilities, acceptance criteria, release cadence, semantic versioning, deprecation and breaking-change policy, support channels and adoption tracking. Use when someone asks for a governance model, contribution guidelines, "how do teams request a new component", RFC/proposal process, versioning or deprecation policy, design system team structure, or handling one-off ("snowflake") components.
---

# Design governance

Brad Frost: a system with great components and docs still risks obsolescence "if a design system user
can't get done what they're trying to get done" — teams under delivery pressure will hack styles,
create one-offs or abandon the system. Governance answers three questions for users: what to do when a
component does not exist, when one gets them 90% of the way, and when they have questions or
concerns. NN/g adds that a design system is a repository *plus* the people who manage it.

## Method

1. **Choose a team model.** Centralised core team, federated contributors from product teams, or a
   hybrid. NN/g: larger organisations may have a dedicated team; smaller ones a senior individual.
   Seek an executive sponsor for resources and mandate.
2. **Define the request → release flow.** Frost's process (adapt to your organisation):
   1. Teams default to existing components.
   2. If something is missing or insufficient, they contact the system team (chat, issue tracker).
   3. Decide together: *snowflake* (one-off, stays in the product backlog, tracked for later) or
      *system* work (serves all products).
   4. Prototype an initial concept → 5. joint review → 6. formal design/build and testing (content,
      accessibility, cross-browser/device, responsive, functionality, stress tests, code and design
      review, trial in applications) → 7. final product-team review → 8. document and stage →
      9. release with semantic versioning → 10. product adoption and QA.
3. **Assign roles per stage.** GOV.UK's contribution model lists stages — prioritise, gather evidence,
   consolidate designs, scope, rough proposal, working version, research if needed, robust version,
   publish — and for each names *driving*, *supporting* and *awareness* roles (product manager, lead
   designer/developer, researcher, accessibility specialist, content designer, technical writer,
   community designer, delivery manager).
4. **Publish acceptance criteria.** GOV.UK reviews contributions against published criteria and votes to
   publish as-is or after recommendations; Carbon requires a component checklist ("definition of done")
   and incubates experimental work separately in Carbon Labs; Carbon's governance seeks consensus via
   GitHub issues or pull requests with trade-off analysis.
5. **Set release cadence and versioning.** Use SemVer: MAJOR for incompatible API changes, MINOR for
   backward-compatible additions *and* for marking anything deprecated, PATCH for backward-compatible
   fixes. Version all outputs (code, tokens, Figma kits, docs).
6. **Deprecation policy.** SemVer FAQ: update docs, ship a minor release with the deprecation, and keep
   at least one minor release containing it before removal in a major. Provide migration notes (and
   codemods where possible). Tokens: mark with DTCG `$deprecated` naming the replacement.
7. **Support and communication.** Office hours, support channel, bug process, changelog, release notes,
   migration guides. Frost's chapter on maintenance stresses making the system visible: evangelism,
   communicating change, training and support.
8. **Measure health.** Adoption (component/token usage), open requests and time-to-decision, snowflake
   count, accessibility defects, satisfaction feedback. Review the governance process itself — Frost:
   "A design system governance process", not "*the*" one.

## Output template — governance charter

```markdown
# <System> governance   v<x.y> · owner · reviewed <date>

## Team model and roles
| Role | Person/team | Responsibilities |
## How to get help / request a change
Channels · response targets · office hours
## Decision flow
1. Use existing → 2. Contact team → 3. Snowflake or system? → … → 10. Adopt
| Stage | Driving | Supporting | Awareness | Exit criteria |
## Contribution acceptance criteria
- Evidence of need in ≥2 products · Accessible (WCAG 2.2 AA) · Uses tokens · Documented · Tested …
## Snowflake policy
## Versioning & releases
| Change | Version bump | Example |
| Prop renamed/removed, token removed | MAJOR | `type`→`variant` |
| New component/prop/value; deprecation | MINOR | |
| Bug fix, no API change | PATCH | |
Cadence: …
## Deprecation & migration
Notice period · deprecation marker · migration guide · removal
## Health metrics and review cycle
```

## Review checklist

- [ ] Users know exactly what to do when a component is missing or nearly fits.
- [ ] Snowflake vs system decision criteria are explicit and tracked.
- [ ] Each stage has owners (driving/supporting) and exit criteria.
- [ ] Acceptance criteria include accessibility, tokens, docs and tests.
- [ ] Versioning rules map change types to MAJOR/MINOR/PATCH, deprecations to MINOR.
- [ ] Deprecations precede removals by at least one minor release, with migration notes.
- [ ] Support channels, cadence and metrics are defined; the process itself is reviewed.

## Common mistakes

- Governance as gatekeeping only — no fast path, so teams route around the system.
- Accepting contributions without evidence of reuse, or rejecting all without a snowflake path.
- Breaking changes in minor releases; removing things with no deprecation window.
- Versioning only the code package while Figma kits and tokens change silently.
- No owner for the process; it decays as people move on.

## Related skills

ds-component-libraries, ds-documentation, ds-design-tokens, ds-component-specifications,
ds-branding-consistency, ux-user-research.
