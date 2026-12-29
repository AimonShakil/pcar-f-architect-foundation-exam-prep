# Policy as Code and Guardrails

Study lesson on expressing rules as machine-checkable code and enforcing
them automatically. About a 10-minute read.

## Core Idea

- **Policy:** a rule about what is allowed (for example "storage must be
  encrypted" or "no public databases").
- **Policy as code:** write the rule in a version-controlled, executable
  form so a tool can evaluate it, instead of relying on documents and
  manual review.
- **Guardrail:** an automated control that keeps teams within safe bounds
  while leaving them free to move quickly inside those bounds.
- Contrast with a **gate**: a manual approval step that waits for a person.

## Why Architects Care

- Written standards that nobody checks drift out of date and are applied
  inconsistently.
- Manual review boards do not scale with the number of teams and changes.
- Automated checks give fast, consistent, auditable feedback.
- Rules held in a repository can be reviewed, tested and versioned like any
  other code.

## Where Policies Can Be Enforced

| Point | Example | Trade-off |
|-------|---------|-----------|
| Editor / pre-commit | Lint IaC files locally | Fastest feedback, easy to skip |
| CI pipeline | Scan IaC plan, images, dependencies | Central, but only covers what goes through the pipeline |
| Admission control | Cluster rejects non-compliant workloads | Hard to bypass, can block deployments |
| Cloud account level | Organisation-wide deny rules | Strong boundary, coarse-grained |
| Runtime / continuous scan | Detect drift and misconfiguration | Finds issues after the fact |

- Layering several points is common: early for speed, late for assurance.

## Enforcement Modes

- **Advisory:** report violations but do not block.
- **Soft / warn:** block unless explicitly overridden with a recorded reason.
- **Hard / deny:** block with no override.
- Roll out new policies in advisory mode first, then tighten, to avoid
  surprising teams.

## Typical Policy Areas

- Security: encryption, public exposure, least-privilege identities.
- Compliance: required tags, approved regions, retention settings.
- Cost: allowed instance sizes, mandatory ownership tags.
- Reliability: required health checks, resource limits, replica counts.
- Supply chain: approved base images, signed artifacts.

## Design Principles

- **Paved road first:** make the compliant path the easiest one, with
  templates that already satisfy the policies.
- **Clear messages:** a failure should say what is wrong and how to fix it.
- **Test the policies:** include passing and failing examples as unit tests.
- **Exceptions are explicit:** time-boxed, owned and recorded, not silent.
- **Single source of truth:** one policy definition reused across stages
  where possible.
- **Version and review:** changes to policy go through pull requests, like
  application code.

## Pitfalls

- Too many strict rules at once cause alert fatigue and workarounds.
- Policies with no owner become stale or contradict each other.
- Enforcing only in CI leaves manual changes in the console unchecked.
- Treating the policy engine as the only control; it complements, not
  replaces, least privilege and design review.
- False sense of compliance: a passing check proves only what it tests.

## Example: This Repository

The `check-file-types` workflow is a small policy as code example. The
rule "every file must be Markdown" lives in version control, runs on every
pull request, and is required before merging: an automated, hard-deny
guardrail.

## Quick Review Questions

1. How does a guardrail differ from a manual approval gate?
2. Why might you start a new policy in advisory mode?
3. Name two points where a policy can be enforced and one trade-off of each.
4. Why should exceptions be time-boxed and recorded?
5. What does a passing policy check not prove?
