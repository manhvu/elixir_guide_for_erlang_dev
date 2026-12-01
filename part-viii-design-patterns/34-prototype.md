# Chapter 34 — Design Pattern: Prototype

## Intent

Copy a ready-made example instead of rebuilding the same setup from scratch.

## Motivation

A game spawns dozens of goblins sharing base stats with small tweaks (one is
faster, one hits harder). Constructing each through the full setup repeats
asset loads and risks drift. A prototype keeps one tuned goblin and clones it,
then adjusts only what differs.

## Structure

```mermaid
flowchart LR
  Client --> Proto[Prototype Registry]
  Proto --> Goblin[Base Goblin]
  Goblin --> CloneA[Clone A: faster]
  Goblin --> CloneB[Clone B: stronger]
```

- Prototype — cloning contract returning an independent copy.
- Concrete prototype — base goblin knowing how to duplicate itself.
- Clones — copies tweaked after cloning without touching the original.

Adaptation note: in Elixir prefer copying immutable maps/structs; in Rust derive
Clone; the lesson is clone-then-tweak, not a clone keyword.

## Implementation in Elixir

Build a prototype as an immutable value plus a small cloning function. The steps
below keep the copy boundary explicit and testable.

1. **Model the prototype as a struct.** Put the shared shape in `defstruct` so
   the compiler checks fields and pattern matching stays precise.
2. **Construct one base exemplar.** A function (or module attribute) returns the
   tuned starting value; everything else derives from it.
3. **Clone with `struct/2` or update syntax.** `%{base | field: value}` and
   `struct(copy, overrides)` both produce a new value while sharing unchanged
   fields structurally.
4. **Deep-copy nested mutable collaborators.** Recursively rebuild maps and
   lists that represent mutable subtrees; leave immutable atoms, numbers, and
   strings shared.
5. **Allocate a fresh identity per clone.** Use `System.unique_integer/1` or a
   UUID so clones never collide with the exemplar or each other.
6. **Keep a registry simple.** Stateless templates can be plain functions; dynamic
   registries belong in a supervised Agent or ETS table with clear ownership.
7. **Supervise only stateful registries.** A stateless clone function needs no
   process; do not invent a GenServer just to hold an immutable map.
8. **Prove independence in tests.** Clone, mutate a nested field of the clone,
   and assert the base and other clones are unchanged.

## Consequences

- Benefit: fast varied copies without rerunning heavy setup; new variants need no new classes.
- Cost: deep vs shallow copy mistakes; hidden sharing when nested state stays linked.

## When to Use / When Not to Use

Use when:
- Many similar objects differ slightly and setup is costly or repetitive.

Avoid when:
- Copies must stay linked to the original or construction is already trivial.

## Examples

- `examples/elixir/prototype/`
- `examples/dart/prototype/`
- `examples/go/prototype/`
- `examples/rust/prototype/`

Expected outcome: cloning a base goblin twice prints base plus two tweaked copies with independent stats.

## Exercise

Add a third clone with different health and prove editing it leaves the base unchanged.

## Self-check

- Shallow vs deep copy risk? <details><summary>Answer</summary>Nested mutable parts may stay shared after a shallow copy; deep copy duplicates them.</details>
- Prototype vs Factory? <details><summary>Answer</summary>Prototype copies an existing instance; Factory builds a new one from parameters.</details>

## Depth

### Basic Recap

Prototype creates a new object by copying a configured exemplar instead of
rebuilding its state from scratch. The exemplar captures a useful starting
point, and each clone receives the variations needed for its own use. The hard
design decision is copy depth: immutable values can be shared, but mutable
collaborators often need independent copies. A clone operation should make that
ownership boundary explicit.

### Complex Scenario

A document editor offers complex page templates containing nested text blocks,
style objects, comment threads, and references to large image assets. Creating a
page from a template should duplicate the editable block tree and comments while
sharing immutable asset blobs. A prototype registry stores approved templates,
and each clone receives fresh identifiers so later edits do not alter the
exemplar. Simple field copying is unsafe because two pages would otherwise share
mutable descendants.

**Edge cases**

- **Memory pressure:** Deep-copying every image blob multiplies memory use;
  content-addressed immutable assets should be shared, with reference lifetimes
  managed independently from the editable page tree.
- **Concurrency:** Two users cloning one template must not observe a temporary
  identifier remap or mutate shared clone bookkeeping.
- **Partial failure:** Failure while copying one nested object must discard the
  incomplete clone and any newly allocated native resources, leaving the source
  template untouched.
- **BEAM sharing:** On the BEAM, unchanged fields of an updated struct or map
  are shared structurally, so a shallow clone is cheap and safe for immutable
  data; only nested mutable terms (ETS handles, PIDs, ports) need explicit
  duplication.
- **Binary lifetime:** Large binaries are reference-counted and a clone that
  keeps a sub-binary pins the whole original in memory; copy small slices with
  `:binary.copy/2` when a clone outlives the template.
- **Process state:** A prototype that wraps a process must spawn a new process
  rather than copy a PID; sharing a PID makes every clone talk to the same
  instance.

Use a copy context to preserve cycles and repeated references deliberately,
rather than letting each object recursively clone without coordination.

**Sketch** (illustrative pseudocode, not runnable):

```text
TemplateRegistry.instantiate(templateId, owner):
    source = registry.approved(templateId)
    context = CopyContext(idAllocator, memo = {})
    draft = source.cloneUsing(context)
    draft.owner = owner
    draft.status = DRAFT
    return draft

Page.cloneUsing(context):
    copy = newPageSkeleton(freshId())
    context.memo[this] = copy
    copy.blocks = deepCopyMutable(blocks, context)
    copy.assets = shareImmutableReferences(assets)
    copy.comments = deepCopyMutable(comments, context)
    return copy
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** A generic clone method silently mixes shallow and deep
  copies, and prototypes are used mainly to avoid understandable constructors.
  Mutable caches, database sessions, or listeners accidentally survive cloning
  and connect the new object to the source's lifetime.
- **Review signal:** Check whether clone tests edit nested values in both objects
  and verify identity remapping. Fields copied by reflection without an explicit
  ownership policy, increasing resident memory after repeated clones, and source
  objects receiving clone events are all warning signs.

## Elixir Example

Run with: `elixir 34-prototype.exs` (single file, no deps)

```elixir
# Prototype: clone-then-tweak on immutable structs.
defmodule Goblin do
  defstruct [:id, :hp, :speed, :gear]

  def base do
    %__MODULE__{id: "base", hp: 100, speed: 10, gear: %{weapon: "club", armor: "leather"}}
  end

  def clone(%__MODULE__{} = proto, overrides \\ %{}) do
    copy = %__MODULE__{
      id: "clone-" <> Integer.to_string(System.unique_integer([:positive])),
      hp: proto.hp,
      speed: proto.speed,
      gear: deep_copy(proto.gear)
    }

    struct(copy, overrides)
  end

  defp deep_copy(%{} = m), do: Map.new(m, fn {k, v} -> {k, deep_copy(v)} end)
  defp deep_copy(list) when is_list(list), do: Enum.map(list, &deep_copy/1)
  defp deep_copy(other), do: other
end

base = Goblin.base()
fast = Goblin.clone(base, %{speed: 16})
strong = Goblin.clone(base, %{hp: 140})

# Tweak a nested field on one clone only.
fast = %{fast | gear: Map.put(fast.gear, :weapon, "dagger")}

IO.puts("[Prototype] Base goblin id=#{base.id} hp=#{base.hp} speed=#{base.speed} weapon=#{base.gear.weapon}")
IO.puts("[Prototype] Fast clone id=#{fast.id} hp=#{fast.hp} speed=#{fast.speed} weapon=#{fast.gear.weapon}")
IO.puts("[Prototype] Strong clone id=#{strong.id} hp=#{strong.hp} speed=#{strong.speed} weapon=#{strong.gear.weapon}")
IO.puts("[Prototype] Base weapon still: #{base.gear.weapon}")
```

## Checkpoint

1. Why is `%{base | speed: 16}` a clone rather than a mutation?
2. When do you need a recursive `deep_copy/1` instead of relying on struct update?
3. Why might sharing a large binary between a template and its clones be a
   problem, and how do you fix it?
4. A prototype wraps an Agent PID. What must cloning do instead of copying the
   PID?
5. How do you prove a clone is independent in a test?

<details><summary>Answers</summary>

1. Elixir data is immutable: the expression returns a new struct and leaves
   `base` unchanged; unchanged fields are shared structurally.
2. When nested maps or lists represent mutable subtrees that clones must not
   share; flat immutable values need no deep copy.
3. A sub-binary pins the whole original in memory; use
   `:binary.copy/2` for slices that outlive the template.
4. Spawn a new process (or pass a starter spec) so each clone owns its own
   state; copying the PID shares one instance.
5. Clone, mutate a nested field on the clone, and assert the base and siblings
   still hold their original values.

</details>

## Explore More

- [Structs](https://hexdocs.pm/elixir/structs.html) — defining and updating
  immutable records
- [Map update syntax](https://hexdocs.pm/elixir/Map.html) — `%{m | k: v}`
  semantics
- Exercise idea: add a `Registry` module holding named templates in an Agent and
  count how many times each is cloned
- Exercise idea: implement cycle-safe deep copy using a memo map and verify it on
  a self-referential structure

**Next:** [Chapter 35 — Design Pattern: Singleton](35-singleton.md) — single
ownership of a shared resource on the BEAM.

*[Back to table of contents](../README.md)*
