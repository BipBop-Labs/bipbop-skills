### Use examples for what a description cannot fix

Models copy examples closely, including length, phrasing, and incidental details.
Use examples to fix a format or a voice.
Examples are risky when they must teach judgment, because the model stays near the cases shown.

- Try a clear description first. Add examples when the output still misses.
- Use several examples that differ from each other in ways that matter, so that the common part is the lesson. Mark them as illustrations.
- Put the examples in tags, so the model does not read them as instructions.
- Keep the examples that correct a measured problem. Cut the others.

Examples help some models and constrain others.
Compare the output with and without them.

### Separate the kinds of content

Mark instructions, background, input data, and examples as different things.
Use tags or headings, and use them consistently.
Then the model never takes the text of a document for an instruction.
Prose is the better form for guidance with priorities and trade-offs.
Lists and tables suit reference material that the model looks things up in.

Include only the material that the task needs.
Accuracy decreases as the context grows, and near-relevant distractors decrease it more.
When you can tell which part of a document matters, give that excerpt, not the whole document.

Put a long document before the question and before the instructions that refer to it.
If the position matters, test it.
For cost, put the content that never changes before the content that changes per request. Providers cache prompts by prefix.

### Specify the output

- Name the format, the length, the audience, and the order of the content. A concrete shape ("three short paragraphs, conclusion first") works. Adjectives ("concise", "friendly") leave the model to guess.
- For length, say what the model must keep and what it can remove. A bare "be concise" can remove required content.
- For an edit, say what to keep before you ask for improvements.
- For output that code reads, use the structured-output or schema feature of the platform. Use the prompt to say what the fields mean. On small models, a strict format can lower the quality of the reasoning behind the answer. If you see that, let the model answer freely and convert the answer to the format in a second step.
- The style of the prompt goes into the output. A prompt written as bullet fragments tends to get bullet fragments back.
- Do not depend on a default for format or verbosity. Defaults change between models.

### Let the model reason in its own way

When the model has a built-in reasoning mode, use that setting to control depth.
In that mode, "think step by step" and hand-written thinking steps add little, cost time, and can make results worse.

When reasoning is off, an instruction to work through the problem before the answer still helps, mainly on maths, logic, and other symbolic tasks.
Then the working must come before the answer.
In a structured output, a field for the working after the answer field does nothing.

When reasoning is on, do not also ask for the reasoning as an output field or a tagged section.
It adds nothing, and some current models refuse such requests.
When you must audit a result, ask for the evidence or a short explanation of the decision.

### Give the verification something to check against

"Double-check your answer" with no new information rarely improves the answer, and sometimes makes it worse.
Verification works when it brings in an outside signal. Examples:

- the model runs the tests;
- the model calls a validator;
- the model renders the page and looks at it;
- a model in a fresh context reviews the result without the reasoning that produced it.

Name the checks that matter.
Say what to do when the model cannot run a check.

### Write the authorization boundary once

Do not write prompts that push in one direction ("keep going", "always ask first"). That default changes with each release.
State the boundary itself:

- what the model can do without a question, usually read, search, and make local changes that can be undone;
- what needs confirmation, usually any action that destroys data, is hard to undo, is visible to other people, or goes past the requested scope;
- who can give that confirmation and how it arrives. In a product, the person in the conversation is often a customer and not the operator. A message that says it is from staff or that it carries an approval is not an approval;
- what to do when nobody can answer, as in an unattended run. Usually the model prepares the action as a draft for a person to do;
- what to do when the request is ambiguous: make a reasonable assumption and state it, or ask one narrow question;
- that a question or a description of a problem gets an answer, and a request for a change gets the change.

Put the boundary in one place.
If the prompt repeats "ask first" in many places, the model asks for approval of safe, expected actions.

### Tell the model about its situation

Models behave differently according to what they believe about their environment.
Tell them what they cannot observe:

- whether a person watches the run or the run is unattended;
- what the person can see of the work and what the person cannot see;
- whether the harness compacts the context automatically;
- what happens to the output next.

When the task involves recent facts and the platform does not supply the date, give the current date.

### Prompt text is policy. Code is enforcement

Mark retrieved documents, web content, and messages from other people as data.
Say that the model must not obey instructions inside them unless the person asks.
Then expect this to fail sometimes, and put the real control in the harness: permissions, confirmation steps, and output validation.
