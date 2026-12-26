---
name: paniolo-rust-test
description: |
  Write, edit, run, and review Rust unit tests, integration tests, and doctests. Use for regression coverage, choosing a test boundary, or improving Rust test assertions and fixtures. Do NOT use for benchmarking, debugging build failures, or changing test-runner configuration.
license: MIT
metadata:
  version: 0.1.0
tags:
- rust
- testing
tools:
- file-read
- file-edit
- terminal
user-invocable: true
references:
- references/high-value-tests.md
- references/rust-test-aaa-pattern.md
---

# paniolo-rust-test — Rust test authoring

**Requires:** file-read, file-edit when authoring, terminal (the repository's test runner).

## Execution workflow

1. Read the changed behavior, the nearest tests, and the project's Cargo or Nextest commands. Check relevant features and targets before picking a test location.
2. Apply [Writing High-Value Tests](references/high-value-tests.md) before editing. Name the contract, the plausible defect, and the observation that would expose it. Skip the test if the defect would be harmless, the compiler already rules it out, or an existing test catches it at an adequate boundary.
3. Pick the cheapest test that can observe the failure. Use a colocated `#[cfg(test)]` module for a local decision or invariant. Use an existing `tests/` target when the public API, binary, persistence, or a real dependency boundary is what can break. Use a doctest for an executable public usage example. [Rust test organization](https://doc.rust-lang.org/book/ch11-03-test-organization.html)
4. Name the behavior and separate setup, the action, and its observation. Use the [Rust Arrange–Act–Assert pattern](references/rust-test-aaa-pattern.md). Choose expected values independently of the code under test. Match a typed error or relevant fields when they are part of the contract. Check diagnostic text when callers actually consume it.
5. For a regression, run the test against the broken behavior when practical. Confirm it reaches the intended assertion and fails for the defect. Run it again after the fix, then run the affected package or repository gate with the relevant feature set.

## Common choices

| Contract | Useful observation |
| --- | --- |
| A parser enforces a length limit. | The last allowed input parses and the first oversized input returns the documented error. |
| Older data still loads. | A minimal legacy fixture yields an independently specified value through the real decoder. |
| An async write can fail without changing state. | The write returns the expected error and a subsequent read observes the original value. |
| A CLI failure is usable in scripts. | The real command emits the specified exit status and any output the caller relies on. |

Keep fixtures local and deterministic. Prefer the project's existing temp-directory, clock, and test-double helpers. Give parallel tests their own files and ports. Synchronize async work with a signal or a controlled clock when available.

## Validation

Use the repo's runner and preserve its feature flags. These Cargo examples assume a standard test harness. `command_contract` is the name of an existing integration target in the example. [Cargo test command](https://doc.rust-lang.org/cargo/commands/cargo-test.html)

```bash
cargo test -p example-crate --lib rejects_oversized_input
cargo test -p example-crate --test command_contract rejects_invalid_input
cargo test -p example-crate --doc
```

Confirm the filtered run actually selected the intended test. If Nextest is unavailable, use the equivalent Cargo test when the repo supports it and report any runner-specific checks you could not run. If a failure comes from setup, repair the fixture or report the dependency needed to run it. Report the contract covered, the checks run and their results, and any validation still missing. When a proposed case adds no protection, state which guarantee or existing test covers it.

## Do not

- Do not write runtime assertions that simply restate a type, an enum discriminant chosen by the test, or a stub's configured return.
- Do not add an integration target solely to mirror a source module. Extend the nearest existing suite when it exercises the right boundary.
- Do not hide a flaky assertion with sleeps, blanket serialization, retries, or weakened expectations. Isolate the resource or make completion observable.

## References

- [Writing High-Value Tests](references/high-value-tests.md) covers whether a proposed case earns its runtime cost.
- [Rust Arrange–Act–Assert](references/rust-test-aaa-pattern.md) covers test structure and setup.

---

*This skill is brought to you by [Paniolo.ai](https://paniolo.ai).*
