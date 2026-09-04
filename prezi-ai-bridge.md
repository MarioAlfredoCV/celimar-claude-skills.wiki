# prezi-ai-bridge

## Qué es

`prezi-ai-bridge` es una skill de Claude que arma el puente entre una conversación con Claude y Prezi AI, el generador de presentaciones con inteligencia artificial de Prezi. A partir de material en bruto (notas, texto pegado, archivos adjuntos), Claude entrega **un único documento** con dos piezas dentro: una instrucción optimizada para Prezi AI (el "prompt"), y el contenido en limpio del que Prezi debe partir. El usuario pega ese documento en un Word nuevo, lo sube a Prezi AI, y Prezi genera el outline y el diseño.

## Por qué esta skill — y no un conector

Antes de construirla se investigó a fondo si existía una forma más directa de conectar Claude con Prezi. El resultado, verificado en agosto y septiembre de 2026:

- **No existe un MCP** (Model Context Protocol) oficial ni de terceros para Prezi.
- **No existe una API pública de creación de contenido.** La única API real que publica Prezi (Prezi Player API) sirve para reproducir o incrustar un prezi que ya fue creado y publicado — no para generarlo.
- **No hay integración nativa en Zapier, Make ni n8n.** Ninguna de las tres plataformas tiene conector, nodo o app para Prezi.
- **No hay partnership entre Anthropic y Prezi.** Prezi AI está construido sobre modelos de OpenAI, según su propia documentación.

Con ese panorama, el único canal real para influir en lo que Prezi AI genera son dos insumos, y solo esos dos: **qué archivo se sube** y **qué texto se escribe en el cuadro editable que Prezi muestra después de extraer ese archivo, justo antes de pulsar "Generar"**. No hay un tercer canal — ni parámetros, ni campos de formulario, ni nada estructurado. Esta skill existe para explotar esos dos insumos al máximo posible: el documento entregado no es solo el contenido de la futura presentación, lleva también, en su primer párrafo, la instrucción que Prezi va a leer como si el usuario la hubiera escrito a mano en ese cuadro.

Esto es un control parcial, no equivalente a una integración real — Prezi AI sigue decidiendo diseño, imágenes y buena parte del criterio editorial por su cuenta, y ninguna instrucción de texto lo cambia del todo. Pero es el máximo control disponible dado lo que existe hoy.

### Qué significa "optimizado" aquí

No es una palabra de marketing. La estructura del prompt que arma la skill se sometió a **tres rondas de prueba real**, subiendo el mismo contenido a Prezi AI y variando la redacción de la instrucción entre ronda y ronda, para comparar resultados concretos: cuántos de los títulos pedidos se conservaron tal cual, si las cifras críticas se mantuvieron exactas o Prezi las generalizó o las recalculó por su cuenta, si el número de láminas generado coincidió con lo pedido, y qué tipo de imágenes eligió Prezi para cada lámina. La skill conserva la fórmula de prompt que dio los mejores resultados medidos en esas pruebas — no una redacción teórica de cómo "debería" funcionar. La sección de hallazgos del `SKILL.md` deja registro de qué falló en cada ronda y qué instrucción concreta lo corrigió.

## Beneficios y utilidad

- Convierte material disperso (notas, transcripciones, documentos con formato) en el único formato que Prezi AI puede aprovechar bien: texto limpio y jerarquizado, sin diseño que se vaya a perder.
- Redacta el prompt siguiendo una fórmula validada empíricamente, no solo la guía oficial de Prezi: título y secciones, pero también instrucciones puntuales que corrigen fallas reales observadas (títulos que Prezi aplana en etiquetas genéricas, cifras que generaliza o recalcula, cantidad de láminas que no coincide con lo pedido, e imágenes que puede elegir sin criterio de pertinencia o seguridad).
- Documenta límites duros de Prezi AI (170.000 caracteres por archivo, extracción de solo texto sin imágenes propias, comportamiento real del flujo de subida) para que el usuario no los descubra por prueba y error.
- Incluye una nota de estilo visual opcional (paleta y tipografía, en lenguaje descriptivo) para cuando la presentación debe alinearse a una identidad de marca — siempre bajo confirmación explícita del usuario, nunca asumida.

## Cómo se usa, paso a paso

1. **El usuario entrega el material en bruto** a Claude: texto pegado, notas, o uno o varios archivos adjuntos, y el tema/objetivo de la presentación.
2. **Claude organiza el contenido** en un título y secciones con encabezados claros, sin diseño ni imágenes incrustadas, respetando el límite de 170.000 caracteres de Prezi AI.
3. **Claude redacta el prompt** con la fórmula validada: tema, audiencia y tono; cantidad de láminas como referencia aproximada (nunca un número estricto); los títulos de cada lámina citados exactos, con instrucción explícita de no convertirlos en etiquetas genéricas; las cifras y datos verdaderamente críticos citados tal cual dentro del propio prompt (no basta con que estén en el documento); una instrucción de imágenes en dos partes (preferir ilustración sobre fotografía, y si hay fotografía, que sea genérica, sin banderas, monumentos, personas o símbolos reconocibles, y acorde al país o cultura real de la presentación); y una instrucción de fidelidad a los datos del texto adjunto.
4. **Claude entrega un único documento** (.docx): el prompt completo como primer párrafo, envuelto entre `<<` y `>>`, seguido de un párrafo en blanco y del contenido normal.
5. **El usuario abre un documento Word nuevo** (creado y guardado desde su propio Word — este paso no es opcional, ver más abajo) y pega ahí todo el contenido del documento que le dio Claude.
6. **El usuario sube ese Word nuevo a Prezi AI**, eligiendo la opción de crear una presentación "a partir de un archivo".
7. **Prezi extrae el texto del documento y lo muestra editable**, antes de generar nada. El usuario verifica que el bloque `<<...>>` quedó como las primeras líneas de ese texto.
8. **El usuario pulsa "Generar".** Prezi arma el outline y el diseño con ese texto como única entrada.
9. **El usuario revisa el resultado** antes de darlo por bueno: qué títulos, cifras y cantidad de láminas quedaron, y qué imágenes eligió Prezi.
10. **El usuario ajusta a mano en el editor de Prezi** lo que haga falta — logo, colores y tipografía de marca exactos (Prezi no los reproduce con fidelidad desde una nota de texto), y cualquier imagen que no convenza.

### Por qué el paso 5 no es opcional

En pruebas reales, Prezi rechazó — con el error genérico "el tipo de archivo no es compatible" — todo documento `.docx` generado por software (se probó con dos librerías distintas de generación de Word, con y sin correcciones manuales de su estructura interna). En cambio, todo documento con el mismo contenido guardado por una instancia real de Microsoft Word fue aceptado sin excepción. Por eso la skill nunca entrega un archivo pensado para subirse directo: entrega el contenido para que el propio Word del usuario lo guarde primero.

## Qué vas a encontrar aquí

Un único `SKILL.md`. A diferencia de las skills de presentaciones de esta misma colección (`pptx-pro-max`, `deck-studio`), no necesita motor de render, librerías ni referencias externas: reutiliza la skill `docx` ya existente en el mismo entorno para generar el documento entregable, y su valor está en la fórmula de prompt y en el conocimiento de las limitaciones reales de Prezi AI, no en código propio.

## Caso de uso

Un equipo consultor necesita convertir sus notas de una propuesta técnica —diagnóstico, metodología, equipo y cronograma— en una presentación para un comité evaluador, y decide usar Prezi AI para tenerla lista rápido.

Pega las notas en el chat y pide a Claude el puente con Prezi. La skill organiza el contenido en cuatro secciones con encabezados claros y redacta el prompt: pide una presentación de alrededor de ocho láminas (como referencia, no como límite), cita los cuatro títulos exactos ("Diagnóstico", "Metodología", "Equipo", "Cronograma") para que Prezi no los convierta en etiquetas genéricas, repite dentro del prompt las dos o tres cifras más importantes del cronograma para que no se pierdan ni se generalicen, pide ilustraciones o imágenes genéricas y acordes al contexto del proyecto en vez de fotos de stock sin criterio, y cierra con la instrucción de basarse estrictamente en los datos del texto adjunto. Todo esto queda en un único documento, con el prompt entre `<<>>` al inicio.

El usuario pega ese contenido en un Word nuevo, lo guarda, y lo sube a Prezi AI. Cuando Prezi muestra el texto extraído, confirma que la instrucción quedó al inicio y genera la presentación. Revisa que los cuatro títulos y las cifras clave se mantuvieron, y ajusta a mano el logo y los colores de marca en el editor de Prezi antes de presentarla.

## Versión

Sin versión formal declarada. Construida y sometida a tres rondas de prueba real (subida de archivos, redacción y ajuste del prompt, revisión del resultado generado por Prezi) el 3 de septiembre de 2026.
