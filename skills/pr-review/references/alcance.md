## Tamaño y división de la PR

No hay un máximo de líneas. El tamaño es una señal para buscar cortes, no un motivo para comentar. Repórtalo solo si tienes un corte concreto que proponer.

Preguntas para decidir si la PR debe dividirse:

- ¿Se puede describir en una frase sin "y además"? Si necesita dos objetivos, son dos PRs.
- ¿Hay una parte que se puede mergear sola y deja la rama base funcionando? Esa parte es candidata a su propia PR.
- ¿Mezcla cambios que no alteran el comportamiento (refactor, mover, renombrar) con cambios que sí lo alteran? Separarlos deja dos reviews simples.
- ¿Toca áreas del código sin relación entre sí? Cada área suele ser una PR.
- ¿Quien revisa necesita varios temas en la cabeza a la vez para entender el diff? Hay más de una PR adentro.
- ¿La PR entrega todo lo que pide la tarjeta de una vez? Probablemente se puede entregar por partes.

No pesan en el tamaño: lockfiles, código generado, migraciones autogeneradas, snapshots, fixtures, código borrado y cambios mecánicos (mover, renombrar, codemod) que vienen solos en su PR.

Propón cortes con los archivos o commits concretos de cada parte:

- por capas: primero la base sin exponerla, después la PR que la activa;
- por funcionalidad: partes que funcionan de punta a punta por separado;
- en cadena: la PR B parte de la rama de la A y se rebasea al mergear A.

Gravedad:

- **bloqueante**: la PR mezcla un refactor con la feature que lo necesita. El refactor va en su propia PR, sin cambios de comportamiento, y se mergea antes.
- **sugerencia**: los demás casos con un corte claro.

### Refactors que aparecen durante la review

- La PR empeora el código (extiende un patrón que ya no da más, deja deuda para la próxima feature): **bloqueante**. Pide el refactor en una PR aparte que se mergea primero, con la feature rebaseada encima. No pidas agregarlo a la misma PR.
- La mejora ya hacía falta antes de la PR y la PR no la empeora: no bloquea. Repórtala como **sugerencia** que empieza con `Follow-up:` y pide una tarjeta o un issue asignado en ese momento. "Lo arreglo después" sin tarjeta no vale.
- Criterio de aprobación: la PR deja el código mejor que antes, aunque no esté perfecta.
