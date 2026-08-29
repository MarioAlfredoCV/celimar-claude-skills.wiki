# infographic-studio

## Qué es

`infographic-studio` es una skill de Claude que genera infografías de **una sola pieza**. Compone la infografía como un lienzo HTML de ancho fijo (1200 px) y alto libre, la renderiza con Chromium headless y captura el contenido completo con un screenshot `fullPage` — sin recortar, por larga que sea la pieza, y sin necesidad de medir el alto a mano. El resultado es un PNG de alta resolución; al aceptarse, también exporta a PDF de una sola página con `img2pdf` (sin pérdida).

Es la hermana de [deck-studio](deck-studio) y comparte su técnica de render HTML→imagen, pero resuelve un problema distinto. deck-studio compone **varias láminas** de tamaño fijo 1600×900 para una presentación; infographic-studio compone **una pieza continua** de alto variable — un resumen visual, un one-pager, una pieza de datos para redes — donde el lector se detiene un rato, no glancea lámina por lámina. El lienzo fijo de deck-studio (1600×900, también hard-codeado en su motor de render y su empaquetado a `.pptx`) no sirve para esto: por eso nació una skill nueva en vez de forzar un modo dentro de deck-studio.

## Beneficios y utilidad

- Pensada para comunicar **datos e información concreta** — cifras con fuente, un proceso, una comparación, una línea de tiempo, una guía — no piezas abstractas ni presentaciones de varias láminas. Para eso último existen `deck-studio` y `pptx-pro-max`; para arte abstracto sin datos, `canvas-design`.
- Reutiliza los **ocho estilos visuales propios** de `deck-studio` (Nocturno Botánico, Suizo Saturado, Riso Duotono, Monolito, Blueprint Técnico, Papel Humanista, Aurora, Editorial de Alto Contraste) y la misma calibración anti-cliché de IA.
- Regla dura propia, sin excepción: **todo dato numérico lleva su fuente citada**. Sin ella, la pieza pierde credibilidad y es indistinguible de una inventada.
- Decide con el mismo criterio que deck-studio si una sección se resuelve por código (HTML/CSS/SVG, la opción por defecto) o con una imagen, con placeholders y prompts sugeridos cuando conviene una foto y no hay generador disponible.
- Es autónoma, no depende de otra skill (ni de deck-studio, aunque comparta la técnica de render), y es agnóstica de marca.

## Qué vas a encontrar aquí

- `SKILL.md` — el flujo completo en ocho pasos, desde confirmar que el formato (una sola pieza) es el correcto hasta la entrega y el QA, con las reglas duras del sistema (ancho fijo 1200 px, alto libre, fuente en cada dato, contraste WCAG AA).
- `README.md` — presentación breve para quien vaya a instalar la skill, con requisitos e instrucciones de uso.
- `references/01-contenido-y-narrativa.md` — Idea Gobernante, una idea por sección, titulares que afirman, la disciplina de fuentes, y los arcos habituales (estado de un tema en cifras, proceso, comparativa, guía rápida, línea de tiempo).
- `references/02-galeria-estilos.md` — los ocho estilos propios, reutilizados de deck-studio con la misma paleta, tipografía y elemento signature de cada uno.
- `references/03-secciones-y-plantillas.md` — el contrato del lienzo (1200 px de ancho, alto libre, zona segura) y los tipos de sección disponibles: encabezado, bloque de dato, comparación, línea de tiempo, lista con íconos, gráfico, mapa o diagrama, cita, pie de fuentes.
- `references/04-decision-imagenes.md` — el criterio para elegir código o imagen por sección, y las tres vías para resolver imágenes.
- `references/05-motor-y-render.md` — cómo correr el motor, la detección del Chromium instalado, el manejo de fuentes, y la reparación automática de bibliotecas de sistema faltantes (ver más abajo).
- `references/06-proceso-qa.md` — el proceso de principio a fin, el checklist de QA visual y el QA técnico antes de entregar.
- `assets/canvas-frame.css` — el CSS que fija el ancho de 1200 px y la zona segura, dejando el alto libre a propósito.
- `scripts/ensure_engine.mjs` — prepara el motor solo (Node, Chromium, Python) cuando la skill corre en Claude Code, en la máquina del usuario.
- `scripts/render_infographic.mjs` — el motor que convierte el HTML en PNG con Playwright y Chromium, capturando el alto real del contenido.
- `scripts/export_pdf.py` — convierte el PNG en un PDF de una página, sin pérdida, con `img2pdf`.
- `scripts/check_infographic.py` — QA técnico del PNG (y del PDF si ya existe): valida dimensiones sin depender de ninguna librería externa, leyendo directamente el header del PNG.

## Caso de uso

Un usuario quiere resumir en una sola imagen el estado de un indicador con varias cifras de respaldo, para compartir en redes o adjuntar a un informe. Pide a Claude una infografía sobre el tema.

La skill se activa y confirma que el encargo es una pieza única (no una presentación de varias láminas). Fija el contenido en texto: una Idea Gobernante, una sección por cada bloque de información, titulares que afirman su conclusión, y — de forma no negociable — la fuente de cada cifra que se vaya a mostrar. Elige un estilo de la galería que sirva al tema, por ejemplo Blueprint Técnico si el contenido es de datos técnicos, y decide el tipo de sección para cada parte: un encabezado con la cifra más impactante, un bloque de tres a seis datos relacionados en grid, quizás una línea de tiempo si hay un proceso de por medio, y un pie que consolida todas las fuentes citadas.

Con la pieza completa como un único `infografia.html` que carga `canvas-frame.css` y el bloque de estilo elegido, corre `node scripts/render_infographic.mjs --in infografia.html --out infografia.png`. El motor renderiza con Chromium headless y captura el contenido completo con `fullPage`, sin que haga falta medir ni fijar el alto a mano. Revisa el PNG completo contra la lista de QA visual y corre `check_infographic.py` para validar dimensiones. Entrega el PNG y pide revisión; cuando el usuario lo aprueba, genera el PDF de una página con `export_pdf.py`.

## Requisitos

El motor viene precargado en Cowork y en Chat — o al menos así fue diseñado; en la práctica, al construir y probar esta skill de verdad, Cowork resultó no tener el motor precargado para una skill recién instalada (sin `node_modules` ya poblado de antes), así que el Paso 0 tuvo que ejecutar la instalación completa igual que en Claude Code local. Ahí está el hallazgo importante:

Un Chromium recién descargado por Playwright (versión ya correcta, sin desajuste) puede seguir sin lanzar porque falta una **biblioteca del sistema** — confirmado en pruebas reales: faltaba `libXdamage.so.1` en el sandbox de desarrollo, y el entorno no tenía privilegios de root para instalarla del modo normal (`apt-get install`). `scripts/ensure_engine.mjs` lo detecta y lo repara **sin root**: `apt-get download <paquete>` descarga el `.deb` sin instalarlo (esto sí funciona sin privilegios), `dpkg-deb -x` lo extrae, y la biblioteca queda vinculada localmente en `.local-libs/` dentro de la propia carpeta de la skill — sin tocar el sistema. `render_infographic.mjs` la usa vía `LD_LIBRARY_PATH` al lanzar Chromium.

Preparación completa, todas de uso libre (a diferencia de deck-studio, sin `pptxgenjs` ni `python-pptx` — aquí no hay `.pptx`):

- Node.js con `playwright`, instalado en el `node_modules` de la propia carpeta de la skill.
- Un navegador Chromium para Playwright, con la reparación de bibliotecas de sistema descrita arriba si hace falta.
- Python 3 con `img2pdf` para el PDF.

Conexión a red durante el render si la pieza carga Google Fonts por `<link>`; en su defecto, fuentes web-safe o incrustadas como `@font-face` con `data:` URI para un render completamente offline.

## Versión

Sin versión formal declarada. Creada y probada de verdad (instalación, reparación de dependencias, render de una infografía de cinco secciones, QA técnico y exportación a PDF, todo con una ejecución real) el 28 de agosto de 2026.
