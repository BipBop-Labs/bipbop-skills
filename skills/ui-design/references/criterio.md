# House criteria

Each rule comes from a real correction. If one of these shows up on the screen, delete it or redo it. `ui-design` applies them when it builds, and the smell reviewer of `ui-critique` uses them as a list.

## Content

1. **The data speaks for itself.** If the format already says what it is (a duration, a date, a name with its photo), it goes without a label: "2:47", not "Dura 2:47" or "Duración: 2:47". Use the label only when the data is ambiguous without it ("Encolada por", because a name alone does not say what that person did).
2. **No descriptions that add nothing.** A subtitle under an option, a tab, a button, or a title goes in only if it says something the label does not.
3. **One piece of data per line, in reading order.** Title, author, duration. No "Título - Autor (2:47)" squeezed into one line when there is space.
4. **No filler.** No preambles, obvious hints, phrases that do not add a fact, or "a bot made this" marks.

## Behavior

5. **A state that changes updates in the same place.** Do not stack a notice for each change ("Agregada", "Sonando", "Terminó").
6. **The confirmation goes to the person who acted.** Everyone else gets only the result that matters to them.
7. **Platform primitives before inventions.** If the platform already solves it (relative dates, reactions, native dialogs), use that. If it does not solve it well, remove the feature instead of working around it: a counter that jumps every 10 seconds is a workaround.
8. **Only one way to do each thing.** Never two controls for the same action. The same control on two screens is the same component, and radii follow a single scale by element type.
9. **The main button says what is going to happen.** If it has states, its name changes according to what it will do ("Instalar", "Actualizar", "Abrir").
10. **Settings close only with Guardar or Cancelar.** No ✕, Escape, or click outside that leaves doubt about whether the change was saved.
11. **Notices never cover the main action.**

## "Made by AI" signals

Many of these signals, taken separately, are common practices. What gives the AI away is combining them: two or three on the same screen are already enough. Never use the first three.

Always out:

- A dot that blinks or pulses to say "activo", "en vivo", "nuevo", or "operativo". Use a waiting animation only while something is really being waited for.
- The middle dot (`·`) as a separator. Each piece of data goes in its own element.
- Angle quotes (`«` `»`). Always straight quotes.

If the project's design system uses one of the signals that add up with a defined function (for example, a sparkle icon that marks only the AI's suggestions), the design system wins.

Visual signals that add up:

- Backgrounds: dark gradients, violet or indigo gradients, cream backgrounds, blurred patches of light behind the hero, orbs, decorative frosted glass, grids or spotlights without a function, dithering effect.
- Typography: Instrument Serif or another fashionable serif in titles, one italic word inside the title, gradient text.
- Headers: an ALL CAPS label above each title (eyebrow), a pill above the title ("Nuevo", "Beta", "Ahora con IA"), numbered sections ("01", "02", "03").
- Structure: hero, three cards with an icon on top, testimonials, and CTA as the only structure. Everything inside cards, or a box inside another card.
- Details: an arrow on every button, sparkle icons for anything, cards with a colored side border as an accent, a thin border and a diffuse shadow on the same element, emojis as icons, icons from different sets mixed together.
- Motion: sections that fade in on scroll, everything animated, bounce or elastic effect.
- Illustration: mascots or SVG drawings instead of the real product.

Text signals that add up (the detail lives in `microcopy`):

- Invented figures ("+10.000 equipos", "99% de precisión") without a source behind them.
- Two-word sentences in series ("Sin fricción. Sin espera.").
- Buzzwords used for tone: "quiet", "real", "silencioso", "de verdad" ("resultados reales").
- Sales phrases: "potencia", "sin esfuerzo", "todo en un solo lugar", "impulsado por IA".
- Staged contrasts ("no es X, es Y") and punchlines that aim for effect.
- The product speaking in the first person plural ("trajimos", "estamos preparando").
- Exclamations and celebrations ("¡Listo!", "¡Genial!").
- A label and a colon in front of an obvious piece of data.

Source of several of these signals: the video "20 AI Design Slop Indicators" by Charles Liu (November 2026).

## How this list grows

When someone flags something as slop ("saca ese texto slop", "eso se ve hecho por IA"), add the rule here with an example, in bipbop-skills, and not in a local memory. That way it reaches the whole team and `ui-critique`.
