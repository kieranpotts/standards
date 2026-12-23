# TS-1: Software Requirements Specification

<!-- This is a compact version of TS-1 for AI agents to ingect. -->

A software requirements specification (SRS) defines the acceptance criteria
that guide a system's design, implementation, and verification.

## Scope

Maintain one living SRS describing what the system does in production and
why users need it. Include implementation details only when essential to
state a requirement.

## Persistence

Keep the SRS under version control close to the code. Merge specification
updates in the same changeset as the corresponding code and configuration.

## Responsibility

The technical team owns the SRS and maintains it jointly with the customer
or their representative.

## Acceptance criteria

Express requirements in business language from the user's perspective.
Each criterion must describe an objectively verifiable outcome with a clear
pass or fail.

## Structure

Separate descriptive context from binding requirements. Give each requirement
a single home under behaviors (functional) or qualities (non-functional).

## Context

Describe the problem, scope, constraints, assumptions, domain model, actors,
and vocabulary. For example, the model defines possible states, while
business rules govern transitions between them.

## Behaviors

Organize behaviors into features, business rules, access permissions,
external interfaces, and user journeys. State shared rules once and reference
them from scenarios.

## Qualities

Quality requirements shape the architecture, so specify them comprehensively
before major design work begins on a new system. Set concrete thresholds for
measurable qualities and explain their business value.

## Executable specifications

Prefer executable Gherkin scenarios (Given, When, Then), each illustrating
one behavior, including separate scenarios for failures and edge cases.
Link criteria that cannot run as tests to their means of verification.

## Identifiers

Except in small systems, every requirement needs a unique, permanent ID
that must never be reused. Prefer separate IDs for independently testable
scenarios and thresholds (e.g. `F3.2` and `Q1.4`) and link them to tests.

## Deprecation

Once withdrawal is agreed, mark the requirement as deprecated until the
behavior is fully removed from production.

## Proposals

Keep future plans and decision history in proposals, outside the SRS.
Review changes with product, engineering, and QA, then archive released
and rejected proposals with the rationale for each decision.

Merged proposals are immutable. To replace a decision, write a new proposal
that explicitly supersedes the original and links to it by ID.
