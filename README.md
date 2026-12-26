# Craftsman Skills (`craftsman-skills`)

A small [Agent Skills](https://agentskills.io) pack for engineers who **write their production code by hand** and want AI as an **advisor**, not an author.

You plan and write the code, and you write some of the tests too. AI grills you on your plan before you start, writes the tests you hand over from **what you meant the code to do**, and reviews your work against your own functional-first engineering canon.

---

## The Loop

```text
[0. grill-me] ─▶ [1. You code by hand] ─▶ [2. write-tests] ─▶ [3. canon-review] ─▶ (every ~10 reviews) [retro]
 you answer,       functional core,        you pick which       rule-cited             recurring mistakes
 intent note       imperative shell        tests are yours;     direction only         → practice drills
 saved                                     AI writes the rest
```

## Skill Flow

```mermaid
flowchart TD
    S([New feature or change]) --> G{{craftsman-grill agent<br/>skill: grill-me}}
    G --> G1[One question at a time:<br/>outcome, data, rules, boundaries,<br/>edges, scope, test ownership]
    G1 --> G2[/".plan/YYYY-MM-DD-slug.md<br/>lightweight spec: intent, decisions,<br/>out of scope, test ownership"/]
    G2 --> A[You write the code by hand]
    G2 -. optional .-> PR{{craftsman-review agent<br/>canon-review: plan mode}}
    PR -. decisions checked before coding .-> A

    A --> C{{craftsman-tests agent<br/>skill: write-tests}}
    C --> O{2 or more untested<br/>features or cases?}
    O -- Yes --> O1[AI asks: which do you<br/>want to write yourself?]
    O -- No, or settled in .plan/ --> C1
    O1 --> C1[Run the suite first: baseline]
    C1 --> C2[Write AI-owned tests from .plan/:<br/>intent + decisions, skip out of scope,<br/>add edge cases, run them]
    C2 --> R[/"Report in chat"/]

    R --> F[❌ Failing new tests]
    R --> X[⚠️ Existing tests your change broke]
    R --> Q[❓ Questions on undefined behavior]
    R --> Y[✍️ Yours to write]
    R --> OK[✅ Added and passing]

    F --> F1{Bug in my code,<br/>or wrong AI assumption?}
    F1 -- Bug --> FIX[You fix the code by hand]
    F1 -- Wrong assumption --> T1[You tell the agent:<br/>the test is wrong, update it]

    X --> X1{Old test outdated,<br/>or my change wrong?}
    X1 -- Outdated --> T2[You tell the agent to update it]
    X1 -- Change is wrong --> FIX

    Q --> Q1[You answer] --> T3[Agent writes the test]

    Y --> Y1[You write your tests] --> Y2[Say: check my tests<br/>AI lists missing cases, writes nothing]
    Y2 --> Y3[You add what's missing] --> G0

    FIX --> C
    T1 --> G0
    T2 --> G0
    T3 --> G0
    OK --> G0{All green?}
    G0 -- No --> C
    G0 -- Yes --> D{{craftsman-review agent<br/>skill: canon-review}}

    D --> D1[Load canon: 00-canon-map first, pack refs<br/>→ ~/.config/craftsman/canon/ → .craftsman/canon/ + glossary]
    D1 --> D0[Follow up on ALL open findings from earlier reviews:<br/>fixed → mark fixed · unchanged → still open]
    D0 --> D2[Review the diff + matching .plan/:<br/>Decisions, Design, Implementation lenses<br/>passing tests don't excuse a design]
    D2 --> D3[/".review/YYYY-MM-DD-slug.md<br/>key lesson, decision verdicts,<br/>what you did → why it's wrong → direction → lesson"/]
    D3 --> DS{Agree with each finding?}
    DS -- Disagree --> DP[You set Disagree: yes + Reason<br/>on that finding in the review file<br/>or chat: dispute I2: reason]
    DP --> DP1[/"Kept in the review file:<br/>later reviews respect your reason"/]
    DS -- Agree --> E[You apply the direction by hand]
    E -- Code changed --> C
    E -- Done --> H[Commit]

    H -. every ~10 reviews .-> RT{{craftsman-review agent<br/>skill: review-retro}}
    DP1 -. counted separately .-> RT
    RT --> RT1[/".review/retro-YYYY-MM-DD.md<br/>top recurring mistakes + drills,<br/>where you disagreed with your advisor"/]
    RT1 -. practice the drills .-> S

    ANY([Any time: existing or old code]) --> SC{{craftsman-review agent<br/>canon-review: scope mode}}
    SC --> SC1[/".review/YYYY-MM-DD-slug-scope.md<br/>design decisions in finished, tested code"/]
    SC1 --> E
```

### The Same Flow in Words

0. **`grill-me`** (`craftsman-grill` agent) interviews you about your plan, one question at a time: outcome, data, rules and expected failures, core vs. shell, edge cases, scope, and which tests you'll write yourself. It never proposes the solution unless you ask. It saves a lightweight spec to `.plan/`: intent note, any signatures you stated, decisions, out of scope, and test ownership.
1. **Code it.** You write the production code yourself.
2. **`write-tests`** (`craftsman-tests` agent):
    - **Ownership first.** If there are 2 or more untested features or cases (and the plan hasn't already settled who writes what), it asks which ones you want to write yourself.
    - It runs the suite, writes tests **only for its own share**, from your `.plan/` spec (not your implementation): intent note for behavior, decisions for edge cases, and nothing for what's out of scope. It adds edge cases, runs them, and reports:
        - **❌ Failing:** you decide. A bug means you fix the code. A wrong AI assumption means you tell the agent the test is wrong.
        - **⚠️ Existing tests broken:** you decide whether the old test is outdated or your change is wrong.
        - **❓ Questions:** you answer, and the agent writes the test.
        - **✍️ Yours to write:** you write them, then say **"check my tests"**. The AI lists missing cases and weak assertions, and writes no code.
        - **✅ Passing:** nothing to do.

    Repeat until everything is green.

3. **`canon-review`** (`craftsman-review` agent) reviews your code **and your design decisions** against your canon, and saves a report in `.review/`. That includes the decisions in your `.plan/` and the ones that are only implicit in the code. Passing tests don't exempt a design, and decisions you made on purpose are still checked. Each finding explains **what you did, why it's wrong, the direction to take, and the lesson** to remember, and the report opens with one **key lesson**. You apply the direction yourself. If that changes the code, go back to step 2.
    - **`diff` mode** (default, `review`): the changes you just made.
    - **`scope` mode** (`review src/Inventory`, `review the whole project`): any files, modules or the whole repo, regardless of git state. Use it for old or finished code.
    - **`plan` mode** (`review the plan`): checks a `.plan/` spec's decisions before you code (cheapest time to change them) or afterwards.
    - **Disagree?** Every finding ends with two fields for you:
        ```markdown
        - **Disagree:** yes
        - **Reason:** the Eloquent model never leaves the controller
        ```
        **If you leave them alone, you agree** and the finding is yours to fix. It stays open, and **every** later review checks it again, even if you never touch that file, until the code is fixed. Each report starts with a _Still Open_ table. To disagree, edit the fields in the file, or say `dispute I2: <your reason>` in chat (the advisor may give one counter-point, then fills in the same fields). You have the final say. Later reviews read your reason and won't re-raise the same finding for the same reason, and the retro leaves it out of your mistake counts. If the reason is a standing constraint (a framework requirement, a measured performance need), it suggests turning it into a project exception in `.craftsman/canon/`.
4. **Commit.**
5. **Every ~10 reviews, run `review-retro`.** It finds your top recurring mistakes (findings you disagreed with excluded), shows your follow-through (fixed vs. still open), gives you drills, merges your Key Lessons, and shows where you keep disagreeing with your advisor. A rule you dispute repeatedly is a sign to add a project exception, narrow the rule, or change your priority.

### Why an Intent Note?

Tests generated by reading your code describe what the code _does_, bugs included: an off-by-one becomes a green test. Tests generated from what you _meant_ can actually catch your mistakes. `grill-me` produces it for you as part of the `.plan/` spec, or you can write 2–5 lines yourself (a commit message works).

### Ground Rules

- **AI is an advisor.** It asks before it tells, and it never designs your solution unless you ask.
- **AI never edits production code.** OpenCode permissions enforce this.
- **You keep writing tests.** You choose which cases are yours, and AI only checks them.
- AI never changes a test's expected result to match your code, and never "fixes" an existing test your change broke. It reports both, and changes a test only when you say the test is wrong.
- Undefined behavior becomes a question for you, not a test with a guessed answer.
- Reviews give direction (types, signatures, steps), not function bodies, and explain what was wrong so you learn from it.
- **You have the final say.** Mark any finding `Disagree: yes` with a `Reason:`. The reason stays in the review file and later reviews respect it.
- **Scope:** the pack covers the code you write by hand. Scaffolding you generate with your normal agent (e.g. showcase layouts) can be excluded with `ignore_paths`.

---

## Installation

### 1. Skills

```bash
npx skills add virgiawan/craftsman-skills       # project-local
npx skills add virgiawan/craftsman-skills -g    # global
```

Each skill sets `disable-model-invocation: true`, so none of them triggers on its own. They load through the agents below, or when you name them explicitly.

### 2. Agents

```bash
mkdir -p ~/.config/opencode/agents
cp opencode/agents/*.md ~/.config/opencode/agents/
```

| Agent              | Skills                         | May write                |
| ------------------ | ------------------------------ | ------------------------ |
| `craftsman-grill`  | `grill-me`                     | `.plan/` only. No shell. |
| `craftsman-tests`  | `write-tests`                  | Test files only          |
| `craftsman-review` | `canon-review`, `review-retro` | `.review/` only          |

- Switch agents with **Tab** (or the agent picker).
- **Adjust the test-file patterns** in `craftsman-tests.md` to match your stack. Patterns match the full normalized path, and `*` also matches `/`.
- The agents use OpenCode's ordered `permissions` rules (the last matching rule wins). On older versions that use the `permission:` object form, translate them, for example:
    ```yaml
    permission:
        edit: { "*": deny, "*/tests/*": allow, "*Test.php": allow }
    ```

### 3. Per-Project Setup (optional)

```bash
mkdir -p .craftsman
cp <pack>/examples/craftsman/config.yml   .craftsman/config.yml    # test command, mutation testing, ignore_paths
cp <pack>/examples/craftsman/glossary.md  .craftsman/glossary.md   # domain terms for canon-review
echo ".review/" >> .gitignore      # keep reviews private; commit .plan/ and .craftsman/ (plans are living documentation)
```

### 4. Optional: Behavioral Guardrails in `AGENTS.md`

Community-written guardrails inspired by Andrej Karpathy's observations on LLM coding pitfalls. **Review them before installing.** This text becomes part of every prompt.

```bash
REF=<commit-sha-you-reviewed>     # pin it; never pull from main
curl -sL "https://raw.githubusercontent.com/multica-ai/andrej-karpathy-skills/$REF/CLAUDE.md" -o /tmp/guardrails.md
less /tmp/guardrails.md
mkdir -p ~/.config/opencode
cat /tmp/guardrails.md >> ~/.config/opencode/AGENTS.md    # append; never overwrite your existing rules
```

---

## Daily Usage

**0 — Grill** (`craftsman-grill`):

```text
I'm adding stock allocation: allocate an order line from lots, oldest expiry first.
```

Answer the questions. You get `.plan/2026-12-04-allocate-stock.md`.

**1 — Code** it yourself.

**2 — Tests** (`craftsman-tests`): `write tests`. It picks up the matching `.plan/` file automatically. Say which cases are yours, judge the ❌ / ⚠️ / ❓ items, write your own tests, then say `check my tests`.

**3 — Review** (`craftsman-review`):

```text
review                          # diff mode: what you just changed
review src/Inventory            # scope mode: any code, even old, finished, tested code
review the whole project        # scope mode: maps modules first, then reviews the core in depth
review the plan                 # plan mode: your .plan/ decisions, before or after coding
```

Start with the **Key Lesson**, check the **Decisions** table, then apply the direction yourself. Disagree with a finding? Set `Disagree: yes` and write your `Reason:` in the file, or say `dispute I2: <reason>`.

**Retro** (`craftsman-review`): `retro`, about every 10 reviews.

---

## Your Canon: Choose Your Advisor

The canon is the advisor you hire. Its books, papers and priorities decide what the review cares about. Swap the reference files to hire a different advisor (strict DDD, performance-first, your team's conventions), and the workflow stays the same.

### Set Your Advisor's Priorities

When rules from different sources overlap or conflict, `canon_priority` decides which one wins. Set it per project in `.craftsman/config.yml`, or as your personal default in `~/.config/craftsman/config.yml`:

```yaml
canon_priority:
    - GS # 1. Grokking Simplicity
    - TP # 2. Out of the Tar Pit
    - DDD # 3. Domain Modeling Made Functional
```

- **Overlap:** the rule from the highest-priority prefix is cited, overriding the default table in `00-canon-map.md`.
- **Conflict:** the higher-priority rule wins.
- **Ties:** when findings have equal impact, higher-priority ones are listed first.
- **Unlisted prefixes** (e.g. ADT, FCIS, YAGNI) rank after the listed ones.

`grill-me` also asks about your top-priority rules first.

### The Starter Canon

The starter canon is **functional-first**: immutable data, pure functions, expected failures as values, effects at the edges, and classes used as packaging. Where a source's OO advice conflicts with that, the functional reading wins. Framework-mandated shapes in the shell (controllers, jobs, ORM models) are fine as long as they stay out of the core.

Rules load from three places. When the same rule ID appears more than once, the later location wins:

1. `canon-review/references/`: the starter canon shipped with this pack
2. `~/.config/craftsman/canon/`: **your private canon** (book notes you don't want to publish)
3. `.craftsman/canon/`: project or team rules

Rule-writing guidelines:

- Give every rule a **stable ID** (`TP-1`, `DDD-2`). Reviews cite it, and the retro counts it.
- Write rules to be **falsifiable**. Each rule gets one line, plus a `*Flag:*` line describing what a violation looks like in code.
- **Attribute accurately.** If you can't name the source, the rule is probably your opinion, which is fine, but label it that way.
- When you add a rule that overlaps an existing one, add it to the overlap table in `00-canon-map.md`.

Starter canon (start with `00-canon-map.md`: paradigm, shared vocabulary, which rule to cite when rules overlap, resolved tensions):

| File                                  | IDs               | Source                           |
| ------------------------------------- | ----------------- | -------------------------------- |
| `out-of-the-tar-pit.md`               | TP-1..3           | Moseley & Marks                  |
| `functional-core-imperative-shell.md` | FCIS-1..5         | Bernhardt; the Decider pattern   |
| `algebraic-data-types.md`             | ADT-1..4          | Minsky; King; Wlaschin           |
| `ddd-invariants.md`                   | DDD-1..4, YAGNI-1 | Evans; Wlaschin (functional DDD) |
| `grokking-simplicity.md`              | GS-1..13          | Normand                          |

## Credits

`grill-me` is inspired by Matt Pocock's skill of the same name ([mattpocock/skills](https://github.com/mattpocock/skills)), adapted here as an advisor that saves an intent note.

## License

MIT
