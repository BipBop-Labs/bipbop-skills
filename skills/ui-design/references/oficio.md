# Piso de oficio

Lo mínimo que toda interfaz cumple, sea cual sea la marca. Si el design system del proyecto define algo distinto, manda el design system.

## Componentes

- Cada control interactivo tiene todos sus estados: normal, hover, foco visible, activo, deshabilitado, cargando y error, más seleccionado cuando aplica. Un componente que solo tiene el estado de reposo no está terminado.
- Los botones se ordenan por importancia (primario, secundario, terciario), no se pintan por significado. Hay una sola acción primaria por superficie.
- Una acción destructiva nombra la acción completa ("Eliminar proyecto", nunca "Confirmar") y deja el foco en cancelar.

## Formularios

- El label va visible encima del campo. El placeholder muestra el formato y no reemplaza al label.
- El error va bajo el campo, dice qué pasó y qué hacer, y conserva lo que la persona escribió.
- Cada campo usa su tipo de input (`email`, `tel`, `number`) para que el teléfono muestre el teclado correcto.
- La validación corre al salir del campo, no con cada tecla.

## Tablas

- El texto se alinea a la izquierda. Los números van a la derecha y con `tabular-nums`.
- El encabezado queda fijo en tablas largas. Los separadores son suaves.
- Las acciones de una fila se pueden alcanzar con el teclado, no solo con el hover.

## Estados de página

- **Carga:** si la espera pasa de unos 300 ms, muestra qué se está cargando.
- **Vacío:** una frase con qué es y qué hacer, sin disculpas.
- **Error:** qué pasó, por qué y qué hacer. Nunca culpa al usuario.

## Layout

- El espaciado sale de una escala. Es apretado dentro de un grupo y holgado entre grupos.
- Las columnas de lectura tienen de 60 a 75 caracteres por línea.
- La densidad depende del tipo de pantalla: una herramienta de trabajo admite más que una página pública.

### Radios concéntricos

1. En cada esquina, mide la distancia entre los contornos exteriores del contenedor y del elemento interior. Cuenta el grosor del borde del contenedor y el espacio libre una sola vez.
2. Usa el radio exterior efectivo en unidades de longitud. Resuelve los porcentajes sobre el contenedor antes de restar la distancia. En un círculo de 100 px de diámetro, el 50 % equivale a 50 px. Con 10 px de separación, el radio interior es de 40 px.
3. Si la distancia es igual en ambos ejes, usa `radio interior = max(0, radio exterior − distancia)`. Si las distancias difieren, calcula cada eje por separado o ajusta el espacio para igualarlas.
4. Vincula el cálculo a los tokens para que el radio responda a cambios de tamaño o espaciado. Para tokens de longitud en CSS, usa `border-radius: max(0px, var(--radio-exterior) - var(--borde) - var(--espacio))`.
5. Si el radio interior llega a cero, deja la esquina recta. En los demás casos, revisa visualmente que la separación uniforme continúe en la curva. Si los ejes difieren, revisa la transición entre ambos lados.

Por ejemplo, un marco de foto tiene un radio de 18 px, un borde de 2 px y 6 px de espacio libre. El radio de la foto es de 10 px.

## Movimiento

- El movimiento solo comunica un cambio de estado.
- Dura menos de 300 ms, con easing de salida. Anima solo `transform` y `opacity`.
- `prefers-reduced-motion` apaga toda animación propia.
- Nada se anima en una acción que se repite muchas veces.

## Teléfono

- La pantalla funciona a 390px sin scroll horizontal.
- Los objetivos táctiles miden al menos 24px, y 44px es lo recomendable.
- Los inputs usan letra de 16px o más para que iOS no haga zoom.
- Los diálogos pasan a una hoja que sube desde abajo.

## Accesibilidad (WCAG 2.2 AA)

- El texto tiene un contraste de 4.5:1, y los componentes y el texto grande de 3:1.
- El foco siempre es visible y todo se puede usar con el teclado.
- Los botones con solo un ícono llevan `aria-label`. Los íconos decorativos llevan `aria-hidden`.
- El color nunca es la única señal.
- Errores con `role="alert"`, diálogos con `role="dialog"` y foco atrapado, y barras con `role="progressbar"` y sus valores.
