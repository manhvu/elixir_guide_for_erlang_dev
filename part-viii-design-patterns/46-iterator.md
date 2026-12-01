# Chapter 46 — Design Pattern: Iterator

## Intent

Walk through a collection's items one by one without exposing how the collection stores them.

## Motivation

A music app keeps a playlist internally as a list, but the player screen should not depend on that choice — tomorrow the storage could become a stream or a paged cache. Giving the playlist its own traversal object lets the screen ask "first song, next song, done?" while the list stays private and free to change.

## Structure

```mermaid
flowchart LR
  Client[Player Client] --> It[Playlist Iterator]
  It --> Songs[Playlist Collection]
  Songs --> S1[Song A]
  Songs --> S2[Song B]
  Songs --> S3[Song C]
```

- Collection (Playlist) — owns the items and creates iterators; never hands out the raw list.
- Iterator — tracks position and answers first/next/done.
- Client (Player) — consumes items through the iterator only.

## Implementation in Elixir

Reach for the lowest rung that fits (Part VIII README, *implementation ladder*):

1. **Plain function + pattern matching** for a one-off walk over a known shape:
   `Enum.each(playlist.songs, &play/1)` — but this leaks storage, so only at
   the boundary where storage is already public.
2. **`Enumerable` protocol** when the collection is a struct and you want it to
   behave like a list/map for every `Enum`/`Stream` call. Implement `reduce/3`,
   `count/1`, `member?/2`, `slice/1`; delegate to `Enumerable.List` when the
   backing store is a list. This is the GoF Iterator collapsed into a
   protocol — no iterator object, just a contract.
3. **`Stream`** for lazy, composable, possibly infinite sources. `Stream.map/2`,
   `Stream.filter/2`, `Stream.unfold/2` build pipelines that pull one element at
   a time; nothing is materialized until a terminal `Enum` call.
4. **`Stream.resource/3`** for external/paged sources (DB cursors, HTTP pages,
   file handles). It owns `start_fun`, `next_fun`, `after_fun` so resources are
   closed even on early halt — the closest thing to a real iterator object on the
   BEAM.
5. **Explicit cursor struct** (index + collection ref) only when callers need
   `first/next/done` as named operations or must pause/resume across processes.
   Keep it an immutable struct; never mutate position in place.

Rules of thumb:
- Do not hide a plain list behind an iterator just because a book says so —
  `Enum` over the list is fine when storage is an implementation detail nobody
  cares about.
- Lazy vs eager is a real choice: `Stream` pulls on demand (bounded memory,
  possibly repeated work), `Enum` materializes (one pass, full memory). Pick
  based on size and reuse.
- An iterator is a *view*, not a transaction. If the underlying collection
  changes, cursors may skip or duplicate unless you snapshot first.
- `Enumerable.reduce/3` must honour `{:cont, acc}`, `{:halt, acc}`,
  `{:suspend, acc}` — return `{:suspended, acc, cont}` correctly or composable
  streams (`Stream.take/2`, `Stream.zip/2`) silently misbehave.

## Consequences

- Benefit: traversal logic lives in one place; the collection can change storage and support several simultaneous walks.
- Cost: a tiny extra object per traversal; trivial for in-memory lists but worth noting.

## When to Use / When Not to Use

Use when:
- Callers must visit every item but must not depend on storage details or index math.
- You need multiple traversal styles (forward, shuffle, filtered) over one collection.

Avoid when:
- The collection is a plain list nobody hides, and callers already iterate it directly with no pain.

## Examples

- `examples/elixir/iterator/`
- `examples/dart/iterator/`
- `examples/go/iterator/`
- `examples/rust/iterator/`

Expected outcome: the three playlist songs print in order without the client touching the raw list.

## Exercise

Add a shuffle iterator that visits the same three songs in a different fixed order. The player code must work unchanged with either iterator.

## Self-check

- What stays hidden from the client? <details><summary>Answer</summary>The storage shape and indexing — the client only sees first/next/done, never the underlying list.</details>
- How do two simultaneous walks coexist? <details><summary>Answer</summary>Each walk gets its own iterator object with its own position, both reading the same collection.</details>
- Why not just expose the list? <details><summary>Answer</summary>Exposing it locks the storage choice and lets callers mutate or index it; the iterator keeps one traversal contract while storage evolves.</details>

## Depth

### Basic Recap

Iterator provides sequential access to elements without exposing the underlying
collection's representation. It encapsulates traversal state and offers a common
way to advance and detect completion. Collections can therefore support arrays,
trees, streams, or remote pages behind a consistent consumption model. An
iterator is not automatically a snapshot or a transaction; its consistency and
resource lifetime must be stated separately.

### Complex Scenario

An audit service streams security events from a database cursor to an export
worker. The iterator requests pages as needed and exposes each event in a stable
format, so the exporter neither loads the full table nor constructs SQL. A cursor
token records the last event key, and the iterator owns the cursor's closure.
Consumers can process days of history with bounded memory while the storage
engine continues to optimize page access.

**Edge cases**

- **Ordering:** New inserts and updates during traversal can duplicate or skip
  events unless the query uses a keyset cursor and a defined high-water mark or
  snapshot.
- **Partial failure:** A failed page request should preserve the last committed
  cursor; after bounded retries, the iterator must close resources and surface
  the failure rather than silently ending the export.
- **Memory pressure:** Fetching the next page must be bounded and backpressured,
  because prefetching aggressively can recreate the full-table memory problem.

Completion should mean the defined range is exhausted, not that one transient
page request happened to fail.

**Sketch** (illustrative pseudocode, not runnable):

```text
AuditIterator.next():
    if buffer.empty:
        if finished:
            return End
        page = fetchPageAfter(cursor, highWaterMark, pageLimit)
        buffer = page.events
        cursor = page.nextCursor
        finished = page.exhausted
    return buffer.removeFirst()

Export.run(iterator):
    try:
        while iterator.hasNext:
            event = iterator.next()
            sink.append(event)
    finally:
        iterator.close()
```

### BEAM Edge Cases

- **Lazy streams are pull-based, not push-based.** `Stream` elements are produced
  only when a consumer demands them. A slow consumer naturally backpressures the
  producer; a fast consumer that calls `Enum.to_list/1` materializes everything
  and can blow the heap. Keep the terminal call bounded (`Enum.take/2`,
  `Enum.each/2`) for large sources.
- **Sub-binaries and memory pinning.** Slicing a binary with `<<head, rest::binary>>`
  creates a view that pins the whole original until every view is GC'd. Long-lived
  iterators over huge binaries should copy (`:binary.copy/2`) or the
  original stays alive.
- **Process mailbox as iterator.** When traversal crosses processes (a producer
  sending pages to a consumer), the consumer's mailbox *is* the buffer. Unbounded
  mailboxes grow until OOM; use bounded queues or `Task.async_stream/3` with
  `max_concurrency` instead of hand-rolled send loops.
- **Cursor state must be immutable and owned.** Two processes sharing one cursor
  mutate a race; pass a new struct each step or own the cursor in one process.
  Restarting that process loses the cursor unless you persist the token.
- **`Stream.resource/3` cleanup is guaranteed on halt.** `after_fun` runs when the
  stream is exhausted *or* halted early (e.g. `Enum.take/2`). Rely on it for
  closing DB connections; do not put cleanup in `next_fun`.
- **Enumerable and suspension.** `Stream.zip/2` suspends and resumes producers;
  a buggy `reduce/3` that ignores `{:suspend, acc}` breaks zipping silently.
  Test with `Enum.zip/2` over your custom collection.

### Anti-Pattern / Failure Modes

- **Misuse symptom:** Iterator becomes an excuse to expose mutable internals or
  to hide unbounded network work behind a seemingly cheap `next` call. Methods
  such as `hasNext` that advance the cursor create duplicates and make ordinary
  loops unreliable.
- **Review signal:** Look for offset pagination over changing data, page failures
  mapped to end-of-stream, iterators without close operations, and traversal
  state shared between consumers. Export metrics should include pages fetched,
  retry counts, and the final cursor so a truncated file cannot be mistaken for
  a successful complete traversal.

## Elixir Example

Run with: `elixir 46_iterator.exs` (single file, no deps).

```elixir
# Collection = Playlist (hides raw list). Iterator = cursor + Stream.
# Client = player loop below, sees songs only via the iterator.

defmodule Playlist do
  defstruct songs: []

  def new(songs), do: %__MODULE__{songs: songs}

  # Enumerable: lets the playlist plug into Enum/Stream without leaking storage.
  defimpl Enumerable, for: Playlist do
    def reduce(%Playlist{songs: songs}, acc, fun),
      do: Enumerable.List.reduce(songs, acc, fun)

    def count(%Playlist{songs: songs}), do: {:ok, length(songs)}
    def member?(%Playlist{songs: songs}, song), do: {:ok, song in songs}
    def slice(%Playlist{songs: _songs}), do: {:error, __MODULE__}
  end
end

defmodule Cursor do
  # Explicit iterator: immutable position over a private collection.
  defstruct playlist: nil, index: 0

  def new(playlist), do: %__MODULE__{playlist: playlist, index: 0}
  def current(%__MODULE__{playlist: p, index: i}), do: Enum.at(p.songs, i)
  def next(%__MODULE__{index: i} = c), do: %{c | index: i + 1}
  def done?(%__MODULE__{playlist: p, index: i}), do: i >= length(p.songs)
end

playlist = Playlist.new(["Song A", "Song B", "Song C"])

# Client uses only the cursor; the raw list never appears here.
cursor = Cursor.new(playlist)

Stream.unfold(cursor, fn c ->
  if Cursor.done?(c) do
    nil
  else
    {Cursor.current(c), Cursor.next(c)}
  end
end)
|> Enum.each(fn song -> IO.puts("[Iterator] Now playing: #{song}") end)

# The same collection also works as an Enumerable — storage stays hidden.
IO.puts("[Iterator] via Enum: #{Enum.join(playlist, ", ")}")
```

## Checkpoint

1. Why is `Stream` usually a better "iterator" on the BEAM than a cursor struct?
2. What must a custom `Enumerable.reduce/3` return to support `Stream.take/2`?
3. A DB export cursor dies mid-run. What should happen to the last committed
   token, and why is "end of stream" the wrong answer?
4. You hold a sub-binary view of a 1 GB log line for an hour. What is the
   memory consequence, and how do you fix it?
5. Two processes share one cursor struct. What goes wrong, and what is the
   idiomatic fix?

<details><summary>Answers</summary>

1. `Stream` is lazy, composable, and pulls on demand with built-in
   backpressure and cleanup (`Stream.resource/3`); a cursor struct is only
   worth it when callers need named pause/resume across processes.
2. It must honour `{:cont, acc}`, `{:halt, acc}`, and `{:suspend, acc}` (and
   `{:suspended, acc, cont}`), so consumers can stop early or interleave.
3. Preserve the token and surface the failure (retries then error). Mapping
   a failed page to "end of stream" silently truncates the export.
4. The view pins the entire 1 GB original in memory; copy with
   `:binary.copy/2` (or re-encode) before storing long-term.
5. Concurrent mutation races / lost updates; give each process its own cursor
   or own the cursor in one process and message it.

</details>

## Explore More

- [Enumerable protocol](https://hexdocs.pm/elixir/Enumerable.html) —
  `reduce/3` contract and suspension
- [Stream module](https://hexdocs.pm/elixir/Stream.html) — lazy pipelines and
  `Stream.resource/3`
- [Enum module](https://hexdocs.pm/elixir/Enum.html) — eager terminals
- Exercise idea: implement `Stream.resource/3` over a paginated HTTP API and
  verify `after_fun` runs on `Enum.take/2`
- Exercise idea: write a custom `Enumerable` for a binary tree and check
  `Enum.sort/1` vs a hand-written in-order walk

**Next:** [Chapter 47 — Design Pattern: Mediator](47-mediator.md)

*[Back to table of contents](../README.md)*
