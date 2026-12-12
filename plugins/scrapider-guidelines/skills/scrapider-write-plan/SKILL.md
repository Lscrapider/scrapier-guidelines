---
name: scrapider-write-plan
description: Draft or refine a Scrapider PLAN.md for a coding change that needs a durable handoff to implementers. Requires enabled, authorized subagents.
---

# Write a Scrapider Execution Plan

Write `PLAN.md` so the primary agent can dispatch the full scope from it. **Settle interfaces
between assignments before presenting the plan for confirmation.** For a planning-only
request, deliver the draft and leave implementation to the execution phase.

Confirmation freezes the plan and its companion documents. Only the primary agent may replace
an implementation instruction that project facts prove wrong, in place and within the agreed
scope, contracts and acceptance criteria. Follow
[plan execution](../scrapider-execute-plan/SKILL.md) for corrections and dispatch.

## Derive the change from behavior

Start from the request, applicable project instructions and relevant source evidence. Identify the
requested outcomes, material behavior to preserve and constraints that shape the design. Link the
applicable parts of existing specifications. Inspect the actual entry points, affected callers, module
dependencies and existing checks where they determine the result or constrain the approach.

Before defining assignments, follow representative inputs from the actual entry point through
the operation that decides the result and its downstream effects. Plan the necessary edits
together, accounting for existing data and changes other callers can make before or during the
operation. Choose an approach that fits the caller and module boundaries and the request's constraints.

Trace representative success and rejection cases. For changed behavior, compare the same
input before and after the change. Name the observable difference, which may be a rejection.
Cases with the same result demonstrate preservation. For each material rejection, satisfy
unrelated prerequisites so the request reaches the deciding guard and identify the effects
it prevents. Reuse the actual input shape and expected results in verification. Include required
failure, recovery and compatibility cases.

When input handling is in scope, follow [Validation and Boundaries](../scrapider-guidelines/references/shared/validation-and-boundaries.md#validate-once-at-platform-entry).
Assign necessary checks once at platform entry. In a shared contract, name the guarantees
internal consumers inherit. Exercise rejected input at the entry that owns the decision
and follow accepted input through the consuming path. A change of language or transport alone
adds no validation step.

For each shared interface, identify the producer and its consumers. Link both sides to the
existing type or schema that defines it, or define it once in the plan. For a direct call
across assignments, give the callable name, parameter names and types, and return type.
For APIs and messages, specify the names, types and nesting of the fields exchanged on the
wire. This definition governs both implementations. Specify module-local representations that
determine stored data or observable behavior in the owning assignment. Include relevant units,
transformations and error behavior. For persisted or versioned data, establish which source
governs later reads and updates.

Distinguish observed behavior, accepted decisions and proposals. A material unresolved choice needs
a concrete proposal, its effects, affected work and evidence needed to decide or release it. Include
alternatives when they change the decision. A choice that requires an exception to a constraint stays
pending. Scope the dependency to the work that actually requires a decision.

For behavior being replaced or migrated, identify the source or existing check, inputs, expected
results and comparison that establish the baseline. Include exceptions that affect compatibility.
Distinguish observed results from source-derived expectations.

## Derive assignments and deliveries

Assign an edit only for a requested change or an evidenced gap in current behavior. Cover
unchanged callers and consumers in verification. If a component is unavailable, name the
evidence needed and the decision or check it affects. Keep implementation work conditional
when the need for that edit is unknown.

Name what each assignment provides and who uses it. Group changes that must land together
in one delivery, even when separate owners can implement them in parallel.

For a changed interface, distinguish when work can start from when the new behavior can be
enabled. If versions or queued data can overlap, trace the combinations that can occur at
each handoff. Check the result a consumer produces even when it accepts the payload. Where an
older consumer would ignore a new instruction, specify what must be ready before producers
start sending it. Keep the combined check with the outputs it exercises.

Name the inputs each activity actually needs and link their sources. An input may come from an
existing fact, an agreed contract, a specific planned output or an external condition. Derive the order
from those relationships and show what can start independently. An agreed contract may let a caller
start while the producer is being implemented. A combined check needs the edits it exercises in the
consuming checkout. An environment input needed for verification or activation belongs with that
activity.

Follow planned inputs back to their producers. If an input leads back to the work that needs it,
identify an earlier result that can exist on its own or revise the work boundary. A shared delivery
is the destination of its contributions. Order conflicting writes where needed.

## Choose the plan format

| Work | Artifact |
| --- | --- |
| Clear local work with an evident edit and check, no handoff requested | Use the ordinary workflow without creating plan files. |
| A requested handoff, researched decisions or ordered work that fits one document, including sequential changes across modules | `PLAN.md` using the [single plan template](references/single-plan.md) |
| Module assignments that can advance in parallel and need coordinated delivery | Total `PLAN.md`, one `briefs/<brief-name>.md` per module and sibling `REVIEW.md`. Use the [modular templates](references/modular-plan.md) and [review template](references/review-plan.md). |

Use `.scrapider/plan/YYYY-MM-DD-<feature-name>/` at the project root for new plans, with the caller's
local creation date and a lowercase hyphenated name. Refine existing drafts in their current
directory, preserving IDs for unchanged assignments and updating affected links.
For a single plan, use the [review template](references/review-plan.md) to create `REVIEW.md`
beside `PLAN.md` and link it from the plan when the request, project rules or
[standards review criteria](../scrapider-guidelines/references/shared/standards-review.md#applicability--primary-agent)
call for review.

## Write the handoff

Use the chosen format to present the behavior, assignments and order already derived. Carry useful
findings into the handoff with verified source paths and symbols. Mark proposed files or symbols as new.
Use project-relative source paths and resolve document links from the file containing them.

- Give each planned file change one owner. Identify the operation, path, target and purpose, including both
  paths for a move. When assignments share a file, specify the affected symbols and write order.
- In a single plan, give each step a stable ID, required inputs, file actions, ordered edits and
  an observable result. Place prerequisites for a combined check with that check.
- In a modular plan, give each module a stable Brief ID in the total `PLAN.md`. Link the Brief
  and state its goal, write scope, dependencies, output and completion criteria. Identify what
  can start together, what needs a prior output, and which changes must be integrated together.
- In the Brief, link its allocation and the definitions of the interfaces it consumes and produces.
  Put the module's concrete targets, implementation details and ordered steps here. A repeated edit
  can share one procedure with a complete target list. One implementer should be able to deliver
  the whole Brief from it.
- When an assignment introduces a database, table, collector or scheduled job, or materially
  changes its storage, source mapping, query semantics or execution policy, use the applicable
  parts of the [backend Brief guide](references/backend-brief.md) in the owning Brief or single-plan step.
  Keep the short form for a small edit that reuses these behaviors as defined.
- Give each assignment the checks that establish its own delivery. Define each combined check
  once under integration or acceptance, with the participating outputs, required environment
  and expected result. Link to it from contributing assignments. Keep environment-dependent
  verification there unless it needs an independently assigned deliverable.
  Reuse existing checks that exercise the behavior and follow project rules and user
  authorization for verification.
- Give reviewers the scope, requirements and questions specific to this change in `REVIEW.md` when
  applicable. Link shared definitions and the relevant acceptance criteria at their source.

## Finish the handoff

Before confirmation, follow each shared interface through the implementation steps on both
sides. Match the arguments the caller will pass to the signature the provider will implement.
For a changed API or message, use the same representative payload on both sides. Trace each
affected field from the value available at send time to its wire path and its use by the
consumer. Check its wire type, whether it is required and when the receiver applies it.
Verify these details against existing senders and receivers. Resolve missing inputs and
conflicting uses in the draft so both sides can implement from the same definition. If an
interface depends on a business decision from the user, obtain it before finalizing it.

For each assignment covered by the backend Brief guide, check the design against each
applicable section. Walk through its [local acceptance case](references/backend-brief.md#local-acceptance)
using only the assignment and its linked definitions. Trace the sample input through the
named calls and compare each intermediate result and the final outcome with the stated
expectations. Repeat for material failure or concurrency branches through recovery.

If the implementer still has to decide how a key behavior works or what would prove it correct,
record the affected step, missing decision and observable consequence as a plan gap.
Resolve it in the draft and repeat the check before handing off that work. If a decision
requires the user, return the proposal and affected work as pending. Keep on-site verification
with the activity that needs it.

Check that every requested outcome has an owner and observable evidence. Confirm the first
assignments can start with available inputs. Verify local links and anchors from each document,
including Briefs and `REVIEW.md`, against the files that will be available at handoff.

When the draft's complexity or uncertainty warrants independent assessment, use the
[`scrapider-solution-expert`](../../agents/scrapider-solution-expert.md) subagent. Resolve confirmed
gaps in the draft and return the plan path and any outstanding decisions.

### Prompt for a fresh execution conversation

When the plan is ready for confirmation, include one copy-ready execution prompt in the same
reply. Put the prompt in its own code block, in the user's language, for use after confirmation.
Address the new primary agent directly and use the actual plan and conversation.

1. **Identify the work.** Name the intended outcome, the actual checkout and the exact path to
   the frozen `PLAN.md`. Use the receiving host's invocation for `scrapider-execute-plan`
   when known (such as `$scrapider-execute-plan` in Codex). Otherwise name the skill and its
   `scrapider-guidelines` plugin in words.
2. **Route assignments according to the plan's mode.** The primary agent reads the
   project-wide instructions and uses the allocations and dependencies in `PLAN.md`. In modular
   mode, direct it to send each ready Brief's ID and path to one implementer for the whole
   assignment. The implementer reads the Brief and applicable module guides. The primary agent
   consults a Brief when a particular dispatch decision needs it. In single mode, direct the
   primary agent to assign the plan's step IDs using any grouping the caller supplied.
3. **Carry over missing context.** Preserve agreed concurrency limits, step grouping,
   permissions and edits to protect. Include other planning facts only when they affect
   execution and the new session cannot recover them from the project or plan.
4. **Specify the delivery.** Include combined checks when the plan defines them, at their
   planned integration point. Include final review when required, after the full implementation
   is integrated. Ask for a direct reply with delivered and outstanding functionality, actual
   check and review results, and checks still awaiting a test environment. The user makes
   the final business acceptance decision.

Example handoff for a modular order-import plan

```text
In /work/shop, use scrapider-guidelines:scrapider-execute-plan to implement order import.
The confirmed plan is .scrapider/plan/2026-05-01-order-import/PLAN.md.

Read the project-wide instructions and dispatch from the frozen plan. Send each ready Brief
by ID and path to one implementer, who reads that Brief and its module guides, completes it
and replies to you with the result.

Run the integration checks whose prerequisites are available. Once all Briefs are delivered
and integrated, use REVIEW.md for final review. Reply here with what was delivered, what
remains, the actual results and any checks deferred to the test environment. I will handle
business acceptance.
```
