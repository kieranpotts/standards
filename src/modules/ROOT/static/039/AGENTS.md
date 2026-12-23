# TS-39: HTML and SVG

<!--
Compact version of TS-39 for AI agents.

Apply when authoring, reviewing, or validating production HTML, SVG, embedded
media, and accessible controls. Consult the full standard for details, examples,
and exceptions. The full standard takes precedence over this summary.

Do not invent browser support, alternative text, or interaction behavior. Flag
missing or ambiguous content, compatibility, and accessibility requirements for
clarification.

Source: https://kieranpotts.com/standards/039
-->

TS-39 defines a restricted production subset of HTML and conventions for
embedded media. Consult TS-40 for CSS, TS-37 for browser APIs and TS-18 for web
GUIs.

## Fundamentals

Only listed elements are permitted unless the standard is extended. Check the
full allowlist even for valid HTML. Require W3C validation, coherent source
order, applicable semantic sections, explicit `html`, `head` and `body`, and
`<!DOCTYPE html>` at the very first character. Serve
`Content-Type: text/html; charset=utf-8`.

Use lowercase HTML names, double-quoted values, valueless booleans, explicit
closures and spaced void endings (`<br />`). Indent four spaces, one block per
line. Prefer alphabetical attributes. Escape literal ampersands, angle brackets
and attribute quotes. Prefer literal UTF-8 otherwise. IDs MUST be unique
lowercase hyphenated ASCII, preferably under 15 characters with owner prefixes
for relationships.

## Document head

Begin with UTF-8 charset then viewport metadata (REQUIRED). Restrict the head to
metadata, links, title, styles, scripts, base and no-script directives. Prefer a
base with `scheme://domain` only.

Every page needs a descriptive title updated on SPA state changes. Prefer
sentence case within 55–60 characters, adding the application name for apps.
TS-39 names an en dash but illustrates an em dash as separator.

Publicly indexed pages require unique descriptions. Specify canonical links for
ambiguous URLs, deliberate static referrer policy, `noindex` where appropriate
and pagination links. Never rely on keywords for SEO. Serve `/favicon.ico` using
`rel="icon"`, never `shortcut icon`. Consider theme-sensitive SVG, Apple touch
icons and environment variants.

## Text content

Order plain headings `h1` through `h3` hierarchically without descending gaps or
adjacent empty peers. Use one `h1` unless independent sections each have one. A
link MAY wrap a heading.

Lists require items, visible ordered numbering and descriptions after each term.
Prefer at most three nesting levels. Use inline elements semantically, including
`b`, `i` and `small`. Reserve `hr` for thematic breaks away from headings and
section boundaries, `pre` for significant whitespace and `address` for contact
information.

## Tables

Only tabular data qualifies. Write `thead`, `tbody`, `tfoot` and scoped `th`
cells explicitly. Prefer `caption` for title or source. Never use `summary` or
`border` attributes.

## Hyperlinks

Links MUST resolve without JavaScript to real RFC 3986 destinations. Encode
spaces as `%20`. Use internal base-relative paths, preferably `./` for home,
never `../`. Preserve canonical paths before fragments. Exclude credentials,
non-standard ports and JavaScript URLs. Keep essential information outside
`title`. Prefer `rel="external"`, contact forms and international `tel:` values.

## Forms

Enclose submitted controls. Prefer explicit action and method. Cross-origin
actions MUST be absolute. Uploads require multipart POST and server type
verification. Prefer `novalidate` with JavaScript validation. Always validate
independently server-side.

Use appropriate autofill and spellcheck. Never prevent password paste or prefill
passwords server-side. Prefer constrained choices, radios below roughly twelve
options, selects above and checkboxes for multiple selections. Reserve numeric
inputs for simple cases. Provide alternatives for `range` and `datetime-local`.

Label every control. Wrap radios and checkboxes in labels. Include hidden
unchecked defaults where absence matters. Use fieldsets for meaningful groups
including singletons and preferably legends for multiple controls.

## Buttons

Use `button` with explicit type `submit` or `button`. Never use reset controls
or button/submit inputs. Prefer disabling pending actions.

## Images

Wrap referenced material in `figure`, preferably with one final `figcaption`.
Every image requires `src`, true pixel dimensions and purpose-specific `alt`
(empty for decoration). Never use image maps.

Compress RGB exports just short of visible degradation, aiming below 25 KB where
practical. Use lowercase extensions and correct MIME types. Prefer cookie-free
hosting, long caching and hashed filenames. WebP requires JPEG or PNG fallback.
Favor density `srcset` and `picture` for art direction, specific sources first.

## Vector graphics

Prefer inline SVG for vector UI. Linked `.svg` files MUST be self-contained and
served as `image/svg+xml`. Preserve XML case, double quotes, four spaces, one
element per line, unique IDs and unspaced empty closures. Require `viewBox`,
dimensions, SVG namespace and XLink namespace when used. Prefer version 1.1,
shared CSS, CSS animation and meaningful titles and descriptions. Decorative SVG
MUST stay unfocusable.

## Audio, video, and embedded content

Use block media with user-initiated playback only. Never autoplay or loop.
Provide transcripts, synchronized captions and descriptions. Size and title
frames, reference by ID and sandbox third-party content with minimal
permissions.

## Scripting and templates

Core content MUST work statically. Isolate enhancement failures. Reserve classes
for CSS. Use `data-*` for behavior and parameters, `addEventListener` for events
and stylesheets for static styling. Prefer cached external deferred or
independent async scripts, `template` and HTTP CSP.

## Semantics and metadata

Avoid redundant markup and banned presentational elements and attributes.
Validate optional Schema.org RDFa Lite. Consider social metadata for shared
pages. Pair root `lang` and `dir`, mark language changes and isolate unknown
direction with `bdi`.

## Accessibility

Require keyboard equivalents including dragging. Match native roles and
behavior. Start with skip navigation, maintain visible focus and avoid positive
tab indices. Trap modal focus, support Escape and explicit close, then restore
focus. Tooltips require `role="tooltip"`, `aria-describedby`, focus activation
and blur or Escape dismissal.

Never duplicate native semantics or contradict labels. Synchronize ARIA states,
mark invalid fields, describe corrections and announce status politely. Use one
main landmark. TS-39 forbids nested navigation landmarks yet suggests a nested
`nav` for submenus.

Supplement automation with keyboard and screen reader tests. Check contrast
(4.5:1 ordinary text, 3:1 large text and controls), 200% zoom, 320 px reflow,
spacing overrides, motion alternatives, timing controls and review of
consequential submissions.
