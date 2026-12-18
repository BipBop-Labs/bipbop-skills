# Self-review

Follow these steps and go back to step 10 of the main guide.

1. Resolve the base with [Base branch](base.md).
2. Remove from the diff the screenshots, test logs, and verification files left over from the work.
3. Run the review on the branch against that base. Use the review skill of the repository or the team if it exists. If not, use `bipbop-skills:pr-review`. An earlier report is valid only if it is from this conversation, from the same `HEAD` commit, and from the same base. Do not publish comments on GitHub: there is no PR yet. Save each finding from each round with its resolution (fixed in which commit, decided by the person, discarded and why, or open). You use this to build `## Self-review` in section 3.
4. Separate the report into three groups:
   - **Implicit decisions, `question`, or PR splits**: they need a decision from the person. Do not change them on your own.
   - **Actionable findings**: `issue` or `suggestion` about the code or the rules of the diff (especially the `blocking` ones) that you can fix in this branch.
   - **Outside the loop**: `nitpick` and `Follow-up:` (earlier problems that the PR did not introduce). They never extend the loop.
5. If there are no items in the first or second group, go to step 9.
6. If there are implicit decisions, `question` findings, or PR splits, show the full report. Ask how to decide them before you change code:
   - **Decidir y seguir**: apply the person's answer. If you changed code, commit in new commits and go back to step 3. If you only clarified the description and actionable findings remain, go to step 7. If no actionable findings remain, go to step 9.
   - **Crear la PR igual**: go to step 9 and leave the findings open in `## Open Findings`.
   - **Otra cosa**: the person says how to continue.
7. If you already ran 3 accumulated rounds and actionable findings remain, go to step 8. If not, enter the loop with `bipbop-skills:fix` (maximum 3 rounds):
   - **Round 1 to 3**:
     1. Group the findings that share the same root cause. Do not patch symptom by symptom.
     2. Load `bipbop-skills:fix` and use it on the actionable findings. Follow its procedure until you verify the fix on the same surface.
     3. Commit the fixes in new commits (use `bipbop-skills:commit` if it applies).
     4. Run the review against the base again. In rounds 2 and 3, review only the fix commits and confirm whether they closed the open findings, without adding new `nitpick` items.
     5. Update the rows of the decision table that changed and classify the new report as in step 4. If an item from the first group appears, go to step 6 and keep the count of rounds already run. If no actionable findings remain, go to step 9.
   - **Oscillation**: if a fix repeats a finding that you already corrected or breaks another part of the diff, stop the loop and go to step 8.
8. **More than 3 rounds or oscillation (rethink from the root)**: if actionable findings remain after 3 rounds, stop the loop. Do not run a fourth round.
   - Check what the findings from the earlier rounds share (coupling, shared state, a wrong boundary between modules, or a false assumption).
   - Show the person the full report of the last round and explain in a few lines the root cause that prevents closing the loop.
   - Ask what to do before you edit more files or push:
     - **Replantear el enfoque**: propose a different design from the root and wait for approval before you implement it.
     - **Crear la PR igual**: leave the findings open in `## Open Findings` and suggest opening the PR as `--draft`.
     - **Otra cosa**: the person says how to continue.
9. Before you go to step 10, show the person the updated decision table and the full report of the last round (without summarizing). If the loop fixed findings, add one line per round with what changed; if there were `Follow-up:` items, mention them separately.
