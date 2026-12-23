# TS-39: HTML and SVG

<!-- 📝 DRAFT -->

<!--
Compact version of TS-39 for AI agents.

Apply when authoring, reviewing, or validating production HTML, SVG, embedded
media, and accessible controls. You SHOULD consult the full standard for
details, examples, and exceptions. The full standard takes precedence over this
summary.

You MUST NOT invent browser support, alternative text, or interaction behavior.
You SHOULD flag missing or ambiguous content, compatibility, and accessibility
requirements for clarification.

Source: https://kieranpotts.com/standards/039
-->

TS-39 defines a restricted production subset of HTML, and conventions for
embedded media.

TS-40 (CSS), TS-37 (Web Platform APIs), and TS-18 (Web GUIs) cover the related
topics.

## Fundamentals

Documents MUST use only the elements listed in the standard, unless the
standard is extended.

Authors SHOULD check the full allowlist even for HTML that is valid.

Documents MUST pass W3C validation.

Documents MUST have a coherent source order, applicable semantic sections, and
explicit `html`, `head`, and `body` elements.

`<!DOCTYPE html>` MUST be the very first characters of the document.

Servers MUST serve `Content-Type: text/html; charset=utf-8`.

HTML names SHOULD be lowercase, attribute values double-quoted, and boolean
attributes valueless.

Elements SHOULD be closed explicitly.

Void elements SHOULD end with a space, as in `<br />`.

Markup SHOULD be indented four spaces, with one block per line.

Attributes SHOULD be in alphabetical order.

Literal ampersands, angle brackets.

Attribute quotes MUST be escaped.

Literal UTF-8 is RECOMMENDED for other characters.

IDs MUST be unique, lowercase, hyphenated ASCII, preferably under 15
characters, with owner prefixes for relationships.

## Document head

The head MUST begin with the UTF-8 charset, then viewport metadata.

The head SHOULD be restricted to metadata, links, title, styles, scripts, base,
and no-script directives.

A `base` element SHOULD contain `scheme://domain` only.

Every page MUST have a descriptive title, updated on state changes in
single-page applications.

Titles SHOULD use sentence case within 55–60 characters, adding the application
name for applications.

TS-39 names an en dash as the separator but illustrates an em dash.

Publicly indexed pages MUST have unique descriptions.

Pages SHOULD specify canonical links for ambiguous URLs, a deliberate static
referrer policy, `noindex` where appropriate, and pagination links.

Pages SHOULD NOT rely on keywords for SEO.

Sites SHOULD serve `/favicon.ico` and use `rel="icon"`.

Pages MUST NOT use `shortcut icon`.

Teams MAY consider theme-sensitive SVG icons, Apple touch icons, and
environment variants.

## Text content

Plain headings `h1` through `h3` SHOULD be ordered hierarchically, with no
descending gaps and no adjacent empty peers.

A page SHOULD use one `h1`, unless independent sections each have one.

A link MAY wrap a heading.

Lists MUST have items, visible ordered numbering, and descriptions after each
term.

Lists SHOULD nest at most three levels.

Inline elements SHOULD be used semantically, including `b`, `i`, and `small`.

`hr` SHOULD be reserved for thematic breaks away from headings and section
boundaries.

`pre` SHOULD be reserved for significant whitespace, and `address` for contact
information.

## Tables

Only tabular data qualifies for tables.

Tables SHOULD write `thead`, `tbody`, `tfoot`, and scoped `th` cells
explicitly.

A `caption` is RECOMMENDED for the title or source.

Tables MUST NOT use the `summary` or `border` attributes.

## Hyperlinks

Links MUST resolve without JavaScript, to real RFC 3986 destinations.

Spaces SHOULD be encoded as `%20`.

Internal links SHOULD be base-relative paths, preferably `./` for home.

Internal links SHOULD NOT use `../`.

Canonical paths SHOULD be preserved before fragments.

Links MUST NOT include credentials, non-standard ports, or JavaScript URLs.

Essential information MUST NOT be kept only in `title` attributes.

`rel="external"`, contact forms.

International `tel:` values are RECOMMENDED.

## Forms

Submitted controls SHOULD be enclosed in the form.

An explicit action and method are RECOMMENDED.

Cross-origin actions MUST be absolute.

Uploads MUST use multipart POST, with server-side type verification.

`novalidate` with JavaScript validation is RECOMMENDED.

Servers MUST always validate independently.

Forms SHOULD use appropriate autofill and spellcheck settings.

Forms MUST NOT prevent password paste, or prefill passwords server-side.

Constrained choices are RECOMMENDED: radios for fewer than roughly twelve
options, selects above that, and checkboxes for multiple selections.

Numeric inputs SHOULD be reserved for simple cases.

Forms SHOULD provide alternatives for `range` and `datetime-local`.

Every control MUST be labeled.

Radios and checkboxes SHOULD be wrapped in labels.

Forms SHOULD include hidden unchecked defaults where absence matters.

Fieldsets SHOULD group meaningful sets of controls, including singletons.

Legends are RECOMMENDED for multiple controls.

## Buttons

Buttons SHOULD use `button` with an explicit type of `submit` or `button`.

Pages MUST NOT use reset controls, or button and submit inputs.

Disabling pending actions is RECOMMENDED.

## Images

Referenced material SHOULD be wrapped in `figure`, preferably with one final
`figcaption`.

Every image MUST have `src`, true pixel dimensions, and a purpose-specific
`alt`, which is empty for decoration.

Pages MUST NOT use image maps.

RGB exports SHOULD be compressed just short of visible degradation, aiming
below 25 KB where practical.

Images SHOULD use lowercase extensions and correct MIME types.

Cookie-free hosting, long caching.

Hashed filenames are RECOMMENDED.

WebP images MUST have a JPEG or PNG fallback.

Density `srcset` and `picture` for art direction are RECOMMENDED, with the most
specific sources first.

## Vector graphics

Inline SVG is RECOMMENDED for vector UI.

Linked `.svg` files MUST be self-contained, and served as `image/svg+xml`.

SVG SHOULD preserve XML case, double quotes, four-space indentation, one
element per line, unique IDs, and unspaced empty closures.

SVG MUST have a `viewBox`, dimensions, the SVG namespace, and the XLink
namespace when used.

Version 1.1, shared CSS, CSS animation.

Meaningful titles and descriptions are RECOMMENDED.

Decorative SVG MUST be unfocusable.

## Audio, video, and embedded content

Media SHOULD be block-level, with user-initiated playback only.

Media MUST NOT autoplay or loop.

Media MUST have transcripts, synchronized captions, and descriptions.

Frames SHOULD be sized and titled, and referenced by ID.

Third-party content SHOULD be sandboxed with minimal permissions.

## Scripting and templates

Core content MUST work statically.

Failures of enhancement scripts SHOULD be isolated.

Classes SHOULD be reserved for CSS.

`data-*` attributes SHOULD carry behavior and parameters.

`addEventListener` SHOULD handle events.

Stylesheets SHOULD handle static styling.

Cached external scripts, deferred or independent async, are RECOMMENDED.

`template` and an HTTP Content Security Policy (CSP) are RECOMMENDED.

## Semantics and metadata

Pages SHOULD avoid redundant markup, and banned presentational elements and
attributes.

Optional Schema.org RDFa Lite SHOULD be validated.

Social metadata MAY be considered for shared pages.

Pages SHOULD pair root `lang` and `dir`, mark language changes, and isolate
unknown direction with `bdi`.

## Accessibility

Pages MUST provide keyboard equivalents, including for dragging.

Controls SHOULD match native roles and behavior.

Pages SHOULD start with skip navigation, maintain visible focus, and avoid
positive tab indices.

Modals MUST trap focus, support Escape and an explicit close, and then restore
focus.

Tooltips MUST use `role="tooltip"` and `aria-describedby`, activate on focus,
and dismiss on blur or Escape.

ARIA MUST NOT duplicate native semantics or contradict labels.

ARIA states SHOULD be synchronized.

Invalid fields SHOULD be marked, corrections described, and status announced
politely.

Pages SHOULD use one main landmark.

TS-39 forbids nested navigation landmarks, yet suggests a nested `nav` for
submenus. The two conflict.

Automation SHOULD be supplemented with keyboard and screen reader tests.

Pages SHOULD check contrast (4.5:1 for ordinary text, 3:1 for large text and
controls), 200% zoom, 320 px reflow, spacing overrides, motion alternatives,
timing controls, and review of consequential submissions.
