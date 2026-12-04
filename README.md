![splash](splash.webp)

<p align="center">

🌐 **English** | [Español](README.es.md)

![Version](https://img.shields.io/badge/Version-0.0.4-informational)
![Skills](https://img.shields.io/badge/OpenCode-Skills-blue)

</p>

Diagnose intermittent test failures and eliminate sources of non-determinism in your test suite.

## Features

- Detects shared state, clock sensitivity, async race conditions, and random seeds.
- Replaces unstable fixtures with deterministic substitutions.
- Handles edge cases: nested loops, external APIs, database state, parallel execution.
- Includes 5 evaluation scenarios for comprehensive testing.
- Provides structured output with file paths and line numbers.

## Repository Structure

- `SKILL.md`: Core skill instructions.
- `evals/evals.json`: 5 evaluation benchmarks.
- `README.md`: English documentation.
- `README.es.md`: Bilingual documentation.
- `CONTRIBUTING.md`: Contribution guidelines.
- `LICENSE`: MIT License.

## Installation

```bash
mkdir -p .opencode/skills/bdev-flaky-fix
cp SKILL.md .opencode/skills/bdev-flaky-fix/SKILL.md
```

## Usage

Trigger when a test passes locally but fails intermittently in CI pipelines.

## Evaluation

Run eval scenarios to verify skill behavior:

```bash
# Verify each scenario in evals/evals.json passes
```

## Guardrails & Verification

- **Out of Scope**: Does not modify production code, only test files.
- **No Deletion**: Never delete tests; only fix their non-determinism.
- **Safe Defaults**: Always backup or document original test state before changes.
- **Verification**: Run test suite in random order, execute 3+ times to confirm stability.

## Edge Cases

- Nested loops causing cascade failures
- External APIs (mocked vs unmocked)
- Database transaction rollback
- Parallel execution safety
- Timeout issues in slow environments

## License

MIT License