# From Erlang to Elixir

### A Practitioner's Guide to the BEAM Ecosystem

> **You already know the hardest part: BEAM + OTP.**
> **Elixir gives you more places to apply it.**

This book is a step-by-step migration guide for Erlang/OTP developers who want
to move into the Elixir ecosystem — Web (Phoenix/LiveView), Data (Ecto/Broadway),
Edge (Nerves/AtomVM), and AI (Nx/Axon/Bumblebee) — without abandoning anything
they already know.

---

## The Central Idea

Erlang/OTP provides the foundation. Elixir builds on it. The ecosystem expands
into three major domains, each with flagship libraries:

```mermaid
flowchart TD
    OTP["Erlang / OTP"] --> EX["Elixir"]
    EX --> WEB["Web"]
    EX --> EDGE["Edge"]
    EX --> AI["AI"]
    WEB --> PHX["Phoenix<br/>LiveView"]
    EDGE --> NERVES["Nerves<br/>AtomVM"]
    AI --> NX["Nx<br/>EXLA / EMLX"]
    PHX --> P["Products"]
    NERVES --> P
    NX --> P
```

The arrow direction matters — knowledge flows *down* from Erlang/OTP through
Elixir into products. You don't replace Erlang; you extend its reach.

Both languages compile to the same BEAM bytecode and use the same OTP
libraries. The runtime — schedulers, GC, distribution — is identical. Only the
syntax and tooling layer differ.

---

## Table of Contents

### Part I — Foundations: What Transfers

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [01](part1-foundations/01-you-already-know-the-hard-part.md) | You Already Know the Hard Part | Mental model, what transfers, what doesn't |
| [02](part1-foundations/02-syntax-translation-guide.md) | Syntax Translation Guide | Modules, structs, pattern matching, full keyword map |
| [03](part1-foundations/03-tooling-from-rebar3-to-mix.md) | Tooling: From rebar3 to Mix | First project step-by-step, deps, tests, releases |
| [04](part1-foundations/04-pipes-enum-and-stream.md) | Pipes, Enum & Stream | Idiomatic data flow |
| [05](part1-foundations/05-behaviours-protocols-structs.md) | Behaviours, Protocols & Structs | Polymorphism in Elixir |

### Part II — Language Power-ups: What Elixir Adds

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [06](part2-language/06-metaprogramming-and-dsls.md) | Metaprogramming & DSLs | Macros, AST, why Phoenix/Ecto feel native |
| [07](part2-language/07-gradual-typing.md) | Gradual Typing | Set-theoretic types, `mix compile` diagnostics |
| [08](part2-language/08-the-compilation-model.md) | The Compilation Model | `.ex` → AST → macros → BEAM bytecode |
| [09](part2-language/09-mix-releases-and-running-otp-apps.md) | Mix, Releases & Running OTP Apps | Build pipeline, config timing, releases, hot upgrades |

### Part III — The Ecosystem Map

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [10](part3-ecosystem/10-phoenix-and-liveview.md) | Phoenix & LiveView | OTP processes as web architecture |
| [11](part3-ecosystem/11-ecto-the-data-layer.md) | Ecto: The Data Layer | Schemas, changesets, queries, migrations, sandbox testing |
| [12](part3-ecosystem/12-ash-declarative-domain-modeling.md) | Ash: Declarative Domain Modeling | Resources, actions, policies, swappable data layers |
| [13](part3-ecosystem/13-data-jobs-and-pipelines.md) | Data, Jobs & Pipelines | Oban, Broadway/GenStage, Explorer |
| [14](part3-ecosystem/14-livebook.md) | Livebook | Interactive exploration of live systems |
| [15](part3-ecosystem/15-edge-iot-and-mobile.md) | Edge, IoT & Mobile | Nerves, AtomVM, Mob/Dala |

### Part IV — AI on the BEAM

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [16](part4-ai/16-nx-fundamentals.md) | Nx Fundamentals | Tensors, `defn`, autodiff |
| [17](part4-ai/17-backends-exla-emlx.md) | Backends: EXLA, EMLX & Hardware | The what/how separation |
| [18](part4-ai/18-training-with-axon.md) | Training Models with Axon | MNIST end-to-end, CNNs, transfer learning |
| [19](part4-ai/19-bumblebee-pretrained-models.md) | Bumblebee: Pre-trained Models | Hugging Face in Elixir, zero Python |
| [20](part4-ai/20-production-inference-nx-serving.md) | Production Inference: Nx.Serving | Batched serving + the `mnist_phoenix` app |

### Part V — Practice & Direction

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [21](part5-practice/21-llm-integration-and-agents.md) | LLM Integration & Agents | Adapters, streaming, RAG, agent frameworks |
| [22](part5-practice/22-architecture-elixir-vs-go.md) | Architecture Philosophy | BEAM orchestrates; Elixir vs Go |
| [23](part5-practice/23-migration-roadmap.md) | The Migration Roadmap | 8-week step-by-step plan with checklists |

---

## How to Read This Book

**Fast track** (you want productivity this week):
Ch 01 → 02 → 03 → 04 → 09 → 10 → 23.

**Deep dive** (you want the full ecosystem picture):
Read straight through. Each chapter ends with a checkpoint.

**Hands-on track** (learn by running things):
Pair every part with the repo's material:

| Book Part | Hands-on Companion |
|-----------|--------------------|
| Part I–II | `examples/gradual_example/` |
| Part III  | `livebooks/elixir_ecosystem.livemd` |
| Part IV   | `livebooks/nx_examples.livemd`, `livebooks/axon_examples.livemd`, `livebooks/bumblebee_examples.livemd` |
| Part IV–V | `examples/mnist_phoenix/` |

---

## Prerequisites

- **Erlang/OTP 26+** minimum — new installs should use the latest stable
  line (OTP 28/29 as of writing); check Elixir's
  [Compatibility and deprecations](https://hexdocs.pm/elixir/compatibility-and-deprecations.html)
  for the pairing
- **Elixir 1.15+**, recommended **1.20+** for gradual typing (Ch 07; verified
  against 1.20.3)
- **Livebook** for the interactive notebooks:

```bash
# macOS
brew install livebook

# Or via mix
mix escript.install hex livebook

# Start a server from the repo root
livebook server   # then open http://localhost:8080
```

---

## Conventions Used

- **"From Erlang you know"** boxes connect new material to existing knowledge.
- **Step-by-step** blocks are meant to be typed/run as you read.
- **Checkpoint** sections let you verify understanding before moving on.
- **Explore More** sections point to the canonical docs and next exercises.
- Code pairs show Erlang first, Elixir second, unless noted.

---

*Built on the elixir_ecosystem_sharing collection of Livebooks
and runnable examples. MIT licensed.*
