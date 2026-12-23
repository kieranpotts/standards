# TS-12: Quality Assurance

<!-- 📝 DRAFT -->

<!--
Compact version of TS-12 for AI agents.

Apply when planning quality checks, reviewing code, configuring delivery gates
or diagnosing defects. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent gate thresholds, sign-offs or test evidence. You SHOULD flag
missing acceptance criteria and environment differences for clarification.

Source: https://kieranpotts.com/standards/012
-->

Quality assurance (QA) extends from requirements to production.

Teams SHOULD prevent defects early, and learn from those that escape.

## Quality culture

Every team member MUST build quality practices into daily work.

Teams SHOULD clarify requirements, review designs, test early, pair on
difficult changes, and automate standards.

Teams SHOULD track where defects originate and where they surface.

Teams SHOULD use blameless post-mortems to improve prevention and detection.

Organizations SHOULD invest in training and recognize quality improvements.

## Definition of Done

Every work item MUST meet the team's Definition of Done (DoD).

The DoD SHOULD be a visible, objective checklist, agreed across development,
testing, product, and operations.

The DoD SHOULD be based on actual problems.

The DoD SHOULD be applied consistently, even to urgent fixes.

The DoD SHOULD be revisited after defects escape and at retrospectives.

Items to consider include builds, automated tests, static analysis, peer
review, documentation, staging verification, configuration, security, relevant
threat models, dependency checks, error handling and logging, acceptance
criteria, approvals, integration, release readiness, and issue status.

Teams SHOULD schedule technical debt that is already blocking delivery.

Teams SHOULD plan ahead for foreseeable blockers.

Teams SHOULD generally leave speculative problems alone.

## Code review

Every code change, including tests, MUST be reviewed by another team member
before integration.

Critical systems and significant changes SHOULD have at least two reviewers.

Pairing offers immediate review and can bring another perspective.

Changes SHOULD be focused.

Authors SHOULD describe the problem, approach, and rationale.

Syntax and style checks SHOULD be automated.

Reviewers SHOULD review correctness, edge cases, design, readability, tests,
security, and completeness, including migrations and documentation.

Reviewers SHOULD aim to give feedback within one working day.

Reviewers SHOULD separate blockers from suggestions.

Reviewers SHOULD give concrete fixes.

Reviewers SHOULD approve adequate work.

Review SHOULD be used to share knowledge and to understand one layer deeper.

## Quality gates

Gates SHOULD be automated wherever possible.

Inexpensive checks SHOULD run first, with scope broadening progressively.

Pre-commit checks SHOULD take seconds.

Pre-commit checks SHOULD format, lint, and run quick tests and analysis.

Check-in validation SHOULD cover compilation, unit tests, static analysis,
dependency risks, and coverage regressions.

Any check-in failure MUST block integration.

Teams SHOULD prioritize restoring broken builds.

Integration SHOULD exercise the full suite, performance, security,
accessibility, and applicable compliance.

Before deployment, teams SHOULD verify artifacts, smoke tests, configuration,
migrations, and required approvals.

Checks SHOULD trigger automatically.

Failure SHOULD block progression.

Gate policies SHOULD be versioned with the code.

Gate results SHOULD be exposed team-wide.

Gates SHOULD NOT be bypassed.

Test and staging deployments SHOULD be automated.

Production deployment MUST be automated, even where approval is manual.

Teams SHOULD monitor, test, and optimize the pipeline as production
infrastructure.

## Testing environments

Test environments SHOULD be treated as first-class infrastructure.

Provisioning SHOULD be automated and reproducible.

Teams SHOULD enable meaningful local testing.

Integration environments SHOULD be isolated.

Staging SHOULD document its departures from production.

Real user data MUST NOT enter tests without proper anonymization.

Demo environments MUST contain enough representative data for every capability.

Demo environments SHOULD be refreshed regularly.

Teams SHOULD use safe production smoke tests, synthetic transactions, and
parallel comparisons.

Test accounts SHOULD be separate.

Test traffic SHOULD be excluded from analytics.

Test transactions MUST NOT affect real users or data.

Teams SHOULD monitor logs, metrics, and traces, and provide tested automated
rollback.

## Quality metrics

Teams SHOULD choose metrics carefully.

Metrics to track include escape rates, defect density, detection and resolution
times, test coverage and pass rates, build success, change lead time, defect
cycle time, and review turnaround.

Flaky tests SHOULD be fixed or removed promptly.

Teams SHOULD share trends, investigate regressions, and use metrics to guide
investment.

Teams SHOULD NOT create individual incentives that reward gaming the numbers.

Unhelpful metrics SHOULD be retired.

## Debugging

Debugging SHOULD begin by reproducing the problem.

Developers SHOULD check known issues, changes, release notes, and dependencies.

Developers SHOULD try a debug build first, and then a debugger.

For cross-layer failures, developers SHOULD state a hypothesis and a
discriminating observation.

Developers SHOULD trace forward from inputs and backward from symptoms,
refining the hypothesis with evidence.

Teams SHOULD capture surprising interactions, teach successful reasoning, and
improve telemetry for next time.
