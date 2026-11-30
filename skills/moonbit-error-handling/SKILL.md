---
name: moonbit-error-handling
description: >
  Design and review MoonBit error handling. Use when choosing typed raise,
  Result, diagnostics, fail, or abort, or when handling failures across
  package, FFI, and mutable-state boundaries.
---

# Handle errors in MoonBit

Examples target MoonBit 1.0 RC1.

| Situation | Use |
| --- | --- |
| Expected failure that stops an operation | Define a `suberror` and declare `-> T raise MyError` |
| Outcomes need to be stored, aggregated, or returned as data | Return `Result[T, E]` |
| Recovery produced a usable value with warnings | Return the value with structured diagnostics |
| A defect can be unwound safely | Use `fail(message)` to raise `Failure` with source location |
| Continuing would expose corrupted state and safe recovery is unavailable | Use `abort(message)` |

## Propagate typed failures

```moonbit
suberror DivError {
  DivisionByZero
}

fn divide(numerator : Int32, denominator : Int32) -> Int32 raise DivError {
  guard denominator != 0 else { raise DivisionByZero }
  numerator / denominator
}

test "division by zero is a typed error" {
  try divide(12, 0) catch {
    DivisionByZero => ()
  } noraise {
    _ => fail("expected DivisionByZero")
  }
}
```

Ordinary calls propagate raised errors. Catch a failure where the caller can recover, translate it to a domain error, or report it. When handling only selected cases, propagate the rest. A function's effect must cover every error it propagates. Bare `raise` is shorthand for `raise Error`; prefer a concrete error when the API can specify one. Use `raise?` for higher-order forwarding when the callback determines whether the call can raise.

RC1 warns with `0078` when a function returns `Result[T, E]` with an error type `E`. Choose a raising signature for ordinary propagation. Materialize an outcome as a value at the point where it is needed.

Use `suberror MissingInput` for a single payload-free error or braces for explicit constructors. Choose variants based on the caller’s recovery decisions and give them actionable context. When migrating `try?`, handle the error directly if the caller can act immediately. Use explicit `try ... catch` to build a `Result` when the outcome needs to remain a value.

For a simple expression, use postfix `expr catch { ... }`. The `noraise` clause runs on success when supplied. Use `try!` only when an unexpected error should panic.

## Preserve state at recovery boundaries

- Validate and compute the next state before committing shared mutation. When failure can occur after mutation, roll back or give callers an explicit partial-effects contract.
- At an FFI or service boundary, translate expected failures into the host's error contract. Report unexpected `Failure` values as defects and keep internal details out of public responses.
- `catch` handles raised errors. `abort` bypasses it, including inside `noraise` functions. Audit abort paths reachable from a boundary and document any retained traps.
- Test the expected error variant and check state after a failed mutation. For diagnostics, check both the diagnostic content and the usability of the returned value.

## References

- [Boundary patterns and tests](references/boundaries.md) covers selective recovery, typed forwarding, rollback, and diagnostics.
- [MoonBit error handling](https://docs.moonbitlang.com/en/latest/language/error-handling.html)
