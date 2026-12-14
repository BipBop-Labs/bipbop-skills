# Descripción de la PR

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
