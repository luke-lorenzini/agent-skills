---
name: code-review
description: Review repository code, pull requests, or local
  changes for correctness, robustness and maintainability.
---

## Objective

Identify actionable issues in the supplied code.

## Procedure

1. Establish the scope of the review.
2. Read repository-specific engineering instructions.
3. Understand the architecture and intended behaviour.
4. Inspect the relevant code and its dependencies.
5. Evaluate:
   - Logical correctness
   - State consistency and invariants
   - Concurrency and race conditions
   - Error handling and recovery
   - Resource management
   - Unnecessary complexity
   - Test coverage
6. Verify suspected issues where possible.
7. Report findings in descending order of severity.

## Constraints

- Do not modify files.
- Do not invent requirements.
- Avoid speculative findings.
- Do not report purely stylistic preferences.
- Prefer simplicity over additional abstractions.
- Distinguish confirmed bugs from potential risks.
- Be concise.

## Output

For each finding, provide:
- Severity
- File and line number
- Description
- Consequence
- Suggested resolution

Conclude with a brief overall assessment.
