# Cloud Migration Strategies

Study lesson on choosing how to move existing workloads to the cloud. About
a 10-minute read.

## Core Idea

- **Migration strategy:** a per-workload decision on how much to change an
  application while moving it.
- **Trade-off:** less change means a faster, lower-risk move but fewer cloud
  benefits; more change costs more up front but can improve cost, resilience
  and agility.
- **Portfolio view:** different workloads in the same estate usually get
  different strategies.

## Common Strategies (the "Rs")

Names and counts vary between vendors; the ideas below are the common ones.

| Strategy | What happens | Typical fit |
|----------|--------------|-------------|
| Rehost ("lift and shift") | Move as-is to cloud VMs | Deadline pressure, little time to change code |
| Replatform | Small changes, e.g. managed database instead of self-run | Quick wins without a rewrite |
| Refactor / re-architect | Redesign for cloud-native capabilities | Core systems needing scale or agility |
| Repurchase | Replace with a SaaS product | Commodity functions (email, HR, CRM) |
| Retire | Switch the system off | Unused or duplicated applications |
| Retain | Leave where it is for now | Regulatory, latency or recent-investment reasons |

## Choosing a Strategy

Questions to ask for each workload:

1. What is the business driver: cost, speed, resilience, exit from a data
   centre, new capability?
2. How critical is it, and what downtime can it tolerate?
3. What are its dependencies (databases, network, shared services)?
4. Is the code understood and testable, or a black box?
5. Are there data residency, licensing or compliance constraints?
6. Does the team have the skills to operate it in the cloud?

## Migration Approaches

- **Big bang:** move everything in one cut-over. Simple to reason about but
  high risk and a hard rollback.
- **Phased / wave-based:** group workloads into waves, starting with
  low-risk ones to build experience.
- **Strangler pattern:** route traffic gradually from the old system to new
  components until the old one can be retired.
- **Hybrid period:** old and new run side by side; plan for network links,
  identity and latency between them.

## Data Migration

- Data is often the hardest part: size, transfer time and consistency.
- **Offline copy:** simple, needs a downtime window.
- **Continuous replication then cut-over:** keeps downtime short; needs
  validation that source and target match.
- Test the rollback path before cut-over day.
- Keep data protection and access controls at least as strong as before.

## Architectural Considerations

- **Landing zone first:** set up accounts, networking, identity, logging and
  guardrails before moving workloads.
- **Discovery:** inventory applications and dependencies; undocumented
  dependencies are a common source of failed cut-overs.
- **Cost:** lifted workloads are often over-sized; right-size after
  observing real usage (see the FinOps lesson).
- **Observability and security:** carry over monitoring, alerting and
  controls; do not treat them as post-migration work.
- **Exit and lock-in:** note how hard it would be to move again.

## Pitfalls

- Lift and shift everything, then never optimise.
- Migrating before understanding dependencies.
- Refactoring every system when many only need rehosting or retiring.
- No agreed success criteria or rollback plan.
- Ignoring operating-model change: teams must learn to run cloud systems.

## Quick Review Questions

1. How does replatform differ from rehost and from refactor?
2. When is retire or retain the right answer?
3. Why build a landing zone before migrating workloads?
4. What does the strangler pattern reduce compared with a big bang?
5. Why is data migration often the riskiest step?
