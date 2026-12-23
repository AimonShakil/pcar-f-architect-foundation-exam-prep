# Domain-Driven Design and Bounded Contexts

Study lesson on structuring software around the business domain. About a
10-minute read.

## Core Idea

- **Domain-Driven Design (DDD):** an approach that models software on the
  business domain, using the language of the people who work in it.
- **Strategic design:** deciding how to divide a large domain into parts and
  how those parts relate.
- **Tactical design:** the building blocks used inside one part.
- **Why it matters to architects:** good boundaries reduce coupling and make
  team and service splits easier to justify.

## Strategic Concepts

| Concept | Meaning | Example |
|---------|---------|---------|
| Domain | The business area the software serves | Online retail |
| Subdomain | A distinct slice of the domain | Catalogue, ordering, billing |
| Bounded context | A boundary within which a model and its terms have one meaning | "Ordering" context |
| Ubiquitous language | Shared vocabulary used by developers and domain experts inside a context | "Order", "Shipment" |
| Context map | A diagram of contexts and how they relate | Ordering depends on Billing |

## Subdomain Types

- **Core:** what differentiates the business; invest the most design effort.
- **Supporting:** necessary but not differentiating; build simply.
- **Generic:** solved problems (e.g. authentication); prefer buying or
  reusing.

## Bounded Contexts

- The same word can mean different things: a "customer" in Sales (a lead
  with preferences) differs from a "customer" in Billing (a payer with an
  invoice address).
- Trying to share one universal model across everything tends to produce a
  bloated, contested model.
- Each context owns its model and, ideally, its data.
- Contexts often align with team ownership, and sometimes with service
  boundaries. They are a logical boundary first, not necessarily a
  deployment unit.

## Context Relationships

- **Shared kernel:** two contexts share a small, jointly owned model.
- **Customer/supplier:** the upstream context takes the downstream's needs
  into account.
- **Conformist:** the downstream accepts the upstream model as is.
- **Anti-corruption layer (ACL):** a translation layer that protects a
  context's model from an external or legacy one.
- **Open host service / published language:** an upstream offers a stable,
  documented interface for many consumers.

## Tactical Building Blocks

- **Entity:** an object defined by identity that persists over time.
- **Value object:** defined by its attributes, immutable, no identity.
- **Aggregate:** a cluster of objects treated as one consistency unit, with
  a single root through which changes are made.
- **Domain event:** a record that something meaningful happened.
- **Repository:** an abstraction for loading and saving aggregates.
- **Domain service:** logic that does not belong to a single entity.

## Aggregates and Consistency

- Keep aggregates small; enforce invariants inside one aggregate in a
  single transaction.
- Reference other aggregates by identity, not by direct object links.
- Use domain events and eventual consistency between aggregates or
  contexts (see the lessons on event-driven architecture and data
  consistency).

## Link to Microservices

- A bounded context is a common starting point for a service boundary.
- Splitting by technical layer or by data table often creates chatty,
  tightly coupled services.
- A well-bounded modular monolith can hold several contexts; extract a
  service only when there is a reason (see the monolith vs microservices
  lesson).

## Trade-offs

- **Upfront modelling vs speed:** learning the domain takes time; wrong
  early boundaries are costly to move, so refine them as understanding grows.
- **Duplication vs coupling:** separate models may duplicate some data;
  that is often cheaper than shared-model coupling.
- **Overkill for simple domains:** a basic CRUD application rarely needs
  full tactical DDD.
- **Translation cost:** ACLs and integration mappings add code to maintain.

## Common Pitfalls

- Drawing contexts around technology layers instead of business meaning.
- One shared "canonical" model for the whole organisation.
- Large aggregates that cause contention and slow transactions.
- Applying DDD without involving domain experts.
- Treating every bounded context as a separate microservice from day one.

## Quick Review

- Bounded contexts give each model one clear meaning.
- The context map shows relationships; an ACL protects against foreign
  models.
- Aggregates are consistency boundaries; keep them small.
- Invest design effort in core subdomains; buy or simplify generic ones.

## Quick Review Questions

1. What problem does a bounded context solve?
2. How do core, supporting and generic subdomains differ in investment?
3. When would you place an anti-corruption layer between two contexts?
4. Why should aggregates be kept small?
5. Why is a bounded context not automatically a microservice?
