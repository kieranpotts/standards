# TS-22: Webhooks

<!--
Compact version of TS-22 for AI agents.

Apply when building, integrating, testing, or managing webhook producers and
consumers. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not invent producer contracts, signing formats, or delivery guarantees. Flag
ambiguous key formats, versions, and timeout policies for clarification.

Source: https://kieranpotts.com/standards/022
-->

Webhooks deliver event notifications over HTTP alongside a service API. Apply
TS-21 where compatible with the webhook contract.

## Definitions

A producer broadcasts events to subscribed consumers. For delivery, the
producer is the HTTP client and the consumer hosts the receiving server. A
service can perform both roles.

## Consumers

Separate private webhook routes from ordinary API routes (REQUIRED). Prefer
`/_webhooks/{party}/{namespace}/v{version}/{event_type}`. The producer name is
required. Namespace, version, and event type are optional. Use separate routes
for concurrent schema versions. If schemas lack versions, prefer the producer
API major or define local labels.

Honor producer response requirements. Otherwise assume a ten-second timeout if
unspecified, queue verified messages for asynchronous processing, and promptly
acknowledge with 202. Use 400 for invalid requests, 401 for authentication
failure, 403 for authorization failure, 404 for missing endpoints, 429 for
overload, and 500 for server failures.

## Producers

Prefer Standard Webhooks. Delivery MUST use HTTPS POST with producer-controlled
`Webhook-ID`, `Webhook-Timestamp`, and `Webhook-Signature` headers, without
consumer overrides. Keep the message ID (preferably UUID) stable across
retries. Refresh integer Unix seconds for each delivery attempt. IDs and header
timestamps MUST contain no periods.

Keep payloads entirely in the body. Prefer `application/json` under 20 KB.
Standard Webhooks requires `type`, immutable ISO 8601 occurrence `timestamp`,
and nonempty object `data` with a defined schema per type. Choose meaningful
dot-separated event names and weigh thin references against full snapshots.
Optional metadata covers events and resources only. Optional links require a
nonempty array of conforming objects. Apply minification consistently.

Prefer incremental schema versions via `Webhook-Version` or use a payload
version. Favor additive changes and transform canonical events at delivery.
Versions MUST be stable with transition and deprecation windows, migration
guides, and changelogs.

Verify authenticity and integrity before processing. Sign ID, delivery
timestamp, and exact transmitted body joined by periods. Verify raw bytes
before parsing. Prefer HMAC-SHA256 by default and consider Ed25519 alone for
high-security cases. Identify supported Base64 signatures by `v1,` or `v1a,`
respectively. Separate concurrent signatures with spaces for rotation. TS-22
gives inconsistent instructions for `whsec_`, `whsk_`, and `whpk_` as key
versus signature prefixes. Clarify before implementation.

Consumers manage tokens. Producers manage asymmetric pairs and normally
generate symmetric secrets. Use secure randomness, 24–64 bytes per symmetric
key, unique per endpoint. The security requirements mandate unique Ed25519 keys
per customer and prohibit reuse across customers, contradicting the earlier
shared-pair option.

Automate invalidation and rotation. Provide secure shared-secret retrieval and
rotation requests. Never expose secrets in logs or errors. Immediately replace
compromised keys and stop signing with them, including retries. Offer static
IPs for supplementary allow-listing only.

Consumers MUST verify each signature and log failures as potential incidents.
Prefer maintained libraries and constant-time symmetric comparisons.
Synchronize producer clocks (REQUIRED) and preferably consumer clocks. Reject
timestamps outside tolerance (typically five minutes) and duplicate IDs. Retain
ID logs longer than tolerance. Rate-limit requests.

Prefer 15–30 second delivery timeouts. Never batch deliveries or follow
redirects. Consumers MUST update moved URLs. Accept 2xx. Retry 5xx with
throttling for overload. Pause on 429 or timeout. Disable recurring 410
endpoints and treat 404 similarly with notification. Log other 4xx responses
and handle like 5xx.

Retry over several days with configurable exponential backoff and optional
jitter. Consider Retry-After. Notify through another channel on exhaustion and
disable persistent failures pending intervention.

Keep polling viable. Delivery MUST default off and require explicit event and
version selection. Offer subscription APIs for URLs, retry policy, limits,
signatures, rotation, expiry, and payload detail. Fan-out requires independent
endpoint configuration. Offer queryable history including dead letters, failure
reasons, alerts, retries, and replay (e.g. 30 days).

Validate that endpoints are public Internet addresses (REQUIRED). Prefer
challenge-response, ownership verification, and automated health checks.
Document formats and examples per event, consider AsyncAPI, and provide
test-message endpoints (REQUIRED). Optional SDKs SHOULD simplify signature
verification.
