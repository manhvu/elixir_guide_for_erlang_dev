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

### Part II — Language Power-ups: What Elixir Adds

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [06](part-ii-language/06-metaprogramming-and-dsls.md) | Metaprogramming & DSLs | Macros, AST, why Phoenix/Ecto feel native |
| [07](part-ii-language/07-gradual-typing.md) | Gradual Typing | Set-theoretic types, `mix compile` diagnostics |
| [08](part-ii-language/08-the-compilation-model.md) | The Compilation Model | `.ex` → AST → macros → BEAM bytecode |
| [09](part-ii-language/09-mix-releases-and-running-otp-apps.md) | Mix, Releases & Running OTP Apps | Build pipeline, config timing, releases, hot upgrades |

### Part III — The Ecosystem Map

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [10](part-iii-ecosystem/10-phoenix-and-liveview.md) | Phoenix & LiveView | OTP processes as web architecture |
| [11](part-iii-ecosystem/11-ecto-the-data-layer.md) | Ecto: The Data Layer | Schemas, changesets, queries, migrations, sandbox testing |
| [12](part-iii-ecosystem/12-ash-declarative-domain-modeling.md) | Ash: Declarative Domain Modeling | Resources, actions, policies, swappable data layers |
| [13](part-iii-ecosystem/13-data-jobs-and-pipelines.md) | Data, Jobs & Pipelines | Oban, Broadway/GenStage, Explorer |
| [14](part-iii-ecosystem/14-high-level-process-frameworks.md) | High-Level Process Frameworks | Reactor sagas, Jido agents, the abstraction ladder |
| [15](part-iii-ecosystem/15-livebook.md) | Livebook | Interactive exploration of live systems |
| [16](part-iii-ecosystem/16-edge-iot-and-mobile.md) | Edge, IoT & Mobile | Nerves, AtomVM, Mob/Dala |

### Part IV — AI on the BEAM

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [17](part-iv-ai/17-nx-fundamentals.md) | Nx Fundamentals | Tensors, `defn`, autodiff |
| [18](part-iv-ai/18-backends-exla-emlx.md) | Backends: EXLA, EMLX & Hardware | The what/how separation |
| [19](part-iv-ai/19-training-with-axon.md) | Training Models with Axon | MNIST end-to-end, CNNs, transfer learning |
| [20](part-iv-ai/20-bumblebee-pretrained-models.md) | Bumblebee: Pre-trained Models | Hugging Face in Elixir, zero Python |
| [21](part-iv-ai/21-production-inference-nx-serving.md) | Production Inference: Nx.Serving | Batched serving + the `mnist_phoenix` app |

### Part V — Under the Hood: Deep Dives

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [22](part-v-under-the-hood/22-processes-deep-dive.md) | Processes Deep Dive | Spawn, mailboxes, links, monitors, exit signals |
| [23](part-v-under-the-hood/23-genserver-deep-dive.md) | GenServer Under the Microscope | The call protocol decoded, timeouts, `terminate`, debugging |
| [24](part-v-under-the-hood/24-supervision-deep-dive.md) | Supervisors Deep Dive | Child specs, strategies, restart budgets, shutdown order |
| [25](part-v-under-the-hood/25-pattern-matching-deep-dive.md) | Pattern Matching Deep Dive | How `=` executes, pins, maps/structs, binary segments |
| [26](part-v-under-the-hood/26-otp-wisdom.md) | OTP Wisdom | Fail fast, isolation, matching as design, sagas/Reactor |
| [27](part-v-under-the-hood/27-debugging-and-tracing.md) | Debugging & Tracing Techniques | `IO.inspect`/`dbg`, pry, breakpoints, IEx setup, Observer, `:sys.trace`/`:dbg`/recon, config debugging |

### Part VI — Practice & Direction

| Ch | Title | What You'll Learn |
|----|-------|-------------------|
| [28](part-vi-practice/28-llm-integration-and-agents.md) | LLM Integration & Agents | Adapters, streaming, RAG, agent frameworks |
| [29](part-vi-practice/29-architecture-philosophy.md) | Architecture Philosophy | BEAM orchestrates; specialized runtimes compute |
| [30](part-vi-practice/30-migration-roadmap.md) | The Migration Roadmap | 8-week step-by-step plan with checklists |

### Part VII — AI Practice Labs

Runnable labs pairing chapters with Livebooks in the
[`part-vii-ai-practice-labs/livebooks/`](part-vii-ai-practice-labs/livebooks/)
collection — all-new examples, none reused from earlier chapters.

| Lab | Title | Livebook | Pairs With |
|-----|-------|----------|------------|
| [LAB 1](part-vii-ai-practice-labs/livebooks/LAB1_nx_tilt_optimizer.livemd) | Nx Optimization: Tilting Solar Panels | `LAB1_nx_tilt_optimizer.livemd` | Ch 17, 18 |
| [LAB 2](part-vii-ai-practice-labs/livebooks/LAB2_scholar_iris.livemd) | Classical ML with Scholar: The Iris Botanist | `LAB2_scholar_iris.livemd` | Ch 13, 17 |
| [LAB 3](part-vii-ai-practice-labs/livebooks/LAB3_axon_spiral.livemd) | Axon: Untangling the Two Spirals | `LAB3_axon_spiral.livemd` | Ch 19 |
| [LAB 4](part-vii-ai-practice-labs/livebooks/LAB4_cnn_fashion_mnist.livemd) | CNN on Fashion-MNIST: Wardrobe Vision | `LAB4_cnn_fashion_mnist.livemd` | Ch 19, 21 |
| [LAB 5](part-vii-ai-practice-labs/livebooks/LAB5_char_lstm.livemd) | Character-Level LSTM: A Tiny Text Generator | `LAB5_char_lstm.livemd` | Ch 19, 20 |
| [LAB 6](part-vii-ai-practice-labs/livebooks/LAB6_bumblebee_semantic_search.livemd) | Bumblebee Semantic Search: The Support Desk | `LAB6_bumblebee_semantic_search.livemd` | Ch 20, 28 |

### Part VIII — Design Patterns

The 23 Gang-of-Four patterns, each with a runnable Elixir example. Adapted
from the [`design_patterns`](https://github.com/manhvu/design_patterns)
study resource. See the
[Part VIII README](part-viii-design-patterns/README.md) for the index,
study order, and BEAM adaptation notes.

| Ch | Title | One-line |
|----|-------|----------|
| [31](part-viii-design-patterns/31-abstract-factory.md) | Abstract Factory | matching family from one doorway |
| [32](part-viii-design-patterns/32-builder.md) | Builder | steps plus final check |
| [33](part-viii-design-patterns/33-factory-method.md) | Factory Method | one flow, creators pick the product |
| [34](part-viii-design-patterns/34-prototype.md) | Prototype | clone then tweak |
| [35](part-viii-design-patterns/35-singleton.md) | Singleton | one shared owner |
| [36](part-viii-design-patterns/36-adapter.md) | Adapter | fit an old interface to a new contract |
| [37](part-viii-design-patterns/37-bridge.md) | Bridge | vary abstraction and implementation separately |
| [38](part-viii-design-patterns/38-composite.md) | Composite | trees of wholes and parts |
| [39](part-viii-design-patterns/39-decorator.md) | Decorator | add duties at runtime |
| [40](part-viii-design-patterns/40-facade.md) | Facade | one simple call for a subsystem |
| [41](part-viii-design-patterns/41-flyweight.md) | Flyweight | share small repeatable state |
| [42](part-viii-design-patterns/42-proxy.md) | Proxy | guard, cache, or defer access |
| [43](part-viii-design-patterns/43-chain-of-responsibility.md) | Chain of Responsibility | pass the request along |
| [44](part-viii-design-patterns/44-command.md) | Command | requests as objects with undo |
| [45](part-viii-design-patterns/45-interpreter.md) | Interpreter | evaluate a tiny language |
| [46](part-viii-design-patterns/46-iterator.md) | Iterator | walk without exposing storage |
| [47](part-viii-design-patterns/47-mediator.md) | Mediator | peers talk through a hub |
| [48](part-viii-design-patterns/48-memento.md) | Memento | snapshot and restore |
| [49](part-viii-design-patterns/49-observer.md) | Observer | broadcast to followers |
| [50](part-viii-design-patterns/50-state.md) | State | behavior follows status |
| [51](part-viii-design-patterns/51-strategy.md) | Strategy | swappable single step |
| [52](part-viii-design-patterns/52-template-method.md) | Template Method | fixed skeleton, varying step |
| [53](part-viii-design-patterns/53-visitor.md) | Visitor | new ops over a structure |

---

## How to Read This Book

**Fast track** (you want productivity this week):
Ch 01 → 02 → 03 → 04 → 09 → 10 → 25 → 30. Ch 25 is here because it is the
one chapter that names every Erlang reflex Elixir breaks — rebinding,
match semantics, pinned sizes — and Ch 30's Phase 1 assumes you have read
it.

**Deep dive** (you want the full ecosystem picture):
Read straight through. Each chapter ends with a checkpoint.

**Under the hood track** (you want to know exactly how it works):
Part V — Ch 22 → 23 → 24 → 25 → 26 → 27, then on to Ch 28.
Self-contained deep dives; drop in whenever a mechanism surprises you, or
read as a unit after Ch 14.

**Practice lab track** (learn AI by running it):
Part VII — LAB 1 → LAB 6. Each lab is a runnable Livebook in
[`part-vii-ai-practice-labs/livebooks/`](part-vii-ai-practice-labs/livebooks/):
open the `.livemd`, run the cells top to bottom, then do the exercises.
Labs are self-contained; start with LAB 1 for Nx fundamentals or jump to
LAB 6 for the inference-first pattern. Setup, resource requirements, and
per-lab runtimes are in the [Part VII README](part-vii-ai-practice-labs/README.md).

**Hands-on track** (learn by running things):
Type and run every chapter's **Step-by-step** blocks as you read.

---

## Prerequisites

- **Erlang/OTP 26+** minimum — new installs should use the latest stable
  line (OTP 28/29 as of writing); check Elixir's
  [Compatibility and deprecations](https://hexdocs.pm/elixir/compatibility-and-deprecations.html)
  for the pairing
- **Elixir 1.15+**, recommended **1.20+** for gradual typing (Ch 07; verified
  against 1.20.3, re-verified on 1.20.4)
- **Livebook** for interactive exploration (Ch 15; several chapters run code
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
