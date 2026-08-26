# Chapter 9 — Mix, Releases & Running OTP Apps

Chapter 03 gave you daily-driver Mix: `new`, `compile`, `test`, `format`.
This chapter goes one level deeper — how Mix actually orchestrates the
compiler you met in Ch 08, how `mix release` assembles a self-contained OTP
release, and how to operate a live node: foreground, daemonized, remoted
into, upgraded while running.

> **Why this matters:** everything here has an Erlang analogue — rebar3
> profiles ↔ Mix environments, `sys.config` ↔ `runtime.exs`, `systools` +
> `release_handler` ↔ `mix release` + `bin/app upgrade`. You are learning new
> names for machinery you already trust.

## 9.1 What Mix Actually Does

Mix is an orchestrator, not a compiler. When you run `mix compile`, it:

1. Loads and evaluates `mix.exs` (it is ordinary Elixir code)
2. Resolves and fetches dependencies declared in `deps/0`
3. Compiles dependencies first, your app last
4. Tracks per-file changes in manifests so only stale files recompile
5. Consolidates protocols (Ch 05) so dispatch stops being dynamic

```mermaid
flowchart TD
    A["mix compile"] --> B["Evaluate mix.exs"]
    B --> C["Resolve deps<br/>(Hex / git / path)"]
    C --> D["Compile dependencies<br/>_build/dev/lib/*.ez"]
    D --> E["Compile your app<br/>per-file manifest tracking"]
    E --> F["Consolidate protocols<br/>fast, static dispatch"]
    F --> G["_build/dev/lib/my_app/ebin/*.beam"]
```

Everything lands in `_build/<env>/` — the same shape as rebar3's `_build`,
including the per-profile split you already know.

| Task | rebar3 world | Mix world |
|------|--------------|-----------|
| Profiles | `{profiles, [...]}` in rebar.config | `Mix.env()` + `MIX_ENV` |
| Hooks | `{pre_hooks, ...}` | compiler options, custom compilers |
| Plugins | rebar3 plugins | Mix tasks published to Hex |
| Locking | `rebar.lock` | `mix.lock` |

> **From Erlang you know:** Mix evaluates `mix.exs` at every invocation —
> it is a program, not a config file. Anything you can express in Elixir,
> you can express in your build. That is Ch 06's metaprogramming paying off
> in your tooling.

## 9.2 Environments: `MIX_ENV`

Three environments, each a separate build universe:

| Env | Selected by | Used for | Config loaded |
|-----|-------------|----------|---------------|
| `:dev` | default | everyday compile, `iex -S mix` | `config/config.exs` |
| `:test` | `mix test` automatically | ExUnit runs | `config/test.exs` |
| `:prod` | `MIX_ENV=prod ...` | releases | `config/prod.exs` + `runtime.exs` |

```mermaid
flowchart LR
    CMD["your command"] --> Q{"MIX_ENV?"}
    Q -->|"unset"| DEV[":dev<br/>_build/dev"]
    Q -->|"mix test"| TST[":test<br/>_build/test"]
    Q -->|"MIX_ENV=prod"| PRD[":prod<br/>_build/prod"]
    DEV --> CFG["config/config.exs"]
    TST --> CFG2["config/test.exs"]
    PRD --> CFG3["config/prod.exs<br/>+ runtime.exs"]
```

Each environment compiles into its own `_build/<env>` tree — switching envs
never pollutes another build. `start_permanent: Mix.env() == :prod` in the
generated `mix.exs` is why dev nodes exit when the supervision tree stops
but prod nodes treat shutdown as fatal.

### MIX_ENV Mechanics Worth Knowing

- `MIX_ENV` selects the environment for **that command only** — no
  persisted state exists. `mix compile && mix release` builds the second
  artifact unless you repeat the prefix on both commands.
- Dependencies compile **per environment**: `_build/dev/lib/jason` and
  `_build/prod/lib/jason` are separate artifacts, which is why switching
  envs recompiles dependencies the first time.
- `Mix.env()` is build-time-only — valid in `mix.exs`, config files, and
  module-attribute positions, never in code that ships.
- Dev conveniences gate exactly like rebar3 profiles: check your
  `def project` for what each env switches (`start_permanent`, compiler
  options, and friends).

```bash
$ mix compile                  # populates _build/dev/
$ MIX_ENV=prod mix compile     # populates _build/prod/
$ ls _build                    # isolated build universes
dev  prod
```

> `mix release` always selects `:prod` itself, regardless of ambient
> `MIX_ENV`. The real slip is elsewhere: a Docker layer running plain
> `mix deps.compile` *before* setting `MIX_ENV=prod` compiles everything
> twice and busts the cache.

## 9.3 Custom Tasks and Aliases

Mix tasks are just modules — behaviour + naming convention:

```elixir
# lib/mix/tasks/hello.greet.ex — file location matters for discoverability
defmodule Mix.Tasks.Hello.Greet do
  @shortdoc "Greets someone from the command line"

  @moduledoc """
  ## Usage

      mix hello.greet Ada
  """

  use Mix.Task

  @impl Mix.Task
  def run(args) do
    case args do
      [name] -> Mix.shell().info("Hello, #{name}!")
      _ -> Mix.raise("expected exactly one argument: mix hello.greet NAME")
    end
  end
end
```

```console
$ mix hello.great Ada     # typo → Mix suggests the closest task
** (Mix) The task "hello.great" could not be found. Did you mean "hello.greet"?

$ mix hello.greet Ada
Hello, Ada!
```

Notes worth adopting immediately:

- `@shortdoc` puts the task in `mix help` output — document every public task
- `@impl Mix.Task` catches signature mistakes at compile time (Ch 05 habit)
- `Mix.shell().info/1` instead of `IO.puts` so tests can capture output
- `@requirements ["app.config"]` (or `"app.start"`) makes a task depend on
  your application being configured/started before `run/1` fires

Aliases chain existing tasks declaratively inside `mix.exs`:

```elixir
defp aliases do
  [
    setup: ["deps.get", "compile"],
    check: ["format --check-formatted", "credo", "test"]
  ]
end
```

Now `mix setup` and `mix check` work like little shell scripts — no plugin
needed.

## 9.4 Configuration: Compile-Time vs Runtime

Elixir splits configuration along the question *"when is this value
evaluated?"* — and getting this right is the single biggest config lesson
coming from `sys.config`:

| File | Evaluated | Can call `System.get_env`? | Typical content |
|------|-----------|---------------------------|-----------------|
| `config/config.exs` | during `mix compile` | yes, but value is frozen into the build | framework defaults |
| `config/prod.exs` | during `mix compile` (prod) | same caveat | prod overrides |
| `config/runtime.exs` | every time the release boots | yes — this is its purpose | secrets, hosts, pool sizes |

```mermaid
flowchart LR
    subgraph CT["Compile time — frozen into .beam files"]
        CE["config.exs<br/>evaluates once per build"]
        CE --> BEAM["Application env baked in<br/>via compile_env"]
    end
    subgraph RT["Boot time — fresh every start"]
        RE["runtime.exs<br/>evaluates on every boot"]
        RE --> APPENV["Application.put_env<br/>before apps start"]
    end
    BUILD["mix release"] --> CT
    START["bin/app start"] --> RT
```

```elixir
# config/runtime.exs — evaluated at VM boot, every boot
import Config

if config_env() == :prod do
  config :hello, Hello.Repo,
    url: System.fetch_env!("DATABASE_URL"),
    pool_size: String.to_integer(System.get_env("POOL_SIZE") || "10")

  config :hello, port: String.to_integer(System.get_env("PORT") || "8080")
end
```

Reading values back follows one rule you should burn in:

```elixir
# Library code — read at RUNTIME so consumers can configure after compiling:
def timeout, do: Application.get_env(:my_lib, :timeout, 5_000)

# Your own application — compile-time read is fine, you control the build:
@port Application.compile_env!(:hello, :port)
```

A module attribute reading `Application.get_env/3` in a *library* silently
freezes the value at compile time — the classic "why is my config ignored"
bug. Libraries read lazily; applications may read eagerly.

> **From Erlang you know:** `runtime.exs` plays the role `sys.config` played
> — environment values applied before applications boot. `config.exs` is the
> extra convenience layer Erlang never had: defaults resolved at build time
> so the release ships self-contained.

### Tracing One Value Across All Four Layers

Follow `pool_size` from source to process:

| Stage | Where written | Evaluated | Value |
|-------|---------------|-----------|-------|
| Hard-coded default | in a module function | compile time | `10` |
| Build defaults | `config/config.exs` | once per build | `pool_size: 10` |
| Env override | `config/prod.exs` | merged over defaults | `pool_size: 20` |
| Runtime override | `config/runtime.exs` | every boot | from `POOL_SIZE` |

Later stages win. The first three are **frozen into the release**: Mix
evaluates them during assembly and writes the resulting terms into
`releases/<vsn>/sys.config`. Only the last stage runs on the target host —
which is why secrets belong exclusively there.

### runtime.exs Internals: The Config Provider

`runtime.exs` is not special-cased by the VM. Mix ships it as a **config
provider**: a module implementing the `Config.Provider` behaviour,
registered per release, executed by the boot script *after* the VM starts
but *before* applications load. That timing is exactly why it may read env
vars or probe network services — and why a failure there prevents boot
rather than surfacing mid-request.

Register additional providers for richer sources:

```elixir
# mix.exs — the releases key inside def project
[
  releases: [
    hello: [
      config_providers: [{MyApp.EnvFileProvider, "/etc/hello/env"}]
    ]
  ]
]
```

```elixir
# lib/my_app/env_file_provider.ex — evaluated on the target at boot
defmodule MyApp.EnvFileProvider do
  @behaviour Config.Provider

  @impl true
  def init(path), do: path

  @impl true
  def load(config, path) do
    vars =
      path
      |> File.read!()
      |> String.split("\n", trim: true)
      |> Map.new(fn kv ->
        [k, v] = String.split(kv, "=", parts: 2)
        {k, v}
      end)

    Config.Reader.merge(config,
      hello: [
        port: String.to_integer(vars["PORT"] || "4000"),
        secret_key_base: Map.fetch!(vars, "SECRET_KEY_BASE")
      ]
    )
  end
end
```

`init/1` runs at **build** time and its return value is serialized into
the release; `load/2` receives that value on the target and returns the
merged configuration. Whatever `Config.Reader.merge/2` can express lands
in application env before your supervision tree starts.

### Evaluation Order and Branching

Config files are **scripts evaluated top to bottom**: later `config`
calls override earlier keys, `import_config` splices another file inline
at that point, and `config_env()` branches per environment inside one
file:

```elixir
# config/config.exs — order is semantics:
import Config

config :hello, pool_size: 10          # base value

if config_env() == :test do           # branch inside one file
  config :hello, pool_size: 1
end

import_config "dev.secret.exs"        # spliced HERE — overrides above

config :hello, pool_size: 5           # would override even the secret
```

Two habits prevent most config confusion: keep `config.exs` free of
machine-specific values (they freeze into every build), and never
`import_config "runtime.exs"` from a build-time file — it would evaluate
at assembly time, defeating its purpose entirely.

## 9.5 How `mix release` Assembles a Release

One command turns `_build/prod` into a self-contained, bootable OTP release:

```mermaid
flowchart TD
    A["MIX_ENV=prod mix release"] --> B["Compile all deps + app<br/>in :prod"]
    B --> C["Gather ERTS<br/>(include_erts: true default)"]
    C --> D["Collect each dep as<br/>lib/name-vsn + ebin"]
    D --> E["Render templates<br/>rel/env.sh.eex · rel/vm.args.eex"]
    E --> F["Write boot scripts<br/>releases/vsn/start.boot + .rel"]
    F -->     G["Apply overlays<br/>(rel/overlays/**)"]
    G --> H["Assembled tree<br/>(add the :tar step to also<br/>emit name-vsn.tar.gz)"]
```

The generated tree — annotated against what rebar3's release gives you:

```text
_build/prod/rel/hello/
├── bin/
│   └── hello                  ← control script: start/console/rpc/upgrade...
├── erts-15.2/                 ← private copy of the VM — no system install needed
├── lib/
│   ├── hello-0.1.0/ebin/      ← your app, exactly an OTP app directory
│   ├── jason-1.4.4/ebin/
│   └── ...                    ← every dependency, vendored
├── releases/
│   ├── COOKIE                 ← distribution cookie (rotate via env var)
│   ├── start_erl.data         ← pairs ERTS version ↔ release version
│   └── 0.1.0/
│       ├── hello.rel          ← the .rel file you know from systools
│       ├── start.boot         ← compiled boot script
│       ├── sys.config         ← runtime.exs result, applied before boot
│       ├── env.sh             ← rendered from rel/env.sh.eex
│       └── vm.args            ← rendered from rel/vm.args.eex
└── tmp/ · tmp/log/            ← daemon scratch space + logs
```

By default `mix release` assembles this tree. Add the packaging step once in
`mix.exs` to also emit a deployable tarball:

```elixir
[releases: [hello: [steps: [:assemble, :tar]]]]
# → _build/prod/hello-0.1.0.tar.gz
```

Customize the two `.eex` templates and they are re-rendered on every build:

```bash
# rel/vm.args.eex — raw Erlang flags, exactly like a rebar3 vm.args
+P 1000000                       # max processes
+S 4:4                           # scheduler threads : schedulers online
-heart

# rel/env.sh.eex — sourced before the VM starts, set RELEASE_* here
case "$RELEASE_MODE" in
  daemon) export ELIXIR_ERL_OPTIONS="+MMscs 1024" ;;
esac
export RELEASE_DISTRIBUTION=name
export RELEASE_NODE="hello@$(hostname -s)"
```

### Overlays: Shipping Extra Files Verbatim

Create `rel/overlays/` and everything inside is copied to the release
root on every assemble — the declarative answer to "how do I ship a
systemd unit, a migrations folder, or a LICENSE alongside the VM?":

```text
rel/
├── env.sh.eex · vm.args.eex      # templates, re-rendered each build
└── overlays/
    ├── etc/hello/sysctl.conf     # → <release>/etc/hello/sysctl.conf
    └── bin/migrate.sh            # → <release>/bin/migrate.sh
```

Overlays apply last, so they can also overwrite generated files (a custom
control wrapper, for instance). Because they are plain files, they diff
cleanly in review — prefer an overlay over post-editing template output.

### Stripping and Reproducibility

By default the release **strips BEAM files** (`strip_beams: true`),
removing debug-info chunks from shipped artifacts: smaller tarballs, at
the price of losing `abstract_code` reconstruction (Dialyzer against a
stripped release, some tracing tools). Keep chunks selectively:

```elixir
[
  releases: [
    hello: [strip_beams: [keep: ["Docs"]]]
  ]
]
```

For reproducible archives, `SOURCE_DATE_EPOCH` pins timestamps: identical
inputs plus the same epoch produce identical tarballs, making
checksum-based deploy verification meaningful.

### Inspecting the Tarball Before It Ships

Five minutes with the archive teaches the boot model better than any
diagram:

```bash
$ mkdir /tmp/inspect && tar xzf _build/prod/hello-0.1.0.tar.gz -C /tmp/inspect
$ cat /tmp/inspect/releases/start_erl.data
15.2 0.1.0                      # ERTS version paired with release version
$ cat /tmp/inspect/releases/0.1.0/hello.rel
{release,{"hello","0.1.0"},{erts,"15.2"},
         [{kernel,"..."},{stdlib,"..."},{sasl,"..."},{hello,"0.1.0"},...]}.
$ ls /tmp/inspect/lib/hello-0.1.0/ebin
Elixir.Hello.beam ...
```

The `.rel` file is the manifest you knew from `systools`: every
application, its version, its load type. During assembly Mix feeds it
through `systools:script2boot` to produce `start.boot` — the instruction
sequence `erl -boot` executes. `start_erl.data` exists so `bin/hello` can
pair the right private ERTS with the right release version.

## 9.6 Running the OTP App

The `bin/hello` script is a front-end over `release_handler` and plain
`erl`. Every subcommand maps to an operation you have typed by hand before:

| Command | What happens | Erlang equivalent |
|---------|--------------|-------------------|
| `bin/hello start` | boot in foreground | `erl -boot start` |
| `bin/hello console` | boot + interactive shell attached | `-remsh` to self |
| `bin/hello daemon` | background boot via `run_erl`, logs to `tmp/log/` | `run_erl` |
| `bin/hello daemon_iex` | daemon + IEx prompt on the tty | — |
| `bin/hello stop` | graceful shutdown | `init:stop()` |
| `bin/hello restart` | stop + start in one call | `init:restart()` |
| `bin/hello rpc "Expr"` | evaluate expression on the running node | `erl -remsh` + call |
| `bin/hello ping` | check whether the node is up (`pong` / `pang`) | `net_adm:ping(Node)` |
| `bin/hello remote` | full remote IEx shell into the node | `erl -remsh node` |
| `bin/hello eval "Expr"` | boot a *throwaway* VM (no apps started), evaluate, exit | `erl -eval` |
| `bin/hello pid` | print the running node's OS PID | `cat pipe/$FP` |
| `bin/hello version` | print release name/version about to boot | — |

There is deliberately **no `upgrade` command** — hot upgrades need your
`.appup` knowledge (§9.8), so Mix leaves driving `release_handler` to you.

Environment variables steer behavior without editing files:

```bash
RELEASE_DISTRIBUTION=sname         # default: short names, same host
RELEASE_DISTRIBUTION=name          # longnames — required across hosts / for IPs
RELEASE_NODE=myapp@host1           # node identity when DISTRIBUTION=name
RELEASE_COOKIE=secret-from-vault   # overrides releases/COOKIE
RELEASE_TMP=/mnt/ramdisk           # where pipes/logs/tmp go
```

Boot sequence, end to end:

```mermaid
flowchart TD
    A["bin/hello start"] --> B["source env.sh<br/>(releases/0.1.0)"]
    B --> C["exec erl -boot releases/0.1.0/start"]
    C --> D["kernel loads apps in .rel order"]
    D --> E["runtime.exs evaluated<br/>Application.put_env"]
    E --> F["each app's mod:start/2 runs"]
    F --> G["your supervision tree is up<br/>node is serving"]
```

Two operational habits from day one:

```bash
# Inspect a live daemon without attaching:
bin/hello rpc "Hello.Repo.aggregate(Hello.Accounts.User, :count)"
bin/hello rpc ":observer.start()"        # opens Observer locally, pointed at prod

# The eval variant boots a THROWAWAY node — safe for migrations/cron:
bin/hello eval "Hello.Release.migrate()"
```

> **From Erlang you know:** `rpc/remote/eval` are the `-remsh` and `-eval`
> workflows you already run — Mix just wraps the plumbing (cookie, node
> name, boot flags) so the incantation is one word.

### vm.args and `ERL_FLAGS`: Tuning the Emulator

`vm.args.eex` accepts any `erl` flag — the ones you have typed for years.
Start conservative; every line below is documented in `erl(1)`:

```text
### Capacity — raise before load tests hit defaults:
+P 2000000                       # max processes
+Q 100000                        # max ports

### Scheduler pressure — stop burning CPU on busy-wait while idle:
+sbwt none                       # none | very_short | short | medium | long | very_long
+sbwtdcpu none                   # dirty CPU schedulers, same scale
+sbwtdio none                    # dirty IO schedulers

### Distribution over IPv6-only networks:
-proto_dist inet6_tcp
```

(Old-timers' `+K true` is gone from this list: kernel-poll is always on
where available on modern OTP, and the flag is a no-op.)

Flags also arrive through the environment, which beats rebuilding images
for experiments: `ERL_FLAGS="+sbwt none" bin/hello console`. Prefer
`vm.args.eex` for deliberate, versioned settings; `ERL_FLAGS` for
temporary probes.

`RELEASE_MODE` (default `embedded`) selects the code-loading mode from
Ch 08: `embedded` preloads modules at boot for faster, more predictable
startup; `interactive` loads on demand. Measure with your own workload —
the default suits the overwhelmingly common case.

## 9.7 Deploying Releases

A release directory is self-contained: copy it, run it. The VM travels
inside (`erts-*`), so targets need no Erlang installed — same OS family and
architecture is the only constraint.

**Copy-the-folder** (works everywhere):

```bash
MIX_ENV=prod mix release
rsync -a _build/prod/rel/hello/ host:/srv/hello/
ssh host '/srv/hello/bin/hello daemon'
```

**Docker multi-stage** (the common container shape):

```dockerfile
# ---- build stage ----
FROM hexpm/elixir:1.20.2-erlang-28.0-debian-bookworm-20250520 AS build
RUN apt-get update -y && apt-get install -y build-essential git && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY mix.exs mix.lock ./
RUN mix local.rebar --force && mix local.hex --force
RUN mix deps.get
COPY config config
RUN MIX_ENV=prod mix deps.compile
COPY lib lib
RUN MIX_ENV=prod mix compile && MIX_ENV=prod mix release

# ---- runtime stage: no Elixir, no Hex, no build tools ----
FROM debian:bookworm-slim
RUN apt-get update -y && apt-get install -y libssl3 && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=build /app/_build/prod/rel/hello ./
ENV RELEASE_DISTRIBUTION=none PORT=8080
CMD ["/app/bin/hello", "start"]
```

Secrets come from the environment at boot through `runtime.exs` — the image
contains no credentials, matching twelve-factor expectations.

### A Pre-Flight Checklist

Before the first real deploy, retire each assumption in the chain:

```bash
tar tzf hello-0.1.0.tar.gz | head         # tarball exists and is shaped
file rel/hello/erts-*/bin/erlexec          # ERTS matches the target arch
grep -r SECRET lib config rel              # nothing baked in
RELEASE_DISTRIBUTION=name bin/hello daemon && sleep 2 && bin/hello ping
bin/hello rpc ":erlang.system_info(:otp_release)"
```

Packaging, architecture, hygiene, boot, and finally that the running node
is the OTP release you built against — five commands, five retired
assumptions.

## 9.8 Hot Code Upgrades — The Deep Dive

The capability Erlang made famous survives intact in Mix releases: installing
a new version **without stopping the node**. Be precise about what ships and
what doesn't: Elixir's release script has **no `upgrade` command** — but the
full OTP machinery underneath (`release_handler`, `systools`) is present in
every release, and Mix automates everything *around* it: packaging both
versions, boot scripts, and the `rpc` channel you drive it through. Only
`relup` generation and state-migration callbacks are left to you, because
only you know how your processes should migrate state.

### One-time release configuration

```elixir
# mix.exs — the releases key inside def project
[
  releases: [
    hello: [
      applications: [sasl: :permanent],   # release_handler lives in SASL
      steps: [:assemble, :tar]            # emit deployable tarballs
    ]
  ]
]
```

### The four moving parts

| Piece | Role | Who provides it |
|-------|------|-----------------|
| `.appup` file | per-app instructions: which modules to load, which processes to restart, which callback migrates state | **you write it** |
| `relup` script | ordered, global instruction list across all apps | `systools:make_relup` derives it from the two `.rel` + `.appup` files |
| `bin/app upgrade` | drives `release_handler` on the target | Mix generates |
| state migration | `code_change/3` callbacks, or supervised child restarts | **you write it** |

### Walkthrough: `hello` 0.1.0 → 0.2.0, live

Suppose `Hello.Counter` (a GenServer holding `{integer(), pid-history}`)
gains a `:reason` field. Version 0.1.0 is already running as a daemon.

**1. Freeze the currently-deployed artifact:**

```bash
MIX_ENV=prod mix release
cp _build/prod/hello-0.1.0.tar.gz /tmp/v1.tar.gz
```

**2. Make the code change**, then declare the migration in
`priv/appups/hello.appup` — plain Erlang terms, evaluated by systools:

```erlang
%% priv/appups/hello.appup — instructions for upgrading hello itself
{"0.2.0",
  [{"0.1.0",
    %% high-level instructions; systools expands them into the low-level
    %% load_object_code/load/purge dance you would otherwise hand-write
    [ {load_module, 'Elixir.Hello.Counter', brutal_purge},
      {update, {'Elixir.Hello.Counter', {advanced, []}}, brutal_purge} ]}],
  [{"0.1.0", []}]   %% downgrade: no special instructions — modules are
                    %% loaded/purged in reverse; state migrations rarely
                    %% reverse cleanly, so decide explicitly
}.
```

What those instructions mean:

- `{load_module, Mod, Purge}` — load the new code for a module whose
  signatures did not change
- `{update, {Mod, {advanced, Extra}}, Purge}` — load new code **and** tell
  every process running `Mod` as a behaviour to call its
  `Mod:code_change(OldVsn, State, Extra)` callback — your state migration hook
- `soft_purge` waits until no process still runs the old code;
  `brutal_purge` kills stragglers — choose honestly per module

**3. Implement the migration hook** on the GenServer:

```elixir
defmodule Hello.Counter do
  use GenServer
  # ... start_link/handle_call as before ...

  @doc "Called by release_handler mid-upgrade because of the {advanced, Extra}"
  @impl true
  def code_change(_old_vsn, count, _extra) when is_integer(count) do
    {:ok, %{value: count, reason: :legacy_import}}   # old state → new shape
  end
end
```

**4. Bump `version` in `mix.exs` to "0.2.0"**, place the `.appup` where
systools will find it, and build:

```bash
MIX_ENV=prod mix compile
cp priv/appups/hello.appup _build/prod/lib/hello/ebin/
MIX_ENV=prod mix release
```

(In practice this becomes a tiny script or alias — the point is: the `.appup`
must exist as `hello.appup` inside `lib/hello-0.2.0/ebin/` of the new
release.)

**5. Derive the `relup`** with the OTP tools, using both releases:

```bash
mkdir -p /tmp/upg/hello/{0.1.0,0.2.0}
cd /tmp/upg
tar xzf /tmp/v1.tar.gz -C hello/0.1.0
tar xzf <repo>/_build/prod/hello-0.2.0.tar.gz -C hello/0.2.0

erl -noshell -eval '
  systools:make_relup("hello", ["0.1.0"], [],
    [{path, ["hello/0.2.0/releases/0.2.0",
             "hello/0.1.0/releases/0.1.0",
             "hello/0.2.0/lib/*/ebin",
             "hello/0.1.0/lib/*/ebin"]}]),
  halt().'
# → writes ./relup

cp relup hello/0.2.0/releases/0.2.0/relup
(cd hello/0.2.0 && tar czf /tmp/hello-0.2.0-upgrade.tar.gz .)
```

**6. Install it on the live node** by driving `release_handler` through the
`rpc` channel — three calls, exactly the classic sequence:

```bash
cp /tmp/hello-0.2.0-upgrade.tar.gz \
   _build/prod/rel/hello/releases/hello_0.2.0.tar.gz   # where release_handler looks

bin/hello rpc ':ok = elem(:release_handler.unpack_release("hello_0.2.0"), 0)'
bin/hello rpc '{:ok, _old_vsn, _} = :release_handler.install_release("0.2.0")'
bin/hello rpc ':ok = :release_handler.make_permanent("0.2.0")'

bin/hello rpc "Hello.Counter.value()"    # new code answering on the SAME node
```

Under the hood `release_handler` unpacked the tarball into `releases/`,
executed the `relup` instructions (suspending processes, swapping code,
running your `code_change/3`), and switched the running version — identical
to the classic `install_release` flow you know from LYSE. One safety net to
appreciate: if the node **crashes between install and make_permanent**, boot
falls back to 0.1.0 automatically. Permanence is your explicit, deliberate act.

### Honest guidance

```mermaid
flowchart LR
    CHANGE["What changed between versions?"] --> M1["Module body only,<br/>same signatures"]
    CHANGE --> M2["Process state shape<br/>changed"]
    CHANGE --> M3["Supervision structure,<br/>deps, or boot changed"]
    M1 --> W1["{load_module, M, soft_purge}<br/>zero downtime"]
    M2 --> W2["{update, {M, {advanced, X}}, ...}<br/>code_change/3 runs"]
    M3 --> W3["{restart, ...} instructions<br/>or restart_new_emulator"]
```

- Most teams today ship immutable images and restart. Hot upgrades remain
  genuinely valuable for: telecom-grade uptime, edge devices (Nerves) where
  downtime costs physical access, and fleets too large to bounce at once.
- The discipline cost is real: every released version's tarball must be kept,
  appups maintained per transition, and state migrations tested. Budget for
  it explicitly or don't promise it.
- Escape hatch: `restart_new_emulator` in the relup upgrades by rebooting
  the emulator under release_handler's control — warm restart semantics with
  none of the per-module bookkeeping.

### Suspend → Swap → Resume: The Minute Inside `{update, advanced}`

Worth knowing precisely what happens between your `install_release` call
and the moment new code answers — each step is observable and each can
hang:

```mermaid
sequenceDiagram
    participant RH as release_handler
    participant P as GenServer running Mod
    participant SYS as sys / proc_lib
    RH->>RH: load_object_code + load (new beam ready)
    RH->>P: sys:suspend(P)
    Note over P: non-system messages queue up<br/>process keeps its state
    RH->>SYS: change_code(P, Mod, OldVsn, Extra)
    SYS->>P: Mod:code_change(OldVsn, State, Extra)
    P->>SYS: {:ok, NewState}
    RH->>P: sys:resume(P)
    Note over P: resumes the loop on NEW code<br/>old incarnation now unused
```

Three consequences practitioners hit:

1. **Suspension is cooperative** — the process must reach its receive
   loop for system messages. A process stuck in a long computation delays
   the whole relup; watch process states while installing.
2. **Unsuspended processes keep old code** — anything not mentioned in
   the relup runs the old incarnation until its next fully qualified
   call. That two-version window is why `soft_purge` exists.
3. **`code_change` must be total** — raising there crashes the process
   into its supervisor mid-upgrade. Validate old state defensively and
   fall back to sane defaults rather than letting it throw.

### An Appup Instruction Field Guide

The appup cookbook (linked below) lists them all; these cover daily
practice:

| Instruction | Effect | Typical trigger |
|-------------|--------|-----------------|
| `{load_module, M, P}` | swap body, no callbacks | pure functions changed |
| `{update, {M, {advanced, X}}, P}` | swap; `code_change/3` runs | state shape changed |
| `{restart, [M]}` | supervisor restarts processes started by M | new config needed |
| `{apply, {M, F, A}}` | call `M:F(A)` at that point | ETS migration, cleanup |
| `restart_new_emulator` | reboot under the new ERTS | NIF ABI changed |

Downgrade entries mirror upgrades; if you provide none, `make_relup`
derives the reverse from symmetric instructions automatically — but state
migrations rarely reverse cleanly, so decide explicitly.

### Practice Loops That Keep Relups Honest

- Script relup derivation and installation end to end — a relup you have
  never executed is a rumor, not a capability.
- Run the full install against production-shaped data in CI; assert on
  migrated state, not just exit codes.
- Keep every released tarball addressable by version;
  `install_release` needs the previous release present.
- Rehearse failure: interrupt between unpack and permanent, confirm boot
  rolls back, then clean the half-installed version out of `releases/`.

> **From Erlang you know:** this whole section is `systools:make_relup`,
> `release_handler:unpack/install_release`, and `.appup` semantics you may
> have lived through before. Mix changes the packaging and the wrapper
> script; the upgrade engine is the same battle-tested OTP machinery.

## 9.9 Step-by-Step Exercise

1. `mix new opsbox --sup`; add `@max_workers` module attribute and a
   supervised GenServer that stores the boot timestamp.
2. Write `mix opsbox.snapshot` printing the stored timestamp
   (`@requirements ["app.start"]`).
3. Move `:port` and `:greeting` into `config/runtime.exs`, read from env vars
   with defaults; prove they change per boot without rebuilding.
4. `MIX_ENV=prod mix release`; run `daemon`, then `rpc` a snapshot, then
   `stop`. Confirm `tmp/log/` captured the run.
5. Bonus (the §9.8 muscle memory): bump to 0.2.0 adding one field to the
   GenServer state; produce the `.appup`, derive the `relup`, and install it
   into the still-running 0.1.0 daemon.

## Checkpoint

1. Which config file may safely call `System.fetch_env!/1`, and when is it
   evaluated?
2. Why must libraries avoid reading app env in module attributes?
3. What does `bin/hello eval` do differently from `bin/hello rpc`?
4. Which piece of a hot upgrade does Mix *not* generate, and why?
5. What is the difference between `soft_purge` and `brutal_purge`?

<details><summary>Answers</summary>

1. `config/runtime.exs` — evaluated at every VM boot, before applications
   start, so values come fresh from the environment.
2. Module attributes freeze the value at the library's compile time;
   consumers configuring afterwards see stale values. Read lazily via
   `Application.get_env/3` instead.
3. `rpc` connects to an *already-running* node and evaluates there;
   `eval` boots a temporary throwaway node, evaluates, and exits — safe
   for migrations and cron-style jobs.
4. The `relup` script (and the `.appup` inputs to it) — only you know how
   your processes should migrate state; `systools:make_relup` derives the
   script from your appup plus the two `.rel` files. Mix also ships no
   `upgrade` wrapper command: you drive `release_handler` via `rpc`.
5. `soft_purge` delays the instruction until no process still executes the
   old code; `brutal_purge` kills any remaining old-code holders. Soft is
   safer, brutal always proceeds.
</details>

## Explore More

- [Mix.Release guide — Deployments, hot code upgrades, config providers](https://hexdocs.pm/mix/Mix.Tasks.Release.html)
  — the authoritative reference this chapter follows
- [OTP: Creating and Upgrading a Target System](https://www.erlang.org/doc/system_principles/create_target) —
  the machinery `release_handler` implements; read after §9.8
- [.appup cookbook](https://www.erlang.org/doc/design_practices/appup_cookbook) —
  instruction recipes for every upgrade shape you'll encounter
- *Learn You Some Erlang*, ch. "Upgrading" — the classic narrative walk
  through relups and `code_change`
- [`Config.Provider`](https://hexdocs.pm/elixir/Config.Provider.html) — load
  runtime config from vaults/JSON/K8s at boot
- Experiment: set `RELEASE_MODE=interactive` vs default `embedded` and time
  `bin/hello eval "1+1"` cold-boot differences

**Next:** [Chapter 10 — Phoenix & LiveView](../part-iii-ecosystem/10-phoenix-and-liveview.md)
