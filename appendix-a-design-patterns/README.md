# Appendix A — Design Patterns on the BEAM

> **You already know OTP. Design patterns are the vocabulary for the parts
> you build on top of it.**

This appendix collects the 23 Gang-of-Four design patterns as they appear in the
BEAM world. Each pattern is adapted from the
[`design_patterns`](https://github.com/manhvu/design_patterns) study
resource — runnable Elixir examples (`elixir main.exs`) live there under
`examples/elixir/<pattern>/`, not in this repo.

The patterns are the same ones you meet in any object-oriented catalog, but the
*idiomatic* implementation changes on the BEAM: a Singleton becomes a
named GenServer or a supervised process, an Observer becomes a PubSub
broadcast, a Strategy becomes a behaviour or a function passed as data. The
*intent* and the *trade-offs* do not change — only the mechanism.

---

## What a design pattern means on the BEAM

A design pattern is a **name for a recurring solution to a recurring
problem** — not a class diagram, not a library, not a framework. On the BEAM
that distinction matters more than anywhere else, because the language you
are patterning in is functional, immutable, and process-oriented rather than
object-oriented and mutable.

Three consequences follow, and they shape every chapter in this part:

1. **The intent survives; the mechanism changes.** "Ensure a single
   instance," "swap an algorithm at runtime," "notify observers of a change"
   are goals, not code shapes. GoF describes them with classes, inheritance,
   and mutable state because that is the vocabulary of the languages the
   book was written for. On the BEAM the same goals are met with named
   processes, higher-order functions, and messages — sometimes with *less*
   code, sometimes with *more* ceremony around failure and supervision.

2. **Patterns are vocabulary, not mandates.** A pattern's value is that two
   engineers can say "this is a Strategy" and agree on the shape of the
   problem and the trade-offs. It is not a license to build a class
   hierarchy. Many GoF patterns exist to work around limits of
   object-oriented languages (no first-class functions, no pattern matching,
   no cheap processes); in Elixir those limits do not exist, and the
   pattern collapses into something smaller — often a function, a clause, or
   a struct. See *Idioms that replace patterns*.

3. **State-carrying patterns inherit OTP's rules.** Any pattern that holds
   mutable state (Singleton, State, Memento, Flyweight, Proxy cache,
   Mediator) is really a question about *where state lives and who owns
   failure*. On the BEAM the answer is almost always "a supervised process,"
   and that answer drags in restart semantics, idempotency, partial failure,
   and observability. See *Concurrency, failure, and state*.

Read each chapter for the intent and the trade-offs; treat the Elixir
implementation as one idiomatic answer among several, and ask "is there a
smaller answer?" before climbing the ladder below.

---

## The Elixir implementation ladder

When you need polymorphism, extensibility, or shared state, climb only as
far as the problem demands. Each rung adds power and cost; most problems
stop at the first two.

| Rung | Tool | When to climb | Cost you take on |
|------|------|---------------|------------------|
| 1 | Plain functions / pattern matching | One call site, shape-driven dispatch, no shared state | None — start here |
| 2 | Higher-order functions (`fun`) | Ad-hoc variation passed by the caller; single operation | Closure lifetime, capture |
| 3 | Structs (+ `@derive`) | You need a named, typed bundle of data with field rules | Compile-time field set |
| 4 | Behaviours (`@behaviour`, `@callback`, `@impl`) | Few swappable implementations with lifecycle (supervision, restarts, config) | Module contract, compile checks |
| 5 | Protocols (`defprotocol`/`defimpl`) | Open set of data types; extending types you do not own | Consolidation, dispatch table |
| 6 | `Agent` / `Task` | State holder with get/set; one-shot async work | A process + its mailbox |
| 7 | `GenServer` | Timers, multiple message kinds, complex transitions | Callback boilerplate, serialization |
| 8 | `gen_statem` | Explicit state machine with enter/exit and timeouts | State-machine discipline |
| 9 | `DynamicSupervisor` + `Registry` | Processes created on demand, looked up by key | Supervision tree, naming |
| 10 | ETS / `:persistent_term` | Read-heavy shared data; must survive crashes; no callbacks | Memory ownership, concurrency rules |
| 11 | `Phoenix.PubSub` / `Registry` dispatch | Broadcast to many followers; decoupled observers | Topic naming, delivery guarantees |

Decision rules of thumb:

- **Fun first.** If one caller varies one step, pass a function. No behaviour,
  no process.
- **Behaviour when supervision is needed.** The moment an implementation must
  be restarted, named, or swapped by configuration rather than by a caller's
  argument, it earns a behaviour (and usually a GenServer behind it).
- **Protocol for types you do not own.** When the dispatch key is the *shape
  of the value* and outsiders should be able to add cases, that is a
  protocol — behaviours cannot be extended without modifying the behaviour's
  module list.
- **Process only for state or concurrency.** Do not spawn a process to hold
  pure logic; spawn one to hold state, serialize access, or survive a crash.
- **ETS is not a GenServer.** Read-heavy caches belong in ETS; putting them
  behind a GenServer serializes readers and becomes the bottleneck.

Escalation is cheap to defer and expensive to undo: start low, promote when a
concrete need appears (a second implementation, a restart requirement, a
performance measurement), never in anticipation.

---

## Mapping GoF to BEAM primitives

| GoF pattern | Idiomatic BEAM form | Notes |
|-------------|---------------------|-------|
| Singleton | Named, supervised GenServer/Agent (or `:persistent_term`/ETS owner) | One owner process; name via module or `{:via, Registry, …}`; restart policy defines "single" |
| Abstract Factory | Family of modules behind one behaviour + a selector function | The "factory" is usually just a function returning a module or struct |
| Builder | Struct pipeline with `with`/`|>` and a final validation step | No director object; the struct update syntax is the builder |
| Factory Method | One flow, creators pick the product — behaviour callback or function clause | Often collapses to a `case`/function head |
| Prototype | Struct update (`%{proto \| field: v}`) or `struct/2` | Cheap because data is immutable; "clone" is a view |
| Adapter | Behaviour + wrapper module translating calls | Wrap at the boundary; keep the adaptee untouched |
| Bridge | Behaviour split: abstraction module + implementation behaviour | Vary both sides independently via modules |
| Composite | Recursive structs (a node is a sum type) | Pattern matching replaces `isComposite()` checks |
| Decorator | Wrapper function or module around a function/behaviour | Functions compose with `|>`; no subclassing needed |
| Facade | Context module (Phoenix context / Ash domain) | One module exposing a curated API over subsystems |
| Flyweight | Shared immutable data, ETS table, or `:persistent_term` | Sharing is free for immutable terms; ETS for large binaries |
| Proxy | Wrapper module, `Plug`, or middleware | Guard/cache/defer by wrapping the call site |
| Chain of Responsibility | Pipeline of functions (`|>`) or middleware stack | Each step decides pass-through vs handle |
| Command | Struct implementing a behaviour (`execute/1`, `undo/1`) | Requests become data; queueable, replayable, undoable |
| Interpreter | Pattern matching + AST (macros/quoted expressions) | Elixir's own macros are the canonical example |
| Iterator | `Stream` / `Enum` (Enumerable protocol) | Lazy vs eager; composable pipelines |
| Mediator | GenServer hub or Phoenix Channel | Centralizes peer coordination; beware the god process |
| Memento | Snapshot struct stored by originator or a process | Immutable snapshot; restore is struct replacement |
| Observer | `Phoenix.PubSub` or `Registry` + `handle_info` | Fan-out by topic; delivery is async message |
| State | `gen_statem` or explicit state machine module | Behaviour follows status; transitions are data |
| Strategy | Behaviour or higher-order function | Swappable single step; behaviour when supervised |
| Template Method | Behaviour with default callbacks + `super`-style orchestration, or `with` pipeline | Fixed skeleton, varying step |
| Visitor | Protocol + traversal function | New ops without editing the structure; protocol dispatch on node type |

Two patterns deserve explicit comment because they are the most commonly
mis-implemented on the BEAM:

- **Singleton.** There is no "one instance" language feature. The real
  questions are naming (module atom vs `{:via, Registry, key}`), ownership
  (which supervisor starts it), and restart (a restarted Singleton loses
  in-memory state unless you persist). A Singleton that stores important
  state should be a GenServer with recovery, not an Agent.
- **Observer.** Synchronous observer lists (the GoF version) do not exist
  naturally; the BEAM version broadcasts a message and lets each observer
  react in its own process. That changes delivery semantics (async, possibly
  dropped, possibly reordered) and you must design for it.

---

## Idioms that replace patterns

Many GoF patterns are workarounds for missing language features. In Elixir
they collapse, and reaching for the full pattern is over-engineering:

- **Strategy / Template Method** → a function argument. If the variation is
  one call, pass `fn x -> … end`. No behaviour, no class.
- **Command** → a struct + a function, sometimes just a tuple
  `{:send_email, user_id}`. You only need the behaviour form when you need
  `undo/1` or a uniform execution contract across heterogeneous commands.
- **Decorator** → function composition with `|>`. Wrapping a function in
  another function is one line; no inheritance chain.
- **Composite** → a recursive struct matched by clause. No `Component`
  interface; `%Node{children: [..]}` and a recursive function.
- **Iterator** → `Stream`/`Enum` and the `Enumerable` protocol. You almost
  never write an iterator object.
- **Prototype** → struct update. Immutability means "clone then tweak" is
  just `%{proto | field: v}`; there is no mutation to defend against.
- **Factory** → a function. "Which module to instantiate" is usually a
  `case` over an atom or a config value.
- **Facade** → a module. Phoenix contexts and Ash domains *are* facades;
  nothing else is required.
- **Chain of Responsibility** → `|>` pipeline or Plug middleware. Each
  function returns either a handled result or passes the value on.
- **Interpreter** → pattern matching on AST. Elixir's macros mean you often
  do not write an interpreter at all; you transform at compile time.
- **State** → sometimes just a function returning the next state. Reach for
  `gen_statem` only when transitions, timeouts, and enter/exit actions
  justify the machinery.

The heuristic: if the pattern's implementation is shorter than the pattern's
name in your code, you are probably over-applying it. Patterns earn their
keep when they name a *boundary* (between modules, processes, or systems) or
a *recurring decision* that more than one person must make.

---

## Concurrency, failure, and state

Patterns involving state must answer questions that GoF never asks, because
GoF assumes a single address space with mutable objects. On the BEAM:

- **Who owns the state?** A pattern that "holds state" (Singleton, State,
  Memento, Mediator, Flyweight cache) must pick an owner process or storage
  (ETS/`:persistent_term`). State that lives in a plain module attribute is
  per-node compile-time data, not runtime state.
- **What happens on crash?** Supervision restarts the owner from its
  `start_link` args — all in-memory mutations are gone unless you persist or
  rebuild. Decide per pattern whether state is *restartable-ephemeral*
  (counters, caches) or *durable* (must survive restarts; use Ecto/ETS
  with recovery, or `handle_continue`).
- **Let it crash, but define the crash boundary.** A Singleton GenServer
  crashing takes down its callers only if they are linked; use
  `Task.Supervisor.async_nolink` + `yield/shutdown` when a failure must be a
  value, not an exit. See Ch 05 §5.5.2.
- **Partial failure.** Distributed or multi-process patterns (Observer,
  Mediator, Chain) can have some participants fail. Design delivery as
  best-effort with timeouts and retries rather than assuming all-or-nothing;
  `Task.async_stream` with `on_timeout: :kill_task` is the standard shape.
- **Idempotency.** Restarted processes re-run their init; messages may be
  redelivered. Commands and state transitions should be idempotent or carry
  an idempotency key.
- **Serialization.** A GenServer serializes all access to its state. That is
  a feature (no locks needed) and a liability (a slow callback blocks every
  client). Keep callbacks short; move heavy work to `Task`.
- **Naming and discovery.** Prefer `{:via, Registry, {reg, key}}` over
  global atoms for dynamically created owners; global atoms leak across
  tests and deploys.

In short: when you implement a stateful pattern, write down the owner, the
restart policy, and the recovery story before writing the callback.

---

## Testing patterns in Elixir

- **Inject dependencies.** Behaviours exist partly so tests can pass a fake
  module. Define a behaviour for the dependency, configure the real
  implementation in `config/prod.exs` and a Mox mock in `config/test.exs`,
  and call through the behaviour. Never hard-code a module in business logic
  you intend to test.
- **Avoid global singletons in tests.** A named GenServer started in
  `application.ex` is shared across all tests; state leaks between cases.
  Start the owner per-test under a `DynamicSupervisor`, or use
  `start_supervised!/1` in ExUnit, and use unique Registry keys.
- **Process-per-test isolation.** For stateful patterns, give each test its
  own instance (unique name or pid) instead of resetting global state.
  `async: true` only works when tests do not share mutable owners.
- **Test the contract, not the mechanism.** For Strategy/Command/Adapter,
  assert on inputs/outputs and on which callback was invoked (via Mox
  expectations), not on internal message shapes.
- **Test failure paths.** Patterns that promise recovery (Singleton restart,
  Command undo, State transition on error) need tests for the crash/retry
  case, not just the happy path. Use `:sys` inspection and `Process.exit/2`
  in tests deliberately.
- **Property-based tests for Composites/Visitors.** Recursive structures
  benefit from StreamData generators; invariant: "operation over a composite
  equals aggregation over its leaves."

---

## Where to go from here

The table above is the whole appendix. When you meet a pattern in the wild,
climb the ladder (§The Elixir implementation ladder) only as far as the
problem demands, check *Idioms that replace patterns* for the smaller answer,
and re-read *Concurrency, failure, and state* before putting state behind a
process.

Full runnable examples for each pattern live in the companion repo:

```sh
git clone https://github.com/manhvu/design_patterns
cd design_patterns/examples/elixir/<pattern> && elixir main.exs
```

Suggested study order: Strategy, Observer, Factory Method first; then
Decorator, Adapter, Facade, Command, State; the rest on demand.