# TS-16: Command Line Interfaces (CLIs)

<!-- 📝 DRAFT -->

<!--
Compact version of TS-16 for AI agents.

Apply when designing, packaging, documenting, or testing command line programs
for people and scripts. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent existing flag semantics or platform capabilities. You SHOULD
flag unclear compatibility or destructive behavior for clarification.

Source: https://kieranpotts.com/standards/016
-->

A command-line interface (CLI) serves people through terminals, and serves
automation through streams, command signatures, and exit status.

A CLI SHOULD detect whether each stream is attached to a terminal (TTY).

## Principles

CLIs SHOULD compose simple, independent commands.

CLIs SHOULD guide users toward the next action.

A CLI MAY suggest close matches.

A CLI MUST NOT execute an alternative without explicit approval, unless it is a
documented alias.

CLIs SHOULD show state changes and make inspection easy.

File access beyond explicit arguments.

Network calls, SHOULD normally be visible and explicit, except for internal
state.

Usage and crash reporting MUST have user consent.

Opt-in consent is RECOMMENDED.

CLIs SHOULD offer quiet and verbose modes.

CLIs SHOULD aim for feedback within 100 ms, quick startup, progress updates,
and safe parallelism.

CLIs SHOULD exit promptly on failure or interruption.

Retries SHOULD be idempotent where possible.

Teams SHOULD test scripting, poor networks, concurrent instances, and
unsupported environments.

CLIs SHOULD prefer additive changes, semantic versioning, long-lived major
versions, and deprecation warnings.

CLIs SHOULD NOT block on optional services.

## Naming

Global names MUST NOT be generic.

Names SHOULD be memorable, distinctive, lowercase, and easy to type without
Shift.

Names SHOULD NOT begin with a digit.

Names SHOULD NOT contain versions, emoji, or filler.

Related commands SHOULD be grouped under one name.

Names SHOULD follow platform conventions.

## Distribution

Uninstallation MUST be easy.

A self-contained binary or native package is RECOMMENDED.

Language-specific tools MAY use that language's package manager.

## Options

Defaults SHOULD suit common use cases.

Arguments and flags MUST override all configuration.

The typical remaining order of precedence runs from local files, through the
environment and user files, to system files.

On Unix, the XDG base directory convention is RECOMMENDED.

Custom local paths SHOULD be allowed.

A CLI MUST obtain consent before changing another program's configuration.

CLIs SHOULD use an argument-parsing library.

Positional arguments SHOULD be reserved for stable, frequent, required inputs.

Flags are RECOMMENDED for optional or variable parameters, including
`-o`/`--output` for output files, even where a positional output is supported.

All flags MUST have long forms.

Short aliases SHOULD be reserved for frequent options.

CLIs SHOULD support `--` to end options.

A CLI MUST parse the entire invocation before producing output, taking action,
or exiting.

Flag order MUST NOT change behavior, including error formatting.

A CLI MUST reject contradictory flags as usage errors.

CLIs SHOULD support `--version`, `-V`, and a `version` subcommand.

Version output SHOULD start with the canonical name and version.

When asked for the version, a CLI SHOULD ignore all other arguments except help
and presentation flags, and exit successfully.

A portable environment variable name MUST use uppercase ASCII letters with
underscore separators and optional digits, starting with a letter.

CLIs SHOULD reuse conventional variables, and prefix tool-specific names.

Single-line values are RECOMMENDED.

Directory-scoped `.env` values SHOULD override matching environment variables
locally.

All options SHOULD have environment equivalents.

Environment variables MUST NOT replace proper configuration files.

Widely distributed CLIs MUST NOT take secrets from environment variables.

Widely distributed CLIs SHOULD NOT use arguments or flags for secret values.

Credential files, stdin, secure inter-process communication, or a secrets
service are RECOMMENDED.

Prompted input for secrets SHOULD be hidden.

Automation SHOULD be supported.

## Subcommands

Subcommand names SHOULD be unambiguous, repeatable, and consistent.

A topic root SHOULD list its objects.

Flag position SHOULD be immaterial.

CLIs SHOULD NOT use catch-all defaults or arbitrary abbreviations.

When renaming a subcommand, a CLI SHOULD preserve the old name as an explicit,
stable alias.

## Interactivity

Every command MUST work non-interactively, with invocation parameters supplied
through arguments or flags.

A CLI SHOULD prompt only when stdin is a TTY.

Without a TTY, missing required inputs MUST return errors.

If a CLI supports `--no-input`, the flag MUST suppress prompts.

Otherwise, a CLI SHOULD prompt for missing information where possible.

Mild, explicit actions MAY skip confirmation.

Moderate risks SHOULD require confirmation.

Moderate risks SHOULD offer `--dry-run`.

Severe risks SHOULD require deliberate confirmation, such as typing a resource
name.

`--force` is RECOMMENDED for scripted confirmation.

CLIs SHOULD support Ctrl+C, bound the cleanup time, and explain further
interrupts.

## Piping

On Unix, CLIs SHOULD support `-` for file input or output via the standard
streams.

If expected piped input is absent, a CLI SHOULD show help or an error instead
of hanging.

## Exit codes

A CLI MUST return zero for success and nonzero for failure.

Distinct positive codes per failure type are RECOMMENDED, such as 2 for usage
errors and 130 for Ctrl+C.

A CLI MUST document all failure modes.

## Output

Results SHOULD go to stdout.

Readable, grep-friendly text and explicit success feedback are RECOMMENDED.

CLIs SHOULD provide stable machine formats such as `--json`.

For tables, CLIs SHOULD offer column selection, full values, header
suppression, filtering, sorting, and CSV.

A pager MUST require both stdin and stdout to be TTYs.

CLIs SHOULD offer `--no-color`.

Output SHOULD default to plain when stdout is not a TTY, when `NO_COLOR` or an
application-specific equivalent is set, or when `TERM=dumb`.

CLIs SHOULD support `FORCE_COLOR`.

CLIs SHOULD NOT animate redirected output.

CLIs SHOULD show meaningful progress during slow or parallel work.

## Errors

A nonzero exit MUST explain the problem and the remedy on stderr.

Errors SHOULD follow platform conventions.

Errors SHOULD use program prefixes outside interactive loops.

Errors SHOULD use line and column numbers for locations, with eight-column tab
stops and appropriate character widths.

CLIs SHOULD distinguish usage errors from bugs, suggest fixes, and facilitate
bug reporting.

Diagnostics SHOULD be concise.

CLIs SHOULD NOT use color on redirected stderr, or when color is disabled.

Separate logs MUST be timestamped, bounded by rotation or truncation, and free
of ANSI color codes.

## Documentation

All signatures MUST use POSIX-style notation: `<arg>` for values, brackets for
optional parts, ellipses for repetition, and `|` for alternatives.

Important documentation MUST be built into the CLI.

A bare command that requires parameters SHOULD show abbreviated help.

`--help` or `-h` anywhere in the invocation MUST display extended help.

When help is requested, a CLI SHOULD ignore everything except presentation
flags.

Extended help SHOULD include the purpose, signature, subcommands, and flags.

Help MAY include examples and support links.

Documentation links in help MUST match the installed version.

Online documentation for public applications MUST be search-indexable.

CLIs SHOULD provide shell completions.
