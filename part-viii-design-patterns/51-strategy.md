# Chapter 51 — Design Pattern: Strategy

## Intent

Package each variant of one step behind a common interface so the caller can swap variants at runtime without rewriting its flow.

## Motivation

A shop checkout totals an order the same way every time, but payment differs:
card talks to a gateway, cash just opens a drawer, wallet calls a phone API.
Branching inside the order code for each method grows brittle — every new
method edits the same function and risks breaking the others. Strategy moves
each payment into its own unit and lets the order hold whichever one is
selected.

## Structure

```mermaid
flowchart LR
  Order[Order Context] --> Pay[PayMethod Strategy]
  Pay --> CardPay[Card Payment]
  Pay --> CashPay[Cash Payment]
  Pay --> WalletPay[Wallet Payment]
```

- Context (Order) — owns the flow and the currently chosen method; delegates the pay step.
- Strategy (PayMethod) — the shared payment step contract.
- Concrete strategies — CardPay, CashPay, WalletPay with distinct steps.

## Implementation in Elixir

Elixir gives you two natural shapes; pick the lightest that fits:

1. **Function strategy (lightest).** Pass a `fun` (`&CardPay.pay/1` or an
   anonymous `fn amount -> ... end`). The context calls `pay_fn.(amount)`. Best
   when the variant is a single step with no shared state.
2. **Behaviour + module (checked).** Define `PayStrategy` with `@callback pay/1`;
   concrete modules implement it. The context holds a module atom and calls
   `strategy_mod.pay(amount)`. Compile-time checking of the contract, and easy
   discovery via `Code.ensure_loaded?/1`.
3. **MFA / tuple strategy.** Store `{Module, :fun, [extra_args]}` and invoke
   with `apply/3`. Useful for configuration-driven selection and for passing
   extra context without closures (closures don't serialize across nodes).

Guidelines:

- Keep the strategy contract **narrow and total**: same input type, same output
  type, same error shape. Normalize diagnostics in the context.
- Push shared mutable state out of strategies: pass it in, or hide it behind a
  context-owned store with atomic operations.
- Resolve strategy names to module atoms at boot; validate against an allow-list.
- For testing, each strategy module is independently testable with no context.

### Runnable Single-File Example

Save as `strategy.exs` and run with `elixir strategy.exs`:

```elixir
defmodule PayStrategy do
  @callback pay(amount :: number()) :: String.t()
end

defmodule CardPay do
  @behaviour PayStrategy
  def pay(amount), do: "[Strategy] Paying $#{amount} by card (gateway approved)"
end

defmodule CashPay do
  @behaviour PayStrategy
  def pay(amount), do: "[Strategy] Paying $#{amount} by cash (drawer opened)"
end

defmodule WalletPay do
  @behaviour PayStrategy
  def pay(amount), do: "[Strategy] Paying $#{amount + 1} by wallet (fee included)"
end

defmodule Order do
  # Context: owns flow, delegates the variant step to the chosen strategy module.
  def checkout(amount, strategy_mod) do
    IO.puts(strategy_mod.pay(amount))
  end
end

Order.checkout(100, CardPay)
Order.checkout(100, CashPay)
Order.checkout(100, WalletPay)
```

## Consequences

- Benefit: new methods plug in without editing order flow; each method stays testable alone.
- Cost: more small units to discover; caller must still choose correctly, which can push selection logic elsewhere.

## When to Use / When Not to Use

Use when:
- Multiple variants of one step swap at runtime or per configuration.
- You want to test each variant without running the whole flow.

Avoid when:
- Only one variant exists and none is foreseen, or variants differ in flow shape rather than one step.

## Examples

- `examples/elixir/strategy/`
- `examples/dart/strategy/`
- `examples/go/strategy/`
- `examples/rust/strategy/`

Expected outcome: paying $100 by card then by cash prints two distinct lines with the same total.

## Exercise

Add a wallet method that charges a $1 fee. Total must still print $101 for wallet and $100 for others. Do not edit the order flow file beyond registering the new method.

## Self-check

- Who owns variant selection? <details><summary>Answer</summary>The caller/Context wiring, not the strategies — strategies only execute.</details>
- Strategy vs if-else: what changed? <details><summary>Answer</summary>Branching moved from inline conditionals to polymorphic delegation; adding a method adds a unit instead of editing a function.</details>
- When would State fit better? <details><summary>Answer</summary>When the object itself changes behavior as its internal status evolves, not when the caller picks a method.</details>

## Depth

### Basic Recap

Strategy encapsulates interchangeable algorithms behind one contract and lets a
context delegate the varying step. Selection occurs through configuration,
request attributes, or composition rather than a growing conditional inside the
workflow. Each strategy should honor compatible inputs, outputs, and failure
semantics. The pattern separates algorithm choice from orchestration, but it
does not decide which choice is safe for a given situation.

### Complex Scenario

A distributed API gateway enforces request limits using fixed-window,
sliding-window, and token-bucket strategies behind a `LimitAlgorithm` interface.
The limiter context loads a client's current state, delegates the decision, and
returns a common allow-or-throttle result with retry metadata. Administrators
select an algorithm per route without modifying request handling. Shared state
storage and concurrency requirements are part of the strategy contract, not an
afterthought hidden in each implementation.

**Edge cases (BEAM)**

- **Concurrency:** Simultaneous requests can all pass if read-modify-write state
  updates are not atomic, even though each strategy works in a single-threaded
  test. In Elixir, prefer atomic ETS operations, `:ets.update_counter/4`, or a
  serialized GenServer for the shared bucket; never do read-then-write in the
  strategy itself.
- **Retries:** A client retry is another request and normally consumes budget;
  internal gateway retries need a clear rule about whether they re-enter the
  strategy. Mark internal calls with a flag or a separate code path.
- **Partial failure:** If the shared state store is unavailable, the context must
  apply a route-specific fail-open or fail-closed policy and report degraded
  enforcement. Keep this policy in the context, not scattered in strategies.
- **Memory pressure:** High-cardinality client keys require expiry and bounded
  local caches regardless of the chosen algorithm. Use TTLs and LRU eviction;
  avoid unbounded ETS tables.
- **Selection safety:** a configurable strategy name accepted without validation
  can become an unsafe runtime dependency lookup. Resolve names to module atoms
  at boot and reject unknowns; never `String.to_atom/1` on request input.
- **Hot code:** strategies as modules can be hot-swapped, but in-flight calls
  using old module references keep running the old code. Version your state
  shape and handle `:undef`/missing callbacks gracefully.

Strategies may return different diagnostic details, but the context must
normalize them without weakening the common decision contract.

**Sketch** (illustrative pseudocode, not runnable):

```text
RateLimiter.check(request):
    policy = policies.forRoute(request.route)
    key = policy.clientKey(request)
    result = policy.algorithm.consumeAtomically(key, request.cost, clock.now)
    return Decision(result.allowed, result.retryAfter, policy.name)

Gateway.handle(request):
    try:
        decision = limiter.check(request)
    except StateStoreUnavailable:
        decision = degradedDecisionFor(request.route)
    return forward(request) if decision.allowed else throttle(decision)
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** Strategies have subtly incompatible contracts, and the
  context grows type checks to compensate for different result shapes or state
  requirements. Introducing separate strategy classes for trivial one-line
  branches can also obscure behavior without enabling real interchange.
- **Review signal:** Look for selection strings scattered through request code,
  algorithms with different retry or atomicity assumptions, and tests that never
  exercise strategies under contention. A configurable strategy name accepted
  without validation can turn a small extension point into an unsafe runtime
  dependency lookup.

## Checkpoint

1. Who owns strategy selection, and why must strategies stay ignorant of it?
2. What is the difference between a function strategy and a behaviour+module strategy in Elixir?
3. Why is read-modify-write inside a strategy dangerous on the BEAM, and what is the fix?
4. How do you safely turn a configuration string into a strategy module?
5. When is Strategy the wrong tool and plain `if`/pattern matching the right one?

<details><summary>Answers</summary>

1. The caller/context wiring owns selection; strategies only execute, which keeps them interchangeable and independently testable.
2. A function strategy is a `fun` value (light, no compile-time contract); a behaviour+module strategy gives `@callback` checking and discoverable modules.
3. Concurrent processes can race and all pass; serialize the shared state (GenServer) or use atomic ETS operations.
4. Resolve at boot against an allow-list of known modules; never `String.to_atom/1` on request input.
5. When there is one variant, or variants differ in flow shape rather than one step — then branching or a different pattern fits better.
</details>


## Explore More

- [Elixir behaviours](https://hexdocs.pm/elixir/behaviours.html) — `@callback` and `@macrocallback` for checked strategy contracts.
- [Function captures and anonymous functions](https://hexdocs.pm/elixir/Function.html) — the lightest strategy form.
- [`apply/3` and MFA tuples](https://hexdocs.pm/elixir/Kernel.html#apply/3) — configuration-driven dispatch.
- Exercise idea: add a `CryptoPay` strategy and register it in a map at boot; reject unknown names with a clear error.
- Exercise idea: make the wallet strategy read a fee from an ETS table and benchmark contention with `:timer.tc/3`.


**Next:** [Chapter 52 — Design Pattern: Template Method](52-template-method.md) — fixed skeleton, varying step.

*[Back to table of contents](../README.md)*
