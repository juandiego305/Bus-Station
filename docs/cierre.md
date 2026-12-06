# Cierre del grupo 6

## Decisión que hoy ajustaríamos

En el ADR-001 decidimos procesar las posiciones GPS mediante eventos y separar a los consumidores. Mantendríamos esa decisión, pero hoy escribiríamos desde el inicio una política explícita para eventos desordenados en la proyección de tiempo real. Cuando redactamos el ADR sabíamos que los reportes podían llegar hasta tres minutos tarde, pero dejamos abierto si un evento viejo podía actualizar el mapa. La prueba posterior mostró que el sistema podía retroceder silenciosamente y repetir alertas. Aprendimos que el desacoplamiento por eventos no resuelve por sí solo el orden temporal. Por eso añadimos *last-write-wins* por timestamp en el ADR-003: se conserva el reporte más reciente, aunque otro haya llegado después.

## Atajo que queda

El estimador de llegadas usa una geometría de ruta simulada, con pocas paradas y distancias fijas. Lo dejamos simple para probar el procesamiento del evento y la lectura de ETA sin tener aún un catálogo real de rutas y paradas. La señal para corregirlo será integrar las rutas reales y comprobar que las llegadas calculadas correspondan a las posiciones y paradas de operación; también habrá que sustituir la prueba simulada por casos de integración con datos representativos.
