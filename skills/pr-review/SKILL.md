---
name: pr-review
description: "Revisa una PR, un diff, una rama o cambios locales: reconstruye la intención, arma la tabla de decisiones del autor, busca y verifica hallazgos con subagentes separados y deja lo acordado en la PR. Úsala cuando pidan \"revisa mi PR\", \"dale una pasada a este diff\", \"qué comentarios le harías\", \"qué decisiones tomó\", \"con qué tengo que tener ojo\", y como autorevisión antes de abrir una PR propia con `pr`."
---

# Review de PRs

Qué revisar en una PR, qué decisiones tomó el autor, cómo reportarlo y cómo dejarlo en la PR.

## Pauta del repositorio

Esta skill da el método. El repositorio o el equipo puede traer su propia pauta con categorías de qué mirar: una skill de review del equipo, un `REVIEW.md` o una sección de review en `AGENTS.md` o `CLAUDE.md`. Si existe, cárgala y recorre sus categorías en la búsqueda. Si la pauta y esta skill dicen cosas distintas, sigue la pauta.

## Cómo aplicar la review

1. Antes de abrir el diff, reconstruye la intención. Lee la tarjeta o el issue enlazado, la descripción y la lista de commits. Escribe en dos líneas qué debe hacer la PR. Si un agente escribió la PR, la descripción resume lo que generó, no lo que se pidió. Además suele quedar atrás de los últimos commits: compárala con los commits.
2. Lee el diff completo antes de comentar. El alcance y la higiene se evalúan con la PR entera, no archivo por archivo. Lee primero los contratos (schemas, tipos, endpoints, migraciones, config) y después la lógica que los usa.
3. Arma la tabla de decisiones del autor (ver "Decisiones del autor") antes de buscar hallazgos. Muchos hallazgos graves son una decisión implícita.
4. Recorre las categorías y guarda solo hallazgos reales del diff. Las categorías dicen qué mirar. No obligan a comentar algo de cada una.
5. Verifica cada hallazgo en el código antes de reportarlo. Abre el archivo completo, no solo el hunk, y busca si el caso ya está resuelto. Reporta "no maneja el caso X" solo después de confirmar que no hay un check para X. Si el impacto depende de datos reales, el orquestador lo mide con una query de solo lectura, se lo pasa a quien verifica y el número va en el hallazgo.
6. Descarta lo que no pase este filtro: ¿un senior del equipo lo comentaría, y quien lo lea cambiaría algo en esta PR? Si no, no va.
7. En toda PR, también en un refactor, revisa "Regresiones inesperadas". Si un agente escribió la PR, revisa también "Código escrito por agentes".
8. Carga `bipbop-skills:code-principles` y aplica sus chequeos de diseño al diff.
9. Si el diff toca datos personales, proveedores externos, logs, retención o eliminación, cookies, registro de usuarios o flujos de IA, carga `bipbop-skills:privacy-tyc-review` y aplícala. También si piden revisar privacidad o T&C. Si el diff no toca nada de eso, no la cargues.
10. Si el repositorio tiene ADRs, cruza cada decisión con los ADRs vigentes cuyos `paths` toca el diff (`bipbop-skills:adr`).
11. Entrega un solo reporte, aunque la review combine varias pautas. Es una lista única con un tope de 5 hallazgos en total, sin una sección por pauta. Un problema que dos pautas ven es un solo hallazgo.
12. Deja los hallazgos en la PR como dice "Dónde queda la review".

Los pasos 4 a 6 corren con subagentes, como dice "Cómo correr la review".

## Cómo correr la review

Para toda review, incluso si la haces sin subagentes, sigue las [etapas de búsqueda y verificación independiente](references/ejecucion.md). Si hay dos o más proveedores disponibles (por ejemplo, Claude Code y Codex), quien revisa es un proveedor distinto al que escribió el código, como dice [review entre proveedores](references/proveedores.md). Con el MCP de Paseo, lánzalos con la [guía de Paseo](references/paseo.md).

## Criterios de revisión

Antes del paso 3, lee los [criterios de exclusión, decisiones del autor y regresiones](references/criterios.md). Pásalos a quienes revisen el diff.

En cada review, aplica las [reglas de tamaño y división](references/alcance.md).

## Formato del reporte

Al ordenar los hallazgos y en el paso 11, usa el [formato del reporte](references/reporte.md) para la tabla y los hallazgos.

## Dónde queda la review

La review queda en la PR, no solo en el chat: lo que se acordó y no está en la PR se pierde.

- **Autorevisión** (la llama `pr` antes de crear la PR): no hay PR todavía. Entrega el reporte a `pr` y no publiques nada.
- **Modo automático** (un bot de review, sin una persona en la conversación): publica los hallazgos directamente. La tabla de decisiones va al inicio del comentario general de la review.
- **Modo interactivo** (una persona revisa con el agente): muestra el reporte y acuerda qué se publica. Todo lo que se acuerda queda en la PR, también los puntos de "Para conversar" que la persona quiera subir. No publiques antes de ese acuerdo.

Cómo publicar:

1. Publica cada hallazgo como comentario inline en su línea, con el mismo texto del reporte:
   `gh api repos/<owner>/<repo>/pulls/<n>/comments -f commit_id=<head sha> -f path=<archivo> -F line=<línea> -f side=RIGHT -F body=@<archivo.md>`.
   El `head sha` sale de `gh pr view <n> --json headRefOid`.
2. GitHub solo acepta líneas que están en el diff. Si el problema está en un archivo que la PR no toca, ancla el comentario en la línea cambiada que lo provoca. En el cuerpo, nombra el `archivo:línea` del problema.
3. Publica las preguntas sin línea propia en un comentario general (`gh pr comment <n> --body-file <archivo.md>`).
4. Verifica cada publicación con la URL que devuelve la API y entrega las URLs a la persona.
5. No apruebes ni pidas cambios (`--approve`, `--request-changes`) salvo que la persona lo pida. Los comentarios van sueltos o en una review de tipo comentario.
