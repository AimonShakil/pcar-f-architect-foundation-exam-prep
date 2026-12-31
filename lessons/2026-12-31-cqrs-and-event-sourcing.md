# CQRS and Event Sourcing

Study lesson on separating reads from writes and storing state as a history
of events. About a 10-minute read.

## Core Idea

- **CQRS (Command Query Responsibility Segregation):** use separate models
  for changing state (commands) and reading state (queries).
- **Event sourcing:** persist every state change as an immutable event;
  current state is derived by replaying events.
- The two are independent patterns. They are often combined, but either can
  be used alone.

## CQRS

| Side | Responsibility | Typical shape |
|------|----------------|---------------|
| Command | Validate and apply a change | Task-focused operations, enforces business rules |
| Query | Return data for display | Denormalised read models shaped for screens or reports |

- Commands express intent ("ApproveOrder"), not generic "update row".
- Queries never change state.
- Read models can use a different store, schema or scaling profile than the
  write model.
- Simple form: one database, two code paths. Fuller form: separate stores
  kept in sync by events.

## Event Sourcing

- The **event log** is the source of truth, append-only.
- Events are named in the past tense and record facts: `OrderPlaced`,
  `ItemAdded`, `PaymentCaptured`.
- Current state = fold of all events for an entity.
- **Snapshots** store periodic state so replay does not start from zero.
- **Projections** build read models by consuming the event stream.

## Why Use Them

- Natural audit trail: what happened, in what order.
- Rebuild or add read models later by replaying history.
- Read and write workloads scale independently.
- Fits event-driven architecture: events already exist to publish.

## Costs and Risks

- **Eventual consistency:** read models lag behind writes; the user interface
  must cope (for example, showing pending state).
- **More moving parts:** projections, replay tooling, monitoring of lag.
- **Event schema evolution:** old events live forever, so changes need
  versioning and upcasting (converting old events to the new shape).
- **Deleting data is hard:** an immutable log conflicts with erasure
  requirements; options include per-subject encryption keys or keeping
  personal data outside the log.
- **Unfamiliar model:** a learning curve for the team.

## When to Apply

- Good fit: complex domains with rich business rules, strong audit needs,
  very different read and write loads.
- Poor fit: simple CRUD applications, small teams with no need for history.
- Apply to one bounded context, not the whole system. See the lesson on
  domain-driven design.

## Design Considerations

- Make projection handlers **idempotent**; events may be delivered more than
  once (see idempotency lesson).
- Keep events small, meaningful and stable; avoid leaking internal structure.
- Publish events reliably, for example with an outbox, so state change and
  event do not diverge.
- Monitor projection lag and provide a way to rebuild a projection.
- Document the consistency guarantees consumers can expect.

## Quick Review Questions

1. How do CQRS and event sourcing differ, and can one be used without the
   other?
2. What is a projection, and why must it tolerate duplicate events?
3. Why is event schema evolution harder than table migration?
4. What user-facing effect does eventual consistency have on read models?
5. Give one case where plain CRUD is the better choice.
