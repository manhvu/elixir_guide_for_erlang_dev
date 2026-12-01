# Chapter 33 — Design Pattern: Factory Method

## Intent

Let a parent define the steps of making something while children decide which
exact kind to produce.

## Motivation

A notifier sends alerts, but the channel varies: email needs an SMTP client,
SMS needs a carrier gateway. If the alert code news up concrete senders, every
new channel edits it. Factory Method keeps the alert flow fixed and pushes the
"which sender" choice into small creator units — one per channel.

## Structure

```mermaid
flowchart LR
  App[Alert App] --> Creator[Notifier Creator]
  Creator --> EmailCreator[Email Notifier Creator]
  Creator --> SmsCreator[SMS Notifier Creator]
  EmailCreator --> EmailSender[Email Sender]
  SmsCreator --> SmsSender[SMS Sender]
```

- Creator — declares the factory step and owns the alert flow.
- Concrete creators — Email/SMS creators that return their sender.
- Products — EmailSender, SmsSender with a shared send step.

## Implementation in Elixir

**Step 1 — Product behaviour.** All products share one contract.

```elixir
defmodule Sender do
  @callback send_message(String.t()) :: String.t()
end
```

**Step 2 — Creator behaviour with a default workflow.** `create/0` is the
overridable factory step; `run/1` is the shared flow injected via `__using__`.

```elixir
defmodule NotifierCreator do
  @callback create() :: module()

  defmacro __using__(_) do
    quote do
      @behaviour NotifierCreator
      def run(message) do
        sender = create()
        sender.send_message(message)
      end
      defoverridable run: 1
    end
  end
end
```

**Step 3 — Concrete creators implement only `create/0`.**

```elixir
defmodule EmailCreator do
  use NotifierCreator
  def create, do: EmailSender
end
```

**Step 4 — Choose the seam.**

- *Behaviour + `use`* (shown above): compile-time checked, default workflow.
- *Plain function passed as data*: `run(creator_fn, msg)` where
  `creator_fn :: () -> module()` — lighter, no macro, easy to test.
- *Protocol*: dispatch on the *shape* of a request value rather than a module;
  useful when the creator choice depends on data, not config.

**Step 5 — One product per job, not per record.** Keep the boundary at the
job/flow level so creation cost and resource lifetime match the work unit.

**Step 6 — Lifecycle and resources.** The factory step may open connections;
wrap usage in `try/after` or a `with` so temporary resources are closed on
every path, including exceptions. Creation failure should be classified as
retryable or fatal by the *workflow*, not the vendor connector.

**Step 7 — Concurrency.** Products created per job must not share job-specific
state (cursors, offsets). Connection pools may be shared, but initialize them
safely (supervised `GenServer` or `:poolboy`/`NimblePool`) and lazily.

**Step 8 — Testing.** Test creators in isolation (just `create/0`) and the
workflow with a stub creator. Avoid instantiating the whole hierarchy to
obtain one product.

## Consequences

- Benefit: adding a channel adds a creator, never edits the alert flow.
- Cost: one creator type per product; simple one-off creation becomes heavier.

## When to Use / When Not to Use

Use when:
- One flow works with several product kinds chosen at runtime or config time.

Avoid when:
- The product kind never varies or construction is a single `new` with no flow
  around it.

## Examples

- `examples/elixir/factory-method/`
- `examples/dart/factory-method/`
- `examples/go/factory-method/`
- `examples/rust/factory-method/`

Expected outcome: sending via email then SMS prints two lines naming each
channel.

## Exercise

Add a push-notification creator without touching the alert flow. Show the
two-line output.

## Self-check

- Who decides the concrete kind? <details><summary>Answer</summary>The concrete creator — the app asks the creator, never news the product directly.</details>
- Factory Method vs Abstract Factory? <details><summary>Answer</summary>Factory Method makes one product kind per creator; Abstract Factory makes families of related products.</details>

## Depth

### Basic Recap

Factory Method lets a creator defer construction of one collaborator to an
overridable step. The creator keeps the surrounding workflow stable, while a
subclass or supplied implementation chooses the concrete product. Callers use
the product through a common interface rather than learning each constructor.
The pattern separates a recurring process from the decision about which object
that process needs.

### Complex Scenario

A multi-tenant ingestion service validates and imports uploaded records with the
same job workflow, but each tenant supplies a different storage connector. An
`ImportJob` creator opens the upload, obtains a connector through
`createConnector`, normalizes records, and commits the batch. Connector creation
includes tenant credentials and endpoint selection, yet those details must not
leak into validation or batch accounting. The useful boundary is therefore one
connector per job, not an unconstrained object factory for every record.

**Edge cases**

- **Concurrency:** Two jobs for one tenant may create connectors simultaneously;
  connection-pool initialization must be safe, and job-specific cursors must not
  be shared between products.
- **Retries:** A retry after commit ambiguity must reuse the import idempotency
  key, while a fresh connector attempt must not reset the job's source offset.
- **Partial failure:** If connector creation fails after credentials are opened,
  the creator must close temporary resources before reporting a retryable error.

Keep product selection separate from execution policy so the workflow can decide
whether creation failure is retryable without understanding a vendor API.

**BEAM notes**

- Run each import as a supervised `Task` (or Oban job) so a crashing connector
  does not take down the importer; the job stores its offset in a DB row or ETS
  entry, not in process memory.
- Use `try/after` (or `with` plus a `cleanup` step) to close connectors on
  every path; never rely on GC to release sockets/ports.
- Idempotency keys belong to the *job*, not the connector: pass them in so a
  retry reuses them while a fresh connector is created.
- Connection pools are shared, supervised resources; create them at application
  startup, not inside `create/0`, and look them up by name.

**Sketch** (illustrative pseudocode, not runnable):

```text
ImportJob.run(upload):
    connector = this.createConnector(upload.tenant)
    try:
        validated = validate(upload.records)
        result = connector.writeBatch(validated, upload.importKey)
        return reconcile(result, upload.importKey)
    finally:
        connector.close()

TenantAJob.createConnector(tenant):
    return ConnectorA(tenant.credentials, perJobPool())

TenantBJob.createConnector(tenant):
    return ConnectorB(tenant.endpoint, tenant.credentials)
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** Every simple `new` is hidden behind a creator hierarchy,
  and adding a connector requires edits to job logic as well as a new subclass.
  The factory then adds indirection without protecting a stable workflow.
- **Review signal:** Look for constructors with no meaningful common product
  interface, factory methods selected by long type-switch statements, or tests
  that must instantiate the entire job hierarchy just to obtain one connector.
  Creation metrics that spike per record instead of per job also reveal a
  boundary drawn at the wrong granularity.

## Elixir Example

Run with: `elixir main.exs` (single file, no dependencies)

```elixir
# Products: shared send/1 contract.
defmodule Sender do
  @callback send_message(String.t()) :: String.t()
end

defmodule EmailSender do
  @behaviour Sender
  def send_message(msg), do: "[Factory-Method] Email sent via SMTP: #{msg}"
end

defmodule SmsSender do
  @behaviour Sender
  def send_message(msg), do: "[Factory-Method] SMS sent via carrier: #{msg}"
end

defmodule PushSender do
  @behaviour Sender
  def send_message(msg), do: "[Factory-Method] Push sent via gateway: #{msg}"
end

# Creator behaviour: default workflow injected; concrete modules override create/0.
defmodule NotifierCreator do
  @callback create() :: module()

  defmacro __using__(_) do
    quote do
      @behaviour NotifierCreator
      def run(message) do
        sender = create()
        sender.send_message(message)
      end
      defoverridable run: 1
    end
  end
end

defmodule EmailCreator do
  use NotifierCreator
  def create, do: EmailSender
end

defmodule SmsCreator do
  use NotifierCreator
  def create, do: SmsSender
end

defmodule PushCreator do
  use NotifierCreator
  def create, do: PushSender
end

# Demo: the alert flow is untouched; only the creator varies.
EmailCreator.run("hello") |> IO.puts()
SmsCreator.run("hello") |> IO.puts()
PushCreator.run("hello") |> IO.puts()
```

## Checkpoint

1. What does `create/0` represent, and who implements it?
2. How does Elixir provide a default workflow without class inheritance?
3. When is a plain function seam preferable to a behaviour + `use`?
4. Why should product creation happen once per job rather than per record?
5. How do you keep a connector's temporary resources from leaking on failure?
6. What is the difference between Factory Method and Abstract Factory?

<details><summary>Answers</summary>

1. The overridable factory step; each concrete creator implements it to return
   its product module.
2. A `__using__` macro injects `run/1` (and `@behaviour`) into the concrete
   module; `defoverridable` lets it be customized.
3. When the seam is small, dynamic, or must be passed as data (e.g. tests);
   behaviours shine when you want compile-time checks and shared defaults.
4. Creation cost and resource lifetime should match the work unit; per-record
   creation explodes metrics and risks sharing job state.
5. Wrap usage in `try/after` (or a cleanup step) so connectors close on every
   path, including exceptions.
6. Factory Method makes one product kind per creator; Abstract Factory makes a
   whole family of related products from one doorway.
</details>

## Explore More

- [Behaviours and `__using__`](https://hexdocs.pm/elixir/typespecs-and-behaviours.html) —
  macros and overridable defaults.
- [Task](https://hexdocs.pm/elixir/Task.html) and
  [Supervisor](https://hexdocs.pm/elixir/Supervisor.html) — lifecycle for
  per-job work.
- Exercise idea: implement the same seam with a plain function
  `run(creator_fn, msg)` and compare testability.
- Exercise idea: add a `PushCreator` and prove the `NotifierCreator` workflow
  code did not change.

**Next:** [Chapter 34 — Design Pattern: Prototype](34-prototype.md)

*[Back to table of contents](../README.md)*
