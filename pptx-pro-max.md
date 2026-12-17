# pptx-pro-max

## Qué es

`pptx-pro-max` es un sistema de políticas y buenas prácticas para diseñar presentaciones PPTX de alto impacto, siempre editables en PowerPoint. No es una plantilla ni un motor de renderizado: es la capa de decisión que gobierna narrativa, contenido, sistema visual, elección de gráfico y elección de plantilla antes de tocar una lámina.

Se apoya en fuentes de autoridad reconocidas — Minto, Alley, Mayer, Duarte, Knaflic, Tufte, TED, WCAG — y en las prácticas de las consultoras para convertir cada solicitud de presentación en una serie de decisiones justificadas. Es autónoma: trae su propio motor (`pptxgenjs`) y su propio validador (`scripts/validate_deck.py`), y no depende de ninguna otra skill. También es agnóstica de marca — no aplica ninguna identidad corporativa por sí sola.

Cada pieza que produce esta skill es un `.pptx` 100% editable: texto real, formas y gráficos nativos que se pueden modificar en PowerPoint. Es la contraparte de [deck-studio](deck-studio), que en cambio empaqueta cada lámina como imagen para maximizar el impacto visual a costa de la edición posterior.

## Modo add-in (Claude para PowerPoint)

Dentro de PowerPoint el add-in no puede crear archivos, así que la skill aplica sus reglas directamente sobre la presentación abierta, sin motor ni render (y sin el validador, salvo que le adjuntes una copia del archivo): revisa releyendo cada lámina y te pide comprobar el resultado en vista de presentación. Respeta la plantilla del archivo y toca solo las láminas pedidas. Los requisitos de más abajo no aplican en este modo. En Claude Code, Cowork y Chat funciona igual que siempre.

## Beneficios y utilidad

- Evita el patrón "título + viñetas" por defecto: obliga a definir audiencia, propósito y canal antes de diseñar, y a que cada lámina cargue un título-afirmación con su "so what".
- Reduce el riesgo de decks que rompen PowerPoint (gráficos mal formados, colores hex inválidos, relaciones XML rotas) gracias a un validador propio que corre antes de entregar el archivo.
- Incorpora control de accesibilidad (contraste WCAG AA) y de integridad gráfica (ejes de barras desde cero, gráficos nativos y no como imagen) como reglas duras, no como sugerencias.
- Declara explícitamente qué mitos de diseño de presentaciones rechaza (regla 7×7, cifras de retención sin respaldo), evitando que el modelo los repita por costumbre.
- Al ser agnóstica de marca, se puede combinar con cualquier skill de identidad visual sin que ambas compitan por las mismas decisiones.

## Qué vas a encontrar aquí

- `SKILL.md` — el cerebro de la skill: principio rector, el flujo de 7 pasos (diagnóstico, narrativa, contenido, sistema visual, datos y gráficos, selección de plantilla, construcción y QA triple) y las reglas duras no negociables.
- `references/01-diagnostico-narrativa.md` — cómo diagnosticar audiencia, propósito y canal, y cómo construir el argumento con SCQA y títulos-afirmación antes de diseñar.
- `references/02-contenido-evidencia.md` — diseño de lámina basado en evidencia (assertion-evidence de Alley, principios de Mayer, carga cognitiva de Sweller), con límites numéricos de texto por lámina.
- `references/03-sistema-visual.md` — color (regla 60-30-10), tipografía, retícula de 12 columnas, contraste WCAG y antipatrones prohibidos.
- `references/04-datos-graficos.md` — selección de gráfico por intención comunicativa, jerarquía perceptual de Cleveland-McGill, declutter de Knaflic e integridad gráfica de Tufte.
- `references/05-catalogo-plantillas.md` — catálogo de plantillas de negocio editables, con criterio de "usar / no usar cuando" y el patrón `pptxgenjs` correspondiente a cada una.
- `references/06-proceso-qa.md` — el proceso de construcción y el triple control de calidad (comunicación, validador técnico, revisión visual renderizada).
- `references/07-motor-y-render.md` — detalle técnico del motor `pptxgenjs` y del render con LibreOffice y poppler para el QA visual.
- `references/08-modo-add-in.md` — qué se mantiene y qué cambia dentro de Claude para PowerPoint.
- `scripts/validate_deck.py` — el validador propio. Revisa en dos niveles: errores que rompen PowerPoint (XML mal formado, gráficos con ejes no declarados, colores hex inválidos, relaciones rotas, placeholders sin reemplazar) y advertencias de calidad (contraste WCAG, tamaños de fuente, tipografías inseguras, antipatrones visuales). Se ejecuta con `python3 scripts/validate_deck.py salida.pptx`, y con `--strict` trata las advertencias como errores.

## Caso de uso

Un usuario le pide a Claude: "Arma un deck ejecutivo de 8 láminas para presentar a la junta directiva los resultados del trimestre y la propuesta de presupuesto para el próximo año."

La skill se activa por el patrón de la solicitud (presentación ejecutiva ante una audiencia que decide) y sigue su flujo:

1. Diagnostica audiencia (junta directiva, decide sí/no sobre presupuesto), propósito (aprobación) y canal (se narra en vivo, así que la densidad de texto por lámina puede ser menor).
2. Construye la narrativa en texto antes de abrir el editor: define la Idea Gobernante, arma el arranque con SCQA y deriva 3–5 pilares MECE con su evidencia. Redacta el título-afirmación de cada lámina y corre el "test del deck fantasma" para confirmar que, leídos en secuencia, cuentan la historia completa.
3. Para cada lámina, decide el contenido (una idea, evidencia visual, sin bloques de texto que el orador leería en voz alta), elige la dirección visual del sistema (paleta, tipografía, retícula) y selecciona el tipo de gráfico según la intención comunicativa (por ejemplo, evolución trimestral con líneas, comparación de rubros con barras desde cero).
4. Recorre el catálogo de plantillas para asignar a cada lámina el layout que mejor resuelve su contenido, dejando una línea de justificación por lámina.
5. Construye el archivo con `pptxgenjs` generando gráficos nativos y editables, nunca imágenes pegadas.
6. Corre el QA triple: revisa la disciplina de "una idea por lámina", ejecuta el validador para detectar errores técnicos y advertencias de contraste, y renderiza el deck a imágenes para revisar overflow, solapes y alineación lámina por lámina.

El resultado es un archivo `.pptx` que la junta puede abrir en PowerPoint, editar texto o ajustar un gráfico sin depender de Claude para el retoque, y que ya pasó un control de calidad técnico y de accesibilidad antes de la entrega.

## Requisitos

- Node.js con la librería `pptxgenjs` (motor de generación del `.pptx`; se instala con `npm install pptxgenjs` si falta).
- Python 3 con `python-pptx` y `lxml` (usados por el validador; se instalan con `pip install python-pptx lxml` si faltan).
- LibreOffice (`soffice`) y poppler (`pdftoppm`) para el render a imágenes durante el QA visual.

Todas estas dependencias son de código abierto y, según el README de la skill, ya vienen incluidas en el entorno de Claude (Cowork, claude.ai, Claude Code).

## Versión

Sin versión formal declarada. Última actualización de la carpeta en el repositorio: 16 de diciembre de 2026.
