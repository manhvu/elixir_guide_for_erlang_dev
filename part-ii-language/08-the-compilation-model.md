# Chapter 8 — The Compilation Model

An Erlang developer already knows the destination: BEAM bytecode. This
chapter confirms there is no runtime surprise waiting — and shows exactly
where Elixir adds steps.

## 8.1 From `.ex` to Execution

```mermaid
flowchart TD
    SRC["Elixir source (.ex)"] --> AST["Parse → AST"]
    AST --> EXP["Macro expansion<br/>← Ch 06 lives here"]
    EXP --> LOW["Lowered to Erlang/BEAM code"]
    LOW --> BC["BEAM bytecode (.beam)"]
    BC --> VM["BEAM VM / OTP"]
    VM --> P["Processes<br/>schedulers · GC<br/>distribution"]
```

Steps at a high level:

1. **Parse** — source becomes the internal AST representation
2. **Macro expansion** — macros execute at compile time, transform/generate
   code (types from Ch 07 are checked around here too)
3. **Compilation** — resulting program compiled to BEAM-compatible modules
4. **`.beam` output** — same file format Erlang produces
5. **Runtime** — OTP executes them exactly as Erlang modules

You can prove identity to yourself:

```bash
mix compile
erl -pa _build/dev/lib/hello/ebin
1> code:which('Elixir.Hello').          % → "…/Elixir.Hello.beam"
2> 'Elixir.Hello':module_info().        % exports, attributes — a normal BEAM module
3> 'Elixir.Hello':add(1, 2).            % call it like any Erlang module
```

(Note the quoted module name: in an Erlang shell, unquoted `Hello` parses
as a *variable* — Elixir modules are always addressed as
`'Elixir.Name'` from Erlang.)

Your Elixir module is callable from Erlang as any other module — because it
*is* one. (Names are atoms like `:"Elixir.Hello"`.)

### Inside the `.beam`: Chunks

A `.beam` file is a container of named chunks — and `beam_lib` opens it
from either language. From an Erlang shell:

```erlang
1> beam_lib:chunks("Elixir.Hello.beam", [attributes, compile_info, exports]).
{ok,{'Elixir.Hello',
     [{attributes,[{vsn,[...]}]},
      {compile_info,[{version,"10.0.3"},
                     {options,...},
                     {source,"…/lib/hello.ex"}]},
      {exports,[{'__info__',1},{add,2},{module_info,0},{module_info,1}]}]}}
```

(`beam_lib:chunks/2` accepts the standard *aliases* — `abstract_code`,
`attributes`, `compile_info`, `exports`, `imports`, … — not raw chunk IDs.)

Chunks worth knowing by name:

| Chunk | Content |
|-------|---------|
| `Dbgi` (`debug_info`) | debug info — the source of `abstract_code` reconstruction |
| `CInf` (`compile_info`) | compiler version, options, source path, timestamp |
| `ExpT` (`exports`) | the interface Erlang tooling dispatches on |

Ask for `abstract_code` and you get the **expanded** program: macros from
Ch 06 are gone by now, and types were checked around Ch 07's stage. The
forms come back as Erlang `erl_parse` trees, because at that point the
code *is* Erlang-shaped. One caveat: Elixir stores debug info in its own
format, so `abstract_code` needs the Elixir compiler backend on the code
path — run the query from `iex`/`mix`, or add Elixir's `elib` to an
`erl` session, or you'll get `{error, {missing_backend, _, elixir_erl}}`.

### Prove It: Disassemble Both Sides

`beam_disasm` opens Elixir-produced `.beam` files exactly like any other,
because there is no "other". Compile `defmodule Hello do
def add(a, b), do: a + b end`, then from an Erlang shell:

```erlang
1> {beam_file, M, _Exports, _Attrs, _Compile, Funs} =
    beam_disasm:file("Elixir.Hello.beam").
2> {function, add, 2, _Label, Asm} = lists:keyfind(add, 2, Funs).
3> io:format("~p~n", [Asm]).
[{label,10},
 {line,[{location,"hello.ex",2}]},
 {func_info,{atom,'Elixir.Hello'},{atom,add},2},
 {label,11},
 {gc_bif,'+',{f,0},2,[{x,0},{x,1}],{x,0}},
 return]
```

The hot path is two instructions: put both arguments through the same
GC-safe `+` BIF your Erlang code compiles to (the `func_info` preamble is
standard export trampoline boilerplate, present in every module).
Hand-write the twin in pure Erlang (`add(A, B) -> A + B.`), disassemble it,
and the opcode sequence matches modulo label numbers and line info. The
only meaningful difference anywhere in either file: the module atom reads
`'Elixir.Hello'`.

## 8.2 `.ex` vs `.exs`

| Extension | Purpose | Execution |
|-----------|---------|-----------|
| `.ex` | Application code | Compiled to `.beam` by `mix compile` |
| `.exs` | Scripts, tests, config | Interpreted AST directly (no bytecode written) |

Roughly analogous to compiled modules vs escripts. Tests (`test/**/*_test.exs`)
and config files stay `.exs`; everything shipped stays `.ex`.

When you bypass Mix, `elixirc` takes the same options the compiler exposes
through `mix compile`:

```bash
$ elixirc --warnings-as-errors --no-docs -o ebin lib/hello.ex
$ ls ebin
Elixir.Hello.beam
```

Useful flags: `--docs`/`--no-docs` (embed the documentation chunk),
`--debug-info`/`--no-debug-info` (embed what `abstract_code`
reconstruction needs — keep it on unless deliberately stripping), and
`--warnings-as-errors` for CI parity with Ch 07's workflow.

## 8.3 What Is Identical at Runtime

Nothing below the language layer changed:

- **Preemptive scheduling** — reductions-based, per process
- **Per-process heaps & GC** — no stop-the-world pauses
- **Distribution** — same EPMD/Dist protocol; nodes cluster identically
- **OTP behaviours** — GenServer/supervisor semantics byte-for-byte
- **Hot code loading** — two-version module model intact

Mental model:

```mermaid
flowchart TD
    EX["Elixir"] --> CM["compiled modules"]
    CM --> BEAM["BEAM"]
    BEAM --> OTP["OTP runtime"]
    OTP --> R["processes · schedulers ·<br/>supervision · distribution"]
```

### Code Loading: Two Versions, Same Rules

Modules load **interactively** (on demand from the code path — your dev
shell) or **embedded** (everything up front at boot — what releases use;
Ch 09's `RELEASE_MODE` flips it). Either way the two-version model holds:
each module has at most a *current* and an *old* incarnation. Redefine a
module and the new code becomes current immediately, while any process
still executing the old incarnation keeps running it until
`:code.purge/1` retires that copy:

```elixir
iex> defmodule Hello, do: (def v, do: :first)
iex> Code.compiler_options(ignore_module_conflict: true)
iex> defmodule Hello, do: (def v, do: :second)
iex> Hello.v()
:second
```

Same machinery an Erlang hot upgrade lives inside — `l(Hello)` performs
the redefine-and-purge dance from an Erlang shell — reached here through
`defmodule` re-evaluation. Ch 09 §9.8 shows processes being walked across
versions deliberately, `code_change` and all.

## 8.4 Where Kernel Meets `:erlang` (BIF Inlining)

Many Kernel functions are **inlined by the compiler into their Erlang
counterparts** in the `:erlang` module — the BIFs you already know. Capture a
guard and you can see it directly:

```elixir
iex> &Kernel.is_atom/1
&:erlang.is_atom/1

iex> &Kernel.byte_size/1
&:erlang.byte_size/1
```

This is why guards are cheap, why they're allowed in match contexts, and why
`Kernel`'s docs mark functions "inlined by the compiler." The same applies to
operators: `+`, `<`, `==` compile to `:erlang` arithmetic and comparison.

One asymmetry to respect: **special forms** (`defmodule`, `def`, `quote`,
`case`, `=`, `<<>>`, ...) live in `Kernel.SpecialForms` — they're always
imported and *cannot be excluded or overridden*. They aren't functions at
all; they're the language's irreducible core, handled directly by the
compiler.

## 8.5 Compile-Time Dependencies & Incremental Recompiles

Edit one module, watch Mix recompile ten — this is Mix's dependency graph
at work, and it has no Erlang-make analogue worth missing. While compiling
each file, the compiler records what that file *depends on to compile*:

| Dependency kind | Created by | Consequence |
|-----------------|-----------|-------------|
| compile-time | `import`, `require`, macro calls, `defstruct` expansion, behaviours | changing the source forces recompiling dependents |
| runtime | plain remote calls (`OtherMod.fun(...)`) | no recompilation of callers |

The struct case surprises everyone once: `%User{}` patterns compile the
struct's field layout into the *using* module (§5.4), so editing
`User`'s `defstruct` correctly triggers recompilation of every module
that pattern-matches it. The graph is derived by the compiler — not
hand-maintained in a makefile.

Inspect and manage it:

```bash
mix xref graph --label compile-connected      # files whose compilation cascades
mix xref graph --sink lib/my_app/user.ex      # who recompiles when user.ex changes
mix xref unreachable                          # remote calls to undefined modules
```

Practical rule: keep macros, imports, and structs out of low-stability
modules; put them behind small facade modules so the cascade stops there.
A shrinking `compile-connected` set is the health metric for large
codebases' build times.

## 8.6 Key Takeaway

> **Elixir changes the programming experience more than it changes the
> runtime model.**

That is why migration cost stays low: your operational knowledge — observer,
crash dumps, `:sys.get_state`, distribution debugging — applies unchanged.
And when you later attach native runtimes (Part IV: XLA, MLX, llama.cpp),
they slot in beside the BEAM through Ports/NIFs, exactly as they would from
Erlang.

## Explore More

- [Compilation model notes](https://hexdocs.pm/elixir/syntax-reference.html#the-abstract-format) —
  the abstract format your code becomes after parsing
- [`Code` module](https://hexdocs.pm/elixir/Code.html) — `compile_string`,
  `quoted_to_algebra`; program the compiler yourself for a day
- [`mix xref`](https://hexdocs.pm/mix/Mix.Tasks.Xref.html) — the full graph
  command reference behind §8.5's recompilation management
- [BEAM module docs (`:code`, `:compile`)](https://www.erlang.org/doc/apps/compiler) —
  the Erlang-side view of the same pipeline
- Exercise idea: compile a tiny `.ex` by hand with
  `elixirc`, then inspect the `.beam` with
  `beam_lib:chunks("Elixir.Hello.beam", [abstract_code])` from an Erlang shell

## Checkpoint

1. Where do macros sit relative to type checking?
2. Which extension would you give a one-off ops script? A library module?
3. How can an Erlang shell call your Elixir module?
4. Why does editing a struct's `defstruct` force recompilation of modules
   that merely pattern-match it?

<details><summary>Answers</summary>

1. Macros expand after parsing; type checking operates on expanded forms
   (Ch 07 diagnostics reference expanded call sites).
2. Script: `.exs`. Library module: `.ex`.
3. Add its `_build/<env>/lib/*/ebin` to the path and call
   `'Elixir.MyModule':fun(Args).` from the Erlang shell (or
   `:"Elixir.MyModule".fun(args)` from Elixir).
4. `%Struct{}` patterns embed the field layout at each using module's
   compile time (a compile-time dependency), so dependents must recompile
   to see the new layout.
</details>

**Next:** [Chapter 9 — Mix, Releases & Running OTP Apps](09-mix-releases-and-running-otp-apps.md)
