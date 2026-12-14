## 3. Categories

### Data outputs and providers

- Compare each new dependency, SDK, endpoint, or webhook that sends data out of your own infrastructure with the declared providers. A new provider that receives personal data (analytics, error tracking, a different LLM, transactional email) needs a processing contract and a Policy update **before** it reaches production. If the Policy gives a closed list of providers, this is a blocker. If not, it is "needs legal".
- A declared provider used for a different function than the declared one is also a finding (for example, document content sent to a metrics service).
- A new cloud resource outside the declared regions is an undeclared international transfer.
- Send to a provider only the data that its function needs. Do not send the full document when an ID is sufficient.

### Excluded purposes

If the Policy says that the product does not do something, code that does it is a blocker. Typical exclusions:

- Mass marketing, commercial ads, or third-party promotions with personal data.
- Profiling with significant legal effects.
- Automated decisions with legal effects on users (see "AI as a support tool").
- Sale, rent, or trade of personal databases.
- Use of user content to train your own models or third-party models. Make sure that the AI provider settings do not allow training on the data that you send.

### Minimization and new data

- Compare each new model or form field that collects personal data with the declared categories. A new category (location, biometrics, structured job data) needs a Policy update before you collect it.
- Do not ask for or push users to give sensitive data (health, economic situation, beliefs) if the Policy does not declare it. A new flow that collects it on purpose is a blocker. If it can arrive inside documents, keep it under the same controls as the rest of the content.
- Use technical data (logs, metrics) only for the declared purposes, usually security, audit, monitoring, error detection, and service improvement.

### Data of third parties (processor role)

This applies when the Policy says that the product processes some data on behalf of a different controller (a customer, an institution).

- Code that reads that data for the product's own purposes (product statistics, model improvements, features for other users) breaks the processing contract. A processor cannot reuse the data or decide its purposes.
- Keep controller data and processor data apart. Look for joins, exports, or pipelines that mix account data with customer content without need.

### Retention and deletion

- The declared periods are a maximum. Account deletion must delete, anonymize, or block the related data within that period, and keep a record of the deletion.
- If the Policy lets you delete inactive accounts after a notice, an automatic cleanup without that notice is a finding.
- Derived data (embeddings, vectors, extracted text, caches): a flow that deletes the source document and leaves its derived data behind is a finding.
- Do not keep data forever "just in case" in new tables, buckets, or logs without a legal obligation.

### Data subject rights

- No change can make access, correction, deletion, objection, blocking, or portability impossible. Signals: personal data in stores with no delete path (logs with no retention limit, caches with no expiry, copies that account deletion does not reach), or personal IDs embedded where you cannot delete them later.
- The product must answer an access request. You must find the data of one person by that person, not spread with no index.

### AI as a support tool

This applies when the T&C present AI as support, not as a decision.

- A model output must not cause administrative or legal effects without human review. Signal: a flow where a model output starts an act with effect on a user or a third party (approve, reject, send as final) with no human review step.
- The UI shows results as support that a person reviews, not as a decision.
- Automated processes keep a trace (prompts, responses, runs) in the declared channels, not in new undeclared channels.

### Logs and traceability

- Declared traceability (access, uploads, important operations) is a commitment. Do not remove audit logging without a replacement.
- Logs contain only what is necessary. Do not write document content, full prompts, or contact data to logs when an ID is sufficient. New personal data in application logs is a finding.

### Security

- If the documents declare encryption in transit and at rest: no http endpoints, public buckets, or new unencrypted storage.
- Keep the declared profiles apart. New endpoints check the role, and one profile cannot reach data that the Policy keeps for a different profile.
- Credentials are personal. Do not add shared accounts, long-lived tokens with no owner, or auth bypasses.
- Do not weaken existing controls (remove an auth check, widen CORS, open a port) without an explicit reason in the PR.

### Sign-up, account, and emails

- If sign-up requires acceptance of the T&C and the Policy, a new onboarding flow without that acceptance is a blocker. Record the accepted version.
- Respect the declared minimum age. Do not add flows for minors.
- If the documents give a way to close the account, do not break it or hide it.
- Non-essential emails (newsletters, announcements) need an unsubscribe option. Classify new emails: operational (no opt-out needed) or informative (opt-out needed).

### Cookies and frontend

- Without consent, use only technical cookies (session, settings). Measurement, personalization, or third-party cookies need consent first, through the product's existing consent mechanism. An analytics script that loads before consent is a finding.
- Links to the Policy and the T&C must keep working. If a PR changes those routes or URLs, make sure that every acceptance point links to the version in force.

### Incidents

- Do not hide security errors. Empty catch blocks or silenced alerts on unauthorized access break the duty to report incidents. The trace to rebuild an incident (who, what, when) must exist.
