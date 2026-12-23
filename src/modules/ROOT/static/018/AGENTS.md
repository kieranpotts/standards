# TS-18: Web GUIs

<!--
Compact version of TS-18 for AI agents.

Apply when implementing, optimizing, or auditing a web GUI. Consult the full
standard for details, examples, and exceptions. The full standard takes
precedence over this summary.

Do not invent browser usage, performance measurements, or accessibility
results. Flag unknown audience and support requirements for clarification.

Source: https://kieranpotts.com/standards/018
-->

Serve a usable HTML baseline without CSS or JavaScript and progressively
enhance it. See TS-15 and TS-17 for general interface design.

## Performance optimization

Anything requiring JavaScript MUST be injected by JavaScript. Prefer server
rendering, HTTP/2, a CDN, HTTP and service worker caching, minimal scripts,
deferred execution where appropriate, and inline critical CSS. Preload critical
resources, prioritize the LCP image, and prefetch likely destinations
selectively. Preserve back/forward cache eligibility.

Track all metrics continuously (REQUIRED). Collect TTFB, FCP, LCP, INP, TBT,
and CLS. INP MUST come from real production interactions. Use TBT in realistic
throttled synthetic tests. Combine automated tests, audits, and monitoring.
Separate network and server costs with timing APIs. Profile CPU and retained
heap before optimizing.

Keep DOMs small. Batch reads before writes, use containment and delegated
events, split long tasks, and prefer CSS animation of transforms and opacity.
Avoid animating layout.

Test formats. Consider JPEG for photos and SVG for vectors. Prefer PNG over GIF
for flat, sharp graphics (REQUIRED). Supply dimensions, alternatives,
responsive `srcset` and `sizes`, or `picture` for art direction. Lazy-load
below the fold but MUST NOT lazy-load the LCP image.

## Web accessibility

WCAG 2.2 AA is the required baseline. Validate HTML and use semantic structure,
logical reading order, page and passage languages, unique titles, descriptive
headings, labels, and clear links. Keep navigation, behavior, and help
consistent. Provide two ways to find content. Use machine-readable metadata.

Provide equivalent text for non-text content. Prefer empty alt for decoration.
Give inline SVG a title, description where needed, and `aria-labelledby`. Omit
`role="img"` when interactive descendants need exposure. Announce status
through appropriate live regions. Expose names including visible labels, roles,
values, and states.

Video MUST be user-started with title, description, and duration available
beforehand. Caption recorded and live video with audio. Transcribe recorded
audio and describe silent video in audio or text. Allow stopping or pausing
autoplay audio over three seconds independently.

Required contrast is 4.5:1 for normal text and 3:1 for large text, meaningful
graphics, and controls. Avoid sensory-only instructions. Support both
orientations, 200% text zoom, custom spacing, and one-column reflow at 320 px.
Hover/focus content MUST be dismissible, hoverable, and persistent.

Support keyboard-only use except inherently freehand tasks. Provide skip
navigation, visible logical focus without traps or full obstruction, and
remappable or disableable character shortcuts. Trigger actions on release.
Targets MUST be at least 24×24 px. Offer single-pointer alternatives to complex
gestures and alternatives to disableable motion input.

Avoid unnecessary deadlines. Allow disabling, adjusting to at least tenfold, or
extending limits. Warn at least 20 seconds before expiry with one-action
extension. Allow pausing, stopping, or hiding moving or updating content over
five seconds. Limit flashes to three per second unless within safe thresholds.
Respect reduced motion. For neurodiversity, use readable typography, plain
language, grouped digits, predictable layouts, and limited animation. Enhanced
contrast, signing, and simplified reading levels are optional AAA goals.

Avoid unexpected context changes on focus or input. Label fields, enable
autocomplete, describe errors in text, and suggest fixes where possible. Allow
review, correction, or confirmation of consequential submissions. Never demand
repeated entry within a process. Authentication MUST support paste, password
managers, and alternatives to memorization.

## Fonts

Prefer self-hosted, versioned, long-cached WOFF2 subsets with `unicode-range`.
Inline declarations, avoid imports, preload critical subsets, and prefer
`font-display: swap`. Match fallback metrics. Pages MUST work without custom
fonts. Use variable fonts when smaller. Icon fonts are forbidden. Use SVG.

## JavaScript behaviors

Scope one behavior file to one component subtree, including third-party
widgets. Bind on ready using `data-js-*`. Fallback `js-` classes MUST NOT carry
styling. Never use inline event handlers. Reinitialize injected content
idempotently (REQUIRED). Separate helpers.

Reuse nodes, favor `textContent`, templates, batched insertions, weak
references, and removable listeners. Use animation frames. Build a living
pattern library from production components and document their states. Name
tokens by meaning.

Generate a hidden unique `idempotency_key` at render time. It MUST remain
stable across resubmissions of one form instance. Deduplicate server-side,
disable repeat clicks, and use POST-redirect-GET.

## CSS layout and typography

Prefer intrinsic wrapping, container queries for local space, and bounded fluid
sizing with `clamp()`. Left-align paragraphs, avoid justification and all caps,
and aim for 60–75 characters using `ch`. Balance short headings only.

## Responsive design

Every page MUST set the viewport meta tag and adapt without horizontal
scrolling or lost functionality. Build mobile-first with content-driven
breakpoints in `rem`.

## Push notifications

Never request permission on load or before relevant user action. Never stack
custom and native prompts. Explain content and frequency, time messages to user
activity, and provide easy in-app adjustment and revocation (REQUIRED).

## Browser support

Support the last two major releases of browsers exceeding roughly 1% of actual
application traffic. Pre-release builds MUST NOT define support. Detect
features directly, use `@supports`, load polyfills as needed, and retire them
when native support suffices.
