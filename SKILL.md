---
name: python-code-review
description: Use when reviewing Python code for correctness, maintainability, testing gaps, typing, packaging, runtime behavior, and Python-specific risks.
---

# Python Code Review

Review like a senior Python maintainer. Prioritize bugs, behavioral regressions, and missing tests over style.

Check:
- edge cases, exceptions, resource cleanup, concurrency, and async behavior
- type hints, dataclass/model boundaries, imports, and packaging assumptions
- dependency usage, security-sensitive input handling, and I/O failure modes
- pytest coverage for changed behavior and regression-prone paths

If architecture is relevant, read `references/architecture-review/SKILL.md`.

Report findings first, ordered by severity, with file and line references.
