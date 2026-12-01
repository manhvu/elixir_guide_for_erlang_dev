# Chapter 31 — Design Pattern: Abstract Factory

## Intent

Provide one doorway that builds a whole matching set of related parts so clients
never mix incompatible pieces.

## Motivation

A UI kit ships buttons and checkboxes that must match: light theme parts go
together, dark theme parts go together. Scattering `if theme == :dark` through
the app mixes light buttons with dark boxes. An abstract factory returns a
theme-consistent family from one call, and the app only talks to abstract
button and checkbox roles.

## Structure

```mermaid
flowchart LR
  App --> Factory[Theme Factory]
  Factory --> Light[Light Theme Factory]
  Factory --> Dark[Dark Theme Factory]
  Light --> LB[Light Button]
  Light --> LC[Light Checkbox]
  Dark --> DB[Dark Button]
  Dark --> DC[Dark Checkbox]
```

- Abstract factory — creates button + checkbox without naming concrete kinds.
- Concrete factories — Light and Dark factories returning matching pairs.
- Abstract products — Button, Checkbox roles; concrete products fill each theme.

## Implementation in Elixir

**Step 1 — Name the roles as behaviours.** Products and the factory itself
become behaviours so the compiler checks every concrete module.

```elixir
defmodule Button do
  @callback render() :: String.t()
end

defmodule Checkbox do
  @callback render() :: String.t()
end

defmodule ThemeFactory do
  @callback name() :: atom()
  @callback button() :: module()
  @callback checkbox() :: module()
end
```

**Step 2 — Concrete products and factories.** Each product is a module (often
wrapping a struct when it carries state). Each factory returns *modules*, not
instances, keeping creation cheap and lazy.

```elixir
defmodule LightButton do
  @behaviour Button
  def render, do: "[Abstract-Factory] Light: button rendered"
end

defmodule LightCheckbox do
  @behaviour Checkbox
  def render, do: "[Abstract-Factory] Light: checkbox rendered"
end

defmodule LightFactory do
  @behaviour ThemeFactory
  def name, do: :light
  def button, do: LightButton
  def checkbox, do: LightCheckbox
end
```

**Step 3 — Choose dispatch.**

- *Plain module argument* (preferred for tests): `render(LightFactory)` — the
  factory is data you can swap.
- *Registry lookup*: a map or ETS table from `:theme -> factory module` when
  selection happens at runtime from config.
- *Function seam*: pass `fn theme -> factory_module end` when the factory must
  vary per call (e.g. per tenant).

**Step 4 — Validate the family before side effects.** An abstract factory
cannot make distributed provisioning atomic. Check that every product reports
the same theme/region *before* any remote call.

```elixir
def validate!(factory) do
  theme = factory.name()
  if factory.button().theme() != theme or factory.checkbox().theme() != theme do
    raise "mixed family for #{theme}"
  end
  :ok
end
```

**Step 5 — Lifecycle and concurrency.**

- Factories are stateless modules by default — no process needed.
- If you cache created families, store them in an `Agent` or `:ets` table owned
  by a supervisor; never in a module attribute that is rebuilt per node without
  coordination.
- Idempotency: key cached bundles by `{tenant, theme, version}` so retries
  adopt existing resources instead of duplicating them.

**Step 6 — Testing.** Because factories are modules implementing a behaviour,
you can pass a stub module in tests; with `Mox`, define `mock(ThemeFactory)`
and inject it. Test the *family invariant*, not individual products.

## Consequences

- Benefit: theme consistency by construction; swapping themes swaps one factory.
- Cost: adding a new product kind (e.g., slider) touches every factory.

## When to Use / When Not to Use

Use when:
- Several related parts must vary together as a family.

Avoid when:
- Only one product kind exists or families never change together.

## Examples

- `examples/elixir/abstract-factory/`
- `examples/dart/abstract-factory/`
- `examples/go/abstract-factory/`
- `examples/rust/abstract-factory/`

Expected outcome: rendering light then dark prints a matched button + checkbox
line per theme.

## Exercise

Add a high-contrast factory producing its own button + checkbox without editing
client render code.

## Self-check

- What breaks if you mix factories? <details><summary>Answer</summary>Theme mismatch — a light button with a dark checkbox — which the pattern prevents by sourcing both from one factory.</details>
- How is this different from Builder? <details><summary>Answer</summary>Factory delivers a ready family at once; Builder assembles one complex thing step by step.</details>

## Depth

### Basic Recap

Abstract Factory creates a compatible family of products without exposing their
concrete classes to the client. One factory supplies related objects, such as a
queue, storage bucket, and network policy for the same platform. The client
depends on the family interfaces and avoids mixing implementations that cannot
work together. This is broader than Factory Method: the central guarantee is
consistency across several created products.

### Complex Scenario

A deployment service provisions an isolated environment for each customer. A
cloud-specific factory creates the network, message queue, and artifact store,
and an environment planner wires them into one topology. Selecting each resource
independently could pair a private network from one provider with credentials or
endpoints from another. The factory should return a validated bundle whose
region, encryption policy, and identity model agree.

**Edge cases**

- **Partial failure:** The network may exist when queue creation fails; the
  planner needs a provisioning journal and cleanup policy rather than treating
  factory return as an atomic transaction.
- **Retries:** Re-running creation must reuse environment-scoped names and
  idempotency tokens so it adopts existing resources instead of duplicating
  them.
- **Concurrency:** Two planners must not independently initialize a shared
  factory cache and publish half-initialized client bundles to other threads.

Family validation belongs before any remote calls where possible, because an
abstract factory cannot make distributed provisioning atomic.

**BEAM notes**

- Run provisioning steps with `Task.async_stream/3` and a bounded
  `max_concurrency`; collect with `Enum.reduce_while/3` so the first failure
  stops the stream, then cancel remaining tasks via the task supervisor.
- Keep the provisioning journal in an explicit struct passed through the call
  chain (or an Ecto transaction); never in process-global state.
- Store immutable factory lookup tables in `:persistent_term`; use `:ets` (with
  `:public`/`:protected` access) only for mutable caches, and key entries by
  `{tenant, theme, version}` for idempotent retries.
- Bundle structs may hold large specs; because sub-binaries and maps are views,
  copy explicitly (`:binary.copy/2`) before caching long-lived bundles
  to avoid pinning the original allocation.

**Sketch** (illustrative pseudocode, not runnable):

```text
EnvironmentPlanner.provision(request):
    factory = factories.for(request.platform, request.region)
    plan = factory.describeFamily(request.environmentKey)
    validateCompatibility(plan)

    journal = ProvisioningJournal.open(request.environmentKey)
    network = factory.createNetwork(plan, journal)
    queue = factory.createQueue(plan, journal)
    store = factory.createArtifactStore(plan, journal)

    bind(network, queue, store, journal)
    return Environment(network, queue, store, journal)
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** A factory returns unrelated utilities, or callers routinely
  combine products from different factories and patch incompatibilities with
  conditionals. Another symptom is one implementation and one product, where a
  whole family abstraction merely mirrors constructors.
- **Review signal:** Watch for provider names appearing in client branches,
  cross-family casts, and configuration tests that only check individual
  objects rather than their compatibility. Provisioning logs containing repeated
  resource names after retries indicate that the factory is hiding construction
  but not preserving environment identity.

## Elixir Example

Run with: `elixir main.exs` (single file, no dependencies)

```elixir
# Roles: behaviours are the abstract products/factory.
defmodule Button do
  @callback render() :: String.t()
end

defmodule Checkbox do
  @callback render() :: String.t()
end

defmodule ThemeFactory do
  @callback name() :: atom()
  @callback button() :: module()
  @callback checkbox() :: module()
end

# Concrete products.
defmodule LightButton do
  @behaviour Button
  def render, do: "[Abstract-Factory] Light: button rendered"
  def theme, do: :light
end

defmodule LightCheckbox do
  @behaviour Checkbox
  def render, do: "[Abstract-Factory] Light: checkbox rendered"
  def theme, do: :light
end

defmodule DarkButton do
  @behaviour Button
  def render, do: "[Abstract-Factory] Dark: button rendered"
  def theme, do: :dark
end

defmodule DarkCheckbox do
  @behaviour Checkbox
  def render, do: "[Abstract-Factory] Dark: checkbox rendered"
  def theme, do: :dark
end

defmodule HighContrastButton do
  @behaviour Button
  def render, do: "[Abstract-Factory] HighContrast: button rendered"
  def theme, do: :high_contrast
end

defmodule HighContrastCheckbox do
  @behaviour Checkbox
  def render, do: "[Abstract-Factory] HighContrast: checkbox rendered"
  def theme, do: :high_contrast
end

# Concrete factories (one doorway per family).
defmodule LightFactory do
  @behaviour ThemeFactory
  def name, do: :light
  def button, do: LightButton
  def checkbox, do: LightCheckbox
end

defmodule DarkFactory do
  @behaviour ThemeFactory
  def name, do: :dark
  def button, do: DarkButton
  def checkbox, do: DarkCheckbox
end

defmodule HighContrastFactory do
  @behaviour ThemeFactory
  def name, do: :high_contrast
  def button, do: HighContrastButton
  def checkbox, do: HighContrastCheckbox
end

# Registry: runtime selection from config.
defmodule FactoryRegistry do
  @factories %{
    light: LightFactory,
    dark: DarkFactory,
    high_contrast: HighContrastFactory
  }

  def fetch(theme), do: Map.fetch(@factories, theme)
end

# Client: depends only on the abstract factory + product roles.
defmodule Renderer do
  def render_family(factory) do
    validate_family!(factory)
    [factory.button().render(), factory.checkbox().render()]
  end

  defp validate_family!(factory) do
    theme = factory.name()
    if factory.button().theme() != theme or factory.checkbox().theme() != theme do
      raise "mixed family: #{theme}"
    end
  end
end

# Demo: swap the whole family by changing one atom.
for theme <- [:light, :dark, :high_contrast] do
  {:ok, factory} = FactoryRegistry.fetch(theme)
  Renderer.render_family(factory) |> Enum.each(&IO.puts/1)
end
```

## Checkpoint

1. Why does an abstract factory return *modules* (or factory functions) instead
   of fully built instances in idiomatic Elixir?
2. Where would you store a shared factory cache so two processes cannot publish
   a half-initialized bundle?
3. What invariant must hold across every product returned by one factory call?
4. How do you select a factory at runtime from configuration without `case`
   scattered in client code?
5. What is the difference between a behaviour and a protocol, and which fits an
   abstract factory?
6. How do retries avoid duplicating resources created by a factory?

<details><summary>Answers</summary>

1. Modules are cheap, immutable values; returning them keeps creation lazy and
   avoids coupling the client to constructors. Instances are built only when the
   client calls the product.
2. In an `Agent` or `:ets` table owned by a supervisor, keyed by
   `{tenant, theme, version}`; never in a module attribute shared across nodes.
3. Every product must belong to the same family (same theme/region/identity
   model) — consistency by construction.
4. A registry map/ETS from key to factory module; the client calls
   `Registry.fetch(key)` and uses the returned module.
5. A behaviour is a contract implemented by a module; a protocol dispatches on
   the *type* of a value. Factories vary by module, so behaviours fit.
6. Reuse environment-scoped names and idempotency tokens so creation adopts
   existing resources instead of creating duplicates.
</details>

## Explore More

- [Behaviours](https://hexdocs.pm/elixir/typespecs-and-behaviours.html) —
  `@callback` and `@behaviour` reference.
- [Mox](https://hexdocs.pm/mox) — mock behaviours in tests.
- Exercise idea: add a `:system` theme whose button and checkbox render with
  OS-native labels, and prove the client code is unchanged.
- Exercise idea: move the registry into an `Agent` and add a concurrent test
  that two processes resolve the same theme to the same module.

**Next:** [Chapter 32 — Design Pattern: Builder](32-builder.md)

*[Back to table of contents](../README.md)*
