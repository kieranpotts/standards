# TS-41: React

<!-- 📝 DRAFT -->

<!--
Compact version of TS-41 for AI agents.

Apply when building, reviewing, optimizing, or testing React interfaces across
web and native targets. You SHOULD consult the full standard for details,
examples, and exceptions. The full standard takes precedence over this summary.

You MUST NOT invent React versions, rendering boundaries, or state ownership.
You SHOULD flag missing or ambiguous framework and platform requirements for
clarification.

Source: https://kieranpotts.com/standards/041
-->

TS-41 assumes React 19 or later, with TypeScript function components and hooks.

The component, state, and filesystem conventions extend beyond web rendering.

## Importing React

`import * as React from "react"` is RECOMMENDED, with qualified API calls.

## Rules of React

Rendering MUST be pure and idempotent.

Props, state, hook arguments and results.

Values passed to JSX MUST be treated as immutable.

Code MAY mutate only fresh, unshared local values.

Components SHOULD be rendered as JSX.

Code MUST NOT pass hooks around or swap them dynamically.

Hooks MUST be called by name, only at the unconditional top level of function
components or custom hooks.

Hooks MUST be called before early returns, and outside loops and exception
handlers.

The React 19 `use` API MAY run conditionally.

The recommended `eslint-plugin-react-hooks` rules MUST be enabled as CI errors,
without inline suppression.

JSX accessibility linting is RECOMMENDED.

The root SHOULD be wrapped in `React.StrictMode`.

Defects that appear from double invocation SHOULD be fixed.

## Components

Components MUST be named PascalCase function components, defined at module
scope.

One named public export per matching file is RECOMMENDED.

Components SHOULD supply defaults where frameworks or APIs require them.

Every prop SHOULD be typed.

Destructured defaults, `on<Event>` callback props, `handle<Event>` handlers,
descriptive boolean names, unions for exclusive alternatives.

`children` or named regions are RECOMMENDED.

Compound components, shared hooks.

Maintained headless primitives are RECOMMENDED for complex accessible
interactions.

Controlled versus uncontrolled ownership SHOULD be explicit.

Controlled versus uncontrolled ownership MUST NOT switch during a component's
life.

Keys SHOULD be stable and unique among siblings.

Keys MUST NOT be generated during render.

Indexes SHOULD be used as keys only for static lists.

In JSX, the left operand of `&&` MUST be a boolean.

Components SHOULD return `null` for nothing, and use fragments for siblings.

## Wrapping native elements

Single-element wrappers SHOULD accept native props, and forward the unused ones,
including `ref`.

`type="button"` is RECOMMENDED.

New `forwardRef` SHOULD be avoided.

Composite wrappers MUST NOT spread props onto one child.

## State

Components SHOULD derive values during render.

Components MUST NOT duplicate computed state.

Components SHOULD NOT mirror props into state.

IDs, flat structures, status unions, lazy initialization for expensive values.

Pure updater functions at the nearest common owner are RECOMMENDED.

Updaters MUST be pure.

State SHOULD be reset with `key`.

## Effects

Effects SHOULD be used for external synchronization.

Derived state and effect chains SHOULD be replaced with calculations or event
handlers.

Parents SHOULD be notified during actions.

Code MUST NOT rely on effects with empty dependency arrays for once-only
initialization.

Effects MUST include every reactive dependency, without suppressions.

For reading the latest non-reactive values in React 19.2 and later,
`useEffectEvent` is RECOMMENDED, used exclusively inside effects.

Events MUST NOT be passed around.

Dependencies MUST NOT be hidden.

Effect callbacks MUST NOT be async.

Effects SHOULD return cleanup for started work, including for hidden activity.

Effects SHOULD guard fetch races.

`useLayoutEffect` SHOULD be reserved exclusively for prepaint layout
measurement and correction.

Few, purpose-specific hooks are RECOMMENDED.

## Custom hooks and refs

The `use` prefix SHOULD be used only for custom hooks, and always for custom
hooks that call hooks.

Hooks SHOULD return objects, unless they return up to two renameable values.

Displayed data SHOULD be kept in state.

Code MUST NOT access `ref.current` during render, except for lazy
initialization.

Props are RECOMMENDED over imperative methods wherever possible.

## State management

Local state or reducers SHOULD manage related changes.

The URL SHOULD manage navigation.

Forms SHOULD manage fields.

Framework loaders or TanStack Query SHOULD manage server data.

Server data MUST NOT be cached manually in client stores.

Feature query keys SHOULD be centralized.

Offline persistence and replay SHOULD use library support.

Infrequently changing context SHOULD be split.

Providers SHOULD be stabilized.

Custom hooks SHOULD check that a provider is present.

Zustand is RECOMMENDED beyond context.

Selectors SHOULD be narrow.

Selectors SHOULD NOT allocate fresh arrays or objects per call.

Custom stores MUST use `useSyncExternalStore`, with snapshots that stay stable
until a change.

## TypeScript

Code SHOULD follow TS-36 (ECMAScript).

Adjacent named props types are RECOMMENDED over `React.FC`.

`React.ReactNode` SHOULD be used for content, `React.ComponentProps` for
wrappers, and discriminated unions for related props and reducer actions.

External data MUST be validated at runtime.

## Forms

Native forms and server actions with `useActionState` and `useFormStatus` are
RECOMMENDED.

Forms MUST NOT be submitted via click handlers outside the form.

Uncontrolled `FormData` is RECOMMENDED, unless live values matter.

React Hook Form MAY be considered for complex validation.

Servers MUST always validate.

Every input MUST be labeled, using `useId` for associations.

## Rendering and frameworks

Next.js or React Router framework mode is RECOMMENDED.

Vite suits client-only applications.

Projects MUST NOT start with Create React App.

Routers SHOULD be defined at module scope, and links favored.

Server Components are RECOMMENDED.

State, effects, browser APIs, and handlers require `"use client"` boundaries.

Client boundaries SHOULD be kept narrow.

Props that cross them MUST be serializable.

Server modules SHOULD be protected with `server-only`.

Every Server Function MUST authenticate, authorize, and validate inputs.

Hydration requires identical, valid initial markup, `useId`, and no
environment-dependent reads during render.

Code SHOULD suppress only differences that are understood.

One title, with framework metadata for nested overrides, is RECOMMENDED.

## Performance

Teams MUST measure before optimizing.

Teams SHOULD profile production renders.

An exactly pinned React Compiler, staged adoption.

Tested memoization changes are RECOMMENDED.

Temporary compiler opt-outs MUST NOT be left permanently.

Code SHOULD defer expensive views, debounce requests, virtualize slow lists,
and parallelize independent loads.

Controlled text values MUST NOT be transitioned.

Transition updates SHOULD be rewrapped after `await`.

Code SHOULD split routes, declare lazy components at module scope, and inspect
bundles after adding dependencies.

## Error handling and loading states

Applications MUST have a root error boundary with a fallback, which reports
errors.

Regional recovery and retry are RECOMMENDED.

Code SHOULD handle event and external async errors locally.

Suspense regions SHOULD be meaningful, with size-matched placeholders.

Promises consumed by `use` MUST NOT be created during render.

## Security

Unavoidable raw HTML MUST be sanitized immediately.

Teams SHOULD review third-party sinks and validate URL schemes.

Untrusted props MUST NOT be spread.

Secrets MUST NOT be exposed.

`<` MUST be escaped in embedded state.

Teams SHOULD keep React and framework patches current.

A strict Content Security Policy (CSP) is RECOMMENDED.

## Testing

React Testing Library with Vitest or Jest, accessible queries, user-event,
asynchronous assertions, shared providers.

MSW (Mock Service Worker) are RECOMMENDED.

Tests MUST NOT shallow-render components, or assert internal props or state.

Hooks SHOULD be exercised through the components that use them, and browser
flows with Playwright.

## Filesystem

`.tsx` or `.jsx` SHOULD be used for files with JSX, and `.ts` or `.js`
otherwise.

Code SHOULD be grouped by feature.

Elements MUST remain independent of features and views.

Feature `index.ts` APIs, thin views.

Separate end-to-end tests are RECOMMENDED.

Components SHOULD use PascalCase, with `View` and `Context` suffixes.

Hooks and operations SHOULD use camelCase.

Directories and utilities SHOULD use kebab-case.

## Cross-platform React

Shared Expo and React Native code is RECOMMENDED for web and native products.

Differences SHOULD be isolated behind platform modules that export identical
APIs.

Teams MUST NOT adopt React Native speculatively for web alone.
