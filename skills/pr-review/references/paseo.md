# Cross-provider delegation with Paseo

Load this file when the Paseo MCP is available in the session. If it is not available, use the host's native subagents with clean context.

## Assignment principle

A model tends to validate its own bias when it searches and verifies in the same provider family. With Paseo, separate the provider families between the stages:

- **Search (stage 2):** launch the focuses in a provider family different from the orchestrator's. In a self-review (`pr`), the family must also be different from the family of the diff's author.
- **Verification (stage 3):** launch each verifier in a provider family different from the one that found that candidate. In a self-review, keep search and verification in families different from each other and different from the author when three providers are available. If only two providers are available, run search and verification in the provider that is different from the author, in separate agents and with clean context.

## Provider and model selection

Do not guess model names or modes. Follow this order:

1. Call `list_profiles`. Check the `notes` field of each profile and choose strong review or audit profiles that match the required provider family.
2. Copy `provider`/`model`, `modeId`, `thinkingOptionId`, `systemPrompt`, and `options` from the profile to the `create_agent` call.
3. If there are no configured profiles or none fits, call `list_providers` to see which providers are in `available` status.
4. If you need the model ID or the modes of a provider, call `list_models` and `inspect_provider`. Choose a strong available model (for example, among `claude`, `codex`, and `antigravity`).

## Execution rules

1. Create each subagent with `create_agent` in the current workspace (omit `workspaceId` on the local host). Use a short title that identifies the stage and the focus, for example `[PR Review - Search] Bugs and regressions` or `[PR Review - Verify] file.py:42`.
2. Check `inspect_provider` to choose `settings.modeId`. If the subagent runs read-only commands (`git diff`, `rg`, read-only queries), choose an unattended mode to avoid permission blocks.
3. Include the full, self-contained brief in `initialPrompt`: the subagent starts without history from this conversation.
4. End each `initialPrompt` with the read-only restriction:

```text
Analysis only. Do not edit, create, or delete files. Do not run commands that change state.
```

5. Leave `notifyOnFinish: true` (the default) and wait for the completion notification without polling.
6. When you receive the response from each subagent, archive it with `archive_agent` to keep the workspace clean.
