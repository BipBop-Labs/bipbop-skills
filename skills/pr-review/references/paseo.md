# Delegación cross-provider con Paseo

Carga este archivo cuando el MCP de Paseo está disponible en la sesión. Aquí está cómo elegir y lanzar los agentes. En una review de PR, qué proveedor toma cada etapa lo define [proveedores.md](proveedores.md).

## Selección de proveedor y modelo

No adivines nombres de modelos ni modos. Sigue este orden:

1. Llama a `list_profiles`. Revisa el campo `notes` de cada perfil y elige perfiles fuertes de revisión o auditoría que correspondan a la familia de proveedor requerida.
2. Copia `provider`/`model`, `modeId`, `thinkingOptionId`, `systemPrompt` y `options` del perfil al llamado de `create_agent`.
3. Si no hay perfiles configurados o ninguno calza, llama a `list_providers` para ver qué proveedores están en estado `available`.
4. Si necesitas el ID de modelo o los modos de un proveedor, llama a `list_models` e `inspect_provider`. Elige un modelo fuerte disponible (por ejemplo, entre `claude`, `codex` y `antigravity`).

## Reglas de ejecución

1. Crea cada subagente con `create_agent` en el workspace actual (omite `workspaceId` en el host local). Usa un título corto que identifique la etapa y el foco, por ejemplo `[PR Review - Busca] Bugs y regresiones` o `[PR Review - Verifica] archivo.py:42`.
2. Consulta `inspect_provider` para elegir `settings.modeId`. Si el subagente corre comandos de solo lectura (`git diff`, `rg`, queries read-only), elige un modo desatendido para evitar bloqueos por permisos.
3. Incluye el brief completo y autocontenido en `initialPrompt`: el subagente empieza sin historial de esta conversación.
4. Cierra cada `initialPrompt` con la restricción de [proveedores.md](proveedores.md), sección 4: solo análisis, sin subagentes y sin llamar a otro proveedor.
5. Deja `notifyOnFinish: true` (el default) y espera la notificación de término sin hacer polling.
6. Cuando recibas la respuesta de cada subagente, archívalo con `archive_agent` para mantener limpio el workspace.
