## Base branch

The base branch depends on two facts:

- The branch you are on.
- Whether the repository has an integration branch.

The integration branch is `stg` (or `staging`) when it exists on the remote.
Check the remote with `git ls-remote --exit-code --heads origin stg`.
Do not use the local copy, because it can be from a branch that someone already deleted.
Get the default branch of the repository with `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
It is normally `main`, but do not assume it.

**On a work branch**, point the PR to the integration branch if it exists. If it does not exist, point the PR to the default branch.
In a repository with `stg`, the team integrates and tests the work in `stg` before production.
A PR from a work branch directly to `main` skips that step, even if `main` is the default branch on GitHub.

**On the integration branch**, the request can mean two things. The context almost always says which one.

- **Work into `stg`.** The person talks about a specific change. Also, `stg` has local commits that are not in `origin/stg`, or it has uncommitted changes. Create a branch from where you are with `git switch -c <branch>`. The new branch takes those commits with it. Open the PR from that branch to `stg`.
- **Promotion to production.** The person talks about publishing, releasing, promoting, or "pasar a producción". Also, `stg` is the same as `origin/stg` and is ahead of the default branch. Open the PR from `stg` to the default branch, without creating a branch. In the description, summarize everything that enters production (`git log origin/<default>..origin/stg`).
- **Insufficient or contradictory signals.** For example, the person asks for just "el PR", `stg` has unpushed commits, and it is also ahead of `main`. Ask which of the two PRs the person wants before you push anything. If you choose on your own, you can publish to production work that only needed review, or hide a release inside a work branch.

**On the default branch**, treat the request as new work: create a branch from there and apply the rule for work branches.

If the person names the base ("ábrelo contra `main`", "esto es un hotfix a producción"), use that base.
The rules above give the default value, not a restriction.
If the person does not name the base, do not take the base from the repository documentation or from earlier PRs when they contradict this rule.
In that case, report the contradiction and ask.

In a stack, the base is the branch of the previous PR.
