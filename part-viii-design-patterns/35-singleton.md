# Chapter 35 — Design Pattern: Singleton

## Intent

Ensure one shared instance owns a resource and give every caller the same access point to it.

## Motivation

An app writes audit events to a single log file. If each module opens its own
writer, entries interleave, handles leak, and rotation breaks. A single
coordinator that opens the file once and serializes writes removes that drift,
but it only helps if every caller truly reaches the same coordinator.

## Structure

```mermaid
flowchart LR
  CallerA --> GetInstance[Get Instance]
  CallerB --> GetInstance
  GetInstance --> Sole[The One Instance]
  Sole --> Resource[(Shared Resource)]
```

- Client callers — request the instance instead of building their own.
- Get Instance — single access point that creates once and returns the same handle.
- The One Instance — holds shared state and guards it.
- Shared Resource — file, registry, or connection pool behind the instance.

Adaptation note: in Elixir prefer a named GenServer or application config over
a Java-style static holder; the lesson is single ownership, not a keyword.

## Implementation in Elixir

Implement single ownership as a supervised, named process rather than a static
field. The process registry on the BEAM does the "create once" work for you.

1. **Define the state holder.** Use a GenServer (or Agent for trivial state) with
   an `init/1` that opens the shared resource and fails loudly if it cannot.
2. **Register by name.** Start with `name: __MODULE__` (or a passed name) so every
   caller reaches the same process without holding a PID.
3. **Implement `ensure_started/0`.** Handle both `{:ok, pid}` and
   `{:error, {:already_started, pid}}`; return the PID either way.
4. **Expose a small API module.** Public functions call the registered process;
   never let callers store or pass PIDs for the singleton.
5. **Supervise it.** Add it to the application tree with `restart: :permanent`
   so a crash restarts the coordinator and reopens the resource.
6. **Make scope explicit.** Document whether "one" means per node, per
   application, per tenant, or per test; a process singleton is not distributed.
7. **Keep tests isolated.** Start an instance under a unique name with
   `start_supervised/1` or inject a fake; never reset production state from
   tests.
8. **Handle restarts in clients.** Call by registered name, not cached PID, so a
   restarted singleton is picked up automatically; cached PIDs become stale.

## Consequences

- Benefit: one place controls lifecycle, cleanup, and ordering of a shared resource.
- Cost: global reach hides dependencies, complicates tests, and invites overuse for things that should be passed explicitly.

## When to Use / When Not to Use

Use when:
- Exactly one coordinator must exist (log writer, ID allocator, device handle).

Avoid when:
- Callers could receive the dependency directly, tests need isolation, or lifetime differs per request.

## Examples

- `examples/elixir/singleton/`
- `examples/dart/singleton/`
- `examples/go/singleton/`
- `examples/rust/singleton/`

Expected outcome: two requests for the instance return the same identity and one write counter reaches 2.

## Exercise

Add a `reset` operation that clears the counter. Decide who may call it and document why it stays test-only.

## Self-check

- How do you prove two callers share one instance? <details><summary>Answer</summary>Compare identity (same pid, same object hash, pointer equality, or `Once` address) and observe shared counter.</details>
- Why is Singleton risky in tests? <details><summary>Answer</summary>Shared mutable state leaks between tests unless reset or injected.</details>
- What is the Elixir-idiomatic alternative? <details><summary>Answer</summary>A named GenServer or supervised process registered once, not a static field.</details>

## Depth

### Basic Recap

Singleton guarantees that one instance of a type exists within a defined scope
and provides a common access point to it. It centralizes lifecycle and
coordination for a resource whose independent copies would be incorrect. Its
value comes from single ownership, not from making every dependency globally
reachable. In practice, dependency injection, a process registry, or application
composition can express the same constraint more explicitly.

### Complex Scenario

An API gateway needs one process-wide token-bucket registry so all request
handlers enforce the same per-client limits. Handlers may arrive on many worker
threads, and creating a separate registry for each worker would multiply the
allowed traffic. A singleton coordinator owns bucket creation, clock access, and
cleanup, while the gateway's composition root installs it during startup. Tests
receive an explicitly scoped registry instead of resetting hidden production
state.

**Edge cases**

- **Concurrency:** Lazy initialization must publish exactly one fully initialized
  coordinator; token updates also need atomicity, because single construction
  alone does not make the instance's methods thread-safe.
- **Memory pressure:** Unlimited client keys grow buckets forever, so ownership
  includes expiry and capacity policy rather than merely shared access.
- **Partial failure:** If clock or persistent snapshot initialization fails,
  callers must not receive a partially usable singleton that later fails in
  unpredictable places.
- **BEAM registration:** A registered name is unique per node, not per cluster;
  for a distributed singleton use `:global` or leader election, and expect
  split-brain handling.
- **Restart semantics:** A supervised singleton gets a new PID after a crash;
  clients that cached the old PID see `:noproc`; calling by name avoids this.
- **ETS ownership:** An ETS table owned by the singleton dies with it unless you
  set an heir or move ownership during restart; plan for that in init.
- **Hot upgrades:** Module code updates apply on the next call, but process state
  persists; keep state serializable and version it.

Define what "one" means: per process, per tenant, per test, or per cluster. A
process singleton cannot by itself enforce a distributed rate limit.

**Sketch** (illustrative pseudocode, not runnable):

```text
Gateway.start(config):
    registry = RateLimitRegistry.initializeOnce(
        clock = config.clock,
        snapshot = loadSnapshotOrFail(config.snapshot),
        eviction = config.bucketEviction
    )
    router = Router(rateLimits = registry)
    return Gateway(router)

Router.handle(request):
    decision = rateLimits.take(request.clientKey, request.cost)
    if decision.allowed:
        return upstream(request)
    return tooManyRequests(decision.retryAfter)
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** Singleton becomes a service locator for configuration,
  repositories, loggers, and business services simply to avoid passing
  arguments. Tests then depend on execution order, and request code conceals its
  real collaborators behind static access.
- **Review signal:** Watch for global `reset` helpers in production paths,
  constructors replaced by static lookups, and mutable singleton fields without
  synchronization or eviction. A class called a singleton whose lifecycle is
  actually managed by a container should usually be injected as a normal scoped
  dependency instead.

## Elixir Example

Run with: `elixir 35-singleton.exs` (single file, no deps)

```elixir
# Singleton: one shared Agent owns the counter.
# Get Instance = AuditLog.ensure_started/0 returns the same pid.
# The One Instance = named Agent; Shared Resource = counter state.
defmodule AuditLog do
  def ensure_started do
    case Agent.start_link(fn -> %{writes: 0} end, name: __MODULE__) do
      {:ok, pid} -> pid
      {:error, {:already_started, pid}} -> pid
    end
  end

  def write(_msg) do
    Agent.update(__MODULE__, fn s -> %{s | writes: s.writes + 1} end)
  end

  def count do
    Agent.get(__MODULE__, & &1.writes)
  end

  # Test-only: reset the counter. Do not call from production paths.
  def reset do
    Agent.update(__MODULE__, fn _ -> %{writes: 0} end)
  end
end

a = AuditLog.ensure_started()
b = AuditLog.ensure_started()
AuditLog.write("boot")
AuditLog.write("ready")
IO.puts("[Singleton] same instance: #{a == b} (#{inspect(a)})")
IO.puts("[Singleton] write count: #{AuditLog.count()}")
```

## Checkpoint

1. What does `ensure_started/0` return when the process already exists?
2. Why should callers use the registered name instead of a cached PID?
3. How is a singleton different across nodes on the BEAM?
4. What happens to an ETS table owned by a singleton that crashes?
5. Why is `reset/0` dangerous outside tests?

<details><summary>Answers</summary>

1. The existing PID, extracted from `{:error, {:already_started, pid}}`.
2. A cached PID goes stale after a restart; the name always resolves to the
   current process.
3. Registration is per node; a process singleton does not span nodes without
   `:global` or leader election.
4. It is lost unless an heir or transfer is configured; restart must rebuild
   it.
5. It mutates shared production state and makes tests order-dependent; keep it
   test-only or inject a scoped instance.

</details>

## Explore More

- [Agent](https://hexdocs.pm/elixir/Agent.html) — simple stateful processes
- [GenServer](https://hexdocs.pm/elixir/GenServer.html) — full lifecycle control
- [Supervisor](https://hexdocs.pm/elixir/Supervisor.html) — restart strategies
- `:global` — distributed
  registration
- Exercise idea: wrap the counter in a supervised GenServer and verify it
  restarts with zeroed state after a crash
- Exercise idea: make the registry per-tenant by keying an Agent's state by
  tenant id and discuss when that stops being a singleton

**Next:** [Chapter 36 — Design Pattern: Adapter](36-adapter.md) — translating one
interface to another without touching either side.

*[Back to table of contents](../README.md)*
