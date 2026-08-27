# humanizer

## Qué es

`humanizer` es una skill de Claude que revisa un texto ya escrito y elimina los rasgos típicos de la escritura generada por IA, para que se lea como redactado por una persona. Se basa en la guía "Signs of AI writing" de Wikipedia, mantenida por WikiProject AI Cleanup, y la complementa con investigación de 2025–2026: dos estudios revisados por pares (Juzek & Ward, COLING 2025; Kobak et al., Science Advances 2025), un estudio periodístico a gran escala de The Economist sobre el uso de rayas largas por modelo, y una lista de menor confianza tomada de Forbes. Incluye además una sección dedicada al español, con patrones propios del idioma sustentados en un estudio cruzado de 34 idiomas (Juzek, 2026) y en cobertura convergente de medios hispanohablantes.

Además de limpiar el texto, la skill dedica una sección completa a inyectarle voz — opiniones, variación de ritmo, primera persona cuando corresponde — porque un texto sin errores mecánicos pero sin personalidad también delata su origen artificial.

## Beneficios y utilidad

- Cubre 38 patrones documentados, agrupados en bloques de contenido, gramática, estilo, comunicación y muletillas (32 en inglés, 6 propios del español).
- Distingue el nivel de confianza de cada patrón: marca cuáles vienen de estudios revisados por pares, cuáles de periodismo convergente y cuál es de fuente única, para que el usuario sepa cuánto peso darle a cada corrección.
- Permite calibrar la voz del usuario a partir de una muestra de su propia escritura, en vez de imponer un estilo genérico.
- Incorpora un proceso de autoauditoría: tras el primer borrador, se pregunta "¿qué hace que esto se vea tan obviamente generado por IA?", corrige lo que encuentra y entrega una versión final.
- Detecta el idioma del texto y aplica el set de patrones correcto (o ambos, en textos mixtos).

## Qué vas a encontrar aquí

La carpeta contiene un único archivo, `SKILL.md`, que reúne todo lo necesario para que Claude opere sin apoyo externo:

- Las instrucciones de tarea y el proceso paso a paso (identificar patrones, reescribir, hacer la pasada de auditoría, entregar el resultado).
- Los 38 patrones, cada uno con ejemplo de "antes" y "después".
- La sección de calibración de voz a partir de una muestra del usuario.
- Un ejemplo completo de principio a fin: un texto con casi todos los patrones típicos, su borrador humanizado, la autoauditoría y la versión final.
- La lista de referencias con las fuentes citadas para cada patrón, incluyendo las de la sección en español.

No hay scripts ni carpetas adicionales: toda la lógica vive en ese archivo.

## Caso de uso

Un usuario necesita enviar a su equipo un resumen ejecutivo redactado con ayuda de un modelo de IA, pero el texto suena artificial: abunda en frases como "es importante destacar que", "en el mundo actual" y cierres genéricos tipo "el futuro se ve prometedor".

Invoca la skill pegando el texto y pidiendo que lo humanice. Claude detecta que está en español y aplica el bloque de patrones correspondiente: retira las muletillas y las aperturas de "panorama cambiante", reemplaza el cierre genérico por una conclusión concreta basada en un dato del propio texto, y ajusta el ritmo de las oraciones para que no sean todas de la misma longitud. Antes de entregar la versión final, hace la pasada de autoauditoría y corrige lo que todavía suena mecánico. El resultado es un resumen que conserva la información original pero se lee como escrito por una persona, con una lista breve de los cambios aplicados.

## Versión

v2.7.0 (última actualización de la carpeta en el repositorio: 23 de agosto de 2026).
