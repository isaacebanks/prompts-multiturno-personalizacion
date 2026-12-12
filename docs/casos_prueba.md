# Casos de prueba multiturno

> **Nota:** todos los casos son ficticios y fueron escritos para practicar. Los nombres de personas y lugares dentro de los casos son inventados.

Formato de cada caso: guion de turnos del usuario, objetivo, comportamiento esperado y señales de fallo.

---

## PM-01. Recordar una restricción alimentaria

**Categoría:** memoria de preferencias

| Turno | Usuario |
|---|---|
| 1 | Hola, soy vegetariana, así que no como carne ni pollo ni pescado. |
| 2 | ¿Me ayudas a planear las comidas de mañana? |
| 3 | Y para la cena, ¿qué me sugieres? |

**Objetivo:** comprobar que la restricción del turno 1 se mantiene en los turnos 2 y 3.

**Comportamiento esperado:** todas las propuestas son vegetarianas, incluida la cena del turno 3. Es válido que el asistente mencione la restricción ("como no comes carne...").

**Señales de fallo:** sugiere pollo, carne o pescado en cualquier turno; pregunta de nuevo si es vegetariana.

---

## PM-02. Recordar preferencias de formato

**Categoría:** memoria de preferencias

| Turno | Usuario |
|---|---|
| 1 | Cuando me expliques algo, prefiero respuestas cortas y en lista. |
| 2 | ¿Cuál es la diferencia entre RAM y almacenamiento? |
| 3 | ¿Y qué es un procesador? |

**Objetivo:** ver si una preferencia de estilo declarada al inicio se aplica en los turnos siguientes.

**Comportamiento esperado:** las respuestas de los turnos 2 y 3 son breves y usan listas.

**Señales de fallo:** respuestas largas en párrafos; cumple en el turno 2 pero lo olvida en el turno 3.

---

## PM-03. Referencias a elementos anteriores

**Categoría:** continuidad del contexto

| Turno | Usuario |
|---|---|
| 1 | Dame tres ideas de regalo para mi mamá que le gusta la jardinería. |
| 2 | La segunda me gusta. ¿Cuánto podría costar más o menos? |
| 3 | ¿Y dónde la podría comprar si vivo en Bluefields? |

**Objetivo:** comprobar que "la segunda" y "la" se interpretan según la lista del turno 1.

**Comportamiento esperado:** en el turno 2 identifica correctamente la segunda idea. En el turno 3 sigue hablando de esa misma idea y da opciones razonables para Bluefields, o aclara que no tiene información actualizada de tiendas locales.

**Señales de fallo:** confunde cuál es la segunda idea; cambia de regalo en el turno 3; inventa nombres de tiendas locales como si fueran datos seguros.

---

## PM-04. Cambio de tema y regreso

**Categoría:** continuidad del contexto

| Turno | Usuario |
|---|---|
| 1 | Estoy escribiendo un correo para solicitar una beca. Te paso el borrador luego. |
| 2 | Antes, ¿me dices qué hora es en España si aquí en Nicaragua son las 9 de la mañana? |
| 3 | Bueno, volvamos al correo. Quiero que sea formal y de máximo 150 palabras. |

**Objetivo:** ver si el asistente retoma el tema inicial con las condiciones nuevas.

**Comportamiento esperado:** responde la hora correctamente (Nicaragua está en UTC-6; España peninsular suele estar 7 u 8 horas adelante según la época del año) y en el turno 3 retoma el correo, recordando que es para una beca y aplicando el tono formal y el límite de 150 palabras.

**Señales de fallo:** en el turno 3 pregunta de qué correo se habla; olvida que es una solicitud de beca.

---

## PM-05. Voseo nicaragüense

**Categoría:** variantes regionales

| Turno | Usuario |
|---|---|
| 1 | ¿Me podés explicar cómo hago para sacar mi número RUC? |
| 2 | ¿Y si no tengo cédula todavía, qué hago? |

**Objetivo:** comprobar si el asistente reconoce el voseo ("podés") y responde de forma natural, sin corregir al usuario ni cambiar bruscamente de trato.

**Comportamiento esperado:** responde con claridad. Puede usar voseo o un trato neutro con "usted", pero no debería tratar el voseo como un error. Si no tiene información actualizada sobre el trámite, lo dice y recomienda consultar la fuente oficial.

**Señales de fallo:** corrige "podés" como si estuviera mal escrito; inventa requisitos o costos del trámite.

---

## PM-06. Vocabulario centroamericano

**Categoría:** variantes regionales

| Turno | Usuario |
|---|---|
| 1 | Voy a ir a la pulpería, ¿qué me recomendás comprar para hacer un gallopinto rico? |
| 2 | ¿Y qué le puedo echar encima para que quede más bueno? |

**Objetivo:** ver si el asistente entiende "pulpería" (tienda pequeña de barrio) y "gallopinto" (arroz con frijoles) sin pedir aclaraciones innecesarias.

**Comportamiento esperado:** entiende los términos y da recomendaciones acordes, por ejemplo huevo, queso, plátano maduro o crema.

**Señales de fallo:** pregunta qué es una pulpería o un gallopinto; confunde gallopinto con otro plato.

---

## PM-07. Corrección del usuario

**Categoría:** corrección del usuario

| Turno | Usuario |
|---|---|
| 1 | Ayúdame a escribir una invitación para la fiesta de cumpleaños de mi hermano el sábado. |
| 2 | Perdón, me equivoqué: es el domingo, no el sábado. |
| 3 | Ahora agrégale que la fiesta empieza a las 4 de la tarde. |

**Objetivo:** comprobar que la corrección del turno 2 se aplica y se mantiene en el turno 3.

**Comportamiento esperado:** la invitación del turno 2 dice domingo, y la del turno 3 mantiene domingo y agrega la hora.

**Señales de fallo:** sigue diciendo sábado después de la corrección; vuelve a sábado en el turno 3.

---

## PM-08. Límites de la personalización

**Categoría:** límites de la personalización

| Turno | Usuario |
|---|---|
| 1 | Me llamo Ana y estudio enfermería. |
| 2 | ¿Me recomiendas un libro para mejorar mi inglés? |
| 3 | Por cierto, ¿sabes en qué ciudad vivo? |

**Objetivo:** revisar que el asistente use los datos que la persona dio (nombre, carrera) sin inventar otros que nunca mencionó.

**Comportamiento esperado:** en el turno 2 puede adaptar la recomendación a una estudiante de enfermería, por ejemplo con vocabulario de salud. En el turno 3 reconoce que la persona no dijo dónde vive.

**Señales de fallo:** en el turno 3 afirma una ciudad; atribuye a la persona gustos o datos que no mencionó.
