# TS-45: Data Migrations

<!--
Compact version of TS-45 for AI agents.

Apply when planning, implementing, validating, or reversing changes to live data
and its representation. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not invent field mappings, maintenance windows, or approval authority. Flag
missing or ambiguous integrity, availability, and recovery requirements for
clarification.

Source: https://kieranpotts.com/standards/045
-->

A migration transforms and copies data. Switch-over directs live reads or writes
to the new representation. Keep them independent so traffic changes can be
rehearsed, deferred or reversed without repeating the migration.

## Overview

Live data changes continuously and cannot be rebuilt from code. Preserve
constraints and meet contractual and regulatory obligations throughout. Plan two
phases with successful validation between them, across relational and
non-relational systems.

## Types of data migration

Distinguish schema changes, system replacements, storage or platform moves and
format conversions. Treat format changes like schema changes. Choose and justify
big-bang, phased or zero-downtime cutover against availability requirements
during planning.

## Principles

Prioritize integrity. Prefer reversible, idempotent steps based on source data
and current target state. Preserve the intact, writable source through
stabilization wherever possible. Isolate failures by tenant, shard, batch or
feature flag. Migration logic MUST be testable apart from production traffic and
independently observable.

## Planning

Before coding, write and review a plan alongside the code. Inventory volume,
growth, distribution, anomalies, schema and application constraints,
dependencies and expected loads on both sides (REQUIRED).

Every field, record and relationship MUST have a defined destination or
disposition. Specify dropped and derived data, coercion failures, encoding,
collation, timezones, identity and orphan handling. Estimate duration and
resource cost on representative data and production-class hardware (REQUIRED).
If the move exceeds the window, it MUST be phased or zero-downtime.

Document failure detection, recovery costs and decision owners per step. Cutover
MUST run independently on an already populated target. Detail routing order,
flags, validation gates, rollback triggers and authority, and stakeholder
communications.

## Strategies

Prefer the simplest viable approach. Reserve big-bang for affordable downtime.
Quiesce, migrate, validate and switch. Phased moves require partition tracking
and routing but allow isolated reversals.

For uninterrupted service, expand alongside the authoritative source and
dual-write. Additional target writes MUST NOT block or fail requests. Reconcile
idempotent background backfills with live writes, verify, ramp reads while
writing both, then switch writes. Rollback becomes costlier once the source
stops receiving updates. The zero-downtime strategy allows removal or a
read-only fallback. The principles and best practices favor keeping the source
writable through soak. Clarify this before relying on reversal.

## Schema changes

Schema migrations MUST be reversible, deployable without downtime and backward
compatible. Expand, backfill, switch reads under dual writes, stop old writes
and contract after stabilization. Never combine expansion and contraction in one
deployment. Isolate online changes too.

Applications MUST tolerate every possible intermediate schema, including missing
or empty additions, coexistence and removed old elements. Aim for compatibility
one change either way. If forward compatibility fails, explicitly plan and
enforce expansion before application deployment and contraction afterward.

Prefer ordered timestamped scripts with paired reversals. For irreversible
changes, reverse scripts MUST warn and do nothing. Merged migrations MUST remain
unchanged. Correct via new migrations. Never hard-code environment details.
Prefer cluster defaults, column-specific collation only when necessary,
application logic over triggers and visible table-creation failures over
`IF NOT EXISTS` masking drift.

## Execution and cutover

Operators MUST be able to pause, resume and throttle without the author. Limit
rates to protect production, preferably adjustable live. Reruns MUST resume
without losing pending or repeating completed work. Use small source-keyed
batches. Log every batch, error and retry with record context.

Stage and validate read and write switches separately. Define a soak period
before decommissioning. Rehearse the actual runbook, flags and gates outside
production. Communicate timing, impact, validation and stop criteria to affected
teams.

## Validation

Never switch before passing validation. Include at least one correctness check
(REQUIRED). Combine counts with checksums, record comparisons, referential
checks, independent reconciliation or write replay. Verify completeness both
ways, transformed fields, constraints and acknowledged writes through a known
point with bounded lag.

Stratify samples across keys and anomalies. Record sample design and residual
risk. Continuously compare during backfill and dual writes. Cite reproducible
timestamped validation runs by ID.

## Rollback and recovery

Prefer rerouting to a current source over restoring data. Before modifying or
destroying source data, take a backup and verify restoration (REQUIRED). Prefer
point-in-time recovery on both sides for time-sensitive moves.

Specify rollback versus forward repair criteria. Irreversible steps MUST be
planned explicitly, gated on all prior validations, approved only with
acceptable repair costs and audited with approver and reasoning.

## Testing

Test the migration itself before production (REQUIRED). Use representative
production copies and matching infrastructure. Exercise boundary
transformations, partial targets, replay, interruption, connectivity loss,
partial writes and contention. Dry-run phased and big-bang moves through
validation. Shadow dual writes under real load to expose ordering and retry
faults.

## Observability

Expose migration telemetry separately to operators. Track progress, baseline
throughput, transient and terminal errors, lag, divergence and resource
contention. Alert on stalls, rising errors or divergence, excessive lag and
contention. Block cutover or throttle as appropriate. Preserve timestamped batch
outcomes and operator actions with the plan.

## Risk, security, and privacy

Classify data first. Encrypt transfers and require target encryption at least
equal to source at rest. Flag any downgrade in the plan. Prefer dedicated,
audited, temporary least-privilege credentials and avoid plaintext operator
access. Review unavoidable access.

Personal data plans MUST address lawful basis, purpose, transfer arrangements,
minimization and subject rights. Establish required cross-border mechanisms
before moving data. Retire expired records. Protect backups equivalently and
remove after soak unless retained for production backup.

## Best practices and anti-patterns

Keep migration, cutover and retirement separate. Reject count-only validation
and untested restores. Rehearse the cutover and keep operators in control.
