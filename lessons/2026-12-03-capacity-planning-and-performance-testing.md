# Capacity Planning and Performance Testing

Exam-prep notes on sizing systems ahead of demand and verifying they perform.

## Why It Matters

Systems fail under load they were never sized or tested for. Capacity planning
and performance testing turn "we think it scales" into evidence.

- **Goal:** meet performance targets at expected (and peak) demand at sensible cost.
- **Trade-off:** headroom for safety versus the cost of idle resources.
- **Outcome:** fewer load-driven outages and fewer surprise bills.

## Key Terms

| Term | Meaning |
|------|---------|
| Throughput | Work completed per unit of time (e.g. requests/second) |
| Latency | Time to complete one request; look at percentiles, not just averages |
| Saturation | How "full" a resource is (CPU, memory, connections, disk I/O) |
| Headroom | Spare capacity kept above expected peak |
| Bottleneck | The resource that limits overall throughput first |

## Capacity Planning Steps

1. **Define targets:** latency and availability goals per critical user journey.
2. **Model demand:** typical load, peaks, seasonal events, expected growth.
3. **Measure per-unit capacity:** how much load one instance handles within target.
4. **Add headroom:** allow for failures, deploys and forecast error.
5. **Review regularly:** compare forecasts with real usage and adjust.

- Plan for **N+1 (or N+2)** so losing an instance or zone does not breach targets.
- Autoscaling reduces manual planning but does not remove it: limits, quotas,
  warm-up time and downstream dependencies still apply.

## Types of Performance Test

| Test | Question it answers |
|------|---------------------|
| Load | Does it meet targets at expected load? |
| Stress | Where and how does it break beyond expected load? |
| Spike | Can it handle a sudden jump in traffic? |
| Soak (endurance) | Does it stay healthy over hours or days (leaks, drift)? |
| Scalability | Does adding resources increase capacity as expected? |

## Architectural Considerations

- **Find the bottleneck first:** scaling a non-bottleneck wastes money.
- **Test in a production-like environment:** data volume and topology matter.
- **Use realistic workloads:** mix of operations, data sizes and think time.
- **Protect dependencies:** use rate limiting, queues and backpressure so
  overload degrades gracefully instead of cascading.
- **Watch tail latency:** p95/p99 often reveal problems averages hide.
- **Automate:** run baseline performance checks in the pipeline and compare
  against previous results to catch regressions.
- **Observe in production:** dashboards and alerts on saturation validate the plan.

## Common Pitfalls

- Testing only the happy path or with unrealistically small datasets.
- Load generators that are themselves the bottleneck.
- Ignoring shared downstream systems (databases, third-party APIs).
- Sizing for average load instead of peak.
- Treating a one-off test as permanent proof after the system changes.

## Quick Review Questions

1. How do load, stress and soak tests differ in purpose?
2. Why is headroom needed even when autoscaling is enabled?
3. Why are percentile latencies more useful than averages?
4. What should you identify before deciding which component to scale?
