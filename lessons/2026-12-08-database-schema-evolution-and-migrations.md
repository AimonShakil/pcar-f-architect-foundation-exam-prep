# Database Schema Evolution and Zero-Downtime Migrations

Exam-prep notes on changing a database schema while the system keeps running.

## Why It Matters

Application code can be rolled back in seconds; data usually cannot. A schema
change touches shared, stateful storage that old and new application versions
may both use during a rollout. Treating schema changes as a design concern,
not a last-minute script, avoids outages and data loss.

- **Core problem:** during a deployment, old and new code run at the same time
  against one schema.
- **Goal:** every schema state works with both the previous and next release.
- **Principle:** make changes small, reversible where possible, and separate
  from the code release that depends on them.

## Migrations as Code

- **Versioned migrations:** store ordered, immutable migration files in the
  same repository as the application.
- **Repeatable:** the same migrations build any environment from scratch.
- **Reviewed and tested:** run them in CI against a realistic copy of the
  schema.
- **Never edit an applied migration:** add a new one instead.

## Expand and Contract

The standard pattern for backward-compatible change, also called parallel
change.

| Phase | Action | Compatible with |
|-------|--------|-----------------|
| Expand | Add the new column or table (nullable or defaulted) | Old and new code |
| Migrate | Dual-write, then backfill existing rows | Old and new code |
| Switch | Read from the new structure | New code |
| Contract | Remove the old column or table | New code only |

- Each phase ships as its own release.
- Contract only after no running version needs the old structure.

## Example: Renaming a Column

A direct rename breaks old code the moment it runs. Instead:

1. Add the new column.
2. Deploy code that writes to both columns.
3. Backfill old rows in small batches.
4. Deploy code that reads the new column.
5. Stop writing the old column, then drop it in a later release.

## Risky Operations

- **Dropping or renaming columns:** break running code that still uses them.
- **Adding a non-null column without a default:** fails on existing rows.
- **Long locks:** some changes block reads or writes on large tables; check
  how your database engine handles each operation.
- **Large backfills:** run in batches with throttling to avoid load spikes
  and replication lag.
- **Changing a column type:** may rewrite the whole table.

## Rollback and Recovery

- **Prefer roll-forward:** a quick corrective migration is often safer than
  reversing data changes.
- **Destructive steps last:** delay drops so a code rollback still works.
- **Back up first** for irreversible changes, and rehearse the restore.
- **Feature flags** let you switch reads between old and new structures
  without a deployment.

## Architectural Considerations

- **Database per service:** limits the blast radius of a schema change to one
  team and one deployment unit.
- **Shared databases:** a schema change becomes a cross-team coordination
  problem; treat the schema as a public contract.
- **Events and APIs:** version message and API schemas too, and make consumers
  tolerant of unknown fields.
- **Tooling:** use a migration tool that records applied versions and
  detects drift between environments.
- **Ownership:** assign a clear owner for each schema and its migrations.

## Common Pitfalls

- Coupling a breaking schema change and its code change in one release.
- Testing migrations only on small, empty development databases.
- Running a long migration during peak traffic with no timeout or monitoring.
- Forgetting background jobs, reports and other readers of the old column.

## Quick Review Questions

1. Why must schema changes work with two application versions at once?
2. What are the four phases of expand and contract?
3. How would you rename a column without downtime?
4. Why is roll-forward often preferred over reversing a migration?
5. How does database-per-service reduce migration risk?
