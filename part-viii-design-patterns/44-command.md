# Chapter 44 — Design Pattern: Command

## Intent

Wrap each request as an object holding everything needed to run it, so calls can be queued, logged, and undone.

## Motivation

A TV remote has on, off, and undo buttons. Wiring the remote directly to lamp circuits means every new device rewrites the remote. Turning each press into a command object — one for "light on", one for "light off" — lets the remote store, replay, and reverse presses without knowing what a light is.

## Structure

```mermaid
flowchart LR
  Remote[Remote Invoker] --> Cmd[Command]
  Cmd --> OnCmd[LightOn Command]
  Cmd --> OffCmd[LightOff Command]
  OnCmd --> Light[Light Receiver]
  OffCmd --> Light
```

- Invoker (Remote) — holds commands and triggers them; keeps history for undo.
- Command (LightOn, LightOff) — packages one request plus its undo step.
- Receiver (Light) — the device that actually does the work when a command runs.

## Implementation in Elixir


A command is a value: a struct describing intent plus the functions (or MFA) that
execute and reverse it. The invoker is a process or a pure data structure
holding a history list.

- **Command as struct.** Define `%Command{type: :light_on, payload: ..., undo: ...}`.
  Keep execution logic in a single `execute/2` and `undo/2` (or a behaviour) so
  the invoker stays generic. Avoid putting receiver logic inside the struct.
- **Invoker as data.** A remote is `%Remote{history: []}`; `press/2` appends the
  command and returns the new remote. Undo pops the last command and calls its
  inverse. Because state is immutable, history is just a list — append is O(1).
- **Invoker as process.** For shared remotes (a job queue), use a GenServer that
  holds the queue and history; clients `call` to enqueue and `call` to undo.
  Serialization gives you ordering and a single audit log for free.
- **Undo discipline.** Capture prior state *at execute time*, not at construction
  time, so undo reverses what actually happened. For external systems, prefer a
  compensating command (a new command with its own id and audit record) over
  replaying mutable local state.
- **Idempotency.** Assign each command a stable id; handlers check an execution
  record before acting so redelivery does not run twice.
- **Serialization.** Commands crossing process or node boundaries must contain
  only serializable data — never PIDs, ports, or open connections. Store
  receiver references as names/ids and resolve them at execute time.
- **Ordering/versions.** For queued commands, carry a target version; a stale
  command (target version < current) is marked superseded instead of applied.

### Runnable single-file example

Save as `command.exs` and run with `elixir command.exs`:

```elixir
# Command: light on/off with undo. Invoker keeps history; receiver is Light.
defmodule Light do
  def on, do: IO.puts("Light is ON")
  def off, do: IO.puts("Light is OFF")
end

defmodule Command do
  def new(run, undo), do: %{run: run, undo: undo}
  def execute(%{run: run}), do: run.()
  def undo(%{undo: undo}), do: undo.()
end

defmodule Remote do
  defstruct history: []

  def new, do: %Remote{}

  def press(remote, cmd) do
    Command.execute(cmd)
    %{remote | history: [cmd | remote.history]}
  end

  def undo(%{history: [cmd | rest]} = remote) do
    Command.undo(cmd)
    %{remote | history: rest}
  end

  def undo(remote), do: remote
end

remote = Remote.new()
on_cmd = Command.new(&Light.on/0, &Light.off/0)
remote = Remote.press(remote, on_cmd)
Remote.undo(remote)
```

## Consequences

- Benefit: requests become storable values — queueable, loggable, replayable, and undoable.
- Cost: one small class per action; simple calls gain indirection that can feel heavy.

## When to Use / When Not to Use

Use when:
- Actions need undo, redo, queuing, scheduling, or logging.
- The sender of a request should not depend on the receiver's type.

Avoid when:
- Every call is fire-and-forget with no history need — a plain function call is simpler.

## Examples

- `examples/elixir/command/`
- `examples/dart/command/`
- `examples/go/command/`
- `examples/rust/command/`

Expected outcome: pressing on prints the light is ON, then undo prints it is OFF again.

## Exercise

Add a dim command that sets brightness to 50 and undoes back to the previous level. Store enough prior state in the command to make undo exact.

## Self-check

- Where does undo knowledge live? <details><summary>Answer</summary>In each command object, which captures the prior state or the inverse action — not in the remote or the light.</details>
- What does the invoker know about the receiver? <details><summary>Answer</summary>Nothing — it only knows the command interface, so new devices plug in without touching the remote.</details>
- Command vs Strategy: what differs? <details><summary>Answer</summary>Strategy swaps one step of an algorithm; Command packages a full request with context so it can be stored and reversed later.</details>

## Depth

### Basic Recap

Command turns a request into an object containing the action and the data needed
to perform it. Invokers can queue, schedule, log, or route commands without
knowing receiver details. Receivers implement the actual work, while command
handlers connect the two. Undo is possible only when the domain offers a real
inverse or compensation; storing an object does not automatically make its
effects reversible.

### Complex Scenario

A deployment platform represents scale, restart, and configuration-change
requests as commands placed on a durable work queue. The API validates and
serializes intent, the scheduler chooses a worker, and a handler invokes the
infrastructure receiver. Operators can inspect pending requests and cancel work
that has not started. Each command carries a stable identifier, target version,
and authorization context captured at submission time.

**Edge cases**

- **Retries:** Queue redelivery after worker failure must not scale a service
  twice, so handlers use idempotency records or reconcile actual target state.
  In the BEAM, a worker crash (let-it-crash) is expected; the queue must
  redeliver and the handler must be idempotent.
- **Ordering:** A restart submitted before a configuration change may be invalid
  after it; target versions and per-target sequencing prevent stale commands from
  overtaking newer intent.
- **Memory pressure:** A durable backlog should store compact payloads and claim
  work in batches rather than loading every pending command into worker memory.
  Use streaming/batch fetch (`Repo.stream/2` or chunked reads) and keep payloads
  small.
- **Concurrency:** Multiple workers may claim the same command; use an atomic
  claim (DB row lock / unique execution record) before acting.
- **Serialization safety:** Commands must not embed live resources; resolve
  receivers by name at execute time.
- **Audit/retention:** Persist authorization data and payloads with an explicit
  retention policy; never log secrets in command payloads.

A user-facing undo operation should issue a new compensating command with its
own policy and audit record, not blindly replay mutable receiver state. Queue
persistence also needs an explicit retention policy for authorization data and
payloads that may contain sensitive configuration.

**Sketch** (illustrative pseudocode, not runnable):

```text
worker.claimBatch(limit):
    for command in batch:
        if command.targetVersion < currentVersion(command.target):
            markSuperseded(command)
            continue
        execution = executions.beginOrLoad(command.id)
        if not execution.completed:
            result = registry.handler(command.type).handle(command)
            executions.completeOnce(command.id, result)
        acknowledgeAfterDurablyRecording(command)
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** One command class contains a giant type switch and all
  receiver logic, recreating procedural dispatch behind a fashionable name.
  Serializing live services, credentials, or open connections into queued
  commands is another failure that makes replay unsafe.
- **Review signal:** Look for commands without stable identifiers, handlers with
  non-idempotent external calls, and `undo` methods that assume external systems
  have not changed. Queue metrics should distinguish duplicate delivery from new
  submissions; a lack of execution records makes retries impossible to audit.

## Elixir Example

Run with: `cd examples/elixir/command && elixir main.exs`

```elixir
# Invoker = Remote. Command = on/off closures with undo. Receiver = Light.
defmodule Light do
  def on, do: "Light is ON"
  def off, do: "light is OFF"
end

defmodule Remote do
  # Invoker: runs a command, then runs its paired undo.
  def press(run, undo) do
    IO.puts("[Command] " <> run.())
    IO.puts("[Command] Undo: " <> undo.())
  end
end

Remote.press(&Light.on/0, &Light.off/0)
```

## Checkpoint

1. In the runnable example, what gets printed and in what order?
2. Why should undo capture prior state at execute time rather than construction
   time?
3. A command is queued and redelivered after a worker crash. What two
   mechanisms prevent double execution?
4. Why must a queued command never contain a PID or open connection?
5. When is a compensating command preferable to calling `undo/1` directly?

<details><summary>Answers</summary>

1. "Light is ON" then "Light is OFF" (undo).
2. Construction-time state may be stale by execute time; capturing at execute
   time reverses what actually happened.
3. A stable command id plus an execution/idempotency record consulted before
   acting.
4. Commands must be serializable and survive process/node boundaries; live
   resources do not. Resolve receivers by name at execute time.
5. For user-facing undo of external effects — it gets its own id, policy, and
   audit record instead of replaying local state.

</details>

## Explore More

- Oban for durable command queues with retries and uniqueness.
- GenServer as a shared invoker with history.
- Ecto transactions for atomic command execution + idempotency records.
- Compare with Memento (Ch 48): Memento snapshots state; Command records intent.
- Exercise: implement the dim command with prior-brightness capture.
- Exercise: add a stable id and an execution record table; verify redelivery is
  a no-op.

**Next:** [Chapter 45 — Design Pattern: Interpreter](45-interpreter.md) — define a tiny language as composable expressions.

*[Back to table of contents](../README.md)*
