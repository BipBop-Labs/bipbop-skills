# Review entre proveedores

Un modelo tiende a validar su propio sesgo cuando revisa lo que escribió su misma familia. Por eso la review usa otra familia de proveedores siempre que haya dos o más disponibles. No hace falta que la persona lo pida.

## 1. Detecta los proveedores disponibles

El proveedor en el que corres siempre cuenta como disponible. Suma los que encuentres por estas dos vías, sin repetir familias:

- **MCP de Paseo**, si está en la sesión: los que lista [paseo.md](paseo.md).
- **CLI local** de cada proveedor que falte. Está disponible si el comando existe y tiene sesión iniciada:
  - Codex: `command -v codex && codex login status`
  - Claude Code: `command -v claude && claude auth status`

Si hay un solo proveedor, usa los subagentes nativos del host con contexto limpio y dilo en una línea del reporte. No instales una CLI ni inicies sesión por tu cuenta.

## 2. Identifica al autor del diff

Busca evidencia en este orden: esta conversación, lo que diga la persona, los registros de la tarea, los trailers de los commits y el prefijo de la rama (`codex/`, `claude/`). El proveedor que corre la review no es el autor por defecto. Si no hay evidencia, trata al autor como desconocido. Si escribieron varios proveedores, separa el diff por autor y aplica la tabla a cada parte. Trata como desconocida la parte que no puedas atribuir.

## 3. Asigna las etapas

| Autor del diff | Búsqueda (etapa 2) | Verificación (etapa 3) |
| --- | --- | --- |
| Un proveedor conocido | Un proveedor distinto al autor | Con tres o más proveedores, uno distinto al autor y al que buscó. Con dos, el mismo que buscó, en un agente nuevo |
| Una persona, o desconocido | Un proveedor distinto al orquestador | Un proveedor distinto al que buscó |

Si el proveedor asignado es el tuyo, usa subagentes nativos con contexto limpio. No le pases el trabajo a otro. El orquestador ordena y publica, pero no reemplaza la búsqueda ni la verificación.

## 4. Lanza al otro proveedor

Si el proveedor está en Paseo, lánzalo con [paseo.md](paseo.md). Si no, usa su CLI:

1. Crea un directorio temporal propio para cada proceso, fuera del repositorio (`REVIEW_DIR=$(mktemp -d)`). Así los procesos en paralelo no se pisan. Escribe ahí el brief y el diff completo contra la base. El brief es autocontenido: lleva lo que pide la etapa en [ejecucion.md](ejecucion.md), la ruta del diff y la ruta de las pautas que aplican. Si separaste el diff por autor, nombra los archivos o commits que le tocan a ese revisor; el resto es solo contexto. No incluyas tus conclusiones, secretos ni archivos `.env`.
2. Cierra el brief de todo revisor, también los de Paseo y los nativos, con esta restricción:

   ```text
   Solo análisis. No edites, crees ni borres archivos. No ejecutes comandos que cambien estado.
   No lances subagentes ni llames a otro proveedor. Devuelve el resultado en tu respuesta final.
   ```

3. Desde la raíz del checkout que contiene el `HEAD` revisado, corre un proceso por foco o por lote de verificación. Usa el modelo por defecto de la CLI, salvo que la persona indique otro:

   ```bash
   # Codex
   codex exec --sandbox read-only --ephemeral -o "$REVIEW_DIR/resultado.md" - < "$REVIEW_DIR/brief.md"

   # Claude Code
   claude -p --tools "Read,Grep,Glob" --strict-mcp-config --no-session-persistence \
     --add-dir "$REVIEW_DIR" < "$REVIEW_DIR/brief.md" > "$REVIEW_DIR/resultado.md"
   ```

   Corre el proceso en segundo plano si el host lo permite. Si el sandbox del host bloquea la red o las credenciales de la CLI, pide el permiso por la vía normal. No quites las restricciones de solo lectura.
4. El revisor no consulta producción. Si un hallazgo depende de datos reales, haz tú la query de solo lectura y pasa el número al verificador.
5. Si la CLI falla, se queda sin cuota o devuelve un resultado vacío, completa esa etapa con subagentes nativos. Un proceso fallido no es una review sin hallazgos.

## 5. Informa quién revisó

Agrega siempre una línea al reporte, también cuando no hay hallazgos, con el autor, quién buscó y quién verificó. Por ejemplo: `Autor: Claude. Búsqueda y verificación: Codex.` Si una etapa no pudo cruzar proveedores, di cuál y por qué.
