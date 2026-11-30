# Criterio de la casa

Cada regla sale de una corrección real. Si una aparece en la pantalla, se borra o se rehace. `ui-design` la aplica al construir y el revisor de olfato de `ui-critique` la usa como lista.

## Contenido

1. **El dato habla solo.** Si el formato ya dice qué es (una duración, una fecha, un nombre con su foto), va sin etiqueta: "2:47", no "Dura 2:47" ni "Duración: 2:47". La etiqueta va solo cuando el dato es ambiguo sin ella ("Encolada por", porque un nombre suelto no dice qué hizo esa persona).
2. **Nada de descripciones que no aportan.** Un subtítulo bajo una opción, un tab, un botón o un título va solo si dice algo que la etiqueta no dice.
3. **Un dato por línea, en el orden en que se lee.** Título, autor, duración. Nada de "Título - Autor (2:47)" apretado en una línea cuando hay espacio.
4. **Sin relleno.** Nada de preámbulos, hints obvios, frases que no agregan un hecho ni marcas de "esto lo hizo un bot".

## Comportamiento

5. **Un estado que cambia se actualiza en el mismo lugar.** No se apila un aviso por cada cambio ("Agregada", "Sonando", "Terminó").
6. **La confirmación va a quien actuó.** A todos va solo el resultado que les importa.
7. **Primitivas de la plataforma antes que inventos.** Si la plataforma ya lo resuelve (fechas relativas, reacciones, diálogos nativos), se usa eso. Si no lo resuelve bien, se quita la función en vez de dar un rodeo: un contador que avanza a saltos cada 10 segundos es un rodeo.
8. **Una sola forma de hacer cada cosa.** Nunca dos controles para la misma acción. Un mismo control en dos pantallas es el mismo componente, y los radios siguen una sola escala según el tipo de elemento.
9. **El botón principal dice qué va a pasar.** Si tiene estados, cambia de nombre según lo que hará ("Instalar", "Actualizar", "Abrir").
10. **Los ajustes se cierran solo con Guardar o Cancelar.** Nada de ✕, Escape o clic afuera que deje la duda de si el cambio se guardó.
11. **Los avisos nunca tapan la acción principal.**

## Señales de "hecho por IA"

Muchas de estas señales, por separado, son prácticas comunes. Lo que delata a la IA es juntarlas: dos o tres en la misma pantalla ya bastan. Las tres primeras no se usan nunca.

Siempre fuera:

- Un punto que parpadea o pulsa para decir "activo", "en vivo", "nuevo" u "operativo". Una animación de espera va solo mientras de verdad se espera algo.
- El punto medio (`·`) como separador. Cada dato va en su propio elemento.
- Comillas angulares (`«` `»`). Siempre comillas rectas.

Si el design system del proyecto usa una de las señales que suman con una función definida (por ejemplo, un ícono de destellos que marca solo las sugerencias de la IA), manda el design system.

Visuales que suman:

- Fondos: degradados oscuros, degradados violeta o índigo, fondos crema, manchas de luz borrosa detrás del hero, orbes, vidrio esmerilado decorativo, grillas o focos de luz sin función, efecto de dithering.
- Tipografía: Instrument Serif u otra serif de moda en los títulos, una palabra en cursiva dentro del título, texto con degradado.
- Encabezados: una etiqueta en MAYÚSCULAS sobre cada título (eyebrow), una píldora sobre el título ("Nuevo", "Beta", "Ahora con IA"), secciones numeradas ("01", "02", "03").
- Estructura: hero, tres tarjetas con ícono arriba, testimonios y CTA como única estructura. Todo metido en tarjetas, o una caja dentro de otra tarjeta.
- Detalles: una flecha en cada botón, íconos de destellos para cualquier cosa, tarjetas con borde lateral de color como acento, borde fino y sombra difusa en el mismo elemento, emojis como íconos, íconos de distintos sets mezclados.
- Movimiento: secciones que aparecen con fade al hacer scroll, todo animado, rebote o efecto elástico.
- Ilustración: mascotas o dibujos en SVG en lugar del producto real.

De texto que suman (el detalle vive en `microcopy`):

- Cifras inventadas ("+10.000 equipos", "99% de precisión") sin una fuente detrás.
- Oraciones de dos palabras en serie ("Sin fricción. Sin espera.").
- Palabras de moda para dar tono: "quiet", "real", "silencioso", "de verdad" ("resultados reales").
- Frases de venta: "potencia", "sin esfuerzo", "todo en un solo lugar", "impulsado por IA".
- Contrastes armados ("no es X, es Y") y remates que buscan efecto.
- El producto hablando en primera persona plural ("trajimos", "estamos preparando").
- Exclamaciones y celebraciones ("¡Listo!", "¡Genial!").
- Etiqueta y dos puntos delante de un dato evidente.

Fuente de varias de estas señales: el video "20 AI Design Slop Indicators" de Charles Liu (noviembre de 2026).

## Cómo crece esta lista

Cuando alguien marca algo como slop ("saca ese texto slop", "eso se ve hecho por IA"), la regla se agrega aquí con un ejemplo, en bipbop-skills, y no en una memoria local. Así le llega a todo el equipo y a `ui-critique`.
