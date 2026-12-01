# Chapter 37 — Design Pattern: Bridge

## Intent

Split a control hierarchy from the device hierarchy it drives, so remotes and devices can each grow without forcing a new class for every combination.

## Motivation

A shop sells two device brands — a Sony TV and an LG speaker — and two remotes — a basic remote and a mute remote. Encoding every pair as its own class (basic-remote-for-Sony, mute-remote-for-LG, and so on) means each new brand multiplies the remote code. The bridge keeps one remote side that delegates to a device contract, so adding a brand means writing one device, and adding a remote feature means writing one remote.

## Structure

```mermaid
flowchart LR
  Basic[Basic Remote] --> Device
  Mute[Mute Remote] --> Device
  Device --> Sony[Sony TV]
  Device --> LG[LG Speaker]
```

- Abstraction (Basic Remote) — owns the power flow; delegates brand-specific steps to the device.
- Refined abstraction (Mute Remote) — extends the remote with a mute step, still delegating.
- Implementor (Device) — the shared brand contract (`turn_on`, `mute`).
- Concrete implementors — Sony TV and LG Speaker with brand-specific behavior.

## Implementation in Elixir

Keep the two dimensions as separate behaviours/modules and pass the
implementor through. No combinatorial types are needed.

1. **Define the implementor behaviour.** `Device` declares `turn_on/0`,
   `mute/0`, and any other primitive the remotes need.
2. **Implement concrete devices as modules.** Each brand is one module
   implementing the behaviour; add a brand by adding one module.
3. **Define the abstraction module.** It accepts a device module (or PID) and
   delegates brand-specific steps instead of hard-coding them.
4. **Add refined abstractions as new modules.** `MuteRemote` composes the base
   delegation and adds its own step; do not subclass.
5. **Use portable request/result structs.** Keep vendor types below the boundary
   so either side can change without leaking.
6. **Never switch implementors mid-operation.** A flow object holds one device
   for its whole lifetime; spawn separate bridge instances for concurrency.
7. **Supervise stateful devices.** When a device is a process, store and
   monitor its PID; module-based devices need no process.
8. **Test the matrix.** Combine each remote with each device through the
   contract rather than writing a bespoke test per pair.

## Consequences

- Benefit: remotes and brands vary independently — one new unit per addition instead of a combination explosion.
- Cost / trade-off: an extra delegation layer; simple one-remote-one-device setups gain indirection they do not need.

## When to Use / When Not to Use

Use when:

- Two dimensions (controls × devices, views × renderers) would otherwise multiply into combined classes.
- Either side is expected to grow on its own release cycle.

Avoid when:

- Only one remote and one device exist with no growth foreseen — direct calls are simpler.
- The two sides never change independently; the split buys nothing.

## Examples

Links to runnable code (same scenario, four languages):

- `examples/elixir/bridge/`
- `examples/dart/bridge/`
- `examples/go/bridge/`
- `examples/rust/bridge/`

Expected outcome: a basic remote powers on the Sony TV and a mute remote silences the LG speaker.

## Exercise

Add a Philips TV device (no remote edits) and a sleep-timer remote that wraps any device. Both new units must work with the existing opposite side untouched.

## Self-check

- What does the remote hold? <details><summary>Answer</summary>A reference to the device contract, not a concrete brand — it delegates brand steps.</details>
- Bridge vs Adapter: what differs? <details><summary>Answer</summary>Bridge is designed up front to separate two growing dimensions; Adapter retrofits one fixed mismatch.</details>
- When does Bridge pay off? <details><summary>Answer</summary>When either dimension grows — each addition costs one unit, not a full cross-product.</details>

## Depth

### Basic Recap

Bridge separates an abstraction's user-facing behavior from the implementation
mechanism it delegates to. The two sides can vary independently, avoiding a
subclass for every combination of feature and platform. An abstraction defines
the workflow, while an implementor supplies the primitive operations. Unlike an
adapter, a bridge is usually designed up front around two dimensions that are
expected to evolve.

### Complex Scenario

A signing platform supports single-document and batch-signing workflows, and it
can use either a local hardware security module or a cloud signing provider. A
`SigningFlow` abstraction handles documents, user consent, and completion rules;
a `Signer` implementor performs provider-specific signing primitives. Adding a
new workflow should not require provider subclasses, and adding a provider
should not duplicate consent policy. The bridge boundary uses portable signing
requests and results rather than vendor response objects.

**Edge cases**

- **Retries:** Repeating a batch after a timeout must carry stable request keys;
  the flow can resume completed items without assuming every provider call was
  rolled back.
- **Partial failure:** Some documents may be signed before another fails, so the
  abstraction needs item-level status and a policy for acceptable partial
  completion.
- **Concurrency:** A flow object should not switch its signer mid-operation;
  concurrent jobs may use separate bridge instances with isolated credentials.
- **BEAM polymorphism:** Passing a module atom keeps the bridge stateless and
  hot-reload friendly; passing a PID makes it stateful and requires monitoring.
- **Message ordering:** When the implementor is a process, preserve request
  correlation keys so replies can be matched across concurrent calls.
- **Code upgrades:** Module-based implementors swap cleanly on hot upgrade; PID-
  based implementors need a restart strategy and state migration.

Keep orchestration above the bridge and primitive capabilities below it. Moving
vendor-specific batch workflow into both sides erodes the independence.

**Sketch** (illustrative pseudocode, not runnable):

```text
BatchSigningFlow.execute(documents, consent):
    verifyConsent(consent)
    results = ResultSet()
    for document in documents:
        request = portableRequest(document, consent.batchKey)
        prior = results.completed(request.key)
        if prior exists:
            continue
        outcome = signer.signOrResume(request)
        results.record(document.id, outcome)
    return summarize(results)

SingleSigningFlow.execute(document, consent):
    verifyConsent(consent)
    return signer.signOrResume(portableRequest(document, consent.key))
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** Every abstraction method is a one-line pass-through to an
  identical implementor method, and the two hierarchies always change together.
  The bridge then doubles types without separating genuine axes of variation.
- **Review signal:** Watch for parallel class names added in lockstep, vendor
  types crossing the implementor interface, and conditionals in the abstraction
  that select provider behavior. Tests should combine each flow with each signer
  through contracts rather than requiring a bespoke test class for every pair.

## Elixir Example

Run with: `elixir 37-bridge.exs` (single file, no deps)

```elixir
# Abstraction = Remote. RefinedAbstraction = MuteRemote.
# Implementor = Device contract. ConcreteImplementors = SonyTV, LGSpeaker.
defmodule Device do
  @callback turn_on() :: String.t()
  @callback mute() :: String.t()
end

defmodule SonyTV do
  @behaviour Device
  @impl true
  def turn_on, do: "Sony TV is on"
  @impl true
  def mute, do: "Sony TV muted"
end

defmodule LGSpeaker do
  @behaviour Device
  @impl true
  def turn_on, do: "LG speaker is on"
  @impl true
  def mute, do: "LG speaker muted"
end

defmodule BasicRemote do
  # Abstraction: delegates the power step to the Device implementor.
  def power(device) when is_atom(device) do
    "[Bridge] #{device.turn_on()} (basic remote)"
  end
end

defmodule MuteRemote do
  # RefinedAbstraction: extends the remote, still delegating to Device.
  def mute(device) when is_atom(device) do
    "[Bridge] #{device.mute()} (mute remote)"
  end
end

# Client pairs any remote with any brand through the bridge.
IO.puts(BasicRemote.power(SonyTV))
IO.puts(MuteRemote.mute(LGSpeaker))
```

## Checkpoint

1. What does the remote hold, and why not a concrete brand?
2. How does Bridge differ from Adapter in intent?
3. When is the indirection not worth it?
4. Module atom or PID for the implementor — which when, and why?
5. What must a bridge preserve across retries?

<details><summary>Answers</summary>

1. A reference to the device contract; concrete brands are supplied at call
   time so both sides vary independently.
2. Bridge is designed up front to separate two growing dimensions; Adapter
   retrofits one fixed interface mismatch.
3. When only one remote and one device exist with no independent growth.
4. Module atom when stateless and hot-reload friendly; PID when the device
   holds state and needs monitoring.
5. Stable request keys and item-level status so completed work is not
   repeated.

</details>

## Explore More

- [Behaviours](https://hexdocs.pm/elixir/behaviours.html) — implementor contracts
- [Protocols](https://hexdocs.pm/elixir/Protocol.html) — an alternative polymorphism
  mechanism
- Exercise idea: add a `PhilipsTV` device and a `SleepTimerRemote` without
  editing existing modules
- Exercise idea: convert `SonyTV` to a GenServer and update the bridge to monitor
  and restart it

**Next:** [Chapter 38 — Design Pattern: Composite](38-composite.md) — treating
single items and collections uniformly.

*[Back to table of contents](../README.md)*
