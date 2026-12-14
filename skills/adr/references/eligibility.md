## When an ADR is warranted

Use ADRs for important, lasting design decisions that guide future development.
The decision must be one that code, tests, configuration, or existing
documentation cannot reliably show. The record must add essential intent, scope, or a design tradeoff.
If that information is lost, maintainers could undo the intended architecture.

Before you propose an ADR, explain which information is missing and which future
design choice needs it. If the answer only describes how the implementation
works, no ADR is warranted. Importance, complexity, or difficulty of reversal
alone is not sufficient. Do not invent intent from repeated code. Do not invent a
rationale to make a candidate qualify.

Keep one source of truth: link to the implementation and the enforcement. Do not
copy their rules. A rule that is already explicit in a different place warrants an ADR only
when essential architectural context is missing. Use the routing test to send policies and procedures
to their own folders.

The three contrasts below show the level of decision. They are not automatic triggers:

| Potential ADR, if essential context is missing | Keep in code, tests, or configuration |
| --- | --- |
| A shared design convention: how to divide responsibilities, its scope, and why future features must follow it | The classes, functions, and call sequence that implement that convention |
| A system boundary: which component owns a capability and which tradeoff justifies that boundary | The current module layout, dependencies, and interface definitions |
| A lasting architectural guarantee: what must stay true when implementations change, and which costs or limits the team accepts | The algorithm, checks, parameters, and deployment steps that give the guarantee now |

"No ADR warranted" is a successful result. Keep implementation explanations
in their existing sources. Use a local code comment when it is sufficient. Do not
create replacement Markdown for a rejected ADR. If the intent is not clear, ask.

## Keep the collection compact and current

Keep a small number of concise ADRs. Each one describes only a decision that applies now.
First, update or consolidate related records. Add a new record only for a qualifying concern
that does not fit coherently in an existing record. Do not merge unrelated
concerns only to reduce the count.

Rewrite all affected records together. Remove obsolete rules. Delete records
that no longer apply or whose proposals were rejected. Do not supersede records.
Do not keep archives, tombstones, or `History` sections: Git keeps the history.
Keep the rationale that a reader needs to understand the current decision.

When you delete or consolidate records, renumber as necessary. Update filenames,
IDs, titles, index entries, code tags, saved distillation-state IDs, and other
repository references together. Remove references that have no current replacement.
