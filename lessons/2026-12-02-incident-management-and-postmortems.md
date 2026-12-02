# Incident Management and Postmortems

Exam-prep notes on how architects design for, and learn from, production incidents.

## Why It Matters

Failures are certain; the architecture and the process decide how long they
last and whether they repeat.

- **Goal:** restore service quickly, then reduce the chance of recurrence.
- **Trade-off:** speed of response versus care and coordination.
- **Outcome:** shorter outages, shared learning, and fewer repeat failures.

## Incident Lifecycle

| Phase | Purpose |
|-------|---------|
| Detect | Alerts or user reports reveal a problem |
| Triage | Assess impact and assign a severity |
| Mitigate | Stop the harm first (rollback, failover, flag off) |
| Resolve | Fix the underlying cause |
| Review | Run a postmortem and track follow-up actions |

- **Mitigate before diagnosing:** restoring service beats finding root cause.
- Prefer reversible mitigations: rollback, traffic shift, disabling a feature flag.

## Severity Levels

Teams usually define a small scale (for example SEV1 to SEV4) based on impact.

- Define levels by **user impact**, not by which component failed.
- Each level sets who is paged, how often updates go out, and who is in charge.
- Agree the scale **before** an incident, not during one.

## Roles During an Incident

- **Incident commander:** coordinates, makes decisions, delegates.
- **Operations / responders:** investigate and apply fixes.
- **Communications lead:** updates stakeholders and customers.
- **Scribe:** keeps a timeline of actions and observations.
- One person leads; others do not issue competing instructions.

## Useful Metrics

- **MTTD:** mean time to detect.
- **MTTR:** mean time to restore (definitions of "R" vary, so state which one).
- **Incident frequency** and **change failure rate** help show trends.
- Treat averages with care: a few long incidents can hide in a mean.
- SLOs and error budgets (see the observability lesson) give a shared
  basis for deciding how much reliability work is enough.

## Architecting for Operability

- **Observability:** metrics, logs and traces that answer new questions.
- **Runbooks:** short, tested steps for known failure modes.
- **Safe change:** progressive delivery and fast rollback (see deployment
  strategies).
- **Blast-radius limits:** cells, bulkheads and tenant isolation.
- **Graceful degradation:** keep core functions alive when parts fail.
- **On-call sustainability:** actionable alerts only; avoid alert fatigue.

## Blameless Postmortems

A postmortem is a written review after an incident.

- **Blameless:** focus on system and process gaps, not individuals. People
  who fear blame hide information.
- Typical contents: summary, impact, timeline, contributing factors,
  what went well, what went poorly, and action items.
- Avoid a single "root cause"; incidents usually have several contributing factors.
- **Action items** need an owner and a due date, or they will not happen.
- Share the review widely so other teams can learn.

## Common Pitfalls

- Debugging while users are still impacted, instead of mitigating first.
- No agreed severity scale, so every incident is treated differently.
- Postmortems that list actions nobody tracks.
- Alerts on causes (CPU high) instead of symptoms (users failing).
- Never practising: untested runbooks fail when needed.

## Practising Response

- **Game days:** rehearse a failure scenario with the real team.
- **Chaos experiments:** inject faults in a controlled way (see resilience
  and disaster recovery).
- **Handover drills:** confirm that on-call engineers can find the runbooks.

## Quick Review Questions

1. Why should mitigation come before root-cause analysis?
2. What should a severity level be based on?
3. What makes a postmortem "blameless", and why does it matter?
4. Why do postmortem action items need an owner and due date?
5. Name three architectural features that make a system easier to operate.
