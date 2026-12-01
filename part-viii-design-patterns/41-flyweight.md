# Chapter 41 — Design Pattern: Flyweight

## Intent

Share one copy of heavy repeated state across many small objects, keeping
per-item data tiny so large collections stay cheap.

## Motivation

A text view renders 1000 glyphs, but only two font styles appear: bold and
italic. Storing a full font description inside every glyph repeats the same
heavy data a thousand times and bloats memory. A flyweight factory keeps one
shared record per style and hands the same record to every glyph using it, so
1000 glyphs reference just 2 shared styles and reuse the font data 998 times.

## Structure

```mermaid
flowchart LR
  View --> Factory[Style Factory]
  Factory --> Bold[Shared Bold Style]
  Factory --> Italic[Shared Italic Style]
  View --> Glyph[Glyph x1000]
  Glyph --> Bold
  Glyph --> Italic
```

- Flyweight (Font Style) — the shared, heavy, reusable state.
- Factory — hands out one record per style and reuses it on repeat requests.
- Context (Glyph) — a lightweight item holding its position plus a reference
  to a shared style.
- Client (View) — requests styles through the factory instead of building
  new copies.

## Implementation in Elixir

Immutability makes flyweights almost free to share on the BEAM: returning
the same term twice does not copy it. Three idiomatic shapes:

1. **Module attribute factory** (shown below). A compile-time map of style
   name to heavy data; `style/1` is a map lookup. Best for a fixed,
   small set of styles known at compile time, and the cheapest possible
   lookup.

2. **`:persistent_term`** for read-heavy, rarely-changing shared data. Stored
   outside process heaps, so reads are very fast and do not trigger GC;
   updates are expensive (they force a global GC). Ideal for config, font
   tables, or icon registries that load once.

   ```elixir
   :persistent_term.put({MyApp, :styles}, styles_map)
   :persistent_term.get({MyApp, :styles})
   ```

3. **ETS / supervised cache** when styles are loaded lazily or evicted.
   An owned (or public) table keyed by style key, populated with
   `:ets.insert_new/2` so concurrent requests do not allocate duplicates.
   Add a GenServer owner for lifecycle and eviction.

Rules of thumb:

- Keep flyweights immutable. If a style needs per-glyph variation (color
  override), pass it as an argument to `draw/4` instead of mutating the
  shared record.
- Separate intrinsic (shared) from extrinsic (per-item) state deliberately;
  the context struct should be tiny.
- Bound the cache. Unbounded style caches recreate the problem they solve,
  especially with tenant-specific keys. Add capacity, TTL, or LRU eviction.
- Make factory lookups idempotent and race-safe: `insert_new` + read-back,
  or a single owner process.
- Measure memory (shared binaries and process heaps separately) before and
  after; object-count reduction alone is not proof of a smaller footprint.

## Consequences

- Benefit: memory drops sharply when shared state dominates and repeats —
  1000 glyphs cost 2 style records.
- Cost / trade-off: shared records must stay unchangeable (or carefully
  guarded); splitting shared from per-item state adds design effort.

## When to Use / When Not to Use

Use when:

- Many items repeat a small set of heavy states (glyphs, tiles, particles
  with shared textures).
- Shared state can be kept immutable and looked up cheaply.

Avoid when:

- Items barely repeat — the factory and lookup cost outweigh the savings.
- The "shared" state keeps changing per item, forcing copies anyway.

## Examples

Links to runnable code (same scenario, four languages):

- `examples/elixir/flyweight/`
- `examples/dart/flyweight/`
- `examples/go/flyweight/`
- `examples/rust/flyweight/`

Expected outcome: rendering 1000 glyphs reports 2 shared styles and the
reuse count.

## Exercise

Add a third style (underline) used by 50 of the glyphs. The factory must
still hold exactly 3 shared records, and the reuse count must update
accordingly.

## Self-check

- What is shared vs per-glyph? <details><summary>Answer</summary>Font style
  records are shared; each glyph keeps only its own position and a style
  reference.</details>
- Why must shared state stay immutable? <details><summary>Answer</summary>One
  edit would leak into every glyph using that record — sharing requires
  stability.</details>
- When does Flyweight lose? <details><summary>Answer</summary>When states
  rarely repeat; then the cache saves little and adds lookup overhead.</details>

## Depth

### Basic Recap

Flyweight reduces memory use by sharing immutable state common to many small
objects. The shared intrinsic state lives in a flyweight, while varying
extrinsic state is supplied by the context or caller. A factory usually
interns flyweights by a value key so equivalent requests receive the same
instance. Correctness depends on keeping shared objects immutable and
separating identity from the reusable representation.

### Complex Scenario

A logistics dashboard renders hundreds of thousands of vehicle markers on
map tiles. Markers share icon images, color palettes, and label fonts, but
each has a different position, heading, and vehicle identifier. An
`IconStyleFactory` returns one immutable style per visual key, and
lightweight marker contexts hold only dynamic values. Rendering passes the
extrinsic state to the shared style instead of storing a full icon and font
description in every vehicle.

### Edge cases (BEAM)

- **Memory pressure and native resources.** An unbounded style cache can
  recreate the problem it was meant to solve, especially when keys include
  tenant-specific colors. Eviction must release native image resources, not
  just drop Elixir references; large binaries stay alive until every view
  (including sub-binaries) is gone.
- **Concurrency and duplicate allocation.** Simultaneous requests for one
  style must not leak duplicate native allocations, and publishing a style
  must happen only after it is fully decoded. Use `insert_new` + read-back
  or a single owner process; never publish a partially-built flyweight.
- **Partial failure.** If an icon cannot load, markers need a bounded
  fallback style rather than caching a broken object forever or retrying
  once per marker. Cache `{:ok, style}` / `{:error, reason}` results with
  different TTLs.
- **Shared binaries.** Heavy flyweight data is often a binary. Sub-binaries
  are views into the original, so a small extracted slice pins the whole
  original in memory. Copy with `:binary.copy/2` when a slice
  outlives the parent.
- **GC and process heaps.** Terms in process heaps are copied when sent
  between processes; large shared data should live in `:persistent_term` or
  ETS (or be a reference-counted binary) to avoid copying. Measure with
  `Process.info(pid, :memory)` and the VM's memory statistics.
- **Hot code reload.** Module-attribute factories recompute on reload, which
  can briefly allocate a second copy. ETS/persistent_term caches survive
  reloads if their owner process survives; restart the owner only when the
  schema changes.

Profile before applying the pattern: shared keys and object lifetime
determine whether flyweights save memory or merely add cache coordination.

**Sketch** (illustrative pseudocode, not runnable):

```text
styleKey = StyleKey(iconHash, paletteId, fontId)
style = styles.intern(styleKey, factory = loadImmutableStyle)

Marker.render(canvas):
    style.draw(
        canvas,
        position = this.position,
        rotation = this.heading,
        label = this.vehicleId
    )

Styles.evictWhenOverBudget():
    removeUnreferencedStyles()
    releaseNativeImagesForRemovedEntries()
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** Vehicle position, selection, or other mutable state is
  put into the shared style to make drawing calls shorter, causing unrelated
  markers to change together. Another symptom is interning values that are
  almost never equal, producing a large cache with little actual reuse.
- **Review signal:** Look for setters on flyweights, cache keys containing
  unique request data, and factory dictionaries without eviction or
  concurrency tests. Memory profiles should distinguish shared intrinsic
  bytes from the growing key and context population; an object-count
  reduction alone is not proof of a smaller heap or native footprint.

## Elixir Example

Run with: `elixir main.exs` (single file, no dependencies)

```elixir
# Flyweight = font style record shared across glyphs.
# Factory = StyleFactory caches one record per style name.
# Context = lightweight glyph map (position + style reference).
defmodule StyleFactory do
  # Factory: hands out the same record for repeat style requests.
  @styles %{"bold" => "bold-font-data", "italic" => "italic-font-data"}

  def style(name), do: Map.fetch!(@styles, name)
  def shared_count, do: map_size(@styles)
end

# Client renders 1000 glyphs through the factory: only 2 shared records.
glyphs =
  for i <- 1..1000 do
    name = if rem(i, 2) == 0, do: "bold", else: "italic"
    # Context: tiny per-item data plus a shared Flyweight reference.
    %{pos: i, style: StyleFactory.style(name)}
  end

total = length(glyphs)
shared = StyleFactory.shared_count()

IO.puts("[Flyweight] Total glyphs: #{total}, shared styles: #{shared}")
IO.puts("[Flyweight] Reused font data #{total - shared} times")
```

## Checkpoint

1. What is shared vs per-glyph, and why does that split matter?
2. Why must shared state stay immutable, and what is the BEAM-specific risk?
3. When does flyweight lose, and how do you decide before implementing it?
4. How do you avoid duplicate allocation under concurrency?
5. Why can a small sub-binary keep a huge parent alive, and how do you fix it?

<details><summary>Answers</summary>

1. Style records are shared; each glyph keeps position plus a style reference.
   The split is what makes 1000 glyphs cost 2 records.
2. One mutation leaks into every user of the record. On the BEAM, shared
   binaries also pin parent data, so "mutating" via a new binary still
   requires care about lifetimes.
3. When states rarely repeat; measure key cardinality and memory before and
   after, including native resources.
4. Use `insert_new` + read-back, or a single owner process, so only one
   allocation wins the race.
5. Sub-binaries are views (offset + length) into the original. Copy with
   `:binary.copy/2` when the slice outlives the parent.
</details>


## Explore More

- `:persistent_term` — read-heavy shared storage outside process heaps
- `:ets` — concurrent tables for lazy/evicting caches
- [Binaries and sub-binaries](https://hexdocs.pm/elixir/binaries-strings.html)
  — why slices pin their parents and how to copy
- Exercise idea: add an `underline` style used by 50 glyphs and assert the
  factory still holds exactly 3 records
- Exercise idea: replace the module attribute with an ETS table and
  `insert_new/2`, then spawn 100 processes requesting styles concurrently


**Next:** [Chapter 42 — Design Pattern: Proxy](42-proxy.md)

*[Back to table of contents](../README.md)*
