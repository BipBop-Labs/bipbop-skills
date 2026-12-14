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
