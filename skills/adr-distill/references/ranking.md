### 4. Rank

Score only the candidates that passed the eligibility filter. Give 0 to 3 on each
axis, add the scores, and sort from highest to lowest:

- **Hard to reverse:** needs a migration, vendor lock-in, public contract.
- **Easy for an agent to break:** an obvious "improvement" would undo it
  and break a confirmed constraint.
- **Cross-cutting:** touches many files, teams, or layers.

Drop candidates with a score of 2 or less. Never keep a weak candidate to fill a
batch. Zero qualifying candidates is a successful result. In that case, report that no ADR
is warranted, and create no ADR or replacement documentation files. Skip
triage and enforcement. Finish with the scan-state update and the report in steps
7 and 9.
Keep a "Left out as too thin" list for the final report.
