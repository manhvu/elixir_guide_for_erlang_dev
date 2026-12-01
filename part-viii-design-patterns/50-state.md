# Chapter 50 — Design Pattern: State

## Intent

Let an object change its behavior when its internal status changes, by delegating each request to its current state object.

## Motivation

A music player behaves differently stopped, playing, and paused: pressing play from stopped starts the track, from paused it resumes, and pressing pause while stopped does nothing. A nest of status flags in the player turns every button into a branch maze. Giving each status its own object — stopped, playing, paused — lets the player delegate the press to whichever state is active, and transitions become explicit moves between states.

## Structure

```mermaid
flowchart LR
  Player[Player Context] --> St[State]
  St --> Stopped[Stopped]
  St --> Playing[Playing]
  St --> Paused[Paused]
  Stopped --> Playing
  Playing --> Paused
  Paused --> Playing
```

- Context (Player) — holds the current state and forwards button presses to it.
- State — the shared press-handling contract.
- Concrete states (Stopped, Playing, Paused) — implement presses for that status and trigger transitions.

## Implementation in Elixir

Elixir has no classes, so "state objects" become **modules implementing a
behaviour** (or plain functions). Three idiomatic shapes, pick by need:

1. **Pure functional state machine (recommended for domain logic).** The
   context is an immutable struct; each event is a function `handle(ctx,
   event) :: {new_ctx, effects}`. Pattern-match on the state tag in the function
   heads instead of `if`. Trivial to test: no processes, no mocks.
2. **Behaviour + modules.** Define a `State` behaviour with callbacks
   (`play/1`, `pause/1`, ...). Each concrete state is a module implementing it.
   The context holds the *current module atom* and delegates with
   `apply(mod, event, [ctx])`. This mirrors the OOP shape exactly and makes
   adding a state a new module.
3. **OTP `:gen_statem`.** When the machine must be a process (timeouts,
   hibernation, event queuing, crash recovery), use `:gen_statem` directly or
   `gen_statem`-based wrappers. States are atoms; transitions are callback
   results (`{:next_state, new, data, actions}`). Do not reinvent this for
   long-lived machines.

Guidelines:

- Keep transitions **pure**: return the next state and a list of effects; let
  the context apply effects after committing. This keeps state and side effects
  from drifting.
- Centralize the transition table in one place (a map or the behaviour's
  docs) when there are more than a handful of states; distributed transitions
  are hard to audit.
- Name states as atoms (`:stopped`, `:playing`) and store them in a struct
  field; pattern-match with `case`/function heads, never string compare.
- For persistence, store `{state_atom, version}` and rehydrate with
  `String.to_existing_atom/1` (never `String.to_atom/1` on untrusted input).

### Runnable Single-File Example

Save as `state.exs` and run with `elixir state.exs`:

```elixir
defmodule State do
  @callback play(ctx :: map()) :: {atom(), map(), String.t()}
  @callback pause(ctx :: map()) :: {atom(), map(), String.t()}
  @callback stop(ctx :: map()) :: {atom(), map(), String.t()}
end

defmodule Stopped do
  @behaviour State
  def play(ctx), do: {:playing, ctx, "[State] Stopped -> Playing"}
  def pause(ctx), do: {:stopped, ctx, "[State] Stopped: already stopped"}
  def stop(ctx), do: {:stopped, ctx, "[State] Stopped: already stopped"}
end

defmodule Playing do
  @behaviour State
  def play(ctx), do: {:playing, ctx, "[State] Playing: already playing"}
  def pause(ctx), do: {:paused, ctx, "[State] Playing -> Paused"}
  def stop(ctx), do: {:stopped, ctx, "[State] Playing -> Stopped"}
end

defmodule Paused do
  @behaviour State
  def play(ctx), do: {:playing, ctx, "[State] Paused -> Playing"}
  def pause(ctx), do: {:paused, ctx, "[State] Paused: already paused"}
  def stop(ctx), do: {:stopped, ctx, "[State] Paused -> Stopped"}
end

defmodule Player do
  defstruct state_mod: Stopped, ctx: %{}

  def new, do: %Player{}

  def play(p), do: dispatch(p, :play)
  def pause(p), do: dispatch(p, :pause)
  def stop(p), do: dispatch(p, :stop)

  defp dispatch(%Player{state_mod: mod, ctx: ctx}, event) do
    {next, new_ctx, msg} = apply(mod, event, [ctx])
    IO.puts(msg)
    %Player{state_mod: state_module(next), ctx: new_ctx}
  end

  defp state_module(:stopped), do: Stopped
  defp state_module(:playing), do: Playing
  defp state_module(:paused), do: Paused
end

# Demo: pressing play then pause prints each state change in order.
p = Player.new()
p = Player.play(p)
p = Player.pause(p)
p = Player.play(p)
_ = Player.stop(p)
```

## Consequences

- Benefit: each status's rules live alone; transitions are explicit and new states plug in cleanly.
- Cost: more small classes, and transitions scattered across states can be hard to survey — keep a transition list in the docs.

## When to Use / When Not to Use

Use when:
- Behavior depends on internal status with explicit allowed transitions (players, orders, connections).
- Status-flag branches are spreading through many methods.

Avoid when:
- Behavior is picked once by the caller rather than evolving internally — that is Strategy, not State.

## Examples

- `examples/elixir/state/`
- `examples/dart/state/`
- `examples/go/state/`
- `examples/rust/state/`

Expected outcome: pressing play then pause prints each state change in order.

## Exercise

Add a "stop" action returning to Stopped from either Playing or Paused. Then make pause-from-Stopped print "already stopped" instead of changing state.

## Self-check

- Who triggers transitions? <details><summary>Answer</summary>The concrete state objects (or the context on their instruction) — transitions ride on behavior, not on external if-chains.</details>
- State vs Strategy: what differs? <details><summary>Answer</summary>Strategy's variant is chosen by the caller; State's active variant changes itself as the object's status evolves.</details>
- Where is the transition map? <details><summary>Answer</summary>Distributed across state objects here; for many states, centralize it in a table on the context instead.</details>

## Depth

### Basic Recap

State lets an object alter its behavior by delegating to an object representing
its current state. Each state defines which events are valid and which
transitions follow, while the context holds shared data and the current state.
This replaces scattered conditionals about lifecycle status with localized
behavior. State differs from Strategy because transitions belong to the
object's lifecycle rather than a caller freely selecting an algorithm.

### Complex Scenario

A deployment controller moves through draft, awaiting-approval, executing,
completed, failed, and rolling-back states. Approval is meaningful only while
awaiting approval, retry is allowed only under a failure policy, and cancellation
has different effects before and after execution begins. Each state handles
controller events and returns explicit transitions plus actions. The controller
persists its state and version so other services observe one coherent lifecycle.

**Edge cases (BEAM)**

- **Concurrency:** Approval and cancellation arriving together must be serialized
  by a version check or per-deployment lock; both transitions cannot commit from
  the same starting version. In Elixir, a GenServer serializes calls to one
  process, but cross-node or ETS-backed state needs optimistic concurrency
  (`:ets.update_counter` / versioned rows) instead.
- **Ordering:** A delayed worker-started event after cancellation is stale and
  should be recorded or rejected according to policy, not blindly accepted. Use
  a unique ref or monotonic version in the message and drop mismatches in the
  handler.
- **Retries:** Duplicate approval or completion events need idempotent handling
  so notification and infrastructure actions are not repeated. Track processed
  event ids in the state or an outbox table.
- **Mailbox / stale messages:** after a transition, old messages still sitting in
  the process mailbox (or arriving late) may no longer make sense. Handlers
  should pattern-match on the *current* state and ignore or log the rest instead
  of crashing.
- **Crash recovery:** an in-memory state machine loses its state on crash.
  Persist the state term (and its version) before replying, and let the
  supervisor restart from the last committed state; keep the term small and
  versioned for hot code upgrades.
- **Hot code upgrade:** a running `gen_statem` keeps its state term across a
  code change. Add a `code_change/4` (or use `:gen_statem`'s callback) and
  migrate the state shape; otherwise a new field silently becomes `nil`.
- **Memory:** large state terms are copied when sent between processes. Keep
  heavy payloads in ETS or as binaries and store references in the state.

Side effects should be emitted as durable actions tied to a committed transition;
running them inside an in-memory state object can leave state and reality apart.

**Sketch** (illustrative pseudocode, not runnable):

```text
DeploymentController.handle(event):
    current = store.loadForUpdate(this.id)
    decision = current.state.handle(current, event)

    if decision.invalid:
        return rejectionWithCurrentState(current)
    store.commitIfVersionMatches(current.version, decision.nextState)
    actionOutbox.appendAll(decision.actionKeys, decision.actions)
    return acceptedTransition(decision)

AwaitingApproval.handle(context, Approve):
    requireApproverRole(Approve.actor)
    return Transition(EXECUTING, actions = [StartWorkerOnce(context.id)])
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** State objects coexist with public status flags and ad hoc
  assignments elsewhere, so behavior and stored status disagree. A state class
  that directly performs long network calls also turns lifecycle decisions into
  untestable side-effect bundles.
- **Review signal:** Watch for transition logic duplicated in controllers,
  states reaching into unrelated services, and events accepted without checking
  the current version. Logs showing impossible transitions or repeated action
  keys indicate that the abstraction exists but the transition boundary is not
  atomic or idempotent.

## Checkpoint

1. In the BEAM, which primitive is literally the State pattern, and how does Elixir code usually differ from the OOP version?
2. Why should transitions return effects instead of performing side effects inline?
3. A late `:worker_started` message arrives after cancellation. What should the handler do, and why?
4. You store state in a process and it crashes. What survives, and what must you add?
5. When does a GenServer with a state tag stop being enough and `:gen_statem` become the right tool?

<details><summary>Answers</summary>

1. `:gen_statem` (and `gen_statem`-based wrappers). Elixir usually skips state *objects* and uses module/function clauses or a state atom, because the runtime already owns the machine.
2. So state commit and side effects cannot drift: if the effect fails, the state is still consistent and can be retried or compensated.
3. Ignore or log it based on the current state/version — never apply a stale transition; use a ref/version to detect staleness.
4. Nothing in-memory survives; you must persist `{state, version}` (and idempotency keys) before replying and rehydrate on restart.
5. When you need state timeouts, event queuing, hibernation, or complex transition actions — `:gen_statem` provides them; a plain GenServer does not.
</details>


## Explore More

- `:gen_statem` behaviour — the BEAM's built-in State pattern, with state timeouts and event queuing.
- [Elixir `GenServer`](https://hexdocs.pm/elixir/GenServer.html) — when the machine is just "data + a few calls", a GenServer with a state tag is enough.
- [Ash state machines / transitions](https://hexdocs.pm/ash) — declarative transitions over resources if your states are persisted records.
- Exercise idea: persist `{state, version}` to ETS and restart the process mid-run; verify it resumes from the last committed state.
- Exercise idea: add a `:failed` state reachable only from `:executing`, and prove an invalid transition raises instead of mutating state.


**Next:** [Chapter 51 — Design Pattern: Strategy](51-strategy.md) — swappable single steps.

*[Back to table of contents](../README.md)*
