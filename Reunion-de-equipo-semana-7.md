# Reunion de equipo semana 7

## Acta de reunión - semana 7

## Información general

- Sprint: Semana 7 (Sprint 3)
- Fecha: 11/05/2026
- Hora inicio / fin: 7:00 pm - 7:45 pm
- Medio: Zoom
- Comunicación continua: Slack

## Asistentes

- Ramon Espinosa - [e.espinosa@uniandes.edu.co](mailto:e.espinosa@uniandes.edu.co)
- Juan Jose Cordoba - [j.cordobav@uniandes.edu.co](mailto:j.cordobav@uniandes.edu.co)
- Hector Melgarejo - [h.melgarejoa@uniandes.edu.co](mailto:h.melgarejoa@uniandes.edu.co)
- Diego Fernando Jojoa Salas - [d.jojoas@uniandes.edu.co](mailto:d.jojoas@uniandes.edu.co)

## Objetivo de la Reunion

Cerrar formalmente la iteracion 2 con una retrospectiva basada en velocidad real vs planeada, definir la planeacion de Sprint 3 para completar las 8 historias del MVP, y acordar estrategia de pruebas, accesibilidad y perfilamiento para la entrega final.

## Temas Tratados

- Revisión de avance real de Sprint 2 frente a estimacion inicial del inception.
- Definición de informacion necesaria para construir y publicar el burn down chart de la iteracion 2.
- Elaboración de reflexion retrospectiva del equipo sobre desvio de estimaciones, causas y acciones de mejora.
- Planeación de Sprint 3: ajuste de alcance y orden de implementacion de historias pendientes del MVP.
- Definición de estrategia de pruebas para Sprint 3: funcionales, regresion, E2E y pruebas de reconocimiento.
- Planeación de pruebas de reconocimiento: aleatorias y de exploracion sistematica.
- Inclusión explicita de revision de accesibilidad con Accessibility Scanner y checklist WCAG móvil aplicable.
- Planeacion de perfilamiento en dispositivos fisicos para validar consumo de memoria, ANRs y rendimiento UI.
- Reglas de trabajo GitFlow para cierre del MVP: PR obligatoria, revisión cruzada y squash and merge en rama de desarrollo.
- Requisitos de documentacion en wiki para semana 7 (estrategia de pruebas, arquitectura, micro-optimizaciones, accesibilidad y perfilamiento).

## Decisiones Tomadas

- Publicar en la wiki de Sprint 3 el burn down chart de la iteracion 2 junto con una reflexion del comportamiento del equipo.
- Mantener como obligatorio el uso de GitFlow: trabajo por feature branch, PR con reviewer y merge por squash.
- Ejecutar pruebas en paralelo al desarrollo para evitar acumulacion de deuda tecnica al final del sprint.
- Registrar defectos de pruebas E2E, reconocimiento, accesibilidad y perfilamiento como issues en GitHub.
- Consolidar evidencia de reuniones de semanas 7 y 8 (acta + capturas de coordinacion en Slack).
- Realizar coevaluacion de la iteracion 2 durante semana 7 y programar coevaluacion de iteracion 3 para semana 8.

## Tareas / Acciones

- Construir burn down chart de iteracion 2 y redactar reflexion retrospectiva para la wiki
- Actualizar la pagina de arquitectura con diagramas de clases, paquetes y componentes alineados a las 8 historias del MVP
- Consolidar estrategia de pruebas Sprint 3 con cobertura E2E, regresion, reconocimiento aleatorio/sistematico y accesibilidad
- Ejecutar y documentar perfilamiento en dispositivos fisicos (CPU, memoria, energia, main thread) y preparar reporte para wiki
- **Equipo (coordinado en Slack):** Ejecutar pruebas de reconocimiento de forma diaria sobre builds intermedias y reportar defectos como issues (Fecha limite: continuo)
- **Todos:** Diligenciar coevaluacion de iteracion 2 (semana 7) y dejar programada coevaluacion de iteracion 3 para semana 8

## Riesgos / Bloqueos

- **Riesgo:** Subestimar tiempo de cierre documental (wiki, reportes, evidencias) frente al desarrollo.
  **Acción:** Reservar una franja diaria de cierre documental y no dejar evidencia para el ultimo dia.

- **Riesgo:** Hallazgos tardíos de accesibilidad en pantallas ya integradas.
  **Acción:** Ejecutar Accessibility Scanner por historia terminada y corregir antes de crear PR final.

- **Riesgo:** Regresiones en funcionalidades de iteraciones 1 y 2 por cambios de Sprint 3.
  **Acción:** Definir suite minima de regresion y ejecutarla en cada PR relevante.

- **Riesgo:** Diferencias de rendimiento entre emulador y dispositivos físicos.
  **Acción:** Priorizar validación en dispositivos físicos y documentar cualquier limitación de hardware como hallazgo técnico.

## Comentarios adicionales

- El equipo acordó priorizar estabilidad y calidad para la entrega final, manteniendo pruebas y perfilamiento como parte del flujo diario.
- Se recuerda que la fecha de corte exige que toda evidencia en wiki y repositorio este actualizada antes de las 11:59 p. m. (GMT-5).
- Se ratifica que no se agregaran nuevas historias de negocio; solo actividades tecnicas de soporte para calidad y cierre.

## Próxima reunión

- Fecha: 18/05/2026
- Hora inicio / fin: 7:00 pm - 7:30 pm
- Medio: Zoom
- Observación: Seguimiento diario en Slack a las 7:00 pm y revision de PRs el mismo dia de creación.

## Evidencias

> _Capturas de pantalla de Slack (coordinacion diaria), enlace de burn down chart, evidencia de coevaluacion, reporte de perfilamiento y resultados de pruebas (E2E, reconocimiento y accesibilidad)._ 

---

**Fecha de elaboracion:** 11/05/2026
**Estado:** Aprobado
