# Chapter 45 — Design Pattern: Interpreter

## Intent

Define a tiny language as composable expression objects, each able to evaluate itself in a shared context.

## Motivation

A settings page lets power users type rules like "3 + x" where x is a live value. A tangle of string splits and special cases breaks the moment subtraction or nesting appears. Modeling each piece — numbers, variables, plus — as an expression that evaluates itself turns parsing into assembly and evaluation into one recursive call.

## Structure

```mermaid
flowchart LR
  Client[Client] --> Expr[Expression]
  Expr --> Num[Number]
  Expr --> Var[Variable]
  Expr --> Add[Add]
  Add --> Expr
  Client --> Ctx[Context x=4]
```

- Context — holds variable bindings (here x = 4) every expression can read.
- Abstract Expression — the shared evaluate contract.
- Terminal expressions (Number, Variable) — leaves with no children.
- Nonterminal expression (Add) — combines child expressions and evaluates them.

## Implementation in Elixir


The natural representation is tagged data: structs for nodes and one recursive
`eval/2` with a clause per node type. No class hierarchy, no visitor boilerplate.

- **Nodes as structs.** `%Num{value: 3}`, `%Var{name: :x}`, `%Add{left: ..., right: ...}`.
  Structs give you field validation and pattern-matchable tags for free.
- **One eval function.** `Interpreter.eval(expr, ctx)` has a clause per node:
  `eval(%Num{value: n}, _) -> n`, `eval(%Var{name: n}, ctx) -> ctx[n]`,
  `eval(%Add{left: l, right: r}, ctx) -> eval(l, ctx) + eval(r, ctx)`.
  Adding a rule = adding a struct and a clause.
- **Context is separate.** Keep variable bindings in a plain map passed to every
  `eval/2`; never store them in the tree, so one tree evaluates under many
  contexts and stays shareable across processes.
- **Parsing.** Build the tree with a hand-written recursive-descent parser or a
  library (`NimbleParsec`). Keep parsing (syntax) separate from evaluation
  (semantics) and from validation (types).
- **Validation/limits.** Check node count and depth before evaluating to avoid
  stack overflow on hostile input; reject unknown fields and unbound variables
  with explicit errors.
- **Three-valued logic.** If the language supports `and`/`or` with missing
  provider values, define a clear `:unknown` outcome and short-circuit rules
  explicitly rather than coercing to false.
- **Caching.** Parse once, cache the tree (e.g., in ETS or `:persistent_term`),
  evaluate many times against different contexts. Trees are immutable and safe
  to share.
- **Performance.** Tree-walking is slow for hot paths; for anything beyond a
  tiny rule language, compile to a function or use a real parser/VM.

### Runnable single-file example

Save as `interpreter.exs` and run with `elixir interpreter.exs`:

```elixir
# Interpreter: evaluate "3 + x" with x = 4.
defmodule Num do
  defstruct [:value]
end

defmodule Var do
  defstruct [:name]
end

defmodule Add do
  defstruct [:left, :right]
end

defmodule Interpreter do
  def eval(%Num{value: n}, _ctx), do: n
  def eval(%Var{name: name}, ctx), do: Map.fetch!(ctx, name)
  def eval(%Add{left: l, right: r}, ctx), do: eval(l, ctx) + eval(r, ctx)
end

defmodule Expr do
  def num(value), do: %Num{value: value}
  def var(name), do: %Var{name: name}
  def add(left, right), do: %Add{left: left, right: right}
end

ctx = %{x: 4}
expr = Expr.add(Expr.num(3), Expr.var(:x))
IO.puts("[Interpreter] 3 + x = #{Interpreter.eval(expr, ctx)}")
```

## Consequences

- Benefit: each grammar rule is one small unit; extending the language means adding a unit, not rewriting a parser.
- Cost: class count grows per rule, and interpretation is slower than compiled code — unsuitable for large or hot languages.

## When to Use / When Not to Use

Use when:
- The language is tiny and stable (config rules, simple filters, demo arithmetic).
- You want evaluation logic next to each rule for readability.

Avoid when:
- The grammar is large, performance matters, or a real parser library already exists — use a parser instead.

## Examples

- `examples/elixir/interpreter/`
- `examples/dart/interpreter/`
- `examples/go/interpreter/`
- `examples/rust/interpreter/`

Expected outcome: evaluating "3 + x" with x = 4 prints 7.

## Exercise

Add a Subtract expression and evaluate "10 - x" with x = 4. Then add Multiply and check "3 + x * 2" — decide whether your parser handles precedence or evaluates left to right, and document it.

## Self-check

- Where do variables get their values? <details><summary>Answer</summary>From the shared Context object passed into every evaluate call, not from the expression nodes themselves.</details>
- Terminal vs nonterminal: what differs? <details><summary>Answer</summary>Terminal nodes are leaves (a number or variable lookup); nonterminal nodes hold child expressions and combine their results.</details>
- When should you NOT use Interpreter? <details><summary>Answer</summary>For a big or fast language — grammar growth explodes class count and tree-walking is slow; reach for a parser generator.</details>

## Depth

### Basic Recap

Interpreter represents the grammar of a small language as expressions that can
be evaluated in a context. Terminal expressions read values or constants, and
nonterminal expressions combine child expressions according to language rules.
Parsing builds the expression tree; evaluation interprets it without embedding
language-specific branches throughout the client. This suits a bounded grammar,
not the accidental creation of an unmaintainable general-purpose language.

### Complex Scenario

A fraud review service lets analysts write a restricted rules language such as
`amount > limit and country in allowedCountries`. A parser produces an abstract
syntax tree, a validator checks fields and types, and expressions evaluate
against one transaction context. Approved trees are cached so repeated decisions
do not repeatedly parse the same rule text. Analysts can change rules without
deploying the decision service, but they cannot execute arbitrary host code.

**Edge cases**

- **Concurrency:** Immutable expression trees may be shared across evaluations,
  while transaction values and random or clock inputs must remain in a separate
  per-request context. In the BEAM, sharing the tree across processes is free
  (immutable terms are shared by reference), but the context must be built fresh
  per request.
- **Memory pressure:** Rule caching needs size limits, and deep or very wide
  expressions require depth and node-count validation before recursive
  evaluation exhausts the stack. Guard recursion with an explicit depth counter.
- **Partial failure:** A missing risk-provider value should yield an explicit
  unknown or policy-driven outcome instead of being coerced to zero or false.
  Return `{:error, :unbound, name}` or a three-valued result.
- **Security:** The language must be deliberately restricted — no host function
  calls, no I/O, no mutation. Validate the tree against an allow-list of node
  types before caching.
- **Determinism:** Evaluation must be deterministic within the supplied context;
  avoid reading the clock or random inside nodes unless captured in the context.
- **Performance:** For high-volume decisions, consider compiling the tree to a
  function (via macros) instead of walking it each time.

Evaluation must be deterministic within the supplied context, with a clear
three-valued comparison policy if unknown values are part of rule decisions.

**Sketch** (illustrative pseudocode, not runnable):

```text
AndExpression.evaluate(context):
    left = leftExpression.evaluate(context)
    if left == FALSE:
        return FALSE
    right = rightExpression.evaluate(context)
    return threeValuedAnd(left, right)

RuleEngine.decide(transaction):
    tree = ruleCache.getOrParse(ruleId, ruleText, limits)
    validator.assertApproved(tree)
    context = EvaluationContext(transaction, providerValues)
    return tree.evaluate(context).toDecision(policy)
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** New operators, statements, variables, and exceptions are
  added until a homemade interpreter becomes an untested programming language.
  Evaluating raw strings as host-language code to escape grammar maintenance is
  a severe security failure, not a convenient extension.
- **Review signal:** Watch for expression classes that perform I/O, mutable
  variables stored in shared tree nodes, recursive evaluation with no depth
  guard, and grammar changes without parser and validation tests. If domain
  rules need full language tooling, use an established sandbox or embed a
  deliberately selected rules engine instead.

## Elixir Example

Run with: `cd examples/elixir/interpreter && elixir main.exs`

```elixir
# Expressions: Number/Variable are terminals, Add is nonterminal.
# Context = map with x = 4. Client builds "3 + x" and evaluates it.
defmodule Num do
  def eval(n, _ctx), do: n
end

defmodule Var do
  def eval(name, ctx), do: ctx[name]
end

defmodule Add do
  def eval({a, b}, ctx), do: a.(ctx) + b.(ctx)
end

ctx = %{x: 4}
three = fn c -> Num.eval(3, c) end
x = fn c -> Var.eval(:x, c) end
IO.puts("[Interpreter] 3 + x = #{Add.eval({three, x}, ctx)}")
```

## Checkpoint

1. In the runnable example, what does `Interpreter.eval/2` return for
   `"3 + x"` with `x = 4`?
2. Why must the context be passed into every `eval/2` call instead of stored
   in the tree?
3. How do you keep a hostile/deep expression from overflowing the stack?
4. A cached rule tree is shared by 100 processes. What is safe to share and
   what must be per-request?
5. When should you stop using an interpreter and reach for a parser/VM?

<details><summary>Answers</summary>

1. `7`.
2. So one tree evaluates under many contexts and stays shareable; storing
   bindings would couple the tree to one request and break reuse.
3. Validate node count and depth before evaluating; use an explicit depth
   counter in recursive eval.
4. The immutable tree is safe to share by reference; the context (transaction
   values, clock, random) must be built fresh per request.
5. When the grammar grows, performance matters, or you need full language
   tooling — use a parser generator or a sandboxed rules engine.

</details>

## Explore More

- `NimbleParsec` for real parsers that build expression trees.
- Protocols for extensible node types (`eval/2` as a protocol).
- `:persistent_term` / ETS for caching approved rule trees.
- Three-valued logic libraries and policy-driven decisions.
- Compare with Visitor (Ch 53): Visitor adds operations to a fixed tree;
  Interpreter fixes the operation (eval) and varies the nodes.
- Exercise: add `Sub` and `Mul`, parse `"3 + x * 2"`, and document precedence.
- Exercise: add depth/node-count validation and a `:unknown` outcome for
  unbound variables.

**Next:** [Chapter 46 — Design Pattern: Iterator](46-iterator.md) — traverse a collection without exposing its representation.

*[Back to table of contents](../README.md)*
