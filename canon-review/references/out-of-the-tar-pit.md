# Out of the Tar Pit — Ben Moseley & Peter Marks (2006)

**Core claim:** most software complexity is *accidental*, and it comes mainly from **state** and **control** (the order in which things happen). The paper's proposed remedy is Functional Relational Programming: essential state in relations, logic as pure functions and declarative rules, and accidental concerns kept apart.
*(Functional Core / Imperative Shell is a separate idea by Gary Bernhardt. See `functional-core-imperative-shell.md`.)*

## Rules

- **TP-1 — Store only essential state.** Persist only data the domain gives you. Anything derivable from it (totals, "phase" flags, cached copies) is computed, not stored, unless a measured performance need is documented next to it.
  *Flag:* a stored field that can be recomputed from other fields; a status flag that duplicates what the data already implies. (A sum-type state that carries its own data, per `ADT-1`, is essential state, not a duplicate.)

- **TP-2 — Keep essential logic free of accidental concerns.** Business rules must not be mixed with caching, persistence mechanics, retry logic or performance tricks.
  *Flag:* a domain function that also handles cache invalidation, ORM sessions or batching.

- **TP-3 — Avoid unnecessary control.** Do not impose an execution order the domain does not require: steps sequenced only because of how the code was written, phase flags that drive control flow, or ordering that two independent computations don't need. (For loops over collections, cite `GS-11`.)
  *Flag:* a workflow that runs independent steps in a fixed order and uses flags to track which have run; logic that only works when it is called in a particular sequence.
