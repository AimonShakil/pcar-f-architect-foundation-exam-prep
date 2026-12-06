# Rate Limiting, Backpressure and Load Shedding

Exam-prep notes on protecting a system from more work than it can handle.

## Why It Matters

Every system has a capacity limit. When demand exceeds it, latency climbs,
queues grow, and the system can collapse for everyone instead of degrading for
a few. Overload controls decide *who gets served* and *what gets refused* while
the system stays healthy.

- **Causes of overload:** traffic spikes, a misbehaving client, retry storms,
  a slow dependency, or lost capacity after a failure.
- **Goal:** fail fast and predictably for some work so the rest succeeds.
- **Principle:** it is better to reject some requests quickly than to accept
  all of them and time out on all of them.

## The Core Concepts

| Concept | What it does | Where it acts |
|---------|--------------|---------------|
| Rate limiting | Caps requests per client or key over time | Edge, gateway, service |
| Quotas | Longer-term allowance (per day or month) | Gateway, billing layer |
| Backpressure | Tells producers to slow down | Between components |
| Load shedding | Drops excess work to protect the system | Inside the overloaded service |
| Admission control | Decides whether new work is accepted at all | Service entry point |

## Rate Limiting Algorithms

- **Fixed window:** count requests per time window. Simple, but allows a burst
  at the window boundary.
- **Sliding window:** smooths the boundary problem at the cost of more state.
- **Token bucket:** tokens refill at a steady rate; each request spends one.
  Allows controlled bursts up to the bucket size.
- **Leaky bucket:** requests drain at a constant rate, smoothing output.
- **Concurrency limit:** caps in-flight requests rather than rate, which
  adapts naturally when the service slows down.

## Backpressure

Backpressure pushes the overload signal back toward the source instead of
buffering without limit.

- **Bounded queues:** a full queue rejects or blocks rather than growing.
- **Explicit signals:** HTTP `429 Too Many Requests` or `503 Service
  Unavailable`, often with a `Retry-After` header.
- **Pull-based consumption:** consumers fetch work at their own pace.
- **Unbounded queues are a risk:** they hide overload until memory runs out
  or the wait time makes the work useless.

## Load Shedding

When overload happens anyway, drop work deliberately.

- **Prioritise:** keep critical traffic (health checks, payments) and shed
  low-value traffic (reports, prefetching).
- **Shed early:** reject before expensive work such as database calls.
- **Drop stale work:** a request whose caller has already timed out is wasted
  effort.
- **Degrade gracefully:** serve cached or simplified responses instead of
  errors where acceptable.

## Client-Side Responsibilities

Clients are part of the design too.

- **Timeouts:** never wait forever.
- **Retries with exponential backoff and jitter:** avoid synchronised retry
  waves.
- **Retry budgets:** cap retries so they do not multiply load on a struggling
  service.
- **Circuit breakers:** stop calling a failing dependency for a while.
- **Idempotency:** make retried requests safe to repeat.

## Design Decisions

- **What is the limit key?** Per user, API key, tenant, IP address, or
  globally. Per-tenant limits help prevent noisy neighbours (see multi-tenancy).
- **Where to enforce?** At the edge for cheap rejection, and again in services
  that must protect themselves.
- **Distributed counting:** a shared store gives accurate limits but adds a
  dependency; local limits are cheaper but approximate.
- **What happens if the limiter fails?** Decide on fail-open (availability) or
  fail-closed (protection) per use case.
- **Communicate limits:** document them and return clear error responses.

## Common Pitfalls

- Retrying aggressively with no backoff, turning a blip into an outage.
- Unbounded queues or thread pools that mask overload.
- One global limit that lets a single tenant starve the others.
- Treating all traffic as equal when shedding.
- Never testing overload behaviour (see capacity planning and performance
  testing).

## Quick Review Questions

1. How does a token bucket differ from a fixed window counter?
2. Why can an unbounded queue make an overload worse?
3. What is the difference between backpressure and load shedding?
4. Why do retries need backoff, jitter and a budget?
5. When might you choose to fail open for a rate limiter, and when closed?
