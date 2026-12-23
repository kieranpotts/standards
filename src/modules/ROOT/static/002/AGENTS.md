# TS-2: Software Design Philosophy

<!-- 📝 DRAFT -->

<!--
Compact version of TS-2 for AI agents.

Apply when designing or assessing software and weighing competing quality
attributes. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent user needs or acceptable failure rates. You SHOULD flag
missing or ambiguous quality priorities for clarification.

Source: https://kieranpotts.com/standards/002
-->

Software quality combines users' experience of a running system with the team's
ability to evolve it confidently.

Teams SHOULD invest in both throughout development.

## Introduction

Nine interdependent qualities guide software design.

The first five concern external quality, which users experience directly.

The last four concern the internal design that sustains that external quality.

### 1. Functional completeness

Each software release MUST meet its agreed specification.

A new software project SHOULD start with a narrow working feature set.

Code and requirements SHOULD be kept in step through continuous integration and
delivery.

Feedback from real users SHOULD be the primary driver for further increments of
product development.

Teams SHOULD measure whether features help users accomplish their goals, for
example through A/B tests.

Teams SHOULD invest more in up-front design where changing things later would
be costly, for example because of regulatory constraints.

### 2. Functional correctness

Systems MUST maintain valid state.

Systems MUST recover to valid state after errors, for example through rollback
or safe degradation.

Edge cases MUST NOT leave state invalid.

An implementation of eventual consistency MUST NOT result in temporary invalid
state.

Mutable state SHOULD be minimized.

Copies of data MAY exist.

They SHOULD NOT accept independent writes to the same facts, except to solve
specific problems.

To guarantee correctness, derived values SHOULD mostly be calculated on demand.

Caching SHOULD be a deliberate optimization of an already correct design.

All component boundaries MUST validate inputs, including internal calls,
messages, and database results.

Public interfaces of internal components MUST defend against misuse.

### 3. Runtime quality

Measurable acceptance criteria for non-functional requirements SHOULD be
specified up front.

Designs SHOULD account for expected loads, security, and compliance
requirements across all layers from the outset, because retrofitting these
constraints can force extensive redesign.

### 4. Reliability

Reliability targets SHOULD be specified and tested.

Systems MUST anticipate and contain failures, including security breaches.

Teams SHOULD actively discover failure modes.

Components SHOULD check contracts and fail fast at the source of a fault.

Teams SHOULD monitor production.

Systems SHOULD provide useful feedback to users during service degradation.

Teams SHOULD plan recovery to full service.

Techniques to consider include supervision and restart, redundancy,
replication, timeouts, retries, asynchronous messaging, and limited rollouts.

### 5. Usability

Responsiveness, learnability, error protection.

Inclusivity MUST inform the architecture.

User feedback MUST be prompt and clear.

User interfaces MUST be intuitive.

Correct usage of the software MUST NOT depend on users reading tutorials or
other out-of-band documentation.

Systems SHOULD support different abilities, devices, and contexts, with
testable accessibility criteria.

Systems SHOULD prevent invalid actions and offer undo operations.

User confirmation SHOULD be reserved for irreversible actions.

Systems SHOULD explain errors, their consequences, and next steps.

Components, including APIs, MUST behave as their users expect.

### 6. Habitability

Habitability is how easily people can live and work in a codebase.

Designs SHOULD favor human comprehension, through clear names, cohesive parts,
familiar patterns, and regular incremental maintenance.

Teams SHOULD preserve rationale through documentation, runbooks, issue
histories, and tests.

Design and documentation MUST account for how many people could leave a project
before critical knowledge disappears. This number is known as the "bus factor".

Teams SHOULD rotate code ownership, to test whether newcomers can work safely
from durable records.

### 7. Conceptual integrity

New capabilities MUST fit the shared conceptual framework of the system.

Domain vocabulary and relationships SHOULD carry through interfaces, data,
code, and documentation.

Teams SHOULD limit the technologies and patterns in use.

Conventions SHOULD be reinforced through review and automation.

Independent teams SHOULD stay aligned.

### 8. Modifiability

Designs SHOULD minimize time, effort, and risk across extension, maintenance,
migration, deployment, and rollback.

The architecture SHOULD stay predictable while it evolves.

Significant constraints SHOULD be planned early.

Components delivering current functionality SHOULD stay lightweight.

Teams SHOULD meet changing functional requirements by refactoring where
possible.

A rewrite risks losing accumulated knowledge.

A rewrite MAY be warranted when no incremental path remains.

### 9. Simplicity

Design MUST be continuous.

Teams SHOULD watch for scattered edits, high cognitive load, and unpredictable
consequences, which are signs of growing complexity.

Teams MUST identify the form of complexity before managing it.

The forms to distinguish are interface versus implementation, essential domain
complexity versus accidental design complexity, and global inconsistency versus
local clutter.

Teams SHOULD challenge requirements early.

Teams SHOULD reduce accidental complexity as the domain grows.

Interfaces and implementation SHOULD be aligned through domain modeling.

Teams SHOULD build only what today's problem justifies, preferring small,
revisable solutions.

Teams SHOULD NOT optimize speculatively.

Organizations SHOULD favor a narrow range of mature tools in most domains.

New tools SHOULD solve persistent unmet needs.

Teams SHOULD manage coupling deliberately, by examining runtime dependencies,
coordinated changes, shared meanings, and overlapping solutions.

Incidental dependencies SHOULD be removed.

Dependencies SHOULD be checked for direction, timing, shared data, and control
flow.

Widely used dependencies SHOULD have small, stable interfaces.

Volatile details, such as database schemas, SHOULD be hidden.

Teams MUST balance abstraction against the indirection it adds.

An abstraction SHOULD be introduced only when the complexity it hides exceeds
the cost of the abstraction.

Long-lived systems MUST continuously measure and reduce complexity.

Teams SHOULD track a few warning signs, such as coupling and cyclomatic
complexity.

DORA metrics SHOULD form a baseline. These are deployment frequency, change
lead time, change failure rate, and failed deployment recovery time.

Measurements SHOULD be complemented by developers' judgment.

## Trade-offs

Correctness SHOULD generally be protected above all other qualities.

Teams SHOULD seek designs that improve competing qualities together.

Otherwise, teams SHOULD follow the priorities that were negotiated with business
stakeholders and recorded in the requirements.

Unanticipated conflicts, or disproportionate costs, SHOULD be raised with all
stakeholders.

The resulting compromise and its reasoning SHOULD be recorded.

## Good enough

A design is good enough when the team can change both its interface and its
implementation quickly and safely, at the required rate.

Teams SHOULD check throughput alongside stability.

Teams SHOULD stop investing when further gains no longer justify the cost.
