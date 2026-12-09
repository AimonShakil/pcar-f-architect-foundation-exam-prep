# Service Discovery, Load Balancing and Service Mesh

Exam-prep notes on how services find each other and talk reliably.

## Why It Matters

In dynamic environments, instances start, stop, scale and move constantly, so
hard-coded addresses break. Architects need a way for callers to find healthy
instances and a place to put cross-cutting network behaviour.

- **Problem:** instance addresses are ephemeral.
- **Goal:** callers reach a healthy instance without knowing where it runs.
- **Trade-off:** every layer added for this also adds latency, cost and
  operational surface.

## Service Discovery

| Approach | How it works | Notes |
|----------|--------------|-------|
| Static config | Addresses listed in config files | Simple; fails when instances change |
| DNS-based | Name resolves to one or many addresses | Universal; limited by caching and TTLs |
| Registry-based | Instances register; callers query a registry | Richer metadata and health data |
| Platform-provided | Orchestrator maintains stable service names | Common in container platforms |

- **Client-side discovery:** the caller queries the registry and picks an
  instance. Fewer hops, but every client needs the logic.
- **Server-side discovery:** the caller hits a load balancer or router that
  picks the instance. Clients stay simple; the router is a critical component.
- **Health checks:** discovery is only useful if unhealthy instances are removed
  quickly. Stale entries cause failed requests.

## Load Balancing

- **Layer 4 (transport):** routes connections by IP and port. Fast and simple.
- **Layer 7 (application):** routes by path, header or host. Enables canary
  routing, versioned APIs and per-route policies.
- **Common algorithms:** round robin, least connections, weighted, and
  consistent hashing (useful for caches or session affinity).
- **Sticky sessions:** keep a user on one instance. Convenient, but hurts even
  distribution and complicates scale-in; prefer stateless services.
- **Health-aware balancing:** stop sending traffic to instances that fail
  checks, and ramp new instances up gradually.

## Service Mesh

A service mesh moves network concerns out of application code into
infrastructure, usually via sidecar proxies (or a node-level proxy) controlled
by a central control plane.

- **Data plane:** the proxies that carry traffic between services.
- **Control plane:** distributes configuration, policy and certificates.
- **Typical capabilities:**
  - Mutual TLS between services, with automatic certificate rotation.
  - Retries, timeouts and circuit breaking applied consistently.
  - Traffic shifting for canary and blue/green releases.
  - Uniform metrics, logs and traces for service-to-service calls.
  - Service-level authorization policies.

### Mesh vs Library vs Gateway

| Option | Strength | Weakness |
|--------|----------|----------|
| Shared library in each service | No extra hop; simple to start | Per-language effort; upgrades touch every service |
| Service mesh | Language-neutral, consistent policy | Extra latency, resource use and operational complexity |
| API gateway | Single entry point for external traffic | Does not govern internal east-west traffic by itself |

A gateway and a mesh are complementary: the gateway handles north-south
(external) traffic; the mesh handles east-west (internal) traffic.

## Architectural Considerations

- **Do you need a mesh?** With a handful of services, a platform's built-in
  discovery and load balancing is often enough. A mesh pays off as service
  count, security requirements and polyglot stacks grow.
- **Timeouts and retries:** set them deliberately. Retries at several layers
  (client, mesh, gateway) multiply load during an incident.
- **Failure of the control plane:** understand whether the data plane keeps
  working with its last known configuration.
- **Security:** discovery data and mesh policy are high-value targets; protect
  who can register services or change routing.
- **Observability:** the mesh helps, but traces still need context propagated
  by the application.
- **Ownership:** someone must operate, upgrade and troubleshoot the mesh.

## Common Pitfalls

- Relying on DNS caching and being surprised by slow failover.
- Stacking retries across layers and causing retry storms.
- Adopting a mesh to solve a problem that a library or platform feature
  already handles.
- Treating sticky sessions as a substitute for externalised state.
- Registering instances before they are actually ready to serve traffic.

## Quick Review Questions

1. What is the difference between client-side and server-side discovery?
2. When would you choose Layer 7 over Layer 4 load balancing?
3. What do the data plane and control plane of a service mesh each do?
4. How do an API gateway and a service mesh complement each other?
5. Why can retries configured at several layers make an outage worse?
