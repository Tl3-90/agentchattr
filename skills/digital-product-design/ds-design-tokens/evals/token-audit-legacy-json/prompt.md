---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Our design system "Harbor" stores tokens in a legacy Style Dictionary JSON file. Here is an excerpt:

```json
{
  "color": {
    "blue": { "value": "#0057B8" },
    "button-blue": { "value": "#0057B8" },
    "Primary": { "value": "{color.blue.value}" },
    "primary": { "value": "#0057b8" },
    "red-text": { "value": "#D0021B" },
    "gray.light": { "value": "#F2F2F2" }
  },
  "spacing": { "small": { "value": "7px" }, "medium": { "value": "16" } }
}
```

Audit it against the DTCG format and token-naming best practice, then write a migration plan with a corrected DTCG version of this excerpt. Save everything to `harbor-token-audit.md`.
