# TS-66: Mobile Applications

<!--
Compact version of TS-66 for AI agents.

Apply when building, reviewing, or releasing native and cross-platform mobile
apps. Consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

Do not assume device integrity, permission grants, or approved local storage.
Flag missing data ownership and release controls for clarification.

Source: https://kieranpotts.com/standards/066
-->

Assume hostile devices. Apply TS-52, TS-53, and TS-55. Mobile security MUST at
least match equivalent web functionality. TS-66 draws on OWASP MASVS and uses
MASTG for verification.

## Platform and privilege

Apps MUST use platform sandboxing and least privilege. Storing confidential or
proprietary data on devices outside organizational ownership requires approval
from the accountable person even with encryption. Request only used
permissions, explain at point of need, and continue with reduced functionality
on refusal.

Never change Bluetooth settings or enable discovery. Pair through OS settings.
SMS and MMS MAY carry nonconfidential transactions but MUST NOT carry
confidential data or serve as authentication factors.

## Authentication and sessions

Servers MUST authenticate and authorize each post-login request. Never store
user-entered server credentials. Prefer short-lived access tokens plus refresh
tokens. Tokens MUST use iOS Keychain or Android encryption with a Keystore-held
key.

Possession factors MUST avoid the running device, SMS, and email. Prefer
hardware keys or separate-device authenticators or passkeys. Account lockout
reset MUST be independent of the mobile device. Platform biometrics MAY unlock
local credentials. Never collect biometric data. Bind protected keys and tokens
to enrollment and invalidate on changes. High-risk apps SHOULD avoid passcode
fallback.

Enforce at most ten idle minutes. Hide background snapshots. On return after
timeout clear displayed data and require fresh login. Logout MUST clear local
tokens and session data and revoke refresh server-side. Organizations MUST be
able to revoke lost-device sessions remotely and SHOULD be able to make
confidential local data unreadable remotely.

## Local data

Minimize local data. Authenticate access and encrypt confidential or
proprietary storage using securely held keys. Verify local PINs or passwords in
secure hardware or with slow salted hashing such as Argon2id. Never store
plaintext secrets, compile secrets into apps, or rely on obfuscation.

Prevent permanent recoverable copies in caches, preferences, cookies, WebViews,
and backups. Clear caches after use. Apps SHOULD exclude confidential files
from backups. Keep confidential data out of logs, clipboard, and notifications.
Disable autocorrect, predictions, and keyboard learning for sensitive fields
where supported. Apps SHOULD block screen capture and mirroring where possible.

Display confidential customer data only as necessary. Show at most the last
four card digits and never display government identifiers.

## Cryptography

Apps MUST use platform APIs or widely reviewed maintained libraries. Prohibit
custom or deprecated cryptography. Apps MUST use platform cryptographic
randomness and generate keys on-device in secure hardware where available.
Never derive from predictable inputs, hard-code IVs or nonces, or reuse them
with a key where prohibited.

## Privacy

Explain collection and purpose beforehand and collect only what the requested
function needs. Analytics and advertising SDKs MUST have consent before
receiving personal data including advertising IDs. Use only resettable
app-scoped identifiers for identification.

## WebViews

Disable JavaScript and local file access unless needed. Allow only HTTPS
origins on an allow-list. Refuse other navigation or open externally. Limit
native bridges to trusted listed origins, needed functions, and validated
inputs. Prefer system browser components for third parties. Sign-in MUST use
the system browser. Disable release debugging.

## Communications

Enforce TLS 1.2 or later, prefer 1.3, preserve platform protections, and reject
invalid chains before login. Apps connecting only to organizational servers
SHOULD pin certificates or public keys with backup and rotation. Protect
integrity, exclude confidential data from URLs, minimize server responses, and
validate all app submissions.

Prefer verified deep links. Require confirmation and authentication for
sensitive link actions. Expose only necessary components and verify callers for
sensitive operations.

## Hostile environments

Assume access to the binary, device, and debugger. Never depend solely on local
business checks. Validate format and content from every source. Apps SHOULD
detect compromise, emulators, and debugging, restrict sensitive apps
accordingly, and use platform attestation. Detection alone is insufficient.

## Release and maintenance

Before production and after major changes, teams MUST assess the built app
on-device against TS-66 using MASTG and cover back-end APIs. Include changes to
authentication, confidential data, communications, permissions, or SDKs
affecting them. Fix high and critical findings before release.

At startup the server MUST check the submitted version against a
server-configurable minimum. Block older versions and force upgrades. Accepted
versions MAY receive update notices. Remove debug code, test credentials, and
verbose logging. Prefer minification and obfuscation.

Before production or store upload, verify intended pipeline output, scan with
approved malware tooling, and sign with a valid organizational identity using
organization-controlled keys in a secrets manager or HSM. Prefer automated
signing and restricted publishers. Distribute only through official stores or
managed enterprise channels. Store publishing accounts MUST use MFA.

Track, review for privacy and security, and update libraries and SDKs. High or
critical dependency fixes MUST land before the next release and within 30 days
of publication.
