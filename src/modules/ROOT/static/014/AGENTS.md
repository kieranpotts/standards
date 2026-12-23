# TS-14: Quality Attribute Testing

<!-- 📝 DRAFT -->

<!--
Compact version of TS-14 for AI agents.

Apply when planning, implementing or evaluating tests for non-functional
requirements. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent workload projections, recovery objectives or conformance
targets. You SHOULD flag missing acceptance criteria or support matrices for
clarification.

Source: https://kieranpotts.com/standards/014
-->

Quality attribute testing evaluates how the system performs under specified
conditions.

Quality requirements shape architecture.

Quality requirements shape architecture, and MUST have clear acceptance
criteria.

## Shift left

Targets SHOULD be defined alongside functional requirements, before
implementation.

Developers SHOULD have fast local checks.

Verification SHOULD be automated on changes.

Regressions SHOULD be treated as defects.

Extensive production-like benchmarks SHOULD be reserved for later pipeline
stages.

## Performance testing

Teams SHOULD establish baselines early.

A baseline SHOULD specify response percentiles such as p95 and p99 at known
loads, throughput, error rate, and utilization of CPU, memory, storage, and
network.

Tests SHOULD model realistic traffic and data, on representative
infrastructure.

Teams SHOULD track regressions continuously.

Teams SHOULD run regular soak tests, which run at sustained load, to detect
slow leaks.

Teams SHOULD observe every layer.

Investigations SHOULD profile first, reason about each layer separately, and
reproduce the bottleneck in the smallest useful benchmark.

Teams SHOULD pair on investigations and document findings.

## Capacity testing

Capacity MUST be specified and tested.

Load SHOULD increase gradually from a normal baseline, through projected
growth, and beyond limits.

Teams SHOULD test high data volumes, stress behavior, and rate limits.

Teams SHOULD monitor dependencies and queues to identify degradation
thresholds.

Tests SHOULD check for informative rejections, immediate recovery below rate
limits, and automatic recovery from overload.

Results SHOULD be used for infrastructure sizing and autoscaling.

## Scalability testing

Horizontal scaling is RECOMMENDED for web and cloud-native services.

Vertical scaling simplifies operations, but has ceilings.

Teams SHOULD measure provisioning lag, and throughput gains against instance
count.

Tests SHOULD exercise realistic network topology and geographic growth.

Teams SHOULD verify graceful connection draining and data preservation during
scale-down.

Application and data tiers MUST scale together.

Where partitioning, replicas, or distributed caches are used, they MUST be
tested under realistic conditions.

## Security testing

Security testing MUST span development.

Code, configuration.

Dependencies SHOULD be scanned on every build.

Automated checks SHOULD be combined with specialist review.

Critical systems SHOULD have regular professional penetration testing.

Teams SHOULD set severity-based remediation deadlines, and use established
frameworks such as OWASP.

Tests SHOULD check allowed and denied access, authentication, authorization,
sessions, and API keys.

Teams SHOULD verify encryption in transit and at rest, key management, and
protection against sensitive disclosure through logs and errors.

## Accessibility testing

Teams SHOULD agree a conformance target early, and block releases on
failures.

CI MUST scan for accessibility problems.

CI SHOULD check each integration request and fail builds on new violations.

Automated checks SHOULD cover labels, language, presence of alternative text,
and heading structure.

Teams SHOULD also audit manually, on a schedule and after major changes.

A documented matrix MUST specify the browser and assistive technology
combinations to test.

The audit SHOULD cover every entry in the matrix, starting with the defaults.

Audits SHOULD check all content and operations with screen readers,
magnification, high contrast, voice control, and keyboard.

Audits SHOULD check focus, captions, transcripts, clarity, predictable
navigation, and error recovery.

Teams SHOULD involve regular assistive technology users where possible.

Teams SHOULD record coverage and findings alongside other QA evidence.

## Usability testing

Teams SHOULD observe representative users completing realistic tasks without
coaching, beginning with prototypes.

Teams SHOULD measure completion, time, errors, recovery, learnability, and
satisfaction, alongside interviews or think-aloud feedback.

Teams SHOULD improve the design and repeat.

## Compliance testing

Regulatory, industry, contractual.

Internal obligations SHOULD be identified during requirements analysis.

Teams SHOULD consult specialists on interpretation.

Teams SHOULD map checklists to requirements and tests, retain audit evidence,
and automate where feasible.

Compliance failures MUST block releases.

## Recovery testing

The recovery time objective (RTO), which is the maximum time to restore service.

The recovery point objective (RPO), which is the acceptable data loss measured
in time, MUST be defined as requirements and tested.

Missed targets SHOULD be reported as defects.

Tests SHOULD exercise outages, partial failures, and corruption.

Tests SHOULD verify atomic handling of in-flight work, and data integrity.

Teams SHOULD regularly test backup restoration.

For high availability, teams SHOULD test automatic and manual failover and
failback, without user disruption or data loss.

Teams SHOULD ensure that on-call staff can follow recovery instructions under
pressure.

## Installation and compatibility testing

Teams SHOULD test clean installs at minimum, recommended, and realistic
configurations.

Teams SHOULD validate prerequisites, diagnostics, resource variations, and
non-default options.

Teams SHOULD exercise upgrades from earlier versions, preserving data and
settings, and verify clean removal.

Teams SHOULD test every supported environment combination, automating across
platforms, browsers, operating systems, and devices where practical.
