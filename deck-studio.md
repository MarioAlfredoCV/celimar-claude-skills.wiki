# deck-studio

## Qué es

`deck-studio` es una skill de Claude que genera presentaciones de máximo impacto visual. Compone cada lámina como una página HTML de 1600×900 px, la renderiza con Chromium headless a un PNG de alta resolución y la empaqueta como imagen a pantalla completa dentro de un archivo `.pptx`. Al aceptarse el resultado, también exporta a PDF uniendo esos mismos PNG sin recompresión.

El `.pptx` resultante no es editable en PowerPoint, porque cada lámina es una imagen fija. Es un trade-off deliberado: se cambia la editabilidad por control total de tipografía, color, composición y detalle, algo que los gráficos nativos de PowerPoint no ofrecen. Es la contraparte de [pptx-pro-max](pptx-pro-max), que sí produce presentaciones editables; conviene revisar esa página si el objetivo es poder ajustar textos y cifras después, ya en PowerPoint.

## Beneficios y utilidad

- Está pensada para cuando el impacto visual pesa más que la edición posterior: pitch de inversión, keynote, portada o cierre de escenario, deck de marca.
- Incluye ocho estilos visuales propios, no plantillas genéricas, con calibración explícita para evitar los clichés típicos del "diseño hecho por IA" (fondo crema con serif y acento terracota, negro con verde ácido, o estilo periódico de filetes finos).
- Mantiene el mismo rigor de contenido que una buena presentación: una idea por lámina, títulos que afirman su conclusión en vez de solo nombrar el tema, y texto mínimo bajo el principio de "glance media" (una idea captable en unos tres segundos).
- Decide con criterio si una lámina se resuelve por código (HTML/CSS/SVG, la opción por defecto) o con una imagen. Como Claude no genera imágenes, deja placeholders con el prompt sugerido para que el usuario las reemplace, y el deck queda completo de todas formas.
- Es autónoma, no depende de otra skill, y es agnóstica de marca: para vestir el deck con la identidad de una empresa se combina con una skill de marca aparte.

## Qué vas a encontrar aquí

- `SKILL.md` — el flujo completo en ocho pasos, desde confirmar que el formato no editable es aceptable hasta la entrega y el QA, además de las reglas duras del sistema (lienzo 1600×900, zona segura, contraste WCAG AA, un solo elemento signature por lámina).
- `README.md` — presentación breve de la skill para quien la vaya a instalar, con requisitos e instrucciones de uso.
- `references/01-contenido-y-voz.md` — cómo fijar el argumento en texto antes de diseñar: Idea Gobernante, una idea por lámina, títulos que afirman, y los límites de texto por lámina.
- `references/02-galeria-estilos.md` — los ocho estilos propios (Nocturno Botánico, Suizo Saturado, Riso Duotono, Monolito, Blueprint Técnico, Papel Humanista, Aurora y Editorial de Alto Contraste), cada uno con su paleta, tipografía y elemento signature.
- `references/03-layout-y-plantillas.md` — el contrato del lienzo (1600×900, zona segura, retícula de 12 columnas) y los arquetipos de lámina disponibles: portada, afirmación, dato-héroe, comparación, cita, proceso, entre otros.
- `references/04-decision-imagenes.md` — el criterio para elegir código o imagen por lámina, y las tres vías para resolver imágenes: fotos aportadas por el usuario, placeholder con prompt sugerido, o un adaptador de generador si hay uno disponible en la sesión.
- `references/05-motor-y-render.md` — cómo correr el motor, la lógica de detección del Chromium instalado en el entorno, y el manejo de fuentes vía Google Fonts o incrustadas para render offline.
- `references/06-proceso-qa.md` — el proceso de principio a fin, el checklist de QA visual y el QA técnico del paquete antes de entregar.
- `assets/slide-frame.css` — el CSS que fija el contrato de 1600×900 y la zona segura; cada estilo carga primero este archivo y luego su propio bloque de estilo.
- `scripts/render_deck.mjs` — el motor que convierte las láminas HTML en PNG con Playwright y Chromium, y las empaqueta en el `.pptx`.
- `scripts/export_pdf.py` — une los PNG en un PDF único sin recompresión, para la entrega final tras la aceptación del usuario.
- `scripts/check_deck.py` — QA automático del `.pptx` generado; confirma que abre, que cada lámina lleva su imagen a sangre, y que el número de láminas coincide con el de PNG renderizados.

## Caso de uso

Un usuario necesita presentar un pitch de inversión ante un comité que decide en una sola reunión, y no habrá edición posterior del archivo. Pide a Claude una keynote de alto impacto sobre su startup de logística.

La skill se activa por las palabras clave de la solicitud y arranca el flujo. Primero confirma que un resultado no editable es aceptable para este caso. Después fija el contenido en texto siguiendo el arco propio de un pitch (gancho, solución, mercado, producto, tracción, modelo, equipo, el "ask"), con títulos que afirman y texto mínimo por lámina. Elige un estilo de la galería que sirva al tema — por ejemplo Blueprint Técnico si el producto es de ingeniería — y asigna un arquetipo a cada lámina: dato-héroe para la cifra de mercado, comparación para el antes y después, proceso para el roadmap.

Con cada lámina resuelta como un archivo HTML numerado (`01.html`, `02.html`, y así sucesivamente) que carga `slide-frame.css` y el bloque de estilo elegido, corre `node scripts/render_deck.mjs --in slides --out deck.pptx`. El motor renderiza cada HTML con Chromium headless a un PNG de alta resolución y arma el `.pptx` de imágenes. Revisa cada PNG contra la lista de QA (zona segura, contraste, jerarquía, ningún cliché de IA colado) y corre `check_deck.py` para validar el paquete. Entrega el `.pptx` dejando claro que no es editable; cuando el usuario lo aprueba, genera el PDF con `export_pdf.py` para distribución.

## Requisitos

- Node.js con los paquetes `pptxgenjs` y `playwright` (`npm install pptxgenjs playwright`).
- Un navegador Chromium para Playwright: el motor lo detecta en el entorno, o se instala con `npx playwright install chromium` (unos 150 MB, una sola vez).
- Python 3 con `img2pdf` (o `Pillow` como respaldo) para la exportación a PDF, y `python-pptx` para el QA del paquete (`pip install img2pdf python-pptx`).
- Conexión a red durante el render si las láminas cargan Google Fonts por `<link>`; en su defecto, fuentes web-safe o incrustadas como `@font-face` con `data:` URI para un render completamente offline.

## Versión

Sin versión formal declarada. Última actualización de la carpeta en el repositorio: 26 de agosto de 2026.
