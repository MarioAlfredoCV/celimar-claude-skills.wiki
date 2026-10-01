# contexto-pro-max-proyecto

## Qué es

`contexto-pro-max-proyecto` es una skill de **ingeniería de contexto** para carpetas de trabajo en **Claude Code, en local**. Monta y mantiene dos artefactos que trabajan juntos para que Claude tenga el contexto completo de tu carpeta **sin gastar tokens leyéndola toda** en cada conversación:

- **La memoria** (`<memoria>.md`, en la raíz de la carpeta) — la **fuente de verdad**. Guarda el conocimiento redactado de forma **autosuficiente** (se entiende y se responde sin abrir ningún otro archivo) y con cada sección clasificada `Crítico` o `Normal`.
- **El MAPA** (`<mapa>.md`) — la **capa de enrutamiento**, derivada de la memoria. Es un **índice** de las secciones, un **sub-índice** de las secciones gigantes y un **grafo dirigido** de relaciones. Se usa para **ubicar el tema y saltar a la sección**; nunca se lee la memoria completa.

El orden nunca cambia: la memoria es la fuente de verdad y el MAPA se **regenera después** de ella.

El problema que resuelve es concreto. Una memoria útil crece, y una memoria grande que Claude lee entera en cada conversación se vuelve cara en tokens; pero leer solo un pedazo al azar arriesga perder contexto. El MAPA rompe ese dilema: deja que Claude **localice** la sección correcta y lea **solo esa**, con el contexto completo disponible por si hace falta bajar más. En una memoria real de unos 95,000 tokens, cada consulta terminó leyendo entre el 7% y el 25% del archivo.

> **Actualización del 30 de septiembre de 2026.** La skill pasó de Cowork a **Claude Code local**: el disparador de arranque ahora va en el `CLAUDE.md` de la carpeta (ya no se pega en un proyecto de Cowork), se respalda la versión anterior antes de editar, se escribe con fin de línea LF y el respaldo en GitHub es opcional y verificado por hash.

## Cómo funciona por dentro

La potencia viene de que Claude tiene **herramientas de archivo y `Grep`**: puede saltar a una sección por su título y leer solo ese bloque. La skill orquesta cinco piezas:

- **La memoria** `.md` — el conocimiento. Cada sección abre con su clasificación (`Crítico`/`Normal`) y su sustancia, y cierra con una cola breve «Dónde vive» que apunta a los archivos de origen. Los encabezados quedan **limpios**, porque son las anclas por las que se salta.
- **El MAPA** `.md` — el índice (una entrada por sección, con palabras clave, el **título exacto** para saltar por `Grep` y la marca `Crítico`/`Normal`), el sub-índice de las secciones gigantes partidas con `####`, y el grafo dirigido (qué leer **antes** —insumos aguas arriba— y qué revisar **después** —impactos aguas abajo—).
- **El `CLAUDE.md` de la carpeta** — el disparador. Le dice a Claude que, al iniciar cada conversación, ubique primero el tema en el MAPA y enrute. Sin ese bloque el sistema no se activa; por eso la skill lo crea o lo agrega sin pisar lo que ya tengas.
- **`Grep`** — el mecanismo de salto. Se enruta por el **título del encabezado**, nunca por número de línea (los números cambian con cada edición; los títulos son estables).
- **La memoria automática de Claude** — capa de apoyo, que se carga sola. Sirve para consultas de estado, pero nunca es la respuesta única en algo no trivial.

El circuito de cada conversación es corto: Claude consulta el MAPA para ubicar la sección (no necesita leerlo como si fuera la memoria), contrasta la solicitud contra el índice y contra el grafo, y **desciende al nivel más barato que baste** —la sección por su título; si es gigante, solo el sub-bloque `####`; si no alcanza, abre el archivo real de la carpeta; si falta información, pregunta—. Ante un conflicto o un dato con fecha sensible, prevalece lo marcado **vigente** en la memoria y el archivo real.

La sinergia es el punto: una memoria sin MAPA obliga a leerla entera o a adivinar; un MAPA sin una memoria bien redactada es un índice que apunta a nada. Y lo que hace que funcione es la **disciplina** que impone la skill: autosuficiencia (sustancia, no punteros «ver tal archivo»), encabezados limpios, la clasificación `Crítico`/`Normal`, y partir las secciones gigantes con `####` —por script, sin tocar la prosa, verificando que el texto queda idéntico— para que una sola sección enorme no ponga techo al ahorro.

## El ahorro, medido

Sobre una memoria real que el entorno cifró en **95,138 tokens**, se corrieron consultas de prueba enrutadas por el MAPA. Cada una leyó el MAPA de arranque más solo las secciones que el índice y el grafo hacían abrir:

| Tipo de consulta | Leído vs. memoria completa | Ahorro |
|---|---|---|
| Puntual, una sección | ~13% | **~87%** |
| Puntual sobre una sección **gigante**, sin sub-índice | ~18% | ~82% |
| La misma, con la gigante **sub-indexada** con `####` | ~7% | **~93%** |
| Con propagación por el grafo (varias secciones) | ~25% | ~75% |

La banda declarada es **del orden de 80–93% de tokens por consulta** frente a leer la memoria completa. Dos matices honestos:

- **Las secciones gigantes ponen techo.** Sin sub-índice, una consulta que cae en la sección más grande topa cerca del 82%; al partirla con `####` y leer solo el sub-bloque pertinente, sube a ~93%.
- **El grafo cuesta ahorro, y lo vale.** En consultas de cambio, seguir el grafo lee más contexto (baja a ~72–75%), a cambio de avisar qué **otras** secciones toca la decisión. En consultas de solo lectura, el grafo ni se dispara.

Estas cifras se midieron cuando el sistema corría en Cowork; el mecanismo es el mismo en Claude Code, que también dispone de `Grep` para lecturas parciales reales.

## Beneficios y utilidad

- **Contexto completo a una fracción del costo.** La memoria puede crecer todo lo que la carpeta exija sin que cada conversación pague por leerla entera.
- **Enrutamiento determinista y completo.** Tú decides qué se guarda y cómo se enruta, por título de sección; nada esencial se descarta en silencio.
- **Una sola fuente de verdad, autosuficiente.** La memoria responde por sí sola, sin depender de abrir los archivos de origen.
- **Conciencia de impacto.** El grafo hace que una consulta de cambio muestre qué otras secciones conviene revisar antes de mover algo.
- **Seguro por diseño.** La carpeta privada configurada se excluye por completo; no se transcriben secretos ni documentos de identidad.

## Respaldo en GitHub y proyecto gemelo en Chat (opcional)

No forma parte de la skill base, pero se puede activar con el campo `github` del config.

- **Respaldo versionado.** Un **repositorio privado** guarda la memoria y el MAPA. La skill clona, copia, hace commit y push, verifica por hash que lo subido coincide con lo local y borra el clon temporal (el token queda en su `.git/config`).
- **Proyecto gemelo en Chat.** Si quieres consultar el contexto desde el móvil, crea un proyecto con el mismo nombre en **Claude Chat**, carga ahí la memoria y el MAPA como base de conocimiento y pega la regla de arranque (leer el MAPA primero, ubicar la sección por su título y consultar solo ese bloque de la memoria ya cargada). Como **Chat no alcanza tu carpeta local**, la memoria autosuficiente es la que responde por sí sola; para el detalle fino de un documento, vuelves a Claude Code. En Chat no hay `Grep`: el MAPA dirige la atención y la recuperación, no una lectura parcial mecánica.
- **Mantén el circuito:** cada vez que actualizas la memoria en local, la skill la resube y recargas la base de conocimiento del gemelo.

## Seguridad: la llave de acceso

Si vas a subir a GitHub, aparece una llave de acceso (un token), y hay que tratarla con cuidado.

- **Dónde guardarla:** en la carpeta que declaras como `carpeta_privada` en el config (por ejemplo `ST/`). Esa carpeta queda **excluida por completo**: la skill no la escanea, no la nombra y no la mapea, así que el token nunca entra en la memoria ni en el MAPA.
- **Nunca la compartas en la conversación.** Pegar el token como texto en el chat lo hace viajar a servidores de terceros. Que Claude la lea de un archivo local en el momento del envío, sin imprimirla, es distinto: la llave no viaja a la conversación.
- **Mínimo privilegio:** un PAT fine-grained con permiso `Contents: Read and write` sobre **ese único repo**, y un repo **privado**, sin excepción.

## Contraste con la memoria automática nativa de Claude

Claude mantiene por su cuenta una **memoria automática**. Es útil y esta propuesta **no la reemplaza**: ambas buscan continuidad sin repetir el contexto. Difieren en que el sistema MAPA + memoria lo controlas tú (qué se guarda, cómo se estructura y cómo se enruta), está redactado para responder solo y enrutar por título, y viaja a un gemelo en Chat; la automática decide por su cuenta qué recordar y es un resumen, no una fuente de verdad estructurada. Son **complementarias**: el diseño mantiene ambas.

## Qué vas a encontrar aquí

- `SKILL.md` — el flujo completo: compuerta de ambiente (Claude Code local), lectura del config, modo **crear** o **actualizar** (comparar y reconciliar, con respaldo previo), reglas de autosuficiencia y clasificación, estructura de espejo de carpetas, regeneración del MAPA con verificación de anclas, bloque de arranque en `CLAUDE.md` y respaldo opcional en GitHub.
- `references/config.md` — el esquema del archivo `contexto-pro-max.config.md` (proyecto, memoria, MAPA, fuentes, carpeta privada, GitHub y memoria automática) y las preguntas de la primera corrida.
- `references/claude-md.md` — el bloque de arranque para el `CLAUDE.md` de la carpeta.
- `references/formato-mapa.md` — la estructura exacta del MAPA: índice, sub-índice de gigantes y grafo dirigido, con sus reglas.
- `references/tecnicas.md` — cómo desagregar una sección gigante con `####` verificando que el texto queda idéntico, cómo verificar las anclas del MAPA, cómo extraer contenido por tipo de archivo y las particularidades de Windows (fin de línea LF, sin `pandoc` por defecto).

## Caso de uso

Alguien lleva un proyecto cuya carpeta ya tiene decenas de documentos. Pide «monta la memoria y el MAPA de esta carpeta». La skill pregunta lo mínimo, escanea las fuentes, arma la **memoria** con una sección por tema —cada una con su clasificación y su sustancia dentro— y luego el **MAPA** con el índice y el grafo. Al cerrar, deja el bloque de arranque en el `CLAUDE.md` de la carpeta.

Semanas después la memoria ha crecido. Una pregunta que antes habría obligado a leer todo el expediente —«¿cómo quedó el acuerdo con ese proveedor?»— ahora cuesta ubicar una sección: la respuesta llega con el 90% menos de tokens. Cuando plantea un cambio de fondo, el grafo le avisa qué otras secciones toca antes de moverlo. Y cuando la carpeta cambia, repite el pedido: la skill respalda lo anterior, actualiza en sitio y regenera el MAPA.

## Versión

Actualizada el 30 de septiembre de 2026 para Claude Code local (la versión anterior, del 28 de agosto de 2026, estaba pensada para Cowork).
