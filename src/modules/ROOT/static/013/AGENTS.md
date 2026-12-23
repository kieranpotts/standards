# TS-13: Functional Testing

<!--
Compact version of TS-13 for AI agents.

Apply when designing, writing and reviewing tests for software behavior at any
level. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not invent expected outcomes, risk ratings or coverage thresholds. Flag
missing or ambiguous acceptance criteria for clarification.

Source: https://kieranpotts.com/standards/013
-->

Functional testing verifies observable behavior against requirements. Testing
MUST be integral to development. Choose strategies by risk, types by evidence
needed and levels by scope.

## Test strategies

Automate regression checks for every change, including dependency and
infrastructure updates. Use diffs to target risk and retire obsolete cases.
Smoke-test each build first, covering essential paths and integrations in
minutes. Reject failing builds.

Test invalid, empty and boundary inputs, resource exhaustion, races and
dependency failures. Check useful messages without sensitive details, diagnostic
logs, secure failure and atomic handling or rollback. Complement automation with
focused, time-boxed exploration. Rotate testers, pursue surprises and record
reproductions immediately.

Assess likelihood and impact early. Adjust depth and automation as changes and
defect history alter risk. Retain basic coverage even in low-risk areas.

Apply mutation testing particularly to complex or critical changes and fixes at
integration. Investigate survivors for missing assertions or equivalent
behavior. For chaos tests, define measurable steady state and stop conditions.
Start small outside production. Regularly exercise infrastructure, network,
resource, dependency and clock failures and improve design from results.

## Test types

Run static checks for conventions, security and dependencies at commit, push and
integration. Block integration on failure and track trends. Derive behavioral
tests from requirements with realistic dummy data. Supplement with white-box
path checks mostly at lower levels. Prioritize critical paths, boundaries and
errors.

Approval tests compare output against reviewed, version-controlled snapshots.
Use them especially to stabilize legacy code. Investigate differences before
updating baselines and account for rendering variability. Prefer behavioral
tests for new work.

## Test levels

Keep unit and acceptance tests central. The pyramid of many cheap unit tests and
fewer broad expensive tests is descriptive. Adapt the distribution to the
system.

- Unit tests SHOULD exercise one behavior in milliseconds, run in seconds as a
  suite and avoid external state.
- Integration tests exercise boundary data, contracts and failure handling.
  Prefer real dependencies, contract-based substitutes when necessary and
  selectively runnable suites.
- System tests automate critical end-to-end workflows in production-like
  environments with diagnostic output.
- Acceptance tests verify agreed measurable outcomes. Involve actual customer
  representatives in controlled alpha testing and representative external users
  with structured feedback in beta.

Prefer behavior-driven development. Begin features by collaborating on
executable examples in business language. Use them as the authority on intended
behavior, implement just enough to satisfy each and repeat. Keep acceptance
tests independent of interface mechanics.

## Test coverage

Interpret coverage carefully across levels. Inspect statements, branches and
critical paths. Use trends and component-specific thresholds to investigate
gaps. Avoid pursuing 100% for its own sake.

Tests MUST cover your logic, configuration and integration. They MUST NOT retest
behavior supplied entirely by dependencies or runtimes, except to guard a
specifically suspect assumption. Explain that exception and cite the upstream
issue. Excessive test counts may signal a component needing redesign.

## Test doubles

Prefer real dependencies. Substitute only for concrete problems such as speed,
reliability, isolation or availability. Dummies fill unused parameters, stubs
supply answers, mocks enforce expectations and spies record calls. Fakes
implement simplified behavior. Use them sparingly, maintain alongside real
implementations and test them separately. Balance isolation against fidelity and
maintenance.

## Test-driven development

Default to red-green-refactor. Write a failing test, make it pass and improve
the design. Use tight cycles for settled designs and edge cases. Allow larger
increments when discovering the interface. Aim to verify correctness confidently
with one command.

## Test design

Apply FIRST. Keep tests fast, independent, repeatable, self-validating and
timely. Functional tests MUST NOT assert throughput or elapsed-time limits, rely
on shared mutable state or depend on execution order. Each MUST give an
automated pass or fail.

Write readable documentation with descriptive names. In Given, arrange only
necessary state. In When, perform one action. In Then, verify one logical
outcome with as many related checks as needed.

Inject dependencies including clocks and executors. Never sleep to await
results. Run scheduled work directly or synchronize explicitly. If polling is
unavoidable, poll frequently with a generous overall timeout. Prefer fixed edge
cases. Generated tests MUST report failing input or seed. Retain failures as
deterministic examples.

## Test architecture

Separate business test cases, a reusable domain-specific language, protocol
drivers and the running system with fixtures. Only drivers know the interface.
Check that a scenario still makes sense if the same behavior moves from a web UI
to a CLI. Describe authentication without naming controls or URLs.
