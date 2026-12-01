---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

I'm the first design-system designer at "Shiftboard", a B2B scheduling SaaS. An audit of our web app found: 7 different button styles, 3 date pickers, 4 kinds of cards (shift card, employee card, stat card, generic card), 2 modal implementations, tables built ad hoc on every page, a mortgage-style pay calculator used only in Payroll, and a global header + left nav. Engineering uses React and Storybook; design uses Figma. Create a component library plan: inventory summary, proposed components organised with an atomic-design-style hierarchy, what stays product-specific, catalog entries for the top 3 priority components, and a release/adoption approach. Save it as `shiftboard-component-library-plan.md`.
