# contexto-pro-max-proyecto

## Qué es

`contexto-pro-max-proyecto` es una skill de **ingeniería de contexto** para proyectos de Claude en **Cowork** o **Claude Code**. Monta y mantiene dos artefactos que trabajan juntos para que Claude tenga el contexto completo de tu proyecto **sin gastar tokens leyéndolo todo** en cada conversación:

- **La memoria** (`<memoria>.md`, en la raíz del proyecto) — la **fuente de verdad**. Guarda el conocimiento del proyecto redactado de forma **autosuficiente** (se entiende y se responde sin abrir ningún otro archivo) y con cada sección clasificada `Crítico` o `Normal`.
- **El MAPA** (`MAPA-<proyecto>.md`) — la **capa de enrutamiento**, derivada de la memoria. Es un **índice** de las secciones, un **sub-índice** de las secciones gigantes y un **grafo dirigido** de relaciones. Se lee primero, para ubicar y consultar únicamente lo que la pregunta necesita.

El orden nunca cambia: la memoria es la fuente de verdad y el MAPA se **regenera después** de ella.

El problema que resuelve es concreto. Una memoria de proyecto útil crece, y una memoria grande que Claude lee entera en cada conversación se vuelve cara en tokens; pero leer solo un pedazo al azar arriesga perder contexto. El MAPA rompe ese dilema: deja que Claude **localice** la sección correcta y lea **solo esa**, con el contexto completo disponible por si hace falta bajar más. En una memoria real de unos 95,000 tokens, cada consulta terminó leyendo entre el 7% y el 25% del archivo.

## Cómo funciona por dentro

En Cowork, la potencia viene de que Claude tiene **herramientas de archivo y `Grep`**: puede saltar a una sección por su título y leer solo ese bloque. La skill orquesta cuatro piezas que viven en tu computadora y una quinta que Claude ya trae:

- **La memoria** `.md` — el conocimiento. Cada sección abre con su clasificación (`Crítico`/`Normal`) y su sustancia, y cierra con una cola breve "Dónde vive" que apunta a los archivos de origen. Los encabezados quedan **limpios**, porque son las anclas por las que se salta.
- **El MAPA** `.md` — el índice (una entrada por sección, con palabras clave, el **título exacto** para saltar por `Grep` y la marca `Crítico`/`Normal`), el sub-índice de las secciones gigantes partidas con `####`, y el grafo dirigido (qué leer **antes** — insumos aguas arriba — y qué revisar **después** — impactos aguas abajo).
- **La instrucción del proyecto** — el disparador. Va pegada en la configuración del proyecto de Cowork y le dice a Claude que, al iniciar cada conversación, lea el MAPA primero y enrute. Sin esta instrucción, el sistema no se activa; por eso la skill genera el texto y te guía a pegarlo.
- **`Grep`** — el mecanismo de salto. Se enruta por el **título del encabezado**, nunca por número de línea (los números cambian con cada edición; los títulos son estables).
- **La memoria automática de Claude** — capa de apoyo, que se carga sola. Sirve para consultas de estado, pero nunca es la respuesta única en algo no trivial.

El circuito de cada conversación es corto: Claude lee el MAPA (unos 4–7K tokens, una sola vez), contrasta tu solicitud contra el índice (qué secciones toca) y contra el grafo (qué otras secciones arrastra), y **desciende al nivel más barato que baste** — la sección por su título; si es gigante, solo el sub-bloque `####`; si no alcanza, abre el archivo real de la carpeta; si falta información, pregunta. Ante un conflicto o un dato con fecha sensible, prevalece lo marcado **vigente** en la memoria más el archivo real.

La sinergia es el punto: una memoria sin MAPA obliga a leerla entera o a adivinar; un MAPA sin una memoria bien redactada es un índice que apunta a nada. Juntos dan contexto completo con lectura mínima. Y lo que hace que funcione es la **disciplina** que impone la skill: autosuficiencia (sustancia, no punteros "ver tal archivo"), encabezados limpios, la clasificación `Crítico`/`Normal`, y partir las secciones gigantes con `####` para que una sola sección enorme no ponga techo al ahorro.

## El ahorro, medido

Sobre una memoria real que el entorno cifró en **95,138 tokens**, se corrieron consultas de prueba enrutadas por el MAPA. Cada una leyó el MAPA de arranque más solo las secciones que el índice y el grafo hacían abrir:

| Tipo de consulta | Leído vs. memoria completa | Ahorro |
|---|---|---|
| Puntual, una sección | ~13% | **~87%** |
| Puntual sobre una sección **gigante**, sin sub-índice | ~18% | ~82% |
| La misma, con la gigante **sub-indexada** con `####` | ~7% | **~93%** |
| Con propagación por el grafo (varias secciones) | ~25% | ~75% |

La banda declarada es **del orden de 80–93% de tokens por consulta** frente a leer la memoria completa. Dos matices honestos:

- **Las secciones gigantes ponen techo.** Sin sub-índice, una consulta que cae en la sección más grande topa cerca del 82%; al partirla con `####` y leer solo el sub-bloque pertinente, sube a ~93%. Por eso la skill desagrega las gigantes.
- **El grafo cuesta ahorro, y lo vale.** En consultas de cambio, seguir el grafo lee más contexto (baja a ~72–75%), a cambio de avisar qué **otras** secciones toca la decisión. En consultas de solo lectura, el grafo ni se dispara.

El único costo fijo es **una lectura del MAPA por conversación** (~4–7K tokens), que se recupera en la primera consulta.

Una precisión importante: este ahorro **mecánico** es propio de Cowork y Claude Code, donde `Grep` permite lecturas parciales reales. En Chat el beneficio es de otra naturaleza (dirigir la atención, no leer a medias) — se explica más abajo.

## Beneficios y utilidad

- **Contexto completo a una fracción del costo.** La memoria puede crecer todo lo que el proyecto exija sin que cada conversación pague por leerla entera.
- **Enrutamiento determinista y completo.** Tú decides qué se guarda y cómo se enruta, por título de sección; nada esencial se descarta en silencio.
- **Una sola fuente de verdad, autosuficiente.** La memoria responde por sí sola, sin depender de abrir los archivos de origen.
- **Conciencia de impacto.** El grafo hace que una consulta de cambio muestre qué otras secciones conviene revisar antes de mover algo.
- **Portable al móvil.** El mismo contexto se lleva a un proyecto gemelo en Chat (siguiente sección).

Cuatro situaciones donde se nota:

1. **Consultoría con un cliente de historia larga.** "¿En qué quedó el cobro del cierre?" → el MAPA lleva a una sola sección → respuesta, sin cargar todo el expediente del cliente.
2. **Un cambio con efecto dominó.** "Vamos a modificar el reparto entre socios" → el grafo señala el mecanismo económico y las secciones que ese cambio arrastra, antes de tocarlas.
3. **Retomar tras semanas.** Una conversación nueva arranca con el contexto completo disponible y barato, sin re-explicar el proyecto.
4. **Consulta desde el teléfono.** Una duda puntual del proyecto, respondida desde el gemelo en Chat mientras estás fuera de la computadora.

## Llevarlo al móvil: el proyecto gemelo en Chat

Esta es la parte avanzada, y no forma parte de la skill base — se hace una vez y se explica aquí completa.

Un **proyecto gemelo** es el mismo proyecto (mismo nombre y misma instrucción de arranque) creado también en **Claude Chat**, compartiendo la **misma base de conocimiento**: la memoria y el MAPA. La idea es que todo el contexto que acumulas trabajando en Cowork, en tu computadora, quede disponible desde Chat en el móvil o en cualquier dispositivo. Mismo proyecto, mismo contexto.

Hay una diferencia clave, y de ella nace todo el diseño: **Chat no alcanza la carpeta local de tu computadora.** No puede abrir tus archivos. Pero como la skill escribe la memoria **autosuficiente** —con la sustancia dentro, no con punteros a los documentos—, la memoria **por sí sola basta** para las respuestas básicas y con todo el contexto. Cuando necesitas el detalle fino de un documento específico, vuelves a Cowork en la computadora, que sí abre los archivos. La memoria autosuficiente es, literalmente, la ventana del gemelo al proyecto.

El gemelo enruta con la misma lógica: lee el MAPA primero, ubica la sección por su título y consulta solo ese bloque de la memoria ya cargada — no la memoria entera. La diferencia es que en Chat no hay `Grep`: el MAPA dirige la **recuperación y la atención** hacia la sección correcta de la memoria que ya está en la base de conocimiento, en vez de habilitar una lectura parcial mecánica como en Cowork.

Para montarlo:

1. **Cuenta de GitHub.** La skill asume que ya la tienes; si no, la creas tú (el alta y la verificación en dos pasos son tuyas). Claude puede acompañarte, pero no las hace por ti.
2. **Un repositorio privado.** La memoria trae información sensible del proyecto, así que el repo va **privado**, sin excepción. Nunca público.
3. **Sube ahí la memoria y el MAPA** (los dos `.md`).
4. **Crea el proyecto gemelo en Chat** con el mismo nombre y **carga esos dos archivos** como su base de conocimiento.
5. **Pega en las instrucciones del gemelo** la regla de arranque: leer el MAPA primero, ubicar la sección por su título y consultar solo ese bloque de la memoria ya cargada (no la entera, no desde GitHub — desde el archivo ya cargado).
6. **Mantén el circuito.** Cada vez que actualizas la memoria en Cowork, vuelves a subir a GitHub y el gemelo recarga su base de conocimiento.

Una sugerencia útil: puedes pedirle a **skill-creator** que **extienda esta skill** para que ella misma suba la memoria y el MAPA a GitHub al terminar. La skill base no lo hace a propósito (para mantenerla simple y centrada en Cowork), pero es una extensión razonable. Dos límites honestos que conviene tener presentes al pedirla: Claude **no puede generar el token** de GitHub por ti (requiere tu sesión autenticada), y el conector nativo de GitHub suele ser de solo lectura; por eso el envío real se hace con **token + git**.

## Seguridad: la llave de acceso

Si vas a subir a GitHub, aparece una llave de acceso (un token), y hay que tratarla con cuidado.

- **Dónde guardarla.** En una carpeta **dentro de tu Cowork**, la misma que declaras como `carpeta_privada` en el config del proyecto (por ejemplo `ST/`). Ahí pones el archivo con el token.
- **La skill la trata como privada.** Esa carpeta queda **excluida por completo**: la skill no la escanea, no la nombra y **no la mapea**. Así el token nunca entra en la memoria ni en el MAPA.
- **Nunca compartas la llave en la conversación.** Y aquí conviene distinguir dos cosas que suenan parecidas pero no lo son:
  - **Compartirla en la conversación** significa pegar el token como texto en el chat. Eso lo hace viajar a los servidores que procesan la conversación — es decir, a terceros. **Evítalo siempre.**
  - **Que Claude la lea para acceder a GitHub** es distinto: el token se queda en un archivo local de tu carpeta privada, y Claude lo lee de ahí en el momento justo de hacer el envío, sin exponerlo en el hilo. La llave no viaja a la conversación.

La diferencia no es un tecnicismo: es la línea entre que tu credencial se quede en tu máquina o que salga hacia servidores de terceros. Usa además un token de **mínimo privilegio** (un PAT fine-grained con permiso `Contents: Read/Write` en **ese único repo**), para que aunque algo saliera mal, el alcance sea el menor posible.

## Contraste con la memoria automática nativa de Claude

Claude mantiene por su cuenta una **memoria automática** (un índice más unos archivos de detalle). Según los anuncios recientes de Anthropic, ya es accesible tanto desde Chat como desde Cowork, y guarda aspectos de tus proyectos sin que se lo pidas. Es útil, y esta propuesta **no la reemplaza**.

En qué se parecen: ambas buscan darte continuidad sin repetir el contexto en cada conversación.

En qué difieren:

- **Control y determinismo.** El sistema MAPA + memoria lo controlas tú: decides qué se guarda, cómo se estructura y cómo se enruta. La memoria automática decide por su cuenta qué recordar.
- **Cobertura.** La memoria automática es **básica** y **no garantiza al 100%** que registre todo lo esencial y útil de cada proyecto. Verificado en la práctica: cubre bien lo dinámico (lo que cambia seguido), pero es ciega a lo estático y a la síntesis, y llega a duplicar parte del contenido en un segundo corpus casi tan grande como la memoria.
- **Autosuficiencia y estructura.** Tu memoria está redactada para responder sola y para enrutar por título; la automática es un resumen, no una fuente de verdad estructurada — y no viaja con tu proyecto a un gemelo en Chat como base de conocimiento propia.

La lectura correcta es que son **complementarias, no rivales**. La memoria automática te da un resumen **gratis** para consultas de estado; el sistema MAPA + memoria te da el enrutamiento **completo y determinista**, la autosuficiencia que sirve al gemelo en Chat sin archivos, y un ahorro medible. Por eso el diseño mantiene ambas y no pide apagar ninguna.

## Qué vas a encontrar aquí

- `SKILL.md` — el flujo completo: compuerta de ambiente (Cowork o Claude Code), lectura del config, modo **bootstrap** (crear de cero) o **actualizar** (comparar y reconciliar), reglas de autosuficiencia y clasificación `Crítico`/`Normal`, estructura de espejo de carpetas, regeneración del MAPA con verificación de anclas, y el setup de la instrucción del proyecto.
- `references/config.md` — el esquema del archivo `contexto-pro-max.config.md` (proyecto, memoria, MAPA, fuentes, carpeta privada) y las preguntas de la primera corrida.
- `references/instrucciones-proyecto.md` — el texto de arranque para pegar en las instrucciones del proyecto de Cowork.
- `references/formato-mapa.md` — la estructura exacta del MAPA: índice, sub-índice de gigantes y grafo dirigido, con sus reglas.
- `references/tecnicas.md` — cómo desagregar una sección gigante con `####` verificando que el texto queda idéntico (fidelidad), y cómo extraer contenido por tipo de archivo.

## Caso de uso

Alguien lleva un proyecto en Cowork cuya carpeta ya tiene decenas de documentos. Corre la skill: escanea las fuentes, arma la **memoria** con una sección por tema, cada una con su clasificación `Crítico`/`Normal` y su sustancia dentro, y luego el **MAPA** con el índice y el grafo. Al cerrar, la skill le entrega el texto de la instrucción para pegar en la configuración del proyecto; sin ese paso, el enrutamiento no arranca.

Semanas después la memoria ha crecido. Una pregunta que antes habría obligado a leer todo el expediente —"¿cómo quedó el acuerdo con ese proveedor?"— ahora cuesta el MAPA más una sección: la respuesta llega con el 90% menos de tokens. Cuando plantea un cambio de fondo, el grafo del MAPA le avisa qué otras secciones toca ese cambio antes de moverlo.

Más adelante quiere consultar el proyecto desde el teléfono. Crea un **gemelo en Chat**, sube la memoria y el MAPA a un repositorio **privado** de GitHub, y los carga como base de conocimiento del gemelo. En una reunión fuera de la oficina responde las preguntas básicas del cliente desde el móvil, con todo el contexto; para el detalle fino de un contrato específico, vuelve a Cowork en la computadora, que sí abre el archivo. El token de GitHub lo dejó en su carpeta privada, nunca lo pegó en el chat, y la skill jamás lo mapeó.

## Versión

Sin versión formal declarada. Última actualización de la carpeta en el repositorio: 28 de agosto de 2026.
