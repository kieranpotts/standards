# TS-2: Software Design Philosophy

<!--
Compact version of TS-2 for AI agents.

Apply when designing or assessing software and weighing competing quality
attributes. Consult the full standard for details, examples, and exceptions.
The full standard takes precedence over this summary.

Do not invent user needs or acceptable failure rates. Flag missing or ambiguous
quality priorities for clarification.

Source: https://kieranpotts.com/standards/002
-->

Software quality combines users' experience of a running system with the team's
ability to evolve it confidently. Invest in both throughout development.

## Introduction

Nine interdependent qualities guide software design. The first five concern
external quality. The last four govern the internal design that sustains that
outer quality.

### 1. Functional completeness

Each software release MUST meet its agreed specification.

Start a new software project with a narrow working feature set, keep code and
requirements in step through continuous integration and delivery, and use
feedback from real users as the primary driver for further increments of
product development.

Measure whether features actually help users accomplish their goals, for example
through A/B tests.

Invest more in up-front design where changing things later will be costly,
eg. due to regulatory constraints.

### 2. Functional correctness

Systems MUST maintain valid state.

Systems MUST recover to valid state after errors, for example through rollback
or safe degradation.

Edge cases MUST never leave state invalid.

Implementation of eventual consistency MUST NOT result in temporary invalid
state.

Minimize mutable state. Copies MAY exist but SHOULD NOT accept independent
writes to the same facts, except to solve specific problems.

To guarantee correctness, derived values SHOULD be mostly calculated on demand.

Caching SHOULD be a deliberate optimization of an already correct design.

All component boundaries MUST validate inputs, including internal calls,
messages, and database results. Public interfaces of internal components MUST
defend against misuse.

### 3. Runtime quality

Specify measurable acceptance criteria for non-functional requirements up front.

Design for expected loads, security, and compliance requirements across layers
from the outset. Retrofitting these constraints can force extensive redesign.

### 4. Reliability

Specify and test reliability targets.

Systems MUST anticipate and contain failures, including security breaches.

Discover failure modes actively.

Check contracts and fail fast at the source.

Monitor production.

Provide useful feedback during service degradation. Plan recovery to full
service.

Consider also: supervision and restart, redundancy, replication, timeouts,
retries, asynchronous messaging, and limited rollouts.

### 5. Usability

Responsiveness, learnability, error protection, and inclusivity MUST inform the
architecture.

User feedback MUST be prompt and clear. User interfaces MUST be intuitive.
Correct usage of the software MUST NOT depend on users reading tutorials and
other out-of-band documentation.

Support different abilities, devices, and contexts with testable accessibility
criteria.

Prevent invalid actions, offer undo operations, and reserve user confirmation
for irreversible actions.

Explain errors, consequences, and next steps.

Components, including APIs, MUST behave as users expect.

### 6. Habitability

Design for human comprehension. Use clear names, cohesive parts, familiar
patterns, and regular incremental maintenance.

Preserve rationale through documentation, runbooks, issue histories, and tests.

Design and documentation MUST account for how many people could leave a project
before critical knowledge disappears — the "bus factor". Rotate code ownership
to test whether newcomers can work safely from durable records.

### 7. Conceptual integrity

New capabilities MUST fit the shared conceptual framework.

Carry domain vocabulary and relationships through interfaces, data, code, and
documentation.

Limit technologies and patterns.

Reinforce conventions through review and automation.

Keep independent teams aligned.

### 8. Modifiability

Minimize time, effort, and risk across extension, maintenance, migration,
deployment, and rollback.

Keep the architecture predictable while allowing it to evolve.

Plan significant constraints early.

Components delivering current functionality SHOULD stay lightweight.

Meet changing functional requirements by refactoring where possible. Rewrites
risk losing accumulated knowledge, but may be warranted when no incremental
path remains.

### 9. Simplicity

Design MUST be continuous.

Watch for scattered edits, high cognitive load, and unpredictable consequences.

You MUST identify the form of complexity before managing it. Distinguish
interface from implementation, essential domain complexity from accidental
design complexity, and global inconsistency from local clutter.

Challenge requirements early and reduce accidental complexity as the domain
grows.

Align interfaces and implementation through domain modeling.

Build only what today's problem justifies. Prefer small, revisable solutions.
Avoid speculative optimization.

Organizations SHOULD favor a narrow range of mature tools in most domains. New
tools SHOULD solve persistent unmet needs.

Manage coupling deliberately. Examine runtime dependencies, coordinated changes,
shared meanings, and overlapping solutions. Remove incidental dependencies.
Check direction, timing, shared data, and control flow.

Widely used dependencies SHOULD have small, stable interfaces. Hide volatile
details such as database schemas.

You MUST balance abstraction against the indirection it adds. Abstract only when
the complexity hidden exceeds the cost of the abstraction.

Long-lived systems MUST continuously measure and reduce complexity. Track a few
warning signs such as coupling and cyclomatic complexity. DORA metrics SHOULD
form a baseline covering deployment frequency, change lead time, change failure
rate, and failed deployment recovery time. Include developer judgment.

## Trade-offs

Correctness SHOULD generally be protected above all.

Seek designs that improve competing qualities. Otherwise follow priorities
negotiated with business stakeholders and recorded in requirements.

Unanticipated conflicts or disproportionate costs SHOULD go to all stakeholders.
Record the compromise and reasoning.

## Good enough

A design suffices when the team can change both interface and implementation
quickly and safely at the required rate.

Check throughput alongside stability, and stop investing when further gains
no longer justify the cost.
