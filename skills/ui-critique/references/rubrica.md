# Critique guidelines

## Nielsen's heuristics

Each heuristic gets a score from 0 to 4. A 4 is truly excellent, not "good enough". If a heuristic does not apply to the screen (for example, help on a public page), write `n/a` with the reason and calculate the maximum over the ones that do apply.

| # | Heuristic | What to look at |
| --- | --- | --- |
| 1 | Visibility of system status | Does the person know what is happening: loading, saving, progress, where they are? |
| 2 | Match with the real world | Does it use the person's words and order, not the system's? |
| 3 | Control and freedom | Can they undo, cancel, and leave without losing work? |
| 4 | Consistency and standards | Does it behave like the rest of the product and like the sites the person already knows? |
| 5 | Error prevention | Does the design prevent the error before it happens (limits, confirmations, default values)? |
| 6 | Recognition rather than recall | Are the options and the data in view when they are needed? |
| 7 | Flexibility and efficiency | Does someone who uses it every day have shortcuts and batch actions? |
| 8 | Aesthetic and minimalist design | Does each element earn its place? Is there filler? |
| 9 | Recovery from errors | Does the error say what happened, why, and what to do, in simple words? |
| 10 | Help and documentation | Is the help where it is needed, without having to look for it? |

Scores: 0, absent or broken. 1, serious problems. 2, partial. 3, good with minor issues. 4, excellent.

Bands over the percentage of the applicable maximum: 90% or more is excellent, 70% good, 50% acceptable, 30% poor, and below 30% critical. Almost all real interfaces fall between 50% and 80%.

## Severity

| Level | Meaning |
| --- | --- |
| P0 | Blocks: the person cannot finish the task, loses data, or is shut out by accessibility. |
| P1 | Costs a lot: the task gets done, but with errors, doubts, or extra steps. Visibly breaks the manual. |
| P2 | Annoys: inconsistencies, text, or details that reduce trust. "Made by AI" signals. |
| P3 | Polish: improvements that nobody would miss today. |

## Default personas

Use them only if the project's design system does not define its own. Choose the two or three that matter most for the screen.

- **Expert in a hurry:** uses the tool every day and wants shortcuts, keyboard, and zero extra steps.
- **First time:** does not know the product or its vocabulary. Arrives without context.
- **Uses a keyboard or screen reader:** does not see hover or distinguish colors.
- **On the phone:** arrived through a shared link, with one hand, little patience, and maybe a bad connection.
- **Tests the edges:** pastes very long text, leaves fields empty, and presses the same button twice.
