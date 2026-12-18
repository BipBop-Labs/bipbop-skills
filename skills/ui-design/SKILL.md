---
name: ui-design
description: Design or change anything the user sees while respecting the project's design system and patterns the user already knows, such as screens, components, styles (CSS, Tailwind), mocks, prototypes, HTML emails, and product PDFs. Use every time you are about to create or modify something visible, even if nobody says "diseño" ("agrega un botón", "arma el correo de bienvenida", "haz la página de X"), and when the user says "diseña", "haz un mock", or "cómo debería verse". To evaluate an interface that already exists, use ui-critique.
---

# Interface design

Three laws, in this order:

1. **Consistency with the existing system**, before anything else.
2. **The familiar wins.** Users spend almost all their time on other sites and expect this one to work the same way (Jakob's law). A custom pattern needs a reason that the user notices.
3. **Craft is not negotiable:** complete states, accessibility, and phone.

A small change inside a screen that already exists (a button, a field, a text, a style adjustment) does only steps 1, 2, 5, and 6. The research and the mock apply when there is a new screen, email, or pattern.

## 1. Read the system

- Find the project's design system: the document that `AGENTS.md` or `CLAUDE.md` names, a `DESIGN.md`, or a design policy in `docs/`. Read it in full before you draw. It holds the brand, the tokens, the components, the personas, and what the project forbids. If it conflicts with this skill, the design system wins.
- If there is no document, infer it from the code: the tokens (CSS, Tailwind configuration), the base components folder, and two or three screens similar to the one you are going to design.
- If there is nothing (new project), propose a minimal system before you design: two font families, a palette with roles, a spacing scale, and two radii. Write it down where the project keeps its rules.

## 2. Reuse

- Use what already exists as is. The same control (filters, chips, tabs, selector) is a single shared component. If you find two versions of the same control, unify them in the primitive and replace the copies.
- Justify a new component in one line: what the existing one does not solve.

## 3. Research how it is solved

If the pattern does not exist in the project, research before you design, even if the request is only "haz X". Use `research-first` scoped to the interface. The sources go in this order:

1. The references the person provided.
2. Public design systems with research behind them: GOV.UK, Material, Carbon, Polaris, Atlassian, Apple HIG.
3. Well-known products that solve the same case well.
4. Forums and articles that discuss that specific case, which often depends on what you want to achieve.

Look for structure, behavior, accessibility, and phone. Close with one line: "Seguí la convención de X (fuente)".

## 4. Mock before code

- Build a static mock (standalone HTML or an artifact) with the project's real tokens, without touching the repo, until the person approves it.
- Design at the main width that the design system states and check that it works at 390px. If the system does not state it, desktop and 390px.
- Use realistic data: long names, empty lists, a hundred rows, an error.
- Deliver a single proposal with its reason. Give several options only if the person asks for them or there is a real doubt about direction.

## 5. Text

Write all interface text with `microcopy`.

## 6. Craft floor and criteria

Before you deliver, check the mock against [references/oficio.md](references/oficio.md) and [references/criterio.md](references/criterio.md). Delete what fails; do not justify it.

## 7. Deliver

The mock and, in three to five lines: what you reused, which convention you followed and where it comes from, and what you decided yourself that the person must validate. If the change is large, suggest running `ui-critique`.
