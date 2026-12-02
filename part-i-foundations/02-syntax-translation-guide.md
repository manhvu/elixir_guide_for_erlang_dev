# Chapter 2 — Syntax Translation Guide

For Erlang developers the biggest perceived barrier is syntax. Reality: the
concepts are identical; only keywords and surface forms differ. This chapter
is your translation dictionary — read it once, then keep it as a reference.

How to use it: each section pairs a concept table with side-by-side code.
The tables are for lookup; the code is for building intuition.

## 2.1 Code Organization

| Concept | Erlang | Elixir |
|---------|--------|--------|
| File extension | `.erl` | `.ex` / `.exs` |
| Module declaration | `-module(name).` | `defmodule Name do ... end` |
| Export functions | `-export([fun/arity]).` | `def fun(args)` (public by default) |
| Private functions | Not exported | `defp fun(args)` |
| Include files | `-include("file.hrl").` | Not needed (`import`/`alias`) |
| Module attributes | `-define(MACRO, value).` | `@attribute value` |
| Comments | `% comment` | `# comment` |

**Erlang** — annotated:

```erlang
-module(math).              % module name = file name = atom
-export([add/2, sub/2]).    % opt-in exports; nothing public by default

-define(DEFAULT, 0).        % compile-time macro constant

add(A, B) -> A + B.
sub(A, B) -> A - B.
```

**Elixir** — same program:

```elixir
defmodule Math do           # CamelCase alias; compiles to atom :"Elixir.Math"
  @default 0                # module attribute — inlined at compile time

  def default, do: @default

  def add(a, b), do: a + b   # def = exported (public) by default
  def sub(a, b), do: a - b

  defp private_fun, do: :ok  # defp = private, invisible outside this module
end
```

Two mental flips worth noting:

1. **Visibility inverts.** Erlang is private-by-default (`-export` opts in);
   Elixir is public-by-default (`defp` opts out). Idiomatic Elixir still keeps
   most functions `defp` — treat public surface as deliberate API design.
2. **Module names are aliases.** `MyApp.Utils` is sugar for the atom
   `:"Elixir.MyApp.Utils"`; nested naming is convention plus aliasing,
   covered in §2.2. There are no dotted atoms like `my_app_utils`.

`.ex` vs `.exs`: `.ex` compiles to BEAM files on disk (your application);
`.exs` is *script* form — evaluated directly, nothing written to disk
(tests, config, Mix files). Like `.erl` vs running `erl -s ...` one-offs,
but first-class in tooling.

### Attributes vs Macros: What Happens at Compile Time

`@attribute` succeeds `-define`, but the mechanics differ in one useful way:
a `-define` performs *textual substitution* wherever invoked; an attribute
stores a **value** (an Elixir term, or quoted code) evaluated once, then
inlined at each reference:

```elixir
defmodule Config do
  @ttl 60                       # a plain value — inlined at every use
  @routes [:health, :metrics]   # lists, maps — any term works

  def ttl, do: @ttl             # compiles down to the literal 60

  def fresh?(now, seen) when now - seen <= @ttl, do: :fresh
  def fresh?(_, _), do: :stale  # attributes are legal IN GUARDS — by the
end                             # time guards elaborate, @ttl IS 60
```

Two power tools ride the same mechanism: `accumulate: true` (collects repeats — Ch07 §7.4 builds one) and `persist: true` (writes into `.beam` metadata). `@moduledoc`/`@doc` are separate — they feed Ch03's ExDoc flow.

## 2.2 Modules, Imports, Constants

| Concept | Erlang | Elixir |
|---------|--------|--------|
| Define module | `-module(name).` | `defmodule Name do ... end` |
| Alias long name | Manual | `alias MyApp.LongModule, as: Short` |
| Import functions | Not built-in | `import Module, only: [fun: arity]` |
| Require macros | `-include_lib(...)` | `require Module` |
| Compile-time constant | `-define(PI, 3.14).` | `@pi 3.14` |

Four distinct tools replace Erlang's single `include` mechanism:

- **alias** — rename a module for qualified calls: `alias MyApp.Long.Module`
  lets you write `Module.run/1`. Zero runtime effect; pure naming.
- **import** — bring functions into local scope so they're called unqualified.
  Restrict with `only:`/`except:` to keep provenance readable.
- **require** — makes a module's *macros* available (macros must be
  required before use — the compiler needs to expand them).
- **@attribute** — compile-time constants and annotations, the `-define`
  successor (plus metadata roles like `@doc`, `@spec`, `@impl`).

Side-by-side retry utility:

```elixir
defmodule MyApp.Utils do
  @max_retries 3                    # inlined wherever referenced — same
                                    # expansion semantics as -define

  def retry(_fun, 0), do: {:error, :max_retries}   # clause 1: base case
                                                   # (pattern on arg count!)
  def retry(fun, n) do                             # clause 2: recursive case
    case fun.() do                                 # note: anonymous fns call
      :ok -> :ok                                   #       with .()
      _ -> retry(fun, n - 1)
    end
  end
end
```

The Erlang twin you'd write (`retry(F, N) -> case F() of ... end`,
clauses and all) has an identical recursion shape: pattern-matching-on-
clauses, first clause the base case. Differences are punctuation: no
terminating dot, clauses separated implicitly by newline, `fun.()` instead of
`(Fun)()`.

> **From Erlang you know:** module attributes compile to the same constants
> mechanism as `-define`. `@max_retries 3` is inlined at expansion time.

## 2.3 Records → Structs

Structs are maps with a compile-time-checked `__struct__` field. They replace
records with better pattern matching, enforced keys, and protocol dispatch
(Ch 05):

| Concept | Erlang (Records) | Elixir (Structs) |
|---------|------------------|------------------|
| Definition | `-record(user, {name, age}).` | `defstruct [:name, :age]` inside a module |
| Creation | `#user{name = "Alice"}` | `%User{name: "Alice"}` |
| Access | `User#user.name` | `user.name` |
| Update | `User#user{age = 31}` | `%{user \| age: 31}` |
| Pattern match | `#user{name = Name} = R` | `%User{name: name} = user` |
| Defaults | `-record(user, {name = "", age = 0})` | `defstruct name: "", age: 0` |
| Required keys | No | Yes (`@enforce_keys`) |

```elixir
defmodule User do
  @enforce_keys [:id]            # compile error if :id missing at construction
  defstruct [:id, name: "", age: 0]
end

# Multi-clause accessors read exactly like record guards:
def get_name(%User{name: name}), do: name

def update_age(%User{} = user, new_age) do
  %{user | age: new_age}         # update syntax: raises if key doesn't exist
end
```

Three upgrades over records to appreciate:

1. **One struct per module** — the module becomes home to related functions
   (constructors, domain logic), not just data.
2. **`@enforce_keys`** turns "forgot to set the field" into a compile-time
   crash instead of a runtime `undefined`.
3. Structs participate in protocols (§5.2) and get pretty inspection for free.

### Structs Under the Hood: Just a Tagged Map

A struct is a map with a `__struct__` key — e.g. `%User{id: 1}` matches `%{name: name}` but match `%User{}` or guard `is_struct/2` when type matters. Canonical home: Ch05 §5.4.

## 2.4 Control Flow & Functions

Anonymous functions use `fn` instead of `fun`; clauses separate with newlines
instead of `;`; no terminating dot. Everything below is iex-runnable:

```elixir
# Anonymous function with multiple clauses — matches like any function head:
fun = fn
  {:ok, value} -> value
  {:error, reason} -> raise reason
end

fun.({:ok, 42})          #=> 42     # NOTE the .() call syntax for anonymous fns

# case — like Erlang's but semicolon-free; each arrow-clause on its own line
case File.read("config.txt") do
  {:ok, body} -> body
  {:error, :enoent} -> "default"
end

# try/catch/after — note the extra rescue arm for exceptions (Elixir adds
# structured exceptions ON TOP of Erlang's throw/exit/error classes):
try do
  raise "oops"
rescue
  e in RuntimeError -> "handled: #{e.message}"   # exceptions → rescue
catch
  :exit, reason -> handle_exit(reason)           # exits → catch (as in Erlang)
after
  :cleanup                                       # always runs
end
```

### Error Classes: throw, exit, raise Map Cleanly

Elixir keeps all three Erlang error classes and adds a friendlier front
door for the `error` class. Full mapping:

| Erlang construct | Class | Elixir home |
|------------------|-------|-------------|
| `throw(Term)` | `:throw` | `throw(term)` + `catch` arm |
| `exit(Reason)` | `:exit` | `exit(reason)` + `catch :exit, r ->` |
| `erlang:error(R)`, badmatch, ... | `:error` | `raise` + `rescue` arm |

`rescue` is sugar over `catch :error` that unwraps exception structs:

```elixir
try do
  raise ArgumentError, message: "bad input"
rescue
  e in ArgumentError -> {:caught_error, e.message}
end
#=> {:caught_error, "bad input"}
```

Style rule: `raise`/`rescue` for your APIs; `throw` for non-local returns; `exit` stays a shutdown signal.

`if` is a macro built on `case`, with an optional `else` block.
`Kernel.unless/2` was **soft-deprecated in 1.18** — it still compiles with no
warning, and `mix format --migrate` rewrites it to `if not ...` — but the style
guide discourages it: `unless` reads as "if not", and `unless ... else` is
actively confusing because the `else` branch is the "positive" case. Prefer
`if not ...` or an explicit `case`.

### `with`: Chain Fallible Steps Without Nesting

The idiomatic answer to Erlang's most common nesting pattern — a staircase
of `case`s threading `{:ok, _}` through several steps:

```erlang
%% Erlang: each step nests one level deeper
load(Path) ->
    case file:read_file(Path) of
        {ok, Body} ->
            case string:to_integer(string:trim(Body)) of
                {Int, []} when Int > 0 -> {ok, Int};
                _ -> {error, not_an_integer}
            end;
        {error, Reason} -> {error, Reason}
    end.
```

```elixir
defmodule ConfigLoader do
  # each <- step runs, then pattern-matches its result;
  # ANY mismatch drops straight to the else block
  def load(path) do
    with {:ok, body} <- File.read(path),
         {int, ""} <- Integer.parse(String.trim(body)),
         true <- int > 0 do
      {:ok, int}
    else
      :error -> {:error, :not_an_integer}       # Integer.parse miss
      false -> {:error, :must_be_positive}
      {:error, reason} -> {:error, reason}      # File.read failure
    end
  end
end

iex> ConfigLoader.load("missing.txt")
{:error, :enoent}
iex> ConfigLoader.load("/tmp/ttl.txt")           # containing "-5\n"
{:error, :must_be_positive}
```

Reading rules: `pattern <- expr` binds on match, short-circuits into `else` with the unmatched value on miss; no `else` returns the fall-through as-is. One fallible call → `case`; two+ sharing handling → `with`.

### Capture Syntax — Read It Before You Need It

You will meet `&` everywhere in Elixir. Two forms, one idea — reference a
function without calling it:

```elixir
&(&1 + 1)          # anonymous capture: fn x -> x + 1 end
                   #   &1, &2… are positional args

&is_atom/1         # named capture: the existing function is_atom/1
                   #   module-qualified, arity explicit

Enum.filter([1, :a, 2, :b], &is_atom/1)  #=> [:a, :b]
Enum.map([1, 2], &(&1 * 10))             #=> [10, 20]
```

This replaces Erlang's `fun X -> X * 10 end` and `fun lists:max/1` references.

Restriction: `&` captures functions only, never macros (`Integer.is_even/1` is a guard — use `&(rem(&1, 2) == 0)` or `fn n -> Integer.is_even(n) end`).

### Captured Functions with Bound Args

Four ideas share that phrase — table for lookup, Ch26 for the full rule set:

| Concept | Example | What's captured/bound? |
|---------|---------|------------------------|
| Function capture | `&String.upcase/1` | The function itself, no args |
| Closure | `fn x -> x + n end` | Variable `n` from outer scope |
| Partial application | `fn x -> add.(10, x) end` | Argument `10` |
| Capture with placeholder | `&(&1 + 10)` | `10` fixed; `&1` still variable |

Headline example: `add_10 = &add.(10, &1); add_10.(5) #=> 15` — bound `10`, dynamic `&1`.

### Reading `&(...)` — Placeholders, Arity, and Bound Values

Outer `&` makes the function; `&1`/`&2` are its args — `&(&1 + &2)` is `fn a, b -> a + b end`. Highest placeholder is the arity. Wrap bodies in parens: `&(&1 + &2)`.

### Guards (`when`) — Same Idea, Richer Library

Guards work exactly like Erlang's. `Kernel` auto-imports ~40 guard-safe functions (`is_integer/1`, `byte_size/1`, `div/2`, `hd/1`, `self()`…):

```elixir
def drive(%User{age: age}) when age >= 16 do
  :allowed
end
```

Compose reusable fragments with `defguard` (expands inline, stays guard-legal).

### Numbers: `/` Is Always Float Division

A classic stumble even for Erlang devs who assumed parity. Kernel docs are
explicit: `/` returns a float; integer division needs `div/2`, remainder
`rem/2`; power is `**`; both divisions by zero raise `ArithmeticError`:

```elixir
iex> 5 / 2        #=> 2.5
iex> 5 / 1        #=> 5.0   ← always float, even when evenly divisible!
iex> div(5, 2)    #=> 2
iex> rem(5, 2)    #=> 1
iex> 2 ** 10      #=> 1024
iex> round(3.6)   #=> 4      (Kernel — returns an integer)
iex> trunc(3.6)   #=> 3
iex> Float.floor(3.6)  #=> 3.0   (Float module — returns a float)
iex> Float.ceil(3.6)   #=> 4.0
```

### Equality: `==` vs `===`

Same distinction as Erlang's `==` vs `=:=` family, different symbols:

```elixir
iex> 1 == 1.0      #=> true   (numeric comparison across int/float)
iex> 1 === 1.0     #=> false  (strict match comparison)
iex> 1 !== 1.0     #=> true
```

Translation line: map Erlang `=` (match) → Elixir `=`; map `==`/`!=` →
same symbols; map `=:=`/`=/=` (exact) → `===`/`!==`.

### Pinning: Everywhere a Pattern Appears

`^var` matches against an existing binding in any pattern position (`case`, `receive`, `fn`). No pinning in `def` heads — no enclosing scope. Full rules: Ch26.

### Sigils — Literals With a Twist

Lowercase interpolates (`~s`), uppercase is raw (`~S`); `~w`/`~r`/`~D`/`~T`/`~N`/`~U` cover words, regex, dates:

```elixir
iex> ~c"hello"            # charlist — what Erlang calls "string"
~c"hello"
iex> ~s"hello #{1 + 1}"   # string with interpolation
"hello 2"
iex> ~w(a b c)            # word list — splits on whitespace
["a", "b", "c"]
iex> ~r/\d+/              # Regex struct
~r/\d+/
```

### Interpolation vs `io_lib:format`

`#{}` interpolates via `String.Chars`; `inspect/1` handles any term; `:io_lib.format` stays for widths/precision.

## 2.5 The Pipe Operator

The single most visible ergonomic change. Instead of nesting inside-out —
where you read the *last* operation first:

```erlang
Result = lists:sum(                        %% ③ outermost = LAST step
           lists:map(fun(X) -> X * 2 end,  %% ② middle
                     lists:filter(fun(X) -> X > 5 end,
                                  lists:seq(1, 10)))).  %% ① innermost = FIRST
```

You thread left-to-right, top-to-bottom, passing each result as the
**first argument** of the next call:

```mermaid
flowchart LR
    R["1..10<br/>(range)"] -->|"filter &(&1 > 5)"| A["[6, 7, 8, 9, 10]"]
    A -->|"map &(&1 * 2)"| B["[12, 14, 16, 18, 20]"]
    B -->|"sum()"| C["80"]
```

```elixir
result =
  1..10
  |> Enum.filter(&(&1 > 5))
  |> Enum.map(&(&1 * 2))
  |> Enum.sum()
#=> 80
```

Mechanics worth internalizing once: `x |> f(y)` rewrites to `f(x, y)`. That
works because Enum functions deliberately take the collection *first* —
argument order across the stdlib is designed for piping. Same semantics as
threading through staged variables in Erlang, but readable top to bottom.
You will see pipes everywhere; they are the ecosystem's house style.

## 2.6 Quick Reference: Keyword Mapping

| Erlang | Elixir | Notes |
|--------|--------|-------|
| `module` | `defmodule` | |
| `export` | public by default | Use `defp` for private |
| `import` / `include` | `import` / `alias` / `require` | More granular, no headers |
| `define` | `@attribute` | Module attributes |
| `if` / `case` / `receive` | `if` / `case` / `receive` | Similar |
| `fun(X) -> ... end` | `fn x -> ... end` | |
| `begin` / `end` | `do` / `end` | |
| `;` clause separator | none | Clauses separated by pattern |
| `.` terminator | none | Line-based |
| `=` match | `=` match | Same operator, same semantics |
| `record` | `defstruct` | Structs are checked maps |
| `try/catch/after` | `try/rescue/catch/after` | `rescue` for exceptions |
| atoms `'my_atom'` | `:my_atom` | Same runtime representation |
| `"string"` (list of ints) | `"string"` (UTF-8 binary!) | See gotchas below |

## 2.7 Gotchas Specific to Erlang Developers

Each gotcha below has bitten every migrating Erlang dev at least once —
better here than in production.

**1. Strings are binaries by default.**

This is THE gotcha. The word `"string"` means opposite things:

```mermaid
flowchart TD
    Q{"double or single quotes?"}
    Q -->|"#quot;abc#quot;"| BIN["UTF-8 BINARY<br/><<97, 98, 99>><br/>Elixir's default #quot;string#quot;<br/>≈ Erlang <<#quot;abc#quot;>>"]
    Q -->|"'abc' (deprecated) or ~c#quot;abc#quot;"| CL["CHARLIST<br/>[97, 98, 99]<br/>list of codepoints<br/>≈ Erlang #quot;abc#quot;"]
```

```elixir
iex> byte_size("abc")          # binary: size in bytes
3
iex> "abc" == <<"abc">>
true
iex> ~c"abc" ++ ~c"d"          # charlist: plain list ops work
~c"abcd"
```

Charlists exist mainly for Erlang interop (some OTP APIs want them) — reach
for `~c""` when you need them explicitly. Bare single-quoted literals like
`'abc'` still work, but Elixir emits a deprecation warning for them; write
`~c"..."` in new code and run `mix format --migrate` to convert an existing
codebase.

**1b. Binaries are bit-precise, and mostly unchanged.** If you parse
protocols, write codecs, or read `binary_to_term` payloads, this is the one
Elixir syntax that is *nearly identical* to Erlang — worth confirming rather
than relearning. Only the spellings change:

```erlang
%% Erlang
<<Len:16/big-unsigned-integer, Rest/binary>> = Frame,
<<X:32/little-float>> = Body,
Bits = <<1:3, Rest2/bitstring>>.
```

```elixir
# Elixir — same bytes, different punctuation
<<len::16, rest::binary>> = frame
<<x::little-float-32>> = body
<<1::size(3), rest2::bitstring>> = bits
```

Translation table for the parts you will actually type:

| Erlang | Elixir | Note |
|--------|--------|------|
| `T:8/integer-unsigned-big` | `T::8` | default is unsigned, big-endian |
| `T:16/little-unsigned-integer` | `T::little-unsigned-16` | endianness is a *type* |
| `T:32/float` | `T::float-32` | maps onto IEEE-754 single |
| `T:Len/binary` | `T::binary-size(len)` | size driven by a pattern var |
| `T/utf8` | `T::utf8` | unchanged; validated on match |
| `Rest/bitstring` | `Rest::bitstring` | `binary` = byte-aligned, `bitstring` = not |
| `<<X:3, _:5>> = Bin` | `<<x::size(3), _::size(5)>> = bin` | `size()` replaces `N` |

Two Elixir-specific hazards, covered in depth in Ch26: pin sizes (`<<x::size(^n)>>` in patterns) and `binary` vs `bitstring` alignment.

Slicing has the same shape on both sides: `binary_part(Bin, Pos, Len)` →
`binary_part/3` unchanged, or `binary_slice(Bin, Pos, Len)`, or pattern-matched
slices via `<<_::binary-size(pos), rest::binary>> = bin`.

**2. No semicolons or dots.** Commas separate arguments; newlines separate
expressions within blocks. Clause sequences are just consecutive heads.

**3. Parentheses are optional — but keep them.** Elixir lets you drop parens
on named calls (`add 1, 2` parses fine) and on many zero-arity reads
(`Node.self`). House style — and `mix format` — keeps them (`add(1, 2)`),
because ambiguous-looking calls without parens trigger compiler warnings.
Coming from Erlang where parens are mandatory, the discipline transfers
unchanged: just write them.

**4. Module names are CamelCase aliases**, resolved at compile time. And the
escape hatch always works: `:gen_server.start_link(...)` — full Erlang
interop is direct, atoms-and-all.

**5. `=` is always a match operator — and Elixir allows rebinding.** A bare variable in a pattern rebinds; pin (`^expected`) to compare against an existing value:

```elixir
iex> expected = :ok
iex> case result do
...>   ^expected -> :matched
...>   _ -> :other
...> end
```

Full rule set: Ch26 (pin/rebind); #1 reflex to unlearn: Ch31 pitfall table.

**6. Keyword lists vs maps.** Keyword lists allow duplicates/ordering (`[a: 1, a: 2]`); maps need uniqueness/pattern matching. Options args (`def f(opts \\ [])`) are keyword lists by convention.

**7. `/` returns floats; `div`/`rem` for integers** (§2.4).

**8. Structural comparison everywhere.** `<`/`>` compare raw terms via BEAM term order (see Ch23) — use `Date.compare/2`, `Enum.sort(dates, Date)` for domain ordering.

**9. Charlist or binary? Decide at the API boundary.** Default to binaries (`<>`, `String`); use `~c"..."`/`to_charlist/1` only where OTP demands charlists, then convert.

### Kernel Is the Default Environment

Everything above lives in `Kernel` (auto-imported). Exclude via `import Kernel, except: [if: 2]`; `Kernel.SpecialForms` can never be excluded. Type/system/protocol/process modules build outward — process group covered in Ch23-25.

## 2.8 A Complete Translation, End to End

Pull the dictionary together with one bounded stack. First in Erlang:

```erlang
-module(stack).
-export([new/0, push/2, pop/1]).

new() -> [].

push(Stack, Item) -> [Item | Stack].

pop([]) -> {error, empty};
pop([Top | Rest]) -> {ok, Top, Rest}.
```

Same program in Elixir — notice every line pairing with its neighbor:

```elixir
defmodule Stack do
  def new, do: []

  def push(stack, item), do: [item | stack]

  def pop([]), do: {:error, :empty}
  def pop([top | rest]), do: {:ok, top, rest}
end
```

```elixir
iex> s = Stack.push(Stack.push(Stack.new(), 1), 2)
[2, 1]
iex> {:ok, value, _rest} = Stack.pop(s)
{:ok, 2, [1]}
iex> value
2
iex> Stack.pop([])
{:error, :empty}
```

Note the deliberate argument order: `push` takes its data *first*, so the
pipe works naturally — `Stack.new() |> Stack.push(1) |> Stack.push(2)` builds
the same `[2, 1]`. That first-argument convention behind `|>` (§2.5) is an
Enum-family design choice, not a language rule — but adopting it makes your
own APIs pipe-able for free.

Hold onto this pairing habit: read Elixir, mentally render the Erlang,
spot-check against the compiler. Within a week the middle step goes silent
and you are simply reading code.

## Explore More

- [Kernel docs](https://hexdocs.pm/elixir/Kernel.html) — read once
  end-to-end; it IS the language surface
- [Syntax reference](https://hexdocs.pm/elixir/syntax-reference.html) —
  the complete grammar in one page
- [Sigils guide](https://hexdocs.pm/elixir/sigils.html) — every sigil
  explained with examples
- [Erlang Efficiency Guide: functions](https://www.erlang.org/doc/system/functions.html)
  — inlining, BIFs, and list comprehensions; explains the `&Kernel.is_atom/1
  → & :erlang.is_atom/1` result you can observe in §2.7
- Exercise: take a real `.erl` module from your codebase and translate it
  using only §2.6's table — then run both and diff behaviors (they should be
  identical modulo the gotchas above)
- Exercise: write the same binary parser twice — once Erlang-flavoured, once
  using §2.7's Elixir translation table — and confirm both produce identical
  bytes for an IP header with unusual IHL and total-length fields

## Checkpoint

1. Translate `-record(state, {pid, count = 0}).` plus one accessor into Elixir.
2. Rewrite a three-deep nested `lists:` chain using pipes.
3. What does `"abc"` evaluate to at the BEAM level? And `~c"abc"`?
4. How do you call `lists:max/1` from Elixir?
5. What does `10 / 4` return? And how do you get `2` instead?
6. Which two values are falsy, and which operator would raise on them as
   left-hand side: `&&` or `and`?
7. In a `with` clause, what happens when a `<-` pattern does not match the
   step's return value?
8. Is `&(&1 * factor)` a closure, a partial application, or both? What does
   it capture, and what happens to the resulting function if `factor` is
   rebound afterwards?

<details><summary>Answers</summary>

1. `defmodule State do @enforce_keys [:pid] defstruct [:pid, count: 0] end`;
   accessor: `def get_count(%State{count: c}), do: c`.
2. `1..10 |> Enum.filter(&(&1 > 5)) |> Enum.map(&(&1 * 2)) |> Enum.sum()`
3. `"abc"` is a UTF-8 binary (`<<97, 98, 99>>`); `~c"abc"` is a charlist
   (`[97, 98, 99]`) — what Erlang calls a string. (Bare `'abc'` works but
   warns; use the `~c` sigil.)
4. `:lists.max(list)` — any Erlang module is callable as `:module.fun(args)`.
5. `10 / 4` returns `2.5`; `/` always returns floats (raises on zero).
   Integer division: `div(10, 4)` → `2`.
6. `false` and `nil`. The strict operator `and` raises `BadBooleanError`
   given a non-boolean; `&&` accepts any truthy/falsy value.
7. Execution short-circuits into the `else` block with the unmatched value
   (or returns that value unchanged if there is no `else`). Matched steps
   bind and continue down the chain.
8. Both. It is a partial application whose multiplier comes from a closure
   over `factor`: the *current binding* is captured at creation, so rebinding
   `factor` afterwards changes nothing — the function keeps multiplying by
   the old value (frozen snapshot, like an Erlang `fun` closing over a
   variable).
</details>

**Next:** [Chapter 3 — Tooling: From rebar3 to Mix](03-tooling-from-rebar3-to-mix.md)
