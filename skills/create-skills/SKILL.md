---
name: create-skills
description: Create or revise portable agent skills, and validate their packaging. Use when you add a SKILL.md workflow for Claude Code, Codex, or ChatGPT, or when you review a skill for quality, safety, and distribution.
---

# Create skills

Create focused, portable skills. Each skill has clear triggers, a repeatable workflow, and observable completion criteria.
Use the subset of features that Claude Code, Codex, and ChatGPT all support. Use host-specific features only when the task targets one host.

## When to use

Use this skill when you:

- create a new `SKILL.md`;
- restructure or improve an existing skill;
- move a skill into a plugin or marketplace;
- review the activation, instructions, support files, or safety of a skill;
- prepare a skill for public distribution.

Do not create a skill for a one-off fact, temporary task state, or project progress.
Do not create a skill for a workflow that is too small to need reusable instructions.
If the proposed skill overlaps an existing skill by a large amount, improve the existing skill.

## 1. Set the contract

Before you write files, find out:

1. **User goal:** the outcome that the skill supports, in terms the user recognizes.
2. **Triggers:** the requests that must make the model consider the skill.
3. **Counter-triggers:** similar requests that belong to a different skill.
4. **Inputs:** the information, files, credentials, tools, or services that the skill needs.
5. **Actions:** the read-only steps and the possible side effects.
6. **Output:** what the user receives, and in which format.
7. **Success evidence:** the command, artifact, ID, URL, test, or state that proves completion.
8. **Hosts:** Claude Code, Codex, ChatGPT, or a host-specific subset.

If two use cases have different triggers, inputs, permissions, or success criteria, put them in separate skills.
Do not create a router skill that only points at sibling skills.

## 2. Inspect before you write

1. Read the repository instructions, such as `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, and the README.
2. Search the existing skills for triggers, procedures, and names that overlap.
3. Read two or three neighbor skills, and match the conventions of the repository.
4. Read the current official host documentation before you change plugin manifests or use host-specific frontmatter.
5. Read the source material directly. Do not write from memory or from documents that you cannot open.

Completion criterion: you know the target location, the owner, the supported hosts, the overlap decision, and the repository rules that apply.

## 3–5. Write the skill

Follow the [layout, frontmatter and body instructions](references/authoring.md) for each new or revised skill.

## 6. Use progressive disclosure

For Codex, keep the entire UTF-8 file within 8,000 bytes.
Keep `SKILL.md` focused on routing, decisions, and the main procedure.
Move large or specialized material into support files.
Link each support file from `SKILL.md`, and state when the model loads it.

Good:

```text
Read references/api.md only when the task calls the service API.
Run scripts/validate.py after modifying generated configuration.
```

Avoid:

- a large `SKILL.md` that contains material that only rare cases need;
- orphan support files that the main skill does not link to;
- copied documentation that must stay an external link;
- scripts for tasks that existing tools already do reliably.

## 7. Design safe side effects

For each workflow that can change data or external systems:

1. keep discovery separate from changes;
2. read the live state before you decide what to change;
3. define the allowed scope precisely;
4. require confirmation for an action that is destructive, costly, public, or difficult to reverse, unless the user already authorized that exact action;
5. use the tools and credentials with the fewest privileges that the task needs;
6. check the result with a direct read, an ID, a URL, or a test;
7. when practical, explain how to roll back or recover.

Never tell an agent to bypass authorization, disable safeguards, or expose secrets.
Never tell an agent to use destructive commands to get past an error.

## 8. Prepare for public distribution

Before sharing a package, apply the [distribution checklist](references/distribution.md).

## 9. Test activation and behavior

Before you declare the skill complete, create a small evaluation set:

- **positive cases:** typical requests that must activate the skill;
- **negative cases:** similar requests that must not activate the skill;
- **ambiguous cases:** requests where the model must inspect the context or ask a narrow question;
- **failure cases:** missing files, unavailable tools, denied permissions, empty results, and partial responses;
- **side-effect cases:** confirmation, scope limits, checks of the result, and rollback.

Evaluate the two layers separately:

1. **Activation:** did the model choose the correct skill? If not, revise `description`.
2. **Execution:** did the model follow the correct workflow and produce consistent output? If not, revise the body or the support files.

Do not tune the skill against one anecdote.
Use examples that are different enough that the model learns the decision rule, not the surface words.

## 10. Validate the package

Run the [package and installation checks](references/validation.md) before delivery.

## 11. Update repository metadata

When you add a skill to a versioned marketplace:

1. add the skill to the README catalog;
2. update the changelog;
3. increase the plugin version as the repository policy says;
4. keep duplicate compatibility manifests in sync;
5. do not repeat the version in marketplace entries when the plugin manifest is the source of truth;
6. run the validation again after you change the metadata.

A new skill that is backward-compatible is a minor release.
A removal, a rename, an incompatible behavior, or a new mandatory permission is a major change.

## Verification checklist

- [ ] The skill supports one recognizable goal.
- [ ] The positive and negative triggers are explicit.
- [ ] `name` is the same as the `kebab-case` folder name.
- [ ] `description` states the capability and the activation conditions.
- [ ] The prerequisites, failures, side effects, and output are clear.
- [ ] Each important step ends with an observable completion criterion.
- [ ] Each support file is necessary, linked, and loaded only when needed.
- [ ] All paths stay inside the plugin root.
- [ ] The public files contain no private or proprietary data.
- [ ] Third-party material has compatible provenance and attribution.
- [ ] You tested the positive, negative, ambiguous, failure, and side-effect cases.
- [ ] The repository validators and the client installation tests passed.
- [ ] The installed caches contain the expected skill files.
- [ ] You updated the README, the changelog, and the synchronized versions.
- [ ] You checked the Git-backed installation before the release.
