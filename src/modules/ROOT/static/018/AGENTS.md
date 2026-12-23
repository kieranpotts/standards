# TS-18: Web GUIs

<!-- 📝 DRAFT -->

<!--
Compact version of TS-18 for AI agents.

Apply when implementing, optimizing, or auditing a web GUI. You SHOULD consult
the full standard for details, examples, and exceptions. The full standard takes
precedence over this summary.

You MUST NOT invent browser usage, performance measurements, or accessibility
results. You SHOULD flag unknown audience and support requirements for
clarification.

Source: https://kieranpotts.com/standards/018
-->

A web GUI SHOULD serve a usable HTML baseline without CSS or JavaScript, and
progressively enhance it.

TS-15 (User Interfaces) and TS-17 (GUIs) cover general interface design.

## Performance optimization

Anything that requires JavaScript MUST be injected by JavaScript.

Teams SHOULD prefer server rendering, HTTP/2, a CDN, HTTP and service worker
caching, minimal scripts, deferred execution where appropriate, and inline
critical CSS.

Teams SHOULD preload critical resources, prioritize the Largest Contentful
Paint (LCP) image, and selectively prefetch likely destinations.

Pages SHOULD preserve back/forward cache eligibility.

Teams MUST track all metrics continuously.

The metrics to collect are Time to First Byte (TTFB), First Contentful Paint
(FCP), LCP, Interaction to Next Paint (INP), Total Blocking Time (TBT), and
Cumulative Layout Shift (CLS).

INP MUST come from real production interactions.

TBT SHOULD be used in realistic, throttled synthetic tests.

Teams SHOULD combine automated tests, audits, and monitoring.

Teams SHOULD separate network and server costs with timing APIs.

Teams SHOULD profile CPU and retained heap before optimizing.

DOMs SHOULD be kept small.

Developers SHOULD batch reads before writes, use containment and delegated
events, and split long tasks.

CSS animation of transforms and opacity is RECOMMENDED.

Animations SHOULD NOT animate layout.

Teams SHOULD test image formats.

JPEG is a candidate for photos and SVG for vectors.

PNG MUST be preferred over GIF for flat, sharp graphics.

Images SHOULD supply dimensions and alternatives, and responsive `srcset` and
`sizes`, or `picture` for art direction.

Images below the fold SHOULD be lazy-loaded.

The LCP image MUST NOT be lazy-loaded.

## Web accessibility

WCAG 2.2 AA is the required baseline.

Pages SHOULD validate their HTML.

Pages SHOULD use semantic structure, logical reading order, page and passage
languages, unique titles, descriptive headings, labels, and clear links.

Navigation, behavior.

Help SHOULD stay consistent.

Sites SHOULD provide two ways to find content.

Sites SHOULD use machine-readable metadata.

Non-text content SHOULD have equivalent text.

Decorative images SHOULD use an empty `alt` attribute.

Inline SVG SHOULD have a title, a description where needed, and
`aria-labelledby`.

Inline SVG SHOULD omit `role="img"` when interactive descendants need
exposure.

Status changes SHOULD be announced through appropriate live regions.

Elements SHOULD expose names, including visible labels, roles, values, and
states.

Video MUST be user-started, with its title, description, and duration
available beforehand.

Recorded and live video with audio SHOULD be captioned.

Recorded audio SHOULD be transcribed.

Silent video SHOULD be described in audio or text.

Autoplay audio over three seconds SHOULD be stoppable or pausable,
independently of the system volume.

The required contrast is 4.5:1 for normal text, and 3:1 for large text,
meaningful graphics, and controls.

Instructions SHOULD NOT rely on sensory characteristics alone.

Pages SHOULD support both orientations, 200% text zoom, custom text spacing,
and one-column reflow at 320 px.

Content shown on hover or focus MUST be dismissible, hoverable, and
persistent.

Pages SHOULD support keyboard-only use, except for inherently freehand tasks.

Pages SHOULD provide skip navigation.

Focus SHOULD be visible and logical, with no traps and no full obstruction.

Character shortcuts SHOULD be remappable or disableable.

Actions SHOULD trigger on release.

Targets MUST be at least 24×24 px.

Pages SHOULD offer single-pointer alternatives to complex gestures, and
alternatives to motion input that can be disabled.

Pages SHOULD NOT impose unnecessary deadlines.

Time limits SHOULD be disableable, adjustable to at least tenfold, or
extendable.

Pages SHOULD warn at least 20 seconds before expiry, with one-action
extension.

Moving or updating content over five seconds SHOULD be pausable, stoppable, or
hideable.

Flashes SHOULD be limited to three per second, unless within safe thresholds.

Pages SHOULD respect reduced-motion preferences.

For neurodiversity, pages SHOULD use readable typography, plain language,
grouped digits, predictable layouts, and limited animation.

Enhanced contrast, signing.

Simplified reading levels are OPTIONAL AAA goals.

Pages SHOULD NOT change context unexpectedly on focus or input.

Pages SHOULD label fields, enable autocomplete, describe errors in text, and
suggest fixes where possible.

Consequential submissions SHOULD allow review, correction, or confirmation.

Pages SHOULD NOT demand repeated entry within a process.

Authentication MUST support paste, password managers, and alternatives to
memorization.

## Fonts

Self-hosted, versioned, long-cached WOFF2 subsets with `unicode-range` are
RECOMMENDED.

Font declarations SHOULD be inlined.

Font imports SHOULD NOT be used.

Critical font subsets SHOULD be preloaded.

`font-display: swap` is RECOMMENDED.

Fallback fonts SHOULD match metrics.

Pages MUST work without custom fonts.

Variable fonts SHOULD be used when they are smaller.

Icon fonts MUST NOT be used.

SVG SHOULD be used instead.

## JavaScript behaviors

One behavior file SHOULD be scoped to one component subtree, including
third-party widgets.

Behaviors SHOULD bind on ready, using `data-js-*` attributes.

Fallback `js-` classes MUST NOT carry styling.

Inline event handlers MUST NOT be used.

Behaviors MUST reinitialize injected content idempotently.

Helpers SHOULD be separate.

Developers SHOULD reuse nodes, and favor `textContent`, templates, batched
insertions, weak references, and removable listeners.

Developers SHOULD use animation frames.

Teams SHOULD build a living pattern library from production components, and
document their states.

Design tokens SHOULD be named by meaning.

Forms SHOULD generate a hidden unique `idempotency_key` at render time.

The key MUST remain stable across resubmissions of one form instance.

Servers SHOULD deduplicate submissions.

Forms SHOULD disable repeat clicks and use POST-redirect-GET.

## CSS layout and typography

Layouts SHOULD prefer intrinsic wrapping, container queries for local space,
and bounded fluid sizing with `clamp()`.

Paragraphs SHOULD be left-aligned.

Text SHOULD NOT be justified or set in all caps.

Line length SHOULD aim for 60–75 characters, using `ch` units.

Balanced wrapping SHOULD be applied to short headings only.

## Responsive design

Every page MUST set the viewport meta tag.

Every page MUST adapt without horizontal scrolling or lost functionality.

Pages SHOULD be built mobile-first, with content-driven breakpoints in `rem`.

## Push notifications

Pages MUST NOT request permission on load, or before a relevant user action.

Pages MUST NOT stack custom prompts and native prompts.

Pages SHOULD explain the content and frequency of notifications, and time
messages to user activity.

Pages MUST provide easy in-app adjustment and revocation.

## Browser support

Teams SHOULD support the last two major releases of browsers that exceed
roughly 1% of actual application traffic.

Pre-release builds MUST NOT define support.

Teams SHOULD detect features directly, use `@supports`, and load polyfills as
needed.

Teams SHOULD retire polyfills when native support suffices.
