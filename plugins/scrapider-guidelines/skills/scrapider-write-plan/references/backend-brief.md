# Backend Brief design and local acceptance

Use the sections that match the assignment. Put each design decision in its owning step.
Link shared contracts in the total plan and cite the path and symbol for existing definitions.

## Tables and queries

- For each new table, name the physical table and what one row represents. Give the column names,
  database types, nullability and defaults. Specify its primary key, relationships, unique
  constraints and indexes with their column order. For changes to an existing table, link
  its definition and describe the changes.
- Give the keys or predicates that identify the records a write affects and state what a repeat
  does. For each required query, give the predicates, ordering or aggregation that determine
  its result. Relate the planned indexes to the reads they support. Show how reads and writes
  respect the required data boundaries.
- Name the migration path and order, any backfill, the exact default rows and values required
  at first use, and the migration or startup operation that initializes them. Explain what
  happens on an empty database and on a rerun with existing data.

## Source contracts

For each source, give its location, request method, parameters, required authentication and
success condition. Include a small redacted response in the format the parser consumes.
Sources using the same contract can share an example when their differences are explicit.

Map consumed fields from their payload paths to their destinations, including conversions,
units and time semantics that affect the result. Identify required checks at the source's
platform entry and reuse guarantees from internal producers. Specify how incomplete or invalid
responses and request failures affect that source.

Identify what was observed and where, what a versioned upstream definition establishes, and
what the plan proposes. Label constructed examples as synthetic, including examples derived
from source code. For behavior awaiting on-site confirmation, name the evidence to collect,
the expected handling until then, and the check or activation that depends on it.

## Entry points and branches

Identify the entry point and each decisive call by project-relative file and symbol. Specify
typed parameters and the return type and meaning or write effect. Use pseudocode or numbered
steps to show the call order and follow the applicable branches.

- For collection, trace the request from its entry point through parsing to its destination.
  For scheduled work, specify when work is due and how overlapping runs are handled. State the
  applicable timeout and retry policy, including the timing and limit of any retries.
- Identify the writes that commit together and the state that persists on failure. Explain
  how interrupted work resumes and how recovery affects the result visible to consumers.
- If the source can change during collection, specify which results or errors may still take
  effect. Show how that rule holds when the change coincides with completion and what consumers
  observe through recovery.

## Local acceptance

1. Give the working directory, local configuration and copyable commands to start the required
   services, initialize storage and run the collection or job as applicable. Supply the sample
   input, how to select it and the starting state that makes the result reproducible. Exercise
   the normal entry point.
2. Carry the same values through the check. For persisted results, give the readback query and
   expected records with their keys and decisive values. For a query, choose data that makes
   its selection or calculation rule observable. For an API, give the request, expected status
   and response values.
3. For a material failure or concurrent change, specify how to reproduce it locally at the
   point where it affects the operation. Give the expected effects at that point and after
   recovery.
