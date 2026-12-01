---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Here is our current mobile checkout (described): 1) Cart page with tiny grey 'Continue' text link at the bottom; 2) Address form that clears all fields if postcode is invalid and shows 'Error 422'; 3) Payment page with no indication while the card is processed (takes ~8 seconds), users often tap 'Pay' twice; 4) Order confirmation shown only as a toast that disappears after 2 seconds; 5) No way to go back from payment to edit the address without restarting. Do a heuristic review and propose interaction fixes. Save as checkout-review.md.
