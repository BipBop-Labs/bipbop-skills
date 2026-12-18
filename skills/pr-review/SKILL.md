---
name: pr-review
description: "Reviews a PR, a diff, a branch, or local changes: reconstructs the intent, builds the table of the author's decisions, finds and verifies findings with separate subagents, and leaves what was agreed on the PR. Use when someone asks \"revisa mi PR\", \"dale una pasada a este diff\", \"qué comentarios le harías\", \"qué decisiones tomó\", \"con qué tengo que tener ojo\", and as a self-review before opening your own PR with `pr`."
---

# PR review

What to review in a PR, what decisions the author made, how to report it, and how to leave it on the PR.

## Repository guidelines

This skill gives the method. The repository or the team can bring its own guidelines with categories of what to look at: a team review skill, a `REVIEW.md`, or a review section in `AGENTS.md` or `CLAUDE.md`. If they exist, load them and go through their categories in the search. If the guidelines and this skill say different things, follow the guidelines.

## How to apply the review

1. Before you open the diff, reconstruct the intent. Read the linked card or issue, the description, and the commit list. Write in two lines what the PR must do. If an agent wrote the PR, the description summarizes what it generated, not what was requested. It also tends to fall behind the latest commits: compare it with the commits.
2. Read the full diff before you comment. Scope and hygiene are evaluated with the whole PR, not file by file. Read the contracts first (schemas, types, endpoints, migrations, config) and then the logic that uses them.
3. Build the table of the author's decisions (see "Author's decisions") before you look for findings. Many serious findings are an implicit decision.
4. Go through the categories and keep only real findings from the diff. The categories say what to look at. They do not oblige you to comment on something from each one.
5. Verify each finding in the code before you report it. Open the full file, not only the hunk, and check whether the case is already handled. Report "does not handle case X" only after you confirm that there is no check for X. If the impact depends on real data, measure it with a read-only query and put the number in the finding.
6. Discard what does not pass this filter: would a senior on the team comment on it, and would the reader change something in this PR? If not, leave it out.
7. In every PR, also in a refactor, check "Unexpected regressions". If an agent wrote the PR, also check "Code written by agents".
8. Load `bipbop-skills:code-principles` and apply its design checks to the diff.
9. If the diff touches personal data, external providers, logs, retention or deletion, cookies, user registration, or AI flows, load `bipbop-skills:privacy-tyc-review` and apply it. Do the same if someone asks for a privacy or T&C review. If the diff touches none of that, do not load it.
10. If the repository has ADRs, check each decision against the ADRs in force whose `paths` the diff touches (`bipbop-skills:adr`).
11. Deliver a single report, even if the review combines several sets of guidelines. It is one list with a limit of 5 findings in total, without a section per set of guidelines. A problem that two sets of guidelines see is a single finding.
12. Leave the findings on the PR as "Where the review goes" says.

Steps 4 to 6 run with subagents, as "How to run the review" says.

## How to run the review

For every review, even if you do it without subagents, follow the [independent search and verification stages](references/ejecucion.md). If there is a Paseo MCP, also read the [Paseo guide](references/paseo.md).

## Review criteria

Before step 3, read the [criteria for exclusions, author's decisions, and regressions](references/criterios.md). Pass them to whoever reviews the diff.

In each review, apply the [size and splitting rules](references/alcance.md).

## Report format

When you sort the findings and in step 11, use the [report format](references/reporte.md) for the table and the findings.

## Where the review goes

The review stays on the PR, not only in the chat: what was agreed and is not on the PR is lost.

- **Self-review** (`pr` calls it before it creates the PR): there is no PR yet. Deliver the report to `pr` and do not publish anything.
- **Automatic mode** (a review bot, without a person in the conversation): publish the findings directly. The decision table goes at the start of the general review comment.
- **Interactive mode** (a person reviews with the agent): show the report and agree on what gets published. Everything that is agreed stays on the PR, including the "Para conversar" points that the person wants to post. Do not publish before that agreement.

How to publish:

1. Publish each finding as an inline comment on its line, with the same text as the report:
   `gh api repos/<owner>/<repo>/pulls/<n>/comments -f commit_id=<head sha> -f path=<file> -F line=<line> -f side=RIGHT -F body=@<file.md>`.
   The `head sha` comes from `gh pr view <n> --json headRefOid`.
2. GitHub only accepts lines that are in the diff. If the problem is in a file that the PR does not touch, anchor the comment on the changed line that causes it. In the body, name the `file:line` of the problem.
3. Publish questions without a line of their own in a general comment (`gh pr comment <n> --body-file <file.md>`).
4. Verify each publication with the URL that the API returns and give the URLs to the person.
5. Do not approve or request changes (`--approve`, `--request-changes`) unless the person asks for it. The comments go standalone or in a comment-type review.
