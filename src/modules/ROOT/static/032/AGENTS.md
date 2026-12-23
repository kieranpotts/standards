# TS-32: Bash

<!-- 📝 DRAFT -->

<!--
Compact version of TS-32 for AI agents.

Apply when writing or reviewing scripts and sourced files that target Bash. You
SHOULD consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

You MUST NOT invent runtime paths or support for Bash extensions. You SHOULD
flag ambiguous shell and portability requirements for clarification.

Source: https://kieranpotts.com/standards/032
-->

TS-32 extends the Unix shell guidance of TS-31 (Unix Shells and POSIX
Standards) with Bash-specific conventions.

## Choosing Bash

Bash is RECOMMENDED for internal scripts, standardized across an organization
for reuse.

Portable POSIX syntax is RECOMMENDED when the interpreter is unknown or
uncontrolled.

## File name extensions

Bash script file names MUST use only the extension `.sh`, or no extension.

Other extensions, including `.bash`, MUST NOT be used.

## Shebang (#!)

The first line MUST be a shebang.

`#!/usr/bin/env bash` is RECOMMENDED, to locate Bash through PATH.

A fixed `#!/bin/bash` assumes that location, but avoids the search.

For POSIX scripts, `#!/bin/sh` is RECOMMENDED.

`#!/usr/bin/env sh` SHOULD be reserved for legacy systems without a conforming
system `sh`.

Scripts MUST NOT use `#!/bin/env sh`.

Invoking `sh` can select another shell, or put Bash into POSIX mode.

## Options

`set -euo pipefail` is RECOMMENDED after the shebang.

It helps to detect errors and unset variables, and exposes pipeline failures
beyond the final command.

## Sourcing

Scripts SHOULD source files using dot notation.

Sourced scripts share the caller's environment, so authors SHOULD take care
with directory changes and variable assignments.

Bash allows explicit arguments to sourced files.

## Variables

`local` declarations inside functions are RECOMMENDED, to prevent accidental
global changes.

An omission SHOULD be explained in a comment.

Declaration and assignment MAY be separate.

Variables SHOULD be initialized with meaningful defaults.

## Arrays

Arrays are RECOMMENDED for passing lists safely as individual elements.

Expansions SHOULD be quoted, such as `"${files[@]}"`.

Array names SHOULD be plural, and loop variables singular.

Complex structures SHOULD NOT be used.

## Functions

POSIX function declarations are RECOMMENDED.

Functions SHOULD normally print data to stdout, for capture by command
substitution.

Where subshell overhead matters, or a caller variable needs updating, a nameref
via `local -n` MAY be considered.

Namerefs MUST NOT appear in POSIX scripts.

## Control flows

Double brackets are RECOMMENDED for Bash conditions.

Conditions SHOULD use `==` for equality, and `-z` or `-n` for empty or
nonempty strings.

Angle brackets compare lexicographically.

Argument loops SHOULD keep `in "$@"` explicit.

Process substitution is RECOMMENDED for one-off reads.

`mktemp` is RECOMMENDED for repeated reads, persistent files, or consumers
that are incompatible with named pipes.

Scripts MAY use `extglob` and `globstar` for simple pattern and recursive
matches that would otherwise need `find`.

## Arithmetic

Scripts MUST use double parentheses `((...))` for arithmetic and numeric
comparisons.

Scripts MUST use `$((...))` for arithmetic expansion.

Scripts MUST NOT use square-bracket arithmetic expansion, `expr`, `let`, or
numeric comparisons inside double brackets.

Bare variable names MAY be used inside arithmetic expansion.

Standalone arithmetic statements SHOULD generally be avoided.
