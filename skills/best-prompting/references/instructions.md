## Principles

### Write for a capable reader who has none of your context

The model knows nothing about the product, the audience, the quality bar, or what the team tried last week, unless the prompt says it.
Use this test: give the prompt to a competent colleague who never saw the task.
Ask if that colleague could do excellent work with no questions.
The questions that the colleague would ask show what the prompt is missing.

Say what the task is for and who will use the result.
Tell the model that the summary is for an executive who decides whether to fund a project. Then it makes better choices than a model told only to "summarize".
Spend words where a smart newcomer would go wrong.
Leave out what a capable model does well with no prompt.

Give the whole task in one place.
The model obeys requirements given together more reliably than the same requirements given one at a time over several turns.

A role line ("you are a senior tax lawyer") sets tone, register, and scope.
It does not make the answers more accurate, and it does not replace the context above.

### Describe the destination. Script the route only when the route is the requirement

State the outcome, the criteria for success, the constraints, and when to stop.
Then let the model choose how to get there.
Step-by-step scripts make current models mechanical and block better approaches.

Match the freedom to how fragile the task is:

- When many approaches are valid, give goals and heuristics.
- When an operation is fragile, the order matters, or consistency across runs is the point, give exact steps.
- Smaller models need the opposite. The smaller and faster the model, the more it gains from a longer, explicit, ordered prompt.

Give explicit stop conditions.
Say what "done" means and when to stop the search for information.
Say what to do when the evidence is missing or the task is not possible.
With no stop conditions, models stop too early or continue past the point where the work is useful.
Make sure that the model cannot meet the definition of done without the work.
If "not examined" or "could not determine" is an acceptable final answer, say exactly when. If you do not, the model will use it.

### Give the reason with the rule

"Never use ellipses" is weaker than "a speech engine reads the reply aloud and cannot pronounce ellipses, so leave them out".
The reason lets the model handle cases that the rule did not expect.
The reason also tells the model how much weight the rule has.
A clause is usually enough.
If a rule needs a paragraph of reasons, it probably describes a situation. Write it as a description of that situation.

### Say each thing once, and make the prompt agree with itself

Contradictions do more damage than gaps.
The model applies a rule stated three times too broadly.
Each new rule makes the other rules a little weaker.
The model obeys early instructions more reliably than late ones.

- State each instruction once, in the place where it applies.
- Put the most important instructions first. The context that explains them can come before them.
- Put an exception next to the rule that it changes.
- Make sure that the examples obey the rules around them.
- When there are several sources of instruction (the system prompt, loaded files, the messages of the person), say which source wins. Then remove the conflicts that you find. Models resolve such conflicts unreliably, even when the prompt gives the order.

### Calibrate strength

Use absolute words only for true invariants: safety limits, required output fields, and actions that must never happen.
For a judgment call, write a decision rule that names the consideration: "ask before you act when the action cannot be undone".
Capitals and words like "critical" make a responsive model apply the rule too widely and too rigidly.
Calm, specific words work better.
If the model misses one instruction again and again in tests, make that one line stronger.
Emphasis on many lines singles out none of them.

Leave out tips, threats, flattery, and emotional appeals. They have no reliable effect.

### Say what to do, and keep prohibitions narrow

A positive instruction gives the model a target.
"Write in flowing paragraphs" works better than "do not use bullet points".
A broad prohibition over-applies, because the model obeys it to the letter in situations that the author did not imagine.

When you need a prohibition, limit it to the specific thing and give the alternative.
A named unwanted pattern does work when the pattern is concrete and easy to recognize. An example: the model ends a turn with a request for permission to do work that the person already asked for.

### Expect the model to read the instruction literally

Current models do what the text says.
They do not extend a rule from one item to all items.
They do not infer a request that nobody made.

- State the scope: "apply this to every section", when that is what you mean.
- Say if you want an action or advice. "Can you suggest improvements?" gets suggestions. "Improve this function" gets edits.
- Be careful with filters. Tell a reviewer to report only important issues, and it finds the minor ones but does not report them. When coverage matters, ask for all issues with a severity, and filter in a later step.
- If you want more than the literal request, ask for it. If you want restraint, say what is out of scope.
