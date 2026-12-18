# What to search for by type of task

These lists are for step 3 of the skill. Do not cover every item: choose the ones that apply to the context from step 1. If the task does not fit any section, use the six axes from step 3 unchanged.

## Communications (emails, notices, announcements, messages to customers)

**Before you search, define:**

- The type of message: transactional (confirmation, service notice), commercial or marketing, internal, institutional, or reply to a complaint.
- The recipient's country, and whether the recipient is a person or a company.
- The relationship: current customer, prospect, employee, or supplier.

**Mandatory:**

- Commercial communication and spam rules in the recipient's jurisdiction. Examples: CAN-SPAM in the United States; ePrivacy, GDPR, and PECR in the EU and the United Kingdom; the consumer protection law and the personal data law in Latin American countries.
- Consumer protection when the message announces changes in price, conditions, or contract: notice periods, right to terminate, and form of notification.
- Personal data: what data the message can include and what legal basis allows it to be sent.
- Sector rules when they apply, such as finance, health, telecommunications, or education.

**Guides and practice:**

- The organization's own tone or brand guide. It goes first and wins over any external guide.
- Plain language: ISO 24495-1 and the public plain language guides.
- Public templates from comparable organizations for the same type of message: notices of an incident, a price increase, a change of terms, a layoff, or a closure.
- Crisis or incident communication practices, when the message gives bad news.

**Common errors:**

- Hiding the important information at the end.
- Promising what is not decided.
- Missing a legal notice period.
- Using a tone that contradicts the brand.

## Software (implementing a feature, choosing a library, designing an API)

**Before you search, define:** language, framework, and exact versions; where it runs; security or compliance constraints.

**Mandatory:**

- Specifications of the protocol or format: RFCs, W3C, WHATWG, and the industry standards.
- Compliance that touches the code, such as PCI DSS for payments, personal data laws, and accessibility (WCAG).

**Guides and practice:**

- The official documentation and the changelog of the version the project uses, not of the latest version.
- OWASP (Cheat Sheets and ASVS) for everything that touches authentication, user input, secrets, or permissions.
- A maintained library that already solves the problem, if one exists: recent activity, license, and adoption.
- What the repository itself already does in similar cases. Look for this before you search the internet.

**Common errors:**

- Open issues and CVEs of the candidate libraries.
- Public postmortems about the same type of system.
- The reasons why people abandoned a popular approach.
- Closed issues and reverts in projects that implemented the same thing.

## Processes and policies (onboarding, vacations, incident management, approvals)

**Before you search, define:** the country and the labor or sector legislation that applies, the size of the organization, and who operates the process.

**Mandatory:**

- The applicable law and the regulator's guide. For example, the labor code for people policies, or the sector regulation for compliance processes.
- The organization's current contracts and certifications, such as ISO 27001 or SOC 2, which already impose controls.

**Guides and practice:**

- Recognized frameworks: ISO, NIST, ITIL, or the sector's standard.
- Public handbooks from comparable organizations. Include handbooks in open repositories, such as those of companies that publish their processes or government service manuals.
- The policies, ADRs, and processes the organization already has. A new process must fit with the existing processes.

**Common errors:**

- Processes copied from much larger organizations.
- Steps without an owner.
- Policies that nobody can comply with and that, for that reason, nobody follows.
