# TS-28: AsciiDoc

<!-- 📝 DRAFT -->

<!--
Compact version of TS-28 for AI agents.

Apply when writing or publishing AsciiDoc with Asciidoctor, Antora, or PDF
tooling. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent resource IDs, anchors, or installed extensions. You SHOULD
flag unknown rendering targets and build dependencies for clarification.

Source: https://kieranpotts.com/standards/028
Reference implementation: https://asciidoctor.org/
-->

AsciiDoc is RECOMMENDED for technical writing, including modular publications,
cross-references, and conditional material.

TS-26 (Technical Writing Style Guide) covers prose.

## Principles

Native AsciiDoc syntax and `.adoc` files are RECOMMENDED.

The `.asciidoc` extension MAY be used.

The `.ad` and `.asc` extensions MUST NOT be used.

Prose SHOULD be wrapped at 80 columns, including lists and admonitions.

Wrapping MUST NOT split links, cross-references, or formatted spans.

Titles, attribute entries, comments.

Table cells SHOULD be left unwrapped.

Verbatim and verse lines SHOULD be preserved.

## Document structure

A document SHOULD have at most one document title.

The document header MUST NOT contain blank lines.

One block of document attributes beneath the title is RECOMMENDED.

Body attributes SHOULD be grouped contiguously before use.

Titles SHOULD be in sentence case, without terminal punctuation.

Heading levels, written with equals signs, SHOULD increase one step at a time.

Outside Antora, the table of contents SHOULD be configured with the `toc`
attribute.

Includes resolve before parsing.

Level offsets SHOULD be used for nested sections.

Attribute presence or absence SHOULD be tested with `ifdef` or `ifndef`.

`ifeval` SHOULD be reserved for value comparisons.

Every conditional MUST be closed with `endif`.

Line comments SHOULD use double slashes.

Comment blocks SHOULD be delimited with four slashes.

## Blocks

Opening and closing delimiter lengths MUST match.

Outer delimiters SHOULD be lengthened for nesting.

Blocks SHOULD be separated by blank lines, with metadata kept adjacent to its
block.

Block titles SHOULD be prefixed with a dot and no space.

Bullets SHOULD use asterisks, repeated for nesting.

Ordered lists SHOULD use explicit numbers, with lowercase letters at the next
level.

Description lists SHOULD use double colons.

Checklists SHOULD use bracketed checkboxes.

Items that are sentences SHOULD be spaced out.

Punctuation SHOULD stay inside bold lead-ins.

Continuation blocks SHOULD be attached with a standalone plus.

Listing blocks SHOULD use four hyphens with a source style and language,
including `plaintext`, `console` for prompts, or `bash` for shell scripts.

Literal blocks SHOULD use four dots.

Example blocks and complex admonitions SHOULD use equals signs.

Sidebars SHOULD use asterisks.

Quotes or verse SHOULD use underscores.

Passthrough blocks SHOULD use plus signs.

Open blocks SHOULD use two hyphens.

Markdown quotes SHOULD NOT be used.

Quotes MUST NOT be delimited with double quotation marks.

Rules SHOULD use three apostrophes.

Tables SHOULD have headers and proportional column widths.

Longer cells SHOULD be on separate lines.

Each cell MUST occupy one source line.

The `a` style SHOULD be used for block content in cells.

Literal pipes SHOULD be escaped.

Every image MUST have alternative text, double-quoted if it contains commas.

Large captioned graphics MUST be block images.

## Inline content

Bold SHOULD use single asterisks, italics underscores, and monospace
backticks.

Doubled marks SHOULD be used only where single marks fail.

Straight quotation marks SHOULD be used.

Writers SHOULD escape only necessary syntax, including literal opening braces
and directives that would otherwise execute.

An external URL and its bracketed text SHOULD be kept together.

Link-prefixed attributes are RECOMMENDED for reusable destinations.

In-page references MUST target explicit anchor IDs, placed directly above
their targets.

Cross-document references MUST use the `xref` macro, targeting source
documents.

Bold SHOULD be applied inside link brackets.

The `experimental` attribute SHOULD be enabled for keyboard, button, and menu
macros.

Footnote macros SHOULD be used for automatic numbering.

Hard breaks, written as a space then a plus, SHOULD be reserved for meaningful
line endings.

## Toolchain

In Antora, a documentation site generator, modules SHOULD be organized into
pages, partials, examples, images, and attachments.

The shortest unambiguous resource ID is RECOMMENDED.

Pages SHOULD be cross-referenced by resource ID.

Include targets require the family, though relative sibling imports MAY be
used inside partials.

Reusable included material SHOULD be stored in partials or examples.

Navigation and shared component attributes SHOULD be configured in the
descriptor.

Contents generation SHOULD be left to Antora.

For PDF output, `%unbreakable` SHOULD be appended directly to a block style.

For PDF output, `%unbreakable` MUST NOT be placed before it as a separate entry.

Consecutive blocks SHOULD be grouped in an open block to keep them together.

Teams SHOULD NOT use unnecessary implementation-specific extensions.

Maintained extensions are RECOMMENDED.

Build dependencies MUST be documented.

Diagram source as text is RECOMMENDED, retained alongside rendered files where
necessary.

Builds SHOULD fail on warnings.

CI SHOULD check external links.

Editors SHOULD be configured with spaces, an 80-column ruler, trailing
whitespace highlighting, and one final newline.
