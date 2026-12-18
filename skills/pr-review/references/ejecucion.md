## How to run the review

The review has four stages: search, verify, sort, and publish. Whoever searches does not verify their own findings, because an agent that found something tends to defend it.

If the Paseo MCP is available, read [references/paseo.md](paseo.md) before you launch the subagents: delegate the search and the verification to provider families that are different from each other (and different from the author in a self-review). Without Paseo, use the host's native subagents with clean context.

1. **Prepare the context.** Do steps 1 to 3: the intent in two lines, the full diff, and the decision table. Also list the `AGENTS.md` and `CLAUDE.md` files that apply: the one at the root and the ones in each folder with changed files.
2. **Search in parallel.** Launch one subagent per focus. Each one receives the intent, the PR description, the decision table, the diff, and only the categories assigned to it:
   - **Bugs and regressions**: logic, data, security, "Unexpected regressions", migrations, and tests.
   - **Repository guidelines and `AGENTS.md`**: the categories of the guidelines, size, and duplication. Each finding cites the exact rule that it breaks.
   - **Agent code and prompts**: "Code written by agents" and the content of the prompts (`bipbop-skills:best-prompting`). Only if an agent wrote the PR or if the PR touches prompts.
   - **Privacy and T&C**: `bipbop-skills:privacy-tyc-review`. Only if the diff meets the condition in step 9.

   Each subagent returns candidates with `file:line`, what is wrong in one sentence, and the evidence. "What not to report" applies. In this stage, list a doubtful candidate rather than leave it out: the filter comes later.
3. **Verify.** For each candidate, launch a new subagent that did not see the search. It receives the intent of the PR and the candidate, not the reasoning of whoever found it. It does step 5: it opens the full file, checks whether the case is already handled, measures with a read-only query if the impact depends on real data, and confirms that the cited rule applies to that file. It returns `confirmed` with the evidence (`file:line`, output, number) or `discarded` with the reason. When in doubt, `discarded`. One subagent can verify several small candidates from the same file.
4. **Sort.** Gather the confirmed ones in a single list:
   - A problem that two focuses see is a single finding, with all its locations.
   - Assign `(blocking)` or `(non-blocking)` as "Report format" says. Sort by severity: blockers first.
   - Apply the filter from step 6 and the limit of 5.
   - A bug that existed before the PR does not count toward the limit and is not commented on the PR. If the verifier confirmed it and it is serious, mention it to the person as `Follow-up:` so that they open a card.
5. **Publish.** As "Where the review goes" says.

Without subagents (an environment that does not have them, or a PR of a few lines), run everything in one pass, but separate the search from the verification. First list all the candidates. Then verify them one by one against the code, never as they appear.

**Re-review** (the PR already has a review of ours and new commits arrived): review only what changed since that review. For each earlier thread, check whether the new commit fixes it. If it does, reply with the commit and resolve the thread. If not, leave it open and do not repeat the comment. Read the author's replies in those threads before you flag the same thing again.
