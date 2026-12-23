# TS-50: Cloud Economics

<!-- 📝 DRAFT -->

<!--
Compact version of TS-50 for AI agents.

Apply when estimating, comparing, or reviewing cloud deployment costs. You
SHOULD consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

You MUST NOT invent usage, prices, revenue, or availability targets. You SHOULD
flag missing measurements and conflicting requirements for clarification.

Source: https://kieranpotts.com/standards/050
-->

Teams SHOULD estimate normal spend and exposure to surges.

Teams SHOULD justify availability, latency, and retention thresholds by
comparing their value with their cost, before choosing infrastructure.

## Auto-scaling surge costs

Small unit charges multiply quickly across users, quotas, and operations.

Teams SHOULD cap concurrency or instances, disclose availability limits, and
prioritize paying users.

Teams SHOULD establish revenue that scales with usage before enabling
autoscaling.

Caps MUST respect the specified availability.

Teams SHOULD escalate incompatible targets as requirements conflicts.

Teams SHOULD tier, archive, or delete aging data.

Teams SHOULD cache frequent reads, and compress stored and transmitted data
where possible.

Teams SHOULD control production log volume dynamically, sample traces, and
prepare for denial-of-service traffic.

## Dedicated servers vs cloud-native architectures

Cloud capacity premiums may pay off for unpredictable bursts that are separated
by idle periods.

For steady traffic, teams SHOULD compare dedicated hosting, including patching,
replication, protection, and staffing.

Sustained utilization above roughly 5% can favor dedicated hardware over
serverless compute. This is a heuristic.

Teams SHOULD consider vertical scaling first.

Scaling up before scaling out is RECOMMENDED, because fewer large nodes usually
reduce coordination costs.

A primary and a backup in separate regions or datacenters are RECOMMENDED.

Teams MAY consider two per site for higher redundancy.

Hardware SHOULD come from different batches, ideally different models or
vendors, especially for storage.

## Cost review

Organizations SHOULD review spend on a fixed schedule, typically quarterly.

Monthly review is RECOMMENDED if spend outpaces business growth.

Reviews SHOULD attribute spend, track unit costs alongside totals, and compare
against the previous period, the budget, and alternative deployment models.

Spend MUST be attributable to the responsible service, feature, environment,
or customer segment.

Teams SHOULD design accounts and tags accordingly at provisioning.

Teams SHOULD investigate benchmark breaches.

Teams SHOULD exhaust configuration fixes first, and then reassess technology if
costs remain disproportionate.

Build-versus-buy comparisons MUST include total ownership costs, including
development, ongoing operations, and displaced product work.

Before committing, teams MUST validate projections with representative
production workloads.

Teams MUST measure uncertain billing dimensions, such as requests, operations,
or bytes scanned.

A service whose pricing fits the access pattern may solve the problem within
the existing architecture.
