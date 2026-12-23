# TS-42: Vue

<!-- 📝 DRAFT -->

<!--
Compact version of TS-42 for AI agents.

Apply when building, reviewing, organizing, or documenting Vue 3 components and
shared state. You SHOULD consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

You MUST NOT invent component contracts or composable filename conventions. You
SHOULD flag missing or ambiguous project conventions for clarification.

Source: https://kieranpotts.com/standards/042
-->

Vue is a progressive UI framework.

TS-42 assumes Vue 3 with the Composition API and single-file components.

## Single-file components

`.vue` files are RECOMMENDED.

Blocks MUST follow the order `<template>`, `<script>`, and then an optional
`<style>`.

New components MUST use the Composition API with `<script setup>`.

Migrated code MAY retain the Options API.

`lang="ts"` and type-only `defineProps<T>()` and `defineEmits<T>()` are
RECOMMENDED.

## Reactivity

`ref()` is RECOMMENDED, even for objects and arrays.

`reactive()` MAY suit fixed-shape objects that are never reassigned wholesale.

`toRefs()` SHOULD be used to preserve reactivity when destructuring.

Values derived solely from reactive state MUST use pure, cached `computed()`
getters.

Watchers SHOULD be reserved for effects.

`watch()` is RECOMMENDED for explicit sources, previous values, or lazy
execution.

`watchEffect()` is RECOMMENDED for immediate, automatic tracking.

Shared stateful logic MUST use composables, which are camelCase functions
prefixed `use`.

Mixins MUST NOT be used.

Effects MUST be cleaned up in `onUnmounted()`.

Composables SHOULD have a single concern, use named exports, and take an
options object for multiple optional arguments.

Composables SHOULD use `toValue()` or `unref()` to accept plain or reactive
inputs.

Composables SHOULD expose readonly state with mutation methods, and
encapsulate third-party dependencies.

## Components

Component names MUST contain multiple words, except for the root `App` and Vue
built-ins.

PascalCase filenames and template references MUST match.

Empty components SHOULD be self-closing.

The `Base` prefix is RECOMMENDED for presentation-only primitives.

Props MUST use camelCase in script and kebab-case in templates.

Props SHOULD declare their required status or defaults.

Precise types and question-like boolean names are RECOMMENDED.

Props MUST be treated as read-only.

Local edits MUST first copy the prop into a `ref`.

Components MUST communicate upward only through events declared with
`defineEmits()`.

Kebab-case event names that describe what happened are RECOMMENDED.

Named slots SHOULD be used for markup, and scoped slots for access to child
data.

Every `v-for` MUST bind a stable, unique `:key`.

Indexes qualify as keys only for provably static lists.

`v-if` and `v-for` MUST NOT be combined on one element.

Instead, authors SHOULD wrap the condition or prefilter with `computed()`.

## State management

Parent-child state SHOULD stay local.

Pinia is RECOMMENDED for unrelated consumers, with actions for changes.

External code MUST NOT mutate store state directly, except by assigning a whole
ref.

`provide()` and `inject()` MAY supply implicit subtree context, such as themes.

Providers SHOULD supply reactive objects or refs, so that updates propagate.

## Filesystem

`components/base/` SHOULD hold primitives, and `components/` reusable UI.

`views/` SHOULD hold route components, suffixed `View`.

`router/` SHOULD hold routing.

`stores/use<Name>Store.js` SHOULD hold stores.

`composables/` SHOULD hold one composable per file.

Complex components SHOULD be colocated with their styles, tests, and owned
children.

Smaller projects MAY use `tests/`.

TS-42 gives conflicting composable filename guidance. The Reactivity guidance
recommends kebab-case, as in `badge.ts`, while the Filesystem guidance
recommends matching the camelCase export, as in `useMousePosition.js`.

## Component documentation

Storybook Autodocs is RECOMMENDED for reusable components.

`docgen` SHOULD be configured with `vue-component-meta` and the application's
TypeScript settings.

Each prop, event.

Slot MUST have JSDoc.

Defaults SHOULD be supplied with `withDefaults()`, and dynamic slots declared
manually in `argTypes`.

Components MUST pass Storybook accessibility tab checks.
