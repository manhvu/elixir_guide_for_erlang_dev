# Chapter 6 — The Process Toolbox You Don't Have to Build

Everything in this chapter is something you could write in Erlang tomorrow:
`spawn` + `receive`, a `gen_server` with `handle_call`, a `supervisor` with
child specs. Elixir simply ships the common shapes as thin, tested wrappers —
so your first design question is not *"how do I build a message loop?"* but
*"which shape fits this state and this failure boundary?"*

> **From Erlang you know:** `gen_server`, `gen_statem`, `supervisor`, links,
> monitors, `application` callbacks. Nothing here changes those semantics.
> `Agent` is a `gen_server` with its API compressed to three calls; `Task` is
> `spawn_monitor` plus a result message; `Registry` is a named ETS table with
> automatic cleanup; `Application` is the `application` behaviour with a
> conventional supervision-tree root. If you already know when to reach for
> each OTP behaviour, this chapter is mostly a name-to-shape map.

The payoff is less code at the boundary — and, more importantly, less code
you have to get right around linking, timeouts, and restarts.

```mermaid
flowchart TD
    APP["Application.start/2<br/>the root"] --> SUP["Supervisor<br/>child specs + restart strategy"]
    SUP --> GEN["GenServer / Agent<br/>long-lived state"]
    SUP --> TSUP["Task.Supervisor<br/>short-lived work"]
    SUP --> DSUP["DynamicSupervisor<br/>children at runtime"]
    REG["Registry<br/>name → pid"] -.->|"via tuple"| GEN
    TSUP --> T["Task<br/>fire-and-collect"]
    CALLER["caller process"] -->|"Task.async: linked!"| T
    ETS["ETS (Ch 23)<br/>read-heavy shared data"] -.- GEN
```

## The map

| Module | What it gives you | Erlang equivalent you'd write |
|--------|-------------------|-------------------------------|
| `Agent` | minimal state-holding process | `gen_server` with one `handle_call` for state |
| `Task` | one-shot async computation + await | `spawn_monitor` + result message + receive |
| `Task.Supervisor` | supervised tasks (restart policy, safe linking) | custom simple-one-for-one supervisor for workers |
| `GenServer` | generic client/server | `gen_server` itself |
| `Supervisor` | child specs & restart strategies | `supervisor` |
| `DynamicSupervisor` | children started/stopped at runtime | `supervisor` + `start_child` plumbing |
| `Registry` | key → process lookup, local names | gproc-style registry (ETS + monitors) |
| `Application` | start/stop/config lifecycle | `application` callback module |

Canonical homes for the deep dives: Ch23 (processes, ETS, `Registry`),
Ch24 (`GenServer`/`Agent`), Ch25 (`Supervisor`/`Task.Supervisor`/
`DynamicSupervisor`). This chapter is the *map*; those chapters are the
territory.

Reach for `Agent` for state-only, `Task` for fire-and-collect, `GenServer`
for multiple message kinds/timers; none replace ETS for read-heavy caches
(Ch23). A task is an *extension of the caller* — its failure is the caller's
failure unless you deliberately break the link. Servers and tasks are for
serialized access and lifecycle; ETS is for concurrent reads.

## 6.1 Agent — State Without a Server

An `Agent` is a process whose entire job is to hold one value. Its API is
`get/2`, `update/2`, `get_and_update/3`, `cast/2` and `stop/1`: no callback
module, no message tags, no `handle_*` clauses. Internally it is a
`gen_server`; externally it looks like a mutable variable that is safe
between processes.

The important function is `Agent.get_and_update/3`: the function you pass
runs *inside the agent process*, so the read, the computation, and the write
are one atomic step. Two separate calls — `Agent.get` followed by
`Agent.update` — are **not** atomic; another client can slip between them.
That is the same distinction in Erlang between doing the update in
`handle_call` and doing a `gen_server:call(get)` then `gen_server:cast(set)`.

Named wrapper pattern — keep the name and the access rules in one module:

```elixir
defmodule KV do
  def start_link(initial \\ %{}), do: Agent.start_link(fn -> initial end, name: __MODULE__)

  def get(key, default \\ nil), do: Agent.get(__MODULE__, &Map.get(&1, key, default))

  def put(key, value), do: Agent.update(__MODULE__, &Map.put(&1, key, value))

  def get_and_put(key, value) do
    Agent.get_and_update(__MODULE__, fn map ->
      {Map.get(map, key), Map.put(map, key, value)}
    end)
  end
end

{:ok, _} = KV.start_link()
KV.put(:a, 1)              #=> :ok
KV.get(:a)                 #=> 1
KV.get_and_put(:a, 2)      #=> 1   (the old value, swapped atomically)
KV.get(:a)                 #=> 2
```

`start_link/1` links the agent to its caller — under a supervisor the
supervisor becomes the parent and restarts it with a *fresh initial value*.
An agent is the wrong tool for a hot shared cache (every read copies the
whole value through a message); use ETS for that (Ch23).

## 6.2 Task — The Failure Matrix

`Task.async/1` is `spawn_monitor` with a contract: a result message will
arrive, and `Task.await/2` waits for it (5 s by default). Because the task
is **linked** to the caller, its failure *is* the caller's failure — by
design, so adding concurrency does not silently change failure semantics.
`Task.async_stream/3` applies the same idea to every element of a collection.

The failure matrix is the part worth memorising:

| API | Linked to caller? | Task crashes | Caller on timeout |
|-----|-------------------|--------------|-------------------|
| `Task.async` + `Task.await` | yes | caller exits with the task's reason | caller exits `:timeout`; linked task dies too |
| `Task.Supervisor.async` + `Task.await` | no (supervisor is parent) | caller still exits via `await` | caller exits; task keeps running unless you `shutdown` it |
| `Task.Supervisor.async_nolink` + `Task.yield`/`shutdown` | no | `{:exit, reason}` **as a value** | `yield` → `nil`; `shutdown` stops it |
| `Task.async_stream` | yes | caller exits unless it traps exits | default `on_timeout: :exit` |
| `Task.Supervisor.async_stream_nolink` | no | `{:exit, reason}` in the stream | `on_timeout: :kill_task` emits `{:exit, :timeout}` |

Verified consequences:

```elixir
task = Task.async(fn -> 6 * 7 end)
Task.await(task)   #=> 42

# A crash in a linked task kills its caller:
spawn_monitor(fn -> Task.async(fn -> raise "boom" end) |> Task.await() end)
# the monitor receives {:DOWN, _, :process, _, { %RuntimeError{message: "boom"}, _}}

# Supervised, unlinked: failure becomes a value; caller survives.
{:ok, sup} = Task.Supervisor.start_link()
task = Task.Supervisor.async_nolink(sup, fn -> raise "boom" end)
Task.yield(task)   #=> {:exit, { %RuntimeError{message: "boom"}, [...]}}
Process.alive?(self())  #=> true
```

`Task.yield/2` is the non-destructive check: `{:ok, value}`, `nil` (still
running), or `{:exit, reason}`. The idiomatic "give it a deadline, then stop
it" chain is `Task.yield(task, timeout) || Task.shutdown(task)` — verified
return for a still-running task is `nil`, and `shutdown/2` returns
`{:ok, value}`, `{:exit, reason}`, or `nil`.

`Task.async_stream/3` details that bite people:

```elixir
# Linked: a failing element kills THIS process unless exits are trapped.
Process.flag(:trap_exit, true)
1..5
|> Task.async_stream(fn n -> if n == 3, do: raise("boom"), else: n * 10 end)
|> Enum.to_list()
#=> [ok: 10, ok: 20, {:exit, { %RuntimeError{message: "boom"}, [...]}}, ok: 40, ok: 50]

# Or keep the caller untrapped and start tasks under a supervisor:
Task.Supervisor.async_stream_nolink(sup, 1..5, fn n ->
  if n == 3, do: raise("boom"), else: n * 10
end)
|> Enum.to_list()
#=> [ok: 10, ok: 20, {:exit, { %RuntimeError{message: "boom"}, [...]}}, ok: 40, ok: 50]

# Default on_timeout is :exit; :kill_task turns it into a stream value.
1..3
|> Task.async_stream(fn _ -> Process.sleep(500) end, timeout: 30, on_timeout: :kill_task)
|> Enum.to_list()
#=> [exit: :timeout, exit: :timeout, exit: :timeout]
```

`max_concurrency: 4` (default `System.schedulers_online/0`) bounds how many
tasks run **simultaneously** — a parallelism bound. It does **not** rate
limit (requests per second, §29.4) and does not cap total work submitted.
It also means `Enum.take(stream, 10)` can start more than 10 tasks: a batch
of up to `max_concurrency` items is in flight before the first results
arrive. Use `Stream.take(10)` *before* `Task.async_stream` when you need an
exact count. `ordered: false` avoids buffering when only side effects
matter; `timeout:` is per task, not per stream.

Last rule for OTP code: never block a `GenServer` callback in
`Task.await/2`. Start the task with `Task.Supervisor.async_nolink/3` and
match `{ref, result}` / `{:DOWN, ref, ...}` in `handle_info/2` (Ch24).

## 6.3 Task.Supervisor — Tasks With a Parent

A `Task.Supervisor` is a specialised supervisor for short-lived work. Put it
in the tree once — `{Task.Supervisor, name: MyApp.TaskSupervisor}` — and let
callers start tasks through it. You get supervision visibility (`which_children`),
controlled shutdown, and the choice of linked or unlinked tasks. Its children
default to `restart: :temporary`: a crashed task is *not* restarted, because
re-running a one-shot side effect is often wrong.

Three modes, three names:

```elixir
# 1. Fire-and-forget: no result, no link to the caller.
Task.Supervisor.start_child(MyApp.TaskSupervisor, fn -> Logger.info("done") end)

# 2. Collect with caller-fails semantics.
MyApp.TaskSupervisor
|> Task.Supervisor.async(fn -> fetch(url) end)
|> Task.await()

# 3. Collect with failure-as-value semantics (safe inside a GenServer).
task = Task.Supervisor.async_nolink(MyApp.TaskSupervisor, fetcher, :call, [url])
case Task.yield(task, 2_000) || Task.shutdown(task) do
  {:ok, result} -> {:ok, result}
  {:exit, reason} -> {:error, reason}
  nil -> {:error, :timeout}
end
```

Mode 3 is the default choice for request handling: one bad fetch becomes an
`{:error, _}` tuple, not a crashed process. Note that starting a task via a
supervisor changes its `$ancestors` to the supervisor, while `$callers`
still records who requested it — that is why crash logs name both.

## 6.4 GenServer — When Messages Have Shapes

`GenServer` is the one you already know: `use GenServer` declares the
behaviour (Ch05 §5.1), injects `child_spec/1`, and supplies default
callbacks; `@impl` on each callback keeps signatures honest. Use it when the
process understands **several kinds of messages**, needs timeouts, or must
own a lifecycle that outlives one call.

```elixir
defmodule Counter do
  use GenServer

  def start_link(initial \\ 0, opts \\ []), do: GenServer.start_link(__MODULE__, initial, opts)

  def value(server), do: GenServer.call(server, :value)      # synchronous
  def increment(server), do: GenServer.cast(server, :increment)  # fire-and-forget

  @impl true
  def init(initial), do: {:ok, initial}

  @impl true
  def handle_call(:value, _from, state), do: {:reply, state, state}

  @impl true
  def handle_cast(:increment, state), do: {:noreply, state + 1}

  @impl true
  def handle_info(:reset, _state), do: {:noreply, 0}
end

{:ok, pid} = Counter.start_link(10)
Counter.value(pid)       #=> 10
Counter.increment(pid)   #=> :ok
Counter.value(pid)       #=> 11
send(pid, :reset)        # raw message → handle_info/2
Counter.value(pid)       #=> 0

Counter.child_spec(0)
#=> %{id: Counter, start: {Counter, :start_link, [0]}}
```

`call/2` waits for a reply and exits the caller on timeout or server death;
at a system boundary catch that with `catch :exit, _ -> ...`. `cast/2` has no
back-pressure and no reply. `handle_info/2` is where raw messages, task
replies and `:DOWN` notifications land. If all you have is one piece of
state and one operation, an `Agent` says it in fewer lines.

## 6.5 Supervisor — Restart Is a Policy, Not Code

`Supervisor` turns "who restarts whom" into data: a list of child specs plus
a strategy. No process should be started without a parent in a real system —
the supervisor owns restart intensity (`max_restarts` in `max_seconds`,
defaults 3 in 5), shutdown timeouts, and ordered startup.

```elixir
{:ok, sup} = Supervisor.start_link([{Counter, 5}], strategy: :one_for_one)

[{_, child, _, _}] = Supervisor.which_children(sup)
Counter.value(child)          #=> 5
Supervisor.count_children(sup)
#=> %{active: 1, workers: 1, supervisors: 0, specs: 1}

Process.exit(child, :kill)
# Supervisor starts a replacement — with the fresh initial value, not the old state:
[{_, child2, _, _}] = Supervisor.which_children(sup)
Counter.value(child2)         #=> 5
```

`{Counter, 5}` means "call `Counter.child_spec(5)`" — the map `use GenServer`
generated in §6.4. You can also write the map yourself, override `:id`,
`:restart` (`:permanent`, `:transient`, `:temporary`) or `:shutdown`, or nest
supervisors. Strategies: `:one_for_one` (independent children),
`:rest_for_one` (later children depend on earlier ones), `:one_for_all`
(tightly coupled peers). Restart wipes in-memory state: keep durable state
in ETS/DB and treat the child spec's argument as the seed. Ch25 covers
intensity, shutdown handshakes and nested trees.

## 6.6 Registry — Names That Follow the Process

A `Registry` is a local, ETS-backed name → pid table with automatic cleanup:
each registered process is monitored, so its entries vanish when it dies.
It replaces the ad-hoc "register a name, monitor it, unregister on `:DOWN`"
code you would write around `gproc` in Erlang.

```elixir
{:ok, _} = Registry.start_link(keys: :unique, name: Sample.Registry)

name = {:via, Registry, {Sample.Registry, "counter-1"}}
{:ok, pid} = GenServer.start_link(Counter, 7, name: name)
GenServer.call(name, :value)                 #=> 7   (via tuple works as a name)
Registry.lookup(Sample.Registry, "counter-1") #=> [{pid, nil}]

Registry.register(Sample.Registry, :metrics, %{host: "a"})
Registry.lookup(Sample.Registry, :metrics)    #=> [{self(), %{host: "a"}}]

GenServer.stop(name)                          #=> :ok
Registry.lookup(Sample.Registry, "counter-1") #=> []   (entry removed on death)
```

`keys: :unique` gives one owner per key (`Registry.register` fails for a
duplicate); `keys: :duplicate` allows many. The `{:via, Registry, {reg, key}}`
tuple is accepted anywhere a process name is — `GenServer`, `Agent`,
`GenStage` — so callers use a stable business key instead of a pid.
`Registry.dispatch/3` fans a message out to every process registered under a
key. For cross-node naming this is *not* a distributed registry; use
`:global`, Horde or libcluster patterns (Ch23).

## 6.7 Application — The Root of the Tree

`Application` is the `application` behaviour with a convention: `start/2`
builds the top supervision tree and `stop/1` tears it down. Mix reads the
`mod:` option from `mix.exs` and calls `start/2` when the app boots; in
production, releases start applications in dependency order (Ch10).

```elixir
defmodule Sample.App do
  use Application

  @impl true
  def start(_type, _args) do
    children = [
      {Registry, keys: :unique, name: Sample.Registry},
      {Task.Supervisor, name: Sample.TaskSupervisor},
      {Counter, 0}
    ]
    Supervisor.start_link(children, strategy: :one_for_one, name: Sample.App.Sup)
  end

  @impl true
  def stop(_state), do: :ok
end
```

Config lives in the application environment: `Application.get_env(:sample_app, :timeout)`,
`Application.fetch_env/2` (`{:ok, v} | :error`), `Application.put_env/3`
for tests, `Application.compile_env/3` for values fixed at build time.
Remember the rule from Ch03/Ch10: library code reads config at *runtime*;
only application code may bake values in at compile time. `Application.ensure_all_started/1`
starts an app and its dependencies when you need one from a script or test.

## 6.8 DynamicSupervisor — Children at Runtime

A `DynamicSupervisor` is a supervisor whose children are decided at runtime
(started one job at a time, stopped when finished). It uses `:one_for_one`
only, and is the standard parent for per-request/per-connection workers:

```elixir
{:ok, _} = DynamicSupervisor.start_link(name: Sample.DynSup)

DynamicSupervisor.start_child(Sample.DynSup, {Agent, fn -> :dyn end})
#=> {:ok, pid}
DynamicSupervisor.count_children(Sample.DynSup)
#=> %{active: 1, workers: 1, supervisors: 0, specs: 1}
```

Pair it with a `Registry` when callers need to find a specific dynamic child:
register each child from its `init/1` with a `{:via, ...}` name; since the
registry and the dynamic supervisor depend on each other, group them in a
sub-supervisor with `strategy: :one_for_all` (Ch25).

## Which one?

| Need | Reach for |
|------|-----------|
| One value, one or two operations | `Agent` |
| Several message kinds, timers, lifecycle | `GenServer` |
| Run one computation now and collect it | `Task.async` + `await` |
| Run it where failure is data | `Task.Supervisor.async_nolink` + `yield`/`shutdown` |
| Map work over a collection in parallel | `Task.async_stream` (linked) or `Task.Supervisor.async_stream_nolink` |
| Restart policy for fixed children | `Supervisor` |
| Children created per request/connection | `DynamicSupervisor` |
| Find a process by a business key | `Registry` |
| Boot/shutdown/config of the whole app | `Application` |
| Many concurrent readers of shared data | ETS (Ch23), not a process |

Escalate only as far as the variability demands: a plain `fun` first, a
`Task` for concurrency, a `GenServer`/`Agent` when state must be
serialised, a supervisor when that state must survive crashes.

## Explore More

- [Agent docs](https://hexdocs.pm/elixir/Agent.html) — `get_and_update/3`
  and the named-wrapper pattern used above
- [Task docs](https://hexdocs.pm/elixir/Task.html) — read the "Async and
  await" and "Tasks are processes" sections; the linking rule is the whole
  failure matrix
- [Task.Supervisor docs](https://hexdocs.pm/elixir/Task.Supervisor.html) —
  `async/3`, `async_nolink/3`, `start_child/2` and shutdown on app stop
- [Registry docs](https://hexdocs.pm/elixir/Registry.html) — `keys:` modes,
  `dispatch/3`, and `via` tuples
- [Supervisor docs](https://hexdocs.pm/elixir/Supervisor.html) — child spec
  shape, strategies, restart intensity
- Exercise: reproduce the failure matrix above in `iex` — a crashing
  `Task.async`, an `await` timeout, and an `async_nolink` + `yield` — and
  observe who dies in each case
- Exercise: add a crashing element to a `Task.async_stream` pipeline; first
  watch the caller die, then rerun with `Process.flag(:trap_exit, true)` and
  with `Task.Supervisor.async_stream_nolink/4`

## Checkpoint

1. Which `Agent` function makes "read and replace state" a single atomic step,
   and why are two separate calls *not* equivalent?
2. In `Task.async_stream(..., max_concurrency: 4)`, what does the 4 bound —
   and what does it *not* bound?
3. Which task API turns a crash into `{:exit, reason}` without killing the
   caller, and what does `yield` return while the task is still running?
4. What does a supervisor give a killed `GenServer` child back: its old
   state or a fresh `init/1`?
5. What does a `{:via, Registry, {reg, key}}` tuple let a caller do?

<details><summary>Answers</summary>

1. `Agent.get_and_update/3` — the function runs inside the agent process, so
   no other client can interleave between reading and writing. `get` then
   `update` are two messages, and another client's message can land between.
2. It bounds tasks running *simultaneously* (parallelism). It does not rate
   limit requests per unit of time (§29.4), cap total work submitted, or
   guarantee `Enum.take/2` starts only that many tasks.
3. `Task.Supervisor.async_nolink/3` + `Task.yield/2` (then `Task.shutdown/2`
   for a deadline). `yield` returns `nil` while the task is still running,
   `{:ok, value}` on success, `{:exit, reason}` on failure.
4. A fresh state from `init/1` with the child spec's seed argument — in-memory
   state is lost. Durable state belongs in ETS or a database.
5. It is a process name: `GenServer.call(name, ...)` and friends resolve it
   through the registry, so callers need a stable key, not a pid. When the
   process dies the registry entry disappears automatically.
</details>

**Next:** [Chapter 7 — Metaprogramming & DSLs](../part-ii-language/07-metaprogramming-and-dsls.md)
