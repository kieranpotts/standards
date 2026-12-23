# TS-30: YAML

<!-- 📝 DRAFT -->

<!--
Compact version of TS-30 for AI agents.

Apply when authoring, parsing, validating, or reviewing YAML documents and
configuration. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent parser versions, implicit types, or accepted extensions. You
SHOULD flag ambiguous values and unknown schema requirements for clarification.

Source: https://kieranpotts.com/standards/030
-->

YAML represents scalar values, mappings, and sequences in human-readable text.

## Overview

YAML SHOULD be used for hand-edited configuration, comments, and multiline
text.

Alternatives are RECOMMENDED for exclusively machine-generated data, strict
exchange contracts, and machine-to-machine communication.

## Specification and versions

YAML SHOULD be written unambiguously for both YAML 1.1 and 1.2, because many
parsers still apply 1.1 implicit typing.

An optional version directive immediately precedes the document start.

## File extensions

`.yaml` is RECOMMENDED for new projects.

An existing `.yml` or `.yaml` convention SHOULD be preserved consistently.

## Document structure

Documents MUST be separated with `---`.

`---` SHOULD be used even for a single document.

The explicit end marker `...` is rarely necessary.

## Indentation

YAML MUST use spaces only, with consistent widths and aligned siblings.

Children SHOULD be indented further than their parents, preferably by two
spaces.

Sequence dashes MAY align with the parent key.

Deeper indentation is RECOMMENDED.

## Scalars and quoting

Plain identifiers are RECOMMENDED.

Strings SHOULD be quoted whenever omitting the quotes would alter their
meaning.

That includes empty or whitespace strings, syntax-sensitive punctuation,
numeric strings, null-like values, and YAML 1.1 booleans such as `NO` and `on`.

Apostrophes inside single quotes SHOULD be doubled.

Double quotes SHOULD be used for backslash escapes.

Block scalars are RECOMMENDED for multiline text.

A pipe preserves line breaks, and a greater-than sign folds ordinary lines.

A minus suffix strips trailing breaks, a plus suffix keeps them all, and the
default clips them.

## Collections and style

Block style is RECOMMENDED for editable mappings and sequences.

Flow style MAY suit short, stable, single-line collections.

Style SHOULD stay consistent within each collection.

## Comments

Comments start with a hash at the start of a line or after whitespace.

Comments SHOULD explain reasons and surprising values.

Essential data SHOULD stay outside comments.

## Anchors, aliases, and merge keys

Anchors and aliases MAY be used within a document for simple repetition, where
supported.

Merge keys are a YAML 1.1 convention.

Local keys override inherited keys, shallowly.

Sensitive settings and access controls SHOULD be spelled out in full.

Templating MAY be considered for complex reuse.

## Types and tags

Quoting is RECOMMENDED over explicit tags.

Unsafe tags, which construct objects or invoke code, MUST NOT occur in
potentially untrusted content.

## Schema validation

JSON Schema is RECOMMENDED for validating parsed structures.

Teams SHOULD reuse established schemas, and apply the same rules in editors
and CI.

## Security

Untrusted YAML MUST use safe loading, restricted to built-in scalar and
collection types.

Size, nesting, or alias expansion SHOULD be limited separately, to bound
resource consumption.

Secrets SHOULD be kept outside YAML.

## Readability and formatting

Authors SHOULD group related keys, minimize diff noise, and explain unusual
decisions.

Authors MAY consider restructuring beyond four or five levels of nesting.

Lines SHOULD stay under 80 columns, except for long values.

## Tooling

yamllint, compatible optional formatting, and the YAML Language Server are
RECOMMENDED.

CI that exercises runtime safe loading is RECOMMENDED.

Editors SHOULD be configured with spaces, visible trailing whitespace, and one
final newline.
