# TS-53: Privacy and Data Protection

<!--
Compact version of TS-53 for AI agents.

Apply when designing or reviewing personal data processing, retention, and
erasure. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not assume data is anonymous or invent retention periods or grounds for
exceptions. Flag unclear obligations for clarification.

Source: https://kieranpotts.com/standards/053
-->

Privacy protection covers the entire data lifecycle, including derived copies,
operational records, and recovery systems.

## Privacy by design

Every system and change MUST incorporate privacy from design onward. Maximum
protection MUST be the default. Allow explicit opt-in to reductions. Anticipate
breaches, secure data end to end, pursue privacy alongside other objectives,
explain processing and storage, enable independent verification, and make user
controls easy to manage.

## Personally identifiable information (PII)

PII identifies individuals directly or in combination. Consider names, contact
and government identifiers, financial details including expired cards, birth
dates with postcodes, or IPs linked to timestamps and user agents.

PII MUST remain in production databases and their backups. Non-production MUST
use synthetic replacements. TS-53 alternatively permits hashes only under its
strong cipher and secret-handling conditions. Clarify the method before relying
on that exception. Teams SHOULD label ambiguous synthetic records and automate
detection and prevention of misplaced PII.

## Data retention

Data applications MUST document a design policy with per-type periods,
automatic deletion conditions, and categories eligible for indefinite
retention, including technical logs and monitoring. Data MUST NOT outlive a
specific business or user need. Resolve any tension with indefinite retention
before setting a schedule.

Applications MUST automate deletion and minimize production disruption. Teams
MUST document and regularly run a manual search and deletion procedure to
verify automation. Consider caches, backups, replicas, and failovers according
to synchronization.

Deletion events MUST have accessible, searchable audit logs. Record timing,
initiator, affected types and counts, and errors. Errors SHOULD also go to a
separate error log.

## Data redaction

Applications holding PII MUST support requests and automated erasure. Respond
promptly (TS-53 cites typically 30 days under GDPR). Identify and remove
personal data across primary stores, snapshots, backups, caches, replicas,
failovers, logs, and audit trails. Records needed for legitimate legal or
business purposes MAY remain and MAY be anonymized or pseudonymized. Confirm
the basis for retention.

Plan and test redaction to protect availability and performance and prevent
restoration of erased records. Audit events MUST include receipt time,
initiator, affected data, completion, and errors or exceptions. Retain these
logs for the applicable claims limitation period (TS-53 gives a typical range
of three to six years).

## Logging and monitoring data

Logs and monitoring SHOULD use storage separate from primary state and
sessions. PII MUST NOT enter log output.
