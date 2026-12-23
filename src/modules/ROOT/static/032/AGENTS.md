# TS-32: Bash

<!--
Compact version of TS-32 for AI agents.

Apply when writing or reviewing scripts and sourced files that target Bash.
Consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

Do not invent runtime paths or support for Bash extensions. Flag ambiguous
shell and portability requirements for clarification.

Source: https://kieranpotts.com/standards/032
-->

TS-32 extends TS-31's Unix shell guidance with Bash-specific conventions.

## Choosing Bash

Prefer Bash for internal scripts and standardize across an organization for
reuse. Prefer portable POSIX syntax when the interpreter is unknown or
uncontrolled.

## File name extensions

Use only .sh or no extension. Other extensions, including .bash, are
prohibited.

## Shebang (#!)

The first line MUST be a shebang. Prefer `#!/usr/bin/env bash` to locate Bash
through PATH. A fixed `#!/bin/bash` assumes that location but avoids the
search.

For POSIX scripts prefer `#!/bin/sh`. Reserve `#!/usr/bin/env sh` for legacy
systems without a conforming system sh. Never use `#!/bin/env sh`. Invoking
sh can select another shell or put Bash into POSIX mode.

## Options

Prefer `set -euo pipefail` after the shebang. This helps detect errors and
unset variables and exposes pipeline failures beyond the final command.

## Sourcing

Use dot notation. Sourced scripts share the caller's environment, so take care
with directory changes and variable assignments. Bash allows explicit arguments
to sourced files.

## Variables

Prefer local declarations inside functions to prevent accidental global
changes. Explain omissions in comments. Declaration and assignment MAY be
separate. Initialize with meaningful defaults.

## Arrays

Prefer arrays for passing lists safely as individual elements. Quote expansions
such as `"${files[@]}"`. Use plural array names and singular loop variables.
Avoid complex structures.

## Functions

Prefer POSIX declarations. Normally print data to stdout for capture by command
substitution. Where subshell overhead matters or a caller variable needs
updating, consider a nameref via `local -n`. Namerefs MUST NOT appear in
POSIX scripts.

## Control flows

Prefer double brackets for Bash conditions. Use `==` for equality and `-z` or
`-n` for empty or nonempty strings. Angle brackets compare lexicographically.
Keep `in "$@"` explicit in argument loops.

Prefer process substitution for one-off reads. Prefer mktemp for repeated
reads, persistent files, or consumers incompatible with named pipes. Consider
extglob and globstar for simple pattern and recursive matches that would
otherwise need find.

## Arithmetic

Use double parentheses for arithmetic and numeric comparisons and
dollar-prefixed double parentheses for arithmetic expansion (REQUIRED). Never
use square-bracket expansion, expr, let, or numeric comparisons inside double
brackets. Bare variable names are allowed in arithmetic expansion. Generally
avoid standalone arithmetic statements.
