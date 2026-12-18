---
name: commit
description: 'Creates atomic, well-written commits from an agent: reviews the real diff, chooses what to stage, follows the repository style, and respects the hooks. Use when the person asks to commit, says "haz un commit", or gives a message as a guide.'
---

# Commit

This guide helps an agent create commits that another person can read, review, and revert without surprises.

## When to use

- The person asks to commit the current changes.
- The person gives a message or context as a base.
- Do not use this skill for push, PRs, rebase, amending commits that are already pushed, or rewriting history.

## Preconditions

- The person asked to commit. Do not commit on your own initiative.
- The branch is not the main branch. If `git branch --show-current` returns `main` or `master`, create a branch before you commit.

## Procedure

1. **Read the real state, not the session memory**
   - Use `git status` to see the modified, staged, and untracked files.
   - Use `git diff` and `git diff --staged` to review the content, not only the names.
   - Use `git log --oneline -10` to copy the format, the language, and the conventions of the repository.
2. **Decide the scope and split if needed**
   - Make one commit per logical unit: changes that you would revert together go in the same commit.
   - Split when the tree mixes topics: refactor and feature, mass formatting and logic, unrelated backend and frontend, or new dependencies and their use.
   - Do not split changes that do not compile or do not pass the tests separately. If you are unsure about two coupled commits, leave one.
   - To split, repeat the stage → commit cycle for each topic. Follow the dependency order: first what the rest needs (renames, utilities, migrations), then what uses it.
   - If a file has changes from two topics, use `git add -p` to stage only the hunks of one topic.
   - Leave out what does not belong to any commit: experiments, debug prints, scratch files, local configuration.
3. **Stage explicitly**
   - Use `git add <path>` file by file or by a narrow directory.
   - Do not use `git add -A`, `git add .`, or `git commit -a`. These commands add files that nobody reviewed.
   - Before you commit, reread `git diff --staged`. Only that content stays in the history.
4. **Write the message**
   - Follow the repository format. If the repository uses conventional commits, use `type(scope): description`, with the types `feat`, `fix`, `refactor`, `test`, `docs`, `style`, and `chore`.
   - Write the first line in fewer than 72 characters, in the imperative, and in the language that the repository already uses.
   - In the body, explain the why and the decisions that are not obvious. The diff already shows the what.
   - Use bullets only if there are several significant changes.
   - Do not add agent attribution or co-authorship, unless the repository or the person asks for it.
5. **Commit**
   - Run `git commit` with the message that you wrote.

## Pitfalls

- **Hooks.** If a hook fails, git did not create the commit. Fix the cause. Stage again the files that the hook modified and commit again. Never use `--no-verify`.
- **Secrets and noise.** Do not commit `.env`, credentials, tokens, dumps, build artifacts, logs, or temporary agent files. If you are unsure, check whether the file should be in `.gitignore`.
- **Destructive commands.** Do not use `git reset --hard`, `git checkout .`, `git clean -fd`, or `git stash drop` to "tidy up" before you commit. These commands delete work that is not yours.
- **Published history.** Do not use `--amend` or force push on commits that are already on the remote, unless the person explicitly asks for it.
- **Inflated message.** Do not describe intent, impact, or motivation that the diff does not support.
- **Honest report.** If something was left uncommitted, if a test fails, or if a hook changed files, say so in the reply.

## Verification

- `git log -1 --stat` shows the commit with the expected message and only the intended files.
- `git status` does not show changes that you wanted to include in the commit.
