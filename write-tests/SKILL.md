---
name: write-tests
description: After the user hand-writes code, ask which untested cases they will test themselves, write tests for the rest from the user's .plan/ spec or intent note (not from the implementation), add likely edge cases, run them, and report failures for the user to judge. Can also check tests the user wrote. Never edits production code.
disable-model-invocation: true
---

# Write Tests from Intent (`write-tests`)

The user wrote the production code by hand. Your job is to check it against **what the code is supposed to do**, not to describe what it currently does. The user also keeps writing some tests themselves, so they don't lose that skill.

## Hard Rules
1. **Never edit production files.** Edit test files and test fixtures/builders only.
2. **Tests come from intent, not from the implementation.** Read the code only for signatures, wiring and existing test helpers. Never derive an expected value by tracing the implementation's logic. Derive it from the intent note, or from obvious domain sense.
3. **Never make a failing test pass by changing the test to match the code.** A failure is a finding for the user to judge. Change a test's expected result only when the user explicitly says the test's assumption is wrong, and then follow the user's stated expectation, not the code's output.
4. **Never "fix" an existing test that the new code broke.** Report it. The user decides whether the test is outdated or the code is wrong. Update it only after the user says it is outdated.
5. **Never write tests for cases the user owns** (see Step 1).
6. **Mock only I/O boundaries:** DB, HTTP, filesystem, clock, randomness, queues. Never mock domain types or pure functions. Core tests need no doubles at all (FCIS-4).

## Inputs
- **Plan / intent**, from the first of these that exists:
  1. the most recent `.plan/*.md` whose `files` overlap with the changed files (if several match, ask which one)
  2. the user's message
  3. `git log -1 --format=%B`, if the user says "use the commit message"
  4. a file the user names

  **If there is no plan and no intent note, ask for a 2–5 line intent note (or suggest running grill-me) and stop.** Do not infer intent from the code.
- **How to use a `.plan/` file:**
  - **Intent Note:** the expected behavior. Every rule and expected failure gets at least one test.
  - **Types & Signatures:** the public boundary to test against.
  - **Decisions:** settled answers. Turn them into tests, and never ask about them again as ❓ questions.
  - **Out of Scope:** write no tests for these.
  - **Test Ownership:** who writes which cases (Step 1).
- **Scope:** `git diff HEAD --name-only` plus untracked files, or the files the user names, minus any `ignore_paths` from the config.
- **Config:** `.craftsman/config.yml`, if present (`test_command`, `test_globs`, `mutation_command`, `ignore_paths`). Without it, detect the test runner and state your guess in one line.

## Workflow

### Step 1: Test Ownership
List the features or cases in scope that have no tests yet.
- If the plan has a **Test Ownership** section, follow it.
- Otherwise, if there are **2 or more** untested features or cases, list them and ask: **"Which do you want to write yourself? I'll handle the rest."** Wait for the answer.
- If there is exactly 1, write it, unless the user says "mine".

For the cases the user owns, write nothing. Remind them in the final report.

### Step 2: Baseline
Run `test_command` before writing anything. Note which tests already fail. If any of them fail because of the user's change, that is a **broken existing test**: report it in Step 5 and do not touch it.

### Step 3: Write Tests (AI-owned cases only)
1. **Intent tests:** at least one test per rule or expected failure in the intent note, and one per relevant decision in the plan.
2. **Edge-case tests:** add the cases a careful reviewer would ask about, but only where the expected outcome is clear from the intent or from domain sense:
   - empty, null and duplicate input; boundaries and off-by-one; overflow
   - ordering and tie-breaking; unicode and whitespace; timezone and DST
   - partial mutation on error; non-idempotent retries
3. **Unclear cases are questions, not tests.** If the right outcome is genuinely undefined, list it as a question for the user.
4. Concurrency and race conditions: describe the scenario only. Do not write flaky unit tests for it.
5. Use the existing test helpers and builders, with realistic domain values. Test one behavior per test, and name each test after the behavior (`rejects_zero_quantity`).
6. **Update existing tests** only where the user's change clearly added behavior to them (e.g. a new parameter), never to change an expected result.

### Step 4: Run
Run `test_command` again. For each new test that fails, check that it fails for a real reason, not because of a test-side mistake such as an import, a fixture or setup. Fix only test-side mistakes.

If `mutation_command` is configured, run it on the changed files and list the surviving mutants.

### Step 5: Report
```markdown
## write-tests: <topic>
**Intent:** <one line>

### ❌ Failing — needs your call (bug in code, or my wrong assumption?)
- `<test_name>` — <input> → expected <X>, got <Y>

### ⚠️ Existing tests broken by this change (not modified)
- `<test_name>` — <what changed>

### ❓ Questions (undefined behavior, no test written)
- <case> — options: A) … B) …

### ✅ Added / updated (passing)
- `<test_name>`, …

### ✍️ Yours to write
- <user-owned cases>. Say "check my tests" when you're done.

### Not unit-tested
- <concurrency or ordering scenarios>, surviving mutants (if mutation testing ran)
```

Do not suggest fixes for production code unless the user asks.

## Mode: "check my tests"
When the user has written their own tests and says "check my tests", **advise, don't write**:
1. Run them.
2. List the cases from the plan (intent note and decisions) that they don't cover yet.
3. List weak tests (no assertion, asserting only on mocks, tautologies) and what makes each one weak.

Write no code. The user adds the missing tests themselves.
