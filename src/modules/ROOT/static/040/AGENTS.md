# TS-40: CSS

<!-- 📝 DRAFT -->

<!--
Compact version of TS-40 for AI agents.

Apply when writing, reviewing, or organizing CSS for web layouts, components,
and themes. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent browser support, class roles, or build conventions. You
SHOULD flag missing or ambiguous markup, scope, and compatibility constraints
for clarification.

Source: https://kieranpotts.com/standards/040
-->

TS-40 defines a CSS architecture that separates layout, elements, components,
and modifiers.

The architecture controls the cascade across handwritten, preprocessed, and
generated styles.

## Overview

A methodology gives teams a shared vocabulary for predictable styling, reuse,
and safe changes.

Native `@scope`, CSS Modules, and CSS-in-JS can isolate selectors.

Authored classes still follow the same naming and responsibility rules.

## Principles of good CSS

Styles SHOULD start with cascading defaults for visible elements.

Resets SHOULD be deliberate, using `inherit`, `initial`, `unset` (inherit or
initial as appropriate), `revert` for browser defaults, or `all` across
properties.

CSS MUST remain loosely coupled to markup.

Flat selectors that are resilient to reordering are RECOMMENDED.

Selectors SHOULD be qualified only for genuine type constraints.

Selectors SHOULD NOT be qualified for interchangeable elements.

Modifiers and utilities SHOULD be able to override defaults.

Conventions SHOULD be simple, and classes predictable and focused.

Teams SHOULD compose extensions rather than change established bases.

Teams SHOULD deduplicate meaningful common rules, while allowing coincidental
similarities across unrelated components.

Enhancements SHOULD be layered after supported defaults.

Vendor prefixes SHOULD be avoided unless browser support requires them.

Prefixes MUST immediately precede the standard property.

Teams SHOULD document the affected browsers.

## Class names

Each class MUST serve exactly one role.

Layout classes SHOULD use `UPPER_CASE`, components `CamelCase`, and modifiers
`lower-case`.

Styles MUST NOT select by ID.

Layouts and components SHOULD be named by durable content, rather than literal
appearance.

Optional lowercase application namespaces, such as `app1:NavBar`, SHOULD be
reserved for markup shared across independently deployed applications.

`data-*` JavaScript hooks are RECOMMENDED.

Required class hooks MUST use the `js-` prefix.

Required class hooks MUST stay outside stylesheets.

Dynamic modifiers MUST use the `is-` prefix, and feature detection classes the
`supports-` prefix.

## Layout

Layout SHOULD begin with a mobile-first wireframe.

Each section SHOULD be assigned a unique `UPPER_CASE` name.

Layout selectors MUST NOT include element types.

Layout SHOULD use only non-inheriting structural properties, such as position,
dimensions, background, borders, and spacing.

Layout MUST NOT style content.

Adjacent media queries at content-driven breakpoints in `rem` are RECOMMENDED.

Breakpoints MUST use viewport `min-width` or `max-width`, not device width.

For alternate templates, TS-40 specifically recommends a root qualifier such as
`html.SEARCH`, despite its general prohibition on type-qualified layout
selectors.

Shared sections MAY use `GLOBAL_`.

Default layouts MUST work without modifiers.

Flexbox is RECOMMENDED for one dimension, and CSS Grid for two.

Class-based grid systems MUST NOT build page layout.

Class-based grid systems MAY arrange content inside a section.

Container-query enhancements MUST retain a working baseline.

## Elements

Headings, prose, links, tables.

Forms SHOULD be styled with independent type defaults.

Typography MAY cascade from `body`.

Styles MUST NOT style sectioning elements, `div`, or `span` directly.

Element defaults MUST be independent of context and layout position.

Styles SHOULD group shared properties, minimize combinators, and enhance mobile
defaults for larger screens and print.

## Components

Recurring patterns MUST form portable components.

Components SHOULD take the full container width, with unopinionated root
spacing and backgrounds.

Components SHOULD use `div`, or suitable blocks such as `ul`.

Components MUST NOT be wrapped in semantic sectioning elements.

Components MUST NOT build their internals with them.

Components and modifiers MUST enhance element defaults progressively.

Internal modifiers SHOULD be prefixed with the lowercase component name,
preferring selectors such as `.Headline .headline-tagline`.

Styles SHOULD avoid deeper descendants, direct-child selectors, and structural
pseudo-classes.

Complex units SHOULD be split.

Composition is RECOMMENDED.

Inheritance SHOULD be limited to one tier.

Behavior MAY enhance components dynamically.

## Modifiers

Modifier names SHOULD be explicit, narrow, lowercase, and hyphenated, beginning
with an alphanumeric character.

Global modifiers MUST include `*`.

Element variants MUST include their type.

Layout variants MUST include their section class and lowercase prefix.

Component modifiers MUST also include the lowercase parent prefix.

Dynamic names MUST use `is-` plus a state noun or verb.

Modifiers SHOULD be qualified against their targets, to resolve specificity.

`!important` SHOULD be reserved for properties that must resist overrides, or
for deliberate always-winning utilities such as `.hidden`.

Declaring cascade layer order once, before the rules, is RECOMMENDED, with all
rules placed in layers and with utilities and modifiers last.

## Filesystem

Styles SHOULD be separated into reset, layout, elements, and individual
components.

Aggregation and minification SHOULD be automated.

A universal `box-sizing: border-box` in resets.

A separate print import, are RECOMMENDED.

If present, `@charset "UTF-8";` MUST come first, even before comments.

Imports MUST precede all rules except the charset.

Reset styles MUST come first, elements before components, and layout extensions
after default layout.

Alphabetical ordering of components is RECOMMENDED.

## Custom properties

Custom properties resolve at render time and participate in inheritance.

Shared tokens SHOULD be declared on `:root`, and context-specific values scoped
locally.

Portable components SHOULD use `var()` fallbacks.

Values SHOULD be overridden for theming.

Custom properties MUST NOT replace class conventions for selecting applicable
rules.
