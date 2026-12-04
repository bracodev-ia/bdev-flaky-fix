---
name: bdev-flaky-fix
description: Fixes non-deterministic tests caused by shared state, clock drift, or async race conditions. Use when tests pass locally but fail intermittently in CI pipelines.
metadata:
  version: "0.0.4"
  categories: [testing, debugging]
  risk: safe
---

# Flaky Fix

Diagnose intermittent test failures and eliminate sources of non-determinism.

## Workflow

1. **Analyze**: Inspect the failing test file, setup/teardown hooks, and global state dependencies.
2. **Detect**: Identify clock reliance, random seeds, unawaited async, and shared mutable state.
3. **Fix**: Apply deterministic substitutions (frozen clocks, deterministic fixtures, explicit awaits).
4. **Verify**: Run test suite in randomized order, minimum 3 iterations to confirm stability.

## When to Trigger

- Test passes locally but fails intermittently in CI pipelines.
- User reports flaky tests, race conditions, or timing-dependent failures.

## Edge Cases

- **Nested loops**: Handle tests with multiple iteration levels causing cascade failures.
- **External APIs**: Detect mocked vs unmocked HTTP calls in tests.
- **Database state**: Identify tests needing database transaction rollback.
- **Parallel execution**: Warn about tests unsafe for parallel CI runners.
- **Timeout issues**: Detect tests with insufficient timeout for slow environments.

## Guardrails

- **Out of Scope**: Does not modify production code, only test files.
- **No Deletion**: Never delete tests; only fix their non-determinism.
- **Safe Defaults**: Always backup or document original test state before changes.
- **CI Only**: Do not run fixes in production environments.
- **Read-only analysis**: Before applying fixes, show what will change.

## Verification

- Run test suite in random order (e.g., `--randomize` flag in Vitest/Jest)
- Execute tests at least 3 times to confirm stability
- Verify no regressions in passing tests
- Log each detected issue with file path and line number

## Output

```json
{
  "file": "tests/user.test.ts",
  "issues": [
    {
      "type": "clock-dependency",
      "line": 15,
      "description": "Uses Date.now() in test assertion"
    }
  ],
  "fixes": [
    {
      "type": "frozen-clock",
      "description": "Replace Date.now() with Sinon's fake timers"
    }
  ],
  "verified": true,
  "iterations": 3
}
```