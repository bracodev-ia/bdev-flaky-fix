---
name: bdev-flaky-fix
description: Diagnose non-deterministic tests caused by shared state, clock drift, or async race conditions.
version: "0.0.3"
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

## Guardrails

- **Out of Scope**: Does not modify production code, only test files.
- **No Deletion**: Never delete tests; only fix their non-determinism.
- **Safe Defaults**: Always backup or document original test state before changes.
- **CI Only**: Do not run fixes in production environments.

## Verification

- Run test suite in random order (e.g., `--randomize` flag in Vitest/Jest)
- Execute tests at least 3 times to confirm stability
- Verify no regressions in passing tests

## Output

Provide a summary of detected issues and applied fixes, with verification that tests now pass consistently.