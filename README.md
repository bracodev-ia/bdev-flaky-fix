![splash](splash.webp)

<p align="center">

🌐 **English** | [Español](README.es.md)

![Version](https://img.shields.io/badge/Version-0.0.3-informational)
![Skills](https://img.shields.io/badge/OpenCode-Skills-blue)

</p>

Diagnose intermittent test failures and eliminate sources of non-determinism in your test suite.

## Features

- Identifies shared state, clock sensitivity, and async race conditions.
- Replaces unstable fixtures with deterministic setups.
- Evaluates test stability with benchmark scenarios.
- Includes guardrails for safe test modifications.
- Helps stabilize CI/CD test pipelines.

## Repository Structure

- `SKILL.md`: Core skill instructions.
- `evals/evals.json`: Evaluation benchmarks.
- `README.md`: English documentation.
- `README.es.md`: Bilingual documentation.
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

## License

MIT License