# TS-30: YAML

<!--
Compact version of TS-30 for AI agents.

Apply when authoring, parsing, validating, or reviewing YAML documents and
configuration. Consult the full standard for details, examples, and exceptions.
The full standard takes precedence over this summary.

Do not invent parser versions, implicit types, or accepted extensions. Flag
ambiguous values and unknown schema requirements for clarification.

Source: https://kieranpotts.com/standards/030
-->

YAML represents scalar values, mappings, and sequences in human-readable text.

## Overview

Use YAML for hand-edited configuration, comments, and multiline text. Prefer
alternatives for exclusively machine-generated data, strict exchange contracts,
and machine-to-machine communication.

## Specification and versions

Write unambiguously for both YAML 1.1 and 1.2. Many parsers still apply 1.1
implicit typing. An optional version directive immediately precedes the
document start.

## File extensions

Prefer .yaml for new projects. Preserve an existing .yml or .yaml convention
consistently.

## Document structure

Separate documents with `---` (REQUIRED) and prefer it even for one document.
The explicit end marker `...` is rarely necessary.

## Indentation

Use spaces only with consistent widths and aligned siblings (REQUIRED). Indent
children further, preferably by two spaces. Sequence dashes MAY align with the
parent key but deeper indentation is preferred.

## Scalars and quoting

Prefer plain identifiers. Quote strings whenever omission would alter meaning,
including empty or whitespace strings, syntax-sensitive punctuation, numeric
strings, null-like values, and 1.1 booleans such as `NO` and `on`. Double
apostrophes inside single quotes. Use double quotes for backslash escapes.

Prefer block scalars for multiline text. A pipe preserves breaks and a
greater-than sign folds ordinary lines. Strip trailing breaks with a minus
suffix, keep all with plus, or clip by default.

## Collections and style

Prefer block style for editable mappings and sequences. Flow style MAY suit
short, stable single-line collections. Stay consistent within each collection.

## Comments

Start comments with a hash at line start or after whitespace. Explain reasons
and surprising values. Keep essential data outside comments.

## Anchors, aliases, and merge keys

Use anchors and aliases within a document for simple repetition where
supported. Merge keys are a 1.1 convention. Local keys override inherited keys
shallowly. Spell out sensitive settings and access controls. Consider
templating for complex reuse.

## Types and tags

Prefer quoting to explicit tags. Unsafe tags that construct objects or invoke
code MUST NOT occur in potentially untrusted content.

## Schema validation

Prefer JSON Schema for validating parsed structures. Reuse established schemas
and apply the same rules in editors and CI.

## Security

Untrusted YAML MUST use safe loading restricted to built-in scalar and
collection types. Limit size, nesting, or alias expansion separately to bound
resource consumption. Keep secrets outside YAML.

## Readability and formatting

Group related keys, minimize diff noise, and explain unusual decisions.
Consider restructuring beyond four or five levels. Prefer under 80 columns
except long values.

## Tooling

Prefer yamllint, compatible optional formatting, YAML Language Server, and CI
exercising runtime safe loading. Configure spaces, visible trailing whitespace,
and one final newline.
