# Chapter 15 — Livebook

Livebook is the Jupyter-like environment for Elixir — notebooks + docs +
executable code + data + ML, all backed by a live BEAM runtime. For an Erlang
developer it doubles as something more interesting: a remote control for
running production nodes.

## 14.1 Setup

```bash
# macOS
brew install livebook

# Or via mix
mix escript.install hex livebook

livebook server          # open http://localhost:8080
```

New notebooks start blank; open any existing `.livemd` via "Open" → file,
or "Open from URL" with a raw GitHub link — many ecosystem projects ship
notebooks you can load straight from their repositories this way.

## 14.2 Basics in Two Minutes

1. **Cells** — markdown cells and Elixir cells. Evaluate with ▶ or
   `Shift+Enter`.
2. **Run in order** — later cells depend on earlier ones (`Mix.install`,
   variables, loaded models).
3. **First cell is `Mix.install/2`** — downloads and compiles dependencies
   into the notebook's own environment. First evaluation is slowest.

```elixir
Mix.install([
  {:nx, "~> 0.13"},
  {:kino, "~> 0.19"}
])
```

4. **Evaluate all** — one button, top to bottom.
5. **Restart** — needed after switching backends or dependency conflicts.

| Action | How |
|--------|-----|
| Evaluate cell | Click ▶ or `Shift+Enter` |
| Evaluate all | "Evaluate all" (top-right) |
| Insert cell | Hover between cells → `+` |
| Add text cell | `+` → Markdown |
| Notebook info | `Ctrl/Cmd+J` |

### The Session Is One Dependency Graph

All cells in a notebook evaluate in **one BEAM session**, top to bottom:
`Mix.install/1` pins dependencies, bindings persist, module definitions
overwrite. Out-of-order evaluation is real — a cell can run against stale
bindings until you re-run its ancestors. Sections are visual groupings, not
isolation boundaries; when experiments fork, prefer a second session or a
duplicated notebook over clever cell ordering.

### Smart Cells: GUI In, Source Code Out

Smart cells are point-and-click generators — database connections, charts,
forms — and clicking the **</>** icon reveals the Elixir they emitted.
Nothing is hidden: the result is ordinary code you edit afterward. They
double as teaching devices: the fastest way to learn the idiomatic
incantation for a library you haven't memorized yet.

## 14.3 Three Modes in One Tool

```mermaid
flowchart TD
    LB["Livebook"] --> LEARN["Learn<br/>Elixir · OTP · Phoenix"]
    LB --> EXPLORE["Explore<br/>data · SQL · APIs"]
    LB --> BUILD["Build<br/>Nx · models"]
    LB --> OPERATE["Operate<br/>attach to live nodes"]
    style OPERATE fill:#e8f5e9
```

- **Learn** — mix Markdown, Mermaid/GraphViz diagrams, and runnable code;
  an increasing share of ecosystem documentation ships as Livebooks for
  exactly this reason.
- **Explore** — datasets, tensors, APIs, VegaLite charts, Kino tables.
- **Build** — prototype Nx/Axon/Bumblebee workflows before promoting them
  into Mix projects.
- **Operate** — connect to running BEAM systems and inspect them live.

## 14.4 Kino: Rich Outputs

```elixir
# Tables
Kino.DataTable.new([
  %{name: "Phoenix", domain: "Web", maturity: "Production"},
  %{name: "Nerves", domain: "Edge/IoT", maturity: "Production"},
  %{name: "Nx", domain: "AI/ML", maturity: "Active"}
])

# Charts
alias VegaLite, as: Vl

Vl.new(width: 400, height: 300)
|> Vl.data_from_values(x: 1..10, y: Enum.map(1..10, &(&1 * &1)))
|> Vl.mark(:line)
|> Vl.encode_field(:x, "x", type: :quantitative)
|> Vl.encode_field(:y, "y", type: :quantitative)

# Process inspection
# Kino.Process.render supervisor tree / app graph
```

`Kino.Process.render_supervisor(MyApp.Supervisor)` draws what Ch 05 taught
you to read, straight from the live node — supervision trees as diagrams,
not `:sys.get_state` dumps.

## 14.5 The Killer Feature for Erlang Devs: Operate Mode

Livebook can attach to a **running node** (same cookie):

1. Start your release with the distribution port enabled.
2. In Livebook: "Connect to an existing node" → enter `app@host`.
3. Every notebook cell now evaluates *on production*, supervised by your app:

```elixir
# Running against prod:
Process.whereis(MyApp.Repo) |> :sys.get_state()
:observer.start()                       # full observer in the browser
Kino.Process.render(App.Supervisor)     # supervision tree as a diagram
```

This replaces a whole category of remote-shell debugging sessions with
shareable, re-runnable runbooks. A crash investigation becomes a saved
notebook.

### Connection Mechanics: Cookies and Distribution

"Connect to an existing node" performs ordinary Erlang distribution —
`Node.connect/1` under the hood, gated by the cookie:

```erlang
%% the handshake Livebook performs, from an Erlang shell:
erlang:set_cookie(node(), mysecret).
net_adm:ping('app@10.0.0.7').     %% => pong | pang
```

Production hygiene transfers unchanged: distinct cookie per environment,
distribution ports firewalled or tunneled (Livebook over an SSH tunnel is
the standard remote pattern). And remember every cell executes with
production privileges — treat notebooks like deploy scripts: reviewed,
versioned, never ad-hoc.

### Secrets: Credentials Without Commits

The notebook sidebar stores **secrets** (API keys, DB URLs) per user; cells
read them as `LB_`-prefixed environment variables:

```elixir
token = System.fetch_env!("LB_GITHUB_TOKEN")
```

Secrets never appear in notebook text, so `.livemd` files stay commit-safe —
the same discipline as `runtime.exs` env lookups (Ch 09), one level down.

## 14.6 Executable Knowledge

> **Markdown + Code + Data + Visualization + Runtime = executable knowledge**

The intended learning loop: read a chapter here, prototype its ideas in a
scratch notebook, tweak cells until the concepts click, then keep your
annotated copy. Notebooks
you save after an incident become the next engineer's debugging runbook —
institutional memory that actually executes.

### A Runbook in Five Lines

Kino controls turn notebooks into interactive ops tools — inputs, buttons,
and outputs wired to whatever the incident needs:

```elixir
threshold = Kino.Input.number("Queue depth threshold", default: 500)
run = Kino.Control.button("Audit queues")

Kino.listen(run, fn _event ->
  for {queue, len} <- MyApp.Oban.audit(),
      len > Kino.Input.read(threshold) do
    IO.puts("#{queue}: #{len} pending — investigating")
  end
end)
```

Click the button during an incident; the notebook remembers the parameters
afterward. Compare with scrolling a shell history nobody can rerun.

## Explore More

- [Livebook docs](https://livebook.dev/) — including desktop app and
  Teams features for shared deployments
- [Kino docs](https://hexdocs.pm/kino/) — every widget: tables, terminals,
  forms, process diagrams
- [Smart cells](https://hexdocs.pm/kino/smart-cell-definitions.html) —
  no-code cells that generate Elixir for DB connections, charts, and more
- Exercise idea: attach a Livebook to `iex --sname dev` on your machine,
  run `Kino.Process.render_supervisor(Process.whereis(MyApp.Supervisor))`,
  and keep the notebook as your first ops runbook

## Checkpoint

1. What does `Mix.install/2` do and why does the first cell matter?
2. How do you point Livebook at a production node safely?
3. What are the four modes?

<details><summary>Answers</summary>

1. Installs+compiles deps into the notebook's isolated Mix env; everything
   downstream depends on it, so it must evaluate first.
2. Set matching Erlang cookie on both sides, use "connect to existing node";
   treat connected sessions as privileged operations (they execute on prod).
3. Learn, Explore, Build, Operate.
</details>

**Next:** [Chapter 16 — Edge, IoT & Mobile](16-edge-iot-and-mobile.md)
