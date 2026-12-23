# TS-66: Mobile Applications

<!-- 📝 DRAFT -->

<!--
Compact version of TS-66 for AI agents.

Apply when building, reviewing, or releasing native and cross-platform mobile
apps. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT assume device integrity, permission grants, or approved local
storage. You SHOULD flag missing data ownership and release controls for
clarification.

Source: https://kieranpotts.com/standards/066
-->

Teams SHOULD assume that devices are hostile.

TS-52 (Security and Secrets Management), TS-53 (Privacy and Data Protection),
and TS-55 (Authentication and Authorization) apply.

Mobile security MUST at least match equivalent web functionality.

TS-66 draws on OWASP MASVS (Mobile Application Security Verification Standard)
and uses MASTG (Mobile Application Security Testing Guide) for verification.

## Platform and privilege

Apps MUST use platform sandboxing and least privilege.

Storing confidential or proprietary data on devices outside organizational
ownership requires approval from the accountable person, even with encryption.

Apps SHOULD request only the permissions they use, explain each at the point of
need, and continue with reduced functionality on refusal.

Apps MUST NOT change Bluetooth settings or enable discovery.

Apps SHOULD pair through OS settings.

SMS and MMS MAY carry nonconfidential transactions.

SMS and MMS MUST NOT carry confidential data or serve as authentication factors.

## Authentication and sessions

Servers MUST authenticate and authorize each post-login request.

Apps MUST NOT store user-entered server credentials.

Short-lived access tokens plus refresh tokens are RECOMMENDED.

Tokens MUST use the iOS Keychain, or Android encryption with a key held in the
Keystore.

Possession factors MUST NOT be the running device, SMS, or email.

Hardware keys, separate-device authenticators, or passkeys are RECOMMENDED.

Account lockout reset MUST be independent of the mobile device.

Platform biometrics MAY unlock local credentials.

Apps MUST NOT collect biometric data.

Protected keys and tokens SHOULD be bound to enrollment, and invalidated on
changes.

High-risk apps SHOULD NOT offer passcode fallback.

Apps MUST enforce at most ten idle minutes.

Apps SHOULD hide background snapshots.

On return after a timeout, apps SHOULD clear displayed data, and require a
fresh login.

Logout MUST clear local tokens and session data, and revoke the refresh token
server-side.

Organizations MUST be able to revoke lost-device sessions remotely.

Organizations SHOULD be able to make confidential local data unreadable
remotely.

## Local data

Apps SHOULD minimize local data.

Apps MUST authenticate access, and encrypt confidential or proprietary storage
using securely held keys.

Local PINs or passwords SHOULD be verified in secure hardware, or with slow
salted hashing such as Argon2id.

Apps MUST NOT store plaintext secrets, compile secrets into apps, or rely on
obfuscation.

Apps MUST prevent permanent, recoverable copies in caches, preferences,
cookies, WebViews, and backups.

Apps SHOULD clear caches after use.

Apps SHOULD exclude confidential files from backups.

Apps MUST keep confidential data out of logs, the clipboard, and notifications.

Apps SHOULD disable autocorrect, predictions, and keyboard learning for
sensitive fields, where supported.

Apps SHOULD block screen capture and mirroring where possible.

Apps SHOULD display confidential customer data only as necessary.

Apps MUST show at most the last four card digits.

Apps MUST NOT display government identifiers.

## Cryptography

Apps MUST use platform APIs, or widely reviewed, maintained libraries.

Custom or deprecated cryptography MUST NOT be used.

Apps MUST use platform cryptographic randomness.

Apps MUST generate keys on-device, in secure hardware where available.

Apps MUST NOT derive keys from predictable inputs, or hard-code IVs
(initialization vectors) or nonces.

Apps MUST NOT reuse an IV or nonce with a key, for algorithms that require
uniqueness.

## Privacy

Apps SHOULD explain collection and purpose beforehand.

Apps SHOULD collect only what the requested function needs.

Analytics and advertising SDKs MUST have consent before receiving personal
data, including advertising IDs.

Apps SHOULD use only resettable, app-scoped identifiers for identification.

## WebViews

Apps SHOULD disable JavaScript and local file access in WebViews, unless
needed.

Apps SHOULD allow only HTTPS origins on an allow-list.

Apps SHOULD refuse other navigation, or open it externally.

Native bridges SHOULD be limited to trusted, listed origins, needed functions,
and validated inputs.

System browser components are RECOMMENDED for third parties.

Sign-in MUST use the system browser.

Apps MUST disable debugging in releases.

## Communications

Apps MUST enforce TLS 1.2 or later.

TLS 1.3 is RECOMMENDED.

Apps SHOULD preserve platform protections, and reject invalid chains before
login.

Apps that connect only to organizational servers SHOULD pin certificates or
public keys, with backup and rotation.

Apps SHOULD protect integrity, keep confidential data out of URLs, minimize
server responses, and validate all app submissions.

Verified deep links are RECOMMENDED.

Sensitive link actions MUST require confirmation and authentication.

Apps SHOULD expose only necessary components, and verify callers for sensitive
operations.

## Hostile environments

Teams SHOULD assume that attackers have access to the binary, device, and
debugger.

Apps MUST NOT depend solely on local business checks.

Apps MUST validate format and content from every source.

Apps SHOULD detect compromise, emulators, and debugging, restrict sensitive
apps accordingly, and use platform attestation.

Detection alone is insufficient.

## Release and maintenance

Before production.

After major changes, teams MUST assess the built app on-device against TS-66,
using MASTG, and cover back-end APIs.

The assessment SHOULD include changes to authentication, confidential data,
communications, permissions, or SDKs that affect them.

Teams MUST fix high and critical findings before release.

At startup, the server MUST check the submitted version against a
server-configurable minimum.

Servers SHOULD block older versions and force upgrades.

Accepted versions MAY receive update notices.

Teams MUST remove debug code, test credentials, and verbose logging.

Minification and obfuscation are RECOMMENDED.

Before production or store upload, teams SHOULD verify the intended pipeline
output, scan with approved malware tooling, and sign with a valid
organizational identity.

Signing keys SHOULD be organization-controlled, in a secrets manager or HSM
(hardware security module).

Automated signing and restricted publishers are RECOMMENDED.

Apps MUST be distributed only through official stores or managed enterprise
channels.

Store publishing accounts MUST use MFA.

Teams SHOULD track, review for privacy and security, and update libraries and
SDKs.

High or critical dependency fixes MUST land before the next release, and
within 30 days of publication.
