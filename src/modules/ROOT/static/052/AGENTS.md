# TS-52: Security and Secrets Management

<!--
Compact version of TS-52 for AI agents.

Apply when reviewing application security, dependencies, and secret handling.
Consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

Do not infer trust from a source's appearance or assume a leak was contained.
Flag ambiguous controls and conflicting requirements for clarification.

Source: https://kieranpotts.com/standards/052
-->

TS-52 covers application security and secrets throughout delivery. Its
checklist and detailed controls sometimes differ.

## Third-party code

Third-party code, including generated code and hiring exercises, MUST be
reviewed before execution. Unknown or untrusted code MUST run in isolation,
preferably a VM. Watch for pressure to execute. Review SHOULD check
obfuscation, unexpected downloads, transient infrastructure, and excessive file
or credential access. Manual review MUST include static and dynamic scanning.
Additional AI review is RECOMMENDED. Dependencies MUST be pinned and checked
against vulnerability databases.

## Encryption

All traffic MUST use encryption (TLS). Personal and business-sensitive data
MUST be encrypted at rest. The opening checklist states the at-rest rule for
all data.

## Secrets

Secrets include keys, tokens, cookies, signed URLs, passwords, and connection
strings. They MUST NOT be hard-coded, committed, published to registries, or
logged. Primary secrets MUST live in dedicated stores and deployment MUST
inject them at build time or runtime.

Secrets MUST be narrowly scoped. The checklist requires one use per secret and
the detailed rule says SHOULD. Teams SHOULD document purpose, use, access,
rotation, and revocation. Teams SHOULD automate rotation. Intervals MAY vary by
risk but SHOULD NOT usually exceed a week. Secondary development and operations
secrets SHOULD follow personal token cadence, typically under 90 days.

Any leak, even into private history or logs, MUST trigger immediate rotation.
Deletion alone is insufficient.

## Vulnerability scanning

Pre-release scanning is REQUIRED. The checklist mandates SAST, DAST, and SCA.
The detailed section recommends combining SAST and DAST and requires SCA for
dependency vulnerabilities and license changes. Teams SHOULD treat severe
findings like incidents and give lesser findings high priority.

## Threat modeling

Teams SHOULD model threats during product or major feature design and revise
models regularly as threats, requirements, and systems change.

## Authentication

Prefer tokens or certificates. Initial login MUST enforce strict credentials
and two factors are strongly RECOMMENDED. Authenticate over encrypted channels
only. Never reuse insecure session data. Sensitive or destructive operations
MUST require re-authentication.

Failures MUST be logged, monitored, and explained generically. The checklist
requires limits and the detailed text recommends time-window limits. CAPTCHA is
RECOMMENDED after the first failure and for privileged actions.

IDs MUST be unique with at least four characters, preferably seven. Password
changes MUST follow first login and administrative resets. Periodic prompts are
RECOMMENDED. New passwords SHOULD differ from the last 12 passwords. Enforce
eight or more characters, uppercase and lowercase ASCII, a number, and a
special ASCII or non-ASCII character. Reject common patterns, dictionary words,
phrases, and guessable personal details. Applications SHOULD offer password
generators and strength meters. Mask GUI secrets. TS-52 mandates salting and
hashing with SHA-3 or, if unavailable, SHA-2, minimum 256 bits.

Applications SHOULD rate-limit resets and send single-use, reset-only tokens
out of band, preferably valid at most 30 minutes. Users MUST be able to disable
resets or require extra verification. Log and monitor requests, notify both
in-app and out of band, and enable reporting and immediate account locking.

## Authorization and access controls

Human and machine access MUST use least-privilege roles. Verify authorization
server-side before every operation. Never rely on hidden controls or
uncorroborated client values.

## Network security

Teams MUST limit public ingress and all egress to application needs.
Default-deny egress with explicit address or domain allowances is RECOMMENDED.
A proxy MAY enforce this.

## Web application security

Require HSTS (minimum 86400 seconds), CSP, `X-Frame-Options` (prefer deny or
same origin), and `X-Content-Type-Options` with sniffing disabled. For legacy
clients lacking CSP, applications SHOULD send `X-XSS-Protection` with required
value `1; mode=block`.

Recommended CSP limits defaults and forms to self and denies objects, frames,
and ancestors. Verify the source's apparent typos `bse-url` and `'deny'` before
use. Relax only as needed. Inline styles MAY be allowed. Inline scripts MUST
NOT be permitted via `'unsafe-inline'`.

Require `Cache-Control` and consistent `Expires`. Unless using `no-cache`, set
sensitivity-based `max-age` up to one year, shorter for sensitive content.
Disable browser and proxy caching and form autocomplete for confidential or
restricted data. Prevent post-session retention without explicit
acknowledgment. Never send confidential data by SMS, email, or push.

Keep credentials out of client code. Encrypt nonpublic client storage, restrict
access, and purge obsolete data. Validate one-time downloads and revoke
immediately after retrieval.

Use native session management and unpredictable, application-specific,
cryptographically random IDs. Renew after authentication, never reuse
terminated IDs or expose IDs to untrusted components, URLs, or response bodies.
Protect sensitive session data. Invalidate server-side on logout. Enforce
30-minute idle and ten-hour absolute maxima without simulated activity. Prefer
one session per user.

Minimize cookie scope. Session cookies MUST be `Secure`, `HttpOnly`,
nonpersistent, and protected against cross-client replay. Sensitive cookies
MUST be nonpersistent. Encrypt or one-way hash confidential values.

Validate all external syntax and semantics server-side as soon as meaningful.
Encode even stored data for its output context at emission. Require
parameterized queries, unpredictable server-validated CSRF tokens for
mutations, validated forwards, allow-listed redirects, and POST for sensitive
input.

Catch errors, return generic messages, and suppress raw input, diagnostics,
debug code, sensitive comments, server details, and unnecessary directory
access. Decode and canonicalize upload names before checking paths and
allow-listing characters. Applications SHOULD restrict extensions and limit
file sizes and name lengths. Scan before processing and disable PDF JavaScript.
Prevent mail relay and spoofing, prefer approved relays, validate submitted
URIs, and require CAPTCHA for unauthenticated mail forms.

## Memory safety and exploit mitigation

Components handling untrusted input SHOULD use memory-safe languages.
Exceptions MUST be justified and SHOULD be documented and modeled as trust
boundaries. Check operands before unsafe operations. Assess impact against the
actual build and platform. Treat reachable defects as exploitable security
vulnerabilities pending analysis.

All releases of memory-unsafe code MUST enable PIE, ASLR, DEP, stack canaries,
RELRO, and CFI. Teams SHOULD verify mitigations on built binaries. Mitigation
never counts as a fix. Beyond standard scanning, teams MUST run sanitized tests
in CI. The checklist requires fuzzing. Continuous sanitized parser fuzzing with
a retained corpus is RECOMMENDED. Teams MUST preserve every crash as a
regression test.
