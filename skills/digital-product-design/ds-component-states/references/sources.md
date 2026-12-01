# Sources — ds-component-states

Research date: 2026-12-01. Tool = the tool that retrieved the content used. Snippet-only sources are marked.

| # | Title | URL | Tool | Date |
|---|---|---|---|---|
| 1 | States: applying states – Material Design 3 | https://m3.material.io/foundations/interaction/states/applying-states | TinyFish fetch_content | 2026-12-01 |
| 2 | States: state layers – Material Design 3 | https://m3.material.io/foundations/interaction/states/state-layers | TinyFish fetch_content | 2026-12-01 |
| 3 | Button usage – Carbon Design System | https://carbondesignsystem.com/components/button/usage | TinyFish fetch_content | 2026-12-01 |
| 4 | Button – GOV.UK Design System | https://design-system.service.gov.uk/components/button/ | TinyFish fetch_content | 2026-12-01 |
| 5 | Understanding SC 2.4.7 Focus Visible – W3C WAI | https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html | TinyFish fetch_content | 2026-12-01 |
| 6 | Understanding SC 1.4.11 Non-text Contrast – W3C WAI | https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html | TinyFish fetch_content | 2026-12-01 |
| 7 | Contrast and Color Accessibility – WebAIM | https://webaim.org/articles/contrast/ | Apify apify/rag-web-browser | 2026-12-01 |
| 8 | Color usage – Primer (GitHub) | https://primer.style/product/getting-started/foundations/color-usage | TinyFish fetch_content | 2026-12-01 |
| 9 | Crafting Component API, Together – Nathan Curtis (EightShapes) | https://medium.com/eightshapes-llc/crafting-ui-component-api-together-81946d140371 | TinyFish fetch_content | 2026-12-01 |

## Cross-checks

- Cross-check attempted for Material 3 state-layer opacities (hover 8%, focus 10%, pressed 10%, dragged 16%): NOT VERIFIED — Apify hit a 403 on a Medium article and the m3.material.io page returned only its title. Values rest on the single TinyFish fetch of m3.material.io.
- Cross-check (Apify rag-web-browser, WebAIM): WCAG 1.4.11 requires 3:1 for UI components and each of their states (inactive components exempt); missing focus indicator fails 2.4.7 — AGREES with W3C Understanding pages fetched via TinyFish.
