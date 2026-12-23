# TS-56: JSON Web Tokens (JWTs)

<!-- 📝 DRAFT -->

<!--
Compact version of TS-56 for AI agents.

Apply when designing or reviewing JWT claims, lifetimes, and renewal. You SHOULD
consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

You MUST NOT invent scopes, token lifetimes, or tenant boundaries. You SHOULD
flag unclear revocation and session requirements for clarification.

Source: https://kieranpotts.com/standards/056
-->

A JSON Web Token (JWT) carries claims about a subject.

A JWT SHOULD keep enough information for authentication and authorization,
while minimizing disclosure on every request.

## Statelessness

JWTs MUST support authentication and authorization without database or
external authentication service lookups.

Local validation reduces latency and simplifies scaling.

Teams SHOULD reconsider JWTs when session tracking or complex state is
required.

## Secrets and PII

Payloads MUST NOT contain secrets or personally identifiable information (PII).

Base64 encoding is readable by anyone.

Transport MUST be secure, even on private networks.

## Token size

Issuers MUST keep tokens as small as possible.

Tokens SHOULD exclude redundant and unnecessary data, even when it is encrypted
or harmless, to reduce bandwidth and exposure.

## Claims

Standard claims are RECOMMENDED for interoperability.

`iss` identifies the issuer, `sub` the subject, `aud` the intended recipients,
`exp` the expiry, and `iat` the time of issuance.

Services MUST NOT accept a token before its `nbf` time.

A unique `jti` can support replay prevention and revocation.

## Roles and permissions

Specific scopes, such as `read:posts`, are RECOMMENDED over broad roles.

Designs SHOULD account for inherited permissions where roles or groups form
hierarchies.

## Token lifetime

Every token MUST define `exp`.

Teams SHOULD balance the exposure window against login frequency, according to
the domain and security requirements.

## Refresh strategy

Longer-lived refresh tokens can obtain replacement access tokens without
another login.

Designers SHOULD weigh the lifetime of refresh tokens carefully.

Designers SHOULD decide which claims persist, and how refresh tokens can be
revoked.

## Other considerations

JWTs MUST be signed.

TS-56 favors algorithms such as RS256 or ES256.

Token encryption is OPTIONAL, and may help with insecure client storage.

Encryption keys MUST be managed securely.

Teams MAY consider tenant or organization identifiers for isolation, and device
or session identifiers for narrower context, subject to the payload
restrictions.
