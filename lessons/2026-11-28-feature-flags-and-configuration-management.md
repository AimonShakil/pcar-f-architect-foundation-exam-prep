# Feature Flags and Configuration Management

Study lesson on separating deploying code from releasing features, and on
managing runtime configuration safely. Roughly a 10-minute read.

> These are general study notes, not a statement of the official exam objectives.

## Why it matters

Deploying code and exposing a feature to users are two different decisions.
Feature flags (also called feature toggles) let you make them independently,
which reduces release risk and supports frequent integration.

- **Deploy:** new code reaches production, possibly switched off.
- **Release:** the feature is turned on for some or all users.
- **Benefit:** rollback becomes flipping a flag, not redeploying.

## Types of flags

| Type | Purpose | Typical lifespan |
|------|---------|------------------|
| Release flag | Hide unfinished work; enable trunk-based development | Short |
| Experiment flag | A/B tests, comparing variants | Short to medium |
| Ops flag | Kill switch or load-shedding control for risky features | Long |
| Permission flag | Entitlements, e.g. premium tiers or beta groups | Long |

Knowing which type you have tells you when it should be removed.

## Rollout patterns

- **Percentage rollout:** enable for 1%, then 10%, then 100%, watching metrics.
- **Targeted rollout:** internal users first, then a beta group, then everyone.
- **Kill switch:** a fast, well-known way to disable a feature during an incident.
- **Dark launch:** run new code paths in production without showing results.

Flags complement, but do not replace, deployment strategies such as canary and
blue/green releases.

## Architectural considerations

- **Evaluation point:** decide where flags are evaluated (client, service, or
  edge) and keep that consistent.
- **Consistency:** a user should see the same variant across requests and
  across services; use a stable key such as a user ID for bucketing.
- **Default values:** define a safe default if the flag service is unreachable.
  The flag system must not become a single point of failure.
- **Performance:** cache flag values locally and refresh periodically rather
  than calling a remote service on every request.
- **Auditability:** record who changed which flag and when.
- **Access control:** limit who can change production flags; treat it like a
  production change.

## Flag debt

Every flag adds branches to the code and combinations to test.

- Give each flag an owner and an expected removal date.
- Remove release flags once fully rolled out, along with the dead code path.
- Be wary of flags that depend on other flags; the number of states grows fast.
- Test both the on and off paths while the flag exists.

This is a form of technical debt, so it fits into regular maintenance work.

## Configuration management

Flags are one kind of runtime configuration. Good practice for all of it:

- **Separate config from code:** the same artifact runs in every environment;
  only configuration differs (build once, deploy many).
- **Version control:** keep non-secret configuration in source control and
  change it through review.
- **Secrets are different:** keep them in a dedicated secrets manager, not in
  flag or config files.
- **Validate on load:** reject malformed config early and fail safely.
- **Avoid drift:** manually edited environments diverge; prefer declarative,
  automated config changes.
- **Dynamic vs static:** decide which settings can change without a restart and
  make sure services handle changes safely.

## Trade-offs

| Benefit | Cost |
|---------|------|
| Fast rollback and gradual exposure | More code paths and test combinations |
| Decouples deploy from release | Risk of stale flags and hidden behavior |
| Enables experiments | Dependency on a flag service and its availability |
| Lets non-engineers control releases | Needs strong access control and audit |

## Quick review questions

1. How does a feature flag separate deployment from release?
2. Name four flag types and say which should be short-lived.
3. Why should a flag system have safe defaults?
4. What problems arise from long-lived release flags?
5. Why keep secrets out of general configuration and flag stores?
6. How do feature flags relate to canary deployments?
