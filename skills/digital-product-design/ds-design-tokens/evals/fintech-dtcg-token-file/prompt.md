---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

We're building "Ledgerly", a budgeting web app (React) plus an iOS app. Right now our CSS has about 40 hard-coded hex values and random paddings (6px, 10px, 14px, 18px). Our brand blue is #1F5FD1, neutrals go from #FFFFFF to #111827, error red is #C62828, success green is #2E7D32. Please create a design token file in the W3C DTCG format with primitive, semantic and a few component tokens (button and input), including a spacing scale and two motion durations, and save it as `tokens/ledgerly.tokens.json`. Also save a short `tokens/README.md` that explains the tiers, the naming convention, and how a developer should pick a token.
