# TS-57: Logging, Monitoring, Observability

<!-- 📝 DRAFT -->

<!--
Compact version of TS-57 for AI agents.

Apply when instrumenting services, designing dashboards and alerts, or
investigating incidents. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT assume payloads are safe to log or invent alert thresholds. You
SHOULD flag missing service objectives and unclear ownership for clarification.

Source: https://kieranpotts.com/standards/057
-->

Visibility combines logging, monitoring, and observability.

A useful setup lets engineers infer internal state, and ask new questions from
existing telemetry.

## Logging

Runtime errors MUST be logged.

A log entry SHOULD identify the operation, the failure, and the next action.

Logs MUST exclude PII (personally identifiable information), private and
protected data, credentials, tokens, session IDs, payment details, and user
content.

Libraries SHOULD favor safe identifiers and metadata over payloads.

Every log entry MUST have a consequence-based level.

Teams SHOULD map library levels to these five: `ERROR`, `WARN`, `INFO`,
`DEBUG`, and `TRACE`.

`ERROR` SHOULD be recorded for visible failures that need intervention.

`WARN` SHOULD be recorded for serious surprises that are recoverable without
loss.

`INFO` SHOULD be recorded for significant events, such as failover.

Only the authoritative component SHOULD emit such an `INFO` event.

`DEBUG` SHOULD be used for diagnostic detail.

Production MAY enable `DEBUG`.

Production MUST allow disabling it without code changes.

`TRACE` records normal steps.

`TRACE` records normal steps, and SHOULD default to off in production.

Expected conditions, such as bad input and routine retries, SHOULD NOT be
logged above `DEBUG`.

The handler SHOULD log a failure once.

Code that propagates a failure SHOULD NOT log it again.

Applications SHOULD rate-limit recurring messages, preferably via library
support.

Rate-limited logging SHOULD record the first message and report the suppressed
counts.

Disabled logging SHOULD NOT incur expensive formatting or computation.

Level guards MUST contain logging alone.

## Monitoring

SaaS applications MUST monitor uptime.

Distributed services MUST be monitored individually, separately from the
overall user interface.

## Alerting

Alerting is REQUIRED in production.

Alerting is RECOMMENDED in pre-production.

Teams SHOULD track on-call health by engineer, rotation, time of day,
actionability, resolution time, and self-resolving pages.

Teams SHOULD repair unhealthy rotations ahead of product work.

Teams SHOULD tune noisy alerts, address recurring causes, and adjust shift
length or staffing.

## Metrics

Teams MUST gather metrics for change success, planning, reliability, and usage.

Teams MUST track and monitor key measures, such as transaction latency.

Customer-facing applications MUST integrate front-end analytics.

## Observability strategy

Observability SHOULD be designed for engineers who are under pressure.

Service teams own their views.

Service teams own their views, and MUST directly control dashboards, alerts, and
metrics.

A central team MAY manage the platform.

A central team MUST NOT gate these changes.

Dashboards SHOULD use consistent, easy-to-scan layouts, with linked drill-downs
in both directions.

Teams SHOULD start with a default overview, linked from team channels, that
flags any problem.

Subsystem dashboards SHOULD show rejections, bottlenecks, strain, and
outcomes, and then link to logs and individual traces.

Metrics SHOULD be split by outcome.

Each significant operation SHOULD emit one completion event, even on error or
panic.

Operations SHOULD use deferred cleanup, and record the name, duration, outcome,
and safe resource IDs.

Event logs SHOULD share metric labels.

Exemplars MAY link chart points to traces.

Services SHOULD trace every external API call and database query, including the
duration, and the query where practical.

Traces SHOULD separate connection wait from execution.

Teams SHOULD test hypotheses across layers, with inexpensive observations that
eliminate the most possibilities.

When deduction becomes disproportionately costly, teams SHOULD compare failure
rates and distributions, and invest in resilience.

Teams SHOULD investigate recurring or unabsorbed failures.

Teams SHOULD run regular game days, observe participants diagnosing faults with
little context, and refine the tools together.
