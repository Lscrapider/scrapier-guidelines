# Review Assignments

Prepare `REVIEW.md` beside the plan. Include both roles for a modular plan. For a single plan,
keep only the roles required by the request, project rules or
[standards review criteria](../../scrapider-guidelines/references/shared/standards-review.md#applicability--primary-agent).
A standards trigger alone calls for the standards reviewer. End-to-end verification belongs
in the plan even when no functional reviewer is assigned.

Write the shared scope and each role's questions for direct dispatch. See
[plan execution](../../scrapider-execute-plan/SKILL.md).

```markdown
# <Change name> review

## Shared scope

<Describe the requested outcome and the affected modules and interfaces. Link the authoritative
requirements, contracts and acceptance criteria that the reviewers need.>

## Functional review

**Role** `scrapider-code-reviewer`

<Which end-to-end behavior must work, which existing behavior must be preserved, and where an
integration failure would be visible. Include relevant failure or migration cases. Link the
plan's inputs and expected results for those checks.>

## Standards review

**Role** `scrapider-standards-reviewer`

<Link the applicable project instructions and identify the boundaries or engineering rules
relevant to this change.>
```
