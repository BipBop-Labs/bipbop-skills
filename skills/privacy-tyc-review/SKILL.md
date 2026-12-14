---
name: privacy-tyc-review
description: "Audit code against the Privacy Policy and the Terms and Conditions that apply to the repository. Use when the user asks to review a diff, PR, or module for privacy or T&C compliance (\"audita esto contra la política de privacidad\", \"¿cumple los T&C?\", \"privacy review\"), and when a change touches personal data, external providers, logs, retention or deletion, cookies, sign-up, user emails, or AI flows, also if nobody names the policy."
---

# Privacy and T&C review

Each item below turns a type of legal commitment into a signal that you can find in the code. The items tell you where to look. They do not require a finding in each category. The real commitments (providers, retention periods, roles, minimum age, excluded purposes) come from the documents of the repository, not from this skill.

## 1. Find the documents that apply

The documents in force are the truth. Different repositories can have different documents, and some have none: an internal tool, an infrastructure repo, or a product without published terms is not covered by the policy of another product of the same organization.

1. Read `AGENTS.md`, `CLAUDE.md`, and `README.md`. Look for a section that names the Privacy Policy and the T&C, and a summary of them.
2. If there is no such section, search the acceptance points in the code:

   ```
   grep -ril --exclude-dir=.git --exclude-dir=node_modules "politica-de-privacidad\|privacy-policy\|terminos-y-condiciones\|terms-and-conditions\|CookieConsent" .
   ```

   A match is a document only if it links to the published Policy or T&C, or contains them.

If you find documents, go to section 2. The summary in the repo is sufficient, unless its version or date differs from the acceptance point. Open the documents in force only to check a finding.

If you find no documents, reply with this line only, and stop:

> No encontré T&C en este repo.

Do not report privacy findings. Do not audit by analogy against the documents of a different repository. Do not assume that the documents of a different product apply because the repository belongs to the same organization. If the user tells you which documents apply, audit against those.

If the summary has a different version or date than the document in force, the summary is out of date. Say so, and check each finding against the document in force before you report it.

If you have only a diff and no repository, ask which documents apply.

## 2. Procedure

1. Do the check in section 1.
2. Triage: does the change touch personal data, external services, logging, retention or deletion, cookies, auth or sign-up, emails to users, or AI flows? If not, reply `Sin hallazgos de privacidad.` and stop. Inside a review that combines this skill with other guides, say nothing.
3. Write down what the documents declare:
   - the providers that can receive personal data, and the function of each one;
   - the regions where data can go;
   - the categories of personal data that the product collects;
   - the purposes that the product excludes;
   - the retention periods and the deletion rules;
   - the processing roles (controller, processor) and the data for each role;
   - the user profiles, the minimum age, and the sign-up conditions;
   - which document prevails for personal data.
4. Go through the categories below only for what the change touches. Follow the full data flow (where the data comes from and where it goes), not only the lines in the diff. Report a problem that already exists only when the change sends new data through it.
5. Report each finding with `file:line`, the commitment that the code breaks, the document it comes from, and a specific fix.

## 3. Categories

At step 4, read the [category checklist](references/categories.md) and apply each category the change touches.

## 4. Report

Use three levels:

- **Blocker**: the code contradicts an explicit commitment of the Policy or the T&C (an excluded purpose, sensitive data requested, an automated decision with no human, personal data sent to a provider outside a closed list in the Policy).
- **Needs legal**: the code is reasonable, but it adds a new processing, purpose, or data category, or a provider when the Policy does not give a closed list. The Policy needs an update, or a processing contract needs a signature, before the change reaches production. This is not a bug. It is a prerequisite.
- **Warning**: a risk or a debt (retention with no limit, a log with more personal data than necessary, orphaned derived data) that you must fix soon.

A finding is something that a person must do before the merge. Do not report:

- Code that complies or improves compliance. If everything complies, the full report is one line: `Sin hallazgos de privacidad.`
- Requests to "confirm that the Policy covers X" when you did not check. Compare with the declared data categories first.
- Risks that are not about privacy (context propagation, test coverage, design).
- Cases that the code already handles. Read the full function before you say that a check is missing.

Format: one line for each finding, `**[level]** file:line — broken commitment (source) — what to do`. Maximum 5. No intro, no summary of the change, no greeting. Inside a review that combines guides, follow the rule of that review: one list and one limit for all.

Write the report in the language that the repository instructions set, and translate the fixed lines (`No encontré T&C en este repo.`, `Sin hallazgos de privacidad.`) to that language.

Always cite the source commitment ("Policy §4.2 — excluded purposes", "T&C ch. III.1 — limited license"), so that a person can check and discuss the finding with the document.
