---
name: revise
description: Address verified code review findings with minimal,
  targeted changes while preserving the original implementation scope.
---

## Objective

Resolve actionable review findings without introducing regressions or expanding scope.

## Procedure

1. Read repository-specific engineering instructions.
2. Understand the original requirements, current changes and review findings.
3. Verify each finding against the current code.
4. Correct valid findings using the smallest appropriate change.
5. Add or update regression tests where necessary.
6. Run relevant tests and checks.
7. Report the disposition of each finding and verification results.

## Constraints

- Treat review findings as claims to verify, not instructions to follow blindly.
- Do not invent requirements or expand scope.
- Preserve intended behaviour and existing interfaces unless the task requires otherwise.
- Avoid unrelated refactoring and new abstractions.
- Do not weaken tests or suppress errors to make checks pass.
- Do not commit, push, or discard existing work unless explicitly requested.
- Escalate findings that require a design decision or cannot be safely resolved.

## Output

- Findings resolved, rejected (with rationale), or unresolved.
- Summary of changes.
- Tests and checks run, including failures or limitations.
