# Idempotency, Retries and Timeouts

Exam-prep notes on making calls between components safe to repeat.

## Why It Matters

Networks drop packets, services restart, and responses get lost. A caller that
times out cannot know whether the work happened. The only safe options are to
give up or to try again, and retrying is only safe if repeating the request
does no extra harm.

- **Failure is ambiguous:** a timeout means "no answer", not "did not run".
- **Retries are needed:** transient faults are common in distributed systems.
- **Retries are dangerous:** without care they duplicate work or overload a
  struggling dependency.

## Delivery Guarantees

| Guarantee | Meaning | Typical cost |
|-----------|---------|--------------|
| At-most-once | Send once, never retry; messages may be lost | Lost work |
| At-least-once | Retry until acknowledged; duplicates possible | Needs idempotent handling |
| Exactly-once (effect) | Duplicates delivered but applied once | Dedup state and design effort |

True exactly-once delivery over an unreliable network is generally not
achievable. In practice it is *at-least-once delivery plus idempotent
processing*.

## Idempotency

An operation is idempotent if performing it many times has the same effect as
performing it once.

- **Naturally idempotent:** "set status to shipped", `PUT` of a full resource,
  `DELETE` of a given id.
- **Not idempotent:** "add 10 to balance", "append item", "send email",
  `POST` that creates a new record each time.
- **Safe vs idempotent:** safe methods (`GET`) do not change state;
  idempotent methods may change state but converge on the same result.

## Making Operations Idempotent

- **Idempotency key:** the client sends a unique key per logical request; the
  server stores the key with the result and returns the stored result on a
  repeat.
- **Deduplication table:** record processed message ids and skip repeats.
  Keep ids long enough to cover the maximum retry window.
- **Conditional writes:** use version numbers or compare-and-set so a repeat
  fails harmlessly.
- **Natural keys and upserts:** write "set to X" rather than "increment".
- **Atomic record-and-apply:** store the key and the effect in one
  transaction, otherwise a crash in between breaks the guarantee.

## Retry Design

- **Retry only transient errors:** timeouts, connection resets, `503`. Do not
  retry validation errors (`400`) or authorization failures.
- **Exponential backoff:** wait longer after each failure.
- **Jitter:** add randomness so many clients do not retry in lockstep.
- **Retry budget:** cap attempts and total time, or limit retries to a
  fraction of traffic.
- **Retry at one layer:** retries at every layer multiply. Three layers with
  three attempts each can mean nine calls for one user request.
- **Respect signals:** honour `Retry-After` and circuit breaker state.

## Timeouts

- **Always set one:** a missing timeout lets slow calls hold threads and
  connections until the caller fails too.
- **Per-call and overall:** set a timeout for each attempt and a deadline for
  the whole operation.
- **Propagate deadlines:** pass the remaining time downstream so work for an
  already-abandoned request can stop.
- **Size from observed latency:** base them on measured latency of the
  dependency, not guesses.
- **Timeouts need idempotency:** the timed-out call may still complete.

## Related Patterns

- **Circuit breaker:** stop calling a failing dependency for a while.
- **Outbox pattern:** write the event and the state change in one transaction,
  then publish reliably; consumers must still tolerate duplicates.
- **Dead-letter queue:** park messages that keep failing for inspection.
- **Saga compensation:** undo steps must also be idempotent.

## Common Pitfalls

- Retrying a non-idempotent payment or order call without a key.
- Retrying inside a retrying caller, creating a retry storm.
- Idempotency keys that expire before the client stops retrying.
- Treating a timeout as a definite failure and showing the user "failed".
- Checking for a duplicate and then applying the effect in separate,
  non-atomic steps.

## Architect's Checklist

1. Which operations can be retried, and which are idempotent?
2. Where is the idempotency key generated and how long is it stored?
3. Which single layer owns retries?
4. Are backoff, jitter and a retry cap configured?
5. Does every remote call have a timeout and a deadline?
6. What happens to messages that fail repeatedly?

## Quick Review Questions

1. Why is a timeout an ambiguous result?
2. How does at-least-once delivery relate to idempotent processing?
3. Give one idempotent and one non-idempotent operation.
4. Why add jitter to exponential backoff?
5. Why should retries usually live at only one layer?
