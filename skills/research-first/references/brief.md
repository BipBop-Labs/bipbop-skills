### 6. Destilar el brief

Entrega a la persona un brief corto, en el idioma de la conversación, con esta estructura. Omite las secciones vacías.

```markdown
## Brief: <tarea>

**Contexto y suposiciones:** jurisdicción, audiencia, stack; qué se asumió.

**Requisitos** (obligatorios)
- <requisito>: <enlace a la fuente>, fecha

**Lo que hace la industria** (consenso)
- <práctica>. Por qué existe. <enlace a la fuente>

**Implementaciones similares**
- <proyecto> (<estrellas>, desde <año>, último commit <fecha>): qué enfoque usa y qué casos borde cubre. <enlace al archivo o PR>

**Opciones** (solo si hay una decisión de diseño)
| Opción | A favor | En contra |
| --- | --- | --- |
| No hacer nada / mínimo | ... | ... |

**Errores comunes a evitar**
- ...

**Preguntas abiertas y confianza:** qué no se pudo confirmar y cuánto confiar en el resto.
```

Mantén separados los hechos y la recomendación. Las secciones del brief describen lo que encontraste. La decisión va en el paso 7.
Cada viñeta cabe en una línea. Quita lo que no cambia el resultado.
Aplica una práctica de empresas grandes solo si el problema que esa práctica resuelve existe a la escala de la persona.

Criterio de término: cada requisito tiene un enlace a su fuente primaria, y cada afirmación del brief tiene una fuente citada.
