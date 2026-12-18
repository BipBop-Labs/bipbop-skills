---
name: ui-critique
description: Critique an interface that already exists (a screen, a mock, or a PR with visible changes) with three isolated reviewers (usability, evidence in the browser, and slop smell) and deliver a prioritized report. Use when the user says "critica esta pantalla", "revisa el diseño", "¿es accesible?", "¿rompe el manual?", "¿se ve hecho por IA?", or before opening a PR that changes the interface. To design something new, use ui-design.
---

# Interface critique

## 1. Set the target

- Define what is reviewed: a URL, a local path, a mock, or the interface files in the diff. If there are several screens, choose one to five that represent them.
- Find the project's design system as in step 1 of `ui-design`. The manual's rules and the personas come from there. If it does not define personas, use the ones in [references/rubrica.md](references/rubrica.md).
- If the app runs locally, start it before you launch the reviewers.

## 2. Three isolated reviewers

Launch three subagents in parallel. None of them sees the others' work. Each one receives only the target, the path of the design system, and its guidelines; never the author's intent or your opinion.

If the Paseo MCP is available, launch the reviewers in a provider family different from that of the orchestrator and the author. Use the flow in [../pr-review/references/paseo.md](../pr-review/references/paseo.md) to choose a provider, restrict to analysis only, and archive each subagent.

| Reviewer | What it does | What it delivers |
| --- | --- | --- |
| **A. Usability** | Reads the code and looks at the screen. Scores Nielsen's 10 heuristics from 0 to 4 ([rubrica.md](references/rubrica.md)). Reviews cognitive load: decisions with more than four options in view and data that must be remembered between screens. Walks through the screen as each persona. | Scores, three to five problems, and two or three things done well. |
| **B. Evidence** | Opens the screen in the browser, at desktop width and at 390px. Runs axe-core on the page. Goes through everything with Tab and tests focus and Escape. Measures the contrast of the real pairs. Compares each color, size, and component with the design system and checks [oficio.md](../ui-design/references/oficio.md). | Each finding with the rule it breaks and where it is (file and line, or selector), plus what it could not check. |
| **C. Smell** | Looks only at screenshots and the visible text, without reading the code. Goes through [criterio.md](../ui-design/references/criterio.md) signal by signal. Asks whether the screen could belong to any other product without changing anything. | Each signal found, with the exact quote of the text or the area of the screenshot. |

Smell is separate because a usability reviewer concentrates on the flows and lets taste slip by. Isolated, it does not get diluted.

If there is no subagent tool, run the three one after another in this context, close each one before you start the next, and put this in the first line of the report: "Crítica en un solo contexto: los revisores no fueron independientes".

## 3. Synthesis

Build a single report, not three pasted together:

1. The Nielsen score over what applies (for example 28/40) and its band.
2. The findings from P0 to P3 ([rubrica.md](references/rubrica.md)). Each one with what it is, where it is, which reviewer saw it, the rule or source, and the proposed fix. When two reviewers agree, say so: it is the strongest signal.
3. Two to three things that work.
4. What could not be verified.

Leave out findings that depend on an unlikely scenario. End by asking what to fix, and do not fix anything without being asked.

## 4. Close the loop

If the person points out something that no reviewer saw, propose adding it to [criterio.md](../ui-design/references/criterio.md) with an example.
