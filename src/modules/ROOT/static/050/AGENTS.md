# TS-50: Cloud Economics

<!--
Compact version of TS-50 for AI agents.

Apply when estimating, comparing, or reviewing cloud deployment costs. Consult
the full standard for details, examples, and exceptions. The full standard
takes precedence over this summary.

Do not invent usage, prices, revenue, or availability targets. Flag missing
measurements and conflicting requirements for clarification.

Source: https://kieranpotts.com/standards/050
-->

Estimate normal spend and exposure to surges. Justify availability, latency,
and retention thresholds by comparing their value with their cost before
choosing infrastructure.

## Auto-scaling surge costs

Small unit charges multiply quickly across users, quotas, and operations. Cap
concurrency or instances, disclose availability limits, and prioritize paying
users. Establish revenue that scales with usage before enabling autoscaling.
Caps MUST respect specified availability. Escalate incompatible targets as
requirements conflicts.

Tier, archive, or delete aging data. Cache frequent reads and compress stored
and transmitted data where possible. Control production log volume dynamically,
sample traces, and prepare for denial-of-service traffic.

## Dedicated servers vs cloud-native architectures

Cloud capacity premiums may pay off for unpredictable bursts separated by idle
periods. For steady traffic, compare dedicated hosting, including patching,
replication, protection, and staffing. Sustained utilization above roughly 5%
can favor dedicated hardware over serverless compute. Treat this as a
heuristic.

Teams SHOULD consider vertical scaling first. Scaling up before scaling out is
RECOMMENDED. Fewer large nodes usually reduce coordination costs. A primary and
backup in separate regions or datacenters are RECOMMENDED. Consider two per
site for higher redundancy. Hardware SHOULD come from different batches,
ideally different models or vendors, especially for storage.

## Cost review

Organizations SHOULD review spend on a fixed schedule, typically quarterly.
Monthly is RECOMMENDED if spend outpaces business growth. Reviews SHOULD
attribute spend, track unit costs alongside totals, and compare against the
previous period, budget, and alternative deployment models. Spend MUST be
attributable to the responsible service, feature, environment, or customer
segment. Design accounts and tags accordingly at provisioning.

Investigate benchmark breaches. Teams SHOULD exhaust configuration fixes first,
then reassess technology if costs remain disproportionate. Build-versus-buy
comparisons MUST include total ownership costs, including development, ongoing
operations, and displaced product work.

Before committing, teams MUST validate projections with representative
production workloads and MUST measure uncertain billing dimensions such as
requests, operations, or bytes scanned. A service whose pricing fits the access
pattern may solve the problem within the existing architecture.
