# Chapter 49 — Design Pattern: Observer

## Intent

Let one subject broadcast updates to any number of subscribers without knowing who they are.

## Motivation

An online order changes status to "shipped" and both email and SMS services must react. Calling each notifier directly from the order wires the order to every channel — adding push means editing order code. Letting notifiers subscribe to the order and receive a broadcast keeps the order focused on status while channels come and go freely.

## Structure

```mermaid
flowchart LR
  Order[Order Subject] --> E[Email Observer]
  Order --> S[SMS Observer]
  E --> Order
  S --> Order
```

- Subject (Order) — keeps the subscriber list and broadcasts each status change.
- Observers (Email, SMS) — register themselves and react when notified; never polled.

## Implementation in Elixir

Climb the ladder:

1. **Plain list of callbacks** for in-process, synchronous fan-out:
   `Enum.each(observers, & &1.(event))`. Simple, but a slow observer blocks
   the subject and a crash propagates.
2. **GenServer subject + `send/2`** when subscribers are processes: the
   subject holds PIDs and casts/sends events; each observer reacts in its own
   mailbox. This is the canonical BEAM observer.
3. **`Registry`** for dynamic subscriber discovery by key; the subject asks
   the registry who is listening instead of holding PIDs.
4. **`Phoenix.PubSub`** for cross-process/cross-node fan-out by topic;
   decouples subject from subscribers entirely and handles node distribution.
5. **`:telemetry`** for instrumentation-style observation: attach handlers to
   named events; handlers run (sync, in the emitting process) and can be
   attached/detached at runtime.

Rules of thumb:
- Decide sync vs async explicitly and document it. GoF observers are sync;
  BEAM observers are usually async messages.
- Observers must be idempotent and tolerate redelivery; at-least-once is the
  norm for PubSub/queues.
- Never let an observer throw through the subject. Isolate failing subscribers
  (separate process, dead-letter path) so one bad observer cannot stall the
  rest.
- Use bounded queues/backpressure for slow consumers; an unbounded mailbox is
  an OOM waiting to happen.
- Events should describe a committed fact, not hand out a mutable subject
  observers can mutate during notification.

## Consequences

- Benefit: subjects and channels evolve independently; adding a channel means adding a subscriber, not editing the subject.
- Cost: broadcast order is loose and cascading updates can surprise — document whether notification is synchronous and reentrancy-safe.

## When to Use / When Not to Use

Use when:
- One state change must reach many unknown or changing parties (status feeds, UI refresh, alerts).
- Subscribers should attach and detach at runtime.

Avoid when:
- Only one fixed receiver exists, or update order and exactly-once delivery are critical — prefer direct calls or a queue.

## Examples

- `examples/elixir/observer/`
- `examples/dart/observer/`
- `examples/go/observer/`
- `examples/rust/observer/`

Expected outcome: one order-status change notifies both the email and SMS channels.

## Exercise

Add a push notifier, then unsubscribe SMS and re-broadcast. Confirm only email and push react, with no edit to the order's broadcast logic.

## Self-check

- Who holds the subscriber list? <details><summary>Answer</summary>The subject — observers only register and react, they never track each other.</details>
- Push vs pull updates: what differs? <details><summary>Answer</summary>Push sends the new state inside the notification; pull sends "changed" and observers query back. The example pushes the status line.</details>
- Observer vs Mediator: what differs? <details><summary>Answer</summary>Observer is one-to-many broadcast with no routing; Mediator is many-to-many with the hub choosing recipients.</details>

## Depth

### Basic Recap

Observer establishes a one-to-many notification relationship in which a subject
announces changes without depending on concrete subscribers. Observers register
interest and react through a common notification contract. The subject owns the
change and subscription mechanism, while observers own their responses. Delivery
semantics—synchronous or queued, ordered or unordered, at-most-once or
at-least-once—are additional design choices, not guarantees supplied by the
pattern name.

### Complex Scenario

A warehouse telemetry subject publishes equipment temperature changes to an
alerting observer, a search indexer, and a maintenance predictor. New analytical
consumers can subscribe without modifying sensor ingestion. A local event bus
dispatches durable event envelopes containing equipment identity, sequence, and
event identifier. Alert delivery remains isolated from indexing cost so a slow
analytical observer cannot block ingestion of every reading.

**Edge cases**

- **Ordering:** Observers that require equipment chronology consume per-equipment
  sequences and detect gaps; global ordering across all equipment is unnecessary
  and expensive.
- **Retries:** At-least-once delivery repeats events after acknowledgements are
  lost, so alert observers deduplicate and index writes are idempotent.
- **Partial failure:** One failing observer is isolated in its own subscription
  and dead-letter path rather than preventing unrelated observers from progress.
- **Memory pressure:** Slow consumers need bounded queues and backpressure or
  discard policies instead of an ever-growing pending-event list.

The event record should describe a fact already committed, not expose a mutable
subject that observers can alter during notification.

**Sketch** (illustrative pseudocode, not runnable):

```text
TelemetryIngest.onReading(reading):
    event = eventStore.append(reading, nextEquipmentSequence)
    bus.publishDurably(event)

Subscription.dispatchLoop():
    batch = queue.receiveBounded()
    for event in batch:
        result = observer.handle(event)
        if result.succeeded:
            checkpoint.advance(event.id)
        else:
            retryPolicy.scheduleOrDeadLetter(event, result)
```

### BEAM Edge Cases

- **Async delivery is the default.** `send/2` and `GenServer.cast/2` put the
  event in the observer's mailbox and return immediately. The subject does not
  know when (or whether) the observer handled it. Design for at-least-once and
  make observers idempotent.
- **Mailbox growth and slow consumers.** An observer that cannot keep up
  accumulates messages until the node OOMs. Use bounded queues, drop policies,
  or `Task.async_stream/3` with `max_concurrency` instead of unbounded fan-out.
- **Crash isolation.** A synchronous `Enum.each(observers, & &1.(event))`
  lets one raising observer kill the subject. Prefer process-per-observer with
  `send/2`, or wrap calls in `try/rescue` and route failures to a dead-letter
  path.
- **Ordering across subscribers is not guaranteed.** Messages to different
  processes are delivered independently. If order matters, attach a sequence
  number and let observers reorder.
- **Reentrancy.** An observer that, while handling an event, triggers another
  broadcast on the same subject can recurse or deadlock (if synchronous).
  Document whether notification is reentrant-safe; prefer async to avoid it.
- **Subscriber lifecycle.** Observers die; the subject must handle `:DOWN`
  (monitor) and prune dead PIDs, or fan-out to dead mailboxes forever.
  `Registry` and `Phoenix.PubSub` handle this for you.
- **`:telemetry` is synchronous.** Handlers run in the emitting process and
  block it. Keep them trivial (counters, logs); heavy work should hand off to
  a process.

### Anti-Pattern / Failure Modes

- **Misuse symptom:** The subject synchronously calls observers that perform
  email, database writes, and further publications on its critical path.
  Observer lists become hidden business orchestration, and notification cycles
  recursively trigger the same changes.
- **Review signal:** Look for strong references that prevent unsubscribe,
  mutable events, observers throwing through the publisher, and no documented
  ordering or retry contract. Rising pending-queue depth, repeated event IDs,
  and latency tied to the slowest subscriber are operational signs that the
  simple pattern needs an explicit delivery architecture.

## Elixir Example

Run with: `elixir 49_observer.exs` (single file, no deps).

```elixir
# Subject = Order (GenServer) holds subscribers and broadcasts.
# Observers = Email, Sms processes that receive events via messages.

defmodule Email do
  use GenServer
  def start_link, do: GenServer.start_link(__MODULE__, :email)
  @impl true
  def init(tag), do: {:ok, tag}
  @impl true
  def handle_info({:event, status}, tag) do
    IO.puts("[Observer] Email notified: #{status}")
    {:noreply, tag}
  end
end

defmodule Sms do
  use GenServer
  def start_link, do: GenServer.start_link(__MODULE__, :sms)
  @impl true
  def init(tag), do: {:ok, tag}
  @impl true
  def handle_info({:event, status}, tag) do
    IO.puts("[Observer] SMS notified: #{status}")
    {:noreply, tag}
  end
end

defmodule Order do
  use GenServer
  def start_link, do: GenServer.start_link(__MODULE__, %{subs: []}, [])
  def subscribe(order, pid), do: GenServer.call(order, {:subscribe, pid})
  def unsubscribe(order, pid), do: GenServer.call(order, {:unsubscribe, pid})
  def set_status(order, status), do: GenServer.cast(order, {:status, status})

  @impl true
  def init(state), do: {:ok, state}

  @impl true
  def handle_call({:subscribe, pid}, _from, %{subs: subs} = s) do
    {:reply, :ok, %{s | subs: [pid | subs]}}
  end

  @impl true
  def handle_call({:unsubscribe, pid}, _from, %{subs: subs} = s) do
    {:reply, :ok, %{s | subs: List.delete(subs, pid)}}
  end

  @impl true
  def handle_cast({:status, status}, %{subs: subs} = s) do
    full = "Order #42 #{status}"
    IO.puts("[Observer] #{full}")
    Enum.each(subs, &send(&1, {:event, full}))
    {:noreply, s}
  end
end

{:ok, order} = Order.start_link()
{:ok, email} = Email.start_link()
{:ok, sms} = Sms.start_link()

Order.subscribe(order, email)
Order.subscribe(order, sms)
Order.set_status(order, "shipped")
Process.sleep(100)

# Unsubscribe SMS and re-broadcast.
Order.unsubscribe(order, sms)
Order.set_status(order, "delivered")
Process.sleep(100)
```

## Checkpoint

1. In the BEAM version, is notification usually sync or async?
2. What happens to a slow observer's mailbox, and how do you prevent OOM?
3. How does the subject learn that a subscriber died?
4. Why should events describe committed facts rather than hand out the subject?
5. When is `:telemetry` the right observer mechanism, and what is its caveat?

<details><summary>Answers</summary>

1. Async by default — `send/2`/`cast` enqueue in the observer's mailbox and
   return immediately.
2. It grows until OOM; use bounded queues, drop policies, or
   `Task.async_stream/3` with `max_concurrency`.
3. Via a monitor (`Process.monitor/1`) and pruning on `:DOWN`; or use
   `Registry`/`Phoenix.PubSub`, which handle it.
4. So observers cannot mutate the subject during notification and events stay
   a stable, replayable record.
5. For instrumentation (metrics/logs); handlers run synchronously in the
   emitting process, so keep them trivial.

</details>

## Explore More

- [Phoenix.PubSub](https://hexdocs.pm/phoenix_pubsub/Phoenix.PubSub.html)
- [Registry](https://hexdocs.pm/elixir/Registry.html)
- [:telemetry](https://hexdocs.pm/telemetry/telemetry.html)
- Exercise idea: add a Push observer, unsubscribe SMS, and verify only Email
  and Push react
- Exercise idea: monitor subscribers and auto-prune dead PIDs; test by killing
  an observer mid-run

**Next:** [Chapter 50 — Design Pattern: State](50-state.md)

*[Back to table of contents](../README.md)*
