# PR description

````markdown
**Target:** `<rama-base>`

## Why
<el problema y por qué importa, en una o dos frases>

## What changed
<la solución, en una a tres líneas>

## Scope
- <qué queda fuera, o qué entró que nadie pidió>

## Tradeoffs
| Decisión | Explícita/Implícita | Comentario |
|---|---|---|
| <qué se decidió> | <Explícita o Implícita> | <qué alternativa se descartó y por qué> |

## Blast Radius
- `<archivo o símbolo>`: <qué cambia en la estructura y qué se rompe si falla>

## Verification
- [ ] <paso de verificación concreto>

## Self-review
<details><summary><N> vueltas: <X> arreglados, <Y> decididos, <Z> descartados</summary>

| Vuelta | Hallazgo | Tipo | Resolución |
|---|---|---|---|
| <n> | `<archivo:línea>` <hallazgo> | <severidad y tipo> | <Arreglado en `<sha>`: qué cambió / Decidió la persona: qué / Descartado: por qué> |
</details>

## Resumen para el cliente
```
- <cambio visible para la persona usuaria, en español y sin detalle técnico>
```
````

A person reads the body in one minute: fewer than 40 lines with text, with the sections in this order. Each bullet and each cell is one sentence of 30 words or fewer. A fact goes in only one section. Omit empty sections.

- **Why** and **What changed**: maximum 2 sentences in Why and 3 in What changed. No bullets, no commit list, and no file-by-file tour. In a stack, the first line of Why says `Stacked sobre #N <branch>`.
- **Scope**: what was left out of scope and what went in without the person asking for it. A decision with a discarded alternative goes in Tradeoffs.
- **Tradeoffs**: the "Decisiones del autor" table that `pr-review` delivered in section 1, updated with the changes from the loop.
- **Blast Radius**: maximum 3 lines with what a CI rule cannot judge: a new pattern where the repo already has another one, logic that repeats something that already exists, or a change in a boundary between modules, in the data model, or in a public interface. Each line says which other part of the system depends on that. If the change touches or contradicts an ADR, cite its ID.
- **Verification**: steps that cover the affected flows. Check a box only if you ran that step. If a test fails, say so here. A UI change has before and after screenshots, which do not count toward the line limit. For changes to an LLM agent, write specific questions with the expected answer.
- **Open Findings**: if findings from the diff were left unfixed (including `nitpick` items outside the loop), add `## Open Findings` after Verification, with the same text as the report.
- **Self-review**: the history of the self-review, so that whoever reviews later (person or agent) does not repeat findings that are already resolved or reopen decisions that are already made. One row per finding from each round, including `question` items and implicit decisions. Open findings go in Open Findings and are not repeated here. It goes inside `<details>` and does not count toward the line limit. It is omitted if the loop did not run.
- **Resumen para el cliente** (Spanish): inside a code block, for copy and paste. Only changes that the user sees, in simple language. The title stays in Spanish even if the rest is in English.
