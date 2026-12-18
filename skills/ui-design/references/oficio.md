# Craft floor

The minimum that every interface meets, whatever the brand. If the project's design system defines something different, the design system wins.

## Components

- Each interactive control has all its states: normal, hover, visible focus, active, disabled, loading, and error, plus selected when it applies. A component that has only the resting state is not finished.
- Buttons are ordered by importance (primary, secondary, tertiary), not colored by meaning. There is only one primary action per surface.
- A destructive action names the full action ("Eliminar proyecto", never "Confirmar") and leaves the focus on cancel.

## Forms

- The label is visible above the field. The placeholder shows the format and does not replace the label.
- The error goes under the field, says what happened and what to do, and keeps what the person typed.
- Each field uses its input type (`email`, `tel`, `number`) so that the phone shows the correct keyboard.
- Validation runs when the person leaves the field, not on every keystroke.

## Tables

- Text is left-aligned. Numbers go on the right and with `tabular-nums`.
- The header stays fixed in long tables. Separators are subtle.
- The actions of a row can be reached with the keyboard, not only with hover.

## Page states

- **Loading:** if the wait is longer than about 300 ms, show what is loading.
- **Empty:** one sentence with what it is and what to do, without apologies.
- **Error:** what happened, why, and what to do. It never blames the user.

## Layout

- Spacing comes from a scale. It is tight inside a group and loose between groups.
- Reading columns have 60 to 75 characters per line.
- Density depends on the type of screen: a work tool allows more than a public page.

## Motion

- Motion only communicates a change of state.
- It lasts less than 300 ms, with ease-out easing. Animate only `transform` and `opacity`.
- `prefers-reduced-motion` turns off all custom animation.
- Nothing is animated in an action that is repeated many times.

## Phone

- The screen works at 390px without horizontal scroll.
- Touch targets measure at least 24px, and 44px is recommended.
- Inputs use 16px type or larger so that iOS does not zoom in.
- Dialogs become a sheet that slides up from the bottom.

## Accessibility (WCAG 2.2 AA)

- Text has a contrast of 4.5:1, and components and large text 3:1.
- Focus is always visible and everything can be used with the keyboard.
- Icon-only buttons have `aria-label`. Decorative icons have `aria-hidden`.
- Color is never the only signal.
- Errors with `role="alert"`, dialogs with `role="dialog"` and trapped focus, and bars with `role="progressbar"` and their values.
