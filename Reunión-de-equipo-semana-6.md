# Reunión de equipo semana 6

## Acta de Reunión - semana 6

## Información general

• Sprint: Semana 6 (Sprint 2)
• Fecha: 04/05/2026
• Hora inicio / fin: 7:00 pm - 7:30 pm
• Medio: Zoom
• Comunicación continua: Slack (canal #vinilos-dev)

## Asistentes

• Ramón Espinosa - [e.espinosa@uniandes.edu.co](mailto:e.espinosa@uniandes.edu.co)
• Juan José Córdoba - [j.cordobav@uniandes.edu.co](mailto:j.cordobav@uniandes.edu.co)
• Héctor Melgarejo - [h.melgarejoa@uniandes.edu.co](mailto:h.melgarejoa@uniandes.edu.co)
• Diego Fernando Jojoa Salas - [d.jojoas@uniandes.edu.co](mailto:d.jojoas@uniandes.edu.co)

## Objetivo de la Reunión

Revisar los resultados del proceso de perfilamiento (AT01) y las micro-optimizaciones aplicadas, así como el estado de avance de las historias de usuario HU07, HU08 y HU10 del Sprint 2.

## Temas Tratados

• Resultados del perfilamiento con Android Studio Profiler en los tres dispositivos físicos
• Análisis de hallazgos de línea base: jank, saturación del hilo principal y picos de batería
• Micro-optimización implementada: `key = { it.id }` en `LazyColumn` y uso de `remember`
• Comparación de métricas antes y después de la optimización por dispositivo
• Estado de implementación de HU07 (Crear álbum), HU08 (Asociar tracks) y HU10 (Agregar artistas favoritos)
• Coordinación de pruebas automatizadas (Compose UI Test) para las nuevas HU
• Comunicación en Slack: seguimiento de avances y bloqueos durante la semana

## Decisiones Tomadas

• Documentar los resultados del perfilamiento en la wiki del proyecto como evidencia de la actividad técnica AT01.
• Validar la micro-optimización aplicada en `AlbumList.kt` como solución definitiva para el jank en scroll de listas.
• Continuar el desarrollo de HU07, HU08 y HU10 con pruebas automatizadas en paralelo al desarrollo.
• Priorizar HU07 (Crear álbum) y HU10 (Agregar artistas favoritos) para tener versión funcional al cierre de la semana.
• Mantener comunicación diaria en Slack para coordinación de ramas y revisión de Pull Requests.

## Tareas / Acciones

• **Diego Jojoa:** Redactar y publicar el informe técnico de perfilamiento en la wiki, incluyendo métricas por dispositivo, análisis de línea base y resultados optimizados (Fecha límite: 07/05/2026)

• **Héctor Melgarejo:** Verificar que las capturas del Profiler estén organizadas y nombradas correctamente para adjuntarlas al informe de la wiki (Fecha límite: 06/05/2026)

• **Ramón Espinosa:** Continuar desarrollo de HU07 (formulario de creación de álbum), integrar validación de campos obligatorios y prueba automatizada de flujo principal (Fecha límite: 08/05/2026)

• **Juan José Córdoba:** Avanzar en HU08 (gestión de tracks) y HU10 (artistas favoritos), implementar pruebas Compose UI Test para criterios de aceptación definidos (Fecha límite: 08/05/2026)

• **Equipo (coordinado en Slack):** Revisar y aprobar Pull Requests de micro-optimización en la rama de Sprint 2 antes del cierre de semana (Fecha límite: 06/05/2026)

• **Todos:** Actualizar estado de issues en GitHub (AT01, HU07, HU08, HU10) con avances reales al finalizar cada jornada (Fecha límite: continuo)

## Riesgos / Bloqueos

• **Riesgo:** El informe de perfilamiento requiere adjuntar capturas del Profiler en formato correcto para la wiki  
  **Acción:** Coordinar en Slack el formato y nombre de las imágenes; usar placeholders en el markdown hasta tener las capturas finales.

• **Riesgo:** HU08 (tracks) presenta mayor complejidad de implementación que las otras historias  
  **Acción:** Dividir la historia en subtareas en GitHub; priorizar el flujo básico de agregar tracks y dejar edición/eliminación como iteración siguiente si es necesario.

• **Riesgo:** Las micro-optimizaciones mejoran fluidez, pero el hardware de gama baja (Mi A3) sigue siendo limitante  
  **Acción:** Documentar la limitación física como hallazgo técnico en el informe; no escalar más la optimización en esta iteración.

• **Riesgo:** Conflictos de merge entre ramas de HU07, HU08 y HU10 si se trabajan en paralelo sin coordinación  
  **Acción:** Usar feature branches separadas por HU; sincronizar en Slack antes de crear PRs.

## Comentarios adicionales

• El perfilamiento en dispositivos físicos confirmó que los emuladores no reproducen el jank observado en hardware real; el equipo valoró positivamente haber realizado la prueba en dispositivos propios.
• La micro-optimización con `key` estable en `LazyColumn` demostró ser una mejora de bajo esfuerzo y alto impacto, especialmente visible en el Redmi Note 9 (mejora ~52% en latencia de hilo principal).
• El equipo acuerda mantener como práctica el perfilamiento sobre dispositivos reales para futuras entregas.
• Se resalta la importancia de integrar pruebas automatizadas desde el inicio de cada HU para no acumular deuda técnica al cierre del sprint.

## Próxima reunión

• Fecha: 11/05/2026
• Hora inicio / fin: 7:00 pm - 7:30 pm
• Medio: Zoom
• Observación: Seguimiento diario en Slack a las 7:00 pm; revisión de PRs el mismo día de creación.

## Evidencias

<img width="1305" height="768" alt="imagen" src="https://github.com/user-attachments/assets/582763fa-d22d-4530-aa7a-dcb13849ab5e" />

---
 
**Fecha de elaboración:** 04/05/2026
