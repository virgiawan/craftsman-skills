# Make Illegal States Unrepresentable — Yaron Minsky ("Effective ML") + "Parse, Don't Validate" — Alexis King (2019) + Errors as Values — Scott Wlaschin

**Core claim:** when the type system cannot express an invalid state, a whole class of bugs disappears without needing a test.

## Rules

- **ADT-1 — Use sum types for variants.** Model "one of several shapes" with a sum type: a Swift enum with associated values, a TypeScript discriminated union, a Kotlin sealed class, or PHP 8.1 enums plus readonly classes. Do not use a status string with optional fields that are valid only in some states.
  *Flag:* `status: string` alongside nullable fields such as `shippedAt`, `trackingNo` or `cancelReason`.

- **ADT-2 — Parse, don't validate.** At the boundary, turn raw input into a type that proves it is valid (e.g. `PositiveQuantity`, `NonEmptyList`). Code downstream accepts the proven type and never checks again.
  *Flag:* the same `if ($qty <= 0)` check repeated in several layers; a function that takes `int` where only positive values make sense.

- **ADT-3 — No boolean combinations that encode a state machine.**
  *Flag:* `isPaid && !isShipped && !isCancelled`. Replace it with a single state type.

- **ADT-4 — Expected failures are values.** When a failure is a normal business outcome (insufficient stock, an expired coupon, a duplicate email), return it as a value: a Result/Either type, or a union return type such as `Allocation|AllocationError` in PHP. Callers must then handle it explicitly. Exceptions are only for bugs and for infrastructure failures in the shell. (Scott Wlaschin, "Railway Oriented Programming".)
  *Flag:* throwing `InsufficientStockException` for an outcome the business expects; `try/catch` used as control flow; returning `null` or `false` to signal a failure that has a reason.
