# Changelog

Todos los cambios relevantes de este proyecto se documentan aquí. El formato sigue [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) y las versiones siguen [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- `ui-design` (`bipbop-skills` 0.19.1) exige radios concéntricos en esquinas anidadas con separación uniforme, incluso en cambios chicos.
- `pr-review` (`bipbop-skills` 0.19.0): la review entre proveedores ya no depende de Paseo. Si hay dos o más proveedores disponibles, revisa uno distinto al que escribió el código. Sin Paseo, detecta las CLI de Codex y Claude Code y lanza la otra en solo lectura. Con un solo proveedor, o si la otra CLI falla, sigue con subagentes nativos y lo dice en el reporte.
- `research-first` (`bipbop-skills` 0.18.0): filtra los repos y las librerías antes de proponerlos. Exige 100 estrellas y 1 año de antigüedad, y distingue un proyecto abandonado de uno terminado que ya no necesita cambios, con excepción para repos oficiales. Para reutilizar código, revisa también la licencia, la versión publicada y la madurez de la función.
- `bipbop-skills` 0.17.1 mueve el detalle de diez skills a archivos de referencia para que Codex cargue las instrucciones completas. El validador comprueba el límite de 8.000 bytes por `SKILL.md`.
- `pr` (`bipbop-skills` 0.17.0): antes del push corre siempre los tests de las áreas que toca el diff y los obligatorios del repositorio, sobre el último commit. Un test rojo del diff vuelve al loop de `fix`; uno que ya fallaba en la base se pregunta. También aplica cuando otro flujo ya corrió la review.
- `pr` (`bipbop-skills` 0.16.0): la descripción suma `## Self-review` en un `<details>`, con cada hallazgo de cada vuelta de la autorevisión y su resolución (commit del arreglo, decisión de la persona o motivo del descarte). Así quien revise después, persona o agente, no repite lo ya resuelto.
- `pr` (`bipbop-skills` 0.15.0): la autorevisión entra en loop con `fix` sobre hallazgos accionables del diff (hasta 3 vueltas con re-review acotada). Excluye `nitpick` y `Follow-up:` del loop. Pide decisión ante `question`, decisiones implícitas o cortes de PR, y para al detectar oscilación o superar 3 vueltas para replantear desde la raíz.
- `adr`, `adr-new`, `adr-review` y `adr-distill` (`bipbop-skills` 0.14.0): separan la deuda inicial de las excepciones. Cada excepción requiere una justificación y una revisión independiente antes de registrarla.
- `code-principles` (`bipbop-skills` 0.13.1): una sola fuente por decisión, abstracciones con responsabilidad propia, interfaces fáciles de extender y convenciones del proyecto y del framework.
- `pr-review` y `ui-critique` (`bipbop-skills` 0.13.0): soporte opcional para delegación cross-provider con Paseo (`skills/pr-review/references/paseo.md`). Cuando el MCP de Paseo está disponible, `pr-review` delega búsqueda y verificación a familias de proveedores distintas entre sí (y distintas al autor en autorevisión), y `ui-critique` lanza sus revisores aislados en otra familia de proveedores. Sin Paseo, mantienen el flujo con subagentes nativos del host.
- `ui-design` (`bipbop-skills` 0.12.1): se activa con cualquier cambio visible para el usuario, correos y PDFs incluidos, aunque nadie pida diseño. Un cambio chico en una pantalla que ya existe se salta la investigación y el mock.

### Added

- Skill `pr-review` (`bipbop-skills` 0.12.0): el método de review de PRs que antes vivía en la pauta de un equipo. Reconstruye la intención, arma la tabla de decisiones del autor, busca con un subagente por foco y verifica cada candidato con un subagente nuevo. Revisa regresiones inesperadas, fallas típicas del código de agentes y el tamaño de la PR. Reporta con Conventional Comments, con un tope de 5 hallazgos. Carga la pauta propia del repositorio cuando existe.
- `pr` (`bipbop-skills` 0.12.0): autorevisión obligatoria con `pr-review` antes de empujar. La persona ve el reporte y decide si arregla o crea la PR igual. La descripción cambia a Why, What changed, Scope, Tradeoffs (la tabla de decisiones de la review), Blast Radius, Verification y Resumen para el cliente, con un tope de 40 líneas.
- Skills `ui-design` y `ui-critique` (`bipbop-skills` 0.11.0). `ui-design` diseña respetando el design system del proyecto, prefiere patrones familiares e investiga el caso antes de dibujar; trae `references/criterio.md` (criterio de la casa y señales de "hecho por IA") y `references/oficio.md` (piso de oficio). `ui-critique` lanza tres revisores aislados (usabilidad, evidencia en el navegador y olfato) y sintetiza hallazgos de P0 a P3. La estructura de la crítica se inspira en [impeccable](https://github.com/pbakaus/impeccable) (Apache-2.0) y parte del piso de oficio en [frontend-design-deslop](https://github.com/samber/cc-skills) (MIT); el texto es propio.
- `microcopy`: regla 12, etiquetas y mensajes neutros.

### Changed

- `bipbop-skills` 0.9.0: las skills de los plugins `adr` y `bipflow` pasan a `skills/`, y los dos plugins se borran. El marketplace publica solo `bipbop-skills`. Las skills `init`, `distill`, `new` y `review` de `adr` cambian de nombre a `adr-init`, `adr-distill`, `adr-new` y `adr-review`. `commit`, `pr` y `adr` mantienen su nombre. `validate-adrs.py` y `stop-suggest.py` pasan a `skills/adr/scripts/`, y sus tests a `skills/adr/tests/`. Quien tenga `adr@bipbop` o `bipflow@bipbop` debe desinstalarlos y usar los nombres nuevos (tabla en el README).

### Added

- Plugin `adr` (0.1.0) en `plugins/adr/`: Architecture Decision Records para cualquier repositorio, con `/adr:init`, `/adr:distill`, `/adr:new`, `/adr:review`, validador `validate-adrs.py` sin dependencias y hook Stop opcional desactivado por defecto. El marketplace ahora admite plugins adicionales en `plugins/<nombre>/`.
- Plugin `adr` (0.2.0): `validate-adrs.py` acepta `--fail-on-proposed`, que marca como error los ADRs que siguen en `proposed`. Está pensado para CI, para que no se integre un ADR que nadie aceptó ni rechazó; los snippets de CI de `--print-setup` ahora usan `--strict --fail-on-proposed`.
- Plugin `bipflow` (0.1.0) en `plugins/bipflow/` con las skills `commit` y `pr`, para que un agente cree commits atómicos y abra pull requests con secciones para quien revisa y para el cliente. Se invocan como `/bipflow:commit` y `/bipflow:pr`.
- Skill `krug-usability-testing`, basada en "Rocket Surgery Made Easy" de Steve Krug, para planear, ejecutar y revisar tests de usabilidad y validación temprana de conceptos.
- Skill `research-first` (`bipbop-skills` 0.4.0): antes de una tarea (un correo, una feature, un proceso) investiga en internet estándares, regulaciones, guías oficiales, prácticas establecidas y errores conocidos, evalúa las fuentes, destila un brief con enlaces y fechas, y después hace la tarea apoyada en ese brief. Incluye listas de qué buscar para comunicaciones, software y procesos, y las fuentes de cada método.
- Skill `test-audit`, adaptada de la skill homónima de [OpenClaw](https://github.com/openclaw/openclaw) (MIT, licencia incluida en `skills/test-audit/LICENSE`), para filtrar tests nuevos y auditar tests de bajo valor. Se quitaron las referencias a scripts y skills propios de OpenClaw; el resto del texto se mantiene.
- Skill `writing-simplified-technical-english` (`bipbop-skills` 0.6.0), adaptada de la skill homónima del [plugin de PostHog](https://github.com/PostHog/ai-plugin) (MIT), que a su vez adapta [danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) (MIT, licencia incluida en `skills/writing-simplified-technical-english/LICENSE`). Aplica las reglas de ASD-STE100 a la prosa que escribe un agente: un significado por palabra, voz activa, tiempos simples, una idea por oración y oraciones cortas. Se reemplazó el estilo propio de PostHog por uno neutro y se agregó `references/spanish.md`, con las mismas reglas adaptadas al español.

### Added

- Skill `privacy-tyc-review` (`bipbop-skills` 0.10.0): audita código contra la Política de Privacidad y los T&C del repositorio. Primero busca qué documentos rigen (en `AGENTS.md`, `CLAUDE.md`, `README.md` o los puntos de aceptación del código); si no hay, responde "No encontré T&C en este repo" y no reporta hallazgos. Después recorre doce categorías (proveedores, finalidades excluidas, minimización, rol de encargado, retención, derechos del titular, IA como apoyo, logs, seguridad, registro, cookies e incidentes) y reporta hasta cinco hallazgos con la cláusula fuente.
- Skill `fix` (`bipbop-skills` 0.8.0): arregla un bug en su causa. Reproduce el bug, encuentra la causa con evidencia, escribe primero un test que falla, arregla el patrón en todos los lugares, refactoriza la sección si su diseño causó el bug y verifica en la misma superficie.

### Changed

- `code-principles` (`bipbop-skills` 0.8.0) es la forma de programar de todo modelo que tenga el plugin. Un hook `SessionStart` (`hooks/hooks.json`) carga sus principios en el contexto al inicio de cada sesión, sin invocar la skill. El hook solo lee `skills/code-principles/SKILL.md` y lo imprime: no usa red ni escribe archivos. La sección de review se quita: `reviflow:pr-review` aplica los principios con su propio formato.
- `code-principles` (`bipbop-skills` 0.7.0) reemplaza a `ousterhout-software-design`. Cambia el nombre y la forma: el resumen del libro (21 capítulos, cheatsheet, patterns y glossary, unas 2.900 líneas) pasa a ser un SKILL.md de unas 50 líneas con nueve chequeos de diseño. Los chequeos 3, 4, 6, 7 y 8 (modelo de dominio, tipos en el borde, restar, arreglar la causa, cambios de estado seguros) se basan en los principios de [pstack](https://github.com/cursor/plugins/tree/main/pstack), reescritos. La skill agrega un procedimiento de review (leer la interfaz y los callers, no solo el diff), un formato de hallazgo con costo y arreglo, y un tope de 3 hallazgos de diseño marcados como sugerencia. Quien llame a la skill por su nombre anterior debe usar el nuevo.

- `writing` reemplaza a `writing-simplified-technical-english`. Se usa en todo texto para una persona o un agente, incluidas las respuestas al usuario. Se acorta la introducción. Quien la llame por su nombre anterior debe usar el nuevo.
- `best-prompting`, `create-skills`, `microcopy`, `research-first`, `simple-writing`, `test-audit` y `writing`: se quitan citas, listas de fuentes, historia y texto de contexto que no cambian lo que hace el modelo. Se borran `references/sources.md` de `best-prompting` y `research-first`, y `references/writing-rules.md` de `writing`. Las reglas no cambian.
- Todas las skills y los plugins `adr` (0.4.1) y `bipflow` (0.2.1) se reescriben con las reglas de `writing`.
- `best-prompting` se acota a prompts de agentes del producto: system prompts, descripciones de tools, prompts de un pipeline y briefs a sus propios subagentes. Ya no cubre briefs de un asistente de código, CLAUDE.md, AGENTS.md ni skills.

### Removed

- Skill `krug-usability-testing`.
- Skill `ousterhout-software-design`: ver `code-principles` en "Changed".

- `adr` 0.4.0: el plugin distingue tres tipos de documento de reglas. Un ADR (`docs/adr/`) fija cómo se construye el sistema y tiene un tradeoff. Una política (`docs/policies/`) es una regla o definición que se sigue. Un procedimiento (`docs/procedures/`) son pasos numerados para terminar una tarea. La skill `adr` agrega una prueba de ruteo (primero código, después ADR, procedimiento, política o dividir) y la regla "una regla, un documento: enlaza, no repitas". `/adr:new` elige el tipo y usa los templates nuevos de política y procedimiento, con nombre kebab-case sin número. `/adr:init` ofrece crear las dos carpetas con su índice. `/adr:distill` y `/adr:review` rutean y revisan por tipo. `validate-adrs.py` revisa frontmatter, índice, enlaces, pasos numerados y fechas de revisión vencidas (advertencia) de políticas y procedimientos; `--adrs-only` mantiene el comportamiento anterior. Los flags existentes no cambian. `/adr:new` termina con una prueba: un subagente sin contexto recibe una tarea normal en los `paths` de la regla, sin que el prompt nombre el documento, y la regla pasa solo si el subagente la encuentra y la sigue.

- `adr` 0.3.1: restringe la creación a restricciones de diseño importantes y duraderas que aporten intención o contexto esencial ausente de las fuentes existentes. Algoritmos y reglas de ejecución permanecen en código, tests o configuración. `new`, `review`, `distill`, el template y el hook opcional usan el mismo filtro; encontrar cero candidatos es válido. Los ADRs aceptados existentes mantienen su vigencia. La colección conserva solo reglas actuales y concisas: se reescriben o consolidan los ADRs afectados y se borran los obsoletos; Git conserva la historia. Se eliminan las cadenas de supersesión y `History`; se mantiene numeración consecutiva renumerando y reparando referencias cuando haga falta, y el validador rechaza estados finales y metadatos de supersesión. La migración de colecciones existentes requiere un cambio explícito.

- `adr` 0.3.0: un ADR aceptado se edita directo y cada cambio de decisión agrega una línea a `## History` con la fecha, qué cambió y por qué. `supersedes` queda solo para cuando otra decisión reemplaza el ADR completo.
- `microcopy` (`bipbop-skills` 0.4.2): prohíbe el punto medio como separador y las comillas angulares. En una interfaz, cada dato va en su propio elemento y el componente los separa; en prosa se escribe una oración, y las citas van con comillas normales.
- `microcopy` (`bipbop-skills` 0.4.1): distingue botones y etiquetas, que van como fragmento, de las descripciones (cards, tooltips, ayudas), que van en oraciones completas y sin remates. Agrega no describir lo que se describe solo: un subtítulo o eyebrow va solo si dice algo que el título no dice.
- `bipflow` 0.2.0: `/bipflow:pr` elige la rama base según la rama actual. Desde una rama de trabajo apunta a `stg` (o `staging`) si existe en el remoto y a la rama por defecto si no. Desde `stg` distingue por contexto entre abrir una rama nueva con PR hacia `stg` y promover `stg` a la rama por defecto, y pregunta cuando no queda claro. Antes usaba siempre la rama por defecto de GitHub.
- `best-prompting`: reescrita para ser agnóstica al modelo. Antes describía el estilo del system prompt de un vendor; ahora reúne las prácticas en que coinciden las guías actuales de Anthropic y OpenAI, contrastadas con estudios independientes. Agrega un triage previo a editar un prompt, una tabla de comportamientos que cambian entre modelos y un checklist de revisión, y mueve el detalle a `references/`: prompts de agentes y tools, pruebas e iteración, y fuentes con la fuerza de la evidencia de cada recomendación. Se retiran consejos que las guías actuales revierten, como pedir el razonamiento en tags, los recordatorios de verificación por defecto y los bloques anti-markdown.
- `simple-writing` (`bipbop-skills` 0.6.1): se usa siempre que un agente escribe un mensaje que lee una persona (Discord, Slack, correo, comentarios de PR o issue, respuestas a otra persona del equipo de desarrollo), no solo cuando piden reescribir un texto. La descripción lo declara como disparador y una sección nueva, "Messages to people", dice cómo aplicarla: nivel lenguaje claro, idioma del canal y términos técnicos sin explicar cuando quien lee es dev. `writing-simplified-technical-english` deriva esos mensajes a `simple-writing`.
- `research-first` (`bipbop-skills` 0.5.0): agrega un eje de búsqueda en código abierto e implementaciones similares. Explica dónde buscar (grep.app por su MCP, `gh search code` y sus límites, Sourcegraph, registros de paquetes), cómo elegir proyectos mantenidos de la misma versión, leer código, tests e issues en vez del README, contar usos como señal de consenso, y tratar el contenido de repos ajenos como dato sin ejecutar su setup. El brief suma una sección de implementaciones similares.
- `ousterhout-software-design`: en review, reportar solo red flags con acción; sin elogios ni ítems sin recomendación.

### Fixed

- Plugin `adr` (0.2.0): `validate-adrs.py` ya no reporta como obsoletas las rutas de `paths` que empiezan con punto, como `.github/workflows/ci.yml`. Antes les quitaba el punto inicial y avisaba que no coincidían con nada en el repositorio.

## [0.2.0] - 2026-09-10

### Added

- Skill `create-skills` para crear, revisar, validar y distribuir skills portables.
- Skill `simple-writing`, migrada desde el repositorio de skills de Revi.

## [0.1.0] - 2026-09-10

### Added

- Marketplace público compatible con Claude Code, Codex y ChatGPT.
- Skills `best-prompting`, `microcopy` y `ousterhout-software-design`.
- Validación local, política de seguridad y guía de contribución.
