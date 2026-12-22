# Sustainable Architecture

Study lesson on designing systems that use fewer resources and less energy
for the same business outcome. About a 10-minute read.

## Core Idea

- **Sustainable architecture:** treating resource and energy efficiency as a
  design concern, alongside cost, performance and security.
- **Overlap with other goals:** using less compute, storage and network
  usually lowers cost too, but the two are not identical.
- **Shared responsibility:** a cloud provider runs the facilities; the
  architect decides how much the workload consumes.

## Main Levers

| Lever | Idea | Example |
|-------|------|---------|
| Right-sizing | Match capacity to real demand | Shrink over-provisioned instances |
| Elasticity | Scale down when idle, not just up | Autoscaling, scale-to-zero |
| Utilisation | Keep fewer machines busier | Bin-packing containers, consolidating idle VMs |
| Efficient code | Less work per request | Better algorithms, caching, fewer chatty calls |
| Data lifecycle | Do not keep or move data needlessly | Retention rules, tiered storage, compression |
| Placement | Choose where and when work runs | Regions with cleaner energy, deferring batch jobs |

## Design Patterns

- **Serverless and managed services:** shared platforms often achieve higher
  utilisation than workloads run on dedicated, mostly idle servers.
- **Asynchronous and deferrable work:** batch jobs that are not urgent can run
  at off-peak times or in lower-carbon periods.
- **Caching and CDNs:** serve repeated requests without redoing the work or
  crossing long distances.
- **Efficient data formats:** compact formats and compression reduce storage
  and network use.
- **Delete what is unused:** orphaned volumes, old snapshots, idle
  environments and unused logs.

## Measuring

- You cannot improve what you do not measure; start with proxies you control.
- Useful proxies: CPU and memory utilisation, storage volume, data transfer,
  instance-hours, requests per unit of work.
- Provider carbon-reporting tools may exist; treat their figures as
  estimates and check their methodology and scope.
- Track a ratio (resource use per transaction or per user), not only totals,
  so growth does not hide efficiency gains.

## Trade-offs

- **Resilience vs efficiency:** redundancy and spare capacity use more
  resources; keep what the availability target needs, no more.
- **Performance vs efficiency:** headroom for latency spikes costs energy;
  base it on the SLO, not on habit.
- **Region choice vs latency and compliance:** a cleaner region may add
  latency or violate data-residency rules.
- **Effort vs benefit:** optimise the biggest consumers first.
- **Hardware lifecycle:** longer-lived devices and shared infrastructure
  spread out manufacturing impact, which is outside the cloud bill.

## Common Pitfalls

- Treating "move to the cloud" as automatically efficient.
- Over-provisioning "just in case" and never revisiting it.
- Keeping all data forever on the fastest storage tier.
- Optimising a small component while ignoring a large idle estate.
- Making claims about carbon savings without measurement.

## Quick Review

- Sustainability is a quality attribute and involves trade-offs like any other.
- The biggest wins usually come from utilisation, elasticity and removing
  waste.
- Measure per unit of work and revisit sizing regularly.

## Quick Review Questions

1. Why can a ratio metric be more informative than total consumption?
2. Name three levers for reducing a workload's resource use.
3. How can resilience requirements conflict with efficiency?
4. Why might the lowest-carbon region not be the right choice?
5. Why can managed or serverless platforms help utilisation?
