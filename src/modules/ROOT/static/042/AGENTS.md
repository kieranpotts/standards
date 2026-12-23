# TS-42: Vue

<!--
Compact version of TS-42 for AI agents.

Apply when building, reviewing, organizing, or documenting Vue 3 components and
shared state. Consult the full standard for details, examples, and exceptions.
The full standard takes precedence over this summary.

Do not invent component contracts or composable filename conventions. Flag
missing or ambiguous project conventions for clarification.

Source: https://kieranpotts.com/standards/042
-->

Vue is a progressive UI framework. TS-42 assumes Vue 3 with the Composition API
and single-file components.

## Single-file components

Prefer `.vue` files. Blocks MUST follow the order `<template>`, `<script>`,
optional `<style>`. New components MUST use the Composition API with
`<script setup>`. Migrated code MAY retain the Options API. Prefer `lang="ts"`
and type-only `defineProps<T>()` and `defineEmits<T>()`.

## Reactivity

Prefer `ref()` even for objects and arrays. `reactive()` MAY suit fixed-shape
objects never reassigned wholesale. Use `toRefs()` to preserve reactivity when
destructuring.

Values derived solely from reactive state MUST use pure, cached `computed()`
getters. Reserve watchers for effects. Prefer `watch()` for explicit sources,
previous values or lazy execution and `watchEffect()` for immediate automatic
tracking.

Shared stateful logic MUST use camelCase composables prefixed `use`, avoiding
mixins. Clean up effects in `onUnmounted()` (REQUIRED). Prefer single concerns,
named exports, options objects for multiple optional arguments, `toValue()` or
`unref()` for plain or reactive inputs, readonly state with mutation methods and
encapsulated third-party dependencies.

## Components

Names MUST contain multiple words except root `App` and Vue built-ins. Match
PascalCase filenames and template references. Self-close empty components.
Prefer `Base` for presentation-only primitives.

Props MUST use camelCase in script and kebab-case in templates. Declare required
status or defaults and prefer precise types and question-like boolean names.
Treat props as read-only. Local edits require copying into a `ref` first.

Communicate upward only through events declared with `defineEmits()`. Prefer
kebab-case descriptions of what happened. Use named slots for markup and scoped
slots for access to child data.

Every `v-for` MUST bind a stable unique `:key`. Indexes qualify only for
provably static lists. Never combine `v-if` and `v-for` on one element. Wrap the
condition or prefilter with `computed()`.

## State management

Keep parent-child state local. Prefer Pinia for unrelated consumers and actions
for changes. External code MUST NOT mutate store state directly except by
assigning a whole ref. `provide()` and `inject()` MAY supply implicit subtree
context like themes. Provide reactive objects or refs for updates.

## Filesystem

Prefer `components/base/` for primitives, `components/` for reusable UI,
`views/` for route components suffixed `View`, `router/` for routing,
`stores/use<Name>Store.js` for stores and one composable per file in
`composables/`. Colocate complex components with styles, tests and owned
children. Smaller projects can use `tests/`.

TS-42 gives conflicting composable filename guidance. Reactivity recommends
kebab-case (`badge.ts`) while Filesystem recommends matching the camelCase
export (`useMousePosition.js`).

## Component documentation

Prefer Storybook Autodocs for reusable components. Configure `docgen` with
`vue-component-meta` and the application's TypeScript settings. Each prop, event
and slot MUST have JSDoc. Supply defaults with `withDefaults()` and declare
dynamic slots manually in `argTypes`. Components MUST undergo Storybook
accessibility tab checks.
