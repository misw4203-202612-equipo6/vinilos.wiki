[Inicio](Home) | [Inception](Inception) | [Sprint 1](Sprint-1) | [Sprint 2](Sprint-2)

## Objetivo del Sprint 3

Completar las funcionalidades de gestión de colección de la aplicación Vinilos, cerrar la historia pendiente del Sprint 2 e implementar las actividades técnicas de cierre del MVP: análisis de accesibilidad, pruebas de reconocimiento, perfilamiento de desempeño en dispositivo físico y suite de regresión integral.

## Historias de usuario del Sprint 3

| ID    | Historia                                        | Puntos |
|-------|-------------------------------------------------|--------|
| HU11  | Agregar álbum a coleccionista                   | 5      |
| HU15  | Agregar un álbum a un artista                   | 5      |
| AT04  | Análisis de accesibilidad integral              | 3      |
| AT05  | Pruebas de reconocimiento                       | 3      |
| AT06  | Perfilamiento de desempeño en dispositivo físico| 3      |
| AT07  | Suite de regresión de cierre MVP                | 2      |

**Total puntos Sprint 3:** 21

## Planeación

- **Duración:** 2 semanas (Semana 7 y Semana 8)
- **Criterio de terminado (DoD):** Historia implementada, pruebas automatizadas ejecutadas sin fallo en flujos críticos, defectos registrados como issues, código integrado en rama de sprint mediante Pull Request revisado. Para actividades técnicas: informe publicado en wiki con evidencia reproducible.

## Evidencia entrega producto – Sprint 3 - Versión 2.0.0

https://github.com/misw4203-202612-equipo6/vinilos/releases

https://github.com/user-attachments/assets/38d2dbe4-2763-4c7d-aaa6-d290bdf8548d


## Burn down chart

<img width="1089" height="590" alt="burndown chart" src="https://github.com/user-attachments/assets/7d018c70-9001-439b-b2c4-e114538eec86" />

## Análisis del Burn down chart – Sprint 3

El burn down chart del Sprint 3 evidencia que el equipo inició con un total planificado de **21 puntos**, correspondientes a dos historias funcionales y cuatro actividades técnicas de cierre del MVP. El avance durante la primera semana estuvo centrado en el cierre de las historias funcionales, mientras que la segunda semana concentró el esfuerzo en las actividades de calidad: accesibilidad, pruebas de reconocimiento, perfilamiento y regresión.

La distribución del trabajo resultó más equilibrada respecto a sprints anteriores, con cierre de historias funcionales en los primeros días y ejecución de actividades técnicas de forma paralela. El sprint cerró con todos los puntos completados, lo que representa una mejora notable en la predictibilidad del equipo.

En comparación con el Sprint 2, se observa un avance más constante a lo largo de las dos semanas y una mejor anticipación en el cierre de tareas, evitando la acumulación de trabajo hacia el final del sprint.

## Reflexión del Sprint 3

El Sprint 3 marcó el cierre del MVP de la aplicación Vinilos, completando las funcionalidades de gestión de colección para coleccionistas y consolidando la calidad del producto mediante análisis de accesibilidad, perfilamiento y regresión integral.

**Lo que funcionó bien:**
- Se retomó y cerró exitosamente la historia pendiente del Sprint 2 (HU15).
- La implementación de HU11 (agregar álbum a coleccionista) siguió fielmente la arquitectura MVVM establecida.
- El análisis de accesibilidad permitió identificar y corregir problemas de contraste e identificadores duplicados en múltiples pantallas.
- Las pruebas de reconocimiento (monkey testing) y la suite de regresión validaron la estabilidad del producto antes del release final.
- El perfilamiento en dispositivo físico aportó evidencia concreta sobre el comportamiento en condiciones reales.

**Oportunidades de mejora identificadas:**
- Algunos hallazgos de accesibilidad residuales (textos en imágenes de portadas de terceros) no son corregibles sin anotación manual por ítem.
- El tiempo invertido en actividades técnicas de cierre evidencia que este esfuerzo debería distribuirse a lo largo de todos los sprints.

**Cierre del MVP:**
- Todas las historias planificadas para los tres sprints fueron entregadas.
- La base de código queda con cobertura de pruebas automatizadas sobre los flujos críticos.
- El producto cumple con los criterios mínimos de accesibilidad validados con Accessibility Scanner en dispositivo físico (Xiaomi Mi A3 · Android 11).