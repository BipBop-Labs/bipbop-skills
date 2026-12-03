---
name: ui-critique
description: Critica una interfaz que ya existe (una pantalla, un mock o una PR con cambios visibles) con tres revisores aislados (usabilidad, evidencia en el navegador y olfato de slop) y entrega un reporte con prioridades. Úsala cuando digan "critica esta pantalla", "revisa el diseño", "¿es accesible?", "¿rompe el manual?", "¿se ve hecho por IA?", o antes de abrir una PR que cambia la interfaz. Para diseñar algo nuevo, usa ui-design.
---

# Crítica de interfaces

## 1. Fijar el objetivo

- Define qué se revisa: una URL, una ruta local, un mock o los archivos de interfaz del diff. Si son varias pantallas, elige de una a cinco que las representen.
- Encuentra el design system del proyecto como en el paso 1 de `ui-design`. De ahí salen las reglas del manual y las personas. Si no define personas, usa las de [references/rubrica.md](references/rubrica.md).
- Si la app corre en local, levántala antes de lanzar los revisores.

## 2. Tres revisores aislados

Lanza tres subagentes en paralelo. Ninguno ve el trabajo de los otros. Cada uno recibe solo el objetivo, la ruta del design system y su pauta; nunca la intención del autor ni tu opinión.

Si el MCP de Paseo está disponible, lanza los revisores en otra familia de proveedores distinta a la del orquestador y del autor. Usa el flujo de [../pr-review/references/paseo.md](../pr-review/references/paseo.md) para elegir proveedor, restringir a solo análisis y archivar cada subagente.

| Revisor | Qué hace | Qué entrega |
| --- | --- | --- |
| **A. Usabilidad** | Lee el código y mira la pantalla. Pone nota de 0 a 4 a las 10 heurísticas de Nielsen ([rubrica.md](references/rubrica.md)). Revisa la carga cognitiva: decisiones con más de cuatro opciones a la vista y datos que hay que recordar entre pantallas. Recorre la pantalla como cada persona. | Notas, de tres a cinco problemas y dos o tres aciertos. |
| **B. Evidencia** | Abre la pantalla en el navegador, a escritorio y a 390px. Corre axe-core en la página. Recorre todo con Tab y prueba el foco y Escape. Mide el contraste de los pares reales. Compara cada color, tamaño y componente con el design system y revisa [oficio.md](../ui-design/references/oficio.md). | Cada hallazgo con la regla que rompe y dónde está (archivo y línea, o selector), más lo que no pudo comprobar. |
| **C. Olfato** | Mira solo pantallazos y los textos visibles, sin leer el código. Pasa [criterio.md](../ui-design/references/criterio.md) señal por señal. Se pregunta si la pantalla podría ser de cualquier otro producto sin cambiar nada. | Cada señal encontrada, con la cita exacta del texto o la zona del pantallazo. |

El olfato va aparte porque un revisor de usabilidad se concentra en los flujos y deja pasar el gusto. Aislado, no se diluye.

Si no hay herramienta de subagentes, corre los tres uno tras otro en este contexto, cierra cada uno antes de empezar el siguiente y pon en la primera línea del reporte: "Crítica en un solo contexto: los revisores no fueron independientes".

## 3. Síntesis

Arma un solo reporte, no tres pegados:

1. La nota de Nielsen sobre lo que aplica (por ejemplo 28/40) y su banda.
2. Los hallazgos de P0 a P3 ([rubrica.md](references/rubrica.md)). Cada uno con qué es, dónde está, qué revisor lo vio, la regla o fuente y el arreglo propuesto. Cuando dos revisores coinciden, dilo: es la señal más fuerte.
3. De dos a tres cosas que funcionan.
4. Lo que no se pudo verificar.

Deja fuera los hallazgos que dependen de un escenario improbable. Termina preguntando qué arreglar y no arregles nada sin que lo pidan.

## 4. Cerrar el ciclo

Si la persona marca algo que ningún revisor vio, propone agregarlo a [criterio.md](../ui-design/references/criterio.md) con un ejemplo.
