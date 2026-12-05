# Zero Trust Architecture

Exam-prep notes on designing systems that do not trust the network by default.

## Why It Matters

Traditional "castle and moat" designs trust anything inside the corporate
network. Once an attacker is inside (stolen credentials, a compromised laptop,
a vulnerable workload), they can often move freely. Zero trust removes implicit
trust based on network location.

- **Core idea:** never trust, always verify, for every request.
- **Assumption:** the network is already hostile or breached.
- **Outcome:** a compromise in one place is contained, not a free pass.

## Key Principles

| Principle | Meaning |
|-----------|---------|
| Verify explicitly | Authenticate and authorize every request using identity, device and context |
| Least privilege | Grant minimal, time-bound access to only what is needed |
| Assume breach | Design for containment, detection and fast response |
| Micro-segmentation | Limit lateral movement with small, isolated zones |
| Continuous evaluation | Re-check trust over time, not just at login |

## Building Blocks

- **Strong identity:** users and workloads each have a verifiable identity,
  with multi-factor authentication for people.
- **Device posture:** consider whether the device is managed, patched and healthy.
- **Policy decision and enforcement:** a central policy engine decides; proxies,
  gateways or sidecars enforce at each resource.
- **Encryption everywhere:** TLS for all traffic, including internal
  service-to-service calls (mutual TLS).
- **Telemetry:** log every access decision to feed detection and audit.

## Workload Identity

Zero trust applies to services, not just people.

- Give each service its own identity (for example short-lived certificates or
  tokens) instead of shared, long-lived secrets.
- Authorize service-to-service calls explicitly ("service A may call
  endpoint X of service B").
- Rotate credentials automatically; see the secrets management lesson.

## VPN vs Zero Trust Access

| Aspect | Traditional VPN | Zero trust access |
|--------|-----------------|-------------------|
| Trust basis | Network location once connected | Identity, device and context per request |
| Access scope | Often a broad network segment | Specific application or resource |
| Lateral movement | Easier | Constrained by default |
| Failure mode | One credential exposes much | Blast radius is limited |

## Architectural Considerations

- **Zero trust is an approach, not a product.** No single tool delivers it.
- **Adopt incrementally.** Start with the most sensitive assets and
  identity, then expand.
- **Protect the policy engine.** It is a critical, high-availability
  component; design for its failure (fail closed vs fail open is a
  deliberate decision).
- **Mind usability.** Overly strict checks push users toward workarounds.
- **Combine with defense in depth.** Segmentation, patching and monitoring
  still matter.
- **Performance cost.** Per-request checks and encryption add latency;
  cache decisions carefully with short lifetimes.

## Common Pitfalls

- Treating the internal network as trusted "just for now".
- Authenticating at the edge only, with no checks between services.
- Long-lived, over-broad service credentials.
- No logging of access decisions, so breaches go unseen.

## Quick Review Questions

1. What assumption separates zero trust from a perimeter-based model?
2. Why does micro-segmentation reduce the impact of a breach?
3. How should one service prove its identity to another?
4. What trade-off exists when choosing to fail open or fail closed?
5. Why is zero trust described as an approach rather than a product?
