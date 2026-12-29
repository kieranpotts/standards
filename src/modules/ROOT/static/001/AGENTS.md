# TS-1: Software Requirements Specification

<!--
Compact version of TS-1 for AI agents.

Apply when writing, reviewing, or maintaining software requirements
specifications. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent business rules, acceptance criteria, or quality thresholds.
You SHOULD flag missing or ambiguous requirements for clarification.

Source: https://kieranpotts.com/standards/001
Reference implementation: https://github.com/kieranpotts/specs
Reference implementation for PRDs: https://github.com/kieranpotts/ideas
-->

A software requirements specification (SRS) is a document that defines the
acceptance criteria that guide a system's design, implementation, and
verification.

## Scope

Product requirements documents describe proposed initiatives, whereas the SRS
describes the system as it is in production now. It describes what the system
does, and why users need it.

The SRS SHOULD NOT contain design or technical decisions. These belong
elsewhere.

The SRS MAY include some implementation details, as long as they are essential
to stating an acceptance criterion.

## Persistence

The SRS MUST be implemented as "living documentation".

It MUST be constantly update in lockstep with the system itself.

The specification MUST NOT drift from reality.

The SRS SHOULD live under version control, close to the code.

Specification updates MUST merge in the same changeset as the corresponding code
and configuration changes.

## Responsibility

The technical team owns the SRS.

The technical team SHOULD write and maintain the SRS jointly with the customer
or their representative.

## Acceptance criteria

Acceptance criteria MUST use business language.

Acceptance criteria MUST be objectively verifiable.

Acceptance criteria MUST cover both behaviors (functional requirements) and
qualities (non-functional requirements).

Each criterion SHOULD describe an outcome from the user's perspective, with a
clear pass or fail.

Criteria SHOULD NOT use vague or subjective terms, such as "reasonably fast".

Criteria SHOULD NOT prescribe solutions.

## Structure

The SRS MUST clearly separate descriptive context from binding requirements.

The SRS MUST distinguish functional requirements, which describe behaviors,
from non-functional requirements, which describe qualities.

Each requirement SHOULD have a single home in the document.

## Context

A "context" section MUST exist in the SRS.

It MUST describe the problem, scope, constraints, assumptions, domain model,
actors, and vocabulary.

## Behaviors

The specified behaviors SHOULD be organized into at least these categories:

- features;
- business rules;
- access permissions;
- external interfaces; and
- user journeys.

## Qualities

Quality requirements, such as performance and security, shape the system
architecture.

For a new system, teams MUST specify qualities comprehensively before major
design or construction begins.

Measurable qualities MUST have concrete thresholds.

Teams SHOULD justify each threshold in business terms.

Teams SHOULD prioritize competing qualities, to guide trade-offs.

## Executable specifications

Where practical, acceptance criteria SHOULD be written as executable Gherkin
scenarios, which use the `Given`, `When`, `Then` structure.

Each scenario SHOULD cover one discrete behavior.

Scenarios SHOULD cover failure and edge cases.

Scenario steps SHOULD use business terms and assert observable outcomes.

Scenario steps SHOULD NOT rely on implementation details.

A criterion that cannot run as a test SHOULD link to its means of verification.

## Identifiers

Except in small systems, each requirement MUST have a unique, permanent ID.

An ID MUST NOT be reused.

Recommended ID prefixes are `F` (features), `R` (rules), `A` (access), `I`
(interfaces), `J` (journeys), and `Q` (qualities).

Independently testable scenarios and thresholds SHOULD have separate IDs, such
as `F3.2` and `Q1.4`.

Scenarios and thresholds with their own IDs SHOULD link to their tests.

## Deprecation

Once withdrawal of a requirement is agreed, the requirement MUST be marked as
deprecated.

A deprecated requirement SHOULD stay in the SRS until the behavior is fully
removed from production. The requirement SHOULD then be deleted from the SRS.

## Proposals

A proposal is a document that records a planned change and the history of the
decision about it. Proposals live outside the living specification.

Draft proposals SHOULD be submitted for review by product, engineering, and
QA.

A **definition of ready** SHOULD check that the work is small enough to
implement in a single step, and that its acceptance criteria are unambiguous
and testable.

Rejected proposals SHOULD be archived with the reasons for rejection.

Accepted proposals SHOULD be archived with their rationale at release.

A merged proposal MUST NOT be edited or deleted.

To revisit a decision, a team SHOULD write a new proposal that supersedes the
original and references it by ID.
