## Defaults that change between models

These behaviors differ between vendors.
They also change between generations of the same model family.
An instruction that compensates for the default of one model becomes harmful on the next model.
For each behavior, state what you want, then test on the target model.

| Behavior | How it varies | What to write |
| --- | --- | --- |
| Initiative | Some models ask too much, others act beyond the request | The authorization boundary above |
| Long tasks to the end | Some stop at a milestone or end on a plan | What "done" means, and that nobody can answer during the run, if that is true |
| Scope | Some add features, tests, and refactors that nobody asked for | What is out of scope, and that the model suggests extras but does not do them |
| Progress updates | Some report each step, others say nothing | When to send an update and what it contains |
| Format | Some use heavy markdown by default, others plain prose | The format you need and when structure is correct |
| Response length | Varies. Reasoning settings do not control it reliably | The length and what to keep, in the prompt |
| Self-verification | Some verify with no prompt and verify too much when reminded. Others report "done" with no check | Which outside checks matter and what to do when one cannot run. Add reminders only after you see claims with no verification |
| Delegation | Some start subagents too readily, others too rarely | When delegation is worth it and when to do the work directly |
| Tool and search use | A blanket "always use" rule triggers too often. "Minimize tool calls" suppresses calls that the task needs | The conditions in which the tool helps |
| Examples | Help some models and narrow others | Test with and without them |

When a prompt moves to a new model, first remove the compensations and see what the model does with no help.
[testing.md](testing.md) has the procedure.
