# Autorevisión

Sigue estos pasos y vuelve al paso 10 de la guía principal.

1. Resuelve la base con [Rama base](base.md).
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
