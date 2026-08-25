# Chapter 22 — Architecture Philosophy: BEAM Orchestrates

The value of the Elixir ecosystem is not any single library. It is the
architecture created by composing them — a pattern an Erlang developer
already knows by heart.

## 22.1 The Three-Layer Picture

```mermaid
flowchart TD
    EX["Elixir"] --> WEB["Web<br/>Phoenix"]
    EX --> RT["Realtime<br/>OTP"]
    EX --> AI["AI<br/>Nx"]
    WEB --> BEAM["BEAM"]
    RT --> BEAM
    AI --> BEAM
    BEAM --> NB["Native Backends"]
    NB --> HW["CPU / GPU / Device"]
```

The philosophy in one line:

> **BEAM handles orchestration. Specialized runtimes handle specialized
> computation.**

It applies across every domain:

| Domain | Elixir describes | Native runtime executes |
|--------|------------------|--------------------------|
| Web | Phoenix | BEAM concurrency itself |
| Data | Ecto / Explorer queries | Database engines |
| AI | Nx / Axon graphs | XLA / MLX / llama.cpp |
| IoT | Nerves / AtomVM supervision | Linux kernel / MCU hardware |
| Mobile | Mob / Dala logic | SwiftUI / Jetpack Compose |
| Native | Rustler/NIF interfaces | Rust / C |

### The Chain, Concretely

The five-layer chain of §22.2 resolves to named building blocks. Read the
table bottom-up: incidents start at the bottom, and the architecture
question is always "what does the layer above do when this one dies?"

| Chain layer | Concrete tech | When it fails |
|-------------|---------------|---------------|
| Specialized runtime | Postgres, XLA, llama.cpp | black box; degrade gracefully |
| External capability | Req/Finch, Port, Rustler NIF | error tuple/timeout to caller |
| Message | PubSub, GenStage, Broadway | redelivered/dropped per contract |
| Process | GenServer, LiveView, Nx.Serving | crash contained; restarted |
| Supervisor | `Supervisor`, restart intensity | last resort — escalates upward |

## 22.2 You Already Know This Pattern

This is exactly how `gen_server` calls into a Port or NIF — generalized:

```mermaid
flowchart TD
    SUP["Supervisor"] --> PROC["Processes<br/>GenServer · GenStage · LiveView"]
    PROC --> MSG["Messages<br/>async · sync · PubSub"]
    MSG --> EXT["External capability<br/>Port · NIF · HTTP · gRPC"]
    EXT --> NAT["Native / specialized runtime"]
```

The BEAM doesn't need to become the GPU runtime, database engine, or device
firmware. It is the **reliable coordinator**. That's why the same runtime now
spans cloud → edge → devices → accelerators.

## 22.3 From Infrastructure to Product

Erlang historically owned infrastructure-heavy systems. The ecosystem lets
the same foundation move closer to the product:

```text
Distributed systems → messaging + concurrency → real-time backend
→ web application → data pipeline → edge device → AI-powered application
```

| Domain | Examples | BEAM Advantage |
|--------|----------|----------------|
| SaaS | multi-tenant platforms | isolation, supervision |
| Fintech | trading, ledgers | fault tolerance, auditability |
| Real-time collab | docs, whiteboards | stateful connections, Presence |
| Messaging | chat, notifications | gen_server, clustering |
| Live tracking | sports, betting | low latency, massive concurrency |
| Data platforms | ETL, analytics | Broadway/GenStage backpressure |
| IoT | gateways, robotics | Nerves, AtomVM, watchdogs |
| Edge inference | smart cameras | local Nx, privacy, offline |
| AI-enabled apps | RAG, agents, copilots | orchestration + native inference |

## 22.4 Elixir vs Go (Architectural, Not Benchmarks)

Go is excellent. The question is which concurrency/fault/distribution model
fits the system.

| | Elixir | Go |
|--|--------|----|
| Runtime foundation | BEAM / OTP | Go runtime |
| Fault tolerance | Supervision, isolation | `recover`, manual |
| Concurrency | Preemptive processes | Goroutines |
| Distribution | Built-in, transparent | Libraries, manual |
| Stateful real-time | Process per connection | Manual state management |
| CPU performance | BEAM overhead | Native speed |
| Memory efficiency | Per-process heaps | Shared heap, compact |

**Choose Go when:** you need its CNCF/cloud-native ecosystem, raw CPU
performance is primary (proxies, codecs), you want single-binary ops, or your
team has deep Go experience and no BEAM background.

**Choose Elixir when:** you need millions of concurrent processes, fault
isolation (one crash ≠ system down), transparent distribution, stateful
real-time at the core, or — as in this book — you already know Erlang/OTP.

### A Weighted Decision Checklist

Score each factor for *your* system; the top two usually decide alone:

| Factor | Weight | Leans |
|--------|--------|-------|
| Many small stateful sessions | high | Elixir |
| CPU-bound hot paths dominate | high | Go |
| Fault isolation is contractual | high | Elixir |
| Team fluency | high | — |
| CNCF/cloud-native ecosystem fit | med | Go |
| Node distribution needed day one | med | Elixir |
| Tail latency under load | med | Elixir |
| Cold-start / binary-size constraints | med | Go |

### And they complement each other

```mermaid
flowchart TD
    GW["API Gateway<br/>(Go: nginx / envoy / traefik)"] --> EA1["Elixir App<br/>Real-time — Phoenix LiveView"]
    GW --> EA2["Elixir App<br/>Orchestration — Broadway · Nx/EXLA"]
    GW --> GS["Go Service<br/>CPU-intensive — video/crypto"]
    EA1 --> INFRA["Shared Infrastructure<br/>PostgreSQL · Redis · Kafka"]
    EA2 --> INFRA
    GS --> INFRA
```

### Scheduling: Goroutines vs BEAM Processes

Both runtimes are M:N schedulers; the isolation models diverge:

| | Goroutine | BEAM process |
|--|-----------|--------------|
| Initial footprint | ~2 KB stack, grows by copying | ~2.6 KB stack + heap |
| Preemption | yield points + async signals (~10 ms) | ~4 000 reductions (sub-ms) |
| GC | shared heap, global pause (sub-ms today) | per-process, no global pause |
| Sharing | shared heap — races possible | copy-on-send, isolated heaps |

A tight numeric loop in Go delays its peers until the async-preemption
signal lands; on the BEAM the same loop burns a few thousand reductions
and yields. Neither is "faster" — they bound *interference* differently,
and for stateful real-time that is the property you are buying.

### Fault Model: panic/recover vs Let-It-Crash

`recover` is opt-in per goroutine — miss one path and an unrecovered panic
takes down the whole binary. `net/http` recovering handler panics is
library charity, not language isolation. OTP makes crashing the *default*
error handler, with restart policy as configuration:

```elixir
Supervisor.start_link(children,
  strategy: :one_for_one,   # or :one_for_all / :rest_for_one
  max_restarts: 3,          # intensity: more than 3 crashes in…
  max_seconds: 5            # …5 s ⇒ give up, crash the parent
)
```

`max_restarts`/`max_seconds` is what panic-recovery culture lacks: an
escalation contract. A child that cannot stabilize kills its supervisor,
which kills *its* supervisor, until something sized to absorb the blast
does. `rest_for_one` encodes startup-order dependencies (restart the
queue, then its consumers) that Go expresses by hand.

Failure domains in practice: 50 000 LiveView connections, one malformed
payload crashes one process — 49 999 users never notice. The Go analogue
without a `recover` in the read loop: process exit, all 50 000 reconnect.

### Observability Parity

| Concern | Elixir | Go |
|---------|--------|----|
| Instrumentation | `:telemetry` → metrics/Dashboard | expvar, pprof handlers |
| Profiling | `:msacc`, `:eprof`, recon | pprof CPU/heap profiles |
| Tracing | OpenTelemetry, `:dbg`, recon trace | OpenTelemetry, pprof labels |
| Artifact | `mix release` (ERTS, runtime config, rpc shell) | static binary |

## 22.5 Why Now?

- **Phoenix/LiveView** made BEAM ideas product-facing for the web.
- **Nx/Axon/Bumblebee** opened ML without leaving the runtime.
- **Nerves/AtomVM** pushed it onto devices.
- **Gradual typing (Ch 07)** is landing without breaking the ecosystem.

### The Deployment Story, Honestly

`mix release` emits a directory: ERTS bundled, `runtime.exs` for
environment-driven config, `bin/<app> rpc` for a shell on the running
node. You give up Go's single-file artifact and gain live introspection —
attach to production, inspect any process, run a migration check without
redeploying. Containers level most of the difference; pick per ops
culture, not ideology.

The valuable career skill is not "I know Elixir." It is:

> **"I can build reliable distributed systems and apply the BEAM across
> modern application domains."**

Architecture · distributed systems · real-time · edge · AI integration —
high-leverage systems engineering.

## Explore More

- [The Beam Book](https://beam-wiki.github.io/wiki/) — distribution,
  scheduling, and memory internals behind every claim in §22.1–22.2
- *Designing for Scalability with Erlang/OTP* (Hésson & Vinoski) — the
  architecture patterns Elixir inherits wholesale
- [Phoenix deployment guides](https://hexdocs.pm/phoenix/deployment.html) —
  where the "BEAM orchestrates" pattern meets real infrastructure
- Exercise idea: draw your current system as §22.2's five-layer chain — mark
  each layer's failure blast radius, and note which boundaries already let it
  crash safely

## Checkpoint

1. What role does the BEAM play when XLA does the math?
2. Which Go strengths should honestly factor into architecture choices?
3. What is the pattern shared between a GenServer calling a Port and an app
   calling an LLM?

<details><summary>Answers</summary>

1. Reliable coordinator: sessions, streaming, queues, supervision,
   distribution around the accelerator.
2. Native CPU performance, compact memory, CNCF tooling, single-binary deploys.
3. Supervisor → process → message → external capability → specialized
   runtime. Identical shape at every scale.
</details>

**Next:** [Chapter 23 — The Migration Roadmap](23-migration-roadmap.md)
