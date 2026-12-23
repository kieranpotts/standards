# TS-45: Data Migrations

<!-- 📝 DRAFT -->

<!--
Compact version of TS-45 for AI agents.

Apply when planning, implementing, validating, or reversing changes to live data
and its representation. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent field mappings, maintenance windows, or approval authority.
You SHOULD flag missing or ambiguous integrity, availability, and recovery
requirements for clarification.

Source: https://kieranpotts.com/standards/045
-->

A migration transforms and copies data.

Switch-over directs live reads or writes to the new representation.

Teams SHOULD keep migration and switch-over independent, so that traffic
changes can be rehearsed, deferred, or reversed without repeating the
migration.

## Overview

Live data changes continuously, and cannot be rebuilt from code.

Migrations SHOULD preserve constraints, and meet contractual and regulatory
obligations, throughout.

Teams SHOULD plan two phases with successful validation between them, across
relational and non-relational systems.

## Types of data migration

Teams SHOULD distinguish schema changes, system replacements, storage or
platform moves, and format conversions.

Format changes SHOULD be treated like schema changes.

During planning, teams SHOULD choose and justify a big-bang, phased, or
zero-downtime cutover against the availability requirements.

## Principles

Migrations SHOULD prioritize integrity.

Steps SHOULD be reversible and idempotent, based on source data and current
target state.

The source SHOULD stay intact and writable through stabilization wherever
possible.

Failures SHOULD be isolated by tenant, shard, batch, or feature flag.

Migration logic MUST be testable apart from production traffic, and
independently observable.

## Planning

Before coding, teams SHOULD write and review a plan alongside the code.

The plan MUST inventory volume, growth, distribution, anomalies, schema and
application constraints, dependencies, and expected loads on both sides.

Every field, record.

Relationship MUST have a defined destination or disposition.

The plan SHOULD specify dropped and derived data, coercion failures, encoding,
collation, timezones, identity, and orphan handling.

The plan MUST estimate duration and resource cost on representative data and
production-class hardware.

If the move exceeds the available window, it MUST be phased or zero-downtime.

The plan SHOULD document failure detection, recovery costs, and decision owners
per step.

Cutover MUST be able to run independently on an already populated target.

The plan SHOULD detail the routing order, flags, validation gates, rollback
triggers and authority, and stakeholder communications.

## Strategies

Teams SHOULD prefer the simplest viable approach.

Big-bang migration SHOULD be reserved for cases where the downtime is
affordable. It quiesces, migrates, validates, and switches.

Phased moves require partition tracking and routing, but allow isolated
reversals.

For uninterrupted service, teams SHOULD expand alongside the authoritative
source and dual-write.

Additional target writes MUST NOT block or fail requests.

Teams SHOULD reconcile idempotent background backfills with live writes,
verify, ramp reads while writing to both, and then switch writes.

Rollback becomes costlier once the source stops receiving updates.

The zero-downtime strategy allows removal of the source, or a read-only
fallback.

The principles and best practices favor keeping the source writable through the
soak period.

Teams SHOULD clarify this before relying on reversal.

## Schema changes

Schema migrations MUST be reversible, deployable without downtime, and
backward compatible.

A schema change SHOULD expand, backfill, switch reads under dual writes, stop
old writes, and contract after stabilization.

Expansion and contraction MUST NOT be combined in one deployment.

Online changes SHOULD be isolated as well.

Applications MUST tolerate every possible intermediate schema, including
missing or empty additions, coexistence, and removed old elements.

Teams SHOULD aim for compatibility one change in either direction.

If forward compatibility fails, teams MUST plan explicitly, and enforce
expansion before application deployment and contraction afterward.

Ordered, timestamped scripts with paired reversals are RECOMMENDED.

For irreversible changes, reverse scripts MUST warn and do nothing.

Merged migrations MUST remain unchanged.

Corrections SHOULD be made via new migrations.

Migrations MUST NOT hard-code environment details.

Cluster defaults are RECOMMENDED, with column-specific collation only when
necessary.

Application logic is RECOMMENDED over triggers.

Visible table-creation failures are RECOMMENDED over `IF NOT EXISTS`, which can
mask drift.

## Execution and cutover

Operators MUST be able to pause, resume, and throttle the migration without its
author.

Rates SHOULD be limited to protect production, preferably adjustable live.

Reruns MUST resume without losing pending work or repeating completed work.

Migrations SHOULD use small, source-keyed batches.

Migrations SHOULD log every batch, error, and retry with record context.

Teams SHOULD stage and validate read and write switches separately.

Teams SHOULD define a soak period before decommissioning.

Teams SHOULD rehearse the actual runbook, flags, and gates outside production.

Teams SHOULD communicate timing, impact, validation, and stop criteria to
affected teams.

## Validation

Teams MUST NOT switch before validation has passed.

Validation MUST include at least one correctness check.

Teams SHOULD combine counts with checksums, record comparisons, referential
checks, independent reconciliation, or write replay.

Teams SHOULD verify completeness in both directions, transformed fields,
constraints, and acknowledged writes through a known point, with bounded lag.

Samples SHOULD be stratified across keys and anomalies.

Teams SHOULD record the sample design and residual risk.

Teams SHOULD continuously compare during backfill and dual writes.

Teams SHOULD cite reproducible, timestamped validation runs by ID.

## Rollback and recovery

Rerouting to a current source is RECOMMENDED over restoring data.

Before modifying or destroying source data, teams MUST take a backup and verify
restoration.

Point-in-time recovery on both sides is RECOMMENDED for time-sensitive moves.

Teams SHOULD specify the criteria for rollback versus forward repair.

Irreversible steps MUST be planned explicitly, gated on all prior validations,
approved only with acceptable repair costs, and audited with the approver and
reasoning.

## Testing

Teams MUST test the migration itself before production.

Tests SHOULD use representative production copies and matching infrastructure.

Tests SHOULD exercise boundary transformations, partial targets, replay,
interruption, connectivity loss, partial writes, and contention.

Teams SHOULD dry-run phased and big-bang moves through validation.

Teams SHOULD shadow dual writes under real load, to expose ordering and retry
faults.

## Observability

Migration telemetry SHOULD be exposed separately to operators.

Teams SHOULD track progress, baseline throughput, transient and terminal
errors, lag, divergence, and resource contention.

Teams SHOULD alert on stalls, rising errors or divergence, excessive lag, and
contention.

Teams SHOULD block cutover or throttle, as appropriate.

Teams SHOULD preserve timestamped batch outcomes and operator actions with the
plan.

## Risk, security, and privacy

Data SHOULD be classified first.

Transfers SHOULD be encrypted.

The target SHOULD require encryption at rest at least equal to the source.

The plan SHOULD flag any downgrade.

Dedicated, audited, temporary, least-privilege credentials are RECOMMENDED.

Plaintext operator access SHOULD be avoided.

Unavoidable access SHOULD be reviewed.

Plans for personal data MUST address lawful basis, purpose, transfer
arrangements, minimization, and subject rights.

Required cross-border mechanisms MUST be established before moving data.

Expired records SHOULD be retired.

Backups SHOULD be protected equivalently, and removed after the soak period,
unless retained as production backups.

## Best practices and anti-patterns

Migration, cutover.

Retirement SHOULD be kept separate.

Teams SHOULD NOT accept count-only validation or untested restores.

Teams SHOULD rehearse the cutover, and keep operators in control.
