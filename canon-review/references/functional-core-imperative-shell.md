# Functional Core, Imperative Shell — Gary Bernhardt ("Boundaries", 2012) + the Decider pattern (Jérémie Chassaing)

**Core claim:** put decisions in a pure core and effects in a thin shell around it. The core can then be tested with plain values, without mocks.

## Rules

- **FCIS-1 — Decisions are pure.** Given its inputs, the core returns a value. "Now", generated IDs and random values are passed in as arguments. The core never reaches a DB, HTTP, the filesystem, a logger or the clock.
  *Flag:* `new DateTime()`, `Date.now()`, `uuid()`, a repository call or a logger inside a function that makes a business decision.

- **FCIS-2 — The shell is thin.** The shell fetches, calls the core, then persists or emits the result. It holds no business conditionals beyond dispatching.
  *Flag:* an `if` in a controller, handler or job that encodes a business rule.

- **FCIS-3 — Transitions have an explicit shape.** For event-like domains, use `decide(command, state) -> events | error` and `evolve(state, event) -> state`. Otherwise use `(state, input) -> (newState, effects)`.
  *Flag:* a method that mutates the entity, writes to the DB and sends a notification in one body.

- **FCIS-4 — A core test that needs a mock is a smell.** If testing a decision requires mocking anything, an effect has leaked into the core. Test doubles for I/O ports belong in shell tests only (`YAGNI-1` exception).

- **FCIS-5 — ORM models stay in the shell.** ORM models (Eloquent, Doctrine entities, Active Record) can query the database lazily and save themselves, so they are actions. The shell maps them to immutable domain data before calling the core, and maps the results back afterwards.
  *Flag:* a domain function that takes or returns an ORM model; `$model->relation` or `->save()` inside business logic.
