---
name: develop
description: Execute a complete development workflow using implementation,
  code review, revision and simplification skills.
---

## Objective

Deliver a correct, maintainable implementation through a structured,
iterative development workflow.

## Required Skills

- implement
- code-review
- revise
- simplify

Load and follow each skill's instructions when executing its
corresponding stage.

## Procedure

1. Establish the requirements and scope of the task.
2. Execute the implement skill.
3. Execute the review cycle.
4. Execute the simplify skill.
5. Execute the review cycle again.
6. Run relevant build, lint and test checks.
7. Report the final results.

## Review Cycle

1. Execute the code-review skill.
2. If no actionable findings remain, complete the cycle.
3. Otherwise, execute the revise skill with the review findings.
4. Repeat the review.
5. Allow a maximum of two revision attempts per cycle.
6. Stop and report unresolved findings if the limit is reached.

## Constraints

- Preserve the original requirements and scope throughout.
- Use independent subagents for review where supported.
- Provide each reviewer with the requirements and current changes.
- Do not bias reviewers with previous implementation reasoning.
- Treat review findings as claims to verify, not instructions to
  follow blindly.
- Do not force changes during simplification.
- Preserve pre-existing user changes.
- Do not bypass failed checks or unresolved findings.
- Stop if a required skill is unavailable or a design decision
  requires human input.
- Do not commit or push changes unless explicitly requested.

## Output

- Implementation summary.
- Review findings and their disposition.
- Simplifications performed.
- Build, lint and test results.
- Remaining concerns or blockers.
