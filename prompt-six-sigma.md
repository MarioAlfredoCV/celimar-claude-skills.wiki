# prompt-six-sigma

## Qué es

`prompt-six-sigma` aplica control de calidad inspirado en el ciclo DMAIC de Six Sigma (Define, Measure, Analyze, Improve, Control) a toda interacción con Claude, en dos fases: una **antes** de ejecutar la tarea, sobre el prompt del usuario, y otra **después**, sobre la respuesta que Claude está por entregar.

La premisa es de ingeniería industrial aplicada a la conversación con IA: la mayoría de resultados deficientes de un modelo nacen de un prompt con defectos (objetivo difuso, contexto insuficiente, términos ambiguos) o de una respuesta entregada sin autorrevisión. La skill instala un filtro de calidad en ambos extremos.

## Beneficios y utilidad

- **Fase 1 (Define & Measure):** antes de ejecutar, Claude evalúa el prompt en tres dimensiones — claridad del objetivo, suficiencia del contexto y riesgo de ambigüedad. Si el prompt pasa, ejecuta sin molestar al usuario; si tiene deficiencias, presenta un diagnóstico breve y **dos propuestas de prompt mejorado** (con pros, contras y riesgos), y espera aprobación explícita antes de continuar.
- **Fase 2 (Analyze & Improve):** con la respuesta ya elaborada pero antes de compartirla, Claude identifica internamente los tres puntos más vulnerables a la crítica de un experto en el tema, evalúa mejoras viables dentro del alcance aprobado y las aplica. Este ciclo es silencioso: el usuario recibe solo la versión mejorada.
- Un gatillo de excepción evita la burocracia en consultas puntuales: si la pregunta es factual directa, no requiere archivos ni pasos múltiples y cabe en pocas líneas, la Fase 1 se omite. La Fase 2, en cambio, corre siempre, sin excepción.
- Si otra skill está activa al mismo tiempo, esta actúa como capa envolvente: primero evalúa el prompt, la otra skill ejecuta, y al final esta revisa la respuesta.

El efecto práctico: menos idas y vueltas por resultados que no eran lo que se pedía, y respuestas que ya pasaron una ronda de crítica interna antes de llegar al usuario.

## Qué vas a encontrar aquí

La carpeta contiene un único archivo, `SKILL.md`, autocontenido. Incluye la regla de oro del gatillo de excepción (los tres criterios deben cumplirse simultáneamente; ante duda mínima, se aplica Fase 1), ejemplos de prompts que activan y que no activan cada fase, el formato exacto del diagnóstico con las dos propuestas de mejora, y las notas de implementación para convivir con otras skills.

## Caso de uso

Un consultor le pide a Claude: "Analiza este documento y proponme mejoras". La Fase 1 detecta dos deficiencias: no se definió qué tipo de mejoras interesan (¿de fondo, de redacción, de estructura?) ni el formato del entregable. En lugar de adivinar, Claude presenta el diagnóstico y dos prompts mejorados listos para usar — uno enfocado en observaciones de fondo con severidad clasificada, otro en una reescritura comentada — cada uno con sus pros y contras. El consultor elige el primero, Claude ejecuta el análisis y, antes de entregarlo, la Fase 2 detecta que dos observaciones carecían de referencia a la sección exacta del documento; las corrige y entrega. El usuario nunca vio la Fase 2: solo recibió un análisis más preciso que el que habría salido en el primer intento.

## Versión

Sin versión formal declarada. Última actualización de la carpeta en el repositorio: 23 de agosto de 2026.
