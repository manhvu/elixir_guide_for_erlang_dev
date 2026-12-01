# Chapter 29 — Architecture Philosophy: BEAM Orchestrates

The value of the Elixir ecosystem is not any single library. It is the
architecture created by composing them — a pattern an Erlang developer
already knows by heart: `gen_server` calling into a Port or NIF, generalized
to every domain.

## 29.1 The Three-Layer Picture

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

| Domain | Elixir describes | Native runtime executes |
|--------|------------------|--------------------------|
| Web | Phoenix, controllers, LiveView | the browser + BEAM schedulers |
| Data | Ecto / Explorer queries | Database engines |
| AI | Nx / Axon graphs | XLA / MLX / llama.cpp |
| IoT | Nerves / AtomVM supervision | Linux kernel / MCU hardware |

The chain, concretely (read bottom-up — incidents start at the bottom):

| Chain layer | Concrete tech | When it fails |
|-------------|---------------|---------------|
| Specialized runtime | Postgres, XLA, llama.cpp | black box; degrade gracefully |
| External capability | Req/Finch, Port, Rustler NIF | error tuple/timeout to caller |
| Message | PubSub, GenStage, Broadway | redelivered/dropped per contract |
| Process | GenServer, LiveView, Nx.Serving | crash contained; restarted |
| Supervisor | `Supervisor`, restart intensity | last resort — escalates upward |

## 29.2 Why Now?

- **Phoenix/LiveView** made BEAM ideas product-facing for the web.
- **Nx/Axon/Bumblebee** opened ML without leaving the runtime.
- **Nerves/AtomVM** pushed it onto devices.
- **Gradual typing (Ch 07)** is landing without breaking the ecosystem.

The valuable career skill is not "I know Elixir." It is:

> **"I can build reliable distributed systems and apply the BEAM across
> modern application domains."**

Deployment, clustering, observability, and rollback are the same operational
playbook you already know — see Ch 09 (releases + `runtime.exs`), Ch 10 §10.6
/ Ch 27 §27.5 (Telemetry), and Ch 30's rollback-per-phase table. Nothing here
is Elixir-specific; that is the point.

## Explore More

- [The Beam Book](https://beam-wiki.github.io/wiki/) — distribution,
  scheduling, and memory internals behind every claim above
- *Designing for Scalability with Erlang/OTP* (Cesarini & Vinoski) — the
  architecture patterns Elixir inherits wholesale
- [Phoenix deployment guides](https://hexdocs.pm/phoenix/deployment.html) —
  where the "BEAM orchestrates" pattern meets real infrastructure

## Checkpoint

1. What role does the BEAM play when XLA does the math?
2. Name the five layers of the orchestration chain and what each contributes.

<details><summary>Answers</summary>

1. Reliable coordinator: sessions, streaming, queues, supervision,
   distribution around the accelerator.
2. Specialized runtime → external capability → message → process →
   supervisor; each boundary defines a failure contract.
</details>

**Next:** [Chapter 30 — The Migration Roadmap](30-migration-roadmap.md)
