# Chapter 40 — Design Pattern: Facade

## Intent

Offer one simple entry step that sequences a handful of subsystem steps, so
callers start a complex job without learning each device.

## Motivation

Movie night needs three gadgets driven in order: dim the lights, lower the
screen, then play picture with sound. Every viewer who drives the projector,
screen, and speakers directly must remember the order and each device's
quirks, and guests simply give up. A home-theater facade exposes one
`start_movie` step that runs the dim-lower-play sequence, so the living room
behaves like one machine.

## Structure

```mermaid
flowchart LR
  Viewer --> Theater[Home Theater Facade]
  Theater --> Lights
  Theater --> Screen
  Theater --> Sound
```

- Facade (Home Theater) — owns the `start_movie` sequence and hides device
  order.
- Subsystems (Lights, Screen, Sound/Projector) — each performs its own
  single step.
- Client (Viewer) — calls one step instead of coordinating three devices.

## Implementation in Elixir

A facade on the BEAM is usually a **context module** (a Phoenix context, an
Ash domain, or a plain module) whose functions orchestrate several
subsystems. Three idiomatic shapes:

1. **Plain sequencing module** (shown below). Functions call subsystem
   modules in order and return a status. Best when the work is fast,
   synchronous, and local.

2. **`with`-based facade** when subsystems return `{:ok, _}` /
   `{:error, _}`. The facade becomes a readable happy path with explicit
   failure handling:

   ```elixir
   def close_account(id, key) do
     with {:ok, session} <- Sessions.revoke(id, key),
          {:ok, subs} <- Subscriptions.cancel(id, key),
          {:ok, holds} <- Ledger.release(id, key) do
       Audit.record(id, :closed)
       {:ok, %{session: session, subs: subs, holds: holds}}
     end
   end
   ```

   Use this when callers need structured partial results rather than a single
   boolean.

3. **Supervised workflow / durable job** when the sequence must survive
   crashes or take minutes. The facade starts (or enqueues) an Oban job or a
   `gen_statem` that persists progress per step; the facade itself returns a
   job id or a status struct. This is the BEAM answer to "distributed
   transaction" — there is no 2PC, only recorded progress and compensation.

Rules of thumb:

- Keep subsystems independently testable; the facade should contain no
  device logic, only ordering and translation.
- Return structured status (`%{completed: [...], blocked: reason}`) instead
  of `:ok`/`:error` when partial completion is possible.
- Make operations idempotent via a request/closure key so retries resume or
  recognize already-done work.
- Guard concurrent callers with a version check or a per-resource lock
  (ETS, Registry, or a DB row lock) — two facades racing on one account must
  not both proceed.
- Set explicit timeouts on every subsystem call; the default 5 s
  `GenServer.call` timeout is a footgun in a multi-step facade.

## Consequences

- Benefit: the common path becomes one memorable call; subsystem ordering
  lives in exactly one place.
- Cost / trade-off: the facade can hide power features — unusual sequences
  still need direct subsystem access.

## When to Use / When Not to Use

Use when:

- One routine sequence covers most callers and subsystem order is easy to
  get wrong.
- You want a stable entry point while subsystems keep evolving underneath.

Avoid when:

- Callers mostly need custom orders or fine-grained control — the facade
  becomes a pass-through they bypass.
- The "simplification" keeps growing until it mirrors every subsystem knob.

## Examples

Links to runnable code (same scenario, four languages):

- `examples/elixir/facade/`
- `examples/dart/facade/`
- `examples/go/facade/`
- `examples/rust/facade/`

Expected outcome: one `start_movie` call prints the dim, lower, and play
steps in order.

## Exercise

Add a `shut_down` step that reverses the sequence (stop playback, raise
screen, brighten lights). Callers must still use one call, and the start
order must stay unchanged.

## Self-check

- What does the facade own? <details><summary>Answer</summary>The ordering
  and coordination of subsystem steps — not the device behavior itself.</details>
- Facade vs Adapter: what differs? <details><summary>Answer</summary>Facade
  simplifies many steps into one; Adapter translates one interface into
  another.</details>
- When should callers bypass it? <details><summary>Answer</summary>For
  unusual sequences or fine control the single routine does not cover.</details>

## Depth

### Basic Recap

Facade offers a focused entry point to a set of subsystem operations. It
captures a common coordination sequence so clients do not need to know every
collaborator or low-level detail. The subsystems remain available for
specialized use, and the facade does not have to hide them completely. Its
purpose is a simpler boundary for a recurring task, not universal ownership
of all application behavior.

### Complex Scenario

A customer account service provides an `AccountClosure` facade for a support
workflow. Closing an account involves identity sessions, active
subscriptions, ledger holds, data-export eligibility, and an audit record.
Support code calls one operation and receives a structured closure status
instead of coordinating five APIs. The facade establishes the required
sequence and translates subsystem results into a consistent decision about
what still needs attention.

### Edge cases (BEAM)

- **Partial failure.** Subscriptions may be cancelled before the ledger
  rejects closure. Record completed steps and required compensation in the
  returned status; do not pretend the whole operation rolled back. If
  compensation itself can fail, persist the plan and retry it.
- **Crash mid-sequence.** A facade function that crashes leaves subsystems
  partially applied and the caller sees an exit. For anything with side
  effects, move the work into a supervised process or durable job that
  records progress, and let the facade merely start/resume it.
- **Retries and idempotency.** A repeated request must use the same closure
  key so session revocation and cancellation are resumed or safely
  recognized as already done. Subsystem calls need idempotency keys too, not
  just the facade.
- **Concurrency.** Two support agents closing one account need a version
  check or per-account lock to prevent contradictory decisions based on stale
  balances. On the BEAM, prefer an `:ets`/Registry lock or a DB row lock
  over a GenServer bottleneck unless throughput is low.
- **Timeouts.** A multi-step facade that calls slow subsystems can exceed
  the default 5 s `GenServer.call` timeout and crash the caller. Pass
  explicit timeouts and, for long work, return a job id immediately.
- **Growing facade.** Every subsystem knob migrating into the facade turns it
  into a god service. Keep the facade to the common path and expose
  subsystems directly for the rest.

A distributed facade coordinates progress; it is not automatically a
transaction. A durable workflow may be needed when closure must survive
process restarts.

**Sketch** (illustrative pseudocode, not runnable):

```text
AccountClosure.close(accountId, requestKey):
    progress = closureJournal.beginOrResume(accountId, requestKey)
    assertAccountVersionUnchanged(progress)

    progress.runStep(revokeSessions)
    progress.runStep(cancelSubscriptions)
    ledgerDecision = progress.runStep(releaseEligibleHolds)

    if ledgerDecision.blocked:
        return ClosureBlocked(progress.completedSteps, ledgerDecision)

    progress.runStep(writeAuditRecord)
    return ClosureCompleted(progress.id)
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** Every subsystem call and every business rule migrates
  into one facade until it becomes a god service with hundreds of
  dependencies. Callers then bypass it unpredictably because its broad
  contract no longer matches any focused task.
- **Review signal:** Watch for unrelated methods sharing one facade,
  constructor lists that continually grow, and tests requiring the entire
  subsystem graph for a simple branch. Closure dashboards that report only
  success or failure, with no durable step progress, reveal that the friendly
  API is concealing partial completion rather than managing it.

## Elixir Example

Run with: `elixir main.exs` (single file, no dependencies)

```elixir
# Subsystems = Lights, Screen, Sound. Facade = HomeTheater.start_movie/0.
# Client (Viewer) calls the one Facade step instead of three devices.
defmodule Lights do
  # Subsystem: knows only how to dim itself.
  def dim, do: "[Facade] Lights dimmed"
  def brighten, do: "[Facade] Lights brightened"
end

defmodule Screen do
  # Subsystem: knows only how to lower/raise itself.
  def lower, do: "[Facade] Screen lowered"
  def raise_screen, do: "[Facade] Screen raised"
end

defmodule Sound do
  # Subsystem: knows only how to play/stop picture with sound.
  def play, do: "[Facade] Playing movie with picture and sound"
  def stop, do: "[Facade] Playback stopped"
end

defmodule HomeTheater do
  # Facade: owns the dim -> lower -> play order for the common path.
  def start_movie do
    IO.puts(Lights.dim())
    IO.puts(Screen.lower())
    IO.puts(Sound.play())
    :ok
  end

  # Exercise: reverse sequence in one call.
  def shut_down do
    IO.puts(Sound.stop())
    IO.puts(Screen.raise_screen())
    IO.puts(Lights.brighten())
    :ok
  end
end

# Client: one call runs the whole movie-night routine.
HomeTheater.start_movie()
IO.puts("---")
HomeTheater.shut_down()
```

## Checkpoint

1. What does the facade own, and what must stay in the subsystems?
2. How is a facade different from an adapter?
3. Why is a facade not a transaction, and what do you do about it?
4. How do retries stay safe across a multi-step facade?
5. When should a facade delegate to a durable job instead of running inline?

<details><summary>Answers</summary>

1. Ordering and coordination of subsystem steps; device behavior stays in the
   subsystems.
2. Facade simplifies many steps into one common path; adapter translates one
   interface into another.
3. Partial failures leave work half-done; persist progress per step and
   compensate, or use a supervised/durable workflow.
4. Use an idempotency key so each subsystem can resume or recognize
   already-done work; make subsystem calls idempotent too.
5. When the sequence has side effects that must survive crashes or takes
   long enough to exceed call timeouts.
</details>


## Explore More

- [Contexts](https://hexdocs.pm/phoenix/contexts.html) — Phoenix's facade
  convention for grouping related subsystems
- [Oban](https://hexdocs.pm/oban/Oban.html) — durable jobs for facades that
  must survive crashes
- [`with` special form](https://hexdocs.pm/elixir/Kernel.SpecialForms.html#with/1)
  — readable sequencing of `{:ok, _}` / `{:error, _}` subsystem calls
- Exercise idea: make `start_movie` return `%{completed: [...], failed: ...}`
  by having one subsystem return `{:error, :offline}` and handle it
- Exercise idea: add a request key and an `:ets` lock so two concurrent
  `start_movie` calls for the same room are serialized


**Next:** [Chapter 41 — Design Pattern: Flyweight](41-flyweight.md)

*[Back to table of contents](../README.md)*
