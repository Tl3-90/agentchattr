# Research Budget — Digital Product Design skills

Set before any paid scraper call. Approved by the user on 2026-12-01.

## Caps

| Tool | Cap | Price basis (from each tool's own rate data) |
|---|---|---|
| TinyFish | $0.75 cash | Search $0.005/query, Fetch $0.001/URL (Builder rates; Hobby is $0). No Deep Research ($2/run), no Datasets ($0.10/row). Wallet at start: $6.792 |
| Apify | $0.50 cash | `apify/rag-web-browser` (listed FREE; compute only, ~0.007 CU per run) |
| Firecrawl | 150 credits | Search and scrape billed per request; `max_credits` / `maxCredits` caps set on every paid call |
| **Total** | **~$1.25 + 150 Firecrawl credits** | |

## Split by area (each research agent gets one slice)

| Area | Skills | TinyFish | Apify | Firecrawl |
|---|---|---|---|---|
| UX Design | 8 | $0.25 | $0.15 | 50 credits |
| UI Design | 11 | $0.25 | $0.15 | 50 credits |
| Design Systems | 12 | $0.25 | $0.20 | 50 credits |

## Tool roles (complementary, not fallback)

| Role | Tool |
|---|---|
| Discovery — find authoritative sources per subtopic | TinyFish search |
| Bulk reading — read source pages (≤10 per call) | TinyFish fetch |
| Specs, standards, PDFs, structured answers | Firecrawl scrape / search |
| Independent cross-check of key claims | Apify `rag-web-browser` (separate fetch path) |

## Rules

- Free/cheap calls first; test before any batch.
- Never repeat a failed (tool, site) pair; log it and route to another tool.
- Stop each tool at its cap, even if research is incomplete.

## Ledger

Totals from each research agent's call log. TinyFish dollar figures are estimates from the listed rates, not wallet-confirmed.

| Area | TinyFish | Apify (rag-web-browser) | Firecrawl |
|---|---|---|---|
| UX | 8 searches, 30 URLs, ~$0.07 | 8 calls, 6 usable | 1 search, 5 scrapes, 7 credits |
| UI | 12 searches, 40 URLs, ~$0.10 | 7 calls, 7 usable | 1 search, 7 scrapes, 9 credits |
| Design Systems | 12 searches, 40 URLs, ~$0.10 | 12 calls, 6 usable cross-checks | 4 searches, 4 scrapes, 1 developer search; 12 credits reported (developer search cost not reported) |
| **Total** | **~$0.27 of $0.75** | **27 calls, compute only** | **28 credits reported of 150** |

All three tools stayed under their caps. Failures were logged and rerouted to a different tool, never retried on the same tool and site.
