# Error handling at boundaries

## Recover selectively

This example recovers from one variant and propagates the other. Error variants reflect how callers respond.

```moonbit
suberror LookupError {
  Missing
  Unavailable
}

fn lookup_or_default(
  lookup : () -> String raise LookupError,
  fallback : String,
) -> String raise LookupError {
  try {
    lookup()
  } catch {
    Missing => fallback
    error => raise error
  }
}

test {
  assert_eq(lookup_or_default(fn() raise LookupError { raise Missing }, "default"), "default")
  try lookup_or_default(fn() raise LookupError { raise Unavailable }, "default") catch {
    Unavailable => ()
    error => raise error
  } noraise {
    _ => fail("expected Unavailable")
  }
}
```

Propagate a dependency's error type when it is part of the public contract, as in a thin facade. When the dependency is an implementation detail, translate its expected errors to the public domain at the boundary. Use a semantic variant such as `SyncUnavailable` and include context the caller can use.

## Handle mixed error types

A try body that can raise several different error types uses `Error` as their common type. Match individual constructors to recover selectively. Use a final `error => raise error` to propagate the remaining errors. To match a whole suberror type within `Error`, use `LookupError::_ as error`; the binding has the refined type. A final arm covers errors from other types.

## Keep outcomes as values

Capture a `Result` when each item in a batch needs its own outcome. The catch belongs inside the mapping closure so processing continues after one lookup fails. This test uses `LookupError` from the selective recovery example.

```moonbit
test "retain each lookup outcome" {
  let keys = ["known", "missing"]
  let outcomes : Array[Result[String, LookupError]] = keys.map(fn(key) {
    let lookup = fn() raise LookupError {
      if key == "known" { "value" } else { raise Missing }
    }
    Ok(lookup()) catch {
      error => Err(error)
    }
  })
  assert_true(outcomes[0] is Ok("value"))
  assert_true(outcomes[1] is Err(Missing))
}
```

## Forward a callback's error effect

```moonbit
fn[A, B] invoke(value : A, callback : (A) -> B raise?) -> B raise? {
  callback(value)
}
```

An infallible callback keeps the call infallible through the error channel. A raising callback can propagate its error.

## Report defects at the host boundary

Distinguish expected domain errors from defects such as `Failure`. Return structured host errors with a stable code and user-safe message. Send diagnostic details and source location to the host's reporting channel. A catch-all at a boundary that converts errors into responses should preserve the distinction between expected failure and unexpected defect.

A trap bypasses language-level error handling. If a failed operation corrupts parser stacks, tree indexes, or other shared state, restore consistency or invalidate the state before resuming service. Retain `abort` when there is no safe recovery and document the invariant that requires it.

## Commit state after fallible work

Prefer a deterministic transformation that builds and validates the next state before the imperative shell publishes it. For in-place work, keep a rollback scope around the entire batch and validate that restoration covers every observable mutation. If partial completion is an API feature, expose the extent of progress explicitly and test what callers see after failure.

## Return diagnostics for usable partial results

Include severity, message, and a location when known. Preserve a usable value, for example by placing an error node at the failed parse site. Raise a typed error when lexing or another prerequisite fails and no usable value can be returned.

## Audit callers

When changing an error signature, check package callers, test helpers, benchmarks, and FFI exports. Exercise one concrete input per error variant. For a failed batch, assert the state visible after recovery as well as the reported error.
