# Chapter 52 — Design Pattern: Template Method

## Intent

Fix the skeleton of an algorithm in a base unit and let subclasses vary only specific steps.

## Motivation

Monthly reports export through identical steps — fetch data, format it, save the file — but CSV and PDF format differently. Copying the whole pipeline per format duplicates fetch and save and lets them drift. A base exporter that owns the step order and leaves only the format step open keeps one pipeline with two interchangeable endings.

## Structure

```mermaid
flowchart LR
  Base[Report Base] --> Fetch[fetch data]
  Fetch --> Format[format - varies]
  Format --> Save[save file]
  Format --> CSV[CSV Export]
  Format --> PDF[PDF Export]
```

- Abstract base (Report) — owns the template: the fixed step order and shared steps.
- Primitive step (format) — the one step subclasses override.
- Concrete exports (CSV, PDF) — fill in only the varying step.

## Implementation in Elixir

Because there is no inheritance, translate the pattern as one of:

1. **Skeleton function + injected hooks (simplest).** A module function
   `export(formatter)` runs `fetch -> formatter.format(data) -> save`. The
   "subclass" is just a module passed in. Most flexible; no compile-time
   enforcement of the hook shape.
2. **Behaviour with defaults.** Define a behaviour with `@callback format/1`
   and a default implementation via `defoverridable`. A template module calls
   the callbacks; concrete modules `use` it and override only what they need.
   Gives compile-time checks and a default.
3. **Protocol.** When the varying step depends on the data type rather than a
   chosen module, implement a protocol (`Formatable`) and call
   `Formatable.format(data)` inside the skeleton.

Guidelines:

- Keep primitive steps **private** to the template module; expose only the
  template entry point so stages cannot be skipped.
- Make hooks **total and side-effect-light**: return data; let the template
  perform IO and commit checkpoints.
- Document the exact call order and which hooks are optional vs. required.
- Prefer (1) or (2) over macros; macros obscure the call graph and complicate
  debugging.

### Runnable Single-File Example

Save as `template_method.exs` and run with `elixir template_method.exs`:

```elixir
defmodule Formatter do
  @callback format(data :: list()) :: String.t()
end

defmodule CsvFormatter do
  @behaviour Formatter
  def format(data), do: Enum.join(data, ",")
end

defmodule PdfFormatter do
  @behaviour Formatter
  def format(data), do: "PDF(#{Enum.join(data, " | ")})"
end

defmodule Report do
  # Template method: owns the fixed step order fetch -> format -> save.
  def export(formatter_mod) do
    data = fetch()
    formatted = formatter_mod.format(data)
    save(formatted)
    IO.puts("[TemplateMethod] #{inspect(formatter_mod)} export done")
  end

  defp fetch, do: [1, 2, 3]
  defp save(content), do: IO.puts("saved: #{content}")
end

Report.export(CsvFormatter)
Report.export(PdfFormatter)
```

## Consequences

- Benefit: shared steps are written once; the step order is enforced so variants cannot skip stages.
- Cost: the base dictates structure — an odd variant that needs a different order fights the template (consider Strategy instead).

## When to Use / When Not to Use

Use when:
- Several variants share the same step order and differ in one or two steps.
- You want the framework to enforce the pipeline while users plug in details.

Avoid when:
- Variants need different step orders or wholly different flows — prefer Strategy or composition.

## Examples

- `examples/elixir/template-method/`
- `examples/dart/template-method/`
- `examples/go/template-method/`
- `examples/rust/template-method/`

Expected outcome: CSV and PDF exports each print their shared steps with their own format stage.

## Exercise

Add an HTML exporter that varies only the format step. Then try adding one that also needs an extra "chart" step — note where the template resists and what you would change.

## Self-check

- Who controls the step order? <details><summary>Answer</summary>The base template method — subclasses fill steps but never reorder them.</details>
- What may a subclass change? <details><summary>Answer</summary>Only the designated primitive steps (here: format); shared steps stay inherited untouched.</details>
- Template Method vs Strategy: what differs? <details><summary>Answer</summary>Template fixes the skeleton and varies steps by inheritance; Strategy swaps the whole step by delegation at runtime.</details>

## Depth

### Basic Recap

Template Method defines the skeleton of an algorithm in a base operation and
leaves selected steps to subclasses or hook implementations. The invariant
sequence remains in one place, while variable details are supplied through
primitive operations. Callers invoke the template rather than assembling the
steps themselves. The base class therefore controls extension points and must
make preconditions, resource ownership, and hook ordering clear.

### Complex Scenario

A data synchronization framework defines `runSync` as open checkpoint, extract,
transform, load, and finalize. Vendor integrations implement extraction and
optional transformation, while the base template consistently handles telemetry,
checkpoint progression, and resource cleanup. A failed load can resume from the
last durable checkpoint without rerunning an entire day of extraction. New
connectors override a small set of documented steps instead of copying the
synchronization loop.

**Edge cases (BEAM)**

- **Partial failure:** A checkpoint written before data is durably loaded can
  skip records after a crash, so checkpoint advancement belongs after confirmed
  load and inside a well-defined consistency boundary. Wrap the sequence in
  `try/after` (or a supervisor) so resources release on crash.
- **Retries:** A retry may repeat an ambiguous load, making idempotent merge keys
  necessary even if the template itself runs the same sequence. Keys must be
  deterministic across retries.
- **Ordering:** Optional hooks such as schema validation must run at a fixed,
  documented point; letting subclasses reorder finalization can bypass cleanup.
  In Elixir, do not expose primitive steps publicly — keep them private to the
  template module so callers cannot skip stages.
- **Concurrency:** Two syncs for the same key must not run together; guard with a
  unique job id (Oban) or a Registry lock, not a boolean flag in the template.
- **Memory / streaming:** Large extracts should be streamed (`Stream`) through
  transform/load instead of being materialized; otherwise the template holds the
  whole batch in one process heap.
- **Hot code:** a template function in a module is replaced atomically on
  reload, but long-running syncs keep the old module version. Version the
  checkpoint format so old and new code can coexist.

Prefer narrow hooks over allowing every step to be replaced. A template that no
longer guarantees its invariant sequence offers little value.

**Sketch** (illustrative pseudocode, not runnable):

```text
SyncTemplate.runSync():
    resources = acquireResources()
    try:
        checkpoint = checkpoints.load(syncKey)
        batch = extract(checkpoint)             # required primitive
        prepared = transform(batch)             # optional hook
        receipt = loadIdempotently(prepared, checkpoint.token)
        checkpoints.advanceAfter(receipt.durable)
        finalizeSuccess(receipt)
    finally:
        releaseResources(resources)

Connector.transform(batch):
    return batch                              # default, deliberately optional
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** Subclasses override nearly the entire algorithm, call hooks
  in a different order, or must know undocumented base-class fields to work.
  Deep inheritance chains make a small change in the base silently alter every
  integration.
- **Review signal:** Watch for public calls that bypass the template and invoke
  primitive steps directly, empty hooks with surprising required behavior, and
  base methods whose contracts exist only in implementation comments. Connector
  tests should verify crash points around loading and checkpointing, not just a
  successful happy-path sequence.

## Checkpoint

1. In Elixir, what replaces "subclass overrides a method"?
2. Why must primitive steps be private to the template module?
3. A checkpoint is written before the load is confirmed durable. What breaks?
4. When should you prefer Strategy over Template Method?
5. How do you keep a large extract from blowing up the process heap inside the template?

<details><summary>Answers</summary>

1. A module implementing a behaviour callback (or a function passed into the skeleton); there is no inheritance.
2. So callers cannot skip stages or reorder the pipeline; the skeleton stays the single source of order.
3. On crash, already-processed records may be skipped on resume — checkpoint advancement must follow confirmed, durable load.
4. When variants need different step orders or wholly different flows rather than one or two varying steps.
5. Stream the data through transform/load instead of materializing the whole batch in one process.
</details>


## Explore More

- [Elixir behaviours and `defoverridable`](https://hexdocs.pm/elixir/behaviours.html) — default callback implementations.
- [Protocols](https://hexdocs.pm/elixir/Protocol.html) — when the varying step is data-type-driven.
- [Streams](https://hexdocs.pm/elixir/Stream.html) — streaming large extracts through the template.
- Exercise idea: add an `HtmlFormatter` and verify it only touches the format step.
- Exercise idea: add a connector that needs an extra "chart" step; refactor the template to accept an optional hook and document the ordering.


**Next:** [Chapter 53 — Design Pattern: Visitor](53-visitor.md) — new operations over a structure.

*[Back to table of contents](../README.md)*
