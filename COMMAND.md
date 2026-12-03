---
name: bdev-flaky-fix
description: Diagnose non-deterministic tests caused by shared state, clock drift, or async race conditions.
version: "0.0.2"
trigger: bdev:flaky-tests
---

# Flaky Test Quarantine

Analyze intermittent test failures and eliminate sources of non-determinism.

## Usage

```bash
$bdev:flaky-tests [--path=<test-directory>] [--fix]
```

## Arguments

- `--path` — Directory containing tests to analyze (default: `./tests`)
- `--fix` — Auto-apply fixes (freeze clocks, replace randoms)

## Execution

1. Inspect the failing test file and setup/teardown hooks for shared global state or unreset databases.
2. Check for reliance on real system clocks, random seeds, or unawaited async operations.
3. Replace nondeterministic dependencies with frozen clocks, deterministic fixtures, and explicit awaits.
4. Verify test isolation by running the test suite in randomized order.