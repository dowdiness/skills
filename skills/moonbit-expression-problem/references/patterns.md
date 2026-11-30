# Expression Problem patterns

## Solution 1: Finally Tagless (primary recommendation)

Finally Tagless encoding is the most effective solution to the Expression Problem under MoonBit's constraints. It works by representing syntax as **trait method calls** rather than data constructors.

### Naming: the `*Sym` convention

Traits in this pattern are named with the `Sym` suffix — `ExprSym`, `TermSym`, `ArithSym`. This comes from **Symantics**, a portmanteau of *syntax* and *semantics* coined by Kiselyov in the original Finally Tagless paper. Each trait method is a syntactic constructor whose meaning (semantics) is supplied by whichever type `Self` is bound to. The name signals this dual role.

### Basic setup

```moonbit
trait ExprSym {
  fn lit(Int) -> Self
  fn add(Self, Self) -> Self
  fn neg(Self) -> Self
}
```

An "expression" is not a data structure; it is a polymorphic function that works for any type implementing `ExprSym`. Concrete types serve as *interpretations* (operations):

```moonbit
// Interpretation 1: Evaluation
struct Eval { value: Int }

impl ExprSym for Eval with fn lit(n) { { value: n } }
impl ExprSym for Eval with fn add(a, b) { { value: a.value + b.value } }
impl ExprSym for Eval with fn neg(a) { { value: -a.value } }

// Interpretation 2: Pretty-printing
struct Show { repr: String }

impl ExprSym for Show with fn lit(n) { { repr: n.to_string() } }
impl ExprSym for Show with fn add(a, b) {
  { repr: "(\{a.repr} + \{b.repr})" }
}
impl ExprSym for Show with fn neg(a) {
  { repr: "(-\{a.repr})" }
}
```

Expressions are written as generic functions:

```moonbit
fn[T : ExprSym] example1() -> T {
  ExprSym::add(ExprSym::lit(1), ExprSym::neg(ExprSym::lit(2)))
}
```

### Extending the data axis

To add a new syntactic form (e.g., multiplication), define a **new trait** — no existing code changes:

```moonbit
trait MulSym {
  fn mul(Self, Self) -> Self
}

impl MulSym for Eval with fn mul(a, b) { { value: a.value * b.value } }
impl MulSym for Show with fn mul(a, b) {
  { repr: "(\{a.repr} * \{b.repr})" }
}
```

New expressions can use both traits. Qualify calls with the declaring trait when the type parameter has multiple bounds:

```moonbit
fn[T : ExprSym + MulSym] example2() -> T {
  MulSym::mul(ExprSym::add(ExprSym::lit(2), ExprSym::lit(3)), ExprSym::lit(4))
}
```

Across packages, declare traits `pub(open)` to accept implementations from other packages. Put each impl in the package that defines the trait or the implementing type. A plugin can define `MulSym` and implement it for an imported `Eval`. A third package needs its own wrapper type to implement an imported trait for an imported interpretation.

### Extending the operation axis

To add a new operation (e.g., computing expression depth), define a **new struct** and provide impls for all relevant traits. Import `moonbitlang/core/cmp` as `@cmp` in `moon.pkg` for the depth example.

```moonbit
struct Depth { depth: Int }

impl ExprSym for Depth with fn lit(_n) { { depth: 0 } }
impl ExprSym for Depth with fn add(a, b) {
  { depth: 1 + @cmp.maximum(a.depth, b.depth) }
}
impl ExprSym for Depth with fn neg(a) {
  { depth: 1 + a.depth }
}

impl MulSym for Depth with fn mul(a, b) {
  { depth: 1 + @cmp.maximum(a.depth, b.depth) }
}
```

### Scorecard

| Property | Status | Notes |
|----------|--------|-------|
| New variants without modifying existing code | ✓ | Add a new trait |
| New operations without modifying existing code | ✓ | Add a new struct + impls |
| Type safety | ✓ | Fully static |
| Separate compilation | ✓ | Public traits and impl ownership rules apply |
| Pattern matching on structure | ✗ | Structure is lost after construction |
| Simultaneous multiple interpretations | Partial | Requires boilerplate (see below) |
| Runtime-dependent construction | ✓ | A generic builder can accept runtime inputs |
| Storing one expression for later interpretation | Partial | Store a concrete AST and replay it |

### Combining multiple interpretations

To evaluate *and* pretty-print simultaneously, you need a product type:

```moonbit
struct EvalAndShow {
  eval: Eval
  show: Show
}

impl ExprSym for EvalAndShow with fn lit(n) {
  { eval: ExprSym::lit(n), show: ExprSym::lit(n) }
}
impl ExprSym for EvalAndShow with fn add(a, b) {
  {
    eval: ExprSym::add(a.eval, b.eval),
    show: ExprSym::add(a.show, b.show),
  }
}
impl ExprSym for EvalAndShow with fn neg(a) {
  {
    eval: ExprSym::neg(a.eval),
    show: ExprSym::neg(a.show),
  }
}
```

This is repetitive but mechanical. With macro support or code generation, it can be automated.

### Limitations in detail

**No structural observation.** The following cannot be written:

```moonbit
// IMPOSSIBLE: there is no AST node to match on
fn[T : ExprSym] optimize(e : T) -> T {
  match e {
    Add(Lit(0), x) => x    // No match — Self is opaque
    _ => e
  }
}
```

**No first-class expression values.** An expression like `example1` is a function `[T : ExprSym]() -> T`, rather than a storable value. You can store a specialization such as `() -> Eval`. To retain the ability to choose the interpretation later, store an AST and replay it.

### Polymorphic trait methods in tagless DSLs

Method-local type parameters can make a tagless DSL more compact when a syntactic constructor is genuinely generic and all interpretations can handle it uniformly. For example, a pretty-printing-only DSL can accept any displayable literal:

```moonbit
trait PrettyLiteralSym {
  fn[X : Show] lit(X) -> Self
}

struct Pretty { repr : String }

impl PrettyLiteralSym for Pretty with fn lit(x) {
  { repr: x.to_string() }
}
```

But the same constructor is not appropriate for an evaluator that only knows how to evaluate integers. If an interpretation needs type-specific semantics, keep separate concrete constructors/traits (`int_lit`, `string_lit`, etc.) or introduce a closed sum type for literal values.

Polymorphic trait methods also help with caller-chosen continuations or accumulators:

```moonbit
trait ExprConsumer {
  fn[R] consume(Self, on_lit : (Int) -> R, on_add : (R, R) -> R) -> R
}
```

The important rule is: method type parameters are **caller-chosen**. They do not recover structure, produce first-class expression values, or model implementation-chosen associated types.

## Solution 1b: extensible enums (`extenum`)

Declare the open type with `pub extenum`. Add constructors in separate `+=` blocks. Use `pub(all)` on a block when downstream packages need to construct or match its variants.

```moonbit
// In package @core
pub extenum Expr

pub(all) extenum Expr += {
  Lit(Int)
  Add(Expr, Expr)
}

// In package @plugin — adds Mul without editing @core.
pub(all) extenum @core.Expr += {
  Mul(@core.Expr, @core.Expr)
}
```

Pattern matching on an `extenum` requires a wildcard arm — the compiler cannot prove exhaustiveness when downstream packages may add more variants, and rejects the match as a partial-match error otherwise. Constructors defined in a foreign package are referenced as `@pkg.Constructor`:

```moonbit
suberror EvalError { UnsupportedVariant }

fn eval(e : @core.Expr) -> Int raise EvalError {
  match e {
    @core.Lit(n) => n
    @core.Add(a, b) => eval(a) + eval(b)
    @plugin.Mul(a, b) => eval(a) * eval(b)
    _ => raise UnsupportedVariant
  }
}
```

An unhandled plugin variant can be a valid input. The typed error propagates through recursive evaluation, and callers can catch it at their boundary.

When matching an extenum defined in the *current* package, constructor names can be used unqualified — but the wildcard arm is still required.

### Scorecard

| Property | Status | Notes |
|----------|--------|-------|
| New variants by independent packages | ✓ | `@core.Expr += { ... }` from any downstream package |
| New operations | ✓ | Add a function with a wildcard arm. Existing operations use their fallback for new constructors. |
| Pattern matching on structure | ✓ | Full structural access, with the catch above |
| Type safety | ✓ | Constructor payloads are statically checked. New variants may reach the fallback. |
| Separate compilation | ✓ | Plugin packages compile independently |

### When `extenum` fits

- The set of "core" variants is known and stable, but **plugins genuinely need to add variants** in their own packages.
- Operations are written in well-known sites that can be updated when new variants appear, OR they have sensible fallback behavior (raising a typed error, skipping unknown nodes when valid, or rendering a placeholder).
- Pattern-matching ergonomics (`match`, destructuring) matter more than compile-time exhaustiveness.

### When `extenum` does not fit

- You need **statically-verified exhaustiveness** across all current and future variants. The mandatory wildcard arm defeats this because an unhandled variant becomes a runtime concern rather than a type error.
- Existing operations must automatically handle the semantics of every new constructor. They use their wildcard fallback until updated.
- You want to use type ascription / parametric polymorphism to select among many "interpretations" of the same expression — that is Finally Tagless territory.

### Comparison

| Need | `extenum` | Finally Tagless | Two-Layer |
|------|-----------|-----------------|-----------|
| Cross-package variant extension | ✓ | ✓ (new trait) | ✗ (enum is closed in core) |
| Cross-package operation extension | ✓ (add a function with a fallback) | ✓ (new struct) | ✓ (new struct, on tagless side) |
| Compile-time exhaustiveness | Partial (wildcard required) | N/A (no matching) | ✓ (within owning package) |
| Pattern matching / structural passes | ✓ | ✗ | ✓ (via concrete layer) |

`extenum` is the **closest MoonBit comes to row-polymorphic / open sum types**, but pays for that with mandatory wildcard fallbacks. It complements Finally Tagless rather than replacing it: use `extenum` when you specifically need pattern-matching on plugin-defined variants; use Finally Tagless when you need both axes open without losing exhaustiveness.

## Solution 2: closed enum and pattern matching

For reference, the conventional approach:

```moonbit
enum Expr {
  Lit(Int)
  Add(Expr, Expr)
}

fn eval(e: Expr) -> Int {
  match e {
    Lit(n) => n
    Add(a, b) => eval(a) + eval(b)
  }
}
```

**Operation axis:** Define a new function with a match.
**Data axis:** Adding a variant requires editing `Expr`.

This is not a solution to the Expression Problem, but it is the right choice when:

- The set of variants is closed (known at design time, unlikely to change)
- Pattern matching / structural observation is essential
- Performance of tree traversal matters

## Solution 3: two-layer architecture (recommended hybrid)

The most practical architecture combines Finally Tagless for extensibility with a concrete AST for structural operations.

### Layer 1: abstract (Finally Tagless)

```moonbit
trait ExprSym {
  fn lit(Int) -> Self
  fn add(Self, Self) -> Self
}

trait MulSym {
  fn mul(Self, Self) -> Self
}
```

### Layer 2: concrete (enum, used as one interpretation)

```moonbit
enum ConcreteExpr {
  Lit(Int)
  Add(ConcreteExpr, ConcreteExpr)
  Mul(ConcreteExpr, ConcreteExpr)
}

impl ExprSym for ConcreteExpr with fn lit(n) { Lit(n) }
impl ExprSym for ConcreteExpr with fn add(a, b) { Add(a, b) }
impl MulSym for ConcreteExpr with fn mul(a, b) { Mul(a, b) }
```

### Workflow

1. **Construct** expressions using the Finally Tagless API (generic functions)
2. **Interpret** directly for operations that don't need structure (eval, show, depth)
3. **Materialize** to `ConcreteExpr` when structure is needed (optimization, serialization, debugging)
4. **Replay** a `ConcreteExpr` back through the tagless API if needed

```moonbit
fn[T : ExprSym + MulSym] replay(e : ConcreteExpr) -> T {
  match e {
    Lit(n) => ExprSym::lit(n)
    Add(a, b) => ExprSym::add(replay(a), replay(b))
    Mul(a, b) => MulSym::mul(replay(a), replay(b))
  }
}
```

### Where the compromise lives

When a **new variant** is added (e.g., `DivSym`):

- The Finally Tagless traits: **no change**
- Existing interpretations (Eval, Show, Depth): **no change** to existing impls
- `ConcreteExpr` enum: **must be modified**
- `replay` function: **must be modified**

The key insight: *the cost of change is localized.*

**Who is this "local" to?** The localization is honest only from the *library author's* perspective — `ConcreteExpr` and `replay` live in your package, so you can edit them when adding a variant. From a **plugin author's** perspective, Two-Layer does *not* give data-axis extensibility: to ship a new variant with full structural-pass support, the plugin must edit (or coordinate an update to) the core library. And a **consumer** who writes their own `ConcreteExpr`-matching passes still faces exhaustiveness errors on every new variant — just as they would in Solution 2. The benefit of Two-Layer is limited to consumers who stay on the *tagless* API.

If you need both (a) data-axis extensibility by independent plugins and (b) structural observation on plugin-defined variants, three solutions can apply, each relaxing something different:

- **Pure Finally Tagless (Solution 1)** requires an interpretation to implement every constructor trait used by the expression. Structural passes require a concrete representation.
- **Two-Layer (this solution)** keeps structural passes and exhaustiveness within the owning package, at the cost of an open plugin ecosystem.
- **`extenum` (Solution 1b)** delivers both data-axis extensibility *and* structural matching on plugin-defined variants, at the cost of compile-time exhaustiveness (every match needs a wildcard fallback).

Pick the guarantee you are least willing to give up. Two-Layer fits when the variant set is owned by the library, structural passes need exhaustiveness, and plugins are expected to live as new *operations* rather than new variants.

### Scorecard

| Property | Status |
|----------|--------|
| New variants | ✓ (tagless + interpretations unchanged; enum + `replay` changes localized to the owning package — *not* open to independent plugins) |
| New operations | ✓ (new struct + impls) |
| Pattern matching | ✓ (via ConcreteExpr) |
| Type safety | ✓ |
| Optimization passes | ✓ (on ConcreteExpr, then replay) |

## Solution 4: function records

An alternative to traits — represent the "algebra" as a record of functions:

```moonbit
struct ExprAlgebra {
  on_lit: (Int) -> Int
  on_add: (Int, Int) -> Int
}

fn eval_algebra() -> ExprAlgebra {
  {
    on_lit: fn(n) { n },
    on_add: fn(a, b) { a + b },
  }
}
```

### Trade-offs

- **Pro**: Does not require the trait system at all; purely value-level
- **Pro**: Algebras are first-class values (can be stored, passed, composed)
- **Con**: The record type requires a handler for each declared field. A separate AST traversal must cover the AST variants.
- **Con**: Extending with a new variant requires a new record type

## Solution 5: defunctionalized tagless (partial structure recovery)

Retain *tags* indicating which constructor was used, alongside the computed result:

```moonbit
enum ExprTag {
  TagLit
  TagAdd
  TagMul
}

struct TaggedEval {
  tag: ExprTag
  value: Int
  children_tags: Array[ExprTag]
}

impl ExprSym for TaggedEval with fn lit(n) {
  { tag: TagLit, value: n, children_tags: [] }
}
impl ExprSym for TaggedEval with fn add(a, b) {
  {
    tag: TagAdd,
    value: a.value + b.value,
    children_tags: [a.tag, b.tag],
  }
}
```

This recovers *shallow* structural information without storing the full tree. Useful for debugging and lightweight profiling.

## Solution 6: defunctionalized associated types (parameterized output)

When a Finally Tagless interpretation needs to produce a **parameterized type** (e.g., `Layout[A]`, `Tree[A]`, `Stream[A]`) where the parameter varies per use case, but MoonBit has no associated types to express this. Polymorphic trait methods do not solve this when `A` is implementation-chosen: `fn[A] to_layout(Self) -> Layout[A]` would require every implementation to produce every annotation type the caller asks for.

### Problem

```moonbit
// Cannot write — no associated types
trait Pretty {
  type Ann                        // what annotation type?
  fn to_layout(Self) -> Layout[Ann]  // Layout parameterized by Ann
}
```

### Solution

Each interpretation fixes the annotation type in a wrapper. This standalone example uses a literal-only AST to show the wrapper, replay, and default projection together.

```moonbit
pub enum Layout[A] {
  Text(String)
  Annotate(A, Layout[A])
}

pub enum SyntaxCategory {
  Number
}

struct EditorAnn {
  category : SyntaxCategory
  node_id : Int32
}

enum Term {
  IntLit(Int32, Int32)
}

trait TermSym {
  fn int_lit(Int32, Int32) -> Self
}

struct PrettyLayout {
  layout : Layout[SyntaxCategory]
}

struct EditorLayout {
  layout : Layout[EditorAnn]
}

impl TermSym for PrettyLayout with fn int_lit(n, _) {
  { layout: Annotate(Number, Text(n.to_string())) }
}

impl TermSym for EditorLayout with fn int_lit(n, node_id) {
  { layout: Annotate({ category: Number, node_id, }, Text(n.to_string())) }
}

fn[T : TermSym] replay(term : Term) -> T {
  match term {
    IntLit(n, node_id) => TermSym::int_lit(n, node_id)
  }
}

trait Pretty {
  fn to_layout(Self) -> Layout[SyntaxCategory]
}

impl Pretty for Term with fn to_layout(term) {
  let output : PrettyLayout = replay(term)
  output.layout
}

fn layouts(term : Term) -> (Layout[SyntaxCategory], Layout[EditorAnn]) {
  let editor : EditorLayout = replay(term)
  (Pretty::to_layout(term), editor.layout)
}
```

The expected result type selects the replay interpretation. For dot syntax on `Term`, attach the default projection with `extend Term with Pretty::{to_layout}`.

### What this solves

This is the Expression Problem applied to **output type parameterization**:

- **Data axis** (new annotation types): add a new struct (e.g., `DebugLayout`) — no existing code changes
- **Operation axis** (new consumers of Layout): write generic functions over `Layout[A]` — works with any annotation

### Comparison to other solutions

| Approach | How associated type is handled |
|----------|-------------------------------|
| Haskell type families | `type instance Ann MyInterp = SyntaxCategory` |
| Rust associated types | `type Ann = SyntaxCategory` inside impl block |
| MoonBit defunctionalized | Each struct fixes `Layout[A]` to a concrete `A` |

The tradeoff: you cannot write code generic over "any Pretty interpretation regardless of annotation type." Each consumer must know which struct (and therefore which `A`) it's working with. In practice this is fine — the number of annotation types is small and each consumer knows what context it's in (editor vs LSP vs plain text).

## References

- [MoonBit method and trait reference](https://docs.moonbitlang.com/en/latest/language/methods.html)
- [MoonBit package and visibility rules](https://docs.moonbitlang.com/en/latest/language/packages.html)
- [MoonBit extensible enums](https://docs.moonbitlang.com/en/stable/language/fundamentals.html#extensible-enum)

- Wadler, P. (1998). *The Expression Problem.* Java-genericity mailing list.
- Carette, J., Kiselyov, O., & Shan, C. (2009). *Finally Tagless, Partially Evaluated.* JFP.
- Oliveira, B. C. d. S., & Cook, W. R. (2012). *Extensibility for the Masses.* ECOOP.
- Swierstra, W. (2008). *Data Types à la Carte.* JFP.
