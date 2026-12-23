# TS-26: Technical Writing Style Guide

<!-- 📝 DRAFT -->

<!--
Compact version of TS-26 for AI agents.

Apply when writing, editing, or reviewing technical prose in any source format.
You SHOULD consult the full standard for details, examples, and exceptions. The
full standard takes precedence over this summary.

You MUST NOT invent terminology, citations, or publication dates. You SHOULD
flag unclear audience expectations and house conventions for clarification.

Source: https://kieranpotts.com/standards/026
-->

This standard is an alphabetical reference for writing prose in technical
documents.

TS-25 (Technical Documentation) covers documentation structure and lifecycle.

TS-27 (Markdown) and TS-28 (AsciiDoc) cover source markup.

## "a", "an"

Writers SHOULD choose "a" or "an" by sound, including before abbreviations.

## Abbreviations and acronyms

Writers SHOULD expand an unfamiliar term once, with the short form in
parentheses.

Writers SHOULD NOT invent abbreviations.

Writers SHOULD NOT use periods in capitalized abbreviations.

Writers SHOULD NOT use unnecessary articles before standalone acronyms.

## Active voice

Writers SHOULD prefer active voice.

Writers SHOULD name the actor.

## Admonitions

Writers SHOULD use admonitions sparingly.

NOTE adds context. TIP offers shortcuts. IMPORTANT conveys essentials. WARNING
flags serious harm. CAUTION flags lesser risks.

## Apostrophes

Writers SHOULD write Chris's, servers', APIs, 2020s, and three weeks' notice.

## Attributions

Writers SHOULD name sources.

Where no citation is needed, writers SHOULD state claims directly.

## Citations

Superscript numbers with bidirectional note links are RECOMMENDED.

Bibliography citations SHOULD use a parenthetical author and year.

A bibliography entry SHOULD give the author, the known year in parentheses, an
italic title, and the publication.

For two or three authors, the entry SHOULD list the surnames.

For larger groups, it SHOULD use the first surname plus "et al."

Entries SHOULD identify anthology editors.

Bibliographies MUST sort by surname or organization, ignoring leading
articles, and then by title.

Writers SHOULD generally cite publishers for blogs and news.

Writers SHOULD add journal issue and pages.

Online, titles SHOULD be linked.

In print, full URLs SHOULD be appended.

## Code blocks

Code blocks SHOULD specify the language where possible.

Lines SHOULD be kept narrow.

Shell prompts SHOULD be omitted, unless the block also shows output.

Copied multiline commands MUST escape newlines with trailing backslashes.

## Collective nouns

Writers SHOULD use the singular for groups acting together and for data.

Writers SHOULD use the plural for individual members.

Writers SHOULD stay consistent.

## Colons

Colons SHOULD be reserved for short inline lists, single-word example labels,
and bold key-value labels.

Sentences that introduce blocks SHOULD end with periods.

## Commas

Writers SHOULD use serial commas, and commas after introductory clauses.

Writers SHOULD NOT write comma splices.

## Contractions

Writers MAY use contractions where natural.

## Dangling participles

The actor in an opening phrase SHOULD match the sentence subject.

## Dashes

Writers SHOULD use unspaced en dashes for ranges, and occasional spaced em
dashes for asides.

## Dates and times

Writers SHOULD use ISO dates and 24-hour time.

Where necessary, writers MAY use forms like 2:30pm and 1am, consistently.

## eg. and ie.

Writers SHOULD write "eg." and "ie." without following commas, or spell them
out.

## Emphasis (bold and italics)

Bold SHOULD mark controls, defined terms, and list lead-ins.

Writers SHOULD italicize individual words sparingly.

Writers SHOULD NOT stack emphasis.

## Exclamation marks

Writers SHOULD NOT use exclamation marks.

## Figures, tables, and examples

Text SHOULD reference figure numbers or captions instead of positions.

Examples SHOULD be paired, one per line, with ✅ first, and ❌ marking every bad
example.

## Filler words

Writers SHOULD cut padding and shorten wordy phrases.

## Footnotes and endnotes

Notes SHOULD be numbered throughout the document.

A note MUST provide more than a URL.

## Foreign words

Writers SHOULD italicize unassimilated foreign expressions.

Writers SHOULD check dictionaries for loanwords.

## Gerunds

Writers SHOULD use possessives before gerunds when emphasizing the action.

## Grammatical person

Writers SHOULD address readers as "you".

"We" SHOULD be reserved for the positions of the author or team.

## Headings

Headings SHOULD be descriptive and in sentence case.

Headings SHOULD go no deeper than level four.

Headings SHOULD NOT skip levels.

Headings SHOULD NOT have inline styling.

Question headings SHOULD be reserved for FAQs.

## Hyphenation

Writers SHOULD hyphenate ambiguous preceding modifiers.

Following modifiers, -ly adverbs, and numeral-unit pairs are exempt.

Established compounds SHOULD be closed.

## Inclusive language

Writers SHOULD prefer accepted neutral terms, singular "they", and people's own
pronouns.

## Instructional steps

Steps SHOULD be sequenced chronologically, using device-independent verbs.

## Language

Writers SHOULD use plain American English.

Writers SHOULD respect the reader's expertise.

Writers SHOULD NOT use cultural idioms.

## Line wrapping

Documentation SHOULD specify one wrapping approach per markup language.

Existing wrapping SHOULD be preserved.

Wrapping SHOULD be applied consistently within files.

Tooling MUST be aligned with the documented approach.

## Links

Links SHOULD describe stable, canonical destinations.

## Lists

Ordered items SHOULD be numbered, and other items bulleted.

Items SHOULD be parallel and capitalized.

Periods SHOULD be used for sentence items only.

Bold lead-ins SHOULD include their final period or key-value colon.

Lists SHOULD have at most two levels.

## Monospace

Literal input and output SHOULD be marked as monospace, without additional
emphasis.

## Numbers

Writers SHOULD spell out zero through nine and first through ninth.

Writers SHOULD use digits for larger numbers, measurements, and versions.

Thousands SHOULD be grouped with commas.

From a million upward, writers SHOULD use an unambiguous m or bn, with at most
one decimal.

From a million upward, writers SHOULD spell the number out for living beings.

Modifying fractions SHOULD be hyphenated.

Absolute percentage differences SHOULD be expressed in percentage points.

## Placeholders

Replaceable values SHOULD be enclosed in angle brackets, unless a formal syntax
differs.

## Question marks

Question marks SHOULD be reserved for direct questions to readers.

## Quotation marks

Writers SHOULD use straight double quotes, with singles for nesting.

Writers SHOULD quote mentioned words.

External punctuation SHOULD stay outside the quotes, except in dialogue.

Backticks MUST NOT appear inside quoted prose strings.

## Requirements levels

Requirements MUST capitalize the RFC 2119 keywords.

A document MUST declare the meanings of the keywords near its start.

A collection of documents MAY declare them once on the front page.

## Semicolons

Writers SHOULD prefer separate sentences.

Semicolons SHOULD be reserved for short inline list items or closely related
clauses.

## Sentences and paragraphs

Writers SHOULD prefer one idea per sentence.

Writers SHOULD vary sentence lengths.

Writers SHOULD use fragments only deliberately.

## Significance claims

Writers SHOULD show importance through concrete facts.

## Split infinitives

Writers MAY split infinitives to avoid awkward wording.

## Standards

Writers SHOULD specify the version of a standard.

## Subjunctive mood

Writers SHOULD use the subjunctive for hypotheticals, counterfactuals, and
wishes.

## Tense

Writers SHOULD describe current behavior in the present tense, and future
consequences in the future tense.

## Terminology

Writers SHOULD use one plain term per concept, and maintain a glossary.

"internet", "web", "website".

"world wide web" SHOULD be lowercase, outside names.

## "That" and "which"

Writers SHOULD use "that" for restrictive clauses.

Writers SHOULD use comma-delimited "which" for incidental information.

## Titles of works

Standalone works SHOULD be italicized and in title case.

Writers SHOULD respect deliberate published capitalization.

## Tone

Writers SHOULD stay factual.

Writers SHOULD NOT use marketing language or inflated diction.

## Trailing participial clauses

Writers SHOULD cut trailing -ing clauses that add no new facts.

## Units of measure

Writers SHOULD use consistent SI units, separated from numbers by spaces,
except for percentages and degrees.

Writers MAY add customary conversions at first mention where useful,
preserving precision.
