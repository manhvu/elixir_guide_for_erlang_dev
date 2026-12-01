# Chapter 39 — Design Pattern: Decorator

## Intent

Wrap an object in add-on layers that extend its description and cost, keeping
the base untouched and add-ons freely combinable.

## Motivation

A cafe sells black coffee for $2, with milk and sugar as add-ons. Baking
every combination into subclasses (milky coffee, sweet coffee, milky-sweet
coffee) explodes with each new extra, and editing the base for every topping
risks breaking the plain drink. A decorator wraps any coffee: milk adds its
label and price around the inner drink, sugar does the same, so plain and
loaded drinks share one composable chain.

## Structure

```mermaid
flowchart LR
  Client --> Drink[Coffee Contract]
  Drink --> Plain[Black Coffee]
  Drink --> Milk[Milk Add-on]
  Drink --> Sugar[Sugar Add-on]
  Milk --> Drink
  Sugar --> Drink
```

- Component (Coffee) — the shared drink contract with description and cost
  steps.
- Concrete component (Black Coffee) — the plain $2 base drink.
- Decorators (Milk, Sugar) — hold an inner coffee and extend its
  description and cost.

## Implementation in Elixir

A decorator on the BEAM is a function (or module) that takes an inner value
and returns an extended value, plus a way to call the next layer. Three
idiomatic shapes:

1. **Data transformation** (pure, shown below). The inner drink is a
   `{description, cost}` tuple; each decorator is a one-argument function
   returning a new tuple. Composition is just `|>`. Cheapest option and the
   right default for stateless add-ons.

2. **Behaviour wrapper** (stateful or pluggable). Define a `Coffee`
   behaviour with `describe/1` and `cost/1`; a decorator module stores an
   inner module in its struct and delegates, adding its own work:

   ```elixir
   defmodule Milk do
     @behaviour Coffee
     defstruct [:inner]

     @impl true
     def describe(%Milk{inner: inner}), do: Coffee.describe(inner) <> ", milk"

     @impl true
     def cost(%Milk{inner: inner}), do: Coffee.cost(inner) + 1
   end
   ```

   Use this when decorators need configuration, identity, or to be selected
   at runtime.

3. **Middleware / Plug pipeline** for cross-cutting concerns (auth, retries,
   metrics, caching). Each layer is a function `conn -> conn` (or
   `request -> response`) and the stack is a list applied in order. This is
   the decorator pattern scaled to HTTP: transparent substitution, ordered
   composition, and a single composition root that names the stack.

Rules of thumb:

- Keep the decorator's interface identical to the component's. If a
  decorator adds new required methods, callers must downcast and the
  transparency is gone.
- Make order explicit and documented. Retries inside vs outside a cache, or
  metrics around vs inside retries, change semantics; name the stack at the
  composition root instead of letting each module add an invisible wrapper.
- Keep request-scoped state in the call context (the `conn`, a request
  struct, or an argument), never in the decorator's closure or process state.
- Prefer pure transformations; reach for a GenServer-backed decorator only
  when the add-on owns shared state (a cache, a rate limiter).

## Consequences

- Benefit: add-ons combine in any order at runtime with no subclass
  explosion; the base never changes.
- Cost / trade-off: long chains are harder to inspect than one flat object,
  and order-sensitive add-ons can surprise.

## When to Use / When Not to Use

Use when:

- Features layer onto a base in arbitrary combinations chosen at runtime.
- You want to extend behavior without subclassing or editing the base.

Avoid when:

- Combinations are fixed and few — plain variants or parameters are clearer
  than chains.
- Add-on order silently changes meaning and callers cannot be trusted to
  order correctly.

## Examples

Links to runnable code (same scenario, four languages):

- `examples/elixir/decorator/`
- `examples/dart/decorator/`
- `examples/go/decorator/`
- `examples/rust/decorator/`

Expected outcome: the plain coffee prints at $2 and the milk-plus-sugar
drink prints at $3.

## Exercise

Add a whipped-cream decorator costing $2. A black coffee with cream must
print $4, and stacking cream twice must print $6, with no edits to existing
add-ons.

## Self-check

- Where does the extra price live? <details><summary>Answer</summary>In each
  decorator — it adds its own amount around the inner drink's cost.</details>
- Decorator vs subclassing: what changed? <details><summary>Answer</summary>
  Combinations compose at runtime by nesting instead of being frozen as
  classes.</details>
- What is the main debugging risk? <details><summary>Answer</summary>Deep
  chains hide which layer contributed what; order and identity get harder to
  trace.</details>

## Depth

### Basic Recap

Decorator adds behavior around an object while preserving the interface
callers already use. Decorators can be layered, so independent capabilities
such as metrics, authentication, or caching compose without a subclass for
every stack. Each wrapper normally delegates to an inner component and
contributes work before or after that call. Composition order becomes part of
the behavior and must be designed rather than treated as incidental wiring.

### Complex Scenario

An internal HTTP client starts with a minimal transport and is decorated with
authentication, retries, caching, and metrics. Application services see only
the standard client interface regardless of the stack selected for an
endpoint. The team must decide whether retries sit outside authentication so
refreshed headers are generated per attempt, and whether metrics measure each
attempt or the whole logical request. Those semantics come from wrapper
placement, not from the base transport.

### Edge cases (BEAM)

- **Order and double effects.** A retry decorator inside a cache may bypass
  caching on later attempts, while one outside it may repeat cache failures.
  Write the desired sequence down at the composition root and test the stack,
  not only individual wrappers.
- **Shared mutable state.** Reusing one decorator with per-request fields
  (headers, timing) mixes requests across processes. On the BEAM the fix is
  structural: pass request state as an argument or in the `conn`/request
  struct; never mutate a closure or a long-lived process's fields.
- **Partial failure and observability.** A response received before a metrics
  backend fails should not become a failed business request unless
  observability is deliberately mandatory. Separate "best-effort telemetry"
  from "required side effect" in the decorator's contract.
- **Stack depth and memory.** Each layer allocates a new tuple/struct per
  call; deep stacks (10+ layers) are fine but show up in profiles. Flatten
  trivial pass-throughs and measure before optimizing.
- **Recursion hazards.** A decorator that wraps itself (directly or through
  a registry lookup) recurses until the process stack overflows. Guard
  construction with an explicit "inner must not be self" check or a depth
  counter in debug builds.
- **Hot code reload.** Behaviour-based decorators upgrade cleanly because
  dispatch goes through module tables; pure-function decorators in anonymous
  functions captured in long-lived processes do not — restart the owning
  process after upgrading.

A composition root should name the full stack and document its order instead
of letting each module add another invisible wrapper.

**Sketch** (illustrative pseudocode, not runnable):

```text
transport = HttpTransport()
attempts = MetricsDecorator(
    AuthDecorator(transport, tokenSource),
    scope = PER_ATTEMPT
)
logical = MetricsDecorator(
    RetryDecorator(attempts, retryPolicy),
    scope = PER_REQUEST
)
client = CacheDecorator(logical, cachePolicy)

response = client.send(request)
# Authentication is refreshed per attempt; request metrics surround retries.
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** Critical business rules hide in long wrapper stacks,
  and changing one decorator's position silently changes security or
  consistency. Decorators that expose new required methods also force callers
  to downcast, defeating transparent substitution.
- **Review signal:** Look for anonymous chains assembled in several places,
  decorators with different interface behavior, and tests that exercise only
  one wrapper at a time. Duplicate metric counts, surprising cache hits, and
  authentication traces with stale tokens are operational clues that ordering
  assumptions were never made explicit.

## Elixir Example

Run with: `elixir main.exs` (single file, no dependencies)

```elixir
# Component = Coffee contract (describe/cost). ConcreteComponent = black_coffee.
# Decorators = milk/sugar wrap an inner coffee and extend it.
defmodule Coffee do
  # ConcreteComponent: the plain base drink.
  def black_coffee, do: {"Black coffee", 2}

  # Decorator: Milk wraps any coffee, extending description and cost.
  def milk({desc, cost}), do: {"#{desc}, milk", cost + 1}

  # Decorator: Sugar wraps any coffee, extending description and cost.
  def sugar({desc, cost}), do: {"#{desc}, sugar", cost + 0}

  # Decorator: Whipped cream (exercise) — $2 on top of the inner drink.
  def cream({desc, cost}), do: {"#{desc}, cream", cost + 2}

  def show({desc, cost}), do: "[Decorator] #{desc}: $#{cost}"
end

# Client stacks decorators around the base at runtime.
plain = Coffee.black_coffee()
loaded = plain |> Coffee.milk() |> Coffee.sugar()

IO.puts(Coffee.show(plain))
IO.puts(Coffee.show(loaded))

# Exercise check: cream twice on a black coffee is $6.
IO.puts(Coffee.show(Coffee.black_coffee() |> Coffee.cream() |> Coffee.cream()))
```

## Checkpoint

1. Why is a decorator usually a function on the BEAM rather than a subclass?
2. What breaks transparent substitution, and how do you detect it in review?
3. Where must request-scoped state live, and why not in the decorator closure?
4. How does order between `CacheDecorator` and `RetryDecorator` change
   semantics?
5. When should a decorator be a GenServer, and when is that overkill?

<details><summary>Answers</summary>

1. Elixir have no inheritance; behavior is composed by passing data
   through functions or modules, and `|>` makes the chain read top-down.
2. Adding methods the component does not have, or changing return shapes, so
   callers must downcast. Review for callers pattern-matching on concrete
   decorator types.
3. In the call context (argument, `conn`, request struct). A closure or
   long-lived process field is shared across requests and mixes them.
4. Retry inside cache bypasses caching on later attempts; retry outside
   repeats cache failures. The sequence is a design decision, not wiring.
5. Only when the add-on owns shared state (cache, rate limiter). Stateless
   add-ons should stay pure functions.
</details>


## Explore More

- [Behaviours](https://hexdocs.pm/elixir/Behaviour.html) — compile-time
  contracts for pluggable decorators
- [Plug](https://hexdocs.pm/plug/Plug.html) — the canonical BEAM middleware/
  decorator pipeline
- [Function composition and `|>`](https://hexdocs.pm/elixir/Kernel.html#%7C%3E/2)
  — the pipeline operator that makes decoration readable
- Exercise idea: build a `LoggingDecorator` module wrapping a `Coffee`
  behaviour and assert it calls the inner `cost/1` exactly once
- Exercise idea: reorder `milk` and `cream` and observe whether cost changes;
  document why order is (or is not) significant for your add-ons


**Next:** [Chapter 40 — Design Pattern: Facade](40-facade.md)

*[Back to table of contents](../README.md)*
