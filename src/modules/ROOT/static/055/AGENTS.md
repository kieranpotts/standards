# TS-55: Authentication and Authorization

<!--
Compact version of TS-55 for AI agents.

Apply when choosing identity, federation, and access controls for users and
services. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not assume an identity provider, client type, revocation window, or
permission model. Flag missing trust and recovery requirements for
clarification.

Source: https://kieranpotts.com/standards/055
-->

Authentication establishes identity. Authorization decides what that identity
can do. Apply TS-52 for credential handling and access checks, TS-56 for JWTs,
and TS-21 for HTTP credential transport.

## Authentication models

Developers SHOULD prefer cookie sessions for same-origin server-rendered
applications. Revocation is immediate but servers MUST maintain state, sharing
a store or consistently routing each client to its session holder.

Developers SHOULD prefer tokens for APIs, SPAs, mobile, and service calls. A
system MAY combine models across relationships. Pick one per client and
purpose. Access tokens SHOULD last minutes. Longer-lived refresh tokens reduce
login prompts. Systems requiring immediate revocation MUST maintain a denylist
or equivalent short-lived allowlist check.

## OAuth 2.0 and OpenID Connect

OAuth delegates access from a resource owner to a client. Authorization and
resource servers MAY coexist but SHOULD remain logically separate. OIDC adds
authentication through ID tokens and SHOULD handle user identity. Managed
providers are RECOMMENDED unless identity is central to the product.

Use authorization code for redirect-capable clients (RECOMMENDED). PKCE is
REQUIRED for public clients unable to keep secrets and RECOMMENDED for
confidential clients. New systems MUST NOT use implicit or resource owner
password grants. Client credentials represent the service itself. Refresh
grants renew access.

Clients SHOULD request minimal scopes incrementally. Issued scopes MUST stay
within both the request and user consent.

## Single sign-on and federation

Enterprise software SHOULD support customer identity providers. Consumer apps
SHOULD supplement regular login with a few social providers. Recovery MUST
remain possible independently of third-party cooperation.

Applications SHOULD prefer OIDC and add SAML only for a specific customer need.
Dual support MUST be configurable per connection. Applications SHOULD provision
accounts at first successful federated login and map provider claims to roles,
with a configurable fallback. Provider removal MUST promptly remove downstream
access through revalidation or pushed events such as SCIM. Long-lived local
sessions alone are insufficient.

## Multi-factor authentication

MFA MUST be available to everyone and mandatory for privileged and production
accounts. Applications SHOULD require MFA by default with opt-out unless signup
friction is unacceptable. Where optional, applications SHOULD prompt users to
enable MFA and consider later enforcement for sensitive accounts.

Prefer phishing-resistant passkeys, then TOTP. SMS or voice MAY support
accessibility or recovery, SHOULD NOT be default, and MUST NOT be the sole
option. Supplemental push approvals MUST require matching context or codes.

Teams MUST document recovery without weakening security. Recovery codes MUST be
hashed and invalidated after one use. Require re-authentication for sensitive
changes. Applications SHOULD request fresh MFA for account security settings.

## Authorization models

Authorization MUST have an explicit model. Role-based access control is the
RECOMMENDED default. Systems SHOULD layer finer decisions over roles. Prefer
attribute policies for contextual decisions involving subject, resource,
action, and environment. Teams SHOULD centralize these policies in a policy
engine. Use relationship graphs for inherited access through membership,
folders, or sharing.

Servers MUST enforce permissions before every operation, regardless of visible
controls. Every path SHOULD invoke one shared decision point.

## Service-to-service authentication

Cloud workloads SHOULD prefer platform-issued, short-lived, automatically
rotated identities over distributed credentials. Inside trusted networks with
automated certificate management, mTLS is RECOMMENDED. External client
certificates can be impractical.

Static API keys MAY suit low-sensitivity or limited legacy integrations. Prefer
OAuth client credentials where supported to bound exposure and centralize
issuance. Apply TS-52 to keys.
