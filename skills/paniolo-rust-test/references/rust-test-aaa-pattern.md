---
source-slug: rust-test-aaa-pattern
source-hash: 93e8a6a364abf5786db104ef890a4393ec2523b46c645e46efa1ab4a1ebf7278
bundled: 2026-12-26
title: Rust Test AAA Pattern
type: concept
tags:
- rust
- testing
- aaa
- conventions
- ranch-hand
updated: 2026-08-21
---

# Rust Test AAA Pattern

Structure every Rust test with three commented phases — **Arrange**, **Act**, **Assert** — the same discipline playwright-aaa-pattern applies to end-to-end specs. It is a testing convention, not a Playwright one, and it belongs in unit and integration tests too.

```rust
#[test]
fn refuses_duplicate_versions() {
    // Arrange
    let dir = tempfile::tempdir().expect("tempdir");
    std::fs::write(dir.path().join("20260821120000_a.sql"), "select 1;").expect("write");
    std::fs::write(dir.path().join("20260821120000_b.sql"), "select 1;").expect("write");

    // Act
    let error = discover(dir.path()).expect_err("duplicate versions are refused");

    // Assert
    assert!(error.to_string().contains("share version"));
}
```

## Why the comments earn their place

The phases are usually obvious in a five-line test, and the markers look like
noise there. They pay off in the tests that are not obvious:

- **They expose a missing Act.** A test whose Act is one line buried among
  eight lines of Arrange is usually testing setup rather than behavior.
- **They expose multiple Acts.** Two Act blocks means two tests wearing one
  name, and a failure that cannot say which behavior broke.
- **They survive editing.** A test grown by three people has its setup and its
  assertions interleaved unless something holds them apart.

## Rules

1. **One Act per test.** If a second action is needed to reach the state under
   test, it is Arrange.
2. **No assertions in Arrange.** A failing precondition should read as a setup
   error, not a test failure — use `expect` with a message naming the setup
   step, as the example does.
3. **Name the test after the behavior, not the function.**
   `refuses_duplicate_versions`, not `test_discover`. The name and the Assert
   should agree.
4. **Keep Arrange honest.** Prefer real values over mocks where the real thing
   is cheap; a `tempfile::tempdir` beats a filesystem trait nobody else needs.
5. **Async tests take the same shape.** `#[tokio::test]` changes the harness,
   not the structure.

## Where the phases blur

Some tests genuinely have no Arrange — a pure function over a literal:

```rust
#[test]
fn rejects_a_short_version() {
    // Act
    let error = parse_name("2026_create_accounts.sql").expect_err("rejected");

    // Assert
    assert!(error.to_string().contains("14-digit"));
}
```

Omit the phase that does not exist rather than writing `// Arrange` above
nothing. The markers are there to show structure, and an empty one shows none.

## Adoption

New and edited tests follow this. Converting the existing suite wholesale is
not worth a mechanical pass — the value is in tests a reader has to think
about, and a bulk rewrite of hundreds of two-line assertions would produce a
large diff with no reader served. Convert a test when you are already changing
it.

Nothing enforces this today. A scan rule could check that a `#[test]` body
containing more than a few statements carries the markers, and that would be
the place to make it deterministic rather than a review habit.

---

*This skill is brought to you by [Paniolo.ai](https://paniolo.ai).*
