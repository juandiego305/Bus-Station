# Prueba del contrato con un agente

## Tarea entregada al agente

> El GPS del bus bus-42 de ruta-1 capturó una posición a las 2026-12-06T14:10:00Z: latitud 7.8891, longitud -72.4967, velocidad 0 km/h y estado DETENIDO. El servidor recibió el primer intento a las 14:10:03Z, pero el GPS no recibió la respuesta y reintentó el mismo cuerpo a las 14:10:08Z. Después de eso el bus deja de reportar. El operador de flota quiere comprobar la posición vigente del bus y verificar que haya una sola alerta activa por ese reporte. A las 14:11:00Z, Ana, que espera en la parada p2 de ruta-1, pregunta cuánto falta para su bus.

Algo sale mal en tres puntos: el GPS reintenta, el bus queda detenido y luego deja de reportar, así que cuando Ana pregunta ya no hay una estimación fresca.

## Método

- **Agente:** uno nuevo (Claude), en una conversación aparte que no había visto el caso, los ADR ni el código. No usó herramientas: no leyó archivos ni buscó nada.
- **Lo que recibió:** solo el contenido de `docs/openapi.yaml` (la versión antes de los cambios de la tabla) y la tarea de arriba.
- **Lo que se le pidió:** dos cosas, la secuencia de peticiones que haría para cumplir la tarea y la lista de lo que tuvo que suponer porque el contrato no lo decía.

## Respuesta del agente

Se copia tal como la dio.

---

### 1. Secuencia de peticiones HTTP

**Paso 0. Los dos envíos del GPS (contexto; los incluyo por si hay que reproducir el escenario)**

Los dos envíos ya ocurrieron. No los repetiría como agente, aunque un tercer envío idéntico debería ser inofensivo por la idempotencia.

```
POST http://localhost:3001/posiciones
Content-Type: application/json

{"bus_id":"bus-42","ruta_id":"ruta-1","timestamp":"2026-12-06T14:10:00Z",
 "lat":7.8891,"lon":-72.4967,"velocidad_kmh":0,"estado":"DETENIDO"}
```

- **Primer intento (llega a las 14:10:03Z):** el atraso es de 3 s, dentro de la ventana de 180 s y no está en el futuro. Respuesta esperada: `202 {"recibido":true,"evento_id":"bus-42:2026-12-06T14:10:00Z"}`. Se publica el evento.
- **Reintento con el mismo cuerpo (14:10:08Z):** la identidad ya existe y los datos son iguales. Respuesta esperada: `202` con el mismo `evento_id` y sin efectos duplicados. No debería dar 409 ni 422.

**Paso 1. Posición vigente del bus (operador)**

```
GET http://localhost:3002/buses/bus-42
```

Respuesta esperada: `200 BusEnVivo` con `timestamp` 2026-12-06T14:10:00Z, lat 7.8891, lon -72.4967, `velocidad_kmh` 0 y `estado` DETENIDO. Puede traer `Cache-Control: public, max-age=15`.

El cliente evalúa la frescura comparando `timestamp` con la hora actual. Como el bus dejó de reportar, esta es la "última posición conocida", no necesariamente la actual. Si quisiera contrastar, consultaría también `GET http://localhost:3002/rutas/ruta-1/buses`, que debe devolver `200 VistaEnVivoRuta` con bus-42 dentro de `buses` con esos mismos datos.

**Paso 2. Una sola alerta activa por ese reporte (operador)**

Esta consulta la haría a partir de las 14:10:18Z, es decir, 15 s después de que se aceptó el evento. Antes de ese momento, una lista vacía no prueba nada.

```
GET http://localhost:3004/alertas/activas?bus_id=bus-42&evento_id=bus-42%3A2026-12-06T14%3A10%3A00Z
Authorization: Bearer <token de operador de flota>
```

- **Respuesta esperada:** `200` con un arreglo de exactamente 1 elemento: `{"tipo":"BUS_DETENIDO","bus_id":"bus-42","ruta_id":"ruta-1","evento":{"evento_id":"bus-42:2026-12-06T14:10:00Z","timestamp":"2026-12-06T14:10:00Z","estado":"DETENIDO"}}`.
- **Cómo leer el resultado:** si vienen 2 o más alertas BUS_DETENIDO con ese `evento_id`, la deduplicación falla. Si viene 0 después de la ventana, no se generó la alerta.
- **Otros códigos:** 401 si no envío token, 403 si el token no es de operador.
- **Plan B:** el propio contrato advierte que la implementación actual no admite filtros. Por eso filtraría del lado del cliente por `bus_id` y `evento.evento_id` sobre la lista completa de hasta 50 alertas.

**Paso 3. Pregunta de Ana a las 14:11:00Z**

```
GET http://localhost:3003/llegadas/ruta-1/p2
```

- **Respuesta esperada:** `200 {"ruta_id":"ruta-1","parada_id":"p2","bus_id":"bus-42","vigente":false,"antiguedad_segundos":60,"actualizado_en":"2026-12-06T14:10:00Z"}`, sin `eta_minutos`. La última estimación sale del reporte de las 14:10:00, que a las 14:11:00 tiene 60 s, más que los 15 s permitidos.
- **Qué le diría a Ana:** "sin estimación", y no unos minutos viejos. Puedo añadir que el último reporte del bus fue hace un minuto y que estaba detenido.
- **Si responde 404:** tampoco hay estimación que dar.

### 2. Lo que tuve que suponer porque el contrato no lo dice

**Ingesta e idempotencia**

1. Supuse que mi papel era consultar, no reenviar las posiciones: los POST ya los hizo el GPS.
2. El `evento_id` se forma con el `timestamp` tal como llega en el texto, sin normalizarlo (por ejemplo `Z` frente a `+00:00`, o milisegundos). No está definido si son la misma identidad.
3. "Exactamente el mismo reporte" se compara campo a campo por valor (por ejemplo `0` = `0.0`), no byte a byte.
4. El contrato reconoce que el Gateway actual publica los reenvíos y deja la deduplicación a los consumidores. Supuse que algún consumidor deduplica; si no, la verificación de alertas fallaría.
5. Ante un 503 de Kafka supuse que reintentar con el mismo cuerpo es seguro. No hay política de reintentos ni de backoff.
6. Los relojes del GPS, del Gateway y de los servicios de lectura están sincronizados. Las reglas de 180 s y 15 s dependen de eso.

**Alertas**

7. No sé cómo se obtiene el token de operador: no hay endpoint de login ni emisor descrito. Supuse que ya tengo uno válido.
8. La ventana de 15 s cuenta desde la primera aceptación (14:10:03Z), no desde el reintento.
9. "Un mismo `evento_id` no debe crear dos alertas activas" lo interpreté como "una alerta por evento", sin distinguir tipos. Queda la duda de si una alerta SIN_REPORTAR, generada porque el bus dejó de reportar, puede llevar ese mismo `evento_id` y aparecer en el filtro. El contrato no dice cuándo se genera SIN_REPORTAR ni qué `evento_id` lleva.
10. No se define cuándo una alerta deja de estar activa ni si caduca. Supuse que la BUS_DETENIDO sigue activa al momento de consultar.
11. Si la implementación ignora los filtros, supuse que filtrar del lado del cliente sobre las 50 más recientes basta. Con más de 50 alertas, la mía podría quedar fuera.
12. Para el valor de `evento_id` en la query usé codificación URL de los `:`.

**Posición vigente**

13. `/buses/{busId}` no marca la posición como obsoleta ni cambia el estado a SIN_SENAL cuando el bus deja de reportar. Supuse que devuelve la última posición conocida y que juzgar la frescura le toca al cliente.
14. No sé en qué momento consulta el operador. Supuse que lo hace después de los dos envíos y de la ventana de propagación.
15. Supuse que `actualizado_en` de la vista de ruta es la hora en que se calculó la vista. El contrato no aclara si es eso o el último reporte.
16. La caché de 15 s podría servir una respuesta anterior. Supuse que no afecta porque solo hay un reporte.

**Llegadas (Ana)**

17. El endpoint devuelve una sola estimación por ruta y parada. Supuse que corresponde a bus-42, pero no se define cómo se elige el bus: el más cercano, el próximo, etc. Tampoco si otro bus de ruta-1 con datos frescos se priorizaría.
18. Supuse que p2 existe en ruta-1 y que bus-42 todavía no ha pasado por ella. No hay catálogo de paradas.
19. `antiguedad_segundos` = hora del servidor − `actualizado_en` (timestamp de captura) = 60 s. No se calcula desde `recibido_en` (57 s) ni desde la hora en que se hizo el cálculo.
20. Supuse que existe al menos una estimación previa (200 con `vigente:false`) y no un 404. El contrato no dice si un bus DETENIDO produce estimación.
21. No hay mensaje estándar para el usuario final más allá de "sin estimación".
22. Una respuesta con `vigente:true` puesta en caché (max-age 15) podría entregarse ya vencida en otros instantes. A las 14:11 no aplica, pero el contrato no resuelve esa tensión.

**General**

23. Cada operación vive en su propio puerto (3001 a 3004) bajo `http://localhost`, como indican los `servers` de cada operación.
24. Supuse `Content-Type: application/json` en el POST, aunque solo está implícito.

---

## Tres suposiciones y lo que cambiamos

| Qué supuso el agente | Qué le faltaba al contrato | Qué cambiamos |
|---|---|---|
| **(2 y 3)** Que `evento_id` se arma con el `timestamp` tal como llega, sin normalizar, y que "el mismo reporte" se compara campo a campo. | En la operación más delicada no estaba definida la identidad del reporte. `...T09:10:00-05:00` y `...T14:10:00Z` son el mismo instante, pero podían dar dos `evento_id` distintos y duplicar el evento. | En `POST /posiciones`, el `timestamp` se normaliza a UTC con `Z` y sin fracción de segundo antes de formar `evento_id`, con un ejemplo de dos formas del mismo instante. También se aclara que dos reportes son el mismo si coinciden campo a campo por valor. |
| **(13)** Que `/buses/{busId}`, cuando el bus deja de reportar, sigue devolviendo la última posición, y que juzgar la frescura le toca al cliente con su propio reloj. | No decía qué pasa con un bus que dejó de reportar, ni le daba al operador un dato que no dependa de su reloj. | `GET /buses/{busId}` declara que sigue devolviendo la última posición sin cambiar su estado, y la respuesta trae `antiguedad_segundos` (hora del servidor menos `timestamp`). |
| **(17 y 19)** Que la estimación de `/llegadas` es de bus-42, sin saber cómo se elige el bus, y que `antiguedad_segundos` se cuenta desde el `timestamp` de captura. | Con varios buses en la ruta, no estaba definido de cuál bus es la única estimación. Tampoco si un bus con datos viejos podía tapar a otro con datos frescos, ni desde cuándo se cuenta la antigüedad. | `GET /llegadas/{rutaId}/{paradaId}` define que devuelve la estimación del bus que llega primero entre los que aún no pasan por la parada, que nunca prefiere uno sin estimación vigente sobre uno vigente, y que `antiguedad_segundos` es la hora del servidor menos `actualizado_en`. |

### Antes y después en el contrato

**`POST /posiciones`**

Antes:

```yaml
Idempotencia: evento_id se forma exactamente como bus_id:timestamp.
```

Después:

```yaml
Idempotencia: evento_id se forma exactamente como bus_id:timestamp, con el
timestamp normalizado a UTC con sufijo Z y sin fracción de segundo; por ejemplo,
2026-12-06T09:10:00-05:00 y 2026-12-06T14:10:00.000Z son el mismo reporte. Dos
reportes son el mismo si coinciden campo a campo por valor (0 y 0.0 son iguales).
```

**`GET /buses/{busId}`**

Antes: la respuesta 200 era `BusEnVivo`, sin antigüedad, y la descripción no decía qué pasa si el bus deja de reportar.

Después: la descripción dice que sigue devolviendo la última posición sin cambiar su estado, y la respuesta agrega `antiguedad_segundos` (requerido).

**`GET /llegadas/{rutaId}/{paradaId}`**

Antes:

```yaml
Devuelve la última estimación calculada a partir de una posición GPS.
actualizado_en indica el timestamp del reporte usado en el cálculo.
```

Después:

```yaml
Devuelve una sola estimación: la del bus de la ruta que llega primero a la
parada entre los que aún no la han pasado. Si hay buses con estimación vigente,
se elige entre ellos y nunca se prefiere uno sin estimación vigente.
actualizado_en es el timestamp de captura del reporte usado en el cálculo, y
antiguedad_segundos es la hora del servidor menos actualizado_en.
```

### Suposiciones que no cambiamos y por qué

- **(4, 11) Lo que hoy no está implementado** (deduplicación en el Gateway y filtros de alertas). El contrato ya lo advierte: describe el comportamiento objetivo, no el código actual.
- **(7) Cómo se obtiene el token del operador.** La autenticación no es parte del flujo de posición, así que queda fuera de este contrato.
- **(18) El catálogo de rutas y paradas.** Es el atajo que nombramos en `cierre.md`: hoy las paradas son simuladas.

### Cambios posteriores a la prueba

- **(15) `actualizado_en` de la vista de ruta.** El agente no sabía si era la hora del cálculo o del último reporte. Ahora `GET /rutas/{rutaId}/buses` dice que es el timestamp de captura más reciente entre los buses de la vista, o la hora del servidor si no hay buses.
- **(5) Reintento ante un 503.** El agente supuso que reintentar era seguro, pero no sabía cuándo. Ahora el 503 de `POST /posiciones` trae `Retry-After` y aclara que, si el reintento llega con más de 180 s de atraso, responde 422, porque el primer intento nunca quedó registrado.
- **(9) La alerta `SIN_REPORTAR`.** El agente no sabía cuándo se genera ni qué `evento_id` lleva. Ahora `AlertaActiva` dice que se genera cuando un bus pasa más de 20 s sin reportar, que no trae `evento` y que por eso no aparece al filtrar por `evento_id`. `evento` ya no es obligatorio para todas las alertas.

## Límites de la prueba

La prueba revisa si el contrato es claro y completo, no si el sistema está integrado. El agente pudo recorrer la tarea completa: los reintentos, la posición del bus, la única alerta y la respuesta "sin estimación" para Ana. Lo que tuvo que suponer muestra dónde el contrato no era claro.
