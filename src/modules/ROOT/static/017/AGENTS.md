# TS-17: Graphical User Interfaces (GUIs)

<!-- 📝 DRAFT -->

<!--
Compact version of TS-17 for AI agents.

Apply when building or reviewing graphical interfaces across platforms. You
SHOULD consult the full standard for details, examples, and exceptions. The full
standard takes precedence over this summary.

You MUST NOT invent platform conventions or accessibility test results. You
SHOULD flag unclear target platforms and recovery requirements for
clarification.

Source: https://kieranpotts.com/standards/017
-->

Graphical user interfaces (GUIs) present information and controls visually.

TS-15 (User Interfaces) applies for general interface design, and TS-18 (Web
GUIs) applies for web implementation.

## Platform conventions

GUIs MUST follow platform conventions.

Native controls are RECOMMENDED.

Custom controls MUST replicate the full contract of the native control they
replace, including accessibility and keyboard behavior.

Terminology and concepts SHOULD stay consistent across platforms, while
honoring local idioms.

Teams SHOULD reuse a design system.

## Layout and navigation

Each view SHOULD have one obvious primary action.

Related items MUST be grouped.

Groups MUST be separated visibly.

Layouts MUST reflow independently of device dimensions, density, or
orientation.

Layouts MUST remain usable at 200% text size without clipping, truncation, or
overlap.

Users MUST know where they are, how they arrived, and how to leave safely.

Navigation SHOULD stay visible and consistent.

On return to a view, the GUI SHOULD restore scroll position, selection,
filters, and entered data.

## Controls and input

Controls MUST match the data they edit.

Switches SHOULD be used for immediate binary changes, and checkboxes for
deferred ones.

Small exclusive sets SHOULD be shown as radio buttons or segments.

Larger sets SHOULD use dropdowns or comboboxes, adding filtering for long
lists.

Text fields SHOULD declare appropriate types.

GUIs SHOULD support multiple input methods.

Functionality MUST NOT depend on hover alone.

Targets MUST measure at least 24×24 pixels, or have equivalent clear space.

Primary touch targets SHOULD be at least 44×44 pixels.

Primary touch targets SHOULD be separated from their neighbors.

Inputs MUST have persistent, visible labels.

Validation on blur or submit is RECOMMENDED.

Errors SHOULD appear beside the fields.

Errors SHOULD also be summarized when submission fails as a whole.

Error messages and retention of the user's input are REQUIRED.

## States and feedback

Loading, loaded, empty, no-results.

Error states MUST be designed explicitly.

An empty state SHOULD explain how to add the first item.

Errors MUST identify the failure and how to recover.

GUIs SHOULD acknowledge all input visibly and immediately.

GUIs MUST show progress for operations beyond about one second.

Determinate progress is RECOMMENDED for known totals.

Beyond about ten seconds, a GUI SHOULD show determinate progress and allow
background work.

Content MUST NOT shift after it has been presented.

Optimistic updates, which show success before the server confirms, MAY suit
fast, reliable, easily reversed actions.

When using optimistic updates, a GUI MUST surface failures and reconcile state.

Essential information MUST remain available beyond transient alerts.

## Error prevention and recovery

GUIs SHOULD constrain invalid input.

GUIs MUST explain disabled controls.

Destructive actions MUST be separated visually and spatially from other
actions.

Immediate, reversible actions with undo are RECOMMENDED, including for
editing.

Confirmation SHOULD be reserved for serious or irreversible consequences.

Confirmations MUST name the object, the consequences, the reversibility, and
the button actions.

Destructive choices MUST NOT be the default or initially focused.

Deliberate gestures are RECOMMENDED for catastrophic changes.

GUIs SHOULD protect work across dismissal, navigation, and restart, with drafts
or warnings.

Session expiry MUST NOT silently lose data.

## Accessibility

Accessibility MUST be designed in from the start.

Conformance MUST be verified.

GUIs SHOULD apply WCAG 2.2 AA (the Web Content Accessibility Guidelines),
mapping its criteria to native equivalents.

Teams SHOULD test keyboard-only and screen reader use on every platform.

All functions MUST work by keyboard.

Tab and Shift+Tab SHOULD move between components.

Arrow keys SHOULD move within a composite component that has one tab stop.

Focus SHOULD stay visible and escapable.

Focus SHOULD move off removed controls.

Dialogs MUST take and contain focus.

Dialogs MUST restore it to the opener on close.

Visible focus indicators, controls, meaningful graphics.

Large text MUST reach a 3:1 contrast ratio.

Other text MUST reach a 4.5:1 contrast ratio.

GUIs MUST NOT rely on color alone to convey information.

GUIs SHOULD respect reduced-motion preferences.

GUIs SHOULD allow pausing of moving, blinking, or updating content.

GUIs SHOULD limit flashing to three times per second.

Custom controls MUST expose role, name, and state to accessibility APIs.
