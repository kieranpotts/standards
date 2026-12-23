# TS-16: Command Line Interfaces (CLIs)

<!--
Compact version of TS-16 for AI agents.

Apply when designing, packaging, documenting, or testing command line programs
for people and scripts. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not invent existing flag semantics or platform capabilities. Flag unclear
compatibility or destructive behavior for clarification.

Source: https://kieranpotts.com/standards/016
-->

A CLI serves people through terminals and automation through streams, command
signatures, and exit status. Detect whether each stream is attached to a
terminal (TTY).

## Principles

Compose simple independent commands. Guide users toward the next action.
Suggest close matches but MUST NOT execute alternatives without explicit
approval unless documented aliases. Show state changes and make inspection
easy. File access beyond explicit arguments and network calls SHOULD normally
be visible and explicit, except internal state. Usage and crash reporting MUST
have consent. Prefer opt-in.

Offer quiet and verbose modes. Aim for feedback within 100 ms, quick startup,
progress updates, and safe parallelism. Exit promptly on failure or
interruption and make retries idempotent where possible. Test scripting, poor
networks, concurrent instances, and unsupported environments. Prefer additive
changes, semantic versioning, long-lived major versions, and deprecation
warnings. Avoid blocking on optional services.

## Naming

Global names MUST NOT be generic. Use memorable, distinctive lowercase names
easy to type without Shift. Digits SHOULD NOT come first. Avoid versions,
emoji, and filler. Group related commands under one name and follow platform
conventions.

## Distribution

Uninstallation MUST be easy. Prefer a self-contained binary or native package.
Language-specific tools MAY use that language's package manager.

## Options

Default to common use cases. Arguments and flags MUST override all
configuration. Typical remaining precedence runs from local files through
environment, user, and system files. Prefer XDG on Unix and allow custom local
paths. Obtain consent before changing another program's configuration
(REQUIRED).

Use a parsing library. Reserve positional arguments for stable, frequent,
required inputs. Prefer flags for optional or variable parameters, including
`-o`/`--output` for output files even when positional output is supported. All
flags MUST have long forms. Reserve short aliases for frequent options. Support
`--` to end options.

Parse the entire invocation before output, action, or exit (REQUIRED). Flag
order MUST NOT change behavior, even error formatting. Reject contradictory
flags as usage errors (REQUIRED). Support `--version`, `-V`, and `version`.
Version output SHOULD start with canonical name and version. Ignore other
arguments except help and presentation flags and exit successfully.

For portable environment names use uppercase ASCII letters with underscore
separators and optional digits, starting with a letter (REQUIRED). Reuse
conventional variables and prefix tool-specific names. Prefer single-line
values. Directory-scoped `.env` values SHOULD override matching environment
variables locally. All MUST have environment equivalents. They MUST NOT replace
proper configuration files.

Widely distributed CLIs MUST NOT take secrets from environment variables and
SHOULD NOT use arguments or flags for secret values. Prefer credential files,
stdin, secure IPC, or a secrets service. Hide prompted input and support
automation.

## Subcommands

Keep names unambiguous, repeatable, and consistent. Let topic roots list
objects. Flag position SHOULD be immaterial. Avoid catch-all defaults and
arbitrary abbreviations. Preserve explicit stable aliases when renaming.

## Interactivity

Every command MUST work non-interactively with invocation parameters supplied
through arguments or flags. Prompt only on TTY stdin. Missing required inputs
without a TTY MUST return errors. If supported, `--no-input` MUST suppress
prompts. Otherwise prompt for missing information where possible.

Mild explicit actions MAY skip confirmation. Confirm moderate risks and offer
`--dry-run`. Require deliberate confirmation for severe risks, such as typing a
resource name. Prefer `--force` for scripted confirmation. Support Ctrl+C,
bound cleanup time, and explain further interrupts.

## Piping

Support `-` for file input or output via standard streams on Unix. If expected
piped input is absent, show help or an error instead of hanging.

## Exit codes

Return zero for success and nonzero for failure (REQUIRED). Prefer distinct
positive codes per failure type, such as 2 for usage and 130 for Ctrl+C.
Document all failure modes (REQUIRED).

## Output

Send results to stdout. Prefer readable, grep-friendly text and explicit
success feedback. Provide stable machine formats such as `--json`. Offer column
selection, full values, header suppression, filtering, sorting, and CSV for
tables. Pagers MUST require both stdin and stdout to be TTYs.

Offer `--no-color`. Default to plain output for non-TTY stdout, `NO_COLOR`,
application-specific equivalents, and `TERM=dumb`. Support `FORCE_COLOR`. Avoid
animation on redirected output. Show meaningful progress during slow or
parallel work.

## Errors

Nonzero exits MUST explain the problem and remedy on stderr. Follow platform
conventions. Use program prefixes outside interactive loops and line and column
numbers for locations, with eight-column tab stops and appropriate character
widths. Distinguish usage errors from bugs, suggest fixes, and facilitate bug
reporting. Keep diagnostics concise. Avoid color on redirected stderr or when
disabled. Separate logs MUST be timestamped, bounded by rotation or truncation,
and free of ANSI color codes.

## Documentation

All signatures MUST use POSIX-style notation with `<arg>` for values, brackets
for optional parts, ellipses for repetition, and `|` for alternatives.
Important documentation MUST be built in. Show abbreviated help for bare
commands requiring parameters.

`--help` or `-h` anywhere MUST display extended help and SHOULD ignore
everything except presentation flags. Include purpose, signature, subcommands,
and flags. Consider examples and support links. Documentation links here MUST
match the installed version. Public applications' online documentation MUST be
search-indexable. Provide shell completions.
