# Trait patterns

## Pattern 1: self-closed algebras (endomorphisms)

Use `Self` to close operations over the implementing type.

```moonbit
trait Monoid {
  fn empty() -> Self
  fn combine(Self, Self) -> Self
}

trait Semigroup {
  fn append(Self, Self) -> Self
}
```

This is ideal for **algebraic structures** where operations close over a single type. Mathematical traits (groups, rings, lattices) fit this pattern. For ordering, use the core `Compare` trait, whose comparison returns `Int32`.

### Builder pattern variant

Fluent builders are a natural application of `Self -> Self` chains:

```moonbit
struct BuildOutput { name : String }

suberror BuildError { MissingName }

trait Builder {
  fn with_name(Self, String) -> Self
  fn with_size(Self, Int) -> Self
  fn build(Self) -> BuildOutput raise BuildError
}
```

The configuration methods return `Self` for chaining. The terminal `build` method returns the constructed value or raises a typed validation error. Use `Result` when the caller needs to store or aggregate outcomes as values.

### When to use

- Equality, ordering, hashing
- Algebraic operations (combine, merge, union)
- Fluent/builder APIs
- Any operation that is "closed" over one type

## Pattern 2: fixed-type projections

When a trait needs to produce or consume a value of a type other than `Self`, fix that type to a concrete, domain-appropriate type. To use `@json.Json`, import `moonbitlang/core/json` in `moon.pkg`.

```moonbit
trait Show {
  fn to_string(Self) -> String
}

trait Hash {
  fn hash(Self) -> Int
}

trait ToJson {
  fn to_json(Self) -> @json.Json
}

trait ToBytes {
  fn to_bytes(Self) -> Bytes
}

trait Measure {
  fn size(Self) -> Int
}
```

The key insight: if you would write `trait Show[T] { fn show(Self) -> T }` and then *always* instantiate `T = String`, the type parameter adds no value. A fixed projection is simpler.

### Choosing the right target type

The choice of target type matters. Prefer types that are:

- **Rich enough** to encode all cases: `@json.Json` (a sum type) is far more useful as a serialization target than `String`
- **Standardized** within your codebase: pick one canonical representation for bytes, one for JSON, etc.
- **Composable**: `Bytes` can be concatenated; `Int` (for hashing) can be combined

### When to use

- Serialization / deserialization
- Display / debug output
- Measurement / metrics
- Any "extract a summary" operation

## Pattern 3: capability traits (fine-grained interfaces)

Keep traits small — ideally one or two methods — representing a single capability.

```moonbit
// Good: fine-grained capabilities
trait Readable  { fn read(Self, Bytes) -> Int }
trait Writable  { fn write(Self, Bytes) -> Int }
trait Closable  { fn close(Self) -> Unit }
trait Flushable { fn flush(Self) -> Unit }

// Bad: monolithic interface
trait Stream {
  fn read(Self, Bytes) -> Int
  fn write(Self, Bytes) -> Int
  fn close(Self) -> Unit
  fn flush(Self) -> Unit
  fn seek(Self, Int) -> Int
}
```

Fine-grained traits are essential under this constraint set because:

1. **No trait-level type parameters** means you cannot parameterize the whole trait — so each trait should represent one coherent capability
2. **Method-local polymorphism** is available only when a single method can be implemented uniformly for every admissible method type parameter
3. **Composition via multiple trait bounds** (`T : Readable + Closable`) replaces what would otherwise require generic traits
4. **Implementors** only pay for what they provide

### When to use

- I/O abstractions
- Resource management (open, close, flush)
- Permission / access control modeling
- Any cross-cutting concern

## Pattern 5: callback-based iteration (CPS style)

A single iterator trait cannot let each implementation choose its own element type. When the element type is fixed, return a standard `Iter[T]` with a concrete `T`. For push-based sources, expose callbacks or folds.

```moonbit
trait CharIterable {
  fn iter(Self) -> Iter[Char]
}
```

### Problem

```moonbit
// Cannot write this — `Item` would need to be an associated type.
trait Iterator {
  fn next(Self) -> Item?  // What is `Item`?
}
```

A polymorphic method does not fix this:

```moonbit
// Usually wrong: this says the iterator can produce any X the caller asks for.
trait IteratorLike {
  fn[X] next(Self) -> X?
}
```

### Solution A: domain-specific iterables

Fix the element type to something domain-appropriate:

```moonbit
trait CharSource {
  fn for_each_char(Self, (Char) -> Unit) -> Unit
}

trait EventSource {
  fn for_each_event(Self, (Event) -> Unit) -> Unit
}

trait LineReader {
  fn for_each_line(Self, (String) -> Unit) -> Unit
}
```

You cannot write a single generic `Iterable[T]`, but you can write `CharSource`, `EventSource`, `LineReader` — each serving a specific domain. In practice, this is often sufficient.

### Solution B: polymorphic folds over a fixed element type

Once the element type is concrete, a method-local type parameter can make the accumulator/result type generic:

```moonbit
trait CharSource {
  fn[R] fold_chars(Self, init : R, f : (R, Char) -> R) -> R
}
```

This is often better than exposing mutation through a callback when callers want to compute a result.

### Solution C: universal value type

If you need a single, cross-domain iterable, route through a sum type:

```moonbit
enum Value {
  VInt(Int)
  VStr(String)
  VBool(Bool)
  VList(Array[Value])
  VRecord(Map[String, Value])
}

trait Iterable {
  fn for_each(Self, (Value) -> Unit) -> Unit
}
```

This is effectively a fallback to dynamic typing within a statically-typed shell.

### Solution D: fixed aggregation

If even a polymorphic fold is too much API surface, expose fixed summaries:

```moonbit
trait Summable {
  fn sum(Self) -> Int
}

trait Countable {
  fn count(Self) -> Int
}

trait Reducible {
  fn reduce(Self, (Int, Int) -> Int, Int) -> Int
}
```

This pre-applies the operation, sidestepping the need to abstract over element types entirely.

### When to use

- Streams / event sources / async producers
- Any "collection-like" abstraction
- Logging, metrics, observer patterns

## Pattern 6: trait multiplication (enumerating concrete pairs)

When you need a multi-parameter relationship like `Convert[T]`, decompose it into one trait per target type unless a polymorphic method can implement the operation uniformly.

```moonbit
// Cannot write: trait Convert[T] { fn convert(Self) -> T }

// Instead, enumerate the targets:
trait ToInt    { fn to_int(Self) -> Int }
trait ToFloat  { fn to_float(Self) -> Double }
trait ToString { fn to_string(Self) -> String }
trait ToJson   { fn to_json(Self) -> @json.Json }
```

Polymorphic methods reduce trait multiplication only for operations like “consume any value satisfying this bound”:

```moonbit
trait Sink {
  fn[X : Show] put(Self, X) -> Unit
}
```

They do not replace target-specific conversions, because `fn[X] convert(Self) -> X` would require producing any type the caller requests.

### Managing combinatorial growth

1. **Only define what you need.** In practice, the set of useful conversions is small.
2. **Group by domain.** A serialization module defines `ToJson`, `ToBytes`, `ToXml`. A numeric module defines `ToInt`, `ToFloat`.
3. **Prefer a universal representation.** Route through a common intermediate (like `Value` or `@json.Json`) rather than defining N² direct conversions.
4. **Use polymorphic methods for uniform consumers.** For example, a logger can accept any `X : Show` instead of defining `log_int`, `log_string`, etc.

### When to use

- Type conversions where the target type is fixed by the trait
- Encoding / decoding to specific formats
- Any relationship that would be `trait R[A, B]` in a more expressive system and cannot be made method-polymorphic uniformly

## Pattern 7: newtype wrappers for type-level distinctions

Without trait-level type parameters, you can use newtypes to recover some type-level precision:

```moonbit
struct Meters { value : Double }
struct Seconds { value : Double }
struct MetersPerSecond { value : Double }

trait HasMagnitude {
  fn magnitude(Self) -> Double
}

impl HasMagnitude for Meters with fn magnitude(self) { self.value }
impl HasMagnitude for Seconds with fn magnitude(self) { self.value }
impl HasMagnitude for MetersPerSecond with fn magnitude(self) { self.value }
```

Each newtype can satisfy the same trait differently, and the type system prevents you from mixing `Meters` and `Seconds` accidentally.

### When to use

- Units of measure
- Tagged identifiers (UserId vs. PostId)
- Domain-specific wrappers that share behavior but must not be confused

## Opaque types (newtype implementation details)

Pattern 7 (Newtypes) gives the concept; this section gives the MoonBit implementation.

### Basic opaque type

```moonbit
#derive(Debug, Eq)
pub(all) struct Pos {
  priv value : Int   // hidden from outside
}

#derive(Debug)
suberror PosError {
  NegativePos
}

pub fn Pos::Pos(value : Int) -> Pos raise PosError {
  guard value >= 0 else { raise NegativePos }
  { value, }
}

pub fn Pos::value(self : Pos) -> Int { self.value }
```

| Component | Purpose |
|-----------|---------|
| `pub(all) struct` | Type visible everywhere |
| `priv` field | Internals hidden from users |
| Custom constructor or named factory | Controlled construction with validation |
| Accessors | Controlled read access |

**Important:** `priv` doesn't work with tuple structs. Use named fields.

### Patterns by use case

- **Simple wrapper** (validation): `UserId::UserId(id) -> UserId raise UserIdError`, called as `UserId(id)`
- **Opaque wrapper** (hide complex type): `Version::from_frontier(f) -> Version`
- **Rich API wrapper** exposes semantic methods (`is_insert`, `get_text`) instead of raw access
- **Escape hatch**: `TextDoc::advanced(self) -> @internal.Document` for power users

### When not to use

Use transparent types when internals should be public, no invariants to enforce, or used only internally.
