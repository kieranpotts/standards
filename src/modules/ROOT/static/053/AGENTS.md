# TS-53: Privacy and Data Protection

<!-- 📝 DRAFT -->

<!--
Compact version of TS-53 for AI agents.

Apply when designing or reviewing personal data processing, retention, and
erasure. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT assume data is anonymous or invent retention periods or grounds for
exceptions. You SHOULD flag unclear obligations for clarification.

Source: https://kieranpotts.com/standards/053
-->

Privacy protection covers the entire data lifecycle, including derived copies,
operational records, and recovery systems.

## Privacy by design

Every system and change MUST incorporate privacy from design onward.

Maximum protection MUST be the default.

Systems SHOULD allow explicit opt-in to reductions in protection.

Teams SHOULD anticipate breaches, secure data end to end, pursue privacy
alongside other objectives, explain processing and storage, enable independent
verification, and make user controls easy to manage.

## Personally identifiable information (PII)

PII identifies individuals directly or in combination.

Examples include names, contact and government identifiers, financial details
including expired cards, birth dates with postcodes, and IPs linked to
timestamps and user agents.

PII MUST remain in production databases and their backups.

Non-production environments MUST use synthetic replacements.

TS-53 alternatively permits hashes, only under its strong cipher and
secret-handling conditions.

Teams SHOULD clarify the method before relying on that exception.

Teams SHOULD label ambiguous synthetic records.

Teams SHOULD automate detection and prevention of misplaced PII.

## Data retention

Applications that hold data MUST document a design policy with per-type
periods, automatic deletion conditions, and categories eligible for indefinite
retention, including technical logs and monitoring.

Data MUST NOT outlive a specific business or user need.

Teams SHOULD resolve any tension with indefinite retention before setting a
schedule.

Applications MUST automate deletion and minimize production disruption.

Teams MUST document, and regularly run, a manual search and deletion
procedure, to verify the automation.

Teams SHOULD consider caches, backups, replicas, and failovers according to
synchronization.

Deletion events MUST have accessible, searchable audit logs.

Audit logs SHOULD record the timing, initiator, affected types and counts, and
errors.

Errors SHOULD also go to a separate error log.

## Data redaction

Applications that hold PII MUST support requests for erasure, and automated
erasure.

Applications MUST respond promptly. TS-53 cites a typical 30 days under GDPR.

Teams MUST identify and remove personal data across primary stores, snapshots,
backups, caches, replicas, failovers, logs, and audit trails.

Records needed for legitimate legal or business purposes MAY remain.

Records needed for legitimate legal or business purposes MAY be anonymized or
pseudonymized.

Teams SHOULD confirm the basis for retention.

Redaction SHOULD be planned and tested, to protect availability and
performance, and to prevent restoration of erased records.

Audit events MUST include the receipt time, initiator, affected data,
completion, and errors or exceptions.

These logs MUST be retained for the applicable claims limitation period.
TS-53 gives a typical range of three to six years.

## Logging and monitoring data

Logs and monitoring SHOULD use storage separate from primary state and
sessions.

PII MUST NOT enter log output.
