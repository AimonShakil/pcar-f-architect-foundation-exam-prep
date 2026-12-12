# Batch vs Stream Processing

Study lesson on choosing between batch and stream processing for data
workloads. About a 10-minute read.

## Core Idea

- **Batch processing:** collect data over a period, then process it as a
  bounded set on a schedule or trigger.
- **Stream processing:** process events continuously as they arrive, on an
  unbounded flow of data.
- **Micro-batch:** a middle path that processes very small batches at short
  intervals.

The main question is how fresh the result must be, not which technology is
more modern.

## Comparison

| Aspect | Batch | Stream |
|--------|-------|--------|
| Input | Bounded dataset | Unbounded events |
| Latency | Minutes to hours | Seconds or less |
| Throughput focus | High, efficient bulk work | Steady, low-latency flow |
| Complexity | Lower | Higher (ordering, state, time) |
| Reprocessing | Simple: rerun the job | Needs replayable log or retained events |
| Typical cost shape | Compute only while the job runs | Always-on consumers |

## Typical Use Cases

Batch:

- Nightly reports, billing runs, data warehouse loads.
- Large backfills and historical analysis.
- Model training on a full dataset.

Stream:

- Fraud or anomaly signals that must act quickly.
- Live dashboards, alerting and monitoring.
- Keeping caches, search indexes or read models in sync with changes.

## Key Streaming Concepts

- **Event time vs processing time:** when something happened versus when the
  system saw it. They differ because of network delay and retries.
- **Windowing:** group events into fixed, sliding or session windows to
  compute aggregates over an unbounded stream.
- **Late and out-of-order events:** decide how long to wait and what to do
  with events that arrive after their window closed.
- **State:** counts, joins and aggregates need durable, recoverable state.
- **Delivery semantics:** at-most-once, at-least-once or exactly-once
  *effects*. Most designs use at-least-once plus idempotent consumers (see
  the idempotency lesson).
- **Backpressure:** a slow consumer must be able to signal or buffer so it
  is not overwhelmed (related to the rate limiting lesson).
- **Partitioning:** ordering is usually guaranteed only within a partition,
  so choose the key carefully.

## Architectural Patterns

- **Lambda-style:** a batch layer for accuracy plus a stream layer for
  speed. Flexible, but two code paths must be kept consistent.
- **Kappa-style:** one stream-based path; reprocess by replaying the log.
  Simpler, but needs long retention and a replayable source.
- **Change data capture (CDC):** stream database changes as events to
  downstream systems instead of dual-writing.
- **Dead-letter handling:** route events that repeatedly fail to a separate
  place for inspection.

## Choosing Between Them

Ask:

1. How stale can the result be before it loses value?
2. Is the data naturally bounded, or a continuous flow?
3. Do you need to reprocess history often?
4. Can the team operate always-on, stateful streaming systems?
5. What is the cost of being wrong or late compared with the cost of
   running continuously?

Often the right answer is batch first, streaming only where the latency
requirement is real. Hybrid designs are common.

## Architectural Considerations

- **Schema management:** version event schemas and keep them compatible.
- **Observability:** track consumer lag, throughput, error rate and
  end-to-end latency.
- **Resilience:** checkpoint progress so a restart resumes without loss or
  heavy duplication.
- **Data quality:** validate at ingestion; quarantine bad records.
- **Security and privacy:** encrypt in transit and at rest; apply retention
  limits to stored events.
- **Cost:** compare always-on streaming cost with scheduled batch cost for
  the actual freshness need.

## Example: Order Analytics

1. The order service publishes `OrderPlaced` events to a log.
2. A stream job updates a live "orders per minute" dashboard.
3. A nightly batch job reads the same events from storage to produce
   finance reports.
4. If a bug is found, the batch job is rerun over the stored history.

Streaming serves the freshness need; batch serves accuracy and
reprocessing.

## Quick Review Questions

1. What is the key difference between bounded and unbounded data?
2. Why do event time and processing time differ?
3. What does a window do, and why are late events a problem?
4. Why pair at-least-once delivery with idempotent consumers?
5. When would you pick batch even though streaming is available?
6. What are the trade-offs between Lambda-style and Kappa-style designs?
