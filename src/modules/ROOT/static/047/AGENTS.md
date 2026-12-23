# TS-47: Dates and Times

<!--
Compact version of TS-47 for AI agents.

Apply when storing, exchanging, displaying, or testing dates and times. Consult
the full standard for details, examples, and exceptions. The full standard
takes precedence over this summary.

Do not infer a time zone, precision, or timestamp width. Flag ambiguous time
semantics for clarification.

Source: https://kieranpotts.com/standards/047
-->

Applications MUST use RFC 3339 for storage and exchange. TS-47 strongly
recommends a small interoperable subset. Use dates like `2025-12-31`, times
like `23:59:59Z` or `23:59:59+00:00`, and combine them with uppercase `T`, as
in `2025-12-31T23:59:59Z`. Use uppercase `Z`. Fractional seconds SHOULD appear
only when required.

Applications SHOULD store and transmit in UTC and convert only as needed for
processing or output, except when the original zone is essential and must be
preserved. Applications MAY accept other inputs but SHOULD normalize them
before persistence or internal exchange. Interfaces SHOULD display readable,
localized values.

## Timestamps and the Year 2038 problem

Signed 32-bit Unix seconds overflow after `2038-01-19T03:14:07Z`. Applications
and stores MUST support dates beyond 2038 and MUST verify capacity across
boundaries. Prefer RFC 3339 strings. Required integer timestamps MUST be at
least 64 bits wide. Check `time_t`, SQL `TIMESTAMP`, and binary protocols. Use
explicit wide types or suitable `DATETIME` and document legacy format limits.

## Obtaining the current time

Application code SHOULD inject clocks for both current time and monotonic
durations. Reuse platform abstractions such as `java.time.Clock`. The outermost
application boundary MAY read system time directly to construct the production
clock. In tests, set and advance a fake clock across deadlines without waiting.
