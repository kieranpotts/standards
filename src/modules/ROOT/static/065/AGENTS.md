# TS-65: Email

<!-- 📝 DRAFT -->

<!--
Compact version of TS-65 for AI agents.

Apply when implementing, testing, or reviewing automated application email. You
SHOULD consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

You MUST NOT assume domain ownership, recipient consent, or production delivery
settings. You SHOULD flag uncertain routing and consent records for
clarification.

Source: https://kieranpotts.com/standards/065
-->

Application email includes receipts, account links, notifications, and alerts.

Staff correspondence is outside the scope of this standard.

TS-53 (Privacy and Data Protection) applies to personal data, and TS-52
(Security and Secrets Management) to mail forms.

## Sender identity

Applications MUST send only from organization-controlled domains.

Personal mailboxes and provider-owned domains MUST NOT be used as senders.

Monitored addresses, such as `support@`, are RECOMMENDED.

`noreply@` MAY serve messages that require no response.

Reply addresses MUST be monitored.

Replies MUST be answered or routed.

Senders SHOULD use product or organization display names, and separate stream
subdomains to isolate reputation.

## Authentication and delivery

Sending domains MUST publish SPF, listing only active senders, preferably
ending in `-all` or `~all`.

Sending domains MUST publish DKIM, with keys of at least 2048 bits, rotated
periodically.

Sending domains MUST publish DMARC, with monitored aggregate reports.

Domain owners SHOULD progress from `p=none`, through `p=quarantine`, to
`p=reject`, as reports confirm that legitimate traffic passes.

Domains that do not send mail SHOULD publish `v=spf1 -all` and a DMARC reject
policy.

TLS is REQUIRED.

Approved relays or reputable services are RECOMMENDED over direct delivery.

Applications MUST NOT operate an open relay.

Applications MUST process bounces and complaints, and stop sending to hard
bounces.

Applications MUST rate-limit user-triggered mail per recipient and per user or
client.

Teams SHOULD monitor delivery failures, and complaint and bounce rates, with
agreed alert thresholds.

## Content

Messages MUST identify the sender, and use accurate subjects.

Messages SHOULD explain why the recipient received the message.

HTML messages MUST have a plain-text alternative.

Messages MUST meet UI accessibility requirements.

Messages SHOULD provide meaningful image alt text.

Messages SHOULD remain readable without images.

Links MUST use HTTPS.

Action links MUST use expiring, single-use tokens.

Action links MUST NOT include user credentials.

Messages SHOULD make link destinations clear.

Messages SHOULD set `Auto-Submitted: auto-generated`.

## Transactional versus marketing email

Transactional messages MUST NOT include promotional content.

Marketing email MUST have recorded consent, and a working unsubscribe link in
every message.

Senders MUST honor unsubscribe requests promptly, without requiring login.

Marketing messages SHOULD include `List-Unsubscribe` and
`List-Unsubscribe-Post`, for one-click removal.

Senders SHOULD also apply the relevant jurisdictional rules.

## Security and privacy

Applications MUST NOT email confidential or restricted data.

Instead, emails SHOULD link to an authenticated page, and minimize personal
details.

Applications MUST validate inputs to prevent header injection.

Applications MUST NOT allow arbitrary headers, recipients, or bodies, or sender
spoofing.

Applications SHOULD NOT log token links.

Tokens MUST NOT reach tracking or analytics.

Applications SHOULD send security notices to the pre-change address.

## Non-production environments

Non-production environments MUST route all messages to capture services or
controlled sinks.

Non-production environments MUST NOT deliver to customers.

Teams SHOULD use reserved test domains, such as `example.com`.

If delivery testing requires a real allow-list, only testers MAY appear on it.

Teams SHOULD prefix subjects with the environment, preview messages without
delivery, and assert on captured content in tests.
