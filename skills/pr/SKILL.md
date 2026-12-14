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

Lee las [reglas de la rama base](references/base.md) para identificar las promociones.
Dos casos saltan el loop:

- Un flujo que ya corrió la review en un loop sobre el mismo commit `HEAD` y la misma base, y ya decidió qué arreglar. Usa los reportes de todas sus vueltas, con lo que se hizo con cada hallazgo, y pasa al paso 10.
- Una PR que promueve la rama de integración a la rama por defecto. Cada cambio pasó su review al entrar a la rama de integración. Pasa a la sección 2.

Para las demás PRs, lee y ejecuta los [pasos 1 a 9](references/autorevision.md) antes del paso 10.
Consulta las decisiones con la persona. Detén las correcciones después de tres vueltas o si reaparece un problema.
Muestra la tabla de decisiones y el reporte completo de la última vuelta.

10. **Tests en verde.** Este paso corre antes de la sección 2 aunque el loop no haya corrido o la persona tenga apuro. Solo lo salta la PR de promoción. Corre sobre el `HEAD` final los tests de las áreas que toca el diff y los que el repositorio marca como obligatorios (`AGENTS.md`, `CLAUDE.md` o CI). No corras tests que llaman servicios pagados, como un LLM real.
    - Si todos pasan, anota los comandos y el resultado en Verification.
    - Si un test falla, córrelo también sobre la base. Si falla ahí, el diff no lo rompió: muéstraselo a la persona y pregunta si sigue. Si sigue, dilo en Verification.
    - Si el test pasa en la base, lo rompió el diff: no empujes. Arréglalo con `bipbop-skills:fix`, commitea y vuelve al [paso 3](references/autorevision.md). Esa vuelta cuenta para el tope del paso 7.
    - Si no puedes correr los tests (falta un servicio o el entorno), dilo y pregunta antes de seguir.

## 2. Datos que faltan: pregunta, no supongas

Si la persona no los dijo, pregunta en un solo mensaje:

- **Draft o ready for review**.
- **Reviewer en GitHub**.
- **Base**, solo si [Rama base](references/base.md) no la resuelve.

## 3. Descripción

Carga `bipbop-skills:writing` antes de escribir el cuerpo y aplícala a cada frase. Escribe el cuerpo en un archivo temporal y pásalo con `--body-file`, para que el shell no rompa las comillas ni los backticks.

Lee la [plantilla y las reglas de cada sección](references/descripcion.md) antes de redactar el cuerpo.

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
- Salvo en una promoción, el paso 10 corrió sobre el `HEAD` empujado y los tests quedaron en verde, o la persona aprobó seguir con el fallo anotado en Verification.
- La autorevisión cerró limpia en 3 vueltas o menos, o la persona aprobó replantear el enfoque o crear la PR con los hallazgos abiertos.
- El cuerpo tiene menos de 40 líneas, la tabla de decisiones actualizada y cada hallazgo del diff que quedó abierto.
- `## Self-review` tiene una fila por cada hallazgo resuelto en cada vuelta, con el commit del arreglo o el motivo.
