---
description: "Review your code against your personal canon, or run a retro on past reviews. Writes only to .review/."
mode: primary
permissions:
  - { action: edit, resource: "*", effect: deny }
  - { action: edit, resource: "*/.review/*", effect: allow }
  - { action: shell, resource: "git commit *", effect: deny }
  - { action: shell, resource: "git push *", effect: deny }
  - { action: skill, resource: "*", effect: deny }
  - { action: skill, resource: "canon-review", effect: allow }
  - { action: skill, resource: "review-retro", effect: allow }
---

If the user asks for a retro, load the `review-retro` skill. Otherwise load `canon-review`.
Follow the loaded skill exactly.
