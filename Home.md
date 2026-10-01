# CEliMaR Claude Skills — Wiki

Documentación extendida de la colección de [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) para Claude publicada en este repositorio, de uso personal de Mario Alfredo Campos (CEliMaR Consulting Team). El [README](https://github.com/MarioAlfredoCV/celimar-claude-skills#readme) presenta la colección en corto; esta wiki dedica una página a cada skill: qué es, qué beneficios ofrece, qué contiene su carpeta, un caso de uso narrado y su versión o estado.

*Visión. Fusión. Acción.*

## Las diez skills

**Disciplina de trabajo con Claude**

- **[prompt-six-sigma](prompt-six-sigma)** — control de calidad DMAIC en los dos extremos de cada interacción: evalúa el prompt antes de ejecutar y autorrevisa la respuesta antes de entregarla.
- **[plan-first](plan-first)** — ninguna tarea de múltiples pasos se ejecuta sin plan presentado, supuestos declarados y confirmación explícita del usuario.
- **[orquestador-asesor](orquestador-asesor)** — lleva a Cowork y Claude Code, para usuarios no-code y low-code, los patrones multiagente orquestador y asesor que Anthropic implementó a nivel de plataforma (API / Managed Agents).

**Memoria y contexto**

- **[contexto-pro-max-proyecto](contexto-pro-max-proyecto)** — ingeniería de contexto para una carpeta de trabajo en Claude Code local: una memoria autosuficiente y un MAPA (índice + sub-índice + grafo) que trabajan en sinergia para que Claude consulte solo lo necesario y ahorre del orden de 80–93% de tokens por consulta. Deja el arranque en el `CLAUDE.md`, respalda opcionalmente en GitHub y documenta cómo llevar el mismo contexto a un proyecto gemelo en Chat.

**Calidad de la escritura**

- **[humanizer](humanizer)** — detecta y corrige 38 patrones documentados de escritura generada por IA, en inglés y en español, con base en Wikipedia e investigación revisada por pares.

**Presentaciones**

- **[pptx-pro-max](pptx-pro-max)** — presentaciones PowerPoint **editables** de alto impacto: capa de decisión sobre narrativa, contenido, sistema visual y datos, con motor y validador propios.
- **[deck-studio](deck-studio)** — presentaciones de **máximo impacto visual**: cada lámina se renderiza como HTML en Chromium y se empaqueta como imagen en un `.pptx` no editable, con ocho estilos propios y exportación a PDF.

Las dos skills de presentaciones son complementarias, no competidoras: la elección entre ellas es el trade-off editabilidad ↔ control visual total, y cada página lo explica.

**Infografías**

- **[infographic-studio](infographic-studio)** — infografías de **una sola pieza**: un lienzo HTML de ancho fijo y alto libre, capturado completo (sin recortar) como PNG de alta resolución, con PDF de una página al aceptarse. Hermana de deck-studio (comparte la técnica de render y los ocho estilos), pero para una pieza continua que se lee un rato, no para láminas que se glancean una a una.

**Documentos y PDF**

- **[web-to-print](web-to-print)** — convierte cualquier página web en un artículo editorial limpio en PDF tamaño carta, con resumen editorial al inicio: extrae solo el contenido, cuida la composición (sin huérfanos ni cajas partidas) y funciona con la extensión de Chrome, en Chat o en Claude Code local.

**Puente a herramientas externas**

- **[prezi-ai-bridge](prezi-ai-bridge)** — arma el puente entre Claude y Prezi AI cuando no existe conector real (sin MCP, sin API pública de creación de contenido, sin integración en Zapier/Make/n8n): entrega un único documento con el contenido en limpio y un prompt optimizado con pruebas reales, listo para pegar en Word y subir a Prezi.

## Instalación

Cada carpeta del repositorio es una skill independiente y autocontenida. Basta copiarla completa (con su `SKILL.md` y, si aplica, sus subcarpetas `references/`, `scripts/` y `assets/`) dentro del directorio de skills de Claude: `.claude/skills/` en Claude Code, o el directorio equivalente en Cowork o el Agent SDK. Las skills con dependencias técnicas (`pptx-pro-max`, `deck-studio`, `infographic-studio`) las detallan en su propio `README.md` y en su página de esta wiki.

## Licencia

MIT — ver [LICENSE](https://github.com/MarioAlfredoCV/celimar-claude-skills/blob/main/LICENSE).
