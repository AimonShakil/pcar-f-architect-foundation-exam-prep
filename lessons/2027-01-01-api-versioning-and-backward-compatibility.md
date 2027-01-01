# API Versioning and Backward Compatibility

Study lesson on changing interfaces without breaking the consumers that
depend on them. About a 10-minute read.

## Core Idea

- A published interface (REST API, event schema, library, database view) is a
  **contract**. Consumers build on it and you cannot see all of them.
- **Backward compatible:** existing consumers keep working after the change.
- **Forward compatible:** old consumers tolerate data produced by newer
  producers (for example by ignoring unknown fields).
- The architect's goal: evolve the contract while keeping breaking changes
  rare, deliberate and well communicated.

## Breaking vs Non-Breaking Changes

| Usually non-breaking | Usually breaking |
|----------------------|------------------|
| Add a new optional field | Remove or rename a field |
| Add a new endpoint | Change a field's type or meaning |
| Add a new enum value (if consumers tolerate it) | Make an optional input required |
| Relax validation | Tighten validation |
| Add an optional query parameter | Change error codes or status semantics |

- "Non-breaking" depends on consumer behaviour: a strict client that rejects
  unknown fields or enum values can break on an additive change.
- Changing *behaviour* (ordering, defaults, rate limits) can break consumers
  even when the schema is unchanged.

## Robustness Principles

- **Tolerant reader:** consumers ignore fields they do not understand and do
  not depend on field order.
- **Additive evolution first:** prefer adding over changing.
- **Explicit optionality:** new fields are optional with sensible defaults.
- **Stable identifiers:** never reuse an ID or field name with a new meaning.

## Versioning Approaches

| Approach | Example shape | Trade-off |
|----------|---------------|-----------|
| URI path | `/v2/orders` | Obvious and easy to route; clients must change URLs |
| Header / media type | `Accept: application/vnd.example.v2+json` | Clean URLs; less visible, harder to test by hand |
| Query parameter | `/orders?version=2` | Simple; easy to forget or cache incorrectly |
| No explicit version | Additive-only evolution | Least overhead; needs discipline and tolerant clients |

- Pick one convention per organisation and apply it consistently.
- Version the contract, not every internal change.
- Running multiple versions side by side raises cost: more code paths, tests
  and documentation.

## Evolving Without a New Version: Expand and Contract

A safe pattern for breaking changes, also used for database migrations:

1. **Expand:** add the new field/endpoint alongside the old one.
2. **Migrate:** move consumers to the new form; track who still uses the old.
3. **Contract:** remove the old form once usage is gone or the deadline passes.

Producers may need to populate both old and new forms during the overlap.

## Deprecation and Communication

- Announce deprecation with a **clear timeline** and a migration guide.
- Signal it in the interface itself where possible (documentation, response
  headers, warnings in logs).
- Measure real usage per version and per consumer before switching anything
  off.
- Decide a support policy up front (for example, how many versions are
  supported at once) and record it, ideally as an architecture decision.

## Contract Testing and Tooling

- **Consumer-driven contract tests:** consumers publish the expectations they
  rely on; producers run them in CI so a breaking change fails the build.
- **Schema compatibility checks:** compare the new schema with the previous
  one automatically (for API descriptions or event schemas).
- **Schema registries** for events help enforce compatibility rules between
  producers and consumers.
- Canary releases and feature flags let you expose a change gradually.

## Events and Persistent Data

- Events are stored and replayed, so old versions live on. Consumers must
  handle every schema version still present (or you must upcast old events).
- Message formats with explicit field identifiers or optional fields make
  additive change easier than position-based formats.
- Database schema changes that touch a shared interface follow the same
  expand-and-contract discipline.

## Common Pitfalls

- Treating "internal" APIs as changeable at will when many teams use them.
- Versioning too often, leaving many versions to support.
- Removing a version with no usage data or no communicated deadline.
- Breaking consumers by changing semantics while the schema looks identical.
- Assuming all consumers upgrade at the same time as the producer.

## Quick Review Questions

1. Which changes are usually breaking, and why can an "additive" change still
   break a strict client?
2. What is the tolerant reader principle?
3. Compare URI-path and header-based versioning.
4. Describe the expand-and-contract steps.
5. How do consumer-driven contract tests catch breaking changes early?
6. Why are event schemas harder to evolve than request/response APIs?
