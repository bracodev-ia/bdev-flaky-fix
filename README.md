# Flaky Fix — bdev-flaky-fix

An AI agent skill that diagnoses intermittent test failures and removes non-deterministic dependencies.

## Features

- Identifies shared state, clock sensitivity, and async race conditions.
- Replaces unstable fixtures with deterministic setups.
- Evaluates test stability with benchmark scenarios.
- Helps stabilize CI/CD test pipelines.

## Repository Structure

- `SKILL.md`: Core skill instructions.
- `evals/evals.json`: Evaluation benchmarks.
- `README.md`: English documentation.
- `README.es.md`: Bilingual documentation.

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

## License

MIT License