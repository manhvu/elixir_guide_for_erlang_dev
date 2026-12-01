# Chapter 38 — Design Pattern: Composite

## Intent

Treat single items and groups of items through one shared contract, so client
code handles a whole tree the same way it handles one leaf.

## Motivation

A backup tool must total the size of a small file tree: a root folder holds
`file-a` (100 KB) and a subfolder `docs` holding `file-b` (250 KB).
Special-casing files versus folders at every step litters the code with type
checks, and each new grouping rule edits them all. The composite gives files
and folders one `size` step — a file returns its own size, a folder sums its
children — so totaling the tree is one uniform call.

## Structure

```mermaid
flowchart TD
  Client --> Node[Entry Contract]
  Node --> File[File Leaf]
  Node --> Folder[Folder Composite]
  Folder --> Node
```

- Component (Entry) — the shared contract with a `size` step.
- Leaf (File) — a single item; reports its own size.
- Composite (Folder) — holds child entries and sums their sizes recursively.
- Client — calls `size` once, unaware whether it holds a file or a folder.

## Implementation in Elixir

On the BEAM a composite is almost always **data plus a recursive function**,
not a class hierarchy. Three idiomatic shapes:

1. **Tagged maps + module functions** (simplest, used in the example below).
   Pattern match on a `kind` tag and recurse with `Enum.reduce/3`. Best for a
   closed set of node types you own.

2. **Protocol** (open extension). Define `defprotocol Entry` with `size/1`
   and `count/1`; implement it for `File` and `Folder` structs. New node types
   can be added without editing traversal code:

   ```elixir
   defprotocol Entry do
     def size(node)
     def count(node)
   end

   defimpl Entry, for: File do
     def size(%File{kb: kb}), do: kb
     def count(_), do: 1
   end

   defimpl Entry, for: Folder do
     def size(%Folder{children: c}),
       do: Enum.reduce(c, 0, &(&1 |> Entry.size() |> Kernel.+(&2)))
     def count(%Folder{children: c}),
       do: Enum.reduce(c, 0, &(&1 |> Entry.count() |> Kernel.+(&2)))
   end
   ```

3. **Behaviour** when node types live in separate modules and you want
   compile-time callbacks (`@callback`). Behaviours fit supervised, stateful
   nodes (a folder process holding children in its state); protocols fit plain
   data.

Rules of thumb:

- Keep the contract small. A composite that grows `add/2`, `remove/2`,
  `children/1`, `parent/1` leaks container mechanics onto leaves.
- Prefer returning new trees over mutating. "Add a child" is
  `update_in(folder.children, &(&1 ++ [child]))` or a helper, never an
  in-place push.
- Guard against cycles whenever input can be a graph: thread a `MapSet` of
  visited ids and return `{:error, :cycle}` instead of recursing forever.
- For very deep trees, make the recursion tail-friendly by accumulating into
  a stack or using `Enum.reduce/3`; the BEAM handles deep recursion well, but
  an explicit stack gives you a place to enforce a depth limit.

## Consequences

- Benefit: tree operations stay uniform — new operations and deeper nesting
  need no client branching.
- Cost / trade-off: the shared contract can leak odd steps onto leaves (a file
  has no children); keeping every node honest takes discipline.

## When to Use / When Not to Use

Use when:

- Data forms a part-whole tree (files, menus, org charts) and clients should
  treat one item and a group alike.
- Operations like size, render, or export must recurse without client-side
  type checks.

Avoid when:

- The structure is flat or leaves and groups need wholly different operations
  — the shared contract becomes misleading.
- Ordering or distinct child roles matter more than uniform treatment.

## Examples

Links to runnable code (same scenario, four languages):

- `examples/elixir/composite/`
- `examples/dart/composite/`
- `examples/go/composite/`
- `examples/rust/composite/`

Expected outcome: listing the tree contents and printing the total size of
350 KB.

## Exercise

Add a `count` step returning the number of files in a subtree (folders count
0 themselves). Root must report 2 without any client branching on file versus
folder.

## Self-check

- Where does the recursion live? <details><summary>Answer</summary>In the
  folder composite — it calls `size` on each child, which recurses for
  subfolders.</details>
- What does the client skip? <details><summary>Answer</summary>Type checks —
  it calls one step on the contract and never asks file-or-folder.</details>
- When is Composite wrong? <details><summary>Answer</summary>When leaves and
  groups share no meaningful operation; forcing one contract then confuses
  both.</details>

## Depth

### Basic Recap

Composite represents individual objects and groups of objects behind one common
component interface. Clients perform an operation on a whole structure without
constantly testing whether they hold a leaf or a container. A composite
typically forwards work to its children and combines their results. The model
fits true whole-part hierarchies; shared children, cycles, and cross-links
need additional rules rather than pretending every graph is a tree.

### Complex Scenario

A CI runner models a pipeline as stages, sequential groups, and parallel
groups. The scheduler can request execution, cancellation, or a status
summary through the same `PipelineComponent` interface at any depth. Leaves
run individual jobs, while composites coordinate their children and reduce
job outcomes into a group outcome. This lets a nested optional test suite
behave like any other stage from the scheduler's perspective.

### Edge cases (BEAM)

- **Cycles and shared nodes.** A configuration format that permits reused
  nodes turns one uniform call into unbounded recursion. Thread a `MapSet` of
  visited ids; on a repeat, return the already-computed partial result or
  `{:error, :cycle}`. Without protection the process dies with a stack
  overflow and, if supervised, restarts with the same bad input.
- **Deep nesting.** The BEAM process stack grows on demand, so deep recursion
  is not an immediate crash, but each frame costs memory and a very deep tree
  (tens of thousands of levels) can OOM a small process. Accumulate into an
  explicit stack when depth is unbounded, and enforce a `max_depth`.
- **Concurrency and reentrancy.** If nodes are processes, a synchronous
  `size` call that calls children synchronously can deadlock when two
  composites reference each other. Keep composites as pure data; if you must
  use processes, use `Task.async/1` + `Task.await/2` with timeouts, or compute
  sizes in a single owner process.
- **Partial failure.** If one child raises, the whole `Enum.map/2` dies and
  the caller sees one crash with no per-child detail. Use `try/rescue` per
  child or return `{:ok, value} | {:error, reason}` tuples and reduce them
  explicitly so cancelled/failed/successful children are all preserved.
- **Memory and allocation.** Traversing a large tree allocates intermediate
  lists (`Enum.map` then `Enum.sum`). Prefer `Enum.reduce/3` to fold in one
  pass; for huge trees, stream children with `Stream.flat_map/2` and reduce
  lazily. Immutable updates create new trees, so "add child" on a 100k-node
  tree copies the path — acceptable for occasional edits, not for hot loops.
- **Hot code reload.** Protocols and behaviours dispatch through module
  tables; upgrading a leaf implementation does not require restarting the tree
  data, but changing the protocol itself does. Keep data plain so reloads stay
  cheap.

Traversal needs a visited set if the configuration format permits reused
nodes; otherwise a cycle turns one uniform call into unbounded recursion.

**Sketch** (illustrative pseudocode, not runnable):

```text
ParallelGroup.run(context):
    children.ready(context).forEach(scheduleWithLimit)

    for completion in completions:
        outcomes.record(completion.childId, completion.result)
        if policy.shouldCancel(completion.result):
            context.cancelRemaining()
    return reduceOutcomes(outcomes, policy)

JobLeaf.run(context):
    return runner.execute(this.jobSpec, context.cancellation)

Pipeline.status():
    return root.summarizeUsing(visited = {})
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** Leaf classes inherit meaningless child-management
  methods, or every caller still downcasts components to discover what they
  can do. A composite is also misused when a many-to-many dependency graph is
  forced into a parent-child tree to obtain recursive convenience.
- **Review signal:** Look for `isGroup` branches in client code, empty
  add/remove implementations on leaves, and recursive operations with no cycle
  or depth protection. Production traces that lose child failures behind one
  group error indicate that uniform treatment has erased necessary diagnostic
  detail.

## Elixir Example

Run with: `elixir main.exs` (single file, no dependencies)

```elixir
# Component = Entry contract (files and folders share size/1 and count/1).
# Leaf = file map (own size, counts as one). Composite = folder map (sums).
defmodule Entry do
  # Leaf: a single file reporting its own size and counting as one file.
  def size(%{kind: :file, kb: kb}), do: kb

  # Composite: a folder holding children, totaled recursively.
  def size(%{kind: :folder, children: children}) do
    Enum.reduce(children, 0, fn child, acc -> acc + size(child) end)
  end

  # Counting: a file counts as one.
  def count(%{kind: :file}), do: 1

  # A folder counts its descendants.
  def count(%{kind: :folder, children: children}) do
    Enum.reduce(children, 0, fn child, acc -> acc + count(child) end)
  end
end

# Client builds the tree: root holds file-a plus docs/file-b.
docs = %{
  kind: :folder,
  name: "docs",
  children: [%{kind: :file, name: "file-b", kb: 250}]
}

root = %{
  kind: :folder,
  name: "root",
  children: [%{kind: :file, name: "file-a", kb: 100}, docs]
}

# Client treats the whole tree through the one size/count contract.
IO.puts("[Composite] root contains file-a (100 KB) and docs/file-b (250 KB)")
IO.puts("[Composite] Total size: #{Entry.size(root)} KB")
IO.puts("[Composite] File count: #{Entry.count(root)}")
```

## Checkpoint

1. Where does the recursion live, and why does the client not branch?
2. Why is a `MapSet` of visited ids necessary, and what happens without it?
3. Tagged maps vs protocol vs behaviour — when do you pick each?
4. How do you preserve per-child failures instead of one group crash?
5. Why prefer `Enum.reduce/3` over `Enum.map/2 |> Enum.sum/1` on large trees?

<details><summary>Answers</summary>

1. In the folder composite; it calls `size`/`count` on each child, which
   recurses for subfolders. The client calls one function on the contract and
   never asks file-or-folder.
2. Reused nodes or cycles make naive recursion unbounded; the process OOMs or
   stack-overflows. A visited set breaks the cycle and lets you return a
   partial/already-computed result.
3. Tagged maps for closed, owned node sets; protocols for open extension by
   new types; behaviours for stateful, supervised node processes with
   compile-time callbacks.
4. Use per-child `try/rescue` or `{:ok, v} | {:error, r}` tuples and reduce
   them explicitly, so cancelled/failed/successful children are all retained.
5. `Enum.reduce/3` folds in one pass without allocating the intermediate list
   that `Enum.map/2` builds before `Enum.sum/1`.
</details>


## Explore More

- [Protocols](https://hexdocs.pm/elixir/Protocol.html) — open dispatch for new
  node types without editing traversal code
- [Enum.reduce/3](https://hexdocs.pm/elixir/Enum.html#reduce/3) — single-pass
  folding instead of map-then-sum
- [MapSet](https://hexdocs.pm/elixir/MapSet.html) — visited sets for
  cycle-safe traversal
- Exercise idea: implement `count/1` and a cycle-safe `size/2` that takes a
  `MapSet` of visited ids, then feed it a graph with a shared child and watch
  it not hang
- Exercise idea: convert the tagged-map example to structs + a protocol and
  add a `Symlink` leaf that counts as 0 files but reports the target's size


**Next:** [Chapter 39 — Design Pattern: Decorator](39-decorator.md)

*[Back to table of contents](../README.md)*
