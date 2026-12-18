## What not to report

- Praise and confirmations ("buena implementación", "es correcto", "Sugerencia: N/A"). An item without an action is noise.
- Summaries of what the PR does: the author already knows. The decision table is not a summary: it lists only what changes behavior, contract, or data.
- Problems that existed before the diff and that the PR does not touch.
- What the linter, the formatter, or an existing CI check catches. A baseline or an exception list that grows does count: the check passes because the diff raised the baseline.
- Optional refactors without a specific problem behind them ("podría extraerse a una función").
- Hypothetical risks that depend on an input or a state that the code does not show to be possible.
- Requests to "ensure", "confirm", or "verify" something without saying what is wrong. If you cannot say what is wrong, it is not a finding.
- Names or conventions that follow a pattern that the codebase already has.
- Items that only confirm that the guidelines are met ("sigue snake_case", "No aplica").
- What is already commented on the PR, by a person or by an earlier review.
- Findings that you are not sure about after you verify them. A false comment costs more than a missing one.

## Author's decisions

A PR is a set of decisions. Review the decisions before the line-by-line diff: that way you know what matters and where to look carefully.

- **Explicit**: it is in the description or in a commit, with its reason.
- **Implicit**: the code changes a behavior, a contract, a default, a data source, a permission, or what the LLM receives, and the description does not say so (or says the opposite).

Include only the decisions that change behavior, contract, or data. If a decision contradicts an ADR in force, cite its ID.

An implicit decision that turns off or restricts something that worked before is a **blocking** finding (see "Unexpected regressions"). If the decision can be correct but is a product decision, the finding is a `question (blocking)`. The question asks to decide it and write it in the description, not to revert it.

## Code written by agents

These failures are typical when an agent generated the diff. Report them only when you verify them in the diff.

- The description fell behind the commits, or says that something "is out of scope" when a later commit did do it.
- Silent scope creep: endpoints, environment variables, crons, permissions, or policy changes that the card does not ask for and the description does not mention.
- APIs, methods, flags, or packages that do not exist in the installed version, or that do something different from what their name says.
- Tests that test the mock and not the behavior, weak assertions, or tests deleted or weakened in the same diff. Control question: if you put a bug in the implementation, does this test fail?
- Card requirements that were dropped without notice, stubs, and TODOs.
- Prompts and code out of alignment: the prompt offers a tool, a field, or a case that the code no longer delivers on some path.
- New patterns that do not follow the repo conventions (another way to handle errors, another HTTP client, another test style) without a reason.

## Unexpected regressions

Review the PR against what the code did before, not only against what it says it does now. A capability that is turned off by accident does not break tests or show errors. Someone notices it weeks later, when they look for it.

- If the PR rewrites an init, a client, or an integration (analytics or error SDKs, HTTP clients, workers, logging), compare the old config with the new one, option by option. The description names each capability that is turned off as a decision. If it does not name it, it is a **blocking**, and the finding says what is turned off.
- Read in the library what each new flag disables, not only its name. Some flags turn off more than they say. For example, in posthog-js `advanced_disable_flags` also blocks the remote config that turns on replay.
- Compare what is deleted or moved (an init, a middleware, a provider, a hook) with the previous version. Each behavior ends up in a new place, or the PR removes it as an explicit decision.
- Capabilities that fail silently (lazy loading, features that depend on remote config, a try/except that swallows the error, a fallback) need a test that fails if they stop being available. If the PR touches one of those and there is no test, ask for it.
- The PR verification includes testing in the integration environment that what already worked still works, not only what is new.
