# TS-40: CSS

<!--
Compact version of TS-40 for AI agents.

Apply when writing, reviewing, or organizing CSS for web layouts, components,
and themes. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not invent browser support, class roles, or build conventions. Flag missing
or ambiguous markup, scope, and compatibility constraints for clarification.

Source: https://kieranpotts.com/standards/040
-->

TS-40 defines a CSS architecture separating layout, elements, components and
modifiers to control the cascade across handwritten, preprocessed and generated
styles.

## Overview

A methodology gives teams a shared vocabulary for predictable styling, reuse and
safe changes. Native `@scope`, CSS Modules and CSS-in-JS can isolate selectors.
Authored classes still follow the same naming and responsibility rules.

## Principles of good CSS

Start with cascading defaults for visible elements. Reset deliberately with
`inherit`, `initial`, `unset` (inherit or initial as appropriate), `revert` for
browser defaults or `all` across properties.

CSS MUST remain loosely coupled to markup. Prefer flat selectors resilient to
reordering. Qualify only for genuine type constraints, never interchangeable
elements. Leave modifiers and utilities able to override defaults.

Keep conventions simple and classes predictable and focused. Compose extensions
over changing established bases. Deduplicate meaningful common rules while
allowing coincidental similarities across unrelated components.

Layer enhancements after supported defaults. Avoid vendor prefixes unless
browser support requires them. Prefixes MUST immediately precede standard
properties. Document the affected browsers.

## Class names

Each class MUST serve exactly one role. Use `UPPER_CASE` for layout, `CamelCase`
for components and `lower-case` for modifiers. Never select by ID. Favor durable
content names over literal appearance for layouts and components. Reserve
optional lowercase application namespaces like `app1:NavBar` for shared markup
across independently deployed applications.

Prefer `data-*` JavaScript hooks. Required class hooks MUST use `js-` and stay
outside stylesheets. Dynamic modifiers require `is-` and feature detection
classes require `supports-`.

## Layout

Begin with a mobile-first wireframe. Assign each section a unique `UPPER_CASE`
name. Layout selectors MUST NOT include element types. Use only non-inheriting
structural properties such as position, dimensions, background, borders and
spacing. Layout MUST NOT style content.

Prefer adjacent media queries at content-driven breakpoints in `rem`.
Breakpoints MUST use viewport `min-width` or `max-width`, never device width.
For alternate templates, TS-40 specifically recommends a root qualifier like
`html.SEARCH` despite its general prohibition on type-qualified layout
selectors. Shared sections MAY use `GLOBAL_`. Default layouts MUST work without
modifiers.

Prefer Flexbox for one dimension and CSS Grid for two. Class-based grid systems
MUST NOT build page layout but MAY arrange content inside a section.
Container-query enhancements MUST retain a working baseline.

## Elements

Style headings, prose, links, tables and forms with independent type defaults.
Typography MAY cascade from `body`. Never style sectioning elements, `div` or
`span` directly. Element defaults MUST be independent of context and layout
position. Group shared properties, minimize combinators and enhance mobile
defaults for larger screens and print.

## Components

Recurring patterns MUST form portable components. Prefer full container width
and unopinionated root spacing and backgrounds. Use `div` or suitable blocks
like `ul`. Never wrap components in or build their internals with semantic
sectioning elements. Components and modifiers MUST enhance element defaults
progressively.

Prefix internal modifiers with the lowercase component name and prefer selectors
such as `.Headline .headline-tagline`. Avoid deeper descendants, direct-child
selectors and structural pseudo-classes. Split complex units, prefer composition
and limit inheritance to one tier. Behavior MAY enhance components dynamically.

## Modifiers

Use explicit, narrow lowercase hyphenated names beginning with an alphanumeric
character. Global modifiers MUST include `*`, element variants their type, and
layout variants their section class and lowercase prefix. Component modifiers
also require the lowercase parent prefix. Dynamic names MUST use `is-` plus a
state noun or verb.

Qualify modifiers against targets to resolve specificity. Reserve `!important`
for properties that must resist overrides or deliberate always-winning utilities
such as `.hidden`. Prefer declaring cascade layer order once before rules,
placing all rules in layers with utilities and modifiers last.

## Filesystem

Separate reset, layout, elements and individual components. Automate aggregation
and minification. Prefer universal `box-sizing: border-box` in resets and a
separate print import.

If present, `@charset "UTF-8";` MUST come first, even before comments. Imports
MUST precede all rules except charset. Reset styles MUST come first, elements
before components and layout extensions after default layout. Prefer
alphabetical components.

## Custom properties

Custom properties resolve at render time and participate in inheritance. Declare
shared tokens on `:root` and scope context-specific values locally. Use `var()`
fallbacks for portable components. Override values for theming. Custom
properties MUST NOT replace class conventions for selecting applicable rules.
