# TS-28: AsciiDoc

<!--
Compact version of TS-28 for AI agents.

Apply when writing or publishing AsciiDoc with Asciidoctor, Antora, or PDF
tooling. Consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

Do not invent resource IDs, anchors, or installed extensions. Flag unknown
rendering targets and build dependencies for clarification.

Source: https://kieranpotts.com/standards/028
Reference implementation: https://asciidoctor.org/
-->

AsciiDoc is recommended for technical writing, including modular publications,
cross-references, and conditional material. TS-26 covers prose.

## Principles

Prefer native AsciiDoc syntax and .adoc files. The .asciidoc extension is
allowed. Never use .ad or .asc.

Prefer 80-column prose wrapping, including lists and admonitions. Never split
links, cross-references, or formatted spans. Leave titles, attribute entries,
comments, and table cells unwrapped. Preserve verbatim and verse lines.

## Document structure

Allow at most one document title. Never insert blank lines inside the header.
Prefer one block of document attributes beneath the title. Group body
attributes contiguously before use. Write sentence-case titles without terminal
punctuation. Increase heading levels one step at a time using equals signs.

Configure contents with the toc attribute outside Antora. Includes resolve
before parsing. Use level offsets for nested sections. Test attribute presence
or absence with ifdef or ifndef and reserve ifeval for value comparisons. Close
every conditional with endif. Use double slashes for line comments and four
slashes to delimit comment blocks.

## Blocks

Match opening and closing delimiter lengths. Lengthen outer delimiters for
nesting. Separate blocks with blank lines but keep metadata adjacent to its
block. Prefix block titles with a dot and no space.

Use asterisks for bullets, repeating them for nesting. Write explicit numbers
and lowercase letters at the next level. Use double colons for description
lists and bracketed checkboxes for checklists. Space out sentence items. Put
punctuation inside bold lead-ins. Attach continuation blocks with a standalone
plus.

Use four hyphens for listings with a source style and language, including
plaintext, console for prompts, or bash for shell scripts. Use four dots for
literals, equals signs for examples and complex admonitions, asterisks for
sidebars, underscores for quotes or verse, and plus signs for passthrough. Use
two hyphens for open blocks. Avoid Markdown quotes and never delimit quotes
with double quotation marks. Use three apostrophes for rules.

Prefer table headers, proportional column widths, and separate lines for longer
cells. Each cell MUST occupy one source line. Use the a style for block content
and escape literal pipes. Give every image alternative text, double-quoted if
it contains commas. Large captioned graphics MUST be block images.

## Inline content

Use single asterisks for bold, underscores for italics, and backticks for
monospace. Double marks only where single marks fail. Use straight quotation
marks. Escape only necessary syntax, including literal opening braces and
directives that would otherwise execute.

Keep external URL and bracketed text together. Prefer link-prefixed attributes
for reusable destinations. In-page references MUST target explicit anchor IDs
placed directly above their targets. Cross-document references MUST use the
xref macro targeting source documents. Apply bold inside link brackets.

Enable the experimental attribute for keyboard, button, and menu macros. Use
footnote macros for automatic numbering. Reserve hard breaks (space then plus)
for meaningful line endings.

## Toolchain

In Antora, organize modules into pages, partials, examples, images, and
attachments. Prefer the shortest unambiguous resource ID. Cross-reference pages
by resource ID. Include targets require the family, with relative sibling
imports allowed inside partials. Store reusable included material in partials
or examples. Configure navigation and shared component attributes in the
descriptor. Leave contents generation to Antora.

For PDF, append `%unbreakable` directly to a block style, never before it as a
separate entry. Group consecutive blocks in an open block to keep them
together.

Avoid unnecessary implementation-specific extensions. Prefer maintained ones
and document build dependencies (REQUIRED). Prefer diagram source as text,
retaining it alongside rendered files where necessary. Fail builds on warnings
and check external links in CI. Configure spaces, an 80-column ruler, trailing
whitespace highlighting, and one final newline.
