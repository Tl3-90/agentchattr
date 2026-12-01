# Sources — ds-theming

Research date: 2026-12-01. Tool = the tool that retrieved the content used. Snippet-only sources are marked.

| # | Title | URL | Tool | Date |
|---|---|---|---|---|
| 1 | Design tokens explained – Atlassian Design | https://atlassian.design/foundations/design-tokens | Firecrawl firecrawl_scrape (after TinyFish selector failure) | 2026-12-01 |
| 2 | Design tokens – Material Design 3 | https://m3.material.io/foundations/design-tokens/overview | TinyFish fetch_content | 2026-12-01 |
| 3 | Color usage – Primer (GitHub) | https://primer.style/product/getting-started/foundations/color-usage | TinyFish fetch_content | 2026-12-01 |
| 4 | Color Modes – Salesforce Lightning Design System 2 | https://www.lightningdesignsystem.com/2e1ef8501/p/5826e4-color-modes | TinyFish fetch_content | 2026-12-01 |
| 5 | Color – Carbon Design System | https://carbondesignsystem.com/building-blocks/foundations/color/overview | TinyFish fetch_content | 2026-12-01 |
| 6 | Designing with tokens for a flexible multi-brand design system – Clearleft (Jason Bird) | https://clearleft.com/thinking/designing-with-tokens-for-a-flexible-multi-brand-design-system | TinyFish fetch_content | 2026-12-01 |
| 7 | Material Web – Theming | https://material-web.dev/theming/material-theming/ | Apify apify/rag-web-browser | 2026-12-01 |
| 8 | Contrast and Color Accessibility – WebAIM | https://webaim.org/articles/contrast/ | Apify apify/rag-web-browser | 2026-12-01 |

## Cross-checks

- Cross-check (Apify rag-web-browser, material-web.dev Theming): reference → system → component token hierarchy AGREES with m3.material.io (TinyFish). Note: Material Web's CSS component tokens are not prefixed `comp`, unlike the `md.comp` naming on m3.material.io.
- Cross-check (Apify rag-web-browser, WebAIM): WCAG 1.4.11 requires 3:1 for UI components and each of their states (inactive components exempt); missing focus indicator fails 2.4.7 — AGREES with W3C Understanding pages fetched via TinyFish.
