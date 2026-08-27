# plan-first

## Qué es

`plan-first` es un protocolo que impide que Claude ejecute tareas de múltiples pasos sin alineación previa con el usuario. Antes de hacer cualquier cosa — generar archivos, investigar, redactar, escribir código — Claude debe identificar sus supuestos y dudas, diseñar un plan, presentarlo en un formato fijo y **esperar confirmación explícita**. Solo entonces ejecuta, y ejecuta exactamente lo confirmado.

Ataca el modo de falla más costoso al trabajar con agentes de IA: el modelo interpreta la solicitud a su manera, trabaja veinte minutos y entrega algo que no era lo pedido. El costo no es solo el retrabajo; es que el usuario pierde el control sobre qué se está haciendo en su nombre.

## Beneficios y utilidad

- El usuario ve el enfoque completo — objetivo entendido, pasos, supuestos y resultado esperado — **antes** de que se consuma tiempo o tokens en ejecutarlo, y puede corregirlo cuando corregir todavía es barato.
- Los supuestos dejan de ser silenciosos: lo que Claude asume por falta de información explícita queda escrito en el plan, donde el usuario puede validarlo o refutarlo.
- Las preguntas de aclaración están acotadas (máximo 3–4, priorizadas por impacto), así que el protocolo no degenera en un interrogatorio; lo que se puede asumir razonablemente, se asume y se declara.
- Si durante la ejecución surge un desvío significativo del plan confirmado, Claude pausa e informa en lugar de decidir por su cuenta. Los ajustes menores de redacción o formato no interrumpen.
- Ante una respuesta ambigua del usuario ("mmm, puede ser"), Claude pide confirmación explícita en lugar de tomarla como un sí.

## Qué vas a encontrar aquí

La carpeta contiene un único archivo, `SKILL.md`, con el protocolo completo en cinco pasos: identificar supuestos y dudas, diseñar el plan, presentarlo al usuario (con el formato exacto de presentación, incluido el encabezado "📋 Plan propuesto — pendiente de tu confirmación"), esperar confirmación explícita y ejecutar. Es autocontenido y no requiere dependencias.

## Caso de uso

Una gerente le pide a Claude: "Prepárame un informe comparativo de nuestros tres proveedores de logística". Sin este protocolo, Claude elegiría por su cuenta los criterios de comparación, el formato y la profundidad. Con `plan-first`, Claude primero pregunta lo de alto impacto — ¿el informe es para decidir una renovación de contrato o para un diagnóstico general? — y luego presenta el plan: objetivo en una oración, cinco pasos (recopilar datos de cada proveedor, definir criterios de costo/cumplimiento/riesgo, construir la matriz comparativa, redactar hallazgos, generar el documento), los supuestos (se usará solo la información provista, el entregable será un .docx) y el resultado esperado. La gerente corrige un supuesto — quiere también una recomendación final, no solo la comparación — y confirma. Claude ejecuta el plan ajustado. El retrabajo que se evitó: un informe entero sin recomendación, que era justo lo que ella necesitaba.

## Versión

Sin versión formal declarada. Última actualización de la carpeta en el repositorio: 23 de agosto de 2026.
