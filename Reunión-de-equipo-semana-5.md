# Reunión de equipo semana 5

## Acta de Reunión - semana 5

## Información general

* Sprint: Semana 5 (Sprint 2)
* Fecha: 27/04/2026
* Hora inicio / fin: 7:00 pm - 7:30 pm
* Medio: Zoom
* Comunicación continua: Slack (canal #vinilos-dev)

## Asistentes

* Ramón Espinosa - [e.espinosa@uniandes.edu.co](mailto:e.espinosa@uniandes.edu.co)
* Juan José Córdoba - [j.cordobav@uniandes.edu.co](mailto:j.cordobav@uniandes.edu.co)
* Héctor Melgarejo - [h.melgarejoa@uniandes.edu.co](mailto:h.melgarejoa@uniandes.edu.co)
* Diego Fernando Jojoa Salas - [d.jojoas@uniandes.edu.co](mailto:d.jojoas@uniandes.edu.co)

## Objetivo de la reunión

Revisar la ejecución de las tareas de cierre de Sprint 1 y definir la estrategia de inicio para Sprint 2, validando la documentación actualizada y estableciendo prioridades para las nuevas funcionalidades (HU07, HU08, HU10).

## Temas tratados

* Validación del cierre de Sprint 1 y calidad de entregables
* Revisión de la retrospectiva del proyecto publicada en la wiki
* Estado de la documentación de Sprint 2 (planeación y estrategia de pruebas)
* Asignación de historias de usuario para Sprint 2 (HU07, HU08, HU10)
* Definición de actividades técnicas (AT01 - perfilamiento, AT02 - revisión técnica)
* Revisión de la estrategia de pruebas con nuevas secciones de desempeño y perfilamiento
* Selección de dispositivos físicos para pruebas de perfilamiento
* Comunicación en Slack: seguimiento de avances y resolución de bloqueos durante la semana

## Decisiones tomadas

* Iniciar Sprint 2 con enfoque en estabilidad y calidad técnica, priorizando pruebas automatizadas desde el inicio.
* Incorporar análisis de desempeño con Android Profiler en los tres dispositivos definidos como parte del proceso de calidad.
* Mantener comunicación diaria en Slack para seguimiento de avances, bloqueos y dudas técnicas.
* Crear issues de AT01 y AT02 con sub-tareas asignadas para mejorar la distribución de trabajo durante el sprint.
* Definir que las pruebas automatizadas con Compose UI Test sean obligatorias para todas las historias de usuario de Sprint 2.
* Establecer criterio de terminado (DoD) que incluya: código en rama de sprint, Pull Request revisado, pruebas automatizadas pasando, defectos documentados.

## Tareas / acciones

* **Ramón Espinosa:** Revisar issues de HU07, HU08, HU10 en GitHub con descripción detallada y criterios de aceptación

* **Hector Melgarejo:** Revisar y validar que el código de Sprint 1 compila sin errores en Android Studio en el entorno local, ejecutar pruebas de regresión básicas

* **Diego Jojoa:** Seleccionar y documentar los tres dispositivos físicos para perfilamiento (versión Android, especificaciones), instalar LeakCanary en rama de Sprint 2

* **Juan José Córdoba:** Actualizar wiki Sprint 2 con sección de reflexión de Sprint 1, validar que la estrategia de pruebas incluye sección 3.8 (desempeño) y completar sección 3.6

* **Equipo:** Realizar exploración inicial (pruebas manuales exploratorias) sobre la última versión del Sprint 1 APK, registrar hallazgos como comentarios en Slack para análisis conjunto

* **Todos:** Revisar la documentación de Sprint 2 actualizada y confirmar comprensión de objetivos, historias y actividades técnicas (Fecha límite: 03/04/2026)

## Riesgos / Bloqueos

**Riesgo:** Implementación de Compose UI Test requiere familiarización adicional del equipo  
**Acción:** Dedicar sesión de 30 minutos en Slack para compartir ejemplos de pruebas automatizadas de sprint anterior; realizar pareado inicial en primeras implementaciones.

**Riesgo:** Selección de dispositivos físicos con versiones Android dispares puede ampliar el ciclo de perfilamiento  
**Acción:** Priorizar dispositivos disponibles en el equipo; utilizar emuladores como fallback si es necesario.

**Riesgo:** Conflictos de merge si varios desarrolladores trabajan en paralelo sin coordinación clara  
**Acción:** Mantener comunicación en Slack sobre ramas en uso; usar feature branches con nomenclatura clara; revisar PRs el mismo día de creación.

**Riesgo:** Curva de aprendizaje en análisis de desempeño con Android Profiler  
**Acción:** Documentar en Slack los pasos básicos de perfilamiento; revisar documentación oficial de Android Performance Profiling.

## Comentarios adicionales

* El equipo reconoce que la comunicación continua en Slack durante Sprint 1 fue clave para resolver bloqueos rápidamente. Se mantiene este canal como medio principal de coordinación.
* La reflexión sobre Sprint 1 indica que los últimos tres días concentraron muchos cierres; Sprint 2 buscará distribuir mejor el trabajo mediante dailies informales en Slack.
* Se destaca la importancia de que las pruebas automatizadas sean implementadas en paralelo con el desarrollo, no al final del sprint.
* La adición de AT01 (perfilamiento) y AT02 (revisión técnica) en Sprint 2 refleja el compromiso del equipo con calidad y estabilidad.

## Próxima reunión

* Fecha: 04/05/2026
* Hora inicio / fin: 7:00 pm - 7:30 pm
* Medio: Zoom/Slack
* Observación: Seguimiento semanal en Slack

## Evidencias

<img width="1394" height="781" alt="imagen" src="https://github.com/user-attachments/assets/7a1497e8-d66a-4b29-988f-2424dc322a02" />

<img width="1407" height="725" alt="imagen" src="https://github.com/user-attachments/assets/1912cefc-da6e-4d10-a8d4-13d875e03ec6" />

