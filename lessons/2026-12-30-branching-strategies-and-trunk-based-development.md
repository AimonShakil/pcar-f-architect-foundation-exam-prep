# Branching Strategies and Trunk-Based Development

Study lesson on how branching choices shape integration, release speed and
risk. About a 10-minute read.

## Core Idea

- **Branching strategy:** the team's convention for where work happens and
  how it reaches production.
- The longer a branch lives apart from the shared mainline, the more it
  diverges, and the harder and riskier the merge.
- This links directly to CI: integrating small changes often is the point.

## Common Strategies

| Strategy | Shape | Typical fit |
|----------|-------|-------------|
| Trunk-based development | Everyone commits to `main` in small steps, or via very short-lived branches | Fast delivery, strong automated tests |
| GitHub Flow | Short feature branch, pull request, merge to `main`, deploy | Web services released continuously |
| Git Flow | Long-lived `develop`, plus release and hotfix branches | Versioned products with scheduled releases |
| Release branches | Cut a branch per supported version from `main` | Software maintained in several versions at once |

## Trunk-Based Development

- Branches live hours to a couple of days, not weeks.
- Incomplete work is merged but hidden with **feature flags** or
  branch by abstraction, so `main` stays releasable.
- Relies on fast, trustworthy automated tests and pull request checks.
- Reduces merge conflicts and "big bang" integrations.
- Makes continuous delivery simpler: one line of history to release from.

## Long-Lived Branches: Costs

- Painful, error-prone merges that are delayed until late.
- Code is tested in isolation, so integration bugs surface late.
- Several versions of the truth make it unclear what is actually deployed.
- Fixes must be copied across branches, and can be missed.

## When Long-Lived Branches Are Justified

- Supporting multiple released versions that customers cannot upgrade
  immediately (patch the old release branch, not only `main`).
- Regulated settings that need a frozen, auditable release candidate.
- Even then, keep the number of branches small and fix forward on `main`
  first, then backport.

## Architectural Considerations

- **Match strategy to release model:** continuously deployed service versus
  versioned, shipped product.
- **Invest in tests and fast pipelines:** short branches are only safe if
  feedback is quick.
- **Decouple deploy from release:** feature flags let unfinished code ship
  dark.
- **Protect the mainline:** require reviews and passing status checks.
- **Modular design helps:** clear module boundaries reduce overlapping
  edits and conflicts.
- **Keep history understandable:** choose merge, squash or rebase
  deliberately and apply it consistently.

## Merge Methods at a Glance

- **Merge commit:** preserves full branch history; noisier log.
- **Squash:** one commit per pull request; clean log, loses intermediate
  commits.
- **Rebase:** linear history; rewrites commits, so avoid on shared branches.

## Example: This Repository

This repo is close to GitHub Flow. Direct pushes to `main` are not allowed,
each change arrives on a short-lived branch through a pull request, and the
`check-file-types` check must pass before merging.

## Quick Review Questions

1. Why does branch lifetime affect merge risk?
2. How can trunk-based development keep `main` releasable with unfinished
   work?
3. When might release branches still be appropriate?
4. Which practices make short-lived branches safe?
5. What is one trade-off of squash merging?
