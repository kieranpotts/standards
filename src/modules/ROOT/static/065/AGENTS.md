# TS-65: Email

<!--
Compact version of TS-65 for AI agents.

Apply when implementing, testing, or reviewing automated application email.
Consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

Do not assume domain ownership, recipient consent, or production delivery
settings. Flag uncertain routing and consent records for clarification.

Source: https://kieranpotts.com/standards/065
-->

Application email includes receipts, account links, notifications, and alerts.
Staff correspondence is outside scope. Apply TS-53 to personal data and TS-52
to mail forms.

## Sender identity

Applications MUST send only from organization-controlled domains. Personal
mailboxes and provider-owned domains are prohibited. Prefer monitored addresses
such as `support@`. `noreply@` MAY serve messages requiring no response. Reply
addresses MUST be monitored and replies answered or routed. Senders SHOULD use
product or organization display names and separate stream subdomains to isolate
reputation.

## Authentication and delivery

Sending domains MUST publish SPF listing only active senders (prefer `-all` or
`~all`), DKIM with keys of at least 2048 bits (rotate periodically), and DMARC
with monitored aggregate reports. Domain owners SHOULD progress from `p=none`
through `p=quarantine` to `p=reject` as reports confirm legitimate traffic
passes. Non-senders SHOULD publish `v=spf1 -all` and DMARC reject.

TLS is REQUIRED. Prefer approved relays or reputable services over direct
delivery. Never operate an open relay. Applications MUST process bounces and
complaints, stop sending to hard bounces, and rate-limit user-triggered mail
per recipient and user or client. Teams SHOULD monitor delivery failures and
complaint and bounce rates with agreed alert thresholds.

## Content

Messages MUST identify the sender and use accurate subjects. They SHOULD
explain why recipients got the message. HTML MUST have a plain-text
alternative. Meet UI accessibility requirements and provide meaningful image
alt text. Messages SHOULD remain readable without images.

Links MUST use HTTPS. Action links MUST use expiring single-use tokens and
exclude user credentials. Messages SHOULD make destinations clear and set
`Auto-Submitted: auto-generated`.

## Transactional versus marketing email

Transactional messages MUST exclude promotional content. Marketing MUST have
recorded consent and a working unsubscribe link in every message. Senders MUST
honor requests promptly without login. Marketing messages SHOULD include
`List-Unsubscribe` and `List-Unsubscribe-Post` for one-click removal. Apply
relevant jurisdictional rules in addition.

## Security and privacy

Never email confidential or restricted data. Link to an authenticated page and
minimize personal details. Validate inputs to prevent header injection and
prohibit arbitrary headers, recipients, bodies, and sender spoofing. Avoid
logging token links. Tokens MUST NOT reach tracking or analytics. Applications
SHOULD send security notices to the pre-change address.

## Non-production environments

Non-production environments MUST route all messages to capture services or
controlled sinks. Never deliver to customers. Use reserved test domains such as
`example.com`. If delivery testing requires a real allow-list, only testers may
appear. Teams SHOULD prefix subjects with the environment, preview without
delivery, and assert on captured content in tests.
