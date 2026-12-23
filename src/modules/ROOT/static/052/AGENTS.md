# TS-52: Security and Secrets Management

<!-- 📝 DRAFT -->

<!--
Compact version of TS-52 for AI agents.

Apply when reviewing application security, dependencies, and secret handling.
You SHOULD consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

You MUST NOT infer trust from a source's appearance or assume a leak was
contained. You SHOULD flag ambiguous controls and conflicting requirements for
clarification.

Source: https://kieranpotts.com/standards/052
-->

TS-52 covers application security and secrets throughout delivery.

The standard's checklist and detailed controls sometimes differ, and the
differences are noted below.

## Third-party code

Third-party code, including generated code and hiring exercises, MUST be
reviewed before execution.

Unknown or untrusted code MUST run in isolation, preferably in a VM.

Reviewers SHOULD watch for pressure to execute code.

Review SHOULD check for obfuscation, unexpected downloads, transient
infrastructure, and excessive file or credential access.

Manual review MUST include static and dynamic scanning.

Additional AI review is RECOMMENDED.

Dependencies MUST be pinned and checked against vulnerability databases.

## Encryption

All traffic MUST use encryption (TLS).

Personal and business-sensitive data MUST be encrypted at rest.

The standard's opening checklist states the at-rest rule for all data.

## Secrets

Secrets include keys, tokens, cookies, signed URLs, passwords, and connection
strings.

Secrets MUST NOT be hard-coded, committed, published to registries, or logged.

Primary secrets MUST live in dedicated stores.

Deployment MUST inject them at build time or runtime.

Secrets MUST be narrowly scoped.

The checklist requires one use per secret, whereas the detailed rule says
SHOULD.

Teams SHOULD document the purpose, use, access, rotation, and revocation of
each secret.

Teams SHOULD automate rotation.

Rotation intervals MAY vary by risk.

Rotation intervals SHOULD NOT usually exceed a week.

Secondary development and operations secrets SHOULD follow the personal token
cadence, typically under 90 days.

Any leak, even into private history or logs, MUST trigger immediate rotation.

Deletion alone is insufficient.

## Vulnerability scanning

Pre-release scanning is REQUIRED.

The checklist mandates SAST (static application security testing), DAST
(dynamic application security testing), and SCA (software composition
analysis).

The detailed section recommends combining SAST and DAST, and requires SCA for
dependency vulnerabilities and license changes.

Teams SHOULD treat severe findings like incidents, and give lesser findings
high priority.

## Threat modeling

Teams SHOULD model threats during the design of a product or major feature.

Teams SHOULD revise models regularly as threats, requirements, and systems
change.

## Authentication

Tokens or certificates are RECOMMENDED.

Initial login MUST enforce strict credentials.

Two-factor authentication is strongly RECOMMENDED.

Authentication MUST happen only over encrypted channels.

Applications MUST NOT reuse insecure session data.

Sensitive or destructive operations MUST require re-authentication.

Authentication failures MUST be logged, monitored, and explained generically.

The checklist requires limits on attempts, while the detailed text recommends
time-window limits.

CAPTCHA is RECOMMENDED after the first failure, and for privileged actions.

User IDs MUST be unique, with at least four characters, preferably seven.

Password changes MUST follow first login and administrative resets.

Periodic password prompts are RECOMMENDED.

New passwords SHOULD differ from the last 12 passwords.

Applications MUST enforce passwords of eight or more characters, with
uppercase and lowercase ASCII letters, a number, and a special ASCII or
non-ASCII character.

Applications MUST reject common patterns, dictionary words, phrases, and
guessable personal details.

Applications SHOULD offer password generators and strength meters.

GUIs MUST mask secrets.

TS-52 mandates salting and hashing passwords with SHA-3 or, if unavailable,
SHA-2, with a minimum of 256 bits.

Applications SHOULD rate-limit password resets.

Applications SHOULD send single-use, reset-only tokens out of band, preferably
valid for at most 30 minutes.

Users MUST be able to disable resets, or require extra verification.

Applications SHOULD log and monitor reset requests, notify users both in-app
and out of band, and enable reporting and immediate account locking.

## Authorization and access controls

Human and machine access MUST use least-privilege roles.

Applications MUST verify authorization server-side before every operation.

Applications MUST NOT rely on hidden controls or uncorroborated client values.

## Network security

Teams MUST limit public ingress and all egress to application needs.

Default-deny egress, with explicit address or domain allowances, is
RECOMMENDED.

A proxy MAY enforce egress rules.

## Web application security

Applications MUST send HSTS (HTTP Strict Transport Security) with a minimum of
86400 seconds, CSP (Content Security Policy), `X-Frame-Options`, preferably
`deny` or `same-origin`, and `X-Content-Type-Options` with sniffing disabled.

For legacy clients that lack CSP, applications SHOULD send `X-XSS-Protection`
with the required value `1; mode=block`.

The recommended CSP limits defaults and forms to `self`, and denies objects,
frames, and ancestors.

Teams SHOULD verify the apparent typos in the source, `bse-url` and `'deny'`,
before use.

Teams SHOULD relax the CSP only as needed.

Inline styles MAY be allowed.

Inline scripts MUST NOT be permitted via `'unsafe-inline'`.

Applications MUST send `Cache-Control` and a consistent `Expires`.

Unless using `no-cache`, applications SHOULD set `max-age` based on
sensitivity, up to one year, and shorter for sensitive content.

For confidential or restricted data, applications MUST disable browser and
proxy caching, and form autocomplete.

Applications MUST prevent retention after the session ends, without explicit
acknowledgment.

Confidential data MUST NOT be sent by SMS, email, or push notification.

Credentials MUST stay out of client code.

Nonpublic client storage MUST be encrypted, access restricted, and obsolete
data purged.

One-time downloads SHOULD be validated, and revoked immediately after
retrieval.

Applications SHOULD use native session management, with unpredictable,
application-specific, cryptographically random IDs.

Session IDs SHOULD be renewed after authentication.

Terminated session IDs MUST NOT be reused.

Session IDs MUST NOT be exposed to untrusted components, URLs, or response
bodies.

Sensitive session data MUST be protected.

Sessions MUST be invalidated server-side on logout.

Applications MUST enforce a 30-minute idle maximum and a ten-hour absolute
maximum, without simulated activity.

One session per user is RECOMMENDED.

Cookie scope SHOULD be minimized.

Session cookies MUST be `Secure`, `HttpOnly`, nonpersistent, and protected
against cross-client replay.

Sensitive cookies MUST be nonpersistent.

Confidential cookie values MUST be encrypted or one-way hashed.

Applications MUST validate all external syntax and semantics server-side, as
soon as meaningful.

Even stored data MUST be encoded for its output context at emission.

Applications MUST use parameterized queries.

Applications MUST use unpredictable, server-validated CSRF (cross-site request
forgery) tokens for mutations.

Applications MUST use validated forwards and allow-listed redirects.

Applications MUST use POST for sensitive input.

Applications MUST catch errors and return generic messages.

Applications MUST suppress raw input, diagnostics, debug code, sensitive
comments, server details, and unnecessary directory access.

Applications MUST decode and canonicalize upload names before checking paths
and allow-listing characters.

Applications SHOULD restrict extensions, and limit file sizes and name lengths.

Applications SHOULD scan uploads before processing, and disable PDF JavaScript.

Applications SHOULD prevent mail relay and spoofing, prefer approved relays,
validate submitted URIs, and require CAPTCHA for unauthenticated mail forms.

## Memory safety and exploit mitigation

Components that handle untrusted input SHOULD use memory-safe languages.

Exceptions MUST be justified.

Exceptions SHOULD be documented and modeled as trust boundaries.

Code SHOULD check operands before unsafe operations.

Teams SHOULD assess impact against the actual build and platform.

Teams SHOULD treat reachable defects as exploitable security vulnerabilities,
pending analysis.

All releases of memory-unsafe code MUST enable PIE, ASLR, DEP, stack canaries,
RELRO, and CFI. These are standard exploit mitigations: position-independent
executables, address space layout randomization, data execution prevention,
stack protection values, relocation read-only, and control-flow integrity.

Teams SHOULD verify mitigations on built binaries.

Mitigation MUST NOT count as a fix.

Beyond standard scanning, teams MUST run sanitized tests in CI.

The checklist requires fuzzing.

Continuous, sanitized parser fuzzing with a retained corpus is RECOMMENDED.

Teams MUST preserve every crash as a regression test.
