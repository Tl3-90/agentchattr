# Sources — ds-design-tokens

Research date: 2026-12-01. Tool = the tool that retrieved the content used. Snippet-only sources are marked.

| # | Title | URL | Tool | Date |
|---|---|---|---|---|
| 1 | Design Tokens Format Module 2025.10 — Design Tokens Community Group | https://tr.designtokens.org/format/ (served from https://www.designtokens.org/tr/drafts/format/) | Firecrawl firecrawl_scrape | 2026-12-01 |
| 2 | Design tokens – Material Design 3 | https://m3.material.io/foundations/design-tokens/overview | TinyFish fetch_content | 2026-12-01 |
| 3 | Design tokens explained – Atlassian Design | https://atlassian.design/foundations/design-tokens | Firecrawl firecrawl_scrape (after TinyFish selector failure) | 2026-12-01 |
| 4 | Color usage – Primer (GitHub) | https://primer.style/product/getting-started/foundations/color-usage | TinyFish fetch_content | 2026-12-01 |
| 5 | Style Dictionary reference: Configuration, Transforms, Formats | https://styledictionary.com/reference/config/ | Firecrawl firecrawl_developer_search | 2026-12-01 |
| 6 | Color Modes – Salesforce Lightning Design System 2 | https://www.lightningdesignsystem.com/2e1ef8501/p/5826e4-color-modes | TinyFish fetch_content | 2026-12-01 |
| 7 | Design Tokens Explained with Examples – We.Inc | https://we.inc/guides/design-tokens | Apify apify/rag-web-browser | 2026-12-01 |
| 8 | Material Web – Theming | https://material-web.dev/theming/material-theming/ | Apify apify/rag-web-browser | 2026-12-01 |

## Cross-checks

- Cross-check (Apify rag-web-browser, we.inc guide): DTCG files use `$value`/`$type`, groups can set `$type` once, aliases use `{dotted.path}`, colors in 2025.10 are `{colorSpace, components}` objects, dimensions/durations are `{value, unit}` — AGREES with the DTCG spec scraped via Firecrawl. Secondary source also states 2025.10 was published as a final community group report (28 Oct 2025), not a W3C Recommendation; the scraped page itself was the drafts/preview copy.
- Cross-check (Apify rag-web-browser, material-web.dev Theming): reference → system → component token hierarchy AGREES with m3.material.io (TinyFish). Note: Material Web's CSS component tokens are not prefixed `comp`, unlike the `md.comp` naming on m3.material.io.
