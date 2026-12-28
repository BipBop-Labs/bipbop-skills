## Formato del reporte

El reporte tiene hasta tres partes, en este orden. No escribas las partes vacías.

1. **Decisiones del autor**: tabla `Decisión | Explícita/Implícita | Comentario`, solo con las que cambian comportamiento, contrato o datos. Máximo 6 filas. Omítela si la PR no toma decisiones de ese tipo.
2. **Hallazgos**: máximo 5 por PR, ordenados por gravedad. Si hay más, reporta los 5 más graves.
3. **Para conversar**: máximo 3 preguntas de diseño o de producto que no bloquean y que vale la pena hablar con el autor. Solo en modo interactivo (ver "Dónde queda la review").

Cada hallazgo usa [Conventional Comments](https://conventionalcomments.org/):

```
**<label> (<blocking|non-blocking>):** `archivo.py:123`: qué está mal, en una frase.
Por qué importa aquí, en una frase. Qué hacer, en una frase o un snippet.
```

- Labels: `issue` (algo está mal), `question` (no se puede decidir sin el autor, o es una decisión de producto), `suggestion` (cambio concreto propuesto), `nitpick` (menor, siempre `non-blocking`). No uses `praise`.
- `(blocking)`: bug, dato corrupto, seguridad, o rompe una regla de la pauta con una consecuencia concreta.
- `(non-blocking)`: rompe una regla de la pauta, pero la PR se puede mergear igual.

Sin encabezados por categoría, sin saludo, sin intro, sin firma y sin cierre "En general, la PR...". Cita la regla de la pauta solo si no es obvia. Un problema que se repite en varios archivos es un hallazgo con todas las ubicaciones.

Si no hay hallazgos ni decisiones implícitas, el reporte completo es esta línea más la de quién revisó ([proveedores.md](proveedores.md), sección 5):

> Sin comentarios: revisé el diff contra la pauta de review.

Tono: directo y breve. Una pregunta ("¿por qué necesitamos esto?") es un comentario válido cuando el código no se explica solo.
