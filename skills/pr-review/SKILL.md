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
5. Verifica cada hallazgo en el código antes de reportarlo. Abre el archivo completo, no solo el hunk, y busca si el caso ya está resuelto. Reporta "no maneja el caso X" solo después de confirmar que no hay un check para X. Si el impacto depende de datos reales, mídelo con una query de solo lectura y pon el número en el hallazgo.
6. Descarta lo que no pase este filtro: ¿un senior del equipo lo comentaría, y quien lo lea cambiaría algo en esta PR? Si no, no va.
7. En toda PR, también en un refactor, revisa "Regresiones inesperadas". Si un agente escribió la PR, revisa también "Código escrito por agentes".
8. Carga `bipbop-skills:code-principles` y aplica sus chequeos de diseño al diff.
9. Si el diff toca datos personales, proveedores externos, logs, retención o eliminación, cookies, registro de usuarios o flujos de IA, carga `bipbop-skills:privacy-tyc-review` y aplícala. También si piden revisar privacidad o T&C. Si el diff no toca nada de eso, no la cargues.
10. Si el repositorio tiene ADRs, cruza cada decisión con los ADRs vigentes cuyos `paths` toca el diff (`bipbop-skills:adr`).
11. Entrega un solo reporte, aunque la review combine varias pautas. Es una lista única con un tope de 5 hallazgos en total, sin una sección por pauta. Un problema que dos pautas ven es un solo hallazgo.
12. Deja los hallazgos en la PR como dice "Dónde queda la review".

Los pasos 4 a 6 corren con subagentes, como dice "Cómo correr la review".

## Cómo correr la review

La review tiene cuatro etapas: buscar, verificar, ordenar y publicar. Quien busca no verifica sus propios hallazgos, porque un agente que encontró algo tiende a defenderlo.

Si el MCP de Paseo está disponible, lee [references/paseo.md](references/paseo.md) antes de lanzar los subagentes: delega la búsqueda y la verificación a familias de proveedores distintas entre sí (y distintas al autor en autorevisión). Sin Paseo, usa los subagentes nativos del host con contexto limpio.

1. **Prepara el contexto.** Haz los pasos 1 a 3: la intención en dos líneas, el diff completo y la tabla de decisiones. Lista también los `AGENTS.md` y `CLAUDE.md` que aplican: el de la raíz y los de cada carpeta con archivos cambiados.
2. **Busca en paralelo.** Lanza un subagente por foco. Cada uno recibe la intención, la descripción de la PR, la tabla de decisiones, el diff y solo las categorías que le tocan:
   - **Bugs y regresiones**: lógica, datos, seguridad, "Regresiones inesperadas", migraciones y tests.
   - **Pauta del repositorio y `AGENTS.md`**: las categorías de la pauta, tamaño y duplicación. Cada hallazgo cita la regla exacta que rompe.
   - **Código de agentes y prompts**: "Código escrito por agentes" y el contenido de los prompts (`bipbop-skills:best-prompting`). Solo si un agente escribió la PR o si la PR toca prompts.
   - **Privacidad y T&C**: `bipbop-skills:privacy-tyc-review`. Solo si el diff cumple la condición del paso 9.

   Cada subagente devuelve candidatos con `archivo:línea`, qué está mal en una frase y la evidencia. Aplican "Qué no se reporta". En esta etapa, lista un candidato dudoso antes que callarlo: el filtro viene después.
3. **Verifica.** Por cada candidato, lanza un subagente nuevo que no vio la búsqueda. Recibe la intención de la PR y el candidato, no el razonamiento de quien lo encontró. Hace el paso 5: abre el archivo completo, busca si el caso ya está resuelto, mide con una query de solo lectura si el impacto depende de datos reales, y confirma que la regla citada aplica a ese archivo. Devuelve `confirmado` con la evidencia (`archivo:línea`, output, número) o `descartado` con el motivo. Ante la duda, `descartado`. Un subagente puede verificar varios candidatos chicos del mismo archivo.
4. **Ordena.** Junta los confirmados en una sola lista:
   - Un problema que dos focos ven es un solo hallazgo, con todas sus ubicaciones.
   - Asigna `(blocking)` o `(non-blocking)` como dice "Formato del reporte". Ordena por gravedad: primero los bloqueantes.
   - Aplica el filtro del paso 6 y el tope de 5.
   - Un bug que existía antes de la PR no cuenta en el tope y no se comenta en la PR. Si el verificador lo confirmó y es grave, menciónalo a la persona como `Follow-up:` para que abra una tarjeta.
5. **Publica.** Como dice "Dónde queda la review".

Sin subagentes (un entorno que no los tiene, o una PR de pocas líneas), corre todo en una pasada, pero separa la búsqueda de la verificación. Primero lista todos los candidatos. Después verifícalos uno por uno contra el código, nunca a medida que aparecen.

**Re-review** (la PR ya tiene una review nuestra y llegaron commits nuevos): revisa solo lo que cambió desde esa review. Para cada hilo anterior, mira si el commit nuevo lo arregla. Si lo arregla, responde con el commit y resuelve el hilo. Si no, déjalo abierto y no repitas el comentario. Lee las respuestas del autor en esos hilos antes de marcar lo mismo otra vez.

## Qué no se reporta

- Elogios y confirmaciones ("buena implementación", "es correcto", "Sugerencia: N/A"). Un ítem sin acción es ruido.
- Resúmenes de lo que hace la PR: el autor ya lo sabe. La tabla de decisiones no es un resumen: lista solo lo que cambia comportamiento, contrato o datos.
- Problemas que existían antes del diff y que la PR no toca.
- Lo que atrapa el linter, el formatter o un check de CI que ya existe. Un baseline o una lista de excepciones que crece sí entra: el check pasa porque el diff subió el baseline.
- Refactors opcionales sin un problema concreto detrás ("podría extraerse a una función").
- Riesgos hipotéticos que dependen de un input o un estado que el código no muestra posible.
- Pedidos de "asegurar", "confirmar" o "verificar" algo sin decir qué está mal. Si no puedes decir qué está mal, no es hallazgo.
- Nombres o convenciones que siguen un patrón que el codebase ya tiene.
- Ítems que solo confirman que se cumple la pauta ("sigue snake_case", "No aplica").
- Lo que ya está comentado en la PR, por una persona o por una review anterior.
- Hallazgos de los que no quedaste seguro después de verificar. Un comentario falso cuesta más que uno que falta.

## Decisiones del autor

Una PR es un conjunto de decisiones. Revisa las decisiones antes que el diff línea a línea: así sabes qué importa y dónde mirar con cuidado.

- **Explícita**: está en la descripción o en un commit, con su motivo.
- **Implícita**: el código cambia un comportamiento, un contrato, un default, una fuente de datos, un permiso o qué recibe el LLM, y la descripción no lo dice (o dice lo contrario).

Entran solo las decisiones que cambian comportamiento, contrato o datos. Si una decisión contradice un ADR vigente, cita su ID.

Una decisión implícita que apaga o restringe algo que antes funcionaba es un hallazgo **bloqueante** (ver "Regresiones inesperadas"). Si la decisión puede ser correcta pero es de producto, el hallazgo es una `question (blocking)`. La pregunta pide decidirla y escribirla en la descripción, no revertirla.

## Código escrito por agentes

Estas fallas son típicas cuando un agente generó el diff. Repórtalas solo cuando las verificas en el diff.

- La descripción quedó atrás de los commits, o dice "queda fuera" algo que un commit posterior sí hizo.
- Scope creep silencioso: endpoints, variables de entorno, crons, permisos o cambios de política que la tarjeta no pide y la descripción no menciona.
- APIs, métodos, flags o paquetes que no existen en la versión instalada, o que hacen otra cosa que lo que su nombre dice.
- Tests que prueban el mock y no el comportamiento, aserciones débiles, o tests borrados o debilitados en el mismo diff. Pregunta de control: si metes un bug en la implementación, ¿este test falla?
- Requisitos de la tarjeta que se cayeron sin aviso, stubs y TODOs.
- Prompts y código desalineados: el prompt ofrece una tool, un campo o un caso que el código ya no entrega en algún camino.
- Patrones nuevos que no siguen las convenciones del repo (otra forma de manejar errores, otro cliente HTTP, otro estilo de tests) sin motivo.

## Regresiones inesperadas

Revisa la PR contra lo que el código hacía antes, no solo contra lo que dice que hace ahora. Una capacidad que se apaga sin querer no rompe tests ni muestra errores. Alguien la nota semanas después, cuando la busca.

- Si la PR reescribe un init, un cliente o una integración (SDKs de analytics o de errores, clientes HTTP, workers, logging), compara la config vieja con la nueva, opción por opción. La descripción nombra cada capacidad que queda apagada como decisión. Si no la nombra, es **bloqueante**, y el hallazgo dice qué se apaga.
- Lee en la librería qué desactiva cada flag nuevo, no solo su nombre. Algunos flags apagan más de lo que dicen. Por ejemplo, en posthog-js `advanced_disable_flags` también bloquea la config remota que prende el replay.
- Compara lo que se borra o se mueve (un init, un middleware, un provider, un hook) con la versión anterior. Cada comportamiento queda en un lugar nuevo, o la PR lo saca como decisión explícita.
- Las capacidades que fallan en silencio (carga lazy, features que dependen de config remota, un try/except que traga el error, un fallback) necesitan un test que falle si dejan de estar disponibles. Si la PR toca una de esas y no hay test, pídelo.
- La verificación de la PR incluye probar en el entorno de integración que lo que ya funcionaba sigue funcionando, no solo lo nuevo.

## Tamaño y división de la PR

No hay un máximo de líneas. El tamaño es una señal para buscar cortes, no un motivo para comentar. Repórtalo solo si tienes un corte concreto que proponer.

Preguntas para decidir si la PR debe dividirse:

- ¿Se puede describir en una frase sin "y además"? Si necesita dos objetivos, son dos PRs.
- ¿Hay una parte que se puede mergear sola y deja la rama base funcionando? Esa parte es candidata a su propia PR.
- ¿Mezcla cambios que no alteran el comportamiento (refactor, mover, renombrar) con cambios que sí lo alteran? Separarlos deja dos reviews simples.
- ¿Toca áreas del código sin relación entre sí? Cada área suele ser una PR.
- ¿Quien revisa necesita varios temas en la cabeza a la vez para entender el diff? Hay más de una PR adentro.
- ¿La PR entrega todo lo que pide la tarjeta de una vez? Probablemente se puede entregar por partes.

No pesan en el tamaño: lockfiles, código generado, migraciones autogeneradas, snapshots, fixtures, código borrado y cambios mecánicos (mover, renombrar, codemod) que vienen solos en su PR.

Propón cortes con los archivos o commits concretos de cada parte:

- por capas: primero la base sin exponerla, después la PR que la activa;
- por funcionalidad: partes que funcionan de punta a punta por separado;
- en cadena: la PR B parte de la rama de la A y se rebasea al mergear A.

Gravedad:

- **bloqueante**: la PR mezcla un refactor con la feature que lo necesita. El refactor va en su propia PR, sin cambios de comportamiento, y se mergea antes.
- **sugerencia**: los demás casos con un corte claro.

### Refactors que aparecen durante la review

- La PR empeora el código (extiende un patrón que ya no da más, deja deuda para la próxima feature): **bloqueante**. Pide el refactor en una PR aparte que se mergea primero, con la feature rebaseada encima. No pidas agregarlo a la misma PR.
- La mejora ya hacía falta antes de la PR y la PR no la empeora: no bloquea. Repórtala como **sugerencia** que empieza con `Follow-up:` y pide una tarjeta o un issue asignado en ese momento. "Lo arreglo después" sin tarjeta no vale.
- Criterio de aprobación: la PR deja el código mejor que antes, aunque no esté perfecta.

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

Si no hay hallazgos ni decisiones implícitas, el reporte completo es una línea:

> Sin comentarios: revisé el diff contra la pauta de review.

Tono: directo y breve. Una pregunta ("¿por qué necesitamos esto?") es un comentario válido cuando el código no se explica solo.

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
