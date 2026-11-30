## Complete example: a mini language

This pass matches each node before simplifying its children. Simplifying a child can expose a rule at the parent that a later pass would apply.

```moonbit
// ── Syntax traits (extensible) ──

trait ArithSym {
  fn lit(Int) -> Self
  fn add(Self, Self) -> Self
  fn neg(Self) -> Self
}

trait MulSym {
  fn mul(Self, Self) -> Self
}

// ── Interpretation: Evaluate ──

struct Eval { value: Int }

impl ArithSym for Eval with fn lit(n)      { { value: n } }
impl ArithSym for Eval with fn add(a, b)   { { value: a.value + b.value } }
impl ArithSym for Eval with fn neg(a)      { { value: -a.value } }
impl MulSym   for Eval with fn mul(a, b)   { { value: a.value * b.value } }

// ── Interpretation: Pretty-print ──

struct Pretty { repr: String }

impl ArithSym for Pretty with fn lit(n)     { { repr: n.to_string() } }
impl ArithSym for Pretty with fn add(a, b)  { { repr: "(\{a.repr} + \{b.repr})" } }
impl ArithSym for Pretty with fn neg(a)     { { repr: "(-\{a.repr})" } }
impl MulSym   for Pretty with fn mul(a, b)  { { repr: "(\{a.repr} * \{b.repr})" } }

// ── Concrete AST (for structural operations) ──

enum Ast {
  ALit(Int)
  AAdd(Ast, Ast)
  ANeg(Ast)
  AMul(Ast, Ast)
}

impl ArithSym for Ast with fn lit(n)    { ALit(n) }
impl ArithSym for Ast with fn add(a, b) { AAdd(a, b) }
impl ArithSym for Ast with fn neg(a)    { ANeg(a) }
impl MulSym   for Ast with fn mul(a, b) { AMul(a, b) }

// ── Single simplification pass on the concrete AST ──

fn optimize(e: Ast) -> Ast {
  match e {
    AAdd(ALit(0), x) => optimize(x)
    AAdd(x, ALit(0)) => optimize(x)
    AMul(ALit(1), x) => optimize(x)
    AMul(x, ALit(1)) => optimize(x)
    AMul(ALit(0), _) => ALit(0)
    AAdd(a, b) => AAdd(optimize(a), optimize(b))
    AMul(a, b) => AMul(optimize(a), optimize(b))
    ANeg(a) => ANeg(optimize(a))
    other => other
  }
}

// ── Replay optimized AST through any interpretation ──

fn[T : ArithSym + MulSym] replay(e : Ast) -> T {
  match e {
    ALit(n) => ArithSym::lit(n)
    AAdd(a, b) => ArithSym::add(replay(a), replay(b))
    ANeg(a) => ArithSym::neg(replay(a))
    AMul(a, b) => MulSym::mul(replay(a), replay(b))
  }
}

// ── Usage ──

fn[T : ArithSym + MulSym] program() -> T {
  // 1 * (0 + (2 + 3))
  let sum = ArithSym::add(ArithSym::lit(2), ArithSym::lit(3))
  MulSym::mul(ArithSym::lit(1), ArithSym::add(ArithSym::lit(0), sum))
}

test "evaluate and replay an optimized expression" {
  let direct : Eval = program()
  let ast : Ast = program()
  let optimized = optimize(ast)
  let result : Eval = replay(optimized)
  let pretty : Pretty = replay(optimized)
  assert_eq(direct.value, 5)
  assert_eq(result.value, direct.value)
  assert_eq(pretty.repr, "(2 + 3)")
}
```
