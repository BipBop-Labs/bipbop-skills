---
name: pr
description: 'Abre un pull request desde un agente con autorevisión obligatoria (pr-review), loop de corrección con fix, elección de rama base y descripción de un minuto. Úsala cuando la persona pide crear una PR, "arma la PR", "abre la PR en draft", "PR contra stg", "stacked PR" o preparar su descripción.'
---

# Pull request

Esta guía ayuda a un agente a abrir una PR. La descripción sirve a quien revisa el código y también al cliente.

Un repositorio o un equipo puede tener una skill de PR propia que extiende esta (reviewers, labels, tarjetas). Si existe, esa skill dice qué agrega. El resto sale de aquí.

## When to use

- La persona pide crear una PR o escribir su descripción.
- La rama actual tiene commits que no están en la rama base.
- No uses esta skill para revisar una PR ajena, mergear ni cerrar PRs.

## Precondiciones

- La persona pidió abrir la PR. Publicar una PR es un efecto externo, así que no lo hagas por iniciativa propia.
- `gh auth status` responde autenticado.
- La rama no tiene una PR abierta. Si `gh pr view --json url` devuelve una, actualízala con `gh pr edit`. No crees otra.

## 1. Autorevisión obligatoria

No corras `git push` ni `gh pr create` antes de terminar esta sección. Aunque la persona pida la PR con apuro, cumple esta sección igual.

Dos casos saltan el loop:

- Un flujo que ya corrió la review en un loop sobre el mismo commit `HEAD` y la misma base, y ya decidió qué arreglar. Usa los reportes de todas sus vueltas, con lo que se hizo con cada hallazgo, y pasa al paso 10.
- Una PR que promueve la rama de integración a la rama por defecto. Cada cambio pasó su review al entrar a la rama de integración. Pasa a la sección 2.

Para las demás PRs, sigue estos pasos:

1. Resuelve la base con [Rama base](#rama-base).
2. Saca del diff los pantallazos, logs de prueba y archivos de verificación que quedaron del trabajo.
3. Corre la review sobre la rama contra esa base. Usa la skill de review del repositorio o del equipo si existe. Si no, usa `bipbop-skills:pr-review`. Un reporte anterior vale solo si es de esta conversación, del mismo commit `HEAD` y de la misma base. No publiques comentarios en GitHub: todavía no hay PR. Guarda cada hallazgo de cada vuelta con su resolución (arreglado en qué commit, decidido por la persona, descartado y por qué o abierto). Con eso armas `## Self-review` en la sección 3.
4. Separa el reporte en tres grupos:
   - **Decisiones implícitas, `question` o cortes de PR**: necesitan decisión de la persona. No los cambies por tu cuenta.
   - **Hallazgos accionables**: `issue` o `suggestion` sobre el código o las reglas del diff (en especial los `blocking`) que puedes arreglar en esta rama.
   - **Fuera del loop**: `nitpick` y `Follow-up:` (problemas previos que la PR no introdujo). Nunca extienden el loop.
5. Si no hay ítems del primer ni del segundo grupo, pasa al paso 9.
6. Si hay decisiones implícitas, hallazgos `question` o cortes de PR, muestra el reporte completo. Pregunta cómo decidirlos antes de cambiar código:
   - **Decidir y seguir**: aplica la respuesta de la persona. Si cambiaste código, commitea en commits nuevos y vuelve al paso 3. Si solo aclaraste la descripción y quedan hallazgos accionables, pasa al paso 7. Si no quedan hallazgos accionables, pasa al paso 9.
   - **Crear la PR igual**: pasa al paso 9 y deja los hallazgos abiertos en `## Open Findings`.
   - **Otra cosa**: la persona indica cómo seguir.
7. Si ya corriste 3 vueltas acumuladas y quedan hallazgos accionables, pasa al paso 8. Si no, entra al loop con `bipbop-skills:fix` (máximo 3 vueltas):
   - **Vuelta 1 a 3**:
     1. Agrupa los hallazgos que comparten una misma causa raíz. No parches síntoma por síntoma.
     2. Carga `bipbop-skills:fix` y úsala sobre los hallazgos accionables. Sigue su procedimiento hasta verificar el arreglo en la misma superficie.
     3. Commitea los arreglos en commits nuevos (usa `bipbop-skills:commit` si aplica).
     4. Vuelve a correr la review contra la base. En las vueltas 2 y 3, revisa solo los commits del arreglo y confirma si cerraron los hallazgos abiertos, sin sumar `nitpick` nuevos.
     5. Actualiza las filas de la tabla de decisiones que cambiaron y clasifica el reporte nuevo como en el paso 4. Si aparece un ítem del primer grupo, pasa al paso 6 conservando las vueltas ya corridas. Si no quedan hallazgos accionables, pasa al paso 9.
   - **Oscilación**: si un arreglo repite un hallazgo que ya corregiste o rompe otra parte del diff, para el loop y ve al paso 8.
8. **Más de 3 vueltas u oscilación (replanteo desde la raíz)**: si después de 3 vueltas siguen hallazgos accionables, para el loop. No corras una cuarta vuelta.
   - Revisa qué comparten los hallazgos de las vueltas anteriores (acoplamiento, estado compartido, borde entre módulos equivocado o un supuesto falso).
   - Muestra a la persona el reporte completo de la última vuelta y explica en pocas líneas la causa raíz que impide cerrar el loop.
   - Pregunta qué hacer antes de editar más archivos o empujar:
     - **Replantear el enfoque**: propón un diseño distinto desde la raíz y espera aprobación antes de implementarlo.
     - **Crear la PR igual**: deja los hallazgos abiertos en `## Open Findings` y sugiere abrir la PR en `--draft`.
     - **Otra cosa**: la persona indica cómo seguir.
9. Antes de pasar al paso 10, muestra a la persona la tabla de decisiones actualizada y el reporte completo de la última vuelta (sin resumir). Si el loop arregló hallazgos, agrega una línea por vuelta con qué cambió; si hubo `Follow-up:`, menciónalos aparte.
10. **Tests en verde.** Este paso corre antes de la sección 2 aunque el loop no haya corrido o la persona tenga apuro. Solo lo salta la PR de promoción. Corre sobre el `HEAD` final los tests de las áreas que toca el diff y los que el repositorio marca como obligatorios (`AGENTS.md`, `CLAUDE.md` o CI). No corras tests que llaman servicios pagados, como un LLM real.
    - Si todos pasan, anota los comandos y el resultado en Verification.
    - Si un test falla, córrelo también sobre la base. Si falla ahí, el diff no lo rompió: muéstraselo a la persona y pregunta si sigue. Si sigue, dilo en Verification.
    - Si el test pasa en la base, lo rompió el diff: no empujes. Arréglalo con `bipbop-skills:fix`, commitea y vuelve al paso 3. Esa vuelta cuenta para el tope del paso 7.
    - Si no puedes correr los tests (falta un servicio o el entorno), dilo y pregunta antes de seguir.

## 2. Datos que faltan: pregunta, no supongas

Si la persona no los dijo, pregunta en un solo mensaje:

- **Draft o ready for review**.
- **Reviewer en GitHub**.
- **Base**, solo si [Rama base](#rama-base) no la resuelve.

## Rama base

La rama base depende de dos datos:

- La rama en la que estás.
- Si el repositorio tiene una rama de integración.

La rama de integración es `stg` (o `staging`) cuando existe en el remoto.
Revisa el remoto con `git ls-remote --exit-code --heads origin stg`.
No uses la copia local, porque puede ser de una rama que alguien ya borró.
Obtén la rama por defecto del repositorio con `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
Normalmente es `main`, pero no lo asumas.

**En una rama de trabajo**, apunta el PR a la rama de integración si existe. Si no existe, apunta el PR a la rama por defecto.
En un repositorio con `stg`, el equipo integra y prueba el trabajo en `stg` antes de producción.
Un PR de una rama de trabajo directo a `main` salta ese paso, aunque `main` sea la rama por defecto en GitHub.

**En la rama de integración**, el pedido puede significar dos cosas. El contexto casi siempre dice cuál.

- **Trabajo hacia `stg`.** La persona habla de un cambio concreto. Además, `stg` tiene commits locales que no están en `origin/stg`, o tiene cambios sin commitear. Crea una rama desde donde estás con `git switch -c <rama>`. La rama nueva se lleva esos commits. Abre el PR de esa rama a `stg`.
- **Promoción a producción.** La persona habla de publicar, liberar, promover o "pasar a producción". Además, `stg` está igual que `origin/stg` y va por delante de la rama por defecto. Abre el PR de `stg` a la rama por defecto, sin crear una rama. En la descripción, resume todo lo que entra a producción (`git log origin/<defecto>..origin/stg`).
- **Señales insuficientes o contradictorias.** Por ejemplo, la persona pide "el PR" a secas, `stg` tiene commits sin subir y además va por delante de `main`. Pregunta cuál de los dos PR quiere antes de empujar nada. Si eliges por tu cuenta, puedes publicar a producción trabajo que solo necesitaba revisión, o esconder un release dentro de una rama de trabajo.

**En la rama por defecto**, trata el pedido como trabajo nuevo: crea una rama desde ahí y aplica la regla de las ramas de trabajo.

Si la persona nombra la base ("ábrelo contra `main`", "esto es un hotfix a producción"), usa esa base.
Las reglas anteriores dan el valor por defecto, no una restricción.
Si la persona no nombra la base, no tomes la base de la documentación del repositorio ni de PRs anteriores cuando contradicen esta regla.
En ese caso, informa la contradicción y pregunta.

En un stack, la base es la rama de la PR anterior.

## 3. Descripción

Carga `bipbop-skills:writing` antes de escribir el cuerpo y aplícala a cada frase. Escribe el cuerpo en un archivo temporal y pásalo con `--body-file`, para que el shell no rompa las comillas ni los backticks.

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

Una persona lee el cuerpo en un minuto: menos de 40 líneas con texto, con las secciones en este orden. Cada bullet y cada celda es una frase de 30 palabras o menos. Un dato va en una sola sección. Omite las secciones vacías.

- **Why** y **What changed**: máximo 2 frases en Why y 3 en What changed. Sin bullets, sin lista de commits y sin recorrido por archivos. En un stack, la primera línea de Why dice `Stacked sobre #N <rama>`.
- **Scope**: lo que quedó fuera del alcance y lo que entró sin que la persona lo pida. Una decisión con una alternativa descartada va en Tradeoffs.
- **Tradeoffs**: la tabla "Decisiones del autor" que entregó `pr-review` en la sección 1, actualizada con los cambios del loop.
- **Blast Radius**: máximo 3 líneas con lo que una regla de CI no puede juzgar: un patrón nuevo donde el repo ya tiene otro, lógica que repite algo que ya existe, o un cambio en un límite entre módulos, en el modelo de datos o en una interfaz pública. Cada línea dice qué otra parte del sistema depende de eso. Si el cambio toca o contradice un ADR, cita su ID.
- **Verification**: pasos que cubren los flujos afectados. Marca una casilla solo si ejecutaste ese paso. Si un test falla, dilo aquí. Un cambio de UI lleva pantallazos de antes y después, que no cuentan en el tope de líneas. Para cambios de un agente LLM, escribe preguntas concretas con la respuesta esperada.
- **Open Findings**: si quedaron hallazgos del diff sin arreglar (incluidos `nitpick` fuera del loop), agrega `## Open Findings` después de Verification, con el mismo texto del reporte.
- **Self-review**: el historial de la autorevisión, para que quien revise después (persona o agente) no repita hallazgos ya resueltos ni reabra decisiones ya tomadas. Una fila por hallazgo de cada vuelta, incluidos `question` y decisiones implícitas. Los hallazgos abiertos van en Open Findings y no se repiten aquí. Va dentro de `<details>` y no cuenta en el tope de líneas. Se omite si el loop no corrió.
- **Resumen para el cliente** (español): dentro de un bloque de código, para copiar y pegar. Solo cambios que la persona usuaria ve, en lenguaje simple. El título queda en español aunque el resto esté en inglés.

## 4. Crear

```bash
git push -u origin <rama>
gh pr create --base <base> --head <rama> [--draft] \
  --title "<título conciso>" --body-file <archivo> [--reviewer <usuario>] --assignee @me
```

No uses force push, salvo que la persona lo pida explícitamente. Devuelve la URL de la PR.

## Pitfalls

- **Datos sensibles.** En un repositorio abierto, el cuerpo de la PR es público. No incluyas credenciales, rutas locales, nombres de clientes ni datos reales.
- **Base equivocada.** Resuelve la base antes de la autorevisión y antes de crear la PR. Si corriges la base después, la review cambia de sitio. El error típico es usar la rama por defecto de GitHub en un repositorio que tiene `stg`.
- **Promoción confundida con trabajo.** Estar en `stg` no dice por sí solo qué PR quiere la persona. Si dudas entre "rama nueva hacia `stg`" y "`stg` hacia `main`", y no tienes una señal de la persona o del estado de las ramas, pregunta.
- **Descripción inflada.** Una PR chica lleva secciones cortas. No inventes riesgos, migraciones ni pruebas que no existen.
- **Parches sobre síntomas.** No parches hallazgos uno por uno ni metas `nitpick` o `Follow-up:` al loop. Si los arreglos no cierran la causa raíz, para el loop y sigue el paso 8.
- **Trabajo pendiente.** Si dejaste algo fuera del alcance o un test falla, dilo en el cuerpo de la PR, no solo en el chat.

## Verification

- `gh pr view --json url,baseRefName,reviewRequests,body` muestra la base que dio Rama base (o la que nombró la persona) y el reviewer pedido.
- El paso 10 corrió sobre el `HEAD` empujado y los tests quedaron en verde, o la persona aprobó seguir con el fallo anotado en Verification.
- La autorevisión cerró limpia en 3 vueltas o menos, o la persona aprobó replantear el enfoque o crear la PR con los hallazgos abiertos.
- El cuerpo tiene menos de 40 líneas, la tabla de decisiones actualizada y cada hallazgo del diff que quedó abierto.
- `## Self-review` tiene una fila por cada hallazgo resuelto en cada vuelta, con el commit del arreglo o el motivo.
