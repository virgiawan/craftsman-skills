# Domain-Driven Design, Functional Style — Eric Evans (2003) + Scott Wlaschin, *Domain Modeling Made Functional* (2018) + YAGNI (Extreme Programming)

**Core claim:** the code should speak the domain's language and protect the domain's rules itself, rather than relying on every caller to remember them. Applied functionally, domain types are immutable records and sum types, and domain behavior is pure functions.

## Rules

- **DDD-1 — Use the ubiquitous language.** Names of types, functions and variables match the terms in `.craftsman/glossary.md`. Generic technical nouns (`Manager`, `Processor`, `Helper`, `Data`, `Util`, `Info`) are findings.

- **DDD-2 — Encapsulate invariants.** Smart constructors and transition functions reject invalid states, so a caller cannot skip validation. Transitions are named domain functions that **return a new value or an error value** (`ship(Order $o, DateTimeImmutable $at): ShippedOrder|ShipError`) rather than mutating in place (`GS-4`, `ADT-4`).
  *Flag:* public setters on entities that have rules; generic `set($field, $value)` on an entity; validation that lives only in a controller or form request.

- **DDD-3 — An aggregate is a consistency boundary.** One transaction modifies one aggregate. Rules that span aggregates use references by ID plus domain events or eventual consistency. **The shell** loads the aggregate through its repository, calls the domain and saves the result. Entities and domain services never call repositories themselves (`GS-12`).
  *Flag:* one service method that loads and changes several aggregates to keep them in sync; an entity or domain service that receives a repository.

- **DDD-4 — Use value objects for concepts that have rules.** `Money`, `Quantity`, `EmailAddress` and `DateRange` instead of bare primitives.

- **YAGNI-1 — No speculative abstraction.** Reject interfaces with a single implementation, premature factories, and configuration hooks built for hypothetical needs.
  **Exception:** *ports at I/O boundaries* (repositories, gateways, clock, ID generator) may have one production implementation plus test doubles. **Only the shell calls them**, and the core receives plain values instead, so core tests need no doubles (`FCIS-4`).
  *Not speculative:* extracting a function or callback for duplication that already exists in two or more places (`GS-9`, `GS-10`).
