# TS-35: Python

<!-- 📝 DRAFT -->

<!--
Compact version of TS-35 for AI agents.

Apply when writing, reviewing, testing, or packaging Python code. You SHOULD
consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

You MUST NOT invent interpreter targets, type contracts, or packaging
requirements. You SHOULD flag missing or ambiguous compatibility constraints for
clarification.

Source: https://kieranpotts.com/standards/035
-->

TS-35 adapts PEP 8, Google's Python guidance, and typing conventions, for
clear, maintainable Python.

## Terminology

A module is one `.py` file.

An import package may be regular, with an `__init__.py`, or a namespace
package.

A distribution package is published for installation.

Dunders are names with double underscores at both ends.

Callables accept `()`.

Type hints are annotations.

## Source files

Files MUST use UTF-8 without a BOM, LF line endings, and four spaces per indent.

Files MUST NOT use tabs.

Files SHOULD omit encoding declarations.

Lines SHOULD wrap at 88 characters, and prose at 72.

Projects MAY choose 79 for interoperability.

Projects MUST NOT mix limits.

Modules MUST order their contents as: docstring, future imports, standard
library imports, third-party imports, local imports, module dunders, constants,
classes and functions, and then a main guard for scripts.

The three ordinary import groups MUST be separated by one blank line.

Alphabetization within each group SHOULD be automated.

Wildcard imports MUST NOT appear, except for deliberate public re-exports in
`__init__.py`, preferably listed in `__all__`.

Relative imports MUST NOT climb more than one level.

The section summary requires considering splitting a module at roughly 1,000
lines, whereas the detailed guidance calls this a soft threshold.

Unrelated responsibilities SHOULD be split.

Cohesion can justify longer modules.

## Naming conventions

Files, code.

Documentation MUST use English, preferably American.

Modules, functions, methods.

Variables MUST use `lower_snake_case`.

Modules MUST NOT shadow standard library names.

Packages MUST use lowercase names, preferably without underscores.

Classes MUST use UpperCamelCase.

Exception names MUST end in `Error`.

Module constants MUST use `UPPER_SNAKE_CASE`.

Internal names SHOULD be marked with one leading underscore.

Outside callers MUST NOT access internal names directly.

Name mangling SHOULD be reserved for subclass collisions.

Code MUST NOT invent dunder names.

A trailing underscore MAY avoid conflicts with keywords or built-ins.

Functions SHOULD be named with verbs, and data with nouns.

Short, conventional names SHOULD be used only in small scopes.

Type variables SHOULD use capital letters.

## Code style

Projects MUST apply one formatter consistently in CI and pre-commit.

Black or Ruff is RECOMMENDED.

Projects MUST NOT use both formatters.

Adopting a formatter SHOULD be isolated from functional changes.

Code MUST have two blank lines between top-level definitions, and one between
methods.

Binary operators and annotated defaults SHOULD be spaced.

Keyword arguments and unannotated defaults SHOULD stay tight, as in `x=1`.

Delimiters SHOULD have no padding inside them.

Commas, colons.

Semicolons within lines SHOULD be followed by a space.

Trailing commas are RECOMMENDED on multiline constructs.

Single-line calls and collections MUST omit trailing commas, except for
singleton tuples.

Code SHOULD follow the formatter's quote style, switching quotes to avoid
escapes.

f-strings are RECOMMENDED.

Singletons MUST be compared with `is` or `is not`.

`isinstance()` and implicit emptiness checks are RECOMMENDED, unless distinct
falsy cases matter.

## Programming constructs

Code SHOULD try operations and handle routine failures, to avoid check/use
races.

Guards MAY suit cheap checks, costly failures, or clearer logic.

Comprehensions SHOULD be used for simple transforms, generators for one pass,
and loops for branching, complex nesting, or side effects.

Resources that require release MUST be managed with `with`.

Context manager protocols or `contextlib.contextmanager` are RECOMMENDED.

Default argument values MUST NOT be mutable, because calls share them.

Unpacking, `enumerate()`.

`zip()` are RECOMMENDED.

A loop `else` clause SHOULD be explained when used.

Handlers MUST catch the narrowest expected exception type.

Code MUST NOT use a bare `except`.

Broad `Exception` handlers SHOULD be reserved for genuine outer boundaries that
must survive every failure.

Specific custom exception subclasses are RECOMMENDED.

Code SHOULD preserve causes with `raise ... from err`.

## Types and typing

Public functions and methods MUST annotate parameters and returns.

Module variables MUST be annotated.

Annotating private helpers too is RECOMMENDED.

`from __future__ import annotations` is RECOMMENDED.

From Python 3.9, code SHOULD use built-in generics, and from 3.10 explicit
`X | None`.

Earlier targets MUST use compatible `typing` forms or deferred annotations.

Callers MUST handle absence.

`Any` SHOULD be reserved for genuine boundaries.

`Any` MUST NOT be used to mask mismatches.

Type suppressions MUST identify the error code and explain why.

Teams SHOULD run mypy or pyright across the codebase, and block failures.

Incremental strict checking MAY follow a plan to widen coverage.

Frozen dataclasses are RECOMMENDED, unless mutation is needed.

`NamedTuple` SHOULD be used for tuple behavior, `TypedDict` for known
dictionary shapes, and `Protocol` for structural interfaces.

## Documentation and comments

Public modules, classes, functions.

Methods MUST have triple-double-quoted docstrings.

Unclear private helpers SHOULD be documented too.

One-line docstrings SHOULD stay on one line.

Longer docstrings MUST have a summary, a blank line, details, and closing
quotes alone on a line.

Docstrings SHOULD use Google-style `Args:`, `Returns:`, and `Raises:`
sections.

Docstrings SHOULD summarize module contents and class purpose.

Public attributes that are otherwise undocumented SHOULD be documented under
`Attributes:`.

Comments MUST explain non-obvious reasons.

Block comment sentences SHOULD be kept current.

Sparse inline comments SHOULD be separated by two spaces.

Unfinished work SHOULD be identified with a named work marker, such as
`# TODO(alex): Handle retries`.

Commented-out code MUST NOT be committed.

## Project structure and tooling

Projects MUST use `pyproject.toml` for metadata and dependencies.

Projects MUST use isolated virtual environments.

Applications MUST commit a lock file.

uv is RECOMMENDED.

The exact interpreter version SHOULD be pinned.

Distributable libraries SHOULD use a `src/` layout with a sibling `tests/`
directory.

Standalone applications MAY use flat layouts.

Ruff linting is RECOMMENDED.

Lint, formatting.

Type checks SHOULD each gate CI and run as local hooks.

pytest is RECOMMENDED for new tests.

Existing unittest suites MAY stay.

Test files MUST be named consistently, as `test_<module>.py` or
`<module>_test.py`.
