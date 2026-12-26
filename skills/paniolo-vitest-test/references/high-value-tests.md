---
source-slug: high-value-tests
source-hash: 8ec6f6ec1cbc110973f6186f9100a1b028e94704fc02ac19521f93d8fc1b3b5d
bundled: 2026-12-26
title: Writing High-Value Tests
type: concept
tags:
- authoring
- testing
- vitest
- playwright
updated: 2026-12-26
---

# Writing High-Value Tests

Write a test when it can catch a credible defect that matters to a user or to a system contract. Start with the failure the test should catch, then choose the fastest test that can observe it.

## Before adding a test

1. **Name the contract.** State the result, state transition, side effect, or boundary the caller relies on. Describe it in language that would still make sense after a refactor.
2. **Name a plausible defect.** Identify a concrete mistake that would violate the contract, such as an off-by-one limit, swapped fields, or missing permission check. If the test would pass with that defect, strengthen the assertion or skip the case.
3. **Find existing coverage.** Look for a test that already rejects the same wrong behavior. Add a case to the closest existing suite when it protects a distinct failure.
4. **Choose the cheapest effective boundary.** Use a unit test for a calculation or decision, an integration test for a real dependency contract, and a browser test when the browser or end-to-end wiring can cause the failure.

## Make assertions independent

Derive the expected result from the requirement, a known regression, or a fixture with independently known outcomes. Assert an observable effect of the code under test. For a regression fix, run the test against the broken behavior when practical and confirm the assertion fails for the intended reason.

| Low-value pattern | Better evidence |
| --- | --- |
| Set a local value and assert it equals the same value. | Assert the result of application behavior driven by that input. |
| Compute the expected value with the helper being tested. | Use an independently known result or an invariant that the helper could violate. |
| Set a mock to return a value and assert its return value. | Assert how the application reacts to the mock's success, failure, or payload. |
| Check the language's own guarantees, a mechanical re-export, or a type-only module at runtime. | Use the compiler for type contracts. Verify loading only when loading is a real deployment or integration contract. |
| Re-run the same behavior through a second test with an equivalent fixture. | Keep the case with the clearest failure. Add cases for inputs that can fail in meaningfully different ways. |

A short implementation can still need a test. A public default that changes behavior, a mapping that can swap sensible values, and a narrow regression can all justify small tests. A large test can still be low value if it performs expensive setup and then checks only that a stub answered.

## Keep feedback fast

- Reuse a test file or fixture where it preserves isolation and avoids repeated setup. Keep each case focused enough to diagnose its own failure.
- Use representative inputs that exercise distinct boundaries. A table with dozens of equivalent inputs rarely adds protection.
- Keep a smoke test when it checks a critical load, deployment, or wiring contract with a credible failure. Name that contract explicitly.
- When pruning, preserve regression cases and confirm what the remaining tests detect. Use findings to start review and compare the normal test command before and after removal under comparable worker and cache settings. Removing an entire redundant file can avoid import and setup cost as well as test execution.

---

*This skill is brought to you by [Paniolo.ai](https://paniolo.ai).*
