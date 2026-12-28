## Cómo correr la review

La review tiene cuatro etapas: buscar, verificar, ordenar y publicar. Quien busca no verifica sus propios hallazgos, porque un agente que encontró algo tiende a defenderlo.

Antes de lanzar los subagentes, lee [proveedores.md](proveedores.md). Si hay dos o más proveedores disponibles, por ejemplo Claude Code y Codex, la búsqueda del código que escribió uno la hace otro. En esta guía, "subagente" incluye al agente de otro proveedor.

1. **Prepara el contexto.** Haz los pasos 1 a 3: la intención en dos líneas, el diff completo y la tabla de decisiones. Lista también los `AGENTS.md` y `CLAUDE.md` que aplican: el de la raíz y los de cada carpeta con archivos cambiados.
2. **Busca en paralelo.** Lanza un subagente por foco. Cada uno recibe la intención, la descripción de la PR, la tabla de decisiones, el diff y solo las categorías que le tocan:
   - **Bugs y regresiones**: lógica, datos, seguridad, "Regresiones inesperadas", migraciones y tests.
   - **Pauta del repositorio y `AGENTS.md`**: las categorías de la pauta, tamaño y duplicación. Cada hallazgo cita la regla exacta que rompe.
   - **Código de agentes y prompts**: "Código escrito por agentes" y el contenido de los prompts (`bipbop-skills:best-prompting`). Solo si un agente escribió la PR o si la PR toca prompts.
   - **Privacidad y T&C**: `bipbop-skills:privacy-tyc-review`. Solo si el diff cumple la condición del paso 9.

   Cada subagente devuelve candidatos con `archivo:línea`, qué está mal en una frase y la evidencia. Aplican "Qué no se reporta". En esta etapa, lista un candidato dudoso antes que callarlo: el filtro viene después.
3. **Verifica.** Por cada candidato, lanza un subagente nuevo que no vio la búsqueda. Recibe la intención de la PR y el candidato, no el razonamiento de quien lo encontró. Hace el paso 5: abre el archivo completo, busca si el caso ya está resuelto, usa el número que midió el orquestador con una query de solo lectura si el impacto depende de datos reales, y confirma que la regla citada aplica a ese archivo. Devuelve `confirmado` con la evidencia (`archivo:línea`, output, número) o `descartado` con el motivo. Ante la duda, `descartado`. Un subagente puede verificar varios candidatos chicos del mismo archivo.
4. **Ordena.** Junta los confirmados en una sola lista:
   - Un problema que dos focos ven es un solo hallazgo, con todas sus ubicaciones.
   - Asigna `(blocking)` o `(non-blocking)` como dice "Formato del reporte". Ordena por gravedad: primero los bloqueantes.
   - Aplica el filtro del paso 6 y el tope de 5.
   - Un bug que existía antes de la PR no cuenta en el tope y no se comenta en la PR. Si el verificador lo confirmó y es grave, menciónalo a la persona como `Follow-up:` para que abra una tarjeta.
5. **Publica.** Como dice "Dónde queda la review".

Sin subagentes ni otro proveedor, corre todo en una pasada. En una PR de pocas líneas también basta una pasada, pero la hace el proveedor que asigna [proveedores.md](proveedores.md). En ambos casos, separa la búsqueda de la verificación. Primero lista todos los candidatos. Después verifícalos uno por uno contra el código, nunca a medida que aparecen.

**Re-review** (la PR ya tiene una review nuestra y llegaron commits nuevos): revisa solo lo que cambió desde esa review. Para cada hilo anterior, mira si el commit nuevo lo arregla. Si lo arregla, responde con el commit y resuelve el hilo. Si no, déjalo abierto y no repitas el comentario. Lee las respuestas del autor en esos hilos antes de marcar lo mismo otra vez.
