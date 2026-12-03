---
name: bdev-flaky-fix
description: Diagnose non-deterministic tests caused by shared state, clock drift, or async race conditions.
version: "0.0.1"
trigger: bdev:flaky-tests
---

# Flaky Fix

Diagnose intermittent test failures and eliminate sources of non-determinism.

## Workflow

1. Inspect the failing test file and setup/teardown hooks for shared global state or unreset databases.
2. Check for reliance on real system clocks, random seeds, or unawaited async operations.
3. Replace nondeterministic dependencies with frozen clocks, deterministic fixtures, and explicit awaits.
4. Verify test isolation by running the test suite in randomized order.

## When to Trigger

- Test passes locally but fails intermittently in CI pipelines.
- User reports flaky tests, race conditions, or timing-dependent failures.
- Trigger: `bdev:flaky-tests`

## Output

Provide a summary of detected issues and applied fixes, with verification that tests now pass consistently.