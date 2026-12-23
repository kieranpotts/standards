# TS-14: Quality Attribute Testing

<!--
Compact version of TS-14 for AI agents.

Apply when planning, implementing or evaluating tests for non-functional
requirements. Consult the full standard for details, examples, and exceptions.
The full standard takes precedence over this summary.

Do not invent workload projections, recovery objectives or conformance targets.
Flag missing acceptance criteria or support matrices for clarification.

Source: https://kieranpotts.com/standards/014
-->

Quality attribute testing evaluates how the system performs under specified
conditions. These requirements shape architecture and MUST have clear acceptance
criteria.

## Shift left

Define targets alongside functional requirements before implementation. Give
developers fast local checks, automate verification on changes and treat
regressions as defects. Reserve extensive production-like benchmarks for later
pipeline stages.

## Performance testing

Establish early baselines. Specify response percentiles such as p95 and p99 at
known loads, throughput, error rate and utilization of CPU, memory, storage and
network. Model realistic traffic and data on representative infrastructure.
Track regressions continuously and run regular soak tests for slow leaks.

Observe every layer. Profile first, reason about each layer separately and
reproduce the bottleneck in the smallest useful benchmark. Pair on
investigations and document findings.

## Capacity testing

Capacity MUST be specified and tested. Increase load gradually from a normal
baseline through projected growth and beyond limits. Test high data volumes,
stress behavior and rate limits. Monitor dependencies and queues to identify
degradation thresholds. Check informative rejections, immediate recovery below
rate limits and automatic recovery from overload. Use results for infrastructure
sizing and autoscaling.

## Scalability testing

Favor horizontal scaling for web and cloud-native services. Vertical scaling
simplifies operations but has ceilings. Measure provisioning lag and throughput
gains against instance count. Exercise realistic network topology and geographic
growth. Verify graceful connection draining and data preservation during
scale-down.

Application and data tiers MUST scale together. Partitioning, replicas and
distributed caches MUST be tested under realistic conditions when used.

## Security testing

Security testing MUST span development. Scan code, configuration and
dependencies on every build. Combine automated checks with specialist review and
regular professional penetration testing for critical systems. Set
severity-based remediation deadlines and use established frameworks such as
OWASP.

Check allowed and denied access, authentication, authorization, sessions and API
keys. Verify encryption in transit and at rest, key management and protection
against sensitive disclosure through logs and errors.

## Accessibility testing

Agree a conformance target early and block releases on failures. CI MUST scan
accessibility. Check each integration request and fail builds on new violations.
Automate checks such as labels, language, alternative text presence and heading
structure.

Also audit manually on a schedule and after major changes. The documented matrix
MUST specify browser and assistive technology combinations. Cover every entry,
starting with defaults. Check all content and operations with screen readers,
magnification, high contrast, voice and keyboard. Check focus, captions,
transcripts, clarity, predictable navigation and error recovery. Involve regular
assistive technology users where possible and record coverage and findings
alongside other QA evidence.

## Usability testing

Observe representative users completing realistic tasks without coaching,
beginning with prototypes. Measure completion, time, errors, recovery,
learnability and satisfaction alongside interviews or think-aloud feedback.
Improve and repeat.

## Compliance testing

Identify regulatory, industry, contractual and internal obligations during
requirements analysis. Consult specialists on interpretation. Map checklists to
requirements and tests, retain audit evidence and automate where feasible.
Compliance failures MUST block releases.

## Recovery testing

Maximum restoration time (RTO) and acceptable data loss measured in time (RPO)
MUST be defined as requirements and tested. Report missed targets as defects.
Exercise outages, partial failures and corruption. Verify atomic handling of
in-flight work and data integrity.

Regularly test backup restoration. For high availability test automatic and
manual failover and failback without user disruption or data loss. Ensure
on-call staff can follow recovery instructions under pressure.

## Installation and compatibility testing

Test clean installs at minimum, recommended and realistic configurations.
Validate prerequisites, diagnostics, resource variations and non-default
options. Exercise upgrades from earlier versions preserving data and settings,
and verify clean removal. Test every supported environment combination,
automating across platforms, browsers, operating systems and devices where
practical.
