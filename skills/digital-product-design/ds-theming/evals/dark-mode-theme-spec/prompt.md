---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

"Tandem" is a project-management web app with only a light theme. Our semantic tokens today: `color.bg.page` (#FFFFFF), `color.bg.card` (#F7F8FA), `color.text.primary` (#1A1D23), `color.text.secondary` (#5B6270), `color.border.default` (#D9DCE1), `color.brand` (#3D5AFE), `color.danger` (#D32F2F), and focus ring = `color.brand`. Some components use `#3D5AFE` directly. Produce a dark-mode theme specification: semantic-to-primitive mapping for light and dark, surface/elevation layering for dark, the switching mechanism in CSS and Figma, the contrast checks to run, and migration steps for components using raw hex. Save as `tandem-dark-theme-spec.md`.
