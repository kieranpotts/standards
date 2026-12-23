# TS-22: Webhooks

<!-- 📝 DRAFT -->

<!--
Compact version of TS-22 for AI agents.

Apply when building, integrating, testing, or managing webhook producers and
consumers. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent producer contracts, signing formats, or delivery guarantees.
You SHOULD flag ambiguous key formats, versions, and timeout policies for
clarification.

Source: https://kieranpotts.com/standards/022
-->

Webhooks deliver event notifications over HTTP, alongside a service API.

TS-21 (HTTP APIs) SHOULD apply where it is compatible with the webhook
contract.

## Definitions

A producer broadcasts events to subscribed consumers.

For delivery, the producer is the HTTP client, and the consumer hosts the
receiving server.

A service can perform both roles.

## Consumers

Private webhook routes MUST be separate from ordinary API routes.

The recommended route form is
`/_webhooks/{party}/{namespace}/v{version}/{event_type}`.

The producer name is required in the route. The namespace, version, and event
type are optional.

Concurrent schema versions SHOULD use separate routes.

If schemas lack versions, consumers SHOULD use the producer API's major
version, or define local labels.

Consumers SHOULD honor the producer's response requirements.

Otherwise, a consumer SHOULD assume a ten-second timeout if none is specified,
queue verified messages for asynchronous processing, and promptly acknowledge
with 202.

Consumers SHOULD use 400 for invalid requests, 401 for authentication failure,
403 for authorization failure, 404 for missing endpoints, 429 for overload, and
500 for server failures.

## Producers

Standard Webhooks (a public webhook specification) is RECOMMENDED.

Delivery MUST use HTTPS POST.

Producers MUST control the `Webhook-ID`, `Webhook-Timestamp`, and
`Webhook-Signature` headers, without consumer overrides.

The message ID, preferably a UUID, SHOULD stay stable across retries.

The timestamp, in integer Unix seconds, SHOULD be refreshed for each delivery
attempt.

IDs and header timestamps MUST contain no periods.

Payloads SHOULD be kept entirely in the body.

`application/json` under 20 KB is RECOMMENDED.

Standard Webhooks requires a `type`, an immutable ISO 8601 occurrence
`timestamp`, and a nonempty object `data` with a defined schema per type.

Event names SHOULD be meaningful and dot-separated.

Producers SHOULD weigh thin references against full snapshots.

Optional metadata covers events and resources only.

Optional links require a nonempty array of conforming objects.

Minification SHOULD be applied consistently.

Incremental schema versions via `Webhook-Version`, or a payload version, are
RECOMMENDED.

Producers SHOULD favor additive changes, and transform canonical events at
delivery.

Versions MUST be stable, with transition and deprecation windows, migration
guides, and changelogs.

Consumers MUST verify authenticity and integrity before processing.

The signed content SHOULD be the ID, the delivery timestamp, and the exact
transmitted body, joined by periods.

Consumers SHOULD verify the raw bytes before parsing.

HMAC-SHA256 is RECOMMENDED by default.

Ed25519 alone MAY be considered for high-security cases.

Supported Base64 signatures SHOULD be identified by the prefix `v1,` for
HMAC-SHA256 and `v1a,` for Ed25519.

Concurrent signatures SHOULD be separated by spaces, to support rotation.

TS-22 gives inconsistent instructions for the `whsec_`, `whsk_`.

`whpk_` prefixes, as key prefixes versus signature prefixes. Implementers SHOULD
clarify this before implementation.

Consumers manage tokens.

Producers manage asymmetric key pairs, and normally generate symmetric
secrets.

Secrets SHOULD use secure randomness, 24–64 bytes per symmetric key, and be
unique per endpoint.

The standard's security requirements mandate unique Ed25519 keys per customer
and prohibit reuse across customers. That contradicts its earlier option of a
shared key pair.

Teams SHOULD automate invalidation and rotation.

Producers SHOULD provide secure shared-secret retrieval and rotation requests.

Secrets MUST NOT be exposed in logs or errors.

A compromised key MUST be replaced immediately.

Signing with it MUST stop, including for retries.

Producers MAY offer static IPs, for supplementary allow-listing only.

Consumers MUST verify each signature.

Consumers SHOULD log failures as potential incidents.

Maintained libraries and constant-time symmetric comparisons are RECOMMENDED.

Producer clocks MUST be synchronized.

Consumer clocks SHOULD be synchronized.

Consumers SHOULD reject timestamps outside a tolerance, typically five
minutes, and reject duplicate IDs.

Consumers SHOULD retain ID logs for longer than the tolerance.

Consumers SHOULD rate-limit requests.

Delivery timeouts of 15–30 seconds are RECOMMENDED.

Producers MUST NOT batch deliveries or follow redirects.

Consumers MUST update moved URLs.

Producers SHOULD accept 2xx as success.

Producers SHOULD retry 5xx, with throttling for overload.

Producers SHOULD pause on 429 or a timeout.

Producers SHOULD disable endpoints that recurrently return 410, and treat 404
similarly, with notification.

Producers SHOULD log other 4xx responses, and handle them like 5xx.

Producers SHOULD retry over several days, with configurable exponential
backoff and optional jitter.

Producers SHOULD consider `Retry-After`.

On exhaustion, producers SHOULD notify through another channel, and disable
persistently failing endpoints pending intervention.

Polling SHOULD remain viable.

Delivery MUST default to off.

Delivery MUST require explicit event and version selection.

Producers SHOULD offer subscription APIs for URLs, retry policy, limits,
signatures, rotation, expiry, and payload detail.

Fan-out SHOULD allow independent endpoint configuration.

Producers SHOULD offer queryable history, including dead letters, failure
reasons, alerts, retries, and replay, for example for 30 days.

Producers MUST validate that endpoints are public Internet addresses.

Challenge-response, ownership verification.

Automated health checks are RECOMMENDED.

Producers SHOULD document formats and examples per event.

Producers MAY consider AsyncAPI.

Producers MUST provide test-message endpoints.

Optional SDKs SHOULD simplify signature verification.
