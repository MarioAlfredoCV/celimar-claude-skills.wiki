# web-to-print

## Qué es

`web-to-print` es una skill de Claude que convierte **cualquier página web en un artículo editorial limpio, entregado como PDF en tamaño carta**, con un **resumen editorial al inicio** (temática, puntos principales, síntesis y conclusión) y con tipografía **Bespoke Sans** cuando está disponible (si no, Inter). Funciona de tres maneras según el entorno: con la **extensión de Claude para Chrome** sobre la página que ya tienes abierta, en **Claude Chat** (descarga la URL, la limpia y genera el PDF con WeasyPrint) y en **Claude Code local** (genera el PDF con el Chromium de Playwright).

## Por qué esta skill

Imprimir o guardar como PDF una página web arrastra todo lo que no es el artículo: menús, anuncios, banners de cookies, bloques de «te puede interesar», biografías de autor y botones de redes. El resultado casi nunca es presentable. Esta skill trata la página como **material editorial** y no como pantalla: conserva el contenido, descarta la interfaz y cuida la composición de la página impresa, con el listón de un lector crítico y perfeccionista.

## Beneficios y utilidad

- **Contenido, no interfaz.** Extrae solo la parte editorial (título, subtítulo, autor, fecha, cuerpo, imágenes y tablas relevantes) y elimina el resto con una limpieza por capas.
- **Resumen al inicio.** Cada PDF abre con un bloque diferenciado: temática en una línea, 4–8 puntos principales, síntesis de 100–150 palabras y conclusión. Sirve para decidir en segundos si vale la pena leerlo.
- **Composición cuidada.** Prevención de huérfanos: títulos sin texto detrás, imágenes sin su pie, párrafos que empiezan con una sola línea y cajas con fondo que se empujan enteras a la página siguiente dejando un hueco en blanco.
- **Imágenes incrustadas** antes de la limpieza por clases, para que no se pierdan al depurar el HTML.
- **Tamaño carta, siempre**, con la misma tipografía y el mismo formato en todos los documentos.

## Cómo se usa, paso a paso

1. **Pides la conversión** con una URL («convierte esta página a PDF», «versión imprimible de este artículo»), o con la página abierta si usas la extensión de Chrome.
2. **La skill detecta el entorno:** extensión de Chrome, Chat o Claude Code local.
3. **Extrae y limpia el contenido** (descarga y análisis en Chat y Claude Code; lectura de la página activa con la extensión de Chrome).
4. **Redacta el resumen editorial** a partir del texto limpio.
5. **Construye un HTML intermedio** con la tipografía incrustada, el reseteo de CSS sobre el contenido, `@page` en tamaño carta, el bloque del resumen y el pie con URL, autor y fecha.
6. **Genera el PDF:** WeasyPrint en Chat; Chromium (Playwright) en Claude Code local; en la extensión de Chrome, la impresión de la propia página con un fallback si falla.
7. **Entrega el PDF** y avisa si alguna imagen no se pudo descargar.

## Qué vas a encontrar aquí

Un único `SKILL.md`, sin scripts propios. Reutiliza dos cosas que ya tengas en el entorno:

- **La skill de fuentes de marca** (`font-celimar-brand`), si existe, para la tipografía Bespoke Sans; si no existe, usa **Inter** y lo avisa.
- **El Chromium de Playwright** que instalan `deck-studio` o `infographic-studio` de esta misma colección, cuando se usa en Claude Code local.

Incluye también los criterios editoriales de calidad (huérfanos, cajas que miden más de una página, detección de contenido editorial puro, limpieza de imágenes), el formato visual del PDF, qué eliminar y los fallbacks por si algo falla.

## Caso de uso

Una consultora quiere archivar un artículo largo de una revista especializada para citarlo en una propuesta. Abre la página, pide a Claude «guarda este artículo en PDF limpio» y la skill lo entrega en una sola pasada: sin menús ni anuncios, con un resumen editorial de media página al comienzo, las dos figuras del artículo con sus pies bien pegados y una caja de «puntos clave» que cabe completa en una página. El PDF queda listo para adjuntarlo o imprimirlo, sin retoques.

## Versión

Sin versión formal declarada. Incluida en esta colección el 30 de septiembre de 2026, con un contexto específico para Claude Code local en Windows (render con Chromium, probado el mismo día).
