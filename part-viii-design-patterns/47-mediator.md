# Chapter 47 — Design Pattern: Mediator

## Intent

Route all communication between peers through one hub object so peers never reference each other directly.

## Motivation

A chat room has users who message each other. If every user holds a pointer to every other user, adding, removing, or muting someone touches the whole mesh. A room hub that receives each message and forwards it to the right recipient collapses that mesh into spokes: users know the room, the room knows the users.

## Structure

```mermaid
flowchart LR
  Alice[Alice User] --> Room[Chat Room Mediator]
  Bob[Bob User] --> Room
  Room --> Alice
  Room --> Bob
```

- Colleagues (Alice, Bob) — send and receive through the mediator; hold no peer references.
- Mediator (Chat Room) — owns the directory and the routing rules; delivers each message.

## Implementation in Elixir

Climb the ladder only as far as the routing problem demands:

1. **Plain module function** for two peers and a fixed path: `ChatRoom.route/3`
   is just a function; no process needed.
2. **GenServer hub** when the directory or routing rules must be mutable and
   shared across callers. The hub holds `%{name => pid}` and serializes
   join/leave/route calls. This is the canonical BEAM mediator.
3. **`Registry` + `{:via, Registry, {reg, key}}`** for dynamic peers created
   on demand; the hub looks them up by key instead of holding PIDs.
4. **`Phoenix.PubSub`** when fan-out is by *topic* rather than by named
   recipient; the "mediator" becomes the broker and peers subscribe to topics.
5. **Context module (Facade)** when the "mediation" is really just curating a
   subsystem API; no runtime routing, just a module boundary.

Rules of thumb:
- The hub owns the directory and the policy; colleagues own their own
  capability. Do not let colleagues query each other's state through the hub's
  internals.
- Keep callbacks short: a slow `handle_cast` blocks every peer. Move heavy
  delivery (email, DB writes) to `Task` or a queue.
- Persist workflow progress if the mediation spans restarts; an in-memory
  GenServer loses its directory on crash unless rebuilt from a store.
- Deduplicate redelivered events by an idempotency key so retries do not
  double-deliver.
- Split routing from policy before the hub becomes a god object: one module
  routes, another decides.

## Consequences

- Benefit: peers stay simple and swappable; routing, muting, and logging rules live in one auditable place.
- Cost: the hub can grow into a god object if every rule piles in — split routing from policy when it swells.

## When to Use / When Not to Use

Use when:
- A mesh of peers manages each other directly and changes ripple everywhere.
- Routing rules (who hears what) deserve one visible owner.

Avoid when:
- Only two peers talk on a fixed path — a direct call is clearer than a hub.

## Examples

- `examples/elixir/mediator/`
- `examples/dart/mediator/`
- `examples/go/mediator/`
- `examples/rust/mediator/`

Expected outcome: Alice and Bob exchange two messages, each routed visibly through the room.

## Exercise

Add a third user plus a mute rule: messages from muted senders never deliver. Keep all routing logic inside the room — users must not check mute lists themselves.

## Self-check

- What do colleagues know about each other? <details><summary>Answer</summary>Nothing — each colleague only knows the mediator, which resolves recipients.</details>
- Where does a mute rule live? <details><summary>Answer</summary>In the mediator, so policy changes touch one hub instead of every user.</details>
- Mediator vs Observer: what differs? <details><summary>Answer</summary>Observer broadcasts one-to-many with no routing logic; Mediator peers talk many-to-many and the hub decides who gets what.</details>

## Depth

### Basic Recap

Mediator centralizes interactions among a set of colleagues so they communicate
through a coordinator rather than holding references to one another. Each
colleague focuses on its own capability and reports relevant events or requests.
The mediator decides how capabilities collaborate for a shared workflow. This
reduces a mesh of dependencies, but it also concentrates workflow knowledge that
must be kept explicit and testable.

### Complex Scenario

An order fulfillment coordinator mediates inventory, payment, shipment, and
customer-notification components. Inventory reports reservation results to the
mediator, which decides when payment capture can proceed and when shipment
instructions are allowed. Components do not call one another directly or infer
the overall order state. The mediator records workflow progress and emits
notifications only after meaningful fulfillment transitions.

**Edge cases**

- **Partial failure:** Payment may succeed after inventory reserved but before
  shipment creation fails; the mediator needs a durable recovery path and a
  compensation decision instead of simply returning an exception.
- **Retries:** Redelivered colleague events must be deduplicated by event and
  order identifiers so payment capture and notifications happen once logically.
- **Concurrency:** Reservation and cancellation events can arrive concurrently;
  order versioning or serialized processing prevents the mediator from acting on
  an obsolete state.

The mediator should coordinate domain transitions, while colleagues retain the
rules and technical details of their own operations.

**Sketch** (illustrative pseudocode, not runnable):

```text
FulfillmentMediator.on(event):
    if eventJournal.alreadyHandled(event.id):
        return
    order = orders.lockAndLoad(event.orderId)
    transition = workflow.decide(order, event)

    for action in transition.actions:
        actionJournal.dispatchOnce(action.key, action)
    orders.saveWithVersion(order, transition.newVersion)
    eventJournal.markHandled(event.id)

Inventory.onReserved(result):
    mediator.on(InventoryReserved(result.orderId, result.lines))
```

### BEAM Edge Cases

- **The hub is a serialization point.** A GenServer processes one message at a
  time; every peer's request queues behind it. A slow route or a blocking DB
  call stalls the whole mesh. Keep `handle_cast`/`handle_call` short and push
  heavy work to `Task.Supervisor`.
- **Crash = directory loss.** A restarted mediator rebuilds from `start_link`
  args; in-flight routing and peer registrations are gone unless persisted.
  Decide whether the hub is restartable-ephemeral (rebuild from peers) or
  durable (restore from Ecto/ETS).
- **Mailbox growth under fan-out.** Broadcasting to N peers by `send/2` in a
  loop is fine for small N; for large N use `Task.async_stream/3` with a
  bounded `max_concurrency` so one slow peer cannot OOM the hub.
- **Ordering is not guaranteed across peers.** Messages to different processes
  are delivered independently; peers observe different orderings. If a global
  order matters, sequence events in the mediator and attach sequence numbers.
- **Idempotency on redelivery.** At-least-once delivery (PubSub, queues,
  retries) means the hub must dedupe by event id; otherwise payment capture
  and notifications fire twice.
- **God-object drift.** The hub accumulates rules; split routing (delivery)
  from policy (who may talk) and from workflow (order state) before it becomes
  untestable. A mediator with 20 message types is usually three modules.
- **Testing needs event replay.** Tests should replay duplicate and
  out-of-order events; dashboards should show durable workflow steps, not one
  opaque `processOrder` duration.

### Anti-Pattern / Failure Modes

- **Misuse symptom:** The mediator absorbs validation, pricing, database access,
  vendor protocols, and every new feature until colleagues are anemic wrappers.
  Direct colleague calls then reappear for exceptions, producing both a god
  mediator and the original tangled mesh.
- **Review signal:** Watch for a mediator with many unrelated event types,
  mutable workflow state not persisted across restarts, and colleagues importing
  one another's implementation classes. Tests should replay duplicate and
  out-of-order events; dashboards need durable workflow steps rather than one
  opaque `processOrder` duration.

## Elixir Example

Run with: `elixir 47_mediator.exs` (single file, no deps).

```elixir
# Mediator = ChatRoom (GenServer hub). Colleagues = Alice, Bob (processes).
# Users never reference each other, only the room.

defmodule User do
  use GenServer

  def start_link(name) do
    GenServer.start_link(__MODULE__, name)
  end

  @impl true
  def init(name), do: {:ok, name}

  @impl true
  def handle_cast({:message, from, text}, name) do
    IO.puts("[User #{name}] got from #{from}: #{text}")
    {:noreply, name}
  end
end

defmodule ChatRoom do
  use GenServer

  def start_link, do: GenServer.start_link(__MODULE__, %{users: %{}}, [])

  def register(room, name, pid), do: GenServer.call(room, {:register, name, pid})
  def send_msg(room, from, to, text), do: GenServer.cast(room, {:route, from, to, text})

  @impl true
  def init(state), do: {:ok, state}

  @impl true
  def handle_call({:register, name, pid}, _from, %{users: users} = s) do
    {:reply, :ok, %{s | users: Map.put(users, name, pid)}}
  end

  @impl true
  def handle_cast({:route, from, to, text}, %{users: users} = s) do
    IO.puts("[Mediator] #{from} -> #{to} via room: #{text}")
    case Map.get(users, to) do
      nil -> IO.puts("[Mediator] unknown recipient: #{to}")
      pid -> GenServer.cast(pid, {:message, from, text})
    end
    {:noreply, s}
  end
end

{:ok, room} = ChatRoom.start_link()
{:ok, alice} = User.start_link("Alice")
{:ok, bob} = User.start_link("Bob")
ChatRoom.register(room, "Alice", alice)
ChatRoom.register(room, "Bob", bob)

ChatRoom.send_msg(room, "Alice", "Bob", "Hi Bob!")
ChatRoom.send_msg(room, "Bob", "Alice", "Hi Alice!")
Process.sleep(100)
```

## Checkpoint

1. In Elixir, what is the usual concrete form of a Mediator that holds state?
2. Why must a slow `handle_cast` in the hub be moved out?
3. A mediator process restarts. What is lost, and how do you make routing
   durable?
4. How do you prevent duplicate delivery when events are redelivered?
5. When is a plain module function a better mediator than a GenServer?

<details><summary>Answers</summary>

1. A supervised GenServer (or `Registry`-backed set of GenServers) owning the
   peer directory and routing rules.
2. It serializes all peers behind one mailbox; a slow callback stalls everyone.
   Push heavy work to `Task`/a queue.
3. In-memory directory and in-flight routing are lost; persist to Ecto/ETS or
   rebuild from peers on init.
4. Deduplicate by event/order id (idempotency key) before acting.
5. When there are only two peers on a fixed path and no shared mutable state —
   a direct call is clearer.

</details>

## Explore More

- [GenServer](https://hexdocs.pm/elixir/GenServer.html) — `handle_call`/`handle_cast`
  and serialization semantics
- [Registry](https://hexdocs.pm/elixir/Registry.html) — `{:via, Registry, …}` naming
- [Phoenix.PubSub](https://hexdocs.pm/phoenix_pubsub/Phoenix.PubSub.html) — topic routing
- Exercise idea: add a mute list in the room and verify muted senders never deliver
- Exercise idea: replace the PID directory with a `Registry` and create users dynamically

**Next:** [Chapter 48 — Design Pattern: Memento](48-memento.md)

*[Back to table of contents](../README.md)*
