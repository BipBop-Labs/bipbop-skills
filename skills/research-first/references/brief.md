### 6. Distill the brief

Give the person a short brief, in the language of the conversation, with this structure. Omit empty sections.

```markdown
## Brief: <tarea>

**Contexto y suposiciones:** jurisdicción, audiencia, stack; qué se asumió.

**Requisitos** (obligatorios)
- <requisito>: <enlace a la fuente>, fecha

**Lo que hace la industria** (consenso)
- <práctica>. Por qué existe. <enlace a la fuente>

**Implementaciones similares**
- <proyecto>: qué enfoque usa y qué casos borde cubre. <enlace al archivo o PR>

**Opciones** (solo si hay una decisión de diseño)
| Opción | A favor | En contra |
| --- | --- | --- |
| No hacer nada / mínimo | ... | ... |

**Errores comunes a evitar**
- ...

**Preguntas abiertas y confianza:** qué no se pudo confirmar y cuánto confiar en el resto.
```

Keep the facts and the recommendation separate. The sections of the brief describe what you found. The decision goes in step 7.
Each bullet fits on one line. Remove what does not change the result.
Apply a large-company practice only if the problem that practice solves exists at the person's scale.

Done when: each requirement has a link to its primary source, and each claim in the brief has a cited source.
