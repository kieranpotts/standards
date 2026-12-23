# TS-13: Functional Testing

<!-- 📝 DRAFT -->

<!--
Compact version of TS-13 for AI agents.

Apply when designing, writing and reviewing tests for software behavior at any
level. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent expected outcomes, risk ratings or coverage thresholds. You
SHOULD flag missing or ambiguous acceptance criteria for clarification.

Source: https://kieranpotts.com/standards/013
-->

Functional testing verifies observable behavior against requirements.

Testing MUST be integral to development.

Teams SHOULD choose strategies by risk, types by the evidence needed, and
levels by scope.

## Test strategies

Regression checks SHOULD be automated for every change, including dependency
and infrastructure updates.

Teams SHOULD use diffs to target risk, and retire obsolete cases.

Each build SHOULD be smoke-tested first, covering essential paths and
integrations in minutes.

A build that fails its smoke tests MUST be rejected.

Tests SHOULD cover invalid, empty, and boundary inputs, resource exhaustion,
races, and dependency failures.

Tests SHOULD check for useful error messages that omit sensitive details,
diagnostic logs, secure failure, and atomic handling or rollback.

Automation SHOULD be complemented by focused, time-boxed exploratory testing.

Exploratory testers SHOULD rotate, pursue surprises, and record reproductions
immediately.

Teams SHOULD assess likelihood and impact early.

Teams SHOULD adjust depth and automation as changes and defect history alter
risk.

Basic coverage SHOULD be retained even in low-risk areas.

Mutation testing, which deliberately alters code to check that tests detect the
change, SHOULD be applied particularly to complex or critical changes, and to
fixes at integration.

Surviving mutants SHOULD be investigated for missing assertions or equivalent
behavior.

For chaos tests, teams SHOULD define a measurable steady state and stop
conditions.

Chaos tests SHOULD start small, outside production.

Teams SHOULD regularly exercise infrastructure, network, resource, dependency,
and clock failures, and improve the design from the results.

## Test types

Static checks for conventions, security.

Dependencies SHOULD run at commit, push, and integration.

A static check failure SHOULD block integration.

Teams SHOULD track trends.

Behavioral tests SHOULD be derived from requirements, using realistic dummy
data.

White-box path checks MAY supplement them, mostly at lower levels.

Tests SHOULD prioritize critical paths, boundaries, and errors.

Approval tests compare output against reviewed, version-controlled snapshots.

Approval tests SHOULD be used especially to stabilize legacy code.

Teams SHOULD investigate differences before updating baselines, and account for
rendering variability.

Behavioral tests are RECOMMENDED over approval tests for new work.

## Test levels

Unit and acceptance tests SHOULD be central.

The test pyramid has many cheap unit tests and fewer broad, expensive tests.
It is descriptive, so teams SHOULD adapt the distribution to the system.

A unit test SHOULD exercise one behavior in milliseconds.

The unit test suite SHOULD run in seconds.

Unit tests SHOULD NOT depend on external state.

Integration tests SHOULD exercise boundary data, contracts, and failure
handling.

Integration tests SHOULD prefer real dependencies, using contract-based
substitutes when necessary.

Integration test suites SHOULD be selectively runnable.

System tests SHOULD automate critical end-to-end workflows in production-like
environments, with diagnostic output.

Acceptance tests SHOULD verify agreed, measurable outcomes.

Alpha testing SHOULD involve actual customer representatives in a controlled
setting.

Beta testing SHOULD involve representative external users, with structured
feedback.

Teams SHOULD prefer behavior-driven development.

Features SHOULD begin by collaborating on executable examples in business
language.

Those examples SHOULD be the authority on intended behavior.

Teams SHOULD implement just enough to satisfy each example, and repeat.

Acceptance tests SHOULD be independent of interface mechanics.

## Test coverage

Coverage SHOULD be interpreted carefully across levels.

Teams SHOULD inspect statements, branches, and critical paths.

Teams SHOULD use trends and component-specific thresholds to investigate gaps.

Teams SHOULD NOT pursue 100% coverage for its own sake.

Tests MUST cover the project's own logic, configuration, and integration.

Tests MUST NOT retest behavior supplied entirely by dependencies or runtimes,
except to guard a specifically suspect assumption.

Such an exception SHOULD be explained, citing the upstream issue.

An excessive number of tests may signal a component that needs redesign.

## Test doubles

Teams SHOULD prefer real dependencies.

A test double SHOULD be substituted only for a concrete problem, such as speed,
reliability, isolation, or availability.

Dummies fill unused parameters. Stubs supply canned answers. Mocks enforce
expectations. Spies record calls. Fakes implement simplified behavior.

Test doubles SHOULD be used sparingly.

Test doubles SHOULD be maintained alongside the real implementations, and
tested separately.

Teams SHOULD balance isolation against fidelity and maintenance cost.

## Test-driven development

Red-green-refactor SHOULD be the default cycle: write a failing test, make it
pass, and improve the design.

Tight cycles SHOULD be used for settled designs and edge cases.

Larger increments MAY be used while discovering the interface.

Teams SHOULD aim to verify correctness confidently with one command.

## Test design

Tests SHOULD follow the FIRST principles: fast, independent, repeatable,
self-validating, and timely.

Functional tests MUST NOT assert throughput or elapsed-time limits.

Functional tests MUST NOT rely on shared mutable state or depend on execution
order.

Each functional test MUST give an automated pass or fail.

Tests SHOULD be readable documentation, with descriptive names.

In the Given step, a test SHOULD arrange only the necessary state.

In the When step, a test SHOULD perform one action.

In the Then step, a test SHOULD verify one logical outcome, with as many
related checks as needed.

Dependencies, including clocks and executors, SHOULD be injected.

Tests SHOULD NOT sleep to await results.

Tests SHOULD run scheduled work directly or synchronize explicitly.

If polling is unavoidable, a test SHOULD poll frequently with a generous
overall timeout.

Fixed edge cases are RECOMMENDED over random inputs.

Generated tests MUST report the failing input or seed.

Failures from generated tests SHOULD be retained as deterministic examples.

## Test architecture

A test architecture SHOULD separate the business test cases, a reusable
domain-specific language, protocol drivers, and the running system with its
fixtures.

Only the drivers SHOULD know the interface.

Teams SHOULD check that a scenario still makes sense if the same behavior moves
from a web UI to a CLI.

Scenarios SHOULD describe authentication without naming controls or URLs.
