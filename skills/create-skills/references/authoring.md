## 3. Choose the directory layout

Use one self-contained directory for each skill:

```text
skills/<skill-name>/
├── SKILL.md
├── references/   # optional detailed material
├── scripts/      # optional deterministic automation
└── assets/       # optional static resources
```

Use lowercase `kebab-case` for the folder name and the skill name.
Keep all relative links inside the plugin root.
Do not use machine-local paths, or symlinks that point outside the repository.

Add a support directory only when the skill needs it:

- `references/`: detailed guidance, API notes, schemas, checklists, or source summaries that the model loads only when it needs them;
- `scripts/`: deterministic work that is difficult to do correctly with ordinary tools;
- `assets/`: templates, images, fixtures, or other static inputs that the outputs use.

Do not add empty directories. Do not copy the skill tree for each host.

## 4. Write portable frontmatter

The portable minimum is:

```yaml
---
name: example-skill
description: Perform a specific workflow. Use when the user asks for X or needs Y.
---
```

Rules:

- `name` is the same as the directory name.
- `name` is stable and descriptive, and uses `kebab-case`.
- `description` states the capability and the activation conditions.
- Put the detailed procedure, the output format, and the safety rules in the body, not in the description.
- Make the description precise, so that the skill does not activate for unrelated requests.
- Add a host-specific field only when the current official schema supports it and the skill needs it.

If the skill activates at the wrong time, fix the description first. Do not add defensive text to the body for this problem.

## 5. Write an actionable body

Use only sections that change behavior. The default structure is:

```markdown
# Skill title

Short scope statement.

## When to use
- Positive triggers.
- Counter-triggers.

## Prerequisites
- Exact tools, access, files, and setup.

## Procedure
1. Action with a checkable completion criterion.

## Pitfalls
- Specific failure modes and recoveries.

## Verification
- Evidence that proves the workflow succeeded.
```

### Procedure rules

- Put dependent steps in an explicit order.
- End each important step with an observable completion criterion.
- Name the correct tool or integration when the choice matters.
- Run work in parallel only when the tasks are independent.
- State what the model does when an input or a tool is missing.
- Keep a draft of an action separate from its execution in an external system.
- After a write, require a check of the result. Do not trust a success message.
- When an explicit user instruction and a default in the skill disagree, the user instruction wins.

### Writing rules

- Give direct instructions. Do not give background explanation.
- State each rule once, and use the same term for the same thing every time.
- With each important prohibition, state the behavior that is allowed in its place.
- Give the reason for a rule only when the reason helps the model with edge cases.
- Use absolute words ("always", "never") only for requirements that have no valid exception.
- Use invented examples that teach the correct pattern and show no real data.
