# Chapter 1 — You Already Know the Hard Part

> If you know Erlang/OTP, you already understand the core engineering model.
> This chapter establishes exactly what transfers — and what the actual
> learning curve looks like.

Most migration guides assume you're learning concurrency from scratch. This
one doesn't, because you aren't. By the end of this chapter you'll know
precisely which parts of Elixir are *new* for you (they fit in four layers)
and which parts are the same machine wearing different syntax.

## 1.1 The Mindset Shift That Isn't One

Learning a new language usually means re-learning three things at once: a
concurrency model, a runtime, and a failure philosophy. Yours requires none
of that. Look at what you already carry:

- **Processes & message passing** — lightweight isolated processes, mailboxes,
  `receive` loops. Elixir calls `spawn` `spawn`, sends with `send/2`, and its
  mailboxes behave identically because they *are* identical.- **Supervision & GenServer** — restart strategies (`:one_for_one`,
  `:rest_for_one`, `:one_for_all`), child specs, fault recovery trees.
  Elixir's `Supervisor`/`GenServer` are thin wrappers over the same
  `supervisor`/`gen_server` modules.
- **Behaviours & distribution** — callback contracts, `-behaviour`
  declarations, transparent clustering via distribution. All present, all
  unchanged underneath.
- **Let-it-crash** — error isolation, fail-fast philosophy, restart to known
  state. If anything, Elixir leans *harder* into this than most Erlang code
  bases do.
- **ETS, Mnesia, `:timer`, `:gen_statem`** — every storage and state primitive
  is callable directly from Elixir as `:ets.new(...)`, `:gen_statem.start(...)`.
- **Functional programming** — immutability, pattern matching, recursion,
  single assignment. The semantics you rely on daily transfer untouched.

None of this needs re-learning. It transfers 1:1 because both languages run
on the same VM and compile to the same bytecode:

```mermaid
flowchart TD
    ER["Erlang<br/>.erl files"] --> BC["BEAM bytecode"]
    EX["Elixir<br/>.ex files"] --> BC
    GL["Gleam"] --> BC
    BC --> VM["Same BEAM VM<br/>schedulers · GC · distribution"]
    VM --> OTP["Same OTP libraries<br/>gen_server · supervisor · ets"]
```

(Gleam is another language on this tree — same runtime, same idea. The point
is not that Elixir is special; it's that the *runtime* is the platform.)

What this means concretely: when you read Elixir code, translate it to the
Erlang you know and you will almost always be right. `%User{name: name}`
pattern-matches like a record. A `GenServer.handle_call/3` clause dispatches
like `gen_server:handle_call/3`. The differences are surface, not substance.

### Reductions: Why Every Process Gets Its Turn

Unchanged — same 4000-reduction preemption slice as Erlang. Canonical home: Ch22 (Processes Deep Dive).

### Distribution: Same spawn, Different Node

Unchanged — cookies, `Node.connect/1`, MFA spawn. Prefer MFAs over closures on remote nodes. Canonical home: Ch22.

## 1.2 Where the Mindset Does Shift

Everything in §1.1 is true and still incomplete: the *runtime* mindset
transfers untouched, but Elixir is a genuinely different culture at the
language layer. Pretending otherwise produces Erlang-flavored Elixir that
fights every library you import. Five shifts follow — none about
concurrency, all about how code gets written and shared.

### Shift 1: Code Is Data — Libraries Extend the Language

In Erlang, the AST is expert territory; `parse_transform`s are rare and
painful enough that nobody builds on them. In Elixir, macros are everyday
library material — `if`, `|>`, `ExUnit.test`, and Ecto's query syntax are
all ordinary functions-and-macros you could have written yourself:

```elixir
# What looks like built-in syntax…               # …is a macro over the same AST
if user.verified?, do: :allow, else: :deny        # Kernel.if/2 — an ordinary macro
test("splits a pair", fn -> ... end)              # ExUnit.Case.test/3
from(u in User, where: u.age > 18)                # Ecto.Query.from/2
```

The practical mindset change: when *you* see repeated boilerplate, the
Erlang instinct is higher-order functions or living with it; the Elixir
instinct is a small macro or adopting a library whose DSL removes it. For
your first months you will mostly *consume* macros (`use`, `import`) — but
you should recognize what they are, because half of what makes Elixir
libraries feel native is that they ship language-shaped APIs (deep dive in
Ch 06).

### Shift 2: Names Carry Contracts

Erlang names describe mechanics; Elixir names encode calling contracts:

| Suffix / shape | Contract | Example |
|----------------|----------|---------|
| trailing `?` | returns a boolean | `Map.has_key?/2`, your own `verified?/1` |
| trailing `!` | raises on failure instead of returning a tuple | `Map.fetch!/2`, `File.read!/1` |
| `foo` / `foo!` pair | same operation, tuple vs raise — caller picks by context | `Map.fetch/2` ↔ `Map.fetch!/2` |

```elixir
iex> Map.fetch(%{a: 1}, :b)      # caller decides what failure means
:error
iex> Map.fetch!(%{a: 1}, :b)     # failure IS exceptional here — crash loudly
** (KeyError) key :b not found in:
      %{a: 1}
```

You will start naming your own functions this way within days — it makes
call sites readable without opening docs.

### Shift 3: `{:ok, _}/{:error, _}` Tuples Are the API Currency

Erlang conventions are heterogeneous — some APIs return tuples, some throw,
some exit. Elixir standardizes: **expected failures are values**
(`{:error, reason}`), exceptions are reserved for bugs and boundary
violations, and process death remains the escalation path — let-it-crash
unchanged. This gives you uniform composition (§2.4's `with` chains three
fallible steps without a single `try`), and it explains the `!` convention
above: bang variants convert the error *value* into the exception your
supervisor eventually sees.

### Shift 4: Data-First APIs, Piped Top-to-Bottom

The whole stdlib puts the *subject* first and the function/callback last —
an ecosystem-wide convention, not a language rule, and precisely what lets
`|>` read top-to-bottom instead of inside-out:

```erlang
%% Erlang: innermost runs first; staging variables fight the flow
Name0 = maps:get(<<"name">>, Json, <<>>),
Name1 = string:trim(Name0),
Name  = string:lowercase(Name1)
```

```elixir
json["name"]        # subject first…
|> String.trim()    # …so each step threads left-to-right, top-to-bottom
|> String.downcase()
```

When you design new functions, put the primary data first and return the
transformed data — your APIs become pipe-able like everyone else's.

### Shift 5: Docs and Tests Are the Culture's Spine

edoc, EUnit, and Common Test exist in Erlang but run opt-in. In Elixir,
`@moduledoc`/`@doc` compile into the `.beam` (Ch 02 §2.1) and publish to
hexdocs.pm on every release; doctests make documented examples executable;
`ExUnit` suites run synchronously by default and opt into `async: true` when
they are process-isolated. Two consequences: documentation
quality is a legitimate *selection criterion* when choosing Hex packages,
and shipping undocumented public functions reads as unfinished work.

### The Habits, Side by Side

| Situation | Erlang instinct | Elixir instinct |
|-----------|-----------------|-----------------|
| Repeated boilerplate | tolerate or extract higher-order fn | consume/write a macro or DSL |
| Helper returning yes/no | `is_valid(Term)` | `valid?(term)` |
| Expected failure | mixed: tuple, throw, or crash | `{:error, reason}`; `!` twin for raise |
| Nested transformations | staging variables, inside-out | pipeline, top-to-bottom |
| Public API hygiene | exports list is the contract | docs + specs + tests are the contract |

None of these are semantic differences — you could write either style in
either language. They are the local grammar of professionalism. Adopting
them is what makes your code feel native to the ecosystem your code will
live in.

## 1.3 What Actually Differs

The genuinely new learning sits in four layers. They build on each other in
this order:

```mermaid
flowchart TD
    L1["1 · Language<br/>.ex syntax · structs · macros · pipes"] --> L2["2 · Tooling<br/>Mix · Hex · ExUnit · ExDoc"]
    L2 --> L3["3 · Libraries<br/>Phoenix · Ecto · Nx · Oban"]
    L3 --> L4["4 · Conventions<br/>product/application style,<br/>contexts, testing culture"]
    style L4 fill:#e8f5e9
    style L1 fill:#fff3e0
```

| Layer | From (Erlang) | To (Elixir) | Effort |
|-------|---------------|-------------|--------|
| Language | `.erl`, records, `-export` | `.ex`, structs, `def`/`defp` | Days |
| Tooling | rebar3, erlang.mk | Mix, Hex, ExUnit, ExDoc | Days |
| Libraries | OTP apps, jiffy, cowboy | Hex packages: Phoenix, Ecto, Nx... | Weeks |
| Conventions | infrastructure style | product/application style | Ongoing |

Why the effort column matters: layers 1–2 are *days* — mechanical translation
with occasional surprises (strings! §2.7). Layer 3 is weeks only because it's
*breadth* — each library individually is approachable, since every Hex
package is an OTP application you can already read. Layer 4 never ends, just
like idiomatic Erlang never stopped evolving for you.

> **From Erlang you know:** the hard 80% (BEAM + OTP) is done. The remaining
> 20% is surface area, not depth.

## 1.4 Your Skills, Mapped to New Domains

Every OTP skill has direct applications across the Elixir ecosystem. Read
this table as a menu of destinations, not a syllabus:

| Your OTP Skill | Elixir Ecosystem Application |
|----------------|------------------------------|
| GenServer / Supervision | Phoenix LiveView (stateful connections), Nerves device trees |
| Distribution / `:rpc` | Multi-node Phoenix, clustered Nx serving, edge ↔ cloud |
| Message passing | Broadway pipelines, GenStage flow, PubSub real-time |
| Fault isolation | Oban job retries, LiveView crash recovery, device watchdogs |
| ETS / Mnesia | Explorer dataframes, Nx tensor caches, Phoenix.PubSub |

Concrete anchors for those rows:

- A LiveView process *is* a GenServer whose mailbox receives DOM events — if
  you've written a `handle_call` counter, you've written half a chat app.
- Broadway's backpressure is demand accounting between processes — credit
  management you could hand-write with raw messages.
- Nerves device watchdogs are supervisors watching GenServers that wrap
  hardware — your `:one_for_one` instincts apply to a Raspberry Pi.

This table is the thesis of the whole book. **The question isn't "Should I
learn Elixir?" — it's "Which of these domains do I want to apply my OTP skills
to?"**

## 1.5 Not a Replacement Story

Do not frame Elixir as "a nicer Erlang." Frame it as an **ecosystem expansion
around the BEAM**:

- Did Erlang stop being good? No — it was never not good. Telecom-grade
  systems still ship in pure Erlang, and nothing here suggests abandoning it.
- The ecosystem around the BEAM keeps expanding: web frameworks, data
  pipelines, embedded devices, numerical computing. Each expansion is built
  *on* OTP, not instead of it.
- Your existing knowledge lets you participate immediately — you skip the
  "learn processes" phase entirely and start at the domain layer.

```mermaid
flowchart TD
    OTP["Erlang / OTP<br/>what you already master"] --> EX["Elixir<br/>types · tooling · composition"]
    EX --> WEB["Web<br/>Phoenix · LiveView"]
    EX --> DATA["Data<br/>Ecto · Oban"]
    EX --> EDGE["Edge<br/>Nerves · AtomVM"]
    EX --> MOB["Mobile<br/>Mob · Dala"]
    EX --> AI["AI<br/>Nx → EXLA / EMLX"]
```

Each branch is an application domain where the leaves are libraries — all
running on the same trunk you already know.

## 1.6 Same Terms, Same Ordering — New Names

Same BEAM terms, same ordering, same comparison — Elixir adds `Kernel` wrappers (`:hello`, `%{}`, `Process`). Unchanged — see Ch22 for the full term table and ordering rules.

```elixir
iex> is_atom(:hello) && is_atom(true)
true                          # booleans ARE atoms, same as Erlang
```

> **From Erlang you know:** `erlang:term_to_binary`, record/tuple ordering,
> and structural `<`/`==` carry over untouched.

### GC You Never Configure: One Heap Per Process

Unchanged — per-process generational heaps, no global stop-the-world; large binaries share a ref-counted heap. Canonical home: Ch22.

## 1.7 Truthy/Falsy: One Small Semantic Difference

Here is the one place where intuition can betray you. Elixir adds a concept
Erlang doesn't have: **truthiness**.

```mermaid
flowchart TD
    V["a value"] --> Q{"is it false or nil?"}
    Q -->|"yes"| FALSY["falsy<br/>only these two exist"]
    Q -->|"no"| TRUTHY["truthy<br/>including 0, #quot;#quot;, [], :ok"]
    TRUTHY --> REL["relaxed ops: && · || · !<br/>pass through fine"]
    FALSY --> REL2["relaxed ops take the other branch"]
    STRICTOPS["strict ops: and · or · not"] -.->|"raise BadBooleanError<br/>on non-booleans"| X["error"]
    style FALSY fill:#ffebee
    style TRUTHY fill:#e8f5e9
```

- A value is *truthy* when it is neither `false` nor `nil`
- A value is *falsy* when it is either `false` or `nil`

That's the entire rule. Crucially, there is **no implicit coercion** like
C/Python/JS: `0`, `""`, `[]`, and `:ok` are all truthy. Coming from Erlang
this is actually *more* predictable than JS-style truthiness — the falsy set
has exactly two members.

The operators split along this line:

```elixir
iex> 0 and true        # strict operators demand a real boolean ON THE LEFT
** (BadBooleanError) expected a boolean on left-side of "and", got: 0

iex> true and 0        # left side IS a boolean → right side returned as-is
0                      # (no check on the right — same as Erlang's andalso)

iex> 0 && :fallback    # relaxed operator uses truthiness; 0 is truthy
:fallback
```

Practical guidance:

- Strict boolean operators `and/or/not` require the **left operand** to be a
  real boolean (raise `BadBooleanError` otherwise); when the left side is
  `true`/`false` they return the right operand untouched — semantically
  identical to Erlang's `andalso/orelse`. Use them when both sides should
  *be* booleans.
- Relaxed operators `&&/||/!` work on any value via truthiness. Idiomatic
  Elixir uses them constantly for defaults and guards: `get_env("X") || "default"`.
- Pattern matching remains the primary control flow — truthiness is a
  convenience at the edges, not a replacement for matching on shapes.

## 1.8 Links and Monitors in Elixir Spelling

Semantics are byte-for-byte Erlang's; only surface syntax differs. Unchanged — see Ch22 for trap_exit, `:DOWN`, and supervision assembly.

| Primitive | Direction | Signal | Elixir spelling |
|-----------|-----------|--------|-----------------|
| Link | bidirectional | an exit kills all linked processes | `spawn_link/1` |
| Monitor | unidirectional | `{:DOWN, ref, :process, pid, reason}` msg | `Process.monitor/1` |

> **From Erlang you know:** because it is one VM, tooling crosses language
> boundaries freely. `:observer.start()` in an IEx session renders Elixir
> and Erlang applications indistinguishably — Elixir modules simply appear
> under their atom names (`:"Elixir.MyApp.Worker"`). Attach it to a mixed
> cluster and no view tells the languages apart.

## Explore More

- [Elixir Kernel docs](https://hexdocs.pm/elixir/Kernel.html) — skim the
  invariants and guards sections; see how many are annotated as Erlang BIFs
- [Compatibility and deprecations](https://hexdocs.pm/elixir/compatibility-and-deprecations.html) —
  which OTP versions pair with which Elixir releases
- Ch22 for reductions, term ordering, per-process GC, and links/monitors exercises

## Checkpoint

Before Chapter 2, confirm you can answer:

1. Which runtime do both languages compile to? *(BEAM bytecode on the same VM)*
2. Name three OTP concepts that transfer without modification.
3. Which four layers make up the actual learning curve?
4. Why is "nicer Erlang" the wrong framing?
5. What are Elixir's two falsy values, and which operators respect them?
6. Name three mindset shifts from §1.2 that are cultural rather than
   semantic.

<details><summary>Answers</summary>

1. BEAM bytecode on the same VM.
2. Processes and messages, supervision trees, links/monitors, the error
   kernel (let it crash), reductions and preemption, distribution, term
   ordering, per-process heaps.
3. Language → Tooling → Libraries → Conventions (§1.3).
4. Because it implies you must unlearn working instincts (single assignment,
   mutable-ish idioms) rather than just learn new syntax.
5. `false` and `nil`. `&&`/`||` respect them; `and`/`or` raise on them as
   the left operand.
6. Macros as a DSL tool; `{:ok, _}/{:error, _}` plus `!` twins as the
   contract currency; data-first APIs that pipe; docs/specs/tests as the
   spine of a package.

</details>

**Next:** [Chapter 2 — Syntax Translation Guide](02-syntax-translation-guide.md)
