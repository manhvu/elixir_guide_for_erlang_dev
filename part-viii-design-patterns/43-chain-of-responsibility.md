# Chapter 43 — Design Pattern: Chain of Responsibility

## Intent

Pass a request along a chain of handlers until one of them handles it, so the sender never picks the receiver directly.

## Motivation

A help desk gets tickets with severity 1, 2, or 3. Level 1 staff solve easy tickets, level 2 takes harder ones, and the manager takes the rest. Hard-coding "if severity then route" in the ticket form means every staffing change edits the form. Chaining handlers instead lets each level either resolve the ticket or forward it, and the form just hands the ticket to the head of the chain.

## Structure

```mermaid
flowchart LR
  Client[Client Ticket Form] --> L1[Level1 Handler]
  L1 --> L2[Level2 Handler]
  L2 --> Mgr[Manager Handler]
```

- Client — submits the request to the head of the chain only.
- Handler (Level1, Level2, Manager) — checks whether it can handle the request; handles it or forwards to the next link.
- Successor link — each handler holds the next handler; the tail either handles everything or reports failure.

## Implementation in Elixir


Because Elixir data is immutable and functions are first-class, a chain is just
data plus a fold. There are three common shapes, pick by need:

- **Hard-wired clauses.** The simplest: each handler is a function clause that
  either returns a result or calls the next module. Great for stable, small
  chains (the help-desk example). Easy to read, hard to reorder at runtime.
- **List of handler functions.** Store `handlers = [&L1.handle/1, &L2.handle/1,
  &Mgr.handle/1]` and walk with `Enum.reduce_while/3`: a handler returns
  `{:handled, value}` to stop or `:forward` to continue. Reorder or swap
  handlers per request without recompiling.
- **Recursive `with`/pipeline.** Each handler returns `{:ok, ctx}` to continue
  or `{:halt, reason}` to stop; `Enum.reduce_while` threads the context. This
  is the idiom for moderation pipelines where each step annotates a context.
- **Termination.** Always end with a terminal handler that returns a tagged
  outcome (`{:unhandled, request}`) — never let a request fall off into `nil`.
  Pattern-match the result at the call site so an unhandled request is loud.
- **Context threading.** Pass one context map/struct through the chain rather
  than positional args; later handlers read earlier findings without re-running
  work.
- **Idempotency on retry.** If a handler performs side effects (DB write,
  external call), record a checkpoint keyed by request id before forwarding so a
  retry does not repeat it.

### Runnable single-file example

Save as `chain.exs` and run with `elixir chain.exs`:

```elixir
# Chain: Level1 -> Level2 -> Manager. Each link handles or forwards.
defmodule Manager do
  def handle(3) do
    IO.puts("[Chain] Manager handled ticket (severity 3)")
    :handled
  end

  def handle(severity) do
    IO.puts("[Chain] Manager could not handle (severity #{severity})")
    :unhandled
  end
end

defmodule Level2 do
  def handle(2) do
    IO.puts("[Chain] Level2 handled ticket (severity 2)")
    :handled
  end

  def handle(severity) do
    IO.puts("[Chain] Level2 passing ticket (severity #{severity})")
    Manager.handle(severity)
  end
end

defmodule Level1 do
  def handle(1) do
    IO.puts("[Chain] Level1 handled ticket (severity 1)")
    :handled
  end

  def handle(severity) do
    IO.puts("[Chain] Level1 passing ticket (severity #{severity})")
    Level2.handle(severity)
  end
end

for severity <- [1, 2, 3, 9] do
  IO.puts("-- severity #{severity} --")
  Level1.handle(severity)
end
```

## Consequences

- Benefit: sender and receivers stay decoupled; the chain can be reordered or extended without touching the sender.
- Cost: a request can fall off the end unhandled, and long chains are harder to trace when debugging.

## When to Use / When Not to Use

Use when:
- More than one unit could handle a request and the right one depends on runtime data like severity.
- The set or order of handlers changes often.

Avoid when:
- Exactly one receiver is known at send time, or every request must be guaranteed handled by a specific unit.

## Examples

- `examples/elixir/chain-of-responsibility/`
- `examples/dart/chain-of-responsibility/`
- `examples/go/chain-of-responsibility/`
- `examples/rust/chain-of-responsibility/`

Expected outcome: a severity-2 ticket passes Level1 and is handled at Level2, printing two lines.

## Exercise

Add a severity-3 ticket that reaches the manager. Then add a severity-9 ticket and decide: should the tail print "unhandled", or should the manager handle anything? Document your choice.

## Self-check

- Who picks the final handler? <details><summary>Answer</summary>No one up front — each handler decides locally to handle or forward, so the receiver emerges from the chain walk.</details>
- What happens with no willing handler? <details><summary>Answer</summary>The request exits the tail unhandled unless you add a default handler or an explicit failure report.</details>
- Chain vs Strategy: what differs? <details><summary>Answer</summary>Strategy picks one variant up front; Chain tries handlers in order until one claims the request.</details>

## Depth

### Basic Recap

Chain of Responsibility passes a request along a sequence of handlers, allowing
one to handle it, transform it, or forward it. The sender knows the entry point
rather than the eventual handler, and the chain can be assembled for a context.
Handlers share a contract but retain independent decisions. The design needs a
clear termination rule and a defined outcome when nobody accepts the request.

### Complex Scenario

A content publishing platform runs submitted posts through moderation handlers
for malformed input, spam scoring, privacy checks, legal holds, and final
acceptance. Each handler can reject, annotate and forward, or escalate for human
review. Editorial teams configure different chains for comments and long-form
articles without teaching the upload endpoint about every rule. The request
carries a submission identifier and collected findings so later handlers can
make decisions without repeating earlier work.

**Edge cases**

- **Ordering:** Running privacy redaction after spam analysis may be intentional,
  but reversing legal escalation and acceptance could publish held content;
  chain order must be validated and visible. In the BEAM, store the chain as
  data and log the ordered handler names per request for traceability.
- **Retries:** Re-entering the chain after a transient model failure must not
  duplicate audit events or charge twice for completed external checks. Use
  idempotency keys and a journal of completed handlers.
- **Partial failure:** If an optional spam provider is unavailable but legal
  screening is mandatory, each handler needs an explicit fail-open or fail-closed
  policy rather than one chain-wide guess. Encode the policy in the handler
  result (`{:skip, reason}` vs `{:fail, reason}`), not in the chain walker.
- **Concurrency:** A chain that touches shared state (counters, ETS) must
  avoid races; prefer passing state through the context and writing once at the
  end, or serialize through a process.
- **Depth/stack:** A very long chain built recursively can blow the process
  stack; use `Enum.reduce_while/3` over a list instead of deep recursion, or
  increase the process stack only as a last resort.
- **Tracing:** Long chains are hard to debug; emit a telemetry event per
  handler (name, outcome, duration) so a request's path is reconstructable
  (Ch 24/27).

An unhandled or exhausted chain should return a typed outcome, not silently
accept the content by falling off the end.

**Sketch** (illustrative pseudocode, not runnable):

```text
ModerationChain.submit(post):
    context = ModerationContext(post, findings = {})
    outcome = firstHandler.handle(context)
    return outcome  # Accepted, Rejected, or NeedsReview; never implicit null

Handler.handle(context):
    checkpoint = journal.completed(context.submissionId, this.name)
    if not checkpoint:
        checkpoint = this.evaluate(context)
        journal.record(context.submissionId, this.name, checkpoint)
    return route(checkpoint, nextHandler, terminalPolicy)
```

### Anti-Pattern / Failure Modes

- **Misuse symptom:** A fixed routing table is turned into a long mutable chain,
  and developers must debug every handler to discover why a request disappeared.
  Handlers that both perform business side effects and secretly rebuild their
  successors make behavior depend on invocation history.
- **Review signal:** Look for handlers returning null when they decline, missing
  terminal handlers, runtime link mutation, and no tests for exhausted chains.
  Dashboards should expose the last completed handler and final outcome; a spike
  in requests with neither indicates that flexibility has removed accountability.

## Elixir Example

Run with: `cd examples/elixir/chain-of-responsibility && elixir main.exs`

```elixir
# Handler chain: Level1 -> Level2 -> Manager. Each link handles or forwards.
# Client = ticket sender. Handlers = Level1, Level2, Manager.
defmodule Level2 do
  def handle(severity) do
    IO.puts("[ChainOfResponsibility] Level2 handled ticket (severity #{severity})")
  end
end

defmodule Level1 do
  # Head of chain: only severity 1 stays here, rest forward.
  def handle(1), do: IO.puts("[ChainOfResponsibility] Level1 handled ticket (severity 1)")
  def handle(severity) do
    IO.puts("[ChainOfResponsibility] Level1 passing ticket (severity #{severity})")
    Level2.handle(severity)
  end
end

Level1.handle(2)
```

## Checkpoint

1. In the runnable example, what does severity 9 print, and why is that a
   deliberate choice?
2. How would you rebuild the chain as a list of handler functions that can be
   reordered per request?
3. What should the terminal handler return, and why is `nil` a bad terminal
   value?
4. A handler performs a DB write then forwards. How do you keep a retry from
   writing twice?
5. Why prefer `Enum.reduce_while/3` over deep recursion for a long chain?

<details><summary>Answers</summary>

1. "Manager could not handle (severity 9)" then `:unhandled` — the manager
   only claims severity 3, so unknown severities are reported, not silently
   accepted.
2. Store `[&Level1.handle/1, &Level2.handle/1, &Manager.handle/1]` and walk with
   `Enum.reduce_while/3`, stopping on `{:handled, _}`.
3. A tagged outcome like `{:unhandled, request}`; `nil` forces callers to
   guess and hides missing handlers.
4. Record an idempotency checkpoint keyed by request id before the side effect
   and consult it on retry.
5. Deep recursion can exhaust the process stack; `reduce_while` is iterative and
   also makes the chain data (reorderable, loggable).

</details>

## Explore More

- `Enum.reduce_while/3` for data-driven chains.
- Telemetry events per handler for request tracing.
- Compare with Strategy (Ch 51): Strategy selects one up front; Chain tries in
  order.
- Exercise: build a moderation chain that annotates a context map and returns
  `:accepted | :rejected | :needs_review`.
- Exercise: make the chain configurable per tenant and add a default terminal
  handler.

**Next:** [Chapter 44 — Design Pattern: Command](44-command.md) — wrap each request as a storable, undoable value.

*[Back to table of contents](../README.md)*
