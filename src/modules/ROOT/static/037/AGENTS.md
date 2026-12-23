# TS-37: Web Platform APIs

<!--
Compact version of TS-37 for AI agents.

Apply when building or reviewing native web components, browser event handlers,
or client-side HTTP requests. Consult the full standard for details, examples,
and exceptions. The full standard takes precedence over this summary.

Do not invent browser support, host styles, or cross-origin permissions. Flag
missing or ambiguous embedding and accessibility requirements for clarification.

Source: https://kieranpotts.com/standards/037
-->

Web components combine Custom Elements, optional Shadow DOM and HTML templates
and slots for reusable, framework-independent interfaces.

## When to use web components

Choose custom elements for third-party widgets, small self-contained controls,
wrappers, cross-stack design systems, portable demos, buildless projects and
progressive enhancement. Prefer plain HTML or existing framework components
where portability and script resilience add little.

## HTML web components vs. JavaScript web components

Custom elements MUST wrap and enhance existing semantic HTML wherever it can
express the content. A labeled range input can still work if its live readout
script fails. Reserve empty JavaScript-rendered elements for features with no
meaningful HTML representation.

## Shadow DOM

Prefer ordinary Light DOM. Shadow DOM isolates styles within the same document
where unpredictable host CSS or collisions warrant it. Injected HTML lacks
isolation. Frames isolate documents but complicate resizing and form navigation.
Allow time for learning and testing.

Inherited styles can cross the boundary. `rem` still depends on the host root.
For independent sizing, consider local font sizing with `em`. Components MUST
account for breaks in cross-root label and ARIA ID references. Prefer same-root
labels and test with screen readers before relying on emerging `referencetarget`
support.

## Building a custom element

Extend `HTMLElement` and register globally with `customElements.define`. Names
MUST include a hyphen. Handle attachment and initial rendering in
`connectedCallback`, allowing reconnection. Prefer open shadow roots. Closed
mode impedes debugging and provides little security. Leave recognized child
markup available as a fallback without script.

## Limitations

Weigh server rendering, accessibility, routing and tooling constraints before
adoption. Evaluate framework support for Declarative Shadow DOM
(`<template shadowrootmode="open">`) when server rendering matters. Components
SHOULD NOT own page routing. Prefer server-generated pages with optional
enhancement. Treat compiling framework components to custom elements as a
separate project.

## DOM events and HTTP requests

Listeners MUST default to bubbling. Use capture only to observe descent toward
the target. Delegate from ancestors via `event.target`. Only stop propagation
deliberately since this hides events from delegates.

Choose `click` for activation and `mousedown` or `mouseup` for precise timing.
Use `keydown` and `keyup` with `KeyboardEvent.key` for keys. New code MUST NOT
use `keyCode`, `charCode` or `which`. Use `input` for value edits including
paste and `change` for commits. Observe external DOM changes in batches with
`MutationObserver`. Never use legacy DOM mutation events.

New code MUST prefer `fetch` over `XMLHttpRequest`. HTTP errors still resolve,
so explicitly check `response.ok` or `response.status` at every call site.
Exchange data only. Requests MUST NOT supply HTML fragments for insertion.
Prefer initial server-rendered markup and submit forms with `FormData(form)`.

Cross-origin requests need server CORS permission. Credentialed requests MUST
set `credentials: "include"` and servers MUST return the exact origin in
`Access-Control-Allow-Origin`. Handle browser `OPTIONS` preflights for
non-simple requests and anticipate third-party permission changes.
