# TS-27: Markdown

<!--
Compact version of TS-27 for AI agents.

Apply when writing or reviewing Markdown files, repository documentation, and
platform-specific comments. Consult the full standard for details, examples,
and exceptions. The full standard takes precedence over this summary.

Do not invent renderer capabilities or anchor names. Flag uncertain target
dialects and formatting conventions for clarification.

Source: https://kieranpotts.com/standards/027
-->

Markdown keeps short documents readable in source. Prefer AsciiDoc for complex
modular publications. TS-26 covers prose.

## Principles

Prefer CommonMark and the .md extension. Use GitHub Flavored Markdown (GFM) and
other extensions only where supported. Reserve YAML frontmatter for tools
requiring it. Its opening `---` MUST be the first line. Follow TS-30.

Prefer 80-column prose wrapping unless the renderer treats newlines as hard
breaks, as in GitHub comments. Never split links, emphasis, or code spans.
Exceed the width when necessary. Keep headings and table rows on single lines.

## Blocks

Prefer one descriptive level-one title and unique ATX headings surrounded by
blank lines. Use exactly one space after the hashes and never skip levels.
Separate unindented paragraphs with blank lines.

Use hyphens with one space for bullets. Prefer sequential numbers with periods,
adding two spaces before text for complex items. Repeated 1 markers are
allowed. Nested items, continuations, and code fences MUST align consistently
with the parent text. Separate sentence items with blank lines. Keep
punctuation inside bold lead-ins. GFM supports task lists.

Use single backticks inline, doubled with spacing around embedded backticks.
Prefer triple-backtick fences with language identifiers. Outer fences MUST
exceed inner fence length.

Prefix quote lines with `>` and a space, retaining the marker on internal blank
lines. GitHub callouts start with a standalone uppercase keyword such as
`[!NOTE]` in the quote. Prefer outer pipes on GFM tables and align with
separator colons. Escape literal pipes even inside cell code. Precede
horizontal rules with a blank line and prefer three hyphens.

## Inline content

Use underscores for italics except single asterisks within words, double
asterisks for bold, and double tildes for GFM strikethrough. Emphasize short
spans.

Pair bracketed link text with a parenthesized destination or use reference
definitions nearby or at the end. Enclose bare URLs and addresses in angle
brackets. Encode spaces as `%20`. Give explicit paths with extensions, minimize
parent traversal, and verify heading anchors after renaming. Images MUST have
alternative text. Avoid footnotes where broad compatibility is required.

Use hard breaks sparingly with a space and trailing backslash. Avoid invisible
double spaces. Use angle brackets for placeholders in code. Outside code,
square brackets are REQUIRED.

## Escaping and HTML

Backslash-escape literal Markdown syntax only where necessary. Use raw HTML
sparingly. Separate HTML blocks from Markdown by blank lines (REQUIRED) and
avoid indentation. Comments MUST NOT contain confidential material. Consider
linked thumbnails for video.

## Tooling

Prefer markdownlint and CI link checking. Optional formatters MUST agree with
lint and wrapping rules. Configure an 80-column ruler, whitespace highlighting,
spaces for indentation, and one final newline.
