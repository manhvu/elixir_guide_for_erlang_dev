# Chapter 48 — Design Pattern: Memento

## Intent

Capture an object's state as a sealed snapshot so it can be restored later without exposing its internals.

## Motivation

A text editor types freely but must undo back to an earlier draft. Letting the undo stack poke at the editor's buffers couples history to editing guts. A snapshot object that the editor fills and later replays lets history store opaque drafts while only the editor reads them.

## Structure

```mermaid
flowchart LR
  Editor[Editor Originator] --> Snap[Snapshot Memento]
  Keeper[History Caretaker] --> Snap
  Editor --> Keeper
```

- Originator (Editor) — creates snapshots of itself and restores from them; the only one that reads snapshot contents.
- Memento (Snapshot) — an opaque saved state; exposes nothing to outsiders.
- Caretaker (History) — stores and returns snapshots without inspecting them.

## Implementation in Elixir

The ladder, applied to snapshots:

1. **Plain value + list** for in-memory undo: the memento is just the struct
   you were holding (`Editor.save/1` returns `%Editor{}` or a tagged tuple).
   The caretaker is a list (or `:queue`) of snapshots; restoring is struct
   replacement.
2. **Tagged, versioned snapshot** when snapshots cross process or release
   boundaries: `{:memento, version, payload}`. The originator validates
   `version` before restore; unknown versions fail loudly.
3. **Persistent store** (Ecto/ETS/file) for durable checkpoints; serialize
   with term_to_binary/1 (or JSON for external consumers) and
   keep secrets out.
4. **Delta/command hybrid** when full snapshots are too heavy: store inverse
   operations (Command pattern) instead of state.
5. **GenServer owner** when one process must own the snapshot lifecycle
   (capture/restore/branching) and survive callers.

Rules of thumb:
- A snapshot is a *value*, not a live handle. Never store PIDs, ports, ETS
  refs, or open files inside it; restore must rebuild those.
- Immutability gives structural sharing for free, but a changed nested term
  still allocates. Cap history depth explicitly.
- Restore into a *candidate* and swap only after full validation; never mutate
  the live model halfway.
- Concurrency: compare a version/base id before restore; reject stale
  snapshots instead of last-writer-wins.
- Redo branches: discard them on a new edit, or you get a branching history
  you did not ask for.

## Consequences

- Benefit: undo works without breaking encapsulation; the caretaker never learns the originator's internals.
- Cost: snapshots consume memory — cap history depth or store deltas for large states.

## When to Use / When Not to Use

Use when:
- Users need undo, rollback, or checkpoints over state you want to keep private.
- Snapshot/restore must not couple history code to internal fields.

Avoid when:
- State is huge and copied often, or callers legitimately need structured access — prefer explicit save/load or commands storing deltas.

## Examples

- `examples/elixir/memento/`
- `examples/dart/memento/`
- `examples/go/memento/`
- `examples/rust/memento/`

Expected outcome: typing extends the draft, a snapshot is kept, and restore prints the earlier text.

## Exercise

Keep two snapshots and add undo-twice support. Then cap history at depth 1 and document which restore now fails and why.

## Self-check

- Who may read a snapshot's contents? <details><summary>Answer</summary>Only the originator that made it — the caretaker stores and returns it blindly.</details>
- Memento vs Command for undo: what differs? <details><summary>Answer</summary>Memento restores saved state snapshots; Command replays inverse actions. Snapshots are simpler but heavier.</details>
- What bounds memory use? <details><summary>Answer</summary>History depth caps, delta snapshots, or discarding redo branches on new edits.</details>

## Depth

### Basic Recap

Memento captures an object's state so it can be restored later without exposing
the object's internal representation to caretakers. The originator creates and
interprets its snapshots, while a caretaker stores and retrieves them. This
preserves encapsulation and supports features such as undo or checkpointing.
A memento records internal state, not every external effect the originator may
have caused since the snapshot.

### Complex Scenario

A visual infrastructure editor lets engineers rearrange a deployment graph,
edit node settings, and undo several changes before publishing. The graph
originator creates versioned mementos containing its internal layout and
configuration, and the history caretaker retains a bounded stack. Publishing to
cloud infrastructure remains a separate operation. Restoring a draft therefore
changes only the editor model and never claims to undeploy resources.

**Edge cases**

- **Memory pressure:** Full deep snapshots of a large graph can exhaust memory;
  structural sharing or deltas can help, but history must remain immutable and
  size limits must be explicit.
- **Concurrency:** Restoring an old memento while another user has saved a newer
  draft requires a version check or merge decision, not silent last-writer-wins.
- **Partial failure:** Deserialization may fail midway because a plugin is
  missing; restore should validate into a temporary model and swap only after
  the complete snapshot is usable.

The memento format needs schema versioning and secret handling if snapshots
leave process memory or survive application upgrades.

**Sketch** (illustrative pseudocode, not runnable):

```text
GraphEditor.capture():
    return Memento(
        schemaVersion = CURRENT,
        baseVersion = this.version,
        state = immutableCopy(this.internalGraph)
    )

History.restore(snapshot):
    candidate = GraphEditor.fromValidatedSnapshot(snapshot)
    if snapshot.baseVersion != currentSavedVersion:
        return Conflict(requiresMerge = true)
    editor.replaceModelAtomically(candidate)
    editor.notifyDraftChanged()  # no infrastructure deployment
```

### BEAM Edge Cases

- **Immutable snapshots share structure.** A snapshot is just a reference to an
  immutable term; "copying" is O(1) for the top level but nested mutations
  allocate. Large graphs benefit from structural sharing, but a careless
  `deep_copy` helper defeats it.
- **Never store live resources.** PIDs, ports, ETS table refs, and open files
  inside a memento make restore meaningless after a crash or node restart.
  Rebuild those handles in `restore/2`.
- **History lives in a process or store.** An undo stack held in a plain
  module attribute is per-node compile-time data, not runtime state. Put it in a
  GenServer or pass it explicitly as a value (pure functional style).
- **Version checks before restore.** Compare `base_version`/`schema_version`
  against current state; reject stale or unknown schemas with a typed error
  instead of crashing mid-restore.
- **Validate before swap.** Deserialize into a candidate, run invariants, then
  atomically replace. A half-applied restore leaves the live model corrupt.
- **Branching history.** New edits after undo should discard the redo branch;
  otherwise the stack branches and "undo" becomes ambiguous. Document the
  policy.
- **Memory caps.** Bound the stack (`:queue` with max length, or a list with
  `Enum.take/2`). Drop oldest or reject new snapshots; never grow unbounded.
- **Serialization.** term_to_binary/1 round-trips any term but ties
  you to BEAM; JSON needs an explicit schema and loses atoms/tuples. Pick
  based on who reads the snapshot.

### Anti-Pattern / Failure Modes

- **Misuse symptom:** Caretakers read and modify memento fields, turning the
  snapshot into a public duplicate of the model. Capturing database sessions,
  listeners, credentials, or entire service graphs makes restore unsafe and
  breaks the boundary the pattern is meant to protect.
- **Review signal:** Look for mementos serialized without version or sensitivity
  policy, unbounded undo stacks, and restore methods that mutate the live model
  before validation completes. Claims that undo reverses emails, payments, or
  deployments are a product-level warning that internal snapshots are being
  confused with external compensation.

## Elixir Example

Run with: `elixir 48_memento.exs` (single file, no deps).

```elixir
# Originator = Editor (makes/restores snapshots). Memento = tagged text.
# Caretaker = history list, stored without inspection.

defmodule Editor do
  defstruct text: ""

  # Snapshot is opaque to outsiders: only Editor interprets :snapshot.
  def save(%__MODULE__{text: text}), do: {:snapshot, 1, text}
  def restore(%__MODULE__{} = _editor, {:snapshot, 1, text}), do: %__MODULE__{text: text}
  def restore(_editor, {:snapshot, v, _}), do: {:error, {:unknown_version, v}}
end

defmodule Demo do
  def run do
    draft = %Editor{text: "Hello"}
    IO.puts("[Memento] Draft: #{draft.text}")

    snapshot = Editor.save(draft)            # caretaker stores it blindly
    draft = %Editor{text: "Hello World"}
    IO.puts("[Memento] Draft: #{draft.text}")

    restored = Editor.restore(draft, snapshot)
    IO.puts("[Memento] Restored: #{restored.text}")

    # Versioned rejection example:
    IO.puts("[Memento] bad version: #{inspect(Editor.restore(draft, {:snapshot, 99, "x"}))}")
  end
end

Demo.run()
```

## Checkpoint

1. Why is a snapshot in Elixir "cheap" at the top level?
2. What must never be stored inside a memento?
3. Restore fails halfway through a large graph. What is the safe sequence?
4. Two users restore different snapshots concurrently. How do you avoid
   last-writer-wins?
5. When should you prefer Command (inverse actions) over Memento?

<details><summary>Answers</summary>

1. Values are immutable; saving just keeps a reference to the current term
   (structural sharing), no deep copy needed.
2. Live resources: PIDs, ports, ETS refs, open files/sockets, credentials.
3. Deserialize/validate into a candidate, then atomically swap; never mutate the
   live model mid-restore.
4. Compare a base/version id and reject (or merge) stale snapshots instead of
   silently overwriting.
5. When state is huge or changes are small and invertible; Command stores
   deltas, Memento stores full state.

</details>

## Explore More

- term_to_binary/1 and `binary_to_term/1` — BEAM serialization
- [Ecto schemas](https://hexdocs.pm/ecto/Ecto.Schema.html) — durable snapshot storage
- ETS — in-memory caretaker store
- Exercise idea: implement undo with a bounded `:queue` and verify the oldest
  snapshot is dropped at depth 1
- Exercise idea: add `base_version` to the snapshot and reject stale restores

**Next:** [Chapter 49 — Design Pattern: Observer](49-observer.md)

*[Back to table of contents](../README.md)*
