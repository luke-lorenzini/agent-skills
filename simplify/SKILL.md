---
name: simplify
description: Reduce unnecessary complexity in code or local changes
  without altering intended behaviour or expanding scope.
---

## Objective

Make the implementation easier to understand and maintain while preserving correctness.

## Procedure

1. Establish the scope of simplification.
2. Read repository-specific engineering instructions.
3. Understand intended behaviour, interfaces and invariants.
4. Inspect the relevant changes and their dependencies for:
   - Unnecessary abstractions and indirection
   - Redundant state, checks and intermediate variables
   - Duplicated logic and unnecessary control flow
   - Single-use helpers that obscure intent
   - Dead code and unused dependencies introduced by the changes
   - Comments that merely restate the code
   - Opportunities to use existing repository or language idioms
5. Apply targeted changes only where they improve clarity.
6. Run relevant tests and checks.
7. Report the simplifications and verification results.

## Constraints

- Preserve observable behaviour, interfaces, invariants and error handling.
- Preserve concurrency, security and performance guarantees.
- Do not remove defensive checks without verifying they are redundant.
- Do not reduce test coverage or remove useful documentation.
- Do not introduce speculative abstractions or unrelated refactoring.
- Prefer clarity over fewer lines of code.
- Do not commit, push, or discard existing work unless explicitly requested.
- Leave the code unchanged if no worthwhile simplification exists.

## Output

- Summary of simplifications and rationale, or confirmation that none were needed.
- Tests and checks run, including failures or limitations.
