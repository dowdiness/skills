---
name: moonbit-expression-problem
description: >
  Guide to solving the Expression Problem in MoonBit using Finally
  Tagless encoding, two-layer architecture (tagless + concrete AST),
  polymorphic trait methods, and related patterns. Use when designing
  extensible data types, adding new variants or operations to existing
  code, working with Finally Tagless, Object Algebras, open recursion,
  or discussing extensibility trade-offs in MoonBit.
---

# Design for the Expression Problem in MoonBit

Choose how to support new syntax variants and new operations. The examples were checked with MoonBit 1.0 RC1.

| Requirement | Representation |
| --- | --- |
| Closed variants, structural passes, exhaustive matches | Closed enum with functions that pattern-match |
| Independent syntax extensions and new interpretations | Finally Tagless with a trait per constructor family |
| Structural passes over library-owned variants and extensible interpretations | Finally Tagless plus a closed AST and a replay function |
| Independent plugins add variants that consumers can match | `extenum`, with a wildcard fallback for future variants |
| Store or swap an algebra at runtime | Function record |
| Each interpretation fixes its own output parameter | Concrete wrapper around a generic container such as `Layout[A]` |

## Start with Finally Tagless

A constructor trait defines syntax. The implementing type chooses its interpretation. The expected result type selects the implementation.

```moonbit
trait ExprSym {
  fn lit(Int32) -> Self
  fn add(Self, Self) -> Self
}

struct Eval { value : Int32 }

impl ExprSym for Eval with fn lit(n) { { value: n } }
impl ExprSym for Eval with fn add(a, b) { { value: a.value + b.value } }

fn[T : ExprSym] program() -> T {
  ExprSym::add(ExprSym::lit(2), ExprSym::lit(3))
}

test {
  let result : Eval = program()
  assert_eq(result.value, 5)
}
```

Add a constructor family with a new trait and its impls. Add an operation with a new interpretation type and the impls it needs. For cross-package implementations use `pub(open)` traits. An impl must live with the trait or the implementing type. With multiple bounds, qualify calls with the trait name.

Generic builders can take runtime inputs. To store an expression for later interpretation or inspect its shape, materialize it as a concrete AST. A replay function maps AST constructors back to trait calls. New variants in a closed AST require updating the AST and replay together. Constructor traits that return `Self` cannot be used as trait objects.

## Choose how to handle plugin variants

Declare the type with `pub extenum Expr`, then add constructors with `pub(all) extenum Expr += { ... }` in the owning package or `pub(all) extenum @base.Expr += { ... }` in an importing package. Qualify constructors by the package that adds them. Every match needs a wildcard fallback. Use a typed `raise` when an unknown constructor prevents evaluation and callers can recover.

## References

- [Patterns and examples](references/patterns.md) covers trait extensions, cross-package `extenum`, AST replay, function records, and the complete annotated `Layout[A]` example.
- [Mini language](references/mini-language.md) demonstrates evaluation, pretty-printing, AST materialization, a single simplification pass, and replay.
- See the `moonbit-traits` skill for method-local polymorphism and object safety.
- [MoonBit method and trait reference](https://docs.moonbitlang.com/en/latest/language/methods.html)
- [MoonBit extensible enum reference](https://docs.moonbitlang.com/en/stable/language/fundamentals.html#extensible-enum)
