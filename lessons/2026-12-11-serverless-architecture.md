# Serverless Architecture

Study lesson on serverless architecture: when it fits, where it hurts, and how
to reason about the trade-offs. About a 10-minute read.

## What is Serverless?

Serverless means you run code or consume managed services without provisioning
or patching servers. The platform handles scaling, availability and capacity.

- **Functions as a Service (FaaS):** short-lived functions triggered by events.
- **Backend as a Service (BaaS):** managed databases, auth, queues, storage.
- **Pay per use:** billing follows requests, duration or consumed capacity,
  not idle machines.
- **Scale to zero:** no traffic, (almost) no cost and no running instances.

"Serverless" does not mean there are no servers; it means you do not manage them.

## Typical Building Blocks

| Block | Role |
|-------|------|
| API gateway | Entry point: routing, auth, throttling |
| Function | Stateless compute that handles one event |
| Queue / topic | Buffers and decouples producers from consumers |
| Managed datastore | Durable state, since functions hold none |
| Object storage | Files, events on upload, static hosting |
| Workflow / orchestrator | Coordinates multi-step processes |

## Core Design Principles

- **Stateless functions:** keep state in external stores, never in memory
  between invocations.
- **Event-driven:** functions react to HTTP calls, messages, schedules or
  storage events.
- **Small, single-purpose units:** easier to scale, deploy and secure.
- **Idempotent handlers:** most triggers deliver at least once, so duplicates
  must be safe (see the idempotency lesson).
- **Async by default for long work:** put a queue between caller and worker.
- **Managed services over custom code:** prefer the platform feature when it
  meets the need.

## Strengths

- Little operations burden for servers and capacity.
- Elastic scaling for spiky or unpredictable load.
- Cost aligned with usage, which suits low or bursty traffic.
- Fast to prototype and ship small services.
- Fine-grained permissions: each function gets its own role.

## Limitations and Trade-offs

- **Cold starts:** the first invocation after idle can add latency.
- **Execution limits:** time, memory and payload caps restrict long or heavy jobs.
- **Vendor coupling:** triggers, IAM and event formats are often
  platform-specific.
- **Harder local testing and debugging:** many behaviours only exist in the cloud.
- **Distributed complexity:** many small pieces means more tracing, versioning
  and failure paths.
- **Cost at steady high load:** constant heavy traffic can be cheaper on
  always-on compute. Model it; do not assume.
- **Downstream limits:** unbounded function scaling can overwhelm a database
  or third-party API. Use concurrency limits, queues and rate limiting.

## Serverless vs Containers vs VMs

| Aspect | Serverless | Containers | VMs |
|--------|-----------|------------|-----|
| Ops responsibility | Lowest | Medium | Highest |
| Scaling | Automatic, per event | Orchestrator-managed | Manual or autoscaled |
| Idle cost | Near zero | Pay for running nodes | Pay for running VMs |
| Runtime control | Limited | High | Full |
| Long-running work | Poor fit | Good | Good |

## When to Choose Serverless

Good fit:

- Event processing, webhooks, scheduled jobs, glue between services.
- Spiky or unpredictable traffic, or low-volume APIs.
- Teams that want minimal infrastructure work.

Poor fit:

- Long-running or very latency-sensitive workloads that cannot tolerate cold starts.
- Steady, high-throughput services where reserved capacity is cheaper.
- Workloads needing specialised hardware, custom runtimes or persistent connections.
- Strict portability requirements.

## Architectural Considerations

- **Security:** least-privilege role per function; validate all event input;
  keep secrets in a secrets manager, not environment files in the repo.
- **Observability:** structured logs, correlation IDs and distributed tracing
  across functions and queues.
- **Resilience:** retries with backoff, dead-letter queues for failed events,
  timeouts shorter than the platform limit.
- **Deployment:** infrastructure as code, versioned releases, gradual rollout.
- **Cost governance:** set budgets and alerts; watch invocation counts and duration.
- **Mitigating cold starts:** smaller packages, lighter runtimes, or
  pre-provisioned capacity where the platform offers it.

## Example: Image Upload Pipeline

1. A user uploads an image to object storage.
2. The storage event puts a message on a queue.
3. A function consumes the message, creates thumbnails and writes them back.
4. Failures retry, then land in a dead-letter queue for review.
5. Metadata is stored in a managed database.

Each step scales independently, the queue absorbs bursts, and idempotent
processing makes retries safe.

## Quick Review Questions

1. Why must serverless functions be stateless, and where does state go?
2. What is a cold start, and how can you reduce its impact?
3. Why can scale-out of functions harm a downstream database, and what helps?
4. Name two workloads that suit serverless and two that do not.
5. Why should function handlers be idempotent?
6. How would you decide between serverless and containers for a steady,
   high-traffic API?
