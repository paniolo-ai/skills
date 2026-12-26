---
source-slug: high-value-tests
source-hash: d1c713d1c39a448922b0fab6a00599a4910244ff4bb4d619502b634981f1e11c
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

**Skip a proposed test if you cannot name a credible defect it would catch and explain why the defect matters.** Leaving that test out saves every future run from paying for its setup and assertions. Add a test when it protects a meaningful contract, then choose the fastest test that can observe the failure.

## Before adding a test

1. **Name the contract.** State the result, state transition, side effect, or boundary the caller relies on. Describe it in language that would still make sense after a refactor.
2. **Name a plausible defect.** Identify a concrete mistake that would violate the contract, such as an off-by-one limit, swapped fields, or missing permission check. If the test would pass with that defect, strengthen the assertion or skip the case.
3. **Find existing coverage.** Look for a test that already rejects the same wrong behavior. Add a case to the closest existing suite when it protects a distinct failure.
4. **Choose the cheapest effective boundary.** Use a unit test for a calculation or decision, an integration test for a real dependency contract, and a browser test when the browser or end-to-end wiring can cause the failure.

If you can only name a source file, a line you want covered, or a mock you want exercised, stop at the design step. Look for the behavior a caller relies on. If the compiler, an existing test, or the runtime already guarantees it, leave out the new test.

## Identify the failures worth protecting

| Contract | Credible defect | Useful observation |
| --- | --- | --- |
| A retry limit allows the last attempt and refuses the next. | A comparison changes from `<` to `<=`. | The last allowed attempt proceeds and the next one is refused. |
| A non-owner cannot update a record. | The ownership check is omitted or evaluates the wrong actor. | The caller receives the expected denial and the stored record stays the same. |
| A saved form survives a reload. | The UI reports success before the write completes, or a field is dropped from the request. | The saved value can be read again across the real persistence boundary. |
| Older inputs keep working after a format migration. | A normalization or fallback branch is removed. | A minimal real legacy example yields the documented current form. |
| A production default affects a user-facing behavior. | A default is changed or two plausible field values are swapped. | The consuming behavior uses the required value when the caller omits it. |

Use representative cases around the decision that can fail. For a limit, the last allowed value and the first rejected value often give clearer evidence than a table of inputs that all follow the same branch. Add another case when it represents another failure, such as an empty input selecting a fallback.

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

### Check the promise the caller sees

A test of an invoice total can share the same production calculation on both sides of the assertion. It may catch the wrong helper being called, while a mistake inside that shared calculation changes both sides together. Use the stated price contract to fix an independent expected total.

```ts
const invoice = buildInvoice({ subtotalCents: 1_200, shippingCents: 200 });
expect(invoice.totalCents).toBe(1_400);
```

For an async failure, wait for the action under test and check the observable effect. For example, an authorization test can assert both the rejected response and the absence of a write. In a browser test, a success toast can be useful evidence about the notification. A persisted value read after reload is evidence about the save contract.

## Use Paniolo Scan during authoring and review

Run Scan after writing a test to catch recognizable low-value patterns. The tautology rule flags literal assertions that prove themselves.

```bash
paniolo scan --rule boundary.no-tautological-assertion=warn .
```

On Scan versions that include the static JavaScript and TypeScript test-value rule, set `minValue` and scan changed files during authoring. A score strictly below the threshold produces a finding.

```bash
paniolo scan --changed --rule boundary.low-value-test=warn:minValue=0.25 .
```

The initial model gives a fixture-only test body a `0` and a test whose strongest observation is module loading a `0.25`. At the example threshold, the fixture-only test is flagged. Unresolved bodies stay unscored. Use the reason in the finding to decide whether to remove the assertion, strengthen the test, or keep it for a distinct contract.

## What the research changes in practice

- **Trace what reaches the assertion.** TestPilot uses a static backward slice to see whether an assertion depends on the JavaScript package under test. Across its 25 npm packages, the median package had 61.4% of generated tests with at least one assertion meeting that criterion. A production dependency helps screen out self-proofs. An independently chosen expectation still matters because both sides can depend on the same defect. [TestPilot study](https://arxiv.org/html/2302.06527v3#S4.SS3)
- **Check contribution before removing coverage.** In DelTest, removing about one in five passing tests categorized as redundant reduced coverage or the mutation score. A Ranch Hand evaluation also found a smaller suite that caught the same modeled faults while dropping a documented regression case. When two tests look alike, identify the failures each can catch before removing either. [DelTest study](https://hifromajay.github.io/papers/msr25.pdf)
- **Calibrate against real mistakes.** Shin and colleagues compared mutation-based test rankings against 352 real faults. Different approaches performed better for different faults. Use known regressions and representative code changes to calibrate thresholds for your suite. [Mutation-based prioritization study](https://arxiv.org/html/1709.04631v2)

## Keep feedback fast

- Reuse a test file or fixture where it preserves isolation and avoids repeated setup. Keep each case focused enough to diagnose its own failure.
- Use representative inputs that exercise distinct boundaries. A table with dozens of equivalent inputs rarely adds protection.
- Keep a smoke test when it checks a critical load, deployment, or wiring contract with a credible failure. Name that contract explicitly.
- When pruning, preserve regression cases and confirm what the remaining tests detect. Use findings to start review and compare the normal test command before and after removal under comparable worker and cache settings. Removing an entire redundant file can avoid import and setup cost as well as test execution.

Review expensive candidates first. A slow suite with a cheap assertion may spend most of its time loading code, preparing fixtures, or starting a browser. Move a check to a cheaper boundary when that boundary can still expose the same defect. Count time saved on the developer's actual test command, including the effects of parallel workers.

---

*This skill is brought to you by [Paniolo.ai](https://paniolo.ai).*
