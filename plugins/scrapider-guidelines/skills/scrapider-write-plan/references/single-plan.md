# Single Plan

Use the headings that help present the work. Give each step a stable ID such as `T01`, with its
inputs, file actions and completion criteria together.

```markdown
---
mode: single
---

# <Change name>

## Outcome and scope

<Requested behavior, constraints and boundaries. Link the required outcomes, including relevant
failure and preservation cases, to their steps and acceptance criteria.>

## Target behavior and contracts

<Current -> target behavior, component responsibilities and the paths that informed key decisions.
For interfaces shared by steps, link the authoritative definition or give the exact signature
or payload shape here. Include relevant data ownership, transformations and outcomes.>

<If a decision is still needed, give the proposal, its effects and the steps that depend on it.>

## Preservation baseline

<For replacement/migration: source or test anchor, reusable inputs/configuration, expected results
and comparison check. Label observed results, existing assertions and source-derived expectations.>

## Steps

### T01 <Result or contribution>

- **Consumes** <Link required inputs to their sources. For an interface supplied by another
  step, name the producer and link the agreed signature or data shape. Put read-only references here.>
- **Files** <For each file this step creates, modifies or deletes, give the action, exact
  path and affected symbols. Include the callers this step updates.>
- **Implement** <Ordered changes and wiring using the linked contracts.>
- **Produces** <What this step provides and which steps use it. Link the agreed interface when shared.>
- **Verify** <Give the local check and expected observation. For behavior observable only
  after integration, identify this step's contribution and link the combined check.>

## Acceptance

<Use representative scenarios as the acceptance checks. Link local checks already defined
in a step. Keep each combined scenario here once.>

- **C01 — <outcome>** <Link the affected steps and contract. Give the starting state, input,
  actual entry point, decisive operation and observable result. For a changed rule, show
  an input that produces a different result under the old rule. For a rejection, name the
  guard and the effects it prevents.>
- **Prerequisites** <Any permission or environment required for this check, and any consumer
  that must be ready before the new behavior can be enabled.>
- **Review** <Link REVIEW.md when applicable.>
```
