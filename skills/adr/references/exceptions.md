## Exceptions to an accepted ADR

Check applicability against the accepted decision text and its `paths`.
An out-of-scope change needs no exception. If the ADR prohibits exceptions,
seek a decision change from its decider. Narrowing the ADR's scope is also a
decision change. Follow the repository's approval process for both.
Do not treat the [adoption baseline](../SKILL.md#known-debt-log) as approval.

Before storing a deliberate exception, give a fresh-context agent the ADR,
exact proposed change, alternatives, and behavioral evidence. Ask it to find
a compliant implementation and challenge the claimed need, scope and risks.
Give it read-only access and no author conversation. If a viable alternative
or unresolved objection remains, use the alternative or revise and submit
again. The reviewer supplies evidence. The repository's usual decision maker
approves. If either step is incomplete, keep the request pending. The PR can
ask for review or approval and must state what remains pending. Do not record
the exception as approved or rely on it while it is pending.

If the Paseo MCP is available, choose a reviewer from another provider family.
Call `list_profiles` first. If no profile fits, discover available providers,
models, and modes. Request a completion notification and archive the agent after
collecting its report. If cross-provider review is unavailable, use a fresh
native subagent. Never substitute the author's self-review.

Record each approved case once under its governing ADR, or in its linked
register. Give each new or materially changed case its own justification in
the PR description. Use these fields in the record and in the PR:

- **Scope / What changed** identifies the exact site and behavior covered.
- **Why (explanation)** states what requirement a compliant solution cannot meet.
- **Tradeoffs** names the strongest compliant alternative and its specific cost.
- **Blast radius** names affected callers or workflows.
- **Verification** records the check and result, review identity or reference,
  the strongest objection and its resolution, and the decision maker's approval.
  In a pending PR request, state which evidence or approval is missing.

Reuse an approved exception only when the site, behavior, and justification
still match. In a later PR that relies on unchanged approval, link to the
approved record. A new site, even with the same justification, needs review.
Reopen review when the scope, behavior, or justification changes. Remove the
entry when the code complies. A line move or formatting-only edit that leaves
the exception's scope and behavior intact does not need a new review.
