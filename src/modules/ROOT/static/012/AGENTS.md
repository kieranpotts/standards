# TS-12: Quality Assurance

<!--
Compact version of TS-12 for AI agents.

Apply when planning quality checks, reviewing code, configuring delivery gates
or diagnosing defects. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not invent gate thresholds, sign-offs or test evidence. Flag missing
acceptance criteria and environment differences for clarification.

Source: https://kieranpotts.com/standards/012
-->

Quality assurance (QA) extends from requirements to production. Prevent defects
early and learn from those that escape.

## Quality culture

Every team member MUST build quality practices into daily work. Clarify
requirements, review designs, test early, pair on difficult changes and automate
standards. Track where defects originate and surface. Use blameless post-mortems
to improve prevention and detection. Invest in training and recognize quality
improvements.

## Definition of Done

Every work item MUST meet the team's Definition of Done (DoD). Agree a visible,
objective checklist across development, testing, product and operations. Base it
on actual problems, apply consistently even to urgent fixes and revisit after
escapes and at retrospectives.

Consider builds, automated tests, static analysis, peer review, documentation,
staging verification, configuration, security, relevant threat models,
dependency checks, error handling and logging, acceptance criteria, approvals,
integration, release readiness and issue status.

Schedule debt already blocking delivery. Plan ahead for foreseeable blockers.
Generally leave speculative problems alone.

## Code review

Every code change, including tests, MUST have review by another team member
before integration. Aim for at least two reviewers for critical systems or
significant changes. Pairing offers immediate review and can benefit from
another perspective.

Keep changes focused. Describe the problem, approach and rationale. Automate
syntax and style. Review correctness, edge cases, design, readability, tests,
security and completeness including migrations and documentation. Aim for
feedback within one working day. Separate blockers from suggestions, give
concrete fixes and approve adequate work. Use review to share knowledge and
understand a layer deeper.

## Quality gates

Automate gates wherever possible. Run inexpensive checks first and broaden scope
progressively.

- Pre-commit checks should take seconds. Format, lint and run quick tests and
  analysis.
- Check-in validates compilation, unit tests, static analysis, dependency risks
  and coverage regressions. Any failure MUST block integration. Prioritize
  restoring builds.
- Integration exercises the full suite, performance, security, accessibility and
  applicable compliance.
- Before deployment verify artifacts, smoke tests, configuration, migrations and
  required approvals.

Trigger checks automatically and block progression on failure. Version policies
with code, expose results team-wide and avoid bypasses. Automate test and
staging deployments. Production deployment MUST be automated even where approval
is manual. Monitor, test and optimize the pipeline as production infrastructure.

## Testing environments

Treat test environments as first-class infrastructure. Automate reproducible
provisioning, enable meaningful local testing, isolate integration environments
and document departures from production in staging. Real user data MUST NOT
enter tests without proper anonymization. Demo environments MUST contain enough
representative data for every capability. Refresh regularly.

Use safe production smoke tests, synthetic transactions and parallel
comparisons. Separate test accounts and exclude test traffic from analytics.
Transactions MUST NOT affect real users or data. Monitor logs, metrics and
traces and provide tested automated rollback.

## Quality metrics

Choose metrics carefully. Track escape rates, defect density, detection and
resolution times, test coverage and pass rates, build success, change lead time,
defect cycle time and review turnaround. Fix or remove flaky tests promptly.

Share trends, investigate regressions and guide investment. Avoid individual
incentives that reward gaming the numbers. Retire unhelpful metrics.

## Debugging

Reproduce first. Check known issues, changes, release notes and dependencies.
Try a debug build, then a debugger. For cross-layer failures, state a hypothesis
and a discriminating observation. Trace forward from inputs and backward from
symptoms, refining the hypothesis with evidence. Capture surprising
interactions, teach successful reasoning and improve telemetry for next time.
