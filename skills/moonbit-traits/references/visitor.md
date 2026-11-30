# Visitor dispatch in MoonBit

Use fixed signatures for a runtime visitor passed as `&Visitor`. Both traits below are object-safe. An `&Visitable` dispatches to the node, which then dispatches through the `&Visitor`.

```moonbit
trait Visitor {
  fn visit_int(Self, Int32) -> Unit
}

trait Visitable {
  fn accept(Self, &Visitor) -> Unit
}

struct IntNode { value : Int32 }

impl Visitable for IntNode with fn accept(self, visitor) {
  visitor.visit_int(self.value)
}
```

Use a generic function to select an implementation statically. A visitor trait with a polymorphic method cannot be turned into a trait object.

```moonbit
trait LiteralVisitor {
  fn[X : Show] visit(Self, X) -> String
}

fn[V : LiteralVisitor, X : Show] render(visitor : V, literal : X) -> String {
  LiteralVisitor::visit(visitor, literal)
}
```
