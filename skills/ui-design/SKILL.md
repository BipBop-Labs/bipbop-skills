---
name: ui-design
description: Diseña o cambia cualquier cosa que el usuario ve respetando el design system del proyecto y patrones que ya conoce, como pantallas, componentes, estilos (CSS, Tailwind), mocks, prototipos, correos HTML y PDFs del producto. Úsala siempre que vayas a crear o modificar algo visible, aunque nadie diga "diseño" ("agrega un botón", "arma el correo de bienvenida", "haz la página de X"), y cuando digan "diseña", "haz un mock" o "cómo debería verse". Para evaluar una interfaz que ya existe, usa ui-critique.
---

# Diseño de interfaces

Tres leyes, en este orden:

1. **Consistencia con el sistema existente**, antes que cualquier otra cosa.
2. **Lo familiar gana.** Los usuarios pasan casi todo su tiempo en otros sitios y esperan que este funcione igual (ley de Jakob). Un patrón propio necesita una razón que el usuario note.
3. **El oficio no se negocia:** estados completos, accesibilidad y teléfono.

Un cambio chico dentro de una pantalla que ya existe (un botón, un campo, un texto, un ajuste de estilo) hace solo los pasos 1, 2, 5 y 6. La investigación y el mock van cuando hay una pantalla, un correo o un patrón nuevo.

## 1. Leer el sistema

- Busca el design system del proyecto: el documento que nombren `AGENTS.md` o `CLAUDE.md`, un `DESIGN.md` o una política de diseño en `docs/`. Léelo completo antes de dibujar. Ahí están la marca, los tokens, los componentes, las personas y lo que el proyecto prohíbe. Si choca con esta skill, manda el design system.
- Si no hay documento, dedúcelo del código: los tokens (CSS, configuración de Tailwind), la carpeta de componentes base y dos o tres pantallas parecidas a la que vas a diseñar.
- Si no hay nada (proyecto nuevo), propone un sistema mínimo antes de diseñar: dos familias de letra, una paleta con roles, una escala de espaciado y dos radios. Déjalo escrito donde el proyecto guarda sus reglas.

## 2. Reutilizar

- Lo que ya existe se usa tal cual. Un mismo control (filtros, chips, tabs, selector) es un solo componente compartido. Si encuentras dos versiones del mismo control, unifícalas en la primitiva y reemplaza las copias.
- Un componente nuevo se justifica en una línea: qué no resuelve el que ya existe.

## 3. Investigar cómo se resuelve

Si el patrón no existe en el proyecto, investiga antes de diseñar, aunque el pedido sea solo "haz X". Usa `research-first` acotada a la interfaz. Las fuentes van en este orden:

1. Las referencias que entregó la persona.
2. Design systems públicos con investigación detrás: GOV.UK, Material, Carbon, Polaris, Atlassian, Apple HIG.
3. Productos conocidos que resuelven bien el mismo caso.
4. Foros y artículos que discuten ese caso puntual, que muchas veces depende de lo que se quiere lograr.

Busca estructura, comportamiento, accesibilidad y teléfono. Cierra con una línea: "Seguí la convención de X (fuente)".

## 4. Mock antes que código

- Arma un mock estático (HTML suelto o un artifact) con los tokens reales del proyecto, sin tocar el repo, hasta que la persona lo apruebe.
- Diseña al ancho principal que diga el design system y comprueba que funciona a 390px. Si el sistema no lo dice, escritorio y 390px.
- Usa datos realistas: nombres largos, listas vacías, cien filas, un error.
- Entrega una sola propuesta con su razón. Varias opciones solo si la persona las pide o hay una duda real de dirección.

## 5. Textos

Escribe todo texto de interfaz con `microcopy`.

## 6. Piso de oficio y criterio

Revisa el mock o la interfaz modificada contra [references/oficio.md](references/oficio.md) y [references/criterio.md](references/criterio.md). Antes de entregar, elimina lo que falle.

En todo cambio, incluso uno chico, revisa las esquinas anidadas. Si los bordes son paralelos y equidistantes, usa radios concéntricos. Calcula el radio interior con los tokens del proyecto según [la regla de radios](references/oficio.md#radios-concéntricos).

## 7. Entregar

El mock y, en tres a cinco líneas: qué reutilizaste, qué convención seguiste y de dónde, y qué decidiste tú que la persona debe validar. Si el cambio es grande, sugiere correr `ui-critique`.
