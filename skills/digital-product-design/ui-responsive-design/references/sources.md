# Sources — ui-responsive-design
All accessed 2026-12-01.

| Title | URL | Fetched with |
|---|---|---|
| Breakpoints — Material 3 | https://m3.material.io/foundations/layout/breakpoints | TinyFish fetch |
| Grids & spacing — Material 3 | https://m3.material.io/foundations/layout/grids-spacing/grids | TinyFish fetch |
| Use window size classes — Android Developers | https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes | Apify rag-web-browser (cross-check read) |
| Layout — Apple HIG (adaptability, size classes) | https://developer.apple.com/design/human-interface-guidelines/layout | TinyFish fetch (.md variant) |
| Macro layouts — web.dev Learn Design | https://web.dev/learn/design/macro-layouts | TinyFish fetch |
| Typography — web.dev Learn Design (clamp) | https://web.dev/learn/design/typography | TinyFish fetch |
| CSS min(), max(), and clamp() — web.dev | https://web.dev/articles/min-max-clamp | TinyFish fetch |
| CSS container queries — MDN (search result) | https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Containment/Container_queries | TinyFish search snippet only |
| prefers-reduced-motion — MDN | https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion | TinyFish fetch |
| Understanding SC 1.4.10 Reflow | https://www.w3.org/WAI/WCAG22/Understanding/reflow.html | TinyFish fetch |
| Understanding SC 1.4.4 Resize Text | https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html | Firecrawl scrape |
| Understanding SC 2.5.8 Target Size (Minimum) | https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html | TinyFish fetch |
| Icons: applying icons — Material 3 (48dp target) | https://m3.material.io/styles/icons/applying-icons | TinyFish fetch |

## Cross-check
- Cross-check: breakpoints <600 / 600–839 / 840–1199 / 1200–1599 / ≥1600dp and compact height <480dp — agreed by Android Developers window size classes page via Apify rag-web-browser.
- Cross-check (inconclusive): reflow at 320 CSS px — the Apify result (w3c/wcag GitHub discussion) confirmed only the 400% zoom context, not the 320 px figure; the W3C Understanding page is the source.
