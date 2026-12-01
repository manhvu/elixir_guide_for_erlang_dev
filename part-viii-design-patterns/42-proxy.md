# Chapter 42 — Design Pattern: Proxy

## Intent

Stand a lightweight stand-in in front of a costly object so loading, access, or bookkeeping happens only when actually needed.

## Motivation

A gallery shows thumbnails for large photos. Loading every full image up front stalls the page, yet skipping the load breaks the display step callers expect. An image proxy offers the same display step, loads the real file on the first view, and serves later views from its cached copy — so scrolling back is instant and the disk is touched exactly once.

## Structure

```mermaid
flowchart LR
  Gallery --> Photo[Photo Contract]
  Photo --> Proxy[Image Proxy]
  Photo --> Real[Real Image]
  Proxy --> Real
```

- Subject (Photo) — the shared display contract.
- Real subject (Real Image) — the costly file load plus display.
- Proxy — holds the same contract, loads the real image lazily on first display, caches afterward.
- Client (Gallery) — displays through the contract, unaware of the lazy load.

## Implementation in Elixir


Elixir has no mutable objects, so a proxy is a *function of state*: it takes the
current proxy value, returns a (possibly updated) proxy value, and never mutates
anything in place.

- **Value proxy (single owner).** Model the proxy as a plain map or struct with a
  `:real` (or `:loaded`) field. Functions pattern-match on that field to decide
  between loading and serving the cache. Because the value is immutable, every
  caller must thread the returned proxy forward — forgetting to rebind is the
  most common bug.
- **Shared proxy (many owners).** When several processes need the same cached
  subject, hold it in an `Agent` or `GenServer`. The server is the single writer
  for the `:real` field; clients call `Agent.get_and_update/2` (or a GenServer
  call) so initialization happens at most once.
- **Single-flight.** Two callers racing into an uninitialized shared proxy must
  not both load. A GenServer serializes the check-load-publish sequence in its
  mailbox; with an Agent, use `get_and_update` and only load when the cached
  value is `nil`.
- **Access control.** Put the check *before* the load, and return a tagged result
  (`{:ok, proxy}` / `{:error, :denied}`) rather than raising, so callers can
  decide. Never load first and check later.
- **Invalidation.** Because cached data is shared, invalidation must be explicit
  (`ImageProxy.invalidate/1`) and broadcast to every holder; a silent TTL is
  usually a bug in disguise.
- **Resource cleanup.** If the real subject holds a port, file handle, or ETS
  reference, the proxy process should own it and clean up in `terminate/2` or
  via a monitor; do not leak handles into many client processes.

### Runnable single-file example

Save as `proxy.exs` and run with `elixir proxy.exs`:

```elixir
# Proxy: lazy image loading with a cache. First display loads; later ones cache.
defmodule RealImage do
  def load(name) do
    IO.puts("[Proxy] Loading #{name} from disk...")
    %{name: name, bytes: byte_size(name) * 100}
  end

  def display(%{name: name}) do
    IO.puts("[Proxy] Displaying #{name}")
  end
end

defmodule ImageProxy do
  def new(name), do: %{name: name, real: nil}

  # First display: load + cache.
  def display(%{real: nil, name: name} = proxy) do
    real = RealImage.load(name)
    RealImage.display(real)
    %{proxy | real: real}
  end

  # Later displays: serve from cache.
  def display(%{real: _cached, name: name} = proxy) do
    IO.puts("[Proxy] Displaying #{name} (from cache)")
    proxy
  end
end

proxy = ImageProxy.new("photo.png")
proxy = ImageProxy.display(proxy)
ImageProxy.display(proxy)
```

## Consequences

- Benefit: expensive work is deferred and done once — startup stays fast and repeats are free.
- Cost / trade-off: first access still pays full price (a visible pause), and caching adds staleness risk if the file changes.

## When to Use / When Not to Use

Use when:

- Construction or loading is costly and often unnecessary (large images, remote resources).
- You need access control, counting, or caching around an object without changing its callers.

Avoid when:

- The object is cheap — the stand-in adds indirection for no gain.
- Freshness matters more than speed and cached copies would silently go stale.

## Examples

Links to runnable code (same scenario, four languages):

- `examples/elixir/proxy/`
- `examples/dart/proxy/`
- `examples/go/proxy/`
- `examples/rust/proxy/`

Expected outcome: the first display loads the file from disk; the second display is served from cache.

## Exercise

Add an access check: displaying a photo named `private.png` must print a denial line and never load the file, while normal photos keep the load-once behavior.

## Self-check

- When does the disk get touched? <details><summary>Answer</summary>Once, on the first display through the proxy — later displays use the cache.</details>
- Proxy vs Decorator: what differs? <details><summary>Answer</summary>Proxy manages access to the real object (lazy load, cache); Decorator adds features around it.</details>
- What is the staleness risk? <details><summary>Answer</summary>If the underlying file changes, the proxy keeps serving its cached copy unless invalidated.</details>

## Depth

### Basic Recap

Proxy stands in for another object while preserving its interface, adding a
reason for indirection such as lazy loading, access control, remote access, or
resource management. Clients can use the proxy as they would the real subject,
subject to the proxy's documented failure and lifecycle behavior. The real
subject may be created or contacted only when needed. Transparency has limits:
network errors and initialization cost cannot always be hidden honestly.

### Complex Scenario

An ORM session returns a proxy for a customer's large preference document rather
than fetching it with every customer row. The proxy exposes the same document
methods and loads the real value on first property access. Authorization is
checked before the fetch, and successful initialization is reused within the
session. This delays expensive work, but the boundary between an in-memory
property and a database operation must remain visible to performance tooling.

**Edge cases**

- **Concurrency:** Two processes accessing an uninitialized shared proxy should
  trigger at most one load, or use an explicit single-flight policy, without
  publishing a partially filled document. In the BEAM, serialize initialization
  through one process (GenServer) or use `:persistent_term` only after the value
  is complete; never store a half-built term where a reader can observe it.
- **Partial failure:** Access after the session closes cannot lazy-load; the
  proxy should report that lifecycle error (`{:error, :session_closed}`) rather
  than opening a hidden session or crashing the caller.
- **Retries:** Retrying a timed-out query must be bounded and must not discard an
  already committed initialization while another caller is consuming it. Keep a
  status field (`:loading | :ready | :failed`) and only retry from `:failed`.
- **Memory pressure:** A cache that never evicts keeps the whole real subject
  alive; with large binaries, the proxy view pins the original (§25.5). Copy or
  evict explicitly when memory matters.
- **Staleness:** If the underlying file changes, cached copies go stale; provide
  an explicit invalidation path and document the consistency model.
- **Immutability:** A value proxy that returns a new map on load is safe but easy
  to misuse — callers that ignore the return value keep using the unloaded
  proxy. Type the API so the updated proxy is unavoidable.

Initialization failure should leave a coherent state that either permits a
controlled retry or consistently reports the same terminal failure.

**Sketch** (illustrative pseudocode, not runnable):

```text
DocumentProxy.read(field):
    assertSessionOpen()
    assertReadAllowed(currentPrincipal)

    document = loader.loadOnce(documentKey)
    return document.read(field)

Loader.loadOnce(key):
    if initialized:
        return realDocument
    return singleFlight(key, function:
        loaded = repository.fetchDocument(key)  # bounded policy
        publishAtomically(loaded)
        return loaded
    )
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** Proxies surround every property and repository call, making
  routine object access perform hidden queries, authorization changes, or remote
  retries. Lazy proxies returned beyond their session lifetime turn ordinary
  reads into unpredictable runtime failures.
- **Review signal:** Watch for interfaces whose proxy adds surprising checked
  failures, double-checked initialization without safe publication, and loops
  that touch one lazy property per entity. Query counts growing with row count,
  repeated load exceptions, and closed-session errors are strong operational
  evidence that the proxy boundary is being ignored.

## Elixir Example

Run with: `cd examples/elixir/proxy && elixir main.exs`

```elixir
# Subject = Photo contract (display/1). RealSubject = RealImage (costly load).
# Proxy controls RealImage: loads once on first display, caches afterwards.
defmodule RealImage do
  # RealSubject: the expensive file load plus display.
  def load(name) do
    IO.puts("[Proxy] Loading #{name} from disk...")
    %{name: name}
  end

  def display(%{name: name}) do
    IO.puts("[Proxy] Displaying #{name}")
  end
end

defmodule ImageProxy do
  # Proxy: same display step, with a cached copy of the RealSubject.
  def new(name), do: %{name: name, real: nil}

  def display(%{real: nil, name: name} = proxy) do
    real = RealImage.load(name)
    RealImage.display(real)
    %{proxy | real: real}
  end

  def display(%{real: _cached, name: name} = proxy) do
    IO.puts("[Proxy] Displaying #{name} (from cache)")
    proxy
  end
end

# Client (Gallery) displays through the Proxy contract twice.
proxy = ImageProxy.new("photo.png")
proxy = ImageProxy.display(proxy)
ImageProxy.display(proxy)
```

## Checkpoint

1. When does the disk get touched in the runnable example, and what changes on
   the second call?
2. Why must a value proxy return the updated proxy, and what breaks if a caller
   ignores the return value?
3. Two processes race into an uninitialized shared proxy. What BEAM-friendly
   mechanism serializes the load, and what must never be published?
4. How do you prevent a denied photo from being loaded at all?
5. A cached binary keeps a 1 GB original alive. What are two fixes?

<details><summary>Answers</summary>

1. On the first `display/1` (load + cache); the second prints "(from cache)" and
   touches nothing.
2. Immutability: the load creates a new map; ignoring it leaves the caller on
   the unloaded proxy, so the next call reloads. Rebind (`proxy = ...`) or use a
   shared process.
3. A GenServer (or `Agent.get_and_update/2`) serializes in its mailbox; never
   publish a partially filled document — publish only after construction.
4. Check the name *before* calling `RealImage.load/1` and return `{:error, :denied}`.
5. Copy with `:binary.copy/2`, or evict/invalidate the cache entry.

</details>

## Explore More

- Elixir `Agent` and `GenServer` for shared, serialized proxy state.
- `:persistent_term` for read-heavy, rarely-changing cached subjects.
- ETS tables for concurrent read caches with explicit invalidation.
- Compare with Decorator (Ch 39): Decorator adds behavior; Proxy controls access.
- Exercise: implement the access-check variant and a `private.png` denial path.
- Exercise: convert the value proxy to an `Agent`-backed shared proxy and verify
  single-flight with two concurrent callers.

**Next:** [Chapter 43 — Design Pattern: Chain of Responsibility](43-chain-of-responsibility.md) — pass a request along handlers until one claims it.

*[Back to table of contents](../README.md)*
