# orquestador-asesor

## Qué es

`orquestador-asesor` lleva a Claude Cowork y Claude Code dos patrones multiagente que Anthropic documenta como funcionalidades de su plataforma para desarrolladores, y los pone al alcance de usuarios **no-code y low-code**: personas que trabajan con Claude desde la conversación, sin escribir contra la API.

Los dos patrones que emula:

- **Orquestador** — un modelo líder planifica y sintetiza sin tocar el material crudo; subagentes ("workers") leen y procesan en sus propios contextos aislados y devuelven solo hallazgos destilados.
- **Asesor** — un modelo más fuerte revisa el trabajo o el plan y devuelve una corrección de rumbo; el ejecutor continúa informado por ese consejo.

La skill decide cuál estrategia conviene a cada tarea (solo-orquestador, solo-asesor, combinada — o ninguna, cuando delegar no aporta), presenta siempre el plan de organización antes de ejecutar, y corre la mecánica completa: briefs autocontenidos por worker, delegación en paralelo, pase de QA con un modelo más fuerte, manejo de errores de infraestructura y ronda de revisiones.

## Relación con los patrones oficiales de Anthropic

Esta skill no inventa los patrones; los traslada. Anthropic los implementó como capacidades de plataforma, pensadas para desarrolladores que construyen sobre la API:

- **[Advisor tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)** (Claude Platform, en beta): un modelo ejecutor rápido puede consultar a mitad de generación a un modelo asesor de mayor inteligencia. El asesor lee la conversación completa, produce un plan o corrección, y el ejecutor continúa. Todo ocurre dentro de una sola llamada a la API — configurándolo como herramienta (`advisor_20260301`) en el arreglo `tools` de una petición programática.
- **[Plan big, execute small](https://github.com/anthropics/claude-cookbooks/blob/main/managed_agents/CMA_plan_big_execute_small.ipynb)** (cookbook oficial, Managed Agents): un coordinador de modelo frontera planifica y sintetiza mientras workers baratos hacen toda la lectura pesada en threads paralelos. En las corridas de los autores, el equipo salió aproximadamente 2.5× más barato y 3× más rápido que un agente frontera solo sometido al mismo estándar de verificación. Se configura vía el campo `multiagent` de Managed Agents — de nuevo, código contra la API.

**El aporte de esta skill es el acceso.** Ambas capacidades exigen hoy un perfil de desarrollador: llamadas programáticas, betas de API, notebooks de Python. Un consultor, un gestor de proyectos o un analista que trabaja desde Cowork no puede usarlas — pero sí puede instalar esta skill, que reproduce la misma lógica con la herramienta de subagentes que Cowork y Claude Code ya traen. El usuario escribe su solicitud en lenguaje natural; la skill clasifica la tarea, propone la organización multiagente y la ejecuta.

La emulación es honesta sobre qué se traslada y qué no:

- **Sí se traslada:** el aislamiento de contexto (la lectura pesada de los workers no contamina el contexto del líder), el paralelismo real y la capa de QA con un modelo más fuerte. De ahí viene el salto de calidad y velocidad.
- **No se traslada igual:** el ahorro en dólares del cookbook proviene de la facturación por thread de la API. En una sesión con suscripción el costo se contabiliza distinto, así que la skill no promete "2.5× más barato" como si fuera dinero.

## Beneficios y utilidad

- Cuatro salidas posibles del análisis — ninguna, solo-asesor, solo-orquestador, combinada — con una matriz de decisión que evita el error más común: montar una orquesta para una tarea que un solo agente resuelve mejor.
- Guardarraíles tomados del propio cookbook: no delegar preguntas estrechas, no delegar juicio de frontera sobre material crudo (un worker barato puede "resumir de más" justo lo importante), y recordar que los workers solo verifican lo que el brief especifica.
- Roster fijo de modelos y esfuerzos por estrategia, siempre con la versión más reciente de cada familia, y con la advertencia explícita de que el modelo del hilo principal lo controla el usuario, no la skill:
  - **Solo-asesor:** ejecutor Sonnet en esfuerzo máximo; asesor Fable en esfuerzo medio.
  - **Solo-orquestador:** líder Fable en esfuerzo medio; ejecutores Sonnet en esfuerzo máximo; extractores Haiku en esfuerzo máximo, sin revisor.
  - **Combinada:** líder Fable en esfuerzo medio; todos los workers Haiku en esfuerzo máximo; extractores-clasificadores Haiku en esfuerzo medio con revisor Sonnet en esfuerzo máximo; asesor Fable en esfuerzo medio.
- Regla de emergencia en la combinada: si se agota la cuota de uso de Fable, entra Opus con esfuerzo high como asesor (lo cambia la skill) y como líder (lo cambia el usuario en su sesión).
- Esquema de ronda de revisiones anunciado por adelantado: cuando el usuario pide ajustes tras ver la primera versión, la skill re-delega con la misma organización en lugar de improvisar.
- Se acopla a `plan-first` y `prompt-six-sigma` sin duplicarlas: plan-first pone la compuerta de aprobación, six-sigma el QA genérico, y esta skill la estrategia multiagente.

## Qué vas a encontrar aquí

- `SKILL.md` — el flujo completo: verificación del entorno (requiere subagentes: Cowork o Claude Code, no Chat), clasificación de la tarea, construcción del plan de ejecución, mecánica de delegación y ronda de revisiones.
- `references/matriz-decision.md` — las señales y ejemplos para elegir estrategia cuando la tarea no calza de inmediato.
- `references/plantilla-plan.md` — el molde de la sección de Organización que se integra al plan presentado al usuario.
- `references/prompts-roles.md` — las plantillas de instrucciones para cada rol (líder, worker, extractor-clasificador, revisor del extractor, asesor), incluido cómo debe tratarse el consejo del asesor cuando la evidencia empírica lo contradice.

## Caso de uso

Un equipo tiene 8 transcripciones de reuniones y necesita un documento resumen por cada una, con calidad homogénea. La skill clasifica: hay volumen paralelizable (8 piezas independientes) y cada pieza merece QA antes de consolidarse → estrategia **combinada**. Presenta el plan: el líder redacta los briefs y no lee ninguna transcripción cruda; 8 workers procesan una transcripción cada uno en su propio contexto; un asesor con modelo más fuerte revisa cada borrador antes de que el worker lo entregue destilado al líder; el líder consolida. El usuario aprueba, los workers corren en paralelo y el resultado llega en una fracción del tiempo que tomaría en serie — sin que las 8 transcripciones completas pasaran jamás por el contexto del hilo principal, que se mantiene limpio para la síntesis. Cuando el usuario pide ajustar dos de los documentos, la skill re-delega solo esas dos piezas a sus workers originales.

## Versión

Sin versión formal declarada. Última actualización de la carpeta en el repositorio: 16 de noviembre de 2026.
