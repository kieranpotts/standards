# TS-55: Authentication and Authorization

<!-- 📝 DRAFT -->

<!--
Compact version of TS-55 for AI agents.

Apply when choosing identity, federation, and access controls for users and
services. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT assume an identity provider, client type, revocation window, or
permission model. You SHOULD flag missing trust and recovery requirements for
clarification.

Source: https://kieranpotts.com/standards/055
-->

Authentication establishes identity.

Authorization decides what that identity can do.

TS-52 (Security and Secrets Management) applies for credential handling and
access checks, TS-56 (JSON Web Tokens) for JWTs, and TS-21 (HTTP APIs) for HTTP
credential transport.

## Authentication models

Developers SHOULD prefer cookie sessions for same-origin, server-rendered
applications.

With cookie sessions, revocation is immediate.

Servers MUST maintain state.

Servers MUST either share a store, or consistently route each client to the
server holding its session.

Developers SHOULD prefer tokens for APIs, single-page applications, mobile
clients, and service calls.

A system MAY combine models across relationships.

A system SHOULD pick one model per client and purpose.

Access tokens SHOULD last minutes.

Longer-lived refresh tokens reduce login prompts.

Systems that require immediate revocation MUST maintain a denylist, or an
equivalent short-lived allowlist check.

## OAuth 2.0 and OpenID Connect

OAuth delegates access from a resource owner to a client.

Authorization and resource servers MAY coexist.

Authorization and resource servers SHOULD remain logically separate.

OIDC (OpenID Connect) adds authentication through ID tokens.

OIDC SHOULD handle user identity.

Managed providers are RECOMMENDED, unless identity is central to the product.

The authorization code flow is RECOMMENDED for redirect-capable clients.

PKCE (Proof Key for Code Exchange) is REQUIRED for public clients that cannot
keep secrets.

PKCE (Proof Key for Code Exchange) is RECOMMENDED for confidential clients.

New systems MUST NOT use the implicit or resource owner password grants.

Client credentials represent the service itself.

Refresh grants renew access.

Clients SHOULD request minimal scopes, incrementally.

Issued scopes MUST stay within both the request and the user's consent.

## Single sign-on and federation

Enterprise software SHOULD support customer identity providers.

Consumer apps SHOULD supplement regular login with a few social providers.

Recovery MUST remain possible independently of third-party cooperation.

Applications SHOULD prefer OIDC, and add SAML only for a specific customer
need.

Dual support MUST be configurable per connection.

Applications SHOULD provision accounts at first successful federated login, and
map provider claims to roles, with a configurable fallback.

Provider removal MUST promptly remove downstream access, through revalidation
or pushed events such as SCIM.

Long-lived local sessions alone are insufficient.

## Multi-factor authentication

MFA MUST be available to everyone, and mandatory for privileged and production
accounts.

Applications SHOULD require MFA by default, with opt-out, unless signup
friction is unacceptable.

Where MFA is optional, applications SHOULD prompt users to enable it, and
consider later enforcement for sensitive accounts.

Phishing-resistant passkeys are RECOMMENDED, followed by TOTP (time-based
one-time passwords).

SMS or voice MAY support accessibility or recovery.

SMS or voice SHOULD NOT be the default.

SMS or voice MUST NOT be the sole option.

Supplemental push approvals MUST require matching context or codes.

Teams MUST document recovery without weakening security.

Recovery codes MUST be hashed, and invalidated after one use.

Applications SHOULD require re-authentication for sensitive changes.

Applications SHOULD request fresh MFA for account security settings.

## Authorization models

Authorization MUST have an explicit model.

Role-based access control is the RECOMMENDED default.

Systems SHOULD layer finer decisions over roles.

Attribute policies are RECOMMENDED for contextual decisions involving the
subject, resource, action, and environment.

Teams SHOULD centralize these policies in a policy engine.

Relationship graphs SHOULD be used for inherited access through membership,
folders, or sharing.

Servers MUST enforce permissions before every operation, regardless of visible
controls.

Every path SHOULD invoke one shared decision point.

## Service-to-service authentication

Cloud workloads SHOULD prefer platform-issued, short-lived, automatically
rotated identities over distributed credentials.

Inside trusted networks with automated certificate management, mutual TLS
(mTLS) is RECOMMENDED.

External client certificates can be impractical.

Static API keys MAY suit low-sensitivity or limited legacy integrations.

OAuth client credentials are RECOMMENDED where supported, to bound exposure and
centralize issuance.

TS-52 applies to keys.
