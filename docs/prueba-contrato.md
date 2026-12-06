# Prueba del contrato con un agente

## Tarea entregada al agente

> El GPS del bus `bus-42` de `ruta-1` capturó esta posición: timestamp `2026-12-06T14:10:00Z`, latitud `7.8891`, longitud `-72.4967`, velocidad `0 km/h` y estado `DETENIDO`. El Gateway recibió el primer intento a las `14:10:03Z`, pero el GPS no recibió la respuesta y reintentó el mismo cuerpo a las `14:10:08Z`. El operador quiere comprobar la posición vigente del bus y verificar que haya una sola alerta activa asociada a ese reporte.

## Método

Se inició una conversación independiente y se entregaron únicamente `docs/openapi.yaml` y la tarea anterior. El agente no recibió el caso, la visión, los ADR ni el código del proyecto. Se conservó su análisis para identificar qué debía aclarar el contrato.

## Respuesta del agente

### Secuencia de peticiones

1. Enviar el cuerpo completo con `POST http://localhost:3001/posiciones` a las 14:10:03Z. Como el GPS no obtuvo la respuesta, reenviar el mismo cuerpo a las 14:10:08Z. El contrato espera `202` y el mismo `evento_id`; la segunda petición no debe producir efectos duplicados. El agente derivó como ejemplo `bus-42:2026-12-06T14:10:00Z`.
2. Consultar `GET http://localhost:3002/buses/bus-42` y comparar timestamp, coordenadas, velocidad y estado con el reporte capturado.
3. Consultar `GET http://localhost:3004/alertas/activas?bus_id=bus-42&evento_id=<evento_id>`. El agente propone verificar que haya una sola alerta asociada a ese reporte.

### Vacíos que encontró

- El ejemplo de `evento_id` sugería `bus_id:timestamp`, pero el contrato no explicaba formalmente la codificación.
- No estaba explícito que `DETENIDO` se convierta en una alerta `BUS_DETENIDO`, ni cuándo estaría disponible después de aceptar la posición.
- El YAML indicaba que filtros, deduplicación y la ventana temporal aún no estaban implementados; por eso el resultado contractual no garantiza el comportamiento de la versión desplegada.

## Suposiciones, vacíos y cambios

| Qué supuso el agente | Qué le faltaba al contrato | Qué cambiamos |
|---|---|---|
| Que la identidad de la posición se construía como `bus-42:timestamp`, por el ejemplo del esquema. | Faltaba declarar formalmente el formato estable de la clave usada en reintentos y consultas. | Especificamos `evento_id = bus_id:timestamp`, incluyendo el separador y un ejemplo concreto en el esquema de la respuesta `202`. |
| Que un evento `DETENIDO` se convierte en una alerta `BUS_DETENIDO`, pero no sabía cuándo consultarla. | Faltaban la regla de mapeo de estado a alerta y el plazo de propagación asíncrona. | En `GET /alertas/activas` definimos esa relación, una sola alerta activa por `evento_id` y una meta de aparición de hasta 15 segundos; también aclaramos que `200 []` dentro de ese plazo puede significar que el consumidor aún procesa el evento. |
| Que las promesas de deduplicación y ventana temporal se cumplirían en el sistema desplegado. | El contrato podía confundirse con comportamiento ya implementado. | Marcamos en las descripciones de `POST /posiciones` y `GET /alertas/activas` los filtros y reglas temporales aún pendientes en el Gateway y los consumidores; la especificación es el contrato objetivo, no evidencia de que el código ya los garantice. |

## Límites de la prueba

La prueba revisa claridad y cobertura del contrato, no integración. La respuesta del agente mostró que puede recorrer la ingesta, buscar una posición puntual y correlacionar la alerta; también dejó visible que las garantías nuevas aún requieren implementación.
