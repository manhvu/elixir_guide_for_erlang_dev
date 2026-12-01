# Chapter 32 — Design Pattern: Builder

## Intent

Assemble a complex thing step by step through a guided sequence so the same
steps can yield different results.

## Motivation

A monthly report has a header, a body table, and a footer, rendered as PDF for
managers and CSV for analysts. A constructor with ten flags becomes unreadable
and half-built reports slip through. A builder exposes one step per part and a
final check that refuses incomplete reports, while a director reuses the same
step order for each format.

## Structure

```mermaid
flowchart LR
  Client --> Director[Report Director]
  Director --> Builder[Report Builder]
  Builder --> PDF[PDF Report Builder]
  Builder --> CSV[CSV Report Builder]
  PDF --> Product[Finished Report]
  CSV --> Product
```

- Director — runs the fixed step order without knowing the format.
- Builder — step contract (add header, body, footer) plus finish check.
- Concrete builders — PDF and CSV builders producing their own product.
- Product — the validated report.

## Implementation in Elixir

**Step 1 — Model the product as a struct.** Required fields are enforced at
construction; optional ones default.

```elixir
defmodule Report do
  @enforce_keys [:header, :rows]
  defstruct [:header, :rows, footer: "done", format: "text"]
end
```

**Step 2 — Builder as an accumulator struct.** Steps are pure functions that
return an updated builder; nothing is mutated.

```elixir
defmodule ReportBuilder do
  defstruct format: "text", header: nil, rows: [], footer: nil

  def new(format \\ "text"), do: %__MODULE__{format: format}
  def add_header(b, text), do: %{b | header: text}
  def add_rows(b, rows), do: %{b | rows: rows}
  def add_footer(b, text), do: %{b | footer: text}
end
```

**Step 3 — Validate at `build/1` with `with`.** Return `{:ok, product}` or
`{:error, reason}`; never raise for expected incompleteness.

```elixir
def build(%ReportBuilder{} = b) do
  with :ok <- require_present(b.header, :missing_header),
       :ok <- require_present(b.rows, :missing_rows) do
    {:ok, %Report{format: b.format, header: b.header,
                  rows: b.rows, footer: b.footer || "done"}}
  end
end
```

**Step 4 — Director as a plain function.** It composes steps; it knows nothing
about storage or rendering.

```elixir
defmodule ReportDirector do
  def monthly(rows, format \\ "pdf") do
    ReportBuilder.new(format)
    |> ReportBuilder.add_header("Monthly report (#{format})")
    |> ReportBuilder.add_rows(rows)
    |> ReportBuilder.build()
  end
end
```

**Step 5 — Ordering and dependencies.** If steps have prerequisites, validate a
dependency graph in `build/1` (e.g. deployment requires tests+approval) and
either topologically sort or return `{:error, {:missing, :tests}}`.

**Step 6 — Lifecycle, concurrency, and side effects.**

- Builders are values: sharing one across requests is safe *only* if you never
  mutate it (you cannot, structs are immutable) — but a *cached* builder
  holding secrets leaks between tenants, so build fresh per request.
- Keep `build/1` pure: no network, no DB writes, no runner allocation.
  Submission is a separate, observable operation taking the finished product.
- For large assemblies, stream parts instead of holding them all in the
  builder; convert to a product at the boundary.

**Step 7 — Testing.** Test omitted optional parts, contradictory steps, and
that `build/1` is total (always returns `{:ok, _}` or `{:error, _}`), not just
that chaining compiles.

## Consequences

- Benefit: step reuse plus validation; new formats add a builder, not new branching.
- Cost: extra types for simple objects; overkill when two fields suffice.

## When to Use / When Not to Use

Use when:
- An object needs several ordered parts, variants, or validation before use.

Avoid when:
- Objects are flat or fully described by one or two arguments.

## Examples

- `examples/elixir/builder/`
- `examples/dart/builder/`
- `examples/go/builder/`
- `examples/rust/builder/`

Expected outcome: building a monthly report prints header + rows + footer lines
for the chosen format.

## Exercise

Add a summary step that counts rows. Leave existing builders compiling by
defaulting the step.

## Self-check

- Who enforces completeness? <details><summary>Answer</summary>The builder's finish step — director runs steps, builder validates.</details>
- Builder vs Factory Method? <details><summary>Answer</summary>Builder assembles one complex object over steps; Factory Method picks which single product to return.</details>

## Depth

### Basic Recap

Builder constructs a complex object through a sequence of meaningful steps while
keeping the final representation independent from that assembly process. It is
useful when optional parts, defaults, and validation would otherwise produce a
telescoping constructor or an invalid half-configured object. A director may
reuse a recipe, but clients can also drive the steps directly. The finished
product should be complete; the builder itself is the mutable assembly aid
(in Elixir, an immutable accumulator instead).

### Complex Scenario

A CI service assembles pipeline definitions containing checkout, cache, test,
security-scan, approval, and deployment stages. Different product teams choose
optional stages, while required ordering and environment-specific defaults stay
consistent. A `PipelineBuilder` collects intent and validates dependencies before
producing an immutable definition. Compilation to the CI vendor's YAML happens
only after validation, so construction does not trigger deployments or allocate
runners.

**Edge cases**

- **Ordering:** Deployment depends on tests and approval even if the caller adds
  it first; the builder must either topologically order stages or reject the
  missing predecessor with a useful error.
- **Concurrency:** A cached builder reused across requests can leak one team's
  credentials into another pipeline, so each assembly needs isolated state.
- **Partial failure:** If semantic validation succeeds but artifact generation
  fails, no earlier step should have created remote jobs that require rollback.

Build locally and validate at the boundary; side effects belong to a separate
pipeline submission operation.

**BEAM notes**

- Because structs are immutable, "reusing" a builder across requests is safe
  only as a *template value*; never store per-request secrets in a shared
  template. Build a fresh builder per request from a defaults function.
- Validate with `with` and return tagged tuples; let `Task`/`GenServer` callers
  decide retry policy, keeping the builder free of execution concerns.
- For very large pipelines, build in a `Stream` and materialize once at
  `build/1`; this keeps memory flat and makes partial failure cheap to discard.
- If assembly must be shared across processes, pass the builder value through
  messages (it is just data) rather than sharing a process; avoid a GenServer
  that becomes a bottleneck for every build.

**Sketch** (illustrative pseudocode, not runnable):

```text
builder = PipelineBuilder(defaultsFor(team))
builder.checkout(repository)
builder.cache(dependencyLockfiles)
builder.tests(testTargets)
builder.deploy(cluster, requires = [tests, approval])
builder.approval(requiredRole)

definition = builder.build()
# build checks required stages, resolves order, freezes values,
# and performs no network operations
submit(definition)  # separately authorized and observable
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** A fluent builder becomes a differently spelled constructor
  with one setter per field, while callers can still obtain malformed products.
  Reusing one mutable builder as a singleton is another common failure that
  turns convenience into cross-request corruption.
- **Review signal:** Look for `build` methods with no invariant checks, public
  setters on the supposedly immutable product, and builders retained in fields
  beyond one assembly operation. Tests should cover omitted optional parts and
  contradictory steps, not merely prove that method chaining compiles.

## Elixir Example

Run with: `elixir main.exs` (single file, no dependencies)

```elixir
# Product: the validated report.
defmodule Report do
  @enforce_keys [:header, :rows]
  defstruct [:header, :rows, footer: "done", format: "text"]

  def to_lines(%__MODULE__{} = r) do
    [
      "[Builder] #{r.header}",
      "[Builder] Rows: #{Enum.join(r.rows, ",")}",
      "[Builder] Footer: #{length(r.rows)} rows, done"
    ]
  end
end

# Builder: immutable accumulator + validation at build/1.
defmodule ReportBuilder do
  defstruct format: "text", header: nil, rows: [], footer: nil

  def new(format \\ "text"), do: %__MODULE__{format: format}
  def add_header(b, text), do: %{b | header: text}
  def add_rows(b, rows), do: %{b | rows: rows}
  def add_footer(b, text), do: %{b | footer: text}

  def build(%__MODULE__{header: nil}), do: {:error, :missing_header}
  def build(%__MODULE__{rows: []}), do: {:error, :missing_rows}
  def build(%__MODULE__{} = b) do
    {:ok,
     %Report{
       format: b.format,
       header: b.header,
       rows: b.rows,
       footer: b.footer || "done"
     }}
  end
end

# Director: runs the fixed step order, format-agnostic.
defmodule ReportDirector do
  def monthly(rows, format \\ "pdf") do
    ReportBuilder.new(format)
    |> ReportBuilder.add_header("Monthly report (#{format})")
    |> ReportBuilder.add_rows(rows)
    |> ReportBuilder.build()
  end
end

# Demo: success path + an incomplete build.
case ReportDirector.monthly(["a", "b", "c"], "pdf") do
  {:ok, report} -> Report.to_lines(report) |> Enum.each(&IO.puts/1)
  {:error, reason} -> IO.puts("[Builder] error: #{reason}")
end

# Incomplete build is refused, not half-emitted.
case ReportBuilder.new("csv") |> ReportBuilder.build() do
  {:ok, _} -> IO.puts("[Builder] unexpected success")
  {:error, reason} -> IO.puts("[Builder] refused incomplete: #{reason}")
end
```

## Checkpoint

1. Why is a builder in Elixir an immutable accumulator rather than an object
   with setters?
2. Where must validation live so callers cannot obtain a half-built product?
3. How does a director stay format-agnostic?
4. What risk arises from caching a builder (or its defaults) across requests?
5. How do you express an ordered dependency (deployment needs tests) in a
   builder?
6. Why keep `build/1` free of network and database side effects?

<details><summary>Answers</summary>

1. Structs are immutable by default; steps return updated values, eliminating
   shared mutable state and making builds reproducible and testable.
2. In `build/1`, returning `{:ok, product}` or `{:error, reason}`; construction
   never returns a partial product.
3. It only composes builder steps and calls `build/1`; format-specific rendering
   lives in the product/builder, not the director.
4. Per-request secrets or tenant data can leak between callers; build fresh from
   a defaults function per request.
5. Validate a dependency graph in `build/1`, returning
   `{:error, {:missing, :tests}}` or topologically sorting stages.
6. So construction is pure and cheap; side effects (submission, runner
   allocation) happen in a separate, observable operation on the finished
   product.
</details>

## Explore More

- [Structs](https://hexdocs.pm/elixir/structs.html) — `@enforce_keys` and defaults.
- [with](https://hexdocs.pm/elixir/Kernel.SpecialForms.html#with/1) — chained
  validation.
- Exercise idea: add a `:summary` step counting rows, defaulting to `nil`, and
  prove old callers still compile.
- Exercise idea: make `build/1` topologically sort stages and reject cycles
  with a useful error.

**Next:** [Chapter 33 — Design Pattern: Factory Method](33-factory-method.md)

*[Back to table of contents](../README.md)*
