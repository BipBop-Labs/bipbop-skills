# Pauta de la crítica

## Heurísticas de Nielsen

Cada heurística lleva una nota de 0 a 4. Un 4 es excelente de verdad, no "suficiente". Si una heurística no aplica a la pantalla (por ejemplo, la ayuda en una página pública), escribe `n/a` con el motivo y saca el máximo sobre las que sí aplican.

| # | Heurística | Qué mirar |
| --- | --- | --- |
| 1 | Visibilidad del estado del sistema | ¿La persona sabe qué está pasando: carga, guardado, progreso, dónde está? |
| 2 | Coincidencia con el mundo real | ¿Usa las palabras y el orden de la persona, no los del sistema? |
| 3 | Control y libertad | ¿Puede deshacer, cancelar y salir sin perder trabajo? |
| 4 | Consistencia y estándares | ¿Se comporta como el resto del producto y como los sitios que la persona ya conoce? |
| 5 | Prevención de errores | ¿El diseño evita el error antes de que pase (límites, confirmaciones, valores por defecto)? |
| 6 | Reconocer antes que recordar | ¿Las opciones y los datos están a la vista cuando se necesitan? |
| 7 | Flexibilidad y eficiencia | ¿Quien la usa todos los días tiene atajos y acciones en lote? |
| 8 | Diseño estético y minimalista | ¿Cada elemento se gana su lugar? ¿Hay relleno? |
| 9 | Recuperarse de errores | ¿El error dice qué pasó, por qué y qué hacer, en palabras simples? |
| 10 | Ayuda y documentación | ¿La ayuda está donde se necesita, sin que haya que buscarla? |

Notas: 0, ausente o roto. 1, problemas graves. 2, parcial. 3, bien con detalles. 4, excelente.

Bandas sobre el porcentaje del máximo aplicable: 90% o más es excelente, 70% bueno, 50% aceptable, 30% pobre y bajo 30% crítico. Casi todas las interfaces reales quedan entre 50% y 80%.

## Severidad

| Nivel | Significa |
| --- | --- |
| P0 | Bloquea: la persona no puede terminar la tarea, pierde datos o queda fuera por accesibilidad. |
| P1 | Cuesta mucho: la tarea sale, pero con errores, dudas o pasos de más. Rompe el manual de forma visible. |
| P2 | Molesta: inconsistencias, textos o detalles que restan confianza. Señales de "hecho por IA". |
| P3 | Pulido: mejoras que nadie echaría de menos hoy. |

## Personas por defecto

Úsalas solo si el design system del proyecto no define las suyas. Elige las dos o tres que más importan para la pantalla.

- **Experta con apuro:** usa la herramienta todos los días y quiere atajos, teclado y cero pasos de más.
- **Primera vez:** no conoce el producto ni su vocabulario. Llega sin contexto.
- **Usa teclado o lector de pantalla:** no ve el hover ni distingue colores.
- **Desde el teléfono:** llegó por un link compartido, con una mano, poca paciencia y quizás mala conexión.
- **Prueba los bordes:** pega textos larguísimos, deja campos vacíos y aprieta dos veces el mismo botón.
