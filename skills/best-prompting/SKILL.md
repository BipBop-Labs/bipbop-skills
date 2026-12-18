---
name: best-prompting
description: Mejores prácticas, agnósticas al modelo, para escribir y revisar los prompts de los agentes LLM que construimos en nuestro producto. Úsala cuando escribes, editas o revisas un system prompt, una descripción de tool, un prompt dentro de un pipeline o un brief que un agente del producto envía a sus subagentes. Úsala también cuando depuras un prompt que no se comporta como esperas y cuando revisas PRs que tocan prompts del producto. No es para briefs que un asistente de código (Claude Code, Codex) escribe para sus subagentes, ni para CLAUDE.md o AGENTS.md, ni para skills, ni para prompts de compactación de un asistente de código.
---

# Best prompting

Use this skill to write and review the prompts of the LLM agents in our product.
Where the behavior differs between models, a test settles the question, not a rule.

The explicit instructions of the person win over this skill.
Prefer repository conventions over these defaults. Flag conflicts with reproducible evidence.

## When to use

Use this skill for these texts of a product agent:

- a system prompt;
- a tool description;
- a prompt inside a pipeline;
- a brief that a product agent sends to its own subagents.

Use it when you write a new prompt, edit or review a prompt, find why a prompt misbehaves, or move a prompt to a different model.

Do not use it for these texts:

- a brief that a coding assistant (Claude Code, Codex) writes for its own subagents;
- a CLAUDE.md or AGENTS.md file;
- a skill;
- a compaction prompt of a coding assistant.

Text that people see in an interface follows `microcopy`.

## Diagnose or review a prompt

Inspect each call after middleware. Trace message roles, order and text to their sources.
Without traces, render local fixtures. If that fails, use the cold read below and report the gap.
If fixtures stop before middleware, report that limit. Only claim parity for the stages you checked.

Before you change the text, find which of these causes the failure:

- **Missing context.** The model did not have a fact, a definition, or the purpose of the task. Give it.
- **Conflicting instructions.** Two parts of the prompt disagree, or the prompt and another loaded file disagree. Remove the conflict. A third rule makes it worse.
- **An instruction that over-applies.** A rule that exists causes the behavior. Remove the rule or make it narrower.
- **A tool problem.** The tool is missing, its description is bad, or it returns data that the model cannot use.
- **A rule that needs enforcement.** A prompt explains policy. Use a schema, validator or permission check to enforce it.
- **No way to tell.** There are no cases to run, so nobody knows if a change helped.

When the fix is a tool, a validator, or a permission, say so.
A change outside the prompt is a valid result of prompt work.
The prompt then gets one sentence of policy, so the model can explain the limit.

## Choose the test

- **Diagnosis only.** Report evidence and unknowns. Stop before editing.
- **Refactor only.** [Replay each call](references/testing.md#replay-each-call). If messages match byte for byte and only source layout changed, report coverage and stop.
- **Behavior change.** Compare both versions on the same [eval cases](references/testing.md).

## Procedure

1. Write down the outcome and how you recognize a good output. Collect a few inputs to try, and include difficult ones.
2. Write the smallest prompt that fully describes the behavior you want. "Smallest" means nothing unnecessary. That is often still long.
3. Run the prompt on the model that it will ship on. Read the outputs.
4. For each failure, find the cause and fix the cause. Each instruction in the prompt must come from a stated requirement or from a failure that you saw.
5. Change one thing at a time. Run the same inputs again.
6. Before you finish, read the whole prompt again. Look for contradictions, duplicate rules, and text that does no work.

Sometimes you cannot run the prompt, because you have no access to the model, the tools, or the data.
Then replace steps 3 to 5 with a cold read:

1. Give the draft and the requirements to a fresh reader. Do not give your reasoning.
2. Tell the reader to go through a hard case and to say where the prompt lets the wrong thing happen.
3. Say clearly that the prompt is not tested. List the cases to run first.

The prompt can depend on a fact that you do not have, for example how an approval arrives or what a tool returns.
Mark that fact as an assumption for the person who deploys the prompt.
To the model, an invented fact reads the same as a real one.

For a prompt that will run many times, read `references/testing.md` before step 1.

## Principles

Before drafting or reviewing, apply the [rules for clear, consistent instructions](references/instructions.md).

Use the [examples, output and verification guide](references/structure.md) to define the output and the limits of agent actions.

## Defaults that change between models

Read the [model guidance](references/models.md) before choosing defaults or changing models.

## Review a prompt

Check roles and order after middleware as described above.
Then report the findings, the most consequential first.
For each finding, give the problem, its location in the prompt, and the change that fixes it.
List separately the questions that block the release and that only the author can answer.
If you did not run the prompt, say so. The findings are then predictions from a reading, and any text that you propose to add is a draft to test.
Include a rewritten prompt when the person asks for one.

1. **Contradictions** inside the prompt, and with other text loaded with it.
2. **Missing context**: purpose, audience, quality bar, definition of done, stop conditions, and what to do when a tool fails or returns nothing.
3. **Rules that belong in code**, because they must hold every time. Also **tools that the prompt expects but the model does not have**.
4. **Too much strength**: capitals, stacked absolutes, the same rule repeated, emphasis on many lines.
5. **Broad prohibitions and filters with no scope** that a literal reader would over-apply.
6. **Scripts where an outcome is enough**, and vague adjectives where the prompt needs a concrete shape.
7. **Leftovers** from an earlier model or an earlier version of the task: persistence nudges, verification reminders, format bans, and instructions for tools that no longer exist.
8. **Examples**: one example that the model will copy as a whole, several that are too similar, or any that disagree with the rules.
9. **Text that does no work**: restated defaults, encouragement, incentives and threats, and a role line in place of real context.
10. **Who can authorize what**, when the people who talk to the model are not the people who run it.

When you can run the prompt, judge it by its outputs.
A prompt that reads well and fails its cases is not good. A plain prompt that passes them is good.

## References

- Read `references/agents-and-tools.md` when the prompt belongs to an agent that has tools, delegates to subagents, loads files on demand, or runs long enough for the harness to compact its context. The file starts with a list of contents. Read the sections that apply.
- Read `references/testing.md` when you write or change a prompt that will run many times, or when you change models.

## Verification

The work is done when:

- you verified byte-for-byte parity for a refactor or ran the prompt on the target model. If neither was possible, report why and what you checked instead;
- the response reports the comparison or the outputs you read and any remaining failures;
- each instruction that you added or removed comes from a stated requirement or a behavior that you saw, and the facts that the author did not have are marked as assumptions;
- a final read found no contradictions and no repeated rules.
