# Validation and Boundaries

## Validate Once at Platform Entry

Validate external input once, where the platform accepts it. Establish only the conditions
required by the operation or its contract. A field's presence in JSON, a DTO or a schema is
not by itself a reason to validate it. Count guarantees already enforced by the parser,
framework or existing business rules. Add a check only for a concrete gap with a required
outcome or failure consequence. Apply this equally to annotations, schemas, assertions,
validators and handwritten branches.

Trace the actual producers and writes. If a consumer needs a guarantee missing from the
external input path, establish it at that entry. Once a condition holds, use the value directly
in internal calls, storage reads and transfers between services or languages. Internal HTTP,
MQ and process boundaries alone do not create new platform entries. Decode and map the data
as needed without repeating the same presence, type, range or business checks.

For example, a browser submits configuration to a Java API. The API enforces the necessary
constraints once, regardless of how many fields the browser sends. Java helpers use the accepted
configuration directly. A Python worker receiving it unchanged over MQ decodes it and uses it
without a second configuration validator. Frontend checks alone cannot establish what the API
accepts.

## When a Guarantee Changes

- If another external producer can bypass the original entry, enforce the missing conditions
  where that input enters. Keep the shared internal path free of duplicate checks.
- On an update or transformation, handle only the conditions it can invalidate, including
  affected cross-field rules. Reuse guarantees from internal construction, exhaustive branches
  and enforced types. Fix a broken internal mapping at its producer.
- Before relying on persisted data, check which writes supplied the relevant rows. If a legacy
  writer or import bypassed a required check, address that gap at its source or in a migration.
- Evaluate permissions and mutable state where the action depends on them. Preserve atomic
  conditional updates, uniqueness constraints and concurrency guards at the write.

## Field Contracts Do Not Imply Exact Payloads

- A consumer defines the fields it uses, not an exclusive inventory of everything a producer may
  send. Do not reject an HTTP body, MQ message, or third-party response solely because it contains
  unrelated extra fields, including in nested objects.
- A DTO, documented field list, example JSON, or producer's current output does not establish that
  unknown fields are forbidden. Optional fields remain optional; do not require placeholders or
  invent ranges, formats, cross-field dependencies, or requiredness for completeness.
- Before removing a compound check, identify each behavior it currently enforces. A field gate may
  both reject extras and handle missing required data. Remove the unsupported restriction while
  retaining required presence checks and error semantics established by the task or contract.
  Verify the affected rejected inputs as well as the newly accepted input; deleting a branch does
  not prove that its other responsibilities were redundant.
- Do not hand-write exact-field or unknown-field gates using `TSet`, `Set`, `keySet`, set equality,
  differences, membership scans, field counts, or equivalent loops and repeated `if` statements.
  Changing the syntax does not make the restriction legitimate. This does not ban sets used for
  business membership, deduplication, or other actual business operations.
- Do not enable a framework's unknown-field rejection as an alternative way to impose the same
  unsupported restriction. A genuinely closed protocol requires an explicit requirement to reject
  unknown fields, not an inference from its field definitions. When required, use the established
  schema or decoder rather than hand-maintaining a second field inventory.
- Use typed input or explicit consumption of intended fields. Ignoring extras does not mean
  forwarding arbitrary input into persistence, authorization fields, or downstream operations.
  If the actual path permits an unintended write, address that mapping or permission boundary;
  do not use a hypothetical risk to justify an exact-field gate on every payload.

## Use Existing Type, Framework, and Storage Guarantees

- Do not manually repeat required deserialization, schema, or Bean Validation guarantees. A type
  declaration counts only for what it actually enforces in the current runtime; for example,
  Python type hints alone do not validate external data.
- A complete persisted row from a table with three enforced `NOT NULL` columns already guarantees
  those columns are non-null. If row existence needs handling, handle that once rather than checking
  all three columns again. The implication comes from the schema and query, not from one field
  being more important than the others.
- Do not assume the same guarantee for an outer join, partial projection, nullable expression,
  incomplete DTO, or unsaved object. Non-null also does not imply nonblank or domain-valid. Check
  such properties only when the operation actually requires them and no existing guarantee covers them.
- Do not implement format or type pre-checks that merely duplicate an existing parser with suitable
  failure behavior. Use the parser or framework directly.
- Do not query for existence before an operation solely to predict a failure or result it already
  handles correctly. Use its result or the existing exception mapping when that satisfies the
  business contract. Preserve a prior read when it supplies needed data or a distinct business decision.
- If an empty collection already produces the correct result through zero iterations or the called
  API's normal behavior, omit an empty-check branch that adds nothing. Preserve distinctions the
  business actually makes between absent input, empty input, and a failed operation.

## Let Exceptions Reach Their Responsible Boundary

- An exception being possible does not itself justify a pre-check. If direct use or parsing already
  fails appropriately and the existing exception boundary provides the required handling, do not
  add a branch that throws another exception with the same effective result.
- Do not add null checks solely to replace an internal null dereference or missing-key error with
  a different generic exception. Check first when it must produce a meaningful business outcome,
  support different recovery, or prevent a concrete harmful effect before failure.
- Use specific validation or business exceptions when callers must distinguish, correct, retry, or
  branch on the condition. Merely changing error wording is not enough unless that distinction is
  part of the required error contract.
- Unexpected internal failures without local recovery belong to the existing global exception and
  logging policy. Do not catch, log, wrap, and rethrow at each layer without actionable context,
  recovery, or required boundary translation.
- Do not substitute empty strings, zero, empty objects, or success responses for broken internal
  guarantees just to avoid an exception. Defaults are appropriate only when the actual contract
  defines that behavior.
- A global exception handler does not replace authorization, required business decisions, atomic
  integrity guarantees, or protection against partial side effects. Nor does it automatically make
  every exception equivalent: respect established HTTP errors, transaction behavior, and MQ
  retry/acknowledgement semantics where they affect the operation.

## Apply the Same Standard in Review

For a redundant check, identify the entry or producer that already establishes the condition
and how it survives the transfer. For a missing check, identify the reachable path that lacks
the guarantee and the concrete consequence. Apply the same standard to planning, implementation
and review without requiring a field-by-field checklist.

Before removing an existing check, establish what it protects. This reference does not authorize
broad deletion of unrelated checks or silent changes to established error, retry, or protocol
behavior. A request to remove overvalidation authorizes the scoped simplification; do not preserve a
demonstrated redundant check merely because it already exists.
