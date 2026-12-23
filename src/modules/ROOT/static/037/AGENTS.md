# TS-37: Web Platform APIs

<!-- 📝 DRAFT -->

<!--
Compact version of TS-37 for AI agents.

Apply when building or reviewing native web components, browser event handlers,
or client-side HTTP requests. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent browser support, host styles, or cross-origin permissions.
You SHOULD flag missing or ambiguous embedding and accessibility requirements
for clarification.

Source: https://kieranpotts.com/standards/037
-->

Web components combine Custom Elements, optional Shadow DOM, and HTML templates
and slots, to build reusable, framework-independent interfaces.

## When to use web components

Custom elements SHOULD be chosen for third-party widgets, small self-contained
controls, wrappers, cross-stack design systems, portable demos, buildless
projects, and progressive enhancement.

Plain HTML or existing framework components are RECOMMENDED where portability
and script resilience add little.

## HTML web components vs. JavaScript web components

Custom elements MUST wrap and enhance existing semantic HTML wherever it can
express the content.

For example, a labeled range input can still work if the script for its live
readout fails.

Empty, JavaScript-rendered elements SHOULD be reserved for features that have
no meaningful HTML representation.

## Shadow DOM

Ordinary Light DOM is RECOMMENDED.

Shadow DOM isolates styles within the same document, where unpredictable host
CSS or collisions warrant it.

Injected HTML lacks isolation.

Frames isolate documents, but complicate resizing and form navigation.

Teams SHOULD allow time for learning and testing.

Inherited styles can cross the Shadow DOM boundary.

`rem` units still depend on the host root.

For independent sizing, teams MAY consider local font sizing with `em`.

Components MUST account for breaks in cross-root label and ARIA ID references.

Same-root labels are RECOMMENDED.

Teams SHOULD test with screen readers before relying on emerging
`referencetarget` support.

## Building a custom element

A custom element SHOULD extend `HTMLElement` and register globally with
`customElements.define`.

Names MUST include a hyphen.

Attachment and initial rendering SHOULD be handled in `connectedCallback`,
allowing for reconnection.

Open shadow roots are RECOMMENDED, because closed mode impedes debugging and
provides little security.

Recognized child markup SHOULD remain available as a fallback without script.

## Limitations

Teams SHOULD weigh server rendering, accessibility, routing, and tooling
constraints before adoption.

Where server rendering matters, teams SHOULD evaluate framework support for
Declarative Shadow DOM, written as `<template shadowrootmode="open">`.

Components SHOULD NOT own page routing.

Server-generated pages with optional enhancement are RECOMMENDED.

Compiling framework components to custom elements SHOULD be treated as a
separate project.

## DOM events and HTTP requests

Listeners MUST default to bubbling.

Capture SHOULD be used only to observe descent toward the target.

Code SHOULD delegate from ancestors via `event.target`.

Code SHOULD stop propagation only deliberately, because it hides events from
delegates.

`click` SHOULD be used for activation, and `mousedown` or `mouseup` for precise
timing.

`keydown` and `keyup`, with `KeyboardEvent.key`, SHOULD be used for keys.

New code MUST NOT use `keyCode`, `charCode`, or `which`.

`input` SHOULD be used for value edits, including paste, and `change` for
commits.

Code SHOULD observe external DOM changes in batches, with `MutationObserver`.

Code MUST NOT use legacy DOM mutation events.

New code MUST prefer `fetch` over `XMLHttpRequest`.

HTTP errors still resolve in `fetch`, so code MUST explicitly check
`response.ok` or `response.status` at every call site.

Requests SHOULD exchange data only.

Requests MUST NOT supply HTML fragments for insertion.

Initial server-rendered markup is RECOMMENDED, with forms submitted using
`FormData(form)`.

Cross-origin requests need server CORS (cross-origin resource sharing)
permission.

Credentialed requests MUST set `credentials: "include"`.

Servers MUST return the exact origin in `Access-Control-Allow-Origin` for
credentialed requests.

Servers SHOULD handle browser `OPTIONS` preflights for non-simple requests.

Clients SHOULD anticipate third-party permission changes.
