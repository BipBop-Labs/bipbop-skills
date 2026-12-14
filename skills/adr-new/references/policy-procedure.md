## Policy or procedure

1. **Find the folder.** Use the folder that the repository uses for this kind.
   Default: `docs/policies/` or `docs/procedures/`. If the folder does not exist, offer
   `/bipbop-skills:adr-init` and stop.
2. **Find its home.** Read the folder index. If a doc already covers the rule
   or task, update that doc. Do not restate a rule that a different doc holds.
   Link to that doc.
3. **Write the draft.** Use the repository template, or
   `${CLAUDE_PLUGIN_ROOT}/skills/adr/templates/policy-template.md` or
   `procedure-template.md`. The file name is kebab-case with no number, for
   example `product-metrics.md` or `deploy-backend.md`. A procedure has
   numbered steps, a verify step, and a rollback step. Set `last_reviewed` or
   `last_verified` to today only when a person checked the content today.
4. **Confirm.** Show the draft. Ask for the owner and for each rule or step that
   the session did not confirm. A policy that the user did not accept stays
   `proposed`.
5. **Write and index.** Write the file. Add a row with a link to the folder
   index between its markers.
6. **Agent files.** If `CLAUDE.md` or `AGENTS.md` restates the rule, offer to
   replace the text with one line that names the new doc.
7. **Validate.** Run
   `python3 "${CLAUDE_PLUGIN_ROOT}/skills/adr/scripts/validate-adrs.py"`. Fix the
   errors that it reports. Report the files that you changed.
8. **Test with a fresh agent.** Ask the user first: the test costs one subagent
   run. Start a subagent with no context from this session. Give it a normal
   task in the governed `paths` that the rule must change, written as a user
   would ask for it. Do not name the doc, its kind, its ID, or the rule, so that the
   test does not lead the agent to the doc. Ask for a plan only, with no edits.
   Ask the agent to list the docs that constrain its plan.
   - **Pass:** the agent finds the doc and its plan obeys the rule.
   - **Fail:** the agent does not find the doc, breaks the rule, or follows an old
     copy in a different file. Fix the cause (`paths`, the index row, the title,
     a one-line pointer in an agent file, a restated copy) and test again, at
     most two times.
   Report the prompt that you used and the result.
