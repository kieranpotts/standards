# TS-34: PHP

<!-- 📝 DRAFT -->

<!--
Compact version of TS-34 for AI agents.

Apply when writing, analyzing, testing, or deploying PHP code, including Laravel
applications. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent supported PHP versions or framework conventions. You SHOULD
flag missing or ambiguous type contracts or deployment settings for
clarification.

Source: https://kieranpotts.com/standards/034
-->

PHP code MUST follow PER Coding Style v2.0 from PHP-FIG, the PHP framework
interoperability group.

PER Coding Style remains authoritative where TS-34 is silent.

## Linting

Static analysis MUST run on all PHP code, both locally and in CI.

Code SHOULD pass PHPStan level 8.

Teams SHOULD use automated fixes where available.

The recommended tools are Intelephense for editor diagnostics, Laravel Pint for
formatting, PHPUnit for tests, and Infection for mutation testing.

Pest MAY replace the test runner, and supports architecture tests.

## Type hinting

Properties, method parameters.

Return values SHOULD be typed.

`declare(strict_types=1);` is RECOMMENDED at the start of each file.

Code MUST still use strict comparisons (`===`, `!==`).

Code MUST enable strict mode in built-ins such as `in_array()` and
`array_search()`.

`void` SHOULD be used for no return value.

Union types SHOULD be avoided where possible.

Each variable SHOULD hold one discrete type, optionally nullable, such as
`?User`.

Native `iterable` covers arrays and `Traversable`.

Typed variadics, or custom collection value objects, SHOULD be used to enforce
element types.

Native type hints SHOULD be extended with analyzer-supported phpDoc for array
shapes, elements, and generics, using `@template`.

Docblocks MUST NOT repeat native types.

Complex callable signatures SHOULD be documented in phpDoc.

## Magic methods

Application code SHOULD avoid dynamic hooks wherever possible.

Methods SHOULD be declared explicitly, and framework logic invoked directly, to
clarify behavior.

## Exceptions

Exceptions SHOULD propagate until they are relevant to the current abstraction.

Code SHOULD catch and rethrow where this makes errors more meaningful and
avoids disclosing lower-level details.

## phpDoc

Methods MUST document explicitly thrown types with `@throws`.

Callers MUST NOT annotate exceptions from callees, unless they catch and
rethrow them.

## Packages

Applications MUST commit `composer.json` and `composer.lock`, for reproducible
builds.

Production MUST set `minimum-stability` to `stable`.

## Laravel

`env()` MUST be used only in configuration files.

`config()` MUST be used only in service providers.

Values SHOULD be injected through constructors.

Cached configuration prevents environment loading.

Deployments MUST cache configuration, routes, and views with
`php artisan optimize`.

Unit tests MUST extend `PHPUnit\Framework\TestCase`.

Unit tests MUST NOT boot Laravel.

Tests SHOULD either mock at unit boundaries or test whole features end to end.
