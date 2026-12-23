# TS-47: Dates and Times

<!-- 📝 DRAFT -->

<!--
Compact version of TS-47 for AI agents.

Apply when storing, exchanging, displaying, or testing dates and times. You
SHOULD consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

You MUST NOT infer a time zone, precision, or timestamp width. You SHOULD flag
ambiguous time semantics for clarification.

Source: https://kieranpotts.com/standards/047
-->

Applications MUST use RFC 3339 for storage and exchange.

TS-47 strongly recommends a small, interoperable subset of RFC 3339.

Dates SHOULD look like `2025-12-31`, and times like `23:59:59Z` or
`23:59:59+00:00`.

Dates and times SHOULD be combined with an uppercase `T`, as in
`2025-12-31T23:59:59Z`.

Timestamps SHOULD use an uppercase `Z`.

Fractional seconds SHOULD appear only when required.

Applications SHOULD store and transmit in UTC.

Applications SHOULD convert time zones only as needed for processing or output.

Applications MUST preserve the original zone where it is essential.

Applications MAY accept other inputs.

Applications SHOULD normalize them before persistence or internal exchange.

Interfaces SHOULD display readable, localized values.

## Timestamps and the Year 2038 problem

Signed 32-bit Unix seconds overflow after `2038-01-19T03:14:07Z`.

Applications and stores MUST support dates beyond 2038.

Applications and stores MUST verify capacity across boundaries.

RFC 3339 strings are RECOMMENDED.

Required integer timestamps MUST be at least 64 bits wide.

Teams SHOULD check `time_t`, SQL `TIMESTAMP`, and binary protocols.

Teams SHOULD use explicit wide types, or a suitable `DATETIME`, and document
legacy format limits.

## Obtaining the current time

Application code SHOULD inject clocks, for both the current time and monotonic
durations.

Applications SHOULD reuse platform abstractions, such as `java.time.Clock`.

The outermost application boundary MAY read system time directly, to construct
the production clock.

In tests, teams SHOULD set and advance a fake clock across deadlines, without
waiting.
