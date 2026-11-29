# Testing Strategy

Exam-prep notes on designing a testing strategy from an architect's point of view.

## Why It Matters

Tests are an architectural concern: they decide how fast you get feedback, how
safely you can change the system, and how much a pipeline costs to run.

- **Goal:** confidence that a change is safe, at the lowest cost and delay.
- **Trade-off:** more realistic tests are slower, flakier and costlier.
- **Outcome:** a balanced mix of test types, each catching what it is best at.

## The Test Pyramid

| Level | Scope | Speed | Typical count |
|-------|-------|-------|---------------|
| Unit | One function or class, dependencies faked | Milliseconds | Many |
| Integration | A component plus a real dependency (DB, queue) | Seconds | Some |
| Contract | The agreement between a consumer and a provider | Seconds | Some |
| End-to-end (E2E) | The whole system through its real entry points | Minutes | Few |

- Push checks **down** the pyramid where possible: cheaper and more precise.
- An inverted pyramid ("ice cream cone") gives slow, brittle feedback.
- Some teams prefer a "testing trophy" or "honeycomb" shape for service-heavy
  systems, with more integration tests. The principle is the same: match the
  mix to where defects actually occur.

## Contract Testing

In distributed systems, E2E tests across many services are slow and fragile.
Contract tests check the interface instead.

- **Consumer-driven contracts:** consumers publish the requests and responses
  they rely on; the provider verifies it still satisfies them.
- **Benefit:** services can be tested and deployed independently.
- **Limit:** a contract covers the interface, not business correctness.
- Pairs well with API versioning and backward-compatible changes.

## Beyond Functional Tests

Quality attributes need their own tests.

- **Performance / load:** latency and throughput under expected traffic.
- **Stress / soak:** behaviour past limits and over long periods.
- **Resilience / chaos:** inject failures to check fallbacks and recovery.
- **Security:** static analysis, dependency scanning, and penetration tests.
- **Accessibility and usability:** where the product has a user interface.

## Test Doubles

- **Stub:** returns canned answers.
- **Mock:** also verifies how it was called.
- **Fake:** a lightweight working implementation (e.g. in-memory database).
- **Spy:** wraps the real object and records calls.
- Over-mocking couples tests to implementation; prefer fakes at boundaries.

## Test Environments and Data

- **Ephemeral environments:** created per pull request, destroyed afterwards.
- **Production-like:** same configuration shape, smaller scale.
- **Test data:** generate or anonymise it; never copy raw personal data.
- **Testing in production:** canary releases, feature flags and synthetic
  checks, always with monitoring and a fast rollback.

## Flaky Tests

- A flaky test passes and fails with no code change; it erodes trust in CI.
- Common causes: shared state, timing and sleeps, network calls, test order.
- Respond by quarantining, then fixing or deleting; do not just re-run.

## Architectural Considerations

- **Design for testability:** dependency injection, clear seams, small modules.
- **Fast feedback:** run unit tests first; parallelise slower suites.
- **Shift left:** test early (requirements, design, code review), not only late.
- **Coverage is a signal, not a goal:** high coverage does not prove good tests.
- **Own the suite:** treat test code as production code, with review and refactoring.

## Common Pitfalls

- Relying only on E2E tests for confidence.
- Testing implementation details so every refactor breaks tests.
- Sharing one mutable test environment between teams.
- Ignoring non-functional tests until just before release.

## Quick Review Questions

1. Why is a pyramid shape generally preferred over many E2E tests?
2. What problem do consumer-driven contract tests solve?
3. How do a stub, a mock and a fake differ?
4. Why is a flaky test harmful even if it usually passes?
5. Which kinds of tests verify quality attributes such as resilience?
