# Canon Map — Paradigm, Shared Vocabulary, Overlaps & Resolved Tensions

Read this first. It sets the paradigm and keeps the starter canon consistent, so that a review never cites two rules that disagree.

> **User priority wins.** If `canon_priority` is set in `.craftsman/config.yml` (or `~/.config/craftsman/config.yml`), it overrides the overlap table and the tension resolutions below: on overlap, cite the rule from the highest-priority prefix; on conflict, the higher-priority rule wins. Everything below is the **default** for when no priority is set.

## Paradigm: Functional-First
The user prefers the functional paradigm **wherever it is applicable**. When a source's object-oriented advice conflicts with a functional reading, **the functional reading wins**:
- **Data is immutable.** Use records and readonly value classes. A change produces a new value.
- **Logic is pure functions.** Domain behavior is a function of its inputs, composed into small pipelines.
- **Expected failures are values**, not exceptions (`ADT-4`).
- **Effects sit at the edges** (`FCIS`, `GS-12`), and they are explicit in function signatures.
- **Classes are packaging,** not mutable state with behavior: readonly value classes, and modules or namespaces of functions.

**"Where applicable" means:** framework-mandated shapes in the **shell** (controllers, jobs, ORM models, framework service classes) are not findings. Only flag them when they leak into the core.

## Shared Vocabulary
| This canon | Grokking Simplicity | FCIS / Onion | Tar Pit |
|---|---|---|---|
| **Data** | data | values passed in and out | essential state |
| **Calculation** | calculation | functional core / domain layer | essential logic |
| **Action** | action | imperative shell / interaction layer | accidental state & control |

**DDD entities and value objects are immutable data plus pure functions** (functional DDD, per Wlaschin). They live in the core. Repositories, gateways, the clock, mailers and **ORM models** are actions, and they belong to the shell.

## Overlaps: Cite the More Specific Rule
| Concern | Cite | Instead of |
|---|---|---|
| Collection processing (loops vs map/filter/reduce) | `GS-11` | `TP-3` |
| Ordering imposed beyond collections (sequencing, flags, control flow) | `TP-3` | — |
| Effects inside a decision function | `FCIS-1` | `GS-2`, `GS-3` |
| Implicit inputs/outputs that are not I/O (globals, mutated arguments) | `GS-2` | `FCIS-1` |
| ORM models used inside domain logic | `FCIS-5` | `FCIS-1`, `GS-12` |
| Business `if`s in controllers, handlers or jobs | `FCIS-2` | `GS-12` |
| Domain code calling a repository, client or mailer | `GS-12` | `FCIS-1`, `DDD-3` |
| Expected business failures thrown as exceptions | `ADT-4` | `DDD-2` |
| Validating raw input once at the boundary | `ADT-2` | `DDD-2` |
| Domain values guarding their own rules | `DDD-2` | `ADT-2` |

Cite one rule per finding. Mention a second rule only when it adds something the first does not.

## Resolved Tensions
1. **Immutability vs. DDD entities.** Functional-first wins. An entity is an immutable record, and a transition is a pure function (or a method) that validates and **returns a new value or an error value**. It never mutates (`GS-4`, `DDD-2`).
2. **Repositories vs. a pure core.** Evans allows domain services to call repositories. This canon does not: domain code never calls a repository (`GS-12`, `FCIS-1`). The shell loads the data, calls the core and saves the result (`DDD-3`, `FCIS-2`).
3. **Ports vs. YAGNI.** A single-implementation interface is allowed only for I/O ports, and **the shell is the only caller** of those ports. Test doubles for them are used in shell tests. Core tests need no doubles (`FCIS-4`).
4. **Generic abstractions vs. YAGNI.** `GS-9` and `GS-10` apply only to **duplication that already exists** (two or more real occurrences). Abstracting for a duplication you predict is `YAGNI-1`.
5. **Generic field setters vs. encapsulated invariants.** `GS-9` (making an implicit argument explicit) applies to plain data and utility layers. On domain values, named domain functions (`DDD-2`) win, and a field argument must be a typed enum, never a string (`ADT-1`).
6. **"No duplicated state" vs. state types.** A sum type whose variants carry their own data (`ADT-1`) *is* essential state. `TP-1` flags only a status that is **also** derivable from other stored fields.
7. **Exceptions vs. error values.** Expected domain outcomes are values (`ADT-4`). Exceptions remain for bugs (broken invariants that should be impossible) and for infrastructure failures in the shell.
