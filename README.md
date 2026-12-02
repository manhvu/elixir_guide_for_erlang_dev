# From Erlang to Elixir

![From Erlang to Elixir — A Practitioner's Guide to the BEAM Ecosystem](assets/banner.webp)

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
| [01](part-i-foundations/01-you-already-know-the-hard-part.md) | You Already Know the Hard Part | Mental model, what transfers, what doesn't |
| [02](part-i-foundations/02-syntax-translation-guide.md) | Syntax Translation Guide | Modules, structs, pattern matching, full keyword map |
| [03](part-i-foundations/03-tooling-from-rebar3-to-mix.md) | Tooling: From rebar3 to Mix | First project step-by-step, deps, tests, releases |
| [04](part-i-foundations/04-pipes-enum-and-stream.md) | Pipes, Enum & Stream | Idiomatic data flow |
| [05](part-i-foundations/05-behaviours-protocols-structs.md) | Behaviours, Protocols & Structs | Polymorphism in Elixir |
| [06](part-i-foundations/06-process-toolbox.md) | The Process Toolbox You Don't Have to Build | Agent, Task, supervisor, Registry, Application — with failure semantics |

### Part II — Language Power-ups: What Elixir Adds

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [07](part-ii-language/07-metaprogramming-and-dsls.md) | Metaprogramming & DSLs | Macros, AST, why Phoenix/Ecto feel native |
| [08](part-ii-language/08-gradual-typing.md) | Gradual Typing | Set-theoretic types, `mix compile` diagnostics |
| [09](part-ii-language/09-the-compilation-model.md) | The Compilation Model | `.ex` → AST → macros → BEAM bytecode |
| [10](part-ii-language/10-mix-releases-and-running-otp-apps.md) | Mix, Releases & Running OTP Apps | Build pipeline, config timing, releases, hot upgrades |

### Part III — The Ecosystem Map

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [11](part-iii-ecosystem/11-phoenix-and-liveview.md) | Phoenix & LiveView | OTP processes as web architecture |
| [12](part-iii-ecosystem/12-ecto-the-data-layer.md) | Ecto: The Data Layer | Schemas, changesets, queries, migrations, sandbox testing |
| [13](part-iii-ecosystem/13-ash-declarative-domain-modeling.md) | Ash: Declarative Domain Modeling | Resources, actions, policies, swappable data layers |
| [14](part-iii-ecosystem/14-data-jobs-and-pipelines.md) | Data, Jobs & Pipelines | Oban, Broadway/GenStage, Explorer |
| [15](part-iii-ecosystem/15-high-level-process-frameworks.md) | High-Level Process Frameworks | Reactor sagas, Jido agents, the abstraction ladder |
| [16](part-iii-ecosystem/16-livebook.md) | Livebook | Interactive exploration of live systems |
| [17](part-iii-ecosystem/17-edge-iot-and-mobile.md) | Edge, IoT & Mobile | Nerves, AtomVM, Mob/Dala |

### Part IV — AI on the BEAM

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [18](part-iv-ai/18-nx-fundamentals.md) | Nx Fundamentals | Tensors, `defn`, autodiff |
| [19](part-iv-ai/19-backends-exla-emlx.md) | Backends: EXLA, EMLX & Hardware | The what/how separation |
| [20](part-iv-ai/20-training-with-axon.md) | Training Models with Axon | MNIST end-to-end, CNNs, transfer learning |
| [21](part-iv-ai/21-bumblebee-pretrained-models.md) | Bumblebee: Pre-trained Models | Hugging Face in Elixir, zero Python |
| [22](part-iv-ai/22-production-inference-nx-serving.md) | Production Inference: Nx.Serving | Batched serving + the `mnist_phoenix` app |

### Part V — Under the Hood: Deep Dives

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [23](part-v-under-the-hood/23-processes-deep-dive.md) | Processes Deep Dive | Spawn, mailboxes, links, monitors, exit signals |
| [24](part-v-under-the-hood/24-genserver-deep-dive.md) | GenServer Under the Microscope | The call protocol decoded, timeouts, `terminate`, debugging |
| [25](part-v-under-the-hood/25-supervision-deep-dive.md) | Supervisors Deep Dive | Child specs, strategies, restart budgets, shutdown order |
| [26](part-v-under-the-hood/26-pattern-matching-deep-dive.md) | Pattern Matching Deep Dive | How `=` executes, pins, maps/structs, binary segments |
| [27](part-v-under-the-hood/27-otp-wisdom.md) | OTP Wisdom | Fail fast, isolation, matching as design, sagas/Reactor |
| [28](part-v-under-the-hood/28-debugging-and-tracing.md) | Debugging & Tracing Techniques | `IO.inspect`/`dbg`, pry, breakpoints, IEx setup, Observer, `:sys.trace`/`:dbg`/recon, config debugging |

### Part VI — Practice & Direction

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [29](part-vi-practice/29-llm-integration-and-agents.md) | LLM Integration & Agents | Adapters, streaming, RAG, agent frameworks |
| [30](part-vi-practice/30-architecture-philosophy.md) | Architecture Philosophy | BEAM orchestrates; specialized runtimes compute |
| [31](part-vi-practice/31-migration-roadmap.md) | The Migration Roadmap | 8-week step-by-step plan with checklists |

### Part VII — AI Practice Labs

Runnable labs pairing chapters with Livebooks in the
[`part-vii-ai-practice-labs/livebooks/`](part-vii-ai-practice-labs/livebooks/)
collection — all-new examples, none reused from earlier chapters.

| Lab | Title | Livebook | Pairs With |
|-----|-------|----------|------------|
| [LAB 1](part-vii-ai-practice-labs/livebooks/LAB1_nx_tilt_optimizer.livemd) | Nx Optimization: Tilting Solar Panels | `LAB1_nx_tilt_optimizer.livemd` | Ch 18, 19 |
| [LAB 2](part-vii-ai-practice-labs/livebooks/LAB2_scholar_iris.livemd) | Classical ML with Scholar: The Iris Botanist | `LAB2_scholar_iris.livemd` | Ch 14, 18 |
| [LAB 3](part-vii-ai-practice-labs/livebooks/LAB3_axon_spiral.livemd) | Axon: Untangling the Two Spirals | `LAB3_axon_spiral.livemd` | Ch 20 |
| [LAB 4](part-vii-ai-practice-labs/livebooks/LAB4_cnn_fashion_mnist.livemd) | CNN on Fashion-MNIST: Wardrobe Vision | `LAB4_cnn_fashion_mnist.livemd` | Ch 20, 22 |
| [LAB 5](part-vii-ai-practice-labs/livebooks/LAB5_char_lstm.livemd) | Character-Level LSTM: A Tiny Text Generator | `LAB5_char_lstm.livemd` | Ch 20, 21 |
| [LAB 6](part-vii-ai-practice-labs/livebooks/LAB6_bumblebee_semantic_search.livemd) | Bumblebee Semantic Search: The Support Desk | `LAB6_bumblebee_semantic_search.livemd` | Ch 21, 29 |

### Appendix A — Design Patterns on the BEAM

The 23 Gang-of-Four patterns as a single reference: ladder, GoF→BEAM mapping
table, idioms that replace patterns, and concurrency/testing checklists.
Full runnable examples live in the companion
[`design_patterns`](https://github.com/manhvu/design_patterns) repo. See the
[Appendix A overview](appendix-a-design-patterns/README.md).

---

## How to Read This Book

**Fast track** (you want productivity this week):
Ch 01 → 02 → 03 → 04 → 10 → 11 → 26 → 31. Ch 26 is here because it is the
one chapter that names every Erlang reflex Elixir breaks — rebinding,
match semantics, pinned sizes — and Ch 31's Phase 1 assumes you have read
it.

**Deep dive** (you want the full ecosystem picture):
Read straight through. Each chapter ends with a checkpoint.

**Under the hood track** (you want to know exactly how it works):
Part V — Ch 23 → 24 → 25 → 26 → 27 → 28, then on to Ch 29.
Self-contained deep dives; drop in whenever a mechanism surprises you, or
read as a unit after Ch 15.

**Practice lab track** (learn AI by running it):
Part VII — LAB 1 → LAB 6. Each lab is a runnable Livebook in
[`part-vii-ai-practice-labs/livebooks/`](part-vii-ai-practice-labs/livebooks/):
open the `.livemd`, run the cells top to bottom, then do the exercises.
Labs are self-contained; start with LAB 1 for Nx fundamentals or jump to
LAB 6 for the inference-first pattern. Setup, resource requirements, and
per-lab runtimes are in the [Part VII README](part-vii-ai-practice-labs/README.md).

**Hands-on track** (learn by running things):
Type and run every chapter's **Step-by-step** blocks as you read.

**Reference:** [Appendix A](appendix-a-design-patterns/README.md) — GoF→BEAM
pattern mapping. Not part of any track; consult on demand.

---

## Prerequisites

- **Erlang/OTP 26+** minimum — new installs should use the latest stable
  line (OTP 28/29 as of writing); check Elixir's
  [Compatibility and deprecations](https://hexdocs.pm/elixir/compatibility-and-deprecations.html)
  for the pairing
- **Elixir 1.15+**, recommended **1.20+** for gradual typing (Ch 08; verified
  against 1.20.3, re-verified on 1.20.4)
- **Livebook** for interactive exploration (Ch 16; several chapters run code
  in Livebook cells):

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

*Built on the elixir_ecosystem_sharing collection of Livebooks and
runnable examples; the Part VII labs (`LAB1`–`LAB6`) are an all-new
companion collection. MIT licensed.*
