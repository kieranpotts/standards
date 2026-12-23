# TS-57: Logging, Monitoring, Observability

<!--
Compact version of TS-57 for AI agents.

Apply when instrumenting services, designing dashboards and alerts, or
investigating incidents. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not assume payloads are safe to log or invent alert thresholds. Flag missing
service objectives and unclear ownership for clarification.

Source: https://kieranpotts.com/standards/057
-->

Visibility combines logging, monitoring, and observability. A useful setup lets
engineers infer internal state and ask new questions from existing telemetry.

## Logging

Runtime errors MUST be logged. Identify the operation, failure, and next
action. Logs MUST exclude PII, private and protected data, credentials, tokens,
session IDs, payment details, and user content. Libraries SHOULD favor safe
identifiers and metadata over payloads.

Every entry MUST have a consequence-based level. Map library levels to these
five. Always record `ERROR` for visible failures needing intervention, `WARN`
for serious surprises recoverable without loss, and `INFO` for significant
events such as failover. Only the authoritative component SHOULD emit that
`INFO` event.

Use `DEBUG` for diagnostic detail. Production MAY enable it but MUST allow
disabling without code changes. `TRACE` records normal steps and defaults off
in production. Expected conditions such as bad input and routine retries SHOULD
NOT exceed `DEBUG`.

The handler SHOULD log a failure once. Propagating code SHOULD NOT log it
again. Applications SHOULD rate-limit recurring messages, preferably via
library support. Record the first and report suppressed counts. Disabled
logging SHOULD NOT incur expensive formatting or computation. Level guards MUST
contain logging alone.

## Monitoring

SaaS applications MUST monitor uptime. Distributed services MUST be monitored
individually, separately from the overall user interface.

## Alerting

Alerting is REQUIRED in production and RECOMMENDED in pre-production. Teams
SHOULD track on-call health by engineer, rotation, time of day, actionability,
resolution time, and self-resolving pages. Teams SHOULD repair unhealthy
rotations ahead of product work. Tune noisy alerts, address recurring causes,
and adjust shift length or staffing.

## Metrics

Teams MUST gather metrics for change success, planning, reliability, and usage.
Teams MUST track and monitor key measures such as transaction latency.
Customer-facing applications MUST integrate front-end analytics.

## Observability strategy

Design for engineers under pressure. Service teams own their views and MUST
directly control dashboards, alerts, and metrics. A central team MAY manage the
platform but MUST NOT gate these changes.

Dashboards SHOULD use consistent, easy-to-scan layouts and linked drill-downs
in both directions. Start with a default overview linked from team channels
that flags any problem. Subsystem dashboards should show rejections,
bottlenecks, strain, and outcomes, then link to logs and individual traces.
Split metrics by outcome.

Each significant operation SHOULD emit one completion event even on error or
panic. Use deferred cleanup and record name, duration, outcome, and safe
resource IDs. Event logs SHOULD share metric labels. Exemplars MAY link chart
points to traces. Services SHOULD trace every external API call and database
query, including duration and query where practical. Separate connection wait
from execution.

Test hypotheses across layers with inexpensive observations that eliminate the
most possibilities. When deduction becomes disproportionately costly, compare
failure rates and distributions and invest in resilience. Investigate recurring
or unabsorbed failures. Teams SHOULD run regular game days, observe
participants diagnosing faults with little context, and refine the tools
together.
