# TS-27: Markdown

<!-- 📝 DRAFT -->

<!--
Compact version of TS-27 for AI agents.

Apply when writing or reviewing Markdown files, repository documentation, and
platform-specific comments. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent renderer capabilities or anchor names. You SHOULD flag
uncertain target dialects and formatting conventions for clarification.

Source: https://kieranpotts.com/standards/027
-->

Markdown keeps short documents readable in source form.

AsciiDoc is RECOMMENDED for complex, modular publications.

TS-26 (Technical Writing Style Guide) covers prose.

## Principles

CommonMark and the `.md` extension are RECOMMENDED.

GitHub Flavored Markdown (GFM) and other extensions SHOULD be used only where
the target platform supports them.

YAML frontmatter SHOULD be reserved for tools that require it.

The opening `---` of frontmatter MUST be the first line of the file.

Frontmatter SHOULD follow TS-30 (YAML).

Prose SHOULD be wrapped at 80 columns, unless the renderer treats newlines as
hard breaks, as in GitHub comments.

Wrapping MUST NOT split links, emphasis, or code spans.

A line MAY exceed the width when necessary.

Headings and table rows SHOULD each stay on a single line.

## Blocks

A document SHOULD have one descriptive level-one title.

Headings SHOULD be unique ATX headings surrounded by blank lines.

A heading SHOULD have exactly one space after the hashes.

Levels SHOULD NOT be skipped.

Unindented paragraphs SHOULD be separated by blank lines.

Bullets SHOULD use hyphens with one space.

Sequential numbers with periods are RECOMMENDED for ordered lists, with two
spaces before the text for complex items.

Repeated `1` markers MAY be used.

Nested items, continuations.

Code fences MUST align consistently with the parent text.

Items that are sentences SHOULD be separated by blank lines.

Punctuation SHOULD stay inside bold lead-ins.

GFM supports task lists.

Inline code SHOULD use single backticks, doubled with spacing around embedded
backticks.

Triple-backtick fences with language identifiers are RECOMMENDED.

Outer fences MUST be longer than inner fences.

Quote lines SHOULD be prefixed with `>` and a space, retaining the marker on
internal blank lines.

GitHub callouts start with a standalone uppercase keyword, such as `[!NOTE]`,
in the quote.

GFM tables SHOULD have outer pipes.

GFM tables SHOULD be aligned with separator colons.

Literal pipes SHOULD be escaped, even inside cell code.

A horizontal rule SHOULD be preceded by a blank line.

A horizontal rule SHOULD use three hyphens.

## Inline content

Italics SHOULD use underscores, except for single asterisks within words.

Bold SHOULD use double asterisks.

GFM strikethrough SHOULD use double tildes.

Emphasis SHOULD be applied to short spans.

Links SHOULD pair bracketed link text with a parenthesized destination, or use
reference definitions nearby or at the end of the document.

Bare URLs and addresses SHOULD be enclosed in angle brackets.

Spaces in destinations SHOULD be encoded as `%20`.

Destinations SHOULD be explicit paths with extensions, minimizing parent
traversal.

Heading anchors SHOULD be verified after renaming.

Images MUST have alternative text.

Footnotes SHOULD NOT be used where broad compatibility is required.

Hard breaks SHOULD be used sparingly, with a trailing backslash. A space MAY
precede the backslash.

Writers SHOULD NOT use invisible double spaces for line breaks.

Placeholders in code SHOULD use angle brackets.

Outside code, placeholders MUST use square brackets.

## Escaping and HTML

Literal Markdown syntax SHOULD be backslash-escaped only where necessary.

Raw HTML SHOULD be used sparingly.

HTML blocks MUST be separated from Markdown by blank lines.

HTML blocks SHOULD NOT be indented.

HTML comments MUST NOT contain confidential material.

Linked thumbnails MAY be considered for video.

## Tooling

markdownlint and CI link checking are RECOMMENDED.

Optional formatters MUST agree with the lint and wrapping rules.

Editors SHOULD be configured with an 80-column ruler, whitespace highlighting,
spaces for indentation, and one final newline.
