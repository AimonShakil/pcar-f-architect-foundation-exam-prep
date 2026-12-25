# Chaos Engineering and Game Days

Study lesson on deliberately injecting failure to build confidence in a
system's resilience. About a 10-minute read.

## Core Idea

- **Chaos engineering:** running controlled experiments that introduce
  failure to learn how a system really behaves.
- **Goal:** find weaknesses before an unplanned incident does.
- **Not the same as random breakage:** experiments have a hypothesis, a
  limited scope and a way to stop.

## Why Architects Care

- Resilience designs (retries, failover, redundancy) are assumptions until
  they are exercised.
- Distributed systems fail in combinations that reviews rarely predict.
- Untested recovery paths often fail the first time they are needed.
- Results give evidence for design decisions and for recording in ADRs.

## Anatomy of an Experiment

1. **Define steady state:** pick measurable signals that show normal
   behaviour (error rate, latency, throughput, queue depth).
2. **Form a hypothesis:** "If one instance of service X dies, steady state
   holds."
3. **Limit the blast radius:** start with a small scope, such as one
   instance, one zone or a small share of traffic.
4. **Inject the failure:** terminate, delay, drop or exhaust something.
5. **Observe:** compare signals against steady state.
6. **Learn and fix:** if the hypothesis fails, record and fix the weakness,
   then re-run.
7. **Expand gradually:** widen scope only after smaller runs succeed.

## Common Fault Types

| Fault | Example injection | What it tests |
|-------|-------------------|---------------|
| Instance loss | Kill a process or VM | Redundancy, auto-healing |
| Latency | Add delay to a dependency | Timeouts, backpressure |
| Errors | Return failures from a dependency | Retries, circuit breakers, fallbacks |
| Resource exhaustion | Fill disk, use CPU or memory | Limits, alerts, graceful degradation |
| Network partition | Block traffic between zones | Failover, consistency behaviour |
| Dependency outage | Block a third-party service | Degraded modes |

## Game Days

- **Game day:** a scheduled exercise where a team practises failure
  response, often with a planned fault.
- Tests people and process as well as technology: alerts, runbooks,
  escalation and communication.
- Typical flow: plan scenario, brief participants, run, debrief, record
  actions.
- Can be announced or unannounced; begin announced while the practice is
  new.

## Safety Practices

- Have a clear **abort condition** and a fast way to halt the experiment.
- Confirm monitoring and alerting work *before* injecting faults.
- Run in a non-production environment first, then move to production
  carefully once confidence exists.
- Avoid experiments during incidents, peak events or major releases.
- Tell on-call staff and stakeholders in advance.
- Do not run experiments that risk data loss without tested backups.

## Prerequisites

- Good observability: without it, you cannot judge the outcome.
- Defined SLOs: they give a concrete steady state and abort threshold.
- Automated deployment and rollback.
- A blameless culture for discussing what is found.

## Common Pitfalls

- Running chaos tests with no hypothesis, so nothing is learned.
- Starting with a large blast radius.
- Finding issues but never fixing them.
- Treating it as a one-off instead of a recurring practice.
- Testing only infrastructure faults and ignoring dependency or
  human-process failures.

## Relation to Other Topics

- **Resilience and disaster recovery:** chaos experiments validate those
  designs.
- **SLOs and error budgets:** budget remaining can guide how much risk an
  experiment may take.
- **Incident management:** game days rehearse the response process.
- **Rate limiting and idempotency:** experiments show whether they hold up
  under stress.

## Quick Review Questions

1. What are the main steps of a chaos experiment?
2. Why define a steady state before injecting a fault?
3. What does a game day test that automated fault injection does not?
4. Name two safety practices for running experiments.
5. Why is observability a prerequisite?
