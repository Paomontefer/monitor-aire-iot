# Monitor de Anomalías en Sensores IoT (Calidad del Aire)

## Problema de Negocio
Supervisar los niveles de contaminación del aire (PM2.5) en distintas zonas urbanas (Norte, Sur y Centro), aislando y descartando fallos técnicos de los sensores (valores nulos `None` o negativos `-999.0`) para obtener estadísticas limpias y alertas confiables.

## Métricas Calculadas
* **Promedio de PM2.5 por Zona:** Calculado exclusivamente con lecturas válidas (`>= 0`).
* **Clasificación de Alertas:** Identificación de horas donde el valor superó el límite seguro de `50.0 µg/m³` (Alerta Moderada: 50 a 100 | Alerta Crítica: mayor a 100).

## Principales Hallazgos
* Se filtró eficazmente el fallo técnico del sensor `S_SUR` (`-999.0` y `None`).
* Se detectó una **alerta crítica** en `S_NORTE` a las 10:00 AM (`185.0 µg/m³`).
* La zona `S_CENTRO` presentó contaminación moderada sostenida a las 09:00 y 10:00 AM.

## Cómo Ejecutar
Ejecuta en tu terminal:
