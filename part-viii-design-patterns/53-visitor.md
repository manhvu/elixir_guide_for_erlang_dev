# Chapter 53 — Design Pattern: Visitor

## Intent

Add new operations to a family of shapes without editing the shapes, by moving each operation into a visitor object the shapes accept.

## Motivation

A drawing holds circles and squares. Area math lives naturally with each shape, but each new report — export, pricing, validation — would force every shape file open for edits. Letting shapes accept a visitor and call back into it flips the dependency: new operations arrive as new visitors, and shapes only keep one stable accept method.

## Structure

```mermaid
flowchart LR
  Client[Client] --> V[Shape Visitor]
  V --> Area[Area Visitor]
  V --> Export[Export Visitor]
  Circle[Circle Element] --> V
  Square[Square Element] --> V
```

- Elements (Circle, Square) — hold their own data and expose one accept method.
- Visitor (Area, Export) — implements one operation across every element type.
- Client — pairs elements with whichever visitor it needs.

## Implementation in Elixir

Elixir gives you three shapes, from lightest to most ceremonial:

1. **Pattern-matching function (idiomatic default).** One function with a
   clause per element type: `def area({:circle, r}) ...`. Adding an operation
   is a new function; adding an element is a new clause in every function. This
   is the pattern without the ceremony — start here.
2. **Behaviour visitor + accept.** Define a `ShapeVisitor` behaviour with
   `visit_circle/1`, `visit_square/1`; elements expose `accept/2` that calls
   the matching method. Operations are modules; elements never change. Use when
   you need plug-in operations or accumulated state.
3. **Protocol.** When operations are data-type-driven and you want open
   dispatch, implement a protocol (`Area`) over the element types. New
   operations are new protocols; new element types extend existing protocols.

Guidelines:

- Prefer (1) unless you truly need plug-in operations or a shared traversal.
- Keep visitors **pure**: return or accumulate results; do not mutate elements.
- Thread an accumulator through the traversal instead of mutating visitor
  state; this keeps it concurrency-safe and testable.
- Track visited nodes with a `MapSet` of ids whenever the graph may be cyclic.
- Separate traversal control (walk order, cycle handling) from operation logic.

### Runnable Single-File Example

Save as `visitor.exs` and run with `elixir visitor.exs`:

```elixir
defmodule ShapeVisitor do
  @callback visit_circle(number()) :: :ok
  @callback visit_square(number()) :: :ok
end

defmodule Circle do
  def accept({:circle, r}, visitor_mod), do: visitor_mod.visit_circle(r)
end

defmodule Square do
  def accept({:square, s}, visitor_mod), do: visitor_mod.visit_square(s)
end

defmodule AreaVisitor do
  @behaviour ShapeVisitor
  def visit_circle(r), do: IO.puts("[Visitor] Circle area = #{Float.round(:math.pi() * r * r, 2)}")
  def visit_square(s), do: IO.puts("[Visitor] Square area = #{s * s}")
end

defmodule ExportVisitor do
  @behaviour ShapeVisitor
  def visit_circle(r), do: IO.puts("[Visitor] Export circle(r=#{r})")
  def visit_square(s), do: IO.puts("[Visitor] Export square(s=#{s})")
end

shapes = [{:circle, 2}, {:square, 4}]

Enum.each(shapes, fn
  {:circle, _} = sh -> Circle.accept(sh, AreaVisitor)
  {:square, _} = sh -> Square.accept(sh, AreaVisitor)
end)

IO.puts("---")

Enum.each(shapes, fn
  {:circle, _} = sh -> Circle.accept(sh, ExportVisitor)
  {:square, _} = sh -> Square.accept(sh, ExportVisitor)
end)
```

## Consequences

- Benefit: new operations cost one new visitor, zero shape edits; all of one operation's logic sits together.
- Cost: adding a new shape type forces every visitor to grow a branch — cheap operations, pricey elements.

## When to Use / When Not to Use

Use when:
- Element types are stable but operations over them keep growing (area, export, pricing, checks).
- You want each operation's cross-type logic in one reviewable unit.

Avoid when:
- New element types appear often — every addition ripples through all visitors (prefer plain polymorphism then).

## Examples

- `examples/elixir/visitor/`
- `examples/dart/visitor/`
- `examples/go/visitor/`
- `examples/rust/visitor/`

Expected outcome: an area visitor prices a circle and a square, then an export visitor reports both shapes.

## Exercise

Add a triangle element — update every visitor and note the ripple. Then add a perimeter visitor touching no element files, and compare the two change shapes.

## Self-check

- Who changes when a new operation appears? <details><summary>Answer</summary>Only the new visitor — elements keep their single accept method untouched.</details>
- Who changes when a new element appears? <details><summary>Answer</summary>Every visitor needs a new branch, which is this pattern's main cost.</details>
- How does accept dispatch work? <details><summary>Answer</summary>Double dispatch: the element's accept calls back the visitor method for its own type, so the operation picks the right branch per element.</details>

## Depth

### Basic Recap

Visitor adds an operation over a stable set of element types without placing
that operation in every element class. Elements accept a visitor and dispatch to
the method for their concrete type, while a visitor accumulates or returns the
operation's result. This is useful when new analyses are common but new element
kinds are rare. Adding an element kind still requires updating every concrete
visitor, which is the pattern's central trade-off.

### Complex Scenario

An infrastructure configuration model has stable nodes for compute, database,
queue, and network resources. Separate visitors validate security policy,
estimate monthly cost, and generate an execution manifest without turning each
resource class into a home for all three concerns. A validation visitor returns
structured findings attached to resource paths, while the cost visitor combines
usage context with node attributes. The resource graph stays independent of the
reporting and policy tools built over it.

**Edge cases (BEAM)**

- **Ordering:** A manifest visitor must honor dependencies between resources
  rather than treating traversal order as deployment order; dependency analysis
  belongs in the operation or an earlier plan. Traverse with an explicit plan,
  not recursion over whatever order the graph happens to yield.
- **Partial failure:** One malformed resource should produce a located finding
  and let validation continue where safe, instead of losing all other errors to
  the first exception. Collect findings in a list and rescue per-node.
- **Memory pressure:** Reusing one visitor across large graphs can retain every
  intermediate result, so accumulation needs bounded output or streaming. Avoid
  holding the whole result set; stream findings or cap the accumulator.
- **Concurrency:** A mutable visitor instance cannot be shared by simultaneous
  analyses unless its accumulation is isolated per traversal. In Elixir, prefer
  immutable accumulators threaded through the traversal, or one visitor process
  per traversal.
- **Cycles:** Configuration graphs can be cyclic (a service depending on
  itself via a load balancer). Track visited node identities in a `MapSet` and
  skip re-visiting; otherwise the visitor never terminates.
- **Hot code:** a visitor is a module; swapping it mid-traversal is not safe.
  Finish the traversal or restart with the new module.
- **Dispatch cost:** double dispatch adds a function call per node. For huge
  graphs, a single pattern-matching function over tagged tuples is faster and
  simpler; measure before adopting the full pattern.

Traversal control and operation logic should be separated enough to handle
cycles or shared nodes without duplicating policy code.

**Sketch** (illustrative pseudocode, not runnable):

```text
SecurityValidator.visitDatabase(node, path):
    if node.publiclyReachable and not node.explicitlyApproved:
        findings.add(path, PUBLIC_DATABASE)
    for child in node.children:
        child.accept(this, path.extend(child.name))

Analyze.run(root):
    validator = SecurityValidator(findings = StreamSink(limit))
    traversal.walkOnce(root, validator)  # visited identity set prevents cycles
    return validator.findings.summary()
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** The element hierarchy changes weekly, forcing edits to a
  dozen visitors, or visitors use type tests because elements lack proper double
  dispatch. Visitors that mutate resources while validating also blur analysis
  with transformation and make results traversal-dependent.
- **Review signal:** Look for empty visit methods added just to compile after a
  new node type, huge visitors handling unrelated operations, and shared mutable
  accumulators. If new element kinds are more frequent than new operations,
  ordinary polymorphic methods on the elements usually create less churn.

## Checkpoint

1. What changes when a new operation appears, and what stays untouched?
2. What changes when a new element type appears, and why is that the pattern's main cost?
3. How does double dispatch pick the right branch per element?
4. Why should a visitor be pure, and how do you keep it concurrency-safe?
5. When is a plain pattern-matching function better than the full Visitor pattern?

<details><summary>Answers</summary>

1. Only a new visitor module is added; elements keep their single `accept` method.
2. Every visitor gains a new branch (and possibly a new callback), because each operation must handle the new type.
3. The element's `accept` calls back the visitor method named for its own type, so the operation dispatches per element.
4. Visitors that mutate elements blur analysis with transformation and become traversal-dependent; thread an immutable accumulator instead.
5. When the element set changes often, or when operations are few — pattern matching is simpler and faster.
</details>


## Explore More

- [Protocols](https://hexdocs.pm/elixir/Protocol.html) — open dispatch over data types.
- [Behaviours](https://hexdocs.pm/elixir/behaviours.html) — checked contracts for plug-in visitors.
- [`MapSet`](https://hexdocs.pm/elixir/MapSet.html) — cycle detection in graph traversals.
- Exercise idea: add a `Triangle` element and watch every visitor gain a clause; compare with adding a `PerimeterVisitor` that touches no element files.
- Exercise idea: make the traversal cycle-safe and stream findings instead of accumulating them.


**Next:** End of Part VIII. 

*[Back to table of contents](../README.md)*
