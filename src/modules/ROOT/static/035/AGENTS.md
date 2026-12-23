# TS-35: Python

<!--
Compact version of TS-35 for AI agents.

Apply when writing, reviewing, testing, or packaging Python code. Consult the
full standard for details, examples, and exceptions. The full standard takes
precedence over this summary.

Do not invent interpreter targets, type contracts, or packaging requirements.
Flag missing or ambiguous compatibility constraints for clarification.

Source: https://kieranpotts.com/standards/035
-->

TS-35 adapts PEP 8, Google's Python guidance and typing conventions for clear,
maintainable Python.

## Terminology

A module is one `.py` file. An import package may be regular (`__init__.py`) or
a namespace package. A distribution package is published for installation.
Dunders have double underscores at both ends. Callables accept `()`. Type hints
are annotations.

## Source files

Files MUST use UTF-8 without BOM, LF and four spaces per indent, never tabs.
Omit encoding declarations. Lines SHOULD wrap at 88 characters and prose at 72.
Projects MAY choose 79 for interoperability but MUST NOT mix limits.

Modules MUST order contents as docstring, future imports, standard library,
third-party and local imports, module dunders, constants, classes and functions,
then a main guard for scripts. Separate the three ordinary import groups by one
blank line. Automate alphabetization within each.

Wildcards MUST NOT appear except for deliberate public re-exports in
`__init__.py`, preferably listed in `__all__`. Relative imports MUST NOT climb
more than one level. The section summary requires considering splits by roughly
1,000 lines. The detailed guidance calls this a soft threshold. Split unrelated
responsibilities. Cohesion can justify longer modules.

## Naming conventions

Files, code and documentation MUST use English, preferably American. Use these
required conventions. Modules, functions, methods and variables use
`lower_snake_case`. Modules MUST NOT shadow standard library names. Packages use
lowercase, preferably without underscores. Classes use UpperCamelCase,
exceptions end in `Error` and module constants use `UPPER_SNAKE_CASE`.

Mark internal names with one leading underscore. Outside callers MUST NOT access
them directly. Reserve name mangling for subclass collisions. Never invent
dunders. A trailing underscore MAY avoid keyword or built-in conflicts. Prefer
verbs for functions, nouns for data, short conventional names only in small
scopes and capital letters for type variables.

## Code style

Projects MUST apply one formatter consistently in CI and pre-commit. Prefer
Black or Ruff, never both formatters. Isolate adoption from functional changes.

Require two blank lines between top-level definitions and one between methods.
Space binary operators and annotated defaults, keep `x=1` tight for keywords and
unannotated defaults. Leave no padding inside delimiters. Space after commas,
colons and semicolons within lines. Prefer multiline trailing commas.
Single-line calls and collections MUST omit them except singleton tuples.

Follow formatter quotes, switching to avoid escapes. Prefer f-strings. Compare
singletons with `is` or `is not` (REQUIRED). Prefer `isinstance()` and implicit
emptiness checks unless distinct falsy cases matter.

## Programming constructs

Prefer trying operations and handling routine failures to avoid check/use races.
Guards MAY suit cheap checks, costly failures or clearer logic. Use
comprehensions for simple transforms, generators for one pass and loops for
branching, complex nesting or side effects.

Use `with` for resources requiring release (REQUIRED). Prefer context manager
protocols or `contextlib.contextmanager`. Defaults MUST NOT be mutable because
calls share them. Prefer unpacking, `enumerate()` and `zip()`. Explain loop
`else` when used.

Handlers MUST catch the narrowest expected type. Never use bare `except`.
Reserve broad `Exception` for genuine outer boundaries that must survive every
failure. Prefer specific custom subclasses and preserve causes with
`raise ... from err`.

## Types and typing

Annotate public functions and methods (parameters and returns) and module
variables (REQUIRED), preferably private helpers too. Prefer
`from __future__ import annotations`. Use built-in generics from 3.9 and
explicit `X | None` from 3.10. Earlier targets require compatible `typing` forms
or deferred annotations. Callers MUST handle absence.

Reserve `Any` for genuine boundaries, never to mask mismatches. Suppressions
MUST identify the error code and explain why. Run mypy or pyright across the
codebase and block failures. Incremental strict checking MAY follow a widening
plan.

Prefer frozen dataclasses unless mutation is needed, `NamedTuple` for tuple
behavior, `TypedDict` for known dictionary shapes and `Protocol` for structural
interfaces.

## Documentation and comments

Public modules, classes, functions and methods MUST have triple-double-quoted
docstrings. Document unclear private helpers too. Keep one-line commands on one
line. Longer entries require a summary, blank line, detail and closing quotes
alone. Use Google-style `Args:`, `Returns:` and `Raises:`. Summarize module
contents and class purpose, documenting otherwise undocumented public attributes
under `Attributes:`.

Comments MUST explain non-obvious reasons. Keep block sentences current,
separate sparse inline comments by two spaces and identify unfinished work with
a named work marker (`# TODO(alex): Handle retries`). Never commit commented-out
code.

## Project structure and tooling

Projects MUST use `pyproject.toml` for metadata and dependencies and isolated
virtual environments. Applications MUST commit a lock file. Prefer uv and pin
the exact interpreter. Distributable libraries SHOULD use `src/` with sibling
`tests/`. Standalone applications MAY use flat layouts.

Prefer Ruff linting. Lint, formatting and type checks SHOULD each gate CI and
run as local hooks. Prefer pytest for new tests. Existing unittest suites MAY
stay. Consistently name tests `test_<module>.py` or `<module>_test.py`
(REQUIRED).
