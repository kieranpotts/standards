# TS-1: Software Requirements Specification

<!--
Compact version of TS-1 for AI agents.

Apply when writing, reviewing, or maintaining software requirements
specifications. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not invent business rules, acceptance criteria, or quality thresholds.
Flag missing or ambiguous requirements for clarification.

Source: https://kieranpotts.com/standards/001
Reference implementation: https://github.com/kieranpotts/specs
-->

A software requirements specification (SRS) defines the acceptance criteria
that guide a system's design, implementation, and verification.

## Scope

Product requirements documents describe proposed initiatives. One living
SRS SHOULD describe what the system does in production and why users need
it. Keep design and technical decisions separate. The SRS MAY include
implementation details essential to stating an acceptance criterion.

## Persistence

The SRS SHOULD live under version control close to the code. Specification
updates MUST merge in the same changeset as the corresponding code and
configuration.

## Responsibility

The technical team owns the SRS and MUST write and maintain it jointly with
the customer or their representative.

## Acceptance criteria

Acceptance criteria MUST use business language, be objectively verifiable,
and cover both behaviors and qualities. Each SHOULD describe an outcome
from the user's perspective with a clear pass or fail. Avoid vague or
subjective terms such as "reasonably fast", and avoid prescribing solutions.

## Structure

Separate descriptive context from binding requirements. The SRS MUST
distinguish functional requirements (behaviors) from non-functional
requirements (qualities). Each requirement SHOULD have a single home.

## Context

Describe the problem, scope, constraints, assumptions, domain model, actors,
and vocabulary. For example, the model defines possible states, while
business rules govern transitions between them.

## Behaviors

Organize behaviors into features, business rules, access permissions,
external interfaces, and user journeys. State shared rules once and
reference them from scenarios.

## Qualities

Quality requirements shape the architecture. Teams MUST specify them
comprehensively before major design or construction begins on a new system.
Measurable qualities MUST have concrete thresholds. Teams SHOULD justify
thresholds in business terms and prioritize competing qualities to guide
trade-offs.

## Executable specifications

Where practical, use executable Gherkin scenarios (Given, When, Then).
Cover one behavior per scenario and include failure and edge cases. Steps
SHOULD use business terms and assert observable outcomes without relying
on implementation details. Link criteria that cannot run as tests to their
means of verification.

## Identifiers

Except in small systems, each requirement MUST have a unique, permanent ID.
IDs MUST NOT be reused. Recommended prefixes are `F` (features), `R` (rules),
`A` (access), `I` (interfaces), `J` (journeys), and `Q` (qualities).
Give independently testable scenarios and thresholds separate IDs (eg.
`F3.2` and `Q1.4`) and link them to tests.

## Deprecation

Once withdrawal is agreed, the requirement MUST be marked as deprecated.
Keep it in the SRS until the behavior is fully removed from production.

## Proposals

Keep plans and decision history in proposals, outside the living specification.
Submit draft proposals for review by product, engineering, and QA. A
Definition of Ready SHOULD check that the work is small enough to implement
and its acceptance criteria are unambiguous and testable.

Archive rejected proposals with the reasons for rejection. Archive accepted
proposals with their rationale at release. Merged proposals MUST NOT be
edited or deleted. To revisit a decision, write a new proposal that
supersedes the original and references it by ID.
