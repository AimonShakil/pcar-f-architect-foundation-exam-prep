# Platform Engineering and Internal Developer Platforms

Study lesson on building shared, self-service platforms that help product
teams deliver software. About a 10-minute read.

## Core Idea

- **Platform engineering:** designing and running shared tooling and
  infrastructure as an internal *product*, with product teams as customers.
- **Internal developer platform (IDP):** the set of self-service capabilities
  (environments, pipelines, deployment, observability, secrets) teams use.
- **Goal:** reduce the cognitive load on product teams so they spend more
  time on business features and less on undifferentiated plumbing.

## Why Architects Care

- Without a platform, every team solves the same problems differently.
- Inconsistent solutions make security, compliance and cost control harder.
- A good platform encodes architectural decisions as defaults rather than
  documents people must remember to follow.
- It links to other topics: CI/CD, GitOps, observability, secrets management
  and Conway's Law / team topologies.

## Typical Platform Capabilities

| Capability | Example of what it offers |
|------------|---------------------------|
| Environment provisioning | Create a dev or test environment on demand |
| Build and deploy | Standard pipelines and deployment strategies |
| Runtime | Container or serverless hosting with sane defaults |
| Observability | Logging, metrics and tracing wired in by default |
| Security | Secrets handling, identity, policy checks built in |
| Service catalog | Discoverable list of services, owners and docs |

## The "Golden Path"

- A **golden path** (or paved road) is the recommended, well-supported way
  to do a common task, such as creating a new service.
- It should be the *easiest* option, not just the mandated one.
- Teams may step off the path when they have a real need, but then take on
  more of the support burden themselves.
- Typical form: a **template** that generates a repository, pipeline,
  deployment config and monitoring in one step.

## Platform as a Product

- **Know your users:** talk to product teams; gather their pain points.
- **Voluntary adoption is a signal:** if teams avoid the platform, treat it
  as feedback about usability or fit.
- **Roadmap and support:** have an owner, documentation and a way to
  request changes.
- **Measure outcomes:** for example time to first deployment, onboarding
  time and team satisfaction. Choose measures that fit your context.
- **Avoid the ticket queue:** self-service via APIs, templates or a portal
  beats filing requests to a central team.

## Team Model

- A dedicated **platform team** builds and operates the platform.
- It works with product (stream-aligned) teams using a service-style
  relationship, often called *X-as-a-Service* in team topologies.
- Keep the platform team's scope focused; it should not become a
  bottleneck for every change.

## Design Principles

- **Self-service first:** users act without waiting on another team.
- **Opinionated but composable:** strong defaults, with escape hatches.
- **Guardrails over gates:** automated policy checks guide teams instead of
  manual approvals that slow them down.
- **Declarative and versioned:** define platform resources as code.
- **Thin layers:** build on existing managed services where sensible; see
  build-vs-buy trade-offs.

## Common Pitfalls

- **Building a platform nobody asked for:** skipping user research.
- **Mandating adoption without value:** teams work around it.
- **Too much abstraction:** hides details teams need to debug.
- **One-size-fits-all:** ignores teams with legitimately different needs.
- **Neglecting operations:** the platform becomes a critical dependency and
  needs its own reliability targets and on-call support.
- **Big-bang rollout:** better to start with the biggest pain point and
  grow incrementally.

## Trade-offs

| Benefit | Cost |
|---------|------|
| Consistency and faster onboarding | Upfront investment and a team to staff |
| Security and compliance by default | Platform becomes a shared dependency |
| Less duplicated effort | Risk of constraining innovation |

## Quick Review Questions

1. What problem does an internal developer platform try to solve?
2. What is a golden path, and why should it be the easiest option?
3. Why is "platform as a product" a useful mindset?
4. What is the difference between a guardrail and a gate?
5. Name two pitfalls that cause teams to avoid a platform.
6. Why does the platform itself need reliability targets?
