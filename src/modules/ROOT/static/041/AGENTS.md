# TS-41: React

<!--
Compact version of TS-41 for AI agents.

Apply when building, reviewing, optimizing, or testing React interfaces across
web and native targets. Consult the full standard for details, examples, and
exceptions. The full standard takes precedence over this summary.

Do not invent React versions, rendering boundaries, or state ownership. Flag
missing or ambiguous framework and platform requirements for clarification.

Source: https://kieranpotts.com/standards/041
-->

TS-41 assumes React 19 or later with TypeScript function components and hooks.
Component, state and filesystem conventions extend beyond web rendering.

## Importing React

Prefer `import * as React from "react"` and qualify API calls.

## Rules of React

Render MUST be pure and idempotent. Treat props, state, hook arguments and
results, and values passed to JSX as immutable. Only mutate fresh, unshared
local values. Render components as JSX. Never pass or swap hooks dynamically.

Call hooks by name only at the unconditional top level of function components or
custom hooks, before early returns and outside loops and exception handlers.
React 19 `use` MAY run conditionally.

Enable recommended `eslint-plugin-react-hooks` rules as CI errors without inline
suppression (REQUIRED). Prefer JSX accessibility linting. Wrap the root in
`React.StrictMode` and fix double-invocation defects.

## Components

Define named PascalCase function components at module scope (REQUIRED). Prefer
one named public export per matching file. Supply defaults where required by
frameworks or APIs.

Type every prop. Prefer destructured defaults, `on<Event>` callbacks,
`handle<Event>` handlers, descriptive booleans, unions for exclusive
alternatives and `children` or named regions. Favor compound components, shared
hooks and maintained headless primitives for complex accessible interactions.

Make controlled versus uncontrolled ownership explicit and never switch midlife.
Use stable sibling-unique keys, never generated during render and indexes only
for static lists. JSX `&&` requires a boolean left operand. Return `null` for
nothing and prefer fragments for siblings.

## Wrapping native elements

Single-element wrappers SHOULD accept native props and forward unused ones
including `ref`. Prefer `type="button"` and avoid new `forwardRef`. Composite
wrappers MUST NOT spread props onto one child.

## State

Derive during render, never duplicate computed state. Avoid mirrored props.
Prefer IDs, flat structures, status unions, lazy expensive initialization and
pure updater functions at the nearest common owner. Updaters MUST be pure. Reset
with `key`.

## Effects

Use effects for external synchronization. Replace derived state and effect
chains with calculations or event handlers. Notify parents during actions. Never
rely on empty-dependency effects for once-only initialization.

Include every reactive dependency without suppressions. For latest non-reactive
reads in 19.2+, prefer `useEffectEvent` exclusively inside effects. Never pass
events around or hide dependencies. Effect callbacks MUST NOT be async. Return
cleanup for started work, including hidden activity, and guard fetch races.
Reserve `useLayoutEffect` exclusively for prepaint layout measurement and
correction. Prefer few purpose-specific hooks.

## Custom hooks and refs

Use `use` prefixes only and always for custom hooks calling hooks. Prefer
objects unless returning up to two renameable values. Keep displayed data in
state. Never access `ref.current` during render except lazy initialization.
Prefer props wherever possible over imperative methods.

## State management

Use local state or reducers for related changes, URL for navigation, forms for
fields and framework loaders or TanStack Query for server data. Never cache
server data manually in client stores. Centralize feature query keys. Persist
and replay through library support offline.

Split infrequently changing context, stabilize providers and check presence in
custom hooks. Prefer Zustand beyond context. Select narrowly without allocating
fresh arrays or objects per call. Custom stores require `useSyncExternalStore`
and snapshots stable until change.

## TypeScript

Follow TS-36. Prefer adjacent named props types over `React.FC`,
`React.ReactNode` for content, `React.ComponentProps` for wrappers and
discriminated unions for related props and reducer actions. Validate external
data at runtime.

## Forms

Prefer native forms and server actions with `useActionState` and
`useFormStatus`. Never submit via outside click handlers. Prefer uncontrolled
`FormData` unless live values matter. Consider React Hook Form for complex
validation. Always validate server-side and label every input using `useId` for
associations.

## Rendering and frameworks

Prefer Next.js or React Router framework mode. Vite suits client-only
applications. Never start with Create React App. Define routers at module scope
and favor links.

Prefer Server Components. State, effects, browser APIs and handlers require
`"use client"` boundaries. Keep them narrow and crossing props serializable.
Protect server modules with `server-only`. Every Server Function MUST
authenticate, authorize and validate inputs.

Hydration requires identical valid initial markup, `useId` and no
environment-dependent reads during render. Only suppress understood differences.
Prefer one title and framework metadata for nested overrides.

## Performance

Measure before optimizing (REQUIRED). Profile production renders. Prefer an
exactly pinned React Compiler, staged adoption and tested memoization changes.
Never leave temporary compiler opt-outs permanently.

Defer expensive views, debounce requests, virtualize slow lists and parallelize
independent loads. Never transition controlled text values. Rewrap transition
updates after `await`. Split routes, declare lazy components at module scope and
inspect bundles after adding dependencies.

## Error handling and loading states

Require a reporting root error boundary with fallback. Prefer regional recovery
and retry. Handle event and external async errors locally. Use meaningful
Suspense regions with size-matched placeholders. Never create promises consumed
by `use` during render.

## Security

Immediately sanitize unavoidable raw HTML, review third-party sinks and validate
URL schemes. Never spread untrusted props or expose secrets. Escape `<` in
embedded state. Keep React and framework patches current. Prefer strict CSP.

## Testing

Prefer React Testing Library with Vitest or Jest, accessible queries,
user-event, asynchronous assertions, shared providers and MSW. Never
shallow-render or assert internal props or state. Exercise hooks through users
of them and browser flows with Playwright.

## Filesystem

Use `.tsx` or `.jsx` for JSX and `.ts` or `.js` otherwise. Group by feature.
Elements MUST remain independent of features and views. Prefer feature
`index.ts` APIs, thin views and separate end-to-end tests. Use PascalCase
components, `View` and `Context` suffixes, camelCase hooks and operations,
kebab-case directories and utilities.

## Cross-platform React

Prefer shared Expo and React Native code for web and native products. Isolate
differences behind platform modules exporting identical APIs. Never adopt React
Native speculatively for web alone.
