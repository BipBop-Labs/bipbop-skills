---
name: pr
description: 'Opens a pull request from an agent with a mandatory self-review (pr-review), a correction loop with fix, base branch selection, and a one-minute description. Use when the person asks to create a PR, says "arma la PR", "abre la PR en draft", "PR contra stg", "stacked PR", or asks to prepare its description.'
---

# Pull request

This guide helps an agent open a PR. The description serves the person who reviews the code and also the client.

A repository or a team can have its own PR skill that extends this one (reviewers, labels, cards). If it exists, that skill says what it adds. The rest comes from here.

## When to use

- The person asks to create a PR or write its description.
- The current branch has commits that are not in the base branch.
- Do not use this skill to review someone else's PR, or to merge or close PRs.

## Preconditions

- The person asked to open the PR. Publishing a PR is an external effect, so do not do it on your own initiative.
- `gh auth status` reports that you are authenticated.
- The branch does not have an open PR. If `gh pr view --json url` returns one, update it with `gh pr edit`. Do not create another one.

## 1. Mandatory self-review

Do not run `git push` or `gh pr create` before you finish this section. Even if the person asks for the PR in a hurry, complete this section anyway.

Read the [base branch rules](references/base.md) to identify promotions.
Two cases skip the loop:

- A flow that already ran the review in a loop on the same `HEAD` commit and the same base, and already decided what to fix. Use the reports from all its rounds, with what was done with each finding, and go to step 10.
- A PR that promotes the integration branch to the default branch. Each change passed its review when it entered the integration branch. Go to section 2.

For all other PRs, read and run [steps 1 to 9](references/autorevision.md) before step 10.
Consult the person about the decisions. Stop the corrections after three rounds or if a problem reappears.
Show the decision table and the full report of the last round.

10. **Green tests.** This step runs before section 2 even if the loop did not run or the person is in a hurry. Only the promotion PR skips it. On the final `HEAD`, run the tests for the areas that the diff touches and the tests that the repository marks as mandatory (`AGENTS.md`, `CLAUDE.md`, or CI). Do not run tests that call paid services, such as a real LLM.
    - If all pass, write down the commands and the result in Verification.
    - If a test fails, run it on the base too. If it fails there, the diff did not break it: show it to the person and ask whether to continue. If you continue, say so in Verification.
    - If the test passes on the base, the diff broke it: do not push. Fix it with `bipbop-skills:fix`, commit, and go back to [step 3](references/autorevision.md). That round counts toward the limit in step 7.
    - If you cannot run the tests (a service or the environment is missing), say so and ask before you continue.

## 2. Missing data: ask, do not guess

If the person did not say these, ask in a single message:

- **Draft or ready for review**.
- **Reviewer on GitHub**.
- **Base**, only if [Base branch](references/base.md) does not resolve it.

## 3. Description

Load `bipbop-skills:writing` before you write the body and apply it to each sentence. Write the body in a temporary file and pass it with `--body-file`, so that the shell does not break the quotes or the backticks.

Read the [template and the rules for each section](references/descripcion.md) before you write the body.

## 4. Create

```bash
git push -u origin <branch>
gh pr create --base <base> --head <branch> [--draft] \
  --title "<concise title>" --body-file <file> [--reviewer <user>] --assignee @me
```

Do not use force push, unless the person explicitly asks for it. Return the PR URL.

## Pitfalls

- **Sensitive data.** In an open repository, the PR body is public. Do not include credentials, local paths, client names, or real data.
- **Wrong base.** Resolve the base before the self-review and before you create the PR. If you correct the base later, the review changes place. The typical error is to use the GitHub default branch in a repository that has `stg`.
- **Promotion confused with work.** Being on `stg` does not by itself say which PR the person wants. If you are unsure between "new branch into `stg`" and "`stg` into `main`", and you have no signal from the person or from the state of the branches, ask.
- **Inflated description.** A small PR has short sections. Do not invent risks, migrations, or tests that do not exist.
- **Patches on symptoms.** Do not patch findings one by one, and do not put `nitpick` or `Follow-up:` items into the loop. If the fixes do not close the root cause, stop the loop and follow step 8.
- **Pending work.** If you left something out of scope or a test fails, say so in the PR body, not only in the chat.

## Verification

- `gh pr view --json url,baseRefName,reviewRequests,body` shows the base that Base branch gave (or the one that the person named) and the requested reviewer.
- Except in a promotion, step 10 ran on the pushed `HEAD` and the tests ended green, or the person approved continuing with the failure noted in Verification.
- The self-review closed clean in 3 rounds or fewer, or the person approved rethinking the approach or creating the PR with the findings open.
- The body has fewer than 40 lines, the updated decision table, and each finding from the diff that stayed open.
- `## Self-review` has one row for each finding resolved in each round, with the fix commit or the reason.
