# Multi-Region and Global Architecture

Study lesson on running a system in more than one geographic region, and on
the trade-offs this brings. About a 10-minute read.

## Core Idea

- **Region:** a geographic area with independent infrastructure, usually
  made up of several availability zones (AZs).
- **Multi-region:** the workload runs, or can run, in two or more regions.
- Multi-region is a powerful tool but adds cost and complexity. Use it when
  a requirement justifies it, not by default.

## Why Architects Care

- **Availability:** survive the loss of an entire region.
- **Latency:** serve users from a location close to them.
- **Data residency:** some laws or contracts require data to stay in a
  given country or area.
- **Disaster recovery:** meet strict recovery time and recovery point
  targets (RTO/RPO).
- Multi-AZ inside one region often meets availability needs at much lower
  cost. Check this first.

## Common Deployment Models

| Model | Description | Trade-off |
|-------|-------------|-----------|
| Single region, multi-AZ | One region, spread across zones | Simple; a region-wide failure is an outage |
| Backup and restore | Data copied to another region; rebuild on demand | Cheapest; slowest recovery |
| Pilot light | Data replicated; minimal core services kept ready | Moderate cost; scale-up needed on failover |
| Warm standby | Scaled-down full copy running in a second region | Faster failover; higher cost |
| Active-passive | Full secondary idle until failover | Simple reasoning; paying for idle capacity |
| Active-active | All regions serve live traffic | Best latency and availability; hardest data problems |

## Routing Traffic

- **DNS-based routing:** latency, geolocation or weighted records. Simple,
  but caches and TTLs delay failover.
- **Anycast / global load balancer:** one address, traffic enters at the
  nearest point of presence.
- **CDN and edge:** serve static and cacheable content close to users.
- **Health checks:** failover is only as good as the check that triggers it.
- Decide whether failover is **automatic** or a **human decision**. Automatic
  failover can cause flapping or split-brain if checks are wrong.

## The Hard Part: Data

- Replication across regions has real network latency, bounded by the
  distance involved.
- **Synchronous replication:** strong consistency, but every write pays the
  cross-region latency and depends on the link being up.
- **Asynchronous replication:** fast writes, but a failover can lose recent
  writes (non-zero RPO) and replicas can serve stale reads.
- **Single-writer (primary region):** simple consistency; remote writes are
  slower and failover needs promotion.
- **Multi-writer:** local writes everywhere, but concurrent updates to the
  same data can conflict.
- Conflict handling options: last-write-wins, application-level merging,
  CRDTs, or partitioning data so each item has one home region.
- **Data partitioning by user or tenant** ("home region") often avoids
  conflicts and helps residency.
- Revisit the consistency trade-offs in the data consistency lesson.

## Design Principles

- **Regional isolation:** keep each region able to run independently;
  avoid hidden cross-region dependencies in the request path.
- **Cells / stamps:** deploy repeatable units that limit blast radius.
- **Control plane vs data plane:** do not rely on a single region's control
  plane to perform the failover itself.
- **Stateless compute:** easy to run anywhere; state is the real problem.
- **Global services:** identity, configuration, secrets and DNS may be
  single points of failure. Identify them explicitly.
- **Infrastructure as code:** regions should be created from the same
  definitions to avoid drift.

## Operations and Cost

- **Test failover regularly.** An untested failover plan is an assumption.
  Game days help (see the chaos engineering lesson).
- **Deployments:** roll out region by region, not everywhere at once.
- **Observability:** compare metrics per region; alert on replication lag.
- **Cost:** duplicated compute, storage, and inter-region data transfer,
  which is often billed separately.
- **Compliance:** confirm where logs, backups and analytics copies end up,
  not only the primary database.

## Common Pitfalls

- Assuming multi-region automatically means higher availability. More
  moving parts can also mean more failure modes.
- Replicating data but not the configuration, secrets or dependencies
  needed to run the application.
- Forgetting capacity: the surviving region must absorb the failed
  region's load.
- Never exercising failover, so the first real attempt happens in a crisis.
- Ignoring third-party dependencies that exist in only one region.

## Quick Review Questions

1. Which requirements justify multi-region rather than multi-AZ?
2. How do pilot light and warm standby differ?
3. What is the trade-off between synchronous and asynchronous
   cross-region replication?
4. Why might active-active be harder than active-passive?
5. How can partitioning data by home region reduce conflicts?
6. Why should failover be tested regularly?
