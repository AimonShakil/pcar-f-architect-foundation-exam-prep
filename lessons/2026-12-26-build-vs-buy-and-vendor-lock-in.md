# Build vs Buy and Vendor Lock-In

Study lesson on deciding whether to build a capability or adopt an existing
product or service, and on managing dependence on a vendor. About a
10-minute read.

## Core Idea

- **Build:** develop and run the capability yourself.
- **Buy:** license a product, use a SaaS or managed service, or adopt open
  source with or without commercial support.
- **Vendor lock-in:** the cost and difficulty of switching away from a
  chosen provider or technology.
- Lock-in is a trade-off to be sized and accepted, not something to avoid
  at all costs.

## Why Architects Care

- The choice shapes cost, speed, risk and team workload for years.
- Teams tend to overestimate how unique their needs are and underestimate
  long-term maintenance.
- The decision is hard to reverse once data and integrations accumulate.
- It should be recorded and revisited, for example in an ADR.

## Questions to Ask

- Is this capability a **differentiator** for the business, or a commodity
  (authentication, email, payments, logging)?
- Does an existing option meet most needs without heavy customisation?
- What is the **total cost of ownership** over several years?
- Does the team have the skills and capacity to build *and operate* it?
- What are the security, compliance and data-residency requirements?
- How quickly is the capability needed?

## Total Cost of Ownership

| Cost area | Build | Buy |
|-----------|-------|-----|
| Initial effort | Design, development, testing | Evaluation, integration, onboarding |
| Ongoing | Maintenance, patching, on-call, upgrades | Subscription or usage fees, renewals |
| Hidden | Opportunity cost of staff time | Customisation, workarounds, training |
| Exit | Replacing your own code | Data export, re-integration, contract terms |

- Count people time, not only licence or infrastructure fees.
- Usage-based pricing can grow faster than expected at scale.

## Options Between the Extremes

- **Buy and configure:** use the product mostly as it comes.
- **Buy and extend:** use plugins or APIs for gaps.
- **Open source, self-run:** no licence fee, but you carry operations.
- **Managed open source:** open-source technology run by a provider.
- **Build on a platform:** write custom logic on bought building blocks.

## Kinds of Lock-In

| Kind | Example |
|------|---------|
| Data | Proprietary formats, no easy export |
| API / code | Application written against provider-specific services |
| Skills | Team expertise tied to one product |
| Contractual | Long terms, minimum commitments, exit fees |
| Operational | Tooling, runbooks and monitoring built around one provider |

## Managing Lock-In

- **Isolate:** put provider-specific code behind an interface or adapter
  so changes stay local.
- **Prefer open standards and formats** where they cost little.
- **Keep data portable:** verify export works *before* you need it.
- **Review contract terms:** exit clauses, data return, price changes.
- **Decide deliberately:** sometimes deep use of a provider's features is
  worth the lock-in because it delivers speed and lower operations cost.
- **Avoid over-abstraction:** a generic layer over everything adds cost and
  often hides useful features; a multi-provider design has its own
  complexity.

## Vendor Evaluation Checklist

- Fit against requirements, including non-functional ones.
- Security posture, compliance evidence and incident history.
- Availability commitments (SLAs) and what remedies they offer.
- Roadmap and financial stability; what happens if the vendor ends the
  product.
- Integration options and quality of documentation.
- Support model and responsiveness.
- Proof of concept against your real workload.

## Common Pitfalls

- Building a commodity capability because "ours is special".
- Buying a product and then customising it until upgrades are impossible.
- Ignoring operational cost of self-run open source.
- Comparing only licence price with build cost.
- Skipping an exit plan, then discovering data cannot be exported.
- Treating the decision as permanent instead of reviewing it as needs change.

## Relation to Other Topics

- **Architecture decision records:** capture the options, criteria and
  reasoning.
- **Cost optimization and FinOps:** usage-based pricing needs monitoring.
- **Software supply chain security:** third-party components bring their
  own risks.
- **Cloud migration strategies:** managed services are a common "buy"
  choice.
- **Evolutionary architecture:** isolating providers keeps change cheap.

## Quick Review Questions

1. When is building more justified than buying?
2. Which costs are often missed in a build-vs-buy comparison?
3. Name three kinds of vendor lock-in.
4. How can an adapter layer reduce lock-in, and what is its downside?
5. Why verify data export before committing to a vendor?
