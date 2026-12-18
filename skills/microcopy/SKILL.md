---
name: microcopy
description: Write microcopy (buttons, errors, empty states, confirmations) with Revi's conventions. Use when you add or change UI text, product emails, placeholders, status messages, or CTAs.
---

# Revi microcopy

Use this guide to write short interface text in the Revi products (Clara, Norman, Celeste).
It covers buttons, errors, empty states, confirmations, tooltips, placeholders, and toasts.
Microcopy is a short conversation between the product and the public official.
If a general rule conflicts with the Revi voice, the Revi voice wins.

## Base principles

1. **Specific, not generic.** "Error" or "Ocurrió un problema" wastes the
   space. Name the real object: "El plano no se pudo subir".
2. **Buttons: verb + object that describes the result.** Do not use "Enviar", "OK",
   "Aceptar", or "Submit". Write "Guardar borrador", "Subir expediente", "Ir a Revi".
   Use sentence case, not ALL CAPS.
3. **Errors: problem → reason → solution.** Say what happened, why, and what to do.
   Do not blame the user or the system. "El archivo supera 110 MB. Comprímelo
   o sube solo el documento principal."
4. **Empty states: [value] + [action] pattern.** An empty dashboard explains
   what to do and does not apologize. "Aún no hay expedientes asignados. Los verás
   aquí cuando te lleguen."
5. **Short, but not ambiguous.** Buttons: 3 to 7 words. Errors: one
   line. Tooltips: 2 sentences at most. If the text needs more, it is not a
   tooltip.
6. **Name the destructive action in full.** The confirmation button
   repeats the action ("Eliminar expediente"); it never says "Confirmar" or "Sí". The
   dialog body shows the consequence ("Los antecedentes asociados se
   perderán").
7. **Quiet success.** Confirm near the action, in the user's words
   and without celebration ("Expediente enviado", not "¡Excelente!").
8. **Crisis: zero personality.** If the system is down or data is
   lost, use a direct, serious, and informative tone.
9. **Do not describe what describes itself.** Before you add help text, a
   subtitle, or an eyebrow, ask what it says that the name does not. "+ Nueva
   carpeta" already says what it does. "Tus chats" already says what is there and does not need
   "Los chats que no compartes". If the title is descriptive enough,
   leave it alone. A subtitle that repeats the title in other words is noise
   and takes weight away from the title.
10. **Do not use the middle dot (`·`).** Do not use it to separate data. In an
   interface, put each piece of data in its own element (tag, label, column). The
   component separates the data with space or a border, not with text. In prose,
   write a sentence ("El permiso vence el 3 de marzo", not "Permiso · 3 mar").
11. **Do not use angle quotes (`«` `»`).** To quote, use normal quotation
   marks (`"Borrador"`, not `«Borrador»`).
12. **Neutral labels and messages.** A label names the field ("Nueva
   contraseña", not "La nueva"). An action uses the common term ("Iniciar
   sesión", "Importar", "Descargar"). A message states the fact ("Contraseña
   actualizada."). The product does not speak in the first person plural
   ("trajimos", "buscamos") or use colloquialisms ("¿Las traemos?").

## Buttons and labels are not descriptions

Write a button, a title, or a label as a fragment: verb + object
("Subir expediente") or noun ("Tus chats").
A description is prose: the body of a card, a tooltip, help text, or the text of an empty state.
Descriptions follow other rules:

- **Complete sentences, with subject and verb.** Do not split one idea into a
  label and a phrase without a subject ("El plazo del permiso. Vence a los 30
  días."). Write it as one sentence ("El permiso vence a los 30 días.").
- **No punchlines.** Do not use staged contrasts or endings that aim for effect
  ("…y nunca más pierdes un plazo", "no es un trámite, es una decisión").

## Revi voice

- **Chilean Spanish, "tú" form, present tense verbs, no unnecessary legal jargon.**
  "Puedes", "Revisa", "Tu expediente". Do not use "usted", except in formal
  communications of the institutional channel. CChC emails to municipalities use a cordial
  "tú" (see `backend/app/scripts/reactivation_campaign/email_copy.py`).
- **No emojis and no strings of exclamations.** The personality is **sober,
  technical, and institutional**, never playful or overdone. Do not write "¡Genial!"
  or celebrations that delay the next decision.
- **One CTA per surface.** A Revi email ends with one "Ir a
  Revi" button and does not ask the reader to reply or book a meeting. The same rule applies in the UI: one
  primary action per screen.
- **Nothing that sounds like marketing.** Do not show UTMs. Do not use sales phrases or
  artificial urgency ("¡Últimos días!").
- **The human decides.** The AI assists. The copy never says "el sistema decidió".
  When a result comes from a model, leave the action to the reviewer
  ("Revisa y confirma la sugerencia").
- **Institutional, but not cold.** Be cordial and approachable, but always useful.
  Test the copy this way: read it as a tired public official who is recovering from an error
  at 4 AM. If the copy makes their mood worse, rewrite it.

## Patterns by element

| Element | Rule | Revi example |
|---|---|---|
| Primary button | Verb + object, result | "Ir a Revi", "Guardar revisión" |
| Destructive button | Full action, no ambiguity | "Eliminar expediente" |
| Error | Problem + reason + solution, no blame | "El archivo supera 110 MB. Sube una versión comprimida." |
| Empty state | What it is + what to do, no apologies | "Aún no hay expedientes. Los nuevos aparecerán aquí." |
| Risk confirmation | Consequence + distinct buttons | "Se perderán los borradores no guardados." / [Descartar] [Seguir editando] |
| Placeholder | Shows the expected format, never replaces the label | "Ej: Permiso ED-2026-0143" |
| Success toast | Short confirmation, near the action | "Informe enviado a la DIDP." |
| Loading | What is happening + estimated duration if it takes more than 300 ms | "Analizando 12 documentos…" |
| Tooltip | 2 sentences at most, extra value (never essential info) | (no example) |
| Eyebrow / subtitle | Only if it says something the title does not; if not, omit it | "Tus chats", without a subtitle |
| Card description | Complete sentences, no punchlines | "Revisa los antecedentes antes de enviar el informe." |

## Checklist for writing or reviewing microcopy

- [ ] Does each button say exactly what it does? (no Enviar/OK/Aceptar)
- [ ] Do errors say what happened, why, and what to do?
- [ ] Does the text use the Chilean "tú" form, without emojis or marketing exclamations?
- [ ] Is there only one primary action per surface?
- [ ] Does the copy work in a crisis state (no jokes, no personality)?
- [ ] Do placeholders avoid replacing labels or holding essential info?
- [ ] Do destructive confirmations repeat the action in the button?
- [ ] Does each help text, subtitle, or eyebrow say something its title does not?
- [ ] Are descriptions complete sentences that end without a punchline?
