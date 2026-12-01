# Chapter 36 — Design Pattern: Adapter

## Intent

Let a client written against one interface reuse a class built for a different interface by placing a translator between them, so neither side needs rewriting.

## Motivation

A report sender knows a single step: `print(doc)`. The office printer, however, is an older model that only understands `old_print(text)` with its own setup quirks. Rewriting the sender for one machine is wasteful, and replacing a working printer is expensive. An adapter offers the `print(doc)` shape the sender expects and forwards each call to the legacy machine in the form it understands, so the new code and the old device cooperate.

## Structure

```mermaid
flowchart LR
  Client --> Target
  Target --> Adapter[Adapter]
  Adapter --> Adaptee[Adaptee]
```

- Client — the report sender; only knows the `print(doc)` shape.
- Target — the `print(doc)` contract the client depends on.
- Adapter — implements the target contract and translates each call for the old device.
- Adaptee — the legacy printer with the mismatched `old_print(text)` step.

## Implementation in Elixir

Bridge the seam with a behaviour on one side and a plain module on the other.
The adapter is the only place that knows both vocabularies.

1. **Declare the target behaviour.** Use `@callback` for each operation the
   client needs; this is the contract both adapter and client depend on.
2. **Implement the adaptee as a plain module.** Keep its legacy function names
   and quirks untouched; it represents vendor or legacy code.
3. **Implement the adapter with `@behaviour`.** Add `@impl true` to each
   callback and translate arguments before calling the adaptee.
4. **Map results to domain terms.** Convert legacy status codes, tuples, and
   errors into your own `{:ok, value}` / `{:error, reason}` shapes.
5. **Keep adaptee types at the boundary.** Never let legacy structs leak into
   client code; define domain structs for returned data.
6. **Handle failures at the boundary.** Catch timeouts and exceptions and return
   structured errors instead of raising into the client.
7. **Let the client depend on the behaviour.** Pass a module atom (or a PID for
   a process-backed adaptee) and call `module.callback(args)`.
8. **Test with a fake adaptee.** Cover partial results, ambiguous replies, and
   timeouts without touching the real legacy system.

## Consequences

- Benefit: existing, tested code gets reused through a new interface without editing either side.
- Cost / trade-off: one more layer to follow when debugging; translating awkward mismatches can add noticeable overhead or complexity.

## When to Use / When Not to Use

Use when:

- A working class has the behavior you need but speaks a different interface than your client expects.
- You want to isolate third-party or legacy quirks behind your own interface.

Avoid when:

- Both sides are new and yours to design — agree on one interface instead of planning an adapter.
- The mismatch is behavioral, not just spelling — a translator cannot fix different meanings.

## Examples

Links to runnable code (same scenario, four languages):

- `examples/elixir/adapter/`
- `examples/dart/adapter/`
- `examples/go/adapter/`
- `examples/rust/adapter/`

Expected outcome: printing one document through the adapter shows the client call plus the legacy printer receiving it.

## Exercise

Add a second legacy device whose step is `fax(number, text)`. Wrap it in a new adapter behind the same `print(doc)` contract (send to a fixed number) without touching the client. Both adapters must print their two lines.

## Self-check

- Who owns the translation? <details><summary>Answer</summary>The adapter — the client keeps its interface and the adaptee keeps its implementation.</details>
- Adapter vs rewriting the old class: what changed? <details><summary>Answer</summary>The old class stays untouched; compatibility logic lives in a separate, replaceable unit.</details>
- When is an adapter the wrong fix? <details><summary>Answer</summary>When the two sides mean different things by the call — translation only bridges shape, not semantics.</details>

## Depth

### Basic Recap

Adapter exposes the interface a client expects while translating calls and data
to an incompatible collaborator. It allows existing code and a legacy or vendor
component to cooperate without changing either one's core model. Translation
can include parameter shapes, error categories, and protocol details, but the
client-facing contract must remain meaningful. An adapter is a boundary, not a
new home for unrelated business workflow.

### Complex Scenario

A warehouse fulfillment service reserves stock through a small `InventoryPort`,
but an acquired warehouse only offers a legacy SOAP client with compound keys
and numeric status codes. An `InventoryAdapter` converts the reservation command,
adds correlation metadata, invokes the client, and maps its reply into a domain
result. The fulfillment service continues to speak in stock units and reservation
identifiers. Vendor-specific throttling and XML remain confined to the boundary.

**Edge cases**

- **Retries:** A timeout may occur after the legacy system reserved stock; retry
  logic must send the same correlation key and query ambiguous outcomes before
  issuing another reservation.
- **Partial failure:** A reply containing accepted and rejected lines must not be
  flattened into one success boolean; the port needs an explicit partial result.
- **Ordering:** Status codes and line numbers may arrive out of request order, so
  results should be matched by stable line identifiers rather than list position.
- **BEAM processes:** If the adaptee is a GenServer, the adapter must handle
  `:noproc`, timeouts, and monitors instead of crashing the caller.
- **Error translation:** Legacy atoms and numeric codes should become a closed set
  of domain error terms so callers can pattern-match reliably.
- **Backpressure:** An adapter must not buffer unbounded requests while waiting
  on a slow legacy system; use timeouts and bounded concurrency.

The adapter may translate failure semantics, but it should not silently invent
strong guarantees the legacy API cannot provide.

**Sketch** (illustrative pseudocode, not runnable):

```text
InventoryAdapter.reserve(command):
    legacyRequest = toLegacyLines(command)
    legacyRequest.correlation = command.reservationKey

    reply = legacyClient.reserveOrQuery(legacyRequest)
    if reply.outcome == UNKNOWN:
        return ReservationPending(command.reservationKey)

    return ReservationResult(
        accepted = mapByLineId(reply.accepted),
        rejected = mapByLineId(reply.rejected),
        reservationKey = command.reservationKey
    )
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** The adapter grows allocation rules, pricing decisions, and
  orchestration for several systems until fulfillment behavior can only be
  understood by reading vendor translation code. Another misuse is adapting an
  interface mechanically while leaking its exceptions and sentinel values.
- **Review signal:** Look for domain services importing legacy types, adapter
  methods with many unrelated responsibilities, or callers catching SOAP faults
  directly. Tests should include ambiguous replies and partial results; a suite
  that only verifies one-to-one field mapping misses the risky part of the seam.

## Elixir Example

Run with: `elixir 36-adapter.exs` (single file, no deps)

```elixir
# Client expects print(doc). Target = Printer behaviour.
# Adapter wraps Adaptee (LegacyPrinter with old_print/1).
defmodule Printer do
  # Target: the contract the client depends on.
  @callback print(doc :: String.t()) :: :ok
end

defmodule LegacyPrinter do
  # Adaptee: old interface the client cannot use directly.
  def old_print(text) do
    "[Adapter] Legacy printer printed: #{text}"
  end
end

defmodule PrinterAdapter do
  # Adapter: implements Target by translating to the Adaptee.
  @behaviour Printer
  @impl true
  def print(doc) do
    IO.puts("[Adapter] Client prints: #{doc}")
    IO.puts(LegacyPrinter.old_print(doc))
    :ok
  end
end

defmodule Client do
  # Client: depends only on the Target contract.
  def print_document(printer, doc) when is_atom(printer) do
    printer.print(doc)
  end
end

Client.print_document(PrinterAdapter, "Hello, docs!")
```

## Checkpoint

1. Which module owns the translation, and why?
2. What does `@behaviour` give you at compile time?
3. How should legacy errors cross the adapter boundary?
4. Why must the client depend on the behaviour rather than the adapter?
5. What must an adapter handle when the adaptee is a process?

<details><summary>Answers</summary>

1. The adapter; it is the only unit that knows both vocabularies, leaving
   client and adaptee unchanged.
2. Compile-time checks that all callbacks are implemented, plus
   `@impl` annotations for clarity.
3. As structured `{:error, reason}` domain terms, not raw exceptions or
   vendor codes.
4. So the adaptee can be swapped or faked without changing client code.
5. `:noproc`, timeouts, and monitors, returning structured errors instead of
   crashing callers.

</details>

## Explore More

- [Behaviours](https://hexdocs.pm/elixir/behaviours.html) — defining callback
  contracts
- [GenServer.call/3](https://hexdocs.pm/elixir/GenServer.html#call/3) — timeouts
  and process-backed adaptees
- Exercise idea: implement the `fax/2` adaptee and adapter from the Exercise
  section and print both adapters' two lines
- Exercise idea: replace `LegacyPrinter` with a GenServer adaptee and handle a
  timeout in the adapter

**Next:** [Chapter 37 — Design Pattern: Bridge](37-bridge.md) — separating two
growing dimensions so each can vary independently.

*[Back to table of contents](../README.md)*
