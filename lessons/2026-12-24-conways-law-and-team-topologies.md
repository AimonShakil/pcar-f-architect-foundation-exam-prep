# Conway's Law and Team Topologies

Study lesson on how team structure shapes system architecture. About a
10-minute read.

## Core Idea

- **Conway's law:** the structure of a system tends to mirror the
  communication structure of the organisation that builds it.
- **Why it matters to architects:** architecture and team design influence
  each other, so designing one without the other often fails.
- **Inverse Conway manoeuvre:** shape teams deliberately so the desired
  architecture emerges.

## Conway's Law in Practice

- Three teams building a compiler tend to produce a three-pass compiler.
- Separate frontend, backend and database teams tend to produce a layered
  system where most features need all three teams.
- Hard-to-reach teams tend to be separated by a rigid interface, such as a
  ticket queue or a heavyweight API contract.
- A boundary that crosses team lines is costly to maintain; a boundary
  inside one team is cheap to change.

## Team Structures and Their Effects

| Structure | Typical architectural effect | Typical drawback |
|-----------|------------------------------|------------------|
| Component teams (UI, API, DB) | Layered architecture | Many hand-offs per feature |
| Feature / stream-aligned teams | Vertical slices of the system | Risk of duplicated effort |
| One team per large monolith | Tightly coupled modules | Team grows past manageable size |
| Team per service, no shared domain view | Fragmented services | Inconsistent or overlapping models |

## Team Topologies (Common Framing)

Team Topologies is a popular model describing a small set of team types and
interaction modes.

- **Stream-aligned team:** owns a flow of work for a business area end to
  end.
- **Platform team:** provides internal services that reduce other teams'
  workload.
- **Enabling team:** helps other teams adopt new skills or tools for a
  period.
- **Complicated-subsystem team:** owns a part needing deep specialist
  knowledge.

Interaction modes:

- **Collaboration:** two teams work closely for a time to discover
  something.
- **X-as-a-service:** one team consumes another's offering with minimal
  coordination.
- **Facilitating:** one team coaches another.

## Cognitive Load

- Each team can only hold so much in its head: code, operations, domain.
- Overloaded teams slow down and cut corners.
- Size a team's ownership to fit its capacity. If a service or domain is too
  big for one team, that is a signal to split it.
- A platform team can reduce load by hiding undifferentiated work such as
  deployment and observability setup.

## Linking Teams to Boundaries

- Align team ownership with bounded contexts (see the DDD lesson).
- Prefer service boundaries that one team can own, build, deploy and run.
- Keep communication across team boundaries low-frequency and
  contract-based.
- Watch for shared ownership: a component owned by "everyone" is often
  owned by no one.

## Architectural Considerations

- **Reorganisation is an architecture change:** moving people changes
  coupling over time.
- **Review both together:** when proposing a new architecture, ask which
  teams would own each part and how they would communicate.
- **Platform as product:** treat the internal platform as a product with
  users, and gather their feedback.
- **Avoid forced coupling:** if two teams must release together
  constantly, the boundary is probably in the wrong place.
- **Evolve:** team and system boundaries should be revisited as the
  business changes.

## Common Pitfalls

- Splitting into microservices without changing team structure, resulting
  in a distributed monolith.
- Creating a platform team that acts as a gatekeeper rather than an enabler.
- Using the inverse Conway manoeuvre without allowing time for the
  architecture to follow.
- Ignoring informal communication paths, which often matter more than the
  org chart.

## Quick Review Questions

1. What does Conway's law state?
2. What is the inverse Conway manoeuvre?
3. Name the four team types in the Team Topologies framing.
4. How does cognitive load influence where to draw a service boundary?
5. Why can splitting into microservices without reorganising teams fail?
