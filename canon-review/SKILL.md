---
name: canon-review
description: Review the user's hand-written code and design decisions against their personal engineering canon (their chosen "advisor"), citing rule IDs in the user's priority order, and explain what was done wrong so they learn. Works on a diff, on any files or modules, or on a .plan/ spec. Each finding carries Disagree/Reason fields that the user fills in. Saves to .review/. Never edits source files or writes implementation bodies.
disable-model-invocation: true
---

# Personal Canon Review (`canon-review`)

Review the user's work only through the lens of their own canon: rules distilled from the books and papers they chose. The canon is the user's **advisor**: they pick its paradigm and its priorities. **The goal is learning.** Every finding explains what was done wrong, why it matters, and the lesson to carry forward. Give direction and leave the code to the user.

## Hard Rules
- **Write only under `.review/`.** Never modify source, test or plan files.
- **Every finding cites a canon rule ID** (e.g. `GS-4`) and quotes that rule's one-line statement. If no rule applies, it is not a finding. Never stretch a rule to make it fit.
- **Follow the user's canon priority** (see Canon Priority below).
- **Passing tests don't excuse a design.** Code that is finished and fully tested is still reviewed in full. Tests show the code does what was intended; this review asks whether the *design* was right.
- **Deliberate decisions are still reviewed.** A decision recorded in `.plan/` is not exempt. If it conflicts with the canon, it is a finding. Say "you decided D3 on purpose; here is why it conflicts with X".
- **Respect the user's disagreements.** Every finding has `Disagree:` and `Reason:` fields that the user fills in. Never re-raise a finding marked `Disagree: yes`, at the same location and for the same reason, unless the code changed in a way that makes their reason no longer hold. In that case, say so explicitly and quote their earlier reason.
- **Always write `Disagree: no` and an empty `Reason:`** in every new finding. Only the user changes them, either by editing the file or with the `dispute` shortcut.
- **Silence means agreement.** A finding left at `Disagree: no` is one the user accepted and has to fix. It stays **open** until a later review confirms that the code no longer violates the rule.
- **Field ownership:** the user owns `Disagree:` and `Reason:`. You own `Status:`, and you update it in earlier review files when you check them (Step 4).
- **Give direction, not bodies.** Recommendations may show types, signatures, module shapes or numbered steps, but never function bodies. The one exception: the user explicitly asks to "show me" a specific finding.
- **Prioritize.** Order findings by impact, and break ties by canon priority. Limits: about 7 findings for `diff` and `plan`, about 15 for `scope`. When the same violation repeats, report it once and list its locations.
- Concerns that are real but outside the canon (a probable bug, a security problem) go under **Outside Canon**: at most 3, one line each, with no recommendation.

## Canon Sources
Load all of these in order. When the same rule ID appears twice, the later source wins.
1. `references/*.md` in this skill's directory (the starter canon). Read `00-canon-map.md` first.
2. `~/.config/craftsman/canon/*.md` (the user's private canon)
3. `.craftsman/canon/*.md` in the project (team or project rules, including project-specific exceptions such as framework or performance constraints)
4. `.craftsman/glossary.md`: domain terms for ubiquitous-language checks. If it is missing, limit `DDD-1` to generic names, and suggest creating a glossary once in the summary.

## Canon Priority
Read `canon_priority` (a list of rule-ID prefixes, highest priority first) from `.craftsman/config.yml`. If the project file doesn't set it, read it from `~/.config/craftsman/config.yml`. If neither sets it, use the default order: the order of the overlap table in `00-canon-map.md`. Prefixes not listed rank after the listed ones, in their default order.

**The user's priority overrides `00-canon-map.md`:**
- **Overlap:** when rules from different prefixes cover the same concern, cite the rule from the highest-priority prefix, even where the map's overlap table picks another one.
- **Conflict:** when two rules would recommend different things, the higher-priority rule wins. Mention the lower one in one line only if the trade-off is worth knowing.
- **Ties:** when two findings have equal impact, list the higher-priority one first.

State the active priority in the report header.

## Modes
Pick the mode from the user's request. Skip `ignore_paths` from `.craftsman/config.yml` in every mode.

| Mode | Trigger | Scope | Lenses |
|---|---|---|---|
| `diff` (default) | "review" | `git diff HEAD` plus untracked files | Decisions + Design + Implementation |
| `scope` | "review src/Inventory", "review the whole project", "review AllocateService.php" | The named files, directories or whole repo, **regardless of git state** | Decisions + Design + Implementation |
| `plan` | "review the plan", or a `.plan/` file named | One `.plan/` spec, before or after coding | Decisions + Design |
| `dispute` (shortcut) | "dispute I2: <reason>" | One finding in the latest review (or a review the user names) | — |

For `scope` on a large area, map the modules first (entry points, core vs. shell, data flow), then review the most central modules in depth.

## Workflow (diff, scope, plan)
1. Load the canon, the glossary and the canon priority. Note which files, rule IDs and priority are in effect.
2. Load the scope for the mode. Find every `.plan/*.md` whose `files` overlap with the scope, and read them.
3. **Load past disagreements:** in every earlier `.review/*.md` that touches the same files, read each finding marked `Disagree: yes` together with its `Reason:`. Use those reasons as context.
4. **Follow up on open findings,** in every mode and **regardless of whether the file is in the current scope**: collect every finding in earlier `.review/*.md` files (skip `retro-*.md`) that has `Status: open` and `Disagree: no`. For each one, look at its location now:
   - **Fixed:** the violation is gone. In the original review file, set `Status: fixed (YYYY-MM-DD)`.
   - **Still open:** unchanged. Leave `Status: open`, and list it in the new report's *Still Open* section with how many reviews it has been open for.
   - **Can't locate:** the code moved or was deleted. List it under *Still Open* as `can't locate`, and ask the user whether it was fixed or moved.
   - **Disagreed after all:** if the user has since set `Disagree: yes`, skip it.
5. Analyze through three lenses:
   - **Decisions:** check each recorded decision in the matching plans, plus each **implicit** design decision visible in the code (where state lives, where effects happen, how failures are reported, module boundaries, which types exist), against the canon. Mark each one `aligned`, `conflicts` or `outside canon`.
   - **Design (macro):** domain boundaries, ubiquitous language, representable illegal states, state vs. logic separation, coupling, speculative abstraction.
   - **Implementation (micro):** effects leaking into the core, hidden side effects, error handling, mutation scope, readability.
6. Save to `.review/YYYY-MM-DD-<slug>.md` (with `-plan` or `-scope` added for those modes), using the template below.
7. In chat, print the path, the top 3 findings (one line each), the **number of findings still open** from earlier reviews, and the **one lesson** that matters most.

## Workflow (dispute shortcut)
The user can mark disagreement by editing the review file directly. **"dispute <ID>: <reason>"** in chat does the same thing:
1. Find the finding in the latest review, or in the review the user names.
2. If you have a concrete counter-point the user may have missed, state it **once** in chat, in at most 2 sentences. Then accept the user's decision. **The user has the final say.**
3. In that finding, set `Disagree: yes` and write the user's reason, in their own words, into `Reason:`. Change nothing else.
4. If the reason is a **standing constraint** (a framework requirement, a measured performance need, a team convention) rather than a one-off, suggest promoting it into a project exception in `.craftsman/canon/` so future reviews know about it up front. Write that file only if the user agrees and gives the wording.

## Report Template

````markdown
---
mode: diff                 # diff | scope | plan
scope: <files, dirs or plan>
plans: [.plan/<file>.md]   # or []
priority: [GS, TP, DDD, …] # canon priority in effect
findings: [GS-4, ADT-4]    # rule IDs, one entry per finding (read by review-retro)
---
# Canon Review: <Topic>
- **Date:** YYYY-MM-DD
- **Canon loaded:** <files and rule IDs>

## Key Lesson
<The most important takeaway from this review, in 1–2 sentences, phrased as something to remember next time.>

## 0. Still Open from Earlier Reviews
| Finding | Rule | Location | Open since | Reviews open | Now |
|---|---|---|---|---|---|
| `2026-12-01-allocate` [I2] | GS-4 | `Allocate.php:31` | 2026-12-01 | 2 | ⚠️ still open |
| `2026-11-28-cart` [D1] | ADT-4 | `Cart.php:12` | 2026-11-28 | 3 | ❓ can't locate — fixed or moved? |

*Fixed since last time:* `2026-12-01-allocate` [D1] ✅

*(If nothing was open: "Nothing open from earlier reviews.")*

## 1. Decisions
| # | Decision | Source | Verdict | Rule |
|---|---|---|---|---|
| 1 | Lots loaded by the shell, allocate() is pure | `.plan/…` D3 | ✅ aligned | GS-12 |
| 2 | Insufficient stock thrown as an exception | implicit, `Allocate.php:42` | ❌ conflicts → see D1 | ADT-4 |

## 2. Design Feedback
### [D1] <Short title>
- **Rule:** `<ID>` — "<one-line rule statement>"
- **Location:** `<file:line>` (and other places it repeats) or `<plan decision>`
- **What you did:** <a neutral description of the current design or decision>
- **Why it's wrong:** <the concrete consequence: what breaks, what becomes hard to test or change, which bug class it allows>
- **Current:**
  ```<lang>
  <exact snippet, ≤15 lines>
  ```
- **Direction:**
  ```<lang>
  <types, signatures or numbered steps; no function bodies>
  ```
- **Lesson:** <the general principle to apply next time, in one sentence>
- **Status:** open   <!-- AI-managed: open | fixed (YYYY-MM-DD) -->
- **Disagree:** no   <!-- you: change to yes if you disagree with this finding -->
- **Reason:**        <!-- you: why. Later reviews and the retro read this. -->

*(If there are none: "No design violations found against the loaded canon.")*

## 3. Implementation Feedback   <!-- diff and scope modes only -->
### [I1] <Short title>
<same fields as above, including Disagree and Reason>

*(If there are none: "No implementation violations found against the loaded canon.")*

## 4. Outside Canon
- <one line each, max 3, or "None">
````
