---
name: review-retro
description: Read past .review/ reports to find the user's recurring mistakes and where they disagreed with their advisor, and turn both into a short practice list. Use when the user asks for a review retro.
disable-model-invocation: true
---

# Review Retro (`review-retro`)

Turn review history into deliberate practice. Find what the user *keeps* getting wrong, not just what went wrong once, and look at where they keep disagreeing with their advisor (the canon).

## Hard Rules
- Read-only, except for writing the retro report under `.review/`.
- **Findings you disagreed with are not mistakes.** Leave every finding marked `Disagree: yes` out of the mistake counts.
- Report only patterns that appear in **at least 2 different reviews**. A one-off is not a pattern.
- Never edit the canon or the config. You may *suggest* changes.

## Workflow
1. Collect the last N reports (default 10, or "retro 20" for more). Skip `retro-*.md`. From each report, read:
   - the `findings:` frontmatter
   - each finding's rule ID, `Disagree:` and `Reason:`
   - the **Key Lesson**
   - the **Outside Canon** section
2. Count:
   - **mistakes:** findings marked `Disagree: no`, by rule ID
   - **follow-through:** how many accepted findings are `fixed` vs. still `open`, and the ones open the longest
   - **disagreements:** findings marked `Disagree: yes`, grouped by rule ID, with the user's reasons
   - recurring **Outside Canon** themes
3. Compare the older half of the window with the newer half and mark each mistake pattern improving, stable or worsening.
4. Save `.review/retro-YYYY-MM-DD.md`:

```markdown
# Review Retro: YYYY-MM-DD (last N reviews)

## Top Recurring Mistakes
### 1. <Rule ID — rule name> · <count>× · <improving | stable | worsening>
- **Examples:** <file:line> (<review>), <file:line> (<review>)
- **What keeps happening:** <one sentence>
- **Drill:** <a concrete exercise, or a self-check question to ask before the next review>

## Follow-Through
- **Fixed:** <n> of <m> accepted findings
- **Open longest:** <finding> (<rule>) — open for <k> reviews. Fix it, or mark `Disagree: yes` with a reason.

## Lessons So Far
- <the Key Lessons from the window, merged and de-duplicated, at most 5>

## Where You Disagreed with Your Advisor
| Rule | Times | Your reasons (short) | Suggestion |
|---|---|---|---|
| FCIS-5 | 3 | "Eloquent model only in controller", … | Promote to a project exception in `.craftsman/canon/` |
| GS-11 | 1 | "measured: loop 4× faster on hot path" | Keep as a one-off |

## Suggested Canon Changes (optional)
- <a rule disputed for the same reason 2 or more times → suggest a project exception, a narrower rule, or a different priority>
- <a recurring Outside Canon theme → suggest a new rule, with a possible source>
```

5. In chat, print the path, the top 3 mistakes, and any rule you disputed 2 or more times.
