## Report format

The report has up to three parts, in this order. Do not write empty parts.

1. **Decisiones del autor**: table `Decisión | Explícita/Implícita | Comentario`, only with the ones that change behavior, contract, or data. Maximum 6 rows. Omit it if the PR does not make decisions of that type.
2. **Hallazgos**: maximum 5 per PR, sorted by severity. If there are more, report the 5 most serious.
3. **Para conversar**: maximum 3 design or product questions that do not block and that are worth discussing with the author. Only in interactive mode (see "Where the review goes").

Each finding uses [Conventional Comments](https://conventionalcomments.org/):

```
**<label> (<blocking|non-blocking>):** `archivo.py:123`: qué está mal, en una frase.
Por qué importa aquí, en una frase. Qué hacer, en una frase o un snippet.
```

- Labels: `issue` (something is wrong), `question` (it cannot be decided without the author, or it is a product decision), `suggestion` (specific proposed change), `nitpick` (minor, always `non-blocking`). Do not use `praise`.
- `(blocking)`: bug, corrupt data, security, or it breaks a rule of the guidelines with a specific consequence.
- `(non-blocking)`: it breaks a rule of the guidelines, but the PR can be merged anyway.

No headings per category, no greeting, no intro, no signature, and no "En general, la PR..." closing. Cite the rule of the guidelines only if it is not obvious. A problem that repeats in several files is one finding with all the locations.

If there are no findings or implicit decisions, the full report is one line:

> Sin comentarios: revisé el diff contra la pauta de review.

Tone: direct and brief. A question ("¿por qué necesitamos esto?") is a valid comment when the code does not explain itself.
