# Grokking Simplicity — Eric Normand (2021)

**Core claim:** split code into **actions** (depend on *when* or *how many times* they run), **calculations** (same inputs → same output, no effects) and **data** (inert facts). Then keep actions few and small, organize code into layers that each have one level of detail, and manage time explicitly when code runs concurrently.
*(For how these rules overlap with FCIS, Tar Pit and DDD, and which one to cite, see `00-canon-map.md`.)*

## Part 1 — Actions, Calculations, Data

- **GS-1 — Know which kind each function is.** If a function's result or effect depends on when it is called or how often, it is an action, even if it looks like a calculation.
  *Flag:* a function with a pure-looking name (`calculateTotal`, `isEligible`) that reads the clock, a global, the DB or mutable fields, or that logs or emits. (Reading fields of an immutable object is fine.)

- **GS-2 — Make inputs and outputs explicit.** Inputs arrive as arguments; outputs leave as return values. Implicit inputs (globals, mutable fields, the environment) and implicit outputs (mutating arguments, writing globals, side effects) turn a calculation into an action.
  *Flag:* a function that mutates an argument passed to it; returns `void` but changes shared state; reads configuration or the request from a global.

- **GS-3 — Actions spread, so extract calculations out of them.** Calling an action makes the caller an action too, all the way up. Keep the action at the edge and pull the decision logic out into calculations.
  *Flag:* a long function with one DB or HTTP call in the middle, which makes all of its business logic untestable without mocks.

- **GS-4 — Copy-on-write for data you own.** Never mutate in place. Read freely, and to change something, copy it, modify the copy and return the copy.
  *Flag:* `array_push`, `sort()` or `$obj->x = …` on data that the caller also holds; a "calculation" that changes its input.

- **GS-5 — Defensive copying at untrusted boundaries.** When data crosses to or from code you don't control (legacy modules, third-party libraries), deep-copy it on the way in and on the way out.
  *Flag:* storing a reference received from a legacy or vendor API, or handing your internal structure to one without copying.

## Part 1 — Stratified Design

- **GS-6 — Straightforward implementations.** A function body calls functions at a similar level of detail. Do not mix domain operations with low-level loops or index arithmetic in the same body.
  *Flag:* `applyDiscount()` that calls `isEligible($cart)` and then hand-loops `for ($i = 0; …)` over raw arrays.

- **GS-7 — Respect the abstraction barrier.** Code above a barrier does not know the data structure below it. It uses the barrier's operations.
  *Flag:* callers reaching into raw structure (`$cart['items'][$i]['price']`) instead of using the cart module's functions.

- **GS-8 — Keep the interface minimal; keep layers comfortable.** Build new behavior on top of the barrier's existing operations instead of adding to the barrier, unless the barrier truly cannot express it. Lower layers are the most reused and should change least.
  *Flag:* a barrier module that grows one specialized function per use case.

## Part 2 — First-Class Abstractions

- **GS-9 — An implicit argument in a function name becomes an explicit argument.** When **existing** near-duplicate functions differ only by a word in their name, that word is an argument, typed as an enum rather than a string (`ADT-1`). This applies to plain data and utility code. On domain entities, named domain operations win (`DDD-2`).
  *Flag:* `withTimeoutMs`, `withRetryCount`, `withBackoffMs` on a plain config value, each copying the same logic → `with(ConfigField $field, int $value)`.

- **GS-10 — Replace the body with a callback.** When **existing** functions (two or more) share the same before/after code (try/catch, logging, loops, transactions), extract the shared part and pass the varying body in as a function. Doing this for duplication you only predict is `YAGNI-1`.
  *Flag:* the same `try { … } catch { log; report; }` wrapper copied around different bodies.

- **GS-11 — Use functional iteration.** Express collection logic as clear `map` / `filter` / `reduce` steps, each with a named purpose, rather than one loop with several mutable accumulators.
  *Flag:* a `foreach` that filters, transforms and sums at once into variables declared outside the loop.

## Part 2 — Time & Architecture

- **GS-12 — Onion architecture.** Interaction layer (actions: DB, API, UI) → domain layer (calculations of business rules) → language layer (utilities, the standard library). The domain layer never calls into the interaction layer.
  *Flag:* a domain class or function that injects or calls a repository, HTTP client or mailer to make its decision.

- **GS-13 — Reduce what timelines share, then coordinate the rest.** Draw the timelines: every async callback, job or request is one. Each shared resource (a global, a cache key, a DB row, the DOM) is a place where ordering bugs can happen. First remove the sharing (pass values, use locals); coordinate only what is left (queue, lock, "cut" and wait for all).
  *Flag:* two async callbacks or jobs that read-modify-write the same variable or row; code that assumes independent async calls finish in a particular order.
