# GitOps and Declarative Delivery

Study lesson on using Git as the source of truth for system state. About a
10-minute read.

## Core Idea

- **GitOps:** the desired state of infrastructure and applications is
  declared in a Git repository, and an automated agent makes the running
  system match it.
- **Declarative:** you describe *what* the system should look like, not the
  steps to get there.
- **Reconciliation:** a controller repeatedly compares desired state (Git)
  with actual state (the environment) and corrects any difference.

A change to production becomes a reviewed commit, not a manual action.

## Push vs Pull Delivery

| Aspect | Push (classic CI/CD) | Pull (GitOps agent) |
|--------|----------------------|---------------------|
| Who applies changes | Pipeline runs deploy commands | Agent inside the environment pulls from Git |
| Credentials | Pipeline holds cluster/cloud credentials | Credentials stay inside the environment |
| Drift handling | Not noticed until the next deploy | Detected and corrected continuously |
| Rollback | Re-run an old pipeline | Revert the commit |

## Typical Flow

1. Developer opens a pull request that changes a manifest or config file.
2. CI validates it: linting, schema checks, policy checks, tests.
3. Reviewers approve and the change merges to the main branch.
4. The agent detects the new commit and applies it to the environment.
5. The agent reports sync and health status back.

## Key Practices

- **Separate app code from environment config** when release cadence or
  ownership differs; a config repo can have its own review rules.
- **Promote by commit:** move a change from dev to staging to production by
  merging or copying the same versioned artifact reference.
- **Pin versions:** reference immutable image tags or digests, not `latest`.
- **Protect the branch:** require reviews and passing checks, as this repo
  does for `main`.
- **Keep secrets out of Git in plain text:** use encrypted secrets or an
  external secrets manager referenced from Git.

## Benefits

- Full audit trail: who changed what, when and why.
- Easy rollback and disaster recovery: rebuild from Git.
- Consistency across environments.
- Reduced need to give humans direct production access.

## Trade-offs and Pitfalls

- **Drift policy:** decide whether the agent auto-reverts manual changes or
  only alerts. Emergency fixes need a defined path.
- **Secrets:** need extra tooling because plain text is not acceptable.
- **Repo sprawl:** many environments can mean many overlays and duplication.
- **Eventual consistency:** a merge does not mean the change is live yet;
  watch sync status.
- **Not everything is declarative:** data migrations and one-off tasks need
  separate handling.

## Link to Other Lessons

- Infrastructure as code supplies the declarative definitions.
- Deployment strategies (canary, blue/green) can be expressed as config
  changes.
- Secrets management and supply chain security shape what is safe to store
  and apply.

## Quick Review Questions

1. How does a pull-based agent differ from a push-based pipeline?
2. What is drift, and how does GitOps handle it?
3. Why is "revert the commit" a useful rollback model?
4. Why should deployments reference immutable versions?
5. What must be decided about manual emergency changes?
