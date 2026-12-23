# TS-56: JSON Web Tokens (JWTs)

<!--
Compact version of TS-56 for AI agents.

Apply when designing or reviewing JWT claims, lifetimes, and renewal. Consult
the full standard for details, examples, and exceptions. The full standard
takes precedence over this summary.

Do not invent scopes, token lifetimes, or tenant boundaries. Flag unclear
revocation and session requirements for clarification.

Source: https://kieranpotts.com/standards/056
-->

A JSON Web Token (JWT) carries claims about a subject. Keep enough information
for authentication and authorization while minimizing disclosure on every
request.

## Statelessness

JWTs MUST support authentication and authorization without database or external
authentication service lookups. Local validation reduces latency and simplifies
scaling. Reconsider JWTs when session tracking or complex state is required.

## Secrets and PII

Payloads MUST NOT contain secrets or personally identifiable information.
Base64 encoding is readable. Transport MUST be secure even on private networks.

## Token size

Issuers MUST keep tokens as small as possible. Exclude redundant and
unnecessary data even when encrypted or harmless to reduce bandwidth and
exposure.

## Claims

Prefer standard claims for interoperability. Use `iss` for issuer, `sub` for
subject, `aud` for intended recipients, `exp` for expiry, and `iat` for
issuance. Never accept a token before `nbf`. A unique `jti` can support replay
prevention and revocation.

## Roles and permissions

Favor specific scopes such as `read:posts` over broad roles. Account for
inherited permissions where roles or groups form hierarchies.

## Token lifetime

Every token MUST define `exp`. Balance the exposure window against login
frequency according to the domain and security requirements.

## Refresh strategy

Longer-lived refresh tokens can obtain replacement access tokens without
another login. Designers SHOULD weigh their lifetime carefully. Decide which
claims persist and how refresh tokens can be revoked.

## Other considerations

JWTs MUST be signed. TS-56 favors algorithms such as RS256 or ES256. Token
encryption is OPTIONAL and may help with insecure client storage. Manage
encryption keys securely. Consider tenant or organization identifiers for
isolation and device or session identifiers for narrower context, subject to
the payload restrictions.
