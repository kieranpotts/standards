# TS-34: PHP

<!--
Compact version of TS-34 for AI agents.

Apply when writing, analyzing, testing, or deploying PHP code, including Laravel
applications. Consult the full standard for details, examples, and exceptions.
The full standard takes precedence over this summary.

Do not invent supported PHP versions or framework conventions. Flag missing or
ambiguous type contracts or deployment settings for clarification.

Source: https://kieranpotts.com/standards/034
-->

PHP code MUST follow PER Coding Style v2.0 from PHP-FIG. It remains
authoritative where TS-34 is silent.

## Linting

Run static analysis on all PHP code locally and in CI (REQUIRED). Code SHOULD
pass PHPStan level 8. Use automated fixes where available. Recommended tools
include Intelephense for editor diagnostics, Laravel Pint for formatting,
PHPUnit for tests and Infection for mutation testing. Pest MAY replace the test
runner and supports architecture tests.

## Type hinting

Properties, method parameters and returns SHOULD be typed. Prefer
`declare(strict_types=1);` at the start of each file. Code MUST still use strict
comparisons (`===`, `!==`) and enable strict mode in built-ins such as
`in_array()` and `array_search()`.

Use `void` for no return value. Avoid unions where possible. Each variable
SHOULD hold one discrete type, optionally nullable (`?User`).

Native `iterable` covers arrays and `Traversable`. Use typed variadics for
simple lists or custom collection value objects to enforce element types. Extend
native hints with analyzer-supported phpDoc for array shapes, elements and
generics (`@template`). Docblocks MUST NOT repeat native types. Complex callable
signatures SHOULD be documented in phpDoc.

## Magic methods

Application code SHOULD avoid dynamic hooks wherever possible. Declare methods
explicitly and invoke framework logic directly to clarify behavior.

## Exceptions

Exceptions SHOULD propagate until relevant to the current abstraction. Catch and
rethrow where this makes errors more meaningful and avoids disclosing
lower-level details.

## phpDoc

Methods MUST document explicitly thrown types with `@throws`. Callers MUST NOT
annotate exceptions from callees unless they catch and rethrow them.

## Packages

Applications MUST commit `composer.json` and `composer.lock` for reproducible
builds. Production MUST set `minimum-stability` to `stable`.

## Laravel

Use `env()` only in configuration files and `config()` only in service
providers. Both restrictions are mandatory. Inject values through constructors.
Cached configuration prevents environment loading. Deployments MUST cache
configuration, routes and views with `php artisan optimize`.

Unit tests MUST extend `PHPUnit\Framework\TestCase` and MUST NOT boot Laravel.
Mock at unit boundaries or test whole features end to end.
