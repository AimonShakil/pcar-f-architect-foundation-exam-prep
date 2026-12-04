# SLIs, SLOs and Error Budgets

Exam-prep notes on defining, measuring and using reliability targets.

## Why It Matters

"Be reliable" is not a requirement you can design, test or negotiate. Service
level indicators and objectives turn reliability into a measurable target that
architects, developers and the business can agree on.

- **Goal:** a shared, numeric definition of "good enough" for users.
- **Trade-off:** higher reliability costs more and slows feature delivery.
- **Outcome:** reliability decisions based on data rather than opinion.

## Key Terms

| Term | Meaning |
|------|---------|
| SLI (indicator) | A measurement of service behaviour, e.g. proportion of successful requests |
| SLO (objective) | A target for an SLI over a time window, e.g. 99.9% over 30 days |
| SLA (agreement) | A contract with consequences (credits, penalties) if a target is missed |
| Error budget | The allowed unreliability: 100% minus the SLO |
| Burn rate | How fast the error budget is being consumed |

## Choosing Good SLIs

- Measure what **users experience**, not internal machine health.
- Express as a ratio: good events / valid events.
- Common SLI types: availability, latency (percentiles), correctness, freshness.
- Pick a few per critical user journey; too many dilutes focus.
- Measure as close to the user as practical (load balancer, client, synthetic probe).

## Setting SLOs

- Start from user needs and current measured performance, then refine.
- Do not aim for 100%: it is unattainable and blocks all change.
- Each extra "nine" is far more expensive than the last.
- Dependencies limit you: a service cannot sensibly promise more than the
  components it critically relies on (serial dependencies multiply availability).
- Keep the SLO tighter than any SLA so you can react before breaching a contract.

## Error Budget Example

An SLO of 99.9% successful requests over 30 days leaves a 0.1% budget.

- 30 days is 43,200 minutes, so 0.1% is about 43 minutes of full downtime
  (or an equivalent share of failed requests).
- Budget remaining: releases and experiments proceed normally.
- Budget nearly spent: slow risky changes, prioritise reliability work.
- Budget exhausted: pause feature releases until reliability recovers.

## Alerting on Burn Rate

- Alert when the budget is being consumed too quickly, not on every blip.
- Use multiple windows: a fast burn (page someone) and a slow burn (ticket).
- Alerts should be actionable and tied to user impact.

## Architectural Considerations

- **Design to the SLO:** redundancy, failover and graceful degradation should
  match the target, not exceed it.
- **Instrumentation:** build SLI measurement in from the start (see observability).
- **Tiering:** critical paths get stricter SLOs than back-office features.
- **Review:** revisit SLOs as usage, architecture and expectations change.
- **Feedback loop:** feed incident postmortems and capacity findings back into SLOs.

## Common Pitfalls

- Setting SLOs by guesswork or copying another service's numbers.
- Using averages, which hide the slow tail of requests.
- Treating the SLA as the internal target.
- Having an SLO but no agreed policy for what happens when the budget runs out.

## Quick Review Questions

1. How do an SLI, an SLO and an SLA differ?
2. What is the error budget for a 99.95% SLO, as a percentage?
3. Why is a 100% availability target a poor choice?
4. What should the team do when the error budget is exhausted?
5. Why alert on burn rate instead of single failures?
