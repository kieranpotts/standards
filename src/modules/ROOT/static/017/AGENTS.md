# TS-17: Graphical User Interfaces (GUIs)

<!--
Compact version of TS-17 for AI agents.

Apply when building or reviewing graphical interfaces across platforms. Consult
the full standard for details, examples, and exceptions. The full standard
takes precedence over this summary.

Do not invent platform conventions or accessibility test results. Flag unclear
target platforms and recovery requirements for clarification.

Source: https://kieranpotts.com/standards/017
-->

GUIs present information and controls visually. Apply TS-15 for general
interface design and TS-18 for web implementation.

## Platform conventions

Follow platform conventions (REQUIRED). Prefer native controls. Custom controls
MUST replicate their full contract, including accessibility and keyboard
behavior. Keep terminology and concepts consistent across platforms while
honoring local idioms. Reuse a design system.

## Layout and navigation

Give each view one obvious primary action. Group related items and separate
groups visibly (REQUIRED). Layouts MUST reflow independently of device
dimensions, density, or orientation and remain usable at 200% text size without
clipping, truncation, or overlap.

Users MUST know where they are, how they arrived, and how to leave safely.
Navigation SHOULD stay visible and consistent. Restore scroll position,
selection, filters, and entered data on return.

## Controls and input

Controls MUST match the data. Use switches for immediate binary changes and
checkboxes for deferred ones. Show small exclusive sets as radio buttons or
segments. Use dropdowns or comboboxes for larger sets, adding filtering for
long lists. Declare appropriate text field types.

Support multiple input methods. Nothing may depend on hover alone. Targets MUST
measure at least 24×24 pixels or have equivalent clear space. Aim for at least
44×44 for primary touch targets and separate neighbors.

Inputs MUST have persistent visible labels. Prefer validation on blur or
submit. Show errors beside fields and also summarize them when submission fails
as a whole. These messages and retention of input are REQUIRED.

## States and feedback

Explicitly design loading, loaded, empty, no results, and error states
(REQUIRED). Explain how to add the first item when empty. Errors MUST identify
failure and recovery.

Acknowledge all input visibly and immediately. Show progress beyond about one
second (REQUIRED). Prefer determinate progress for known totals. Beyond about
ten seconds, show determinate progress and allow background work. Content MUST
NOT shift after presentation. Optimistic updates MAY suit fast, reliable,
easily reversed actions. Surface failures and reconcile state (REQUIRED).
Essential information MUST remain available beyond transient alerts.

## Error prevention and recovery

Constrain invalid input. Explain disabled controls and separate destructive
actions visually and spatially (REQUIRED). Prefer immediate reversible actions
with undo, including editing. Reserve confirmation for serious or irreversible
consequences.

Confirmations MUST name the object, consequences, reversibility, and button
actions. Destructive choices MUST NOT be default or initially focused. Prefer
deliberate gestures for catastrophic changes. Protect work across dismissal,
navigation, and restart with drafts or warnings. Session expiry MUST NOT
silently lose data.

## Accessibility

Design for accessibility from the start and verify conformance (both REQUIRED).
Apply WCAG 2.2 AA, mapping criteria to native equivalents. Test keyboard-only
and screen reader use on every platform.

All functions MUST work by keyboard. Tab and Shift+Tab move between components,
arrows within a composite at one tab stop. Keep focus visible and escapable,
moving it off removed controls. Dialogs MUST take and contain focus, restoring
it to the opener on close.

Visible focus indicators, controls, meaningful graphics, and large text MUST
reach 3:1 contrast, other text 4.5:1. Never rely on color alone. Respect
reduced motion, allow pausing moving, blinking, or updating content, and limit
flashing to three times per second. Custom controls MUST expose role, name, and
state to accessibility APIs.
