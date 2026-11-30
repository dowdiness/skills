---
name: moonbit-traits
description: >
  Reference guide for effective trait usage in MoonBit's Self-based
  trait system (no trait type parameters, no associated types, but
  polymorphic trait methods are supported in v0.10+). Use when
  writing MoonBit traits, designing APIs with traits, or when the user
  asks about trait patterns like endomorphisms, capability traits,
  polymorphic methods, callback-based iteration, trait multiplication,
  newtypes, visitor pattern, or defunctionalized associated types in MoonBit.
---

# Design MoonBit trait APIs

The examples were checked with MoonBit 1.0 RC1.

## Choose an interface

| Requirement | Use |
| --- | --- |
| Operations closed over the implementing type | `Self` in arguments and return types |
| A stable output shared by implementations | A concrete return type, such as `String` or `@json.Json` |
| Callers choose a type per call | A method-local parameter such as `fn[X : Show] write(Self, X)` |
| Implementations fix different element or output types | A generic record or concrete wrappers implementing a shared trait |
| Traversal over a fixed element type | `Iter[Char]` or a callback with a concrete element type |
| Runtime dispatch | An object-safe trait and `&Trait` |
| Expected failure that propagates | A typed `raise`. Use `Result` to store or aggregate outcomes. |

Keep traits centered on one capability. Split operations with incompatible signatures or move a single concrete implementation to a struct or function. MoonBit traits have an implicit `Self`. They cannot declare trait-level type parameters or associated types.

## Define and call a trait

```moonbit
trait Resettable {
  fn reset(Self) -> Unit = _
}

impl Resettable with fn reset(_) {}
impl Resettable for Int32
```

The `= _` declaration marks a default implementation. Call trait methods as `Trait::method(value)`, or attach methods to a concrete type with `extend Type with Trait::{method}` for dot syntax. Use `pub(open) trait` for implementations in other packages. An impl belongs in the package defining the trait or the implementing type.

## Put caller-chosen types on the method

```moonbit
trait ObjectWriter {
  fn[X : Show] write(Self, X) -> Unit
}

impl ObjectWriter for StringBuilder with fn write(self, value) {
  self.write_string(Show::to_string(value))
}
```

The implementation must handle every `X : Show` the caller can supply. Use a generic bound to call a polymorphic trait method. A trait containing one cannot be used as `&Trait`. For object safety, dispatchable methods must take `Self` as their first parameter and use it only there.

## References

- [Trait patterns](references/patterns.md) covers builders, fixed projections, capability traits, iteration, conversions, and opaque wrappers.
- [Visitor dispatch](references/visitor.md) shows runtime and generic forms.
- For implementation-chosen output types such as `Layout[A]`, see the complete annotated layout example in the `moonbit-expression-problem` skill.
- [MoonBit method and trait reference](https://docs.moonbitlang.com/en/latest/language/methods.html)
