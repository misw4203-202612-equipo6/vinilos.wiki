# 1. Aplicación bajo pruebas

## 1.1 Nombre de la aplicación
Vinilos

## 1.2 Version
La estrategia de pruebas se ejecutará sobre la primera versión de la aplicación y las posteriores.

## 1.3 Descripción
Vinilos es una aplicación móvil que permite a los usuarios registrarse como coleccionistas de álbumes musicales, gestionar sus colecciones y explorar las de otros usuarios.

La aplicación facilita la consulta de información sobre álbumes, artistas y coleccionistas, así como la creación y asociación de contenido entre estos elementos. Además, incorpora funcionalidades sociales como la posibilidad de marcar álbumes como favoritos y realizar comentarios, promoviendo la interacción entre usuarios y el descubrimiento de música a través de la comunidad.

Desde el punto de vista de calidad, se trata de una aplicación centrada en la experiencia del usuario, donde la consistencia de la información, la estabilidad de la interfaz y la correcta navegación entre entidades (álbumes, artistas y coleccionistas) son aspectos críticos.

## 1.4 Funcionalidades core
Las funcionalidades core de la aplicación son:

### 1.4.1 Consulta de información
- Consultar catálogo de álbumes 
- Consultar listado de artistas
- Consultar información detallada de un artista
- Consultar listado de coleccionistas
- Consultar información detallada de coleccionistas 

### 1.4.2 Gestión de contenido
- Crear álbum
- Asociar tracks con un álbum 
- Agregar artistas favoritos 

### 1.4.3 Interacción y relaciones
- Agregar álbum a coleccionista 
- Asociar álbum a un artista

## 1.5 Diagrama de arquitectura
- [Diseño arquitectónico](https://github.com/misw4203-202612-equipo6/vinilos/wiki/Documento-y-dise%C3%B1o-arquitect%C3%B3nico)

## 1.6 Diagrama de contexto
- [Diseño arquitectónico](https://github.com/misw4203-202612-equipo6/vinilos/wiki/Documento-y-dise%C3%B1o-arquitect%C3%B3nico)

## 1.7 Modelo de datos
- [Diseño arquitectónico](https://github.com/misw4203-202612-equipo6/vinilos/wiki/Documento-y-dise%C3%B1o-arquitect%C3%B3nico)

## 1.8 Modelo de GUI
- [Wireframe](https://github.com/user-attachments/files/26338043/wireframe.pdf)

# 2. Contexto de la estrategia de pruebas

Dado que el backend de la aplicación es provisto por un equipo externo, esta estrategia de pruebas se enfoca principalmente en asegurar la calidad del frontend de la aplicación móvil, el cual es responsabilidad directa del equipo de desarrollo actual.

En este contexto, los principales riesgos identificados están asociados a la interacción del usuario con la interfaz, la correcta visualización de la información y la integridad de los flujos funcionales desde la perspectiva del cliente.

Por lo tanto, la calidad de la aplicación se evaluará principalmente en función de los siguientes atributos:

- **Correctitud funcional en el cliente:** Se busca garantizar que todas las funcionalidades disponibles en la aplicación (consulta, creación y asociación de entidades) se comporten de acuerdo con lo esperado desde el punto de vista del usuario, independientemente de la lógica interna del backend.
- **Estabilidad de la aplicación:** Se prioriza la detección de fallos críticos como cierres inesperados (crashes), bloqueos o comportamientos erráticos durante la interacción con la aplicación.
- **Consistencia de la interfaz gráfica (GUI):** Se busca asegurar que la interfaz de usuario se mantenga consistente a lo largo de las diferentes pantallas, evitando errores visuales, problemas de renderizado o cambios no intencionados entre versiones.
- **Navegación y experiencia de usuario:** Se evaluará que los flujos de navegación entre las diferentes funcionalidades (álbumes, artistas y coleccionistas) sean claros, intuitivos y libres de errores, garantizando una experiencia fluida para el usuario final.
- **Manejo adecuado de datos provenientes del backend:** Aunque la lógica del backend no es objeto de validación directa, se verificará que la aplicación maneje correctamente las respuestas recibidas, incluyendo escenarios como:
  - Datos incompletos
  - Respuestas inesperadas
  - Errores de red

## 2.1 Objetivos

El propósito de esta estrategia de pruebas es definir un enfoque estructurado que permita evaluar y asegurar la calidad del frontend de la aplicación móvil Vinilos, priorizando la correcta funcionalidad, la estabilidad y la experiencia de usuario.

Para lograr este propósito, se plantean los siguientes objetivos:

- **Construir una línea base de conocimiento de la aplicación:** Comprender el comportamiento general de las funcionalidades principales de la aplicación mediante la ejecución de pruebas exploratorias manuales, con el fin de identificar escenarios relevantes de prueba y posibles defectos tempranos.
- **Definir y consolidar escenarios de prueba E2E:** Identificar, estructurar y documentar escenarios de prueba que cubran los flujos críticos de la aplicación, incluyendo funcionalidades de consulta, creación y asociación de entidades (álbumes, artistas y coleccionistas).
- **Validar el comportamiento funcional del sistema:** Ejecutar pruebas E2E manuales que permitan verificar que la aplicación cumple con los requerimientos funcionales desde la perspectiva del usuario final, asegurando la correcta interacción entre las diferentes pantallas y componentes.
- **Implementar pruebas automatizadas para regresión:** Diseñar e implementar pruebas automatizadas utilizando Compose UI Test (herramienta oficial de Android) sobre los flujos críticos de la aplicación, con el objetivo de detectar regresiones y validar de manera continua la estabilidad del sistema en nuevas versiones.
- **Detectar defectos en la interfaz y experiencia de usuario:** Identificar problemas relacionados con la interfaz gráfica, la navegación y la interacción del usuario, priorizando la detección de errores que afecten la usabilidad y la consistencia visual de la aplicación.
- **Garantizar la estabilidad de la aplicación:** Evaluar el comportamiento de la aplicación ante diferentes escenarios de uso, con el fin de detectar fallos críticos como cierres inesperados, bloqueos o comportamientos inconsistentes.
- **Evaluar la accesibilidad de la aplicación:** A partir del Sprint 3, ejecutar el análisis de accesibilidad con Accessibility Scanner sobre los flujos de las 8 historias del MVP, identificar hallazgos por severidad y corregir los críticos antes del release final.
- **Ejecutar pruebas de reconocimiento:** Complementar la cobertura de pruebas mediante sesiones de reconocimiento aleatorio y de exploración sistemática, con el fin de detectar defectos no cubiertos por los casos E2E formales y ampliar la cobertura funcional antes del cierre del MVP.

## 2.2 Duración de la iteración de pruebas

La ejecución de la estrategia de pruebas para la aplicación Vinilos se realizará de manera iterativa, alineada con los sprints del proyecto.
Cada iteración de pruebas tendrá una duración equivalente al sprint. No obstante, la ejecución formal de las pruebas se llevará a cabo sobre una versión candidata a liberación (release candidate) que integre las funcionalidades desarrolladas durante la iteración.
Durante cada iteración se contemplan las siguientes fases:
- **Fase inicial:** pruebas exploratorias manuales para comprender las nuevas funcionalidades e identificar escenarios de prueba. 
- **Fase intermedia:** definición de casos de prueba E2E y su implementación en pruebas automatizadas utilizando Compose UI Test (herramienta oficial de Android). 
- **Fase final (sobre release candidate):** ejecución de pruebas E2E manuales y pruebas automatizadas con Compose UI Test (herramienta oficial de Android) para validar la funcionalidad y detectar regresiones antes de la liberación. 

Este enfoque permite validar la aplicación sobre versiones estables, asegurando la calidad antes de cada release.

## 2.3 Presupuesto de pruebas

La ejecución de esta estrategia de pruebas estará a cargo del mismo equipo de desarrollo; por esta razón, no es necesario definir un presupuesto específico para su implementación. No obstante, en esta sección se presentan los recursos que serán usados para llevarla a cabo, omitiendo la información asociada a costos de adquisición o contratación de recursos.

### 2.3.1 Recursos humanos

- **Recurso:** QA tester de aplicaciones móviles
- **Cantidad:** 4
- **Justificación:** El uso de estos recursos humanos es esencial, ya que permite el diseño, la ejecución y el análisis de resultados de la estrategia de pruebas aplicada a la aplicación bajo pruebas (ABP). Cada ingeniero contará con una disponibilidad de 12 horas semanales, destinadas a la ejecución de pruebas exploratorias, pruebas E2E manuales y la implementación de pruebas automatizadas con Compose UI Test (herramienta oficial de Android).

### 2.3.2 Recursos computacionales
- **Recurso:** Computador personal con capacidades para desarrollo Android
- **Cantidad:** 4
- **Justificación:** Se requieren cuatro computadores personales que cuenten con las prestaciones necesarias para ejecutar Android Studio de manera adecuada, incluyendo la ejecución de emuladores, pruebas automatizadas con Compose UI Test (herramienta oficial de Android) y demás herramientas asociadas al desarrollo y pruebas de aplicaciones móviles. Este recurso es fundamental para garantizar que los ingenieros puedan desarrollar, ejecutar y validar la estrategia de pruebas sin limitaciones técnicas.

## 2.4 TNT (Técnicas, Niveles y Tipos) de pruebas

La estrategia de pruebas para la aplicación Vinilos se basa en la combinación de técnicas estáticas y dinámicas, ejecutadas mediante pruebas manuales y automatizadas, con un enfoque principal en pruebas de sistema de extremo a extremo (E2E).
Este enfoque permite validar el comportamiento de la aplicación desde la perspectiva del usuario final, priorizando la detección de defectos en la interfaz gráfica, la navegación y la interacción con los servicios backend.

### 2.4.1 Técnicas de prueba

### 2.4.1.1 Técnicas estáticas 

Se emplearán técnicas de análisis estático con el objetivo de identificar defectos en el código sin necesidad de ejecutar la aplicación. Uso de herramientas como LINT para detectar: 

- Problemas de calidad de código 
- Posibles errores de UI 
- Problemas de rendimiento y accesibilidad

Estas técnicas permiten prevenir defectos antes de la ejecución de pruebas dinámicas.

### 2.4.1.2 Técnicas dinámicas 

Se emplearán pruebas que requieren la ejecución de la aplicación para validar su comportamiento en tiempo de ejecución. Estas pruebas estarán orientadas principalmente a la validación funcional, la estabilidad y la experiencia de usuario.

### 2.4.2 Niveles de prueba

### 2.4.2.1 Pruebas de sistema 

El enfoque principal de la estrategia se centra en pruebas de sistema, donde la aplicación es evaluada como un todo, validando los flujos completos de usuario. Esto es coherente con la naturaleza de la aplicación, ya que el backend es externo y el mayor riesgo está en la integración UI + consumo de servicios.

### 2.4.3 Tipos de prueba

### 2.4.3.1 Pruebas exploratorias (manuales)
Se realizarán pruebas exploratorias manuales con el objetivo de:
- Entender el comportamiento general de la aplicación 
- Identificar escenarios de prueba relevantes 
- Detectar defectos no previstos en los flujos de usuario 
Estas pruebas serán especialmente útiles en etapas tempranas.

### 2.4.3.1 Pruebas funcionales E2E (manuales)
Se definirán y ejecutarán escenarios de prueba que validen los flujos completos de la aplicación, tales como:
- Consultar álbumes, artistas y coleccionistas 
- Crear álbumes 
- Asociar entidades (tracks, artistas, colecciones) 
Estas pruebas permiten validar que la aplicación cumple con los requerimientos funcionales desde la perspectiva del usuario.

### 2.4.3.2 Pruebas funcionales E2E (automatizadas)
Se implementarán pruebas automatizadas utilizando Compose UI Test (herramienta oficial de Android), con el objetivo de:
- Ejecutar de forma repetible los flujos críticos 
- Detectar regresiones en nuevas versiones 
- Reducir el esfuerzo manual en pruebas repetitivas 
Estas pruebas incluirán:
- Validaciones positivas (flujos esperados) 
- Validaciones negativas (manejo de errores, inputs inválidos) 

### 2.4.3.3 Pruebas de estabilidad (enfoque en crashes)
Se evaluará la estabilidad de la aplicación mediante la ejecución repetida de flujos y pruebas exploratorias, buscando identificar:
- Cierres inesperados 
- Bloqueos 
- Comportamientos inconsistentes 

### 2.4.3.4 Pruebas de interfaz gráfica (GUI)
Se validará la correcta visualización de los componentes de la interfaz, incluyendo:
- Renderizado correcto de listas y detalles 
- Consistencia entre pantallas 
- Comportamiento visual ante cambios de datos

### 2.4.3.5 Pruebas de accesibilidad (Sprint 3)
A partir del Sprint 3, se ejecutarán pruebas de accesibilidad sobre las pantallas del MVP utilizando Accessibility Scanner. El objetivo es verificar que la aplicación cumple buenas prácticas de diseño universal, evaluando:
- Etiquetas de contenido (`contentDescription`) presentes en todos los elementos interactivos
- Relación de contraste de texto y componentes visuales
- Tamaño mínimo de objetivos táctiles (48 dp recomendado)
- Orden de foco y compatibilidad con lectores de pantalla (TalkBack)

Los hallazgos serán documentados como issues en GitHub con etiqueta `accesibilidad` y clasificados por severidad.

### 2.4.3.6 Pruebas de reconocimiento (Sprint 3)
Se ejecutarán dos modalidades de pruebas de reconocimiento como complemento a la cobertura E2E formal:

- **Aleatorias:** el tester navega la aplicación sin guión previo, registrando rutas, datos usados y anomalías encontradas.
- **Exploración sistemática:** se definen categorías de exploración (flujos de datos, estados de error, navegación inversa, rotación de pantalla, etc.) y se recorre cada categoría de forma deliberada.

Ambas modalidades se documentan en un inventario de sesiones y los defectos detectados se reportan como issues en GitHub.

## 2.5 Distribución de esfuerzo

La distribución del esfuerzo en la estrategia de pruebas para la aplicación Vinilos se centra en la validación del frontend, con un enfoque en la interfaz gráfica (GUI), la navegación y los flujos funcionales desde la perspectiva del usuario.
Como se ha definido previamente, la estrategia combina pruebas exploratorias manuales, pruebas funcionales E2E manuales y pruebas automatizadas con Compose UI Test (herramienta oficial de Android). Sin embargo, el esfuerzo no se distribuye de manera uniforme entre estas actividades.
En una primera etapa, se realizarán pruebas exploratorias manuales, las cuales representarán un porcentaje menor del esfuerzo total. Estas pruebas tienen como objetivo construir una línea base de conocimiento sobre el comportamiento de la aplicación, identificar escenarios relevantes y descubrir posibles defectos en etapas tempranas. Adicionalmente, permitirán definir los casos de prueba que posteriormente serán formalizados.
Posteriormente, una parte significativa del esfuerzo se destinará a la ejecución de pruebas funcionales E2E manuales, las cuales constituyen el principal mecanismo de validación de la aplicación. Estas pruebas cubrirán los flujos críticos relacionados con la consulta, creación y asociación de entidades (álbumes, artistas y coleccionistas), asegurando que la aplicación cumple con los requerimientos funcionales desde el punto de vista del usuario.
Finalmente, se destinará un esfuerzo considerable a la implementación y ejecución de pruebas automatizadas con Compose UI Test (herramienta oficial de Android), enfocadas en los flujos críticos previamente identificados. Estas pruebas permitirán validar de forma repetible nuevas versiones de la aplicación, detectar regresiones y garantizar la estabilidad del sistema a lo largo del tiempo.
A diferencia de estrategias más orientadas a automatización masiva, en este caso la automatización se aplicará de manera selectiva, priorizando escenarios estables y de alto impacto, mientras que la validación funcional seguirá dependiendo en gran medida de la ejecución manual.
A partir del Sprint 3, la distribución incorpora esfuerzo dedicado a pruebas de accesibilidad y pruebas de reconocimiento (aleatorias y de exploración sistemática), exigidas para la entrega del MVP final.

| Nivel   | Tipo de prueba                                       | Técnica       | Herramienta                                | Objetivo                                                                               | Esfuerzo |
|---------|------------------------------------------------------|---------------|--------------------------------------------|----------------------------------------------------------------------------------------|----------|
| Sistema | Exploratorias                                        | Manual        | N/A                                        | Comprender la aplicación, descubrir escenarios y detectar defectos tempranos           | 10%      |
| Sistema | Funcional E2E (flujos principales)                   | Manual        | N/A                                        | Validar funcionalidades desde la perspectiva del usuario final                         | 35%      |
| Sistema | Funcional E2E (flujos críticos)                      | Automatizada  | Compose UI Test (herramienta oficial de Android) | Detectar regresiones y validar comportamiento en nuevas versiones                | 25%      |
| Sistema | Validaciones negativas                               | Automatizada  | Compose UI Test (herramienta oficial de Android) | Verificar manejo de errores y entradas inválidas                                 | 5%       |
| Sistema | Accesibilidad (Sprint 3)                             | Manual        | Accessibility Scanner                      | Identificar hallazgos de accesibilidad en pantallas del MVP y corregir críticos        | 15%      |
| Sistema | Reconocimiento – aleatorio y sistemático (Sprint 3)  | Manual        | N/A                                        | Ampliar cobertura con exploración no guionizada y por categorías                       | 10%      |

## 3. Estrategia de ejecución
La ejecución de las pruebas para la aplicación Vinilos se realizará mediante un enfoque iterativo, combinando pruebas manuales y automatizadas a lo largo del ciclo de desarrollo, con énfasis en la validación de flujos funcionales desde la perspectiva del usuario.

### 3.1 Enfoque general
La estrategia de ejecución se divide en tres etapas principales:

### 3.1.1 Exploración inicial

En esta etapa se ejecutarán pruebas exploratorias manuales con el objetivo de:
- Comprender el comportamiento de nuevas funcionalidades 
- Identificar escenarios relevantes de prueba 
- Detectar defectos tempranos en la interfaz y navegación 

Estas pruebas se realizarán principalmente al inicio de cada funcionalidad o sprint.

### 3.1.2 Validación funcional (E2E manual)

Una vez identificados los escenarios relevantes, se definirán y ejecutarán casos de prueba E2E manuales que cubran los flujos principales de la aplicación.
Estos incluirán:
- Flujos de consulta (álbumes, artistas, coleccionistas) 
- Flujos de creación (crear álbum, asociar entidades) 
- Navegación entre pantallas 

El objetivo es validar que la aplicación cumple con los requerimientos funcionales desde el punto de vista del usuario final.

### 3.1.3 Automatización de regresión (Compose UI Test (herramienta oficial de Android))

Los flujos críticos identificados durante las pruebas manuales serán automatizados utilizando Compose UI Test (herramienta oficial de Android), con el fin de:
- Validar rápidamente nuevas versiones de la aplicación 
- Detectar regresiones 
- Reducir el esfuerzo manual en pruebas repetitivas 

La automatización se enfocará en escenarios estables y de alta prioridad.

### 3.2 Frecuencia de ejecución
Las pruebas se ejecutarán de la siguiente manera:
- Pruebas exploratorias: al inicio de cada nueva funcionalidad o cambio relevante 
- Pruebas E2E manuales: en cada iteración antes de liberar una versión 
- Pruebas automatizadas: en cada nueva build candidata a release 

### 3.3 Ambientes de prueba
Las pruebas se ejecutarán en los siguientes entornos:
- Emuladores Android: para pruebas rápidas y ejecución de pruebas automatizadas 
- Dispositivos físicos: para validar comportamiento real en condiciones de uso (rendimiento, UI, interacción)

### 3.4 Gestión de defectos
Los defectos identificados durante la ejecución de pruebas serán registrados y clasificados según su severidad:
- Críticos: bloquean funcionalidades principales 
- Mayores: afectan funcionalidades importantes 
- Menores: problemas visuales o de bajo impacto 

Estos defectos deberán ser corregidos antes de la liberación de nuevas versiones, dependiendo de su severidad.

### 3.5 Criterios de inicio y fin
Con el fin de asegurar la calidad antes de cada liberación, se definen criterios que determinan cuándo iniciar y cuándo finalizar el proceso de pruebas para cada release de la aplicación.

### 3.5.1 Criterios de inicio

Las pruebas podrán iniciar cuando se cumplan las siguientes condiciones:
- Existe una versión candidata (build) estable de la aplicación 
- Las funcionalidades del sprint han sido implementadas en el frontend 
- La aplicación es instalable y ejecutable en el entorno de prueba 
- Los servicios backend necesarios están disponibles 
- No existen defectos críticos conocidos que impidan la ejecución de pruebas 

### 3.5.2 Criterios de fin

Las pruebas se considerarán finalizadas cuando se cumplan las siguientes condiciones:
- Se han ejecutado los casos de prueba E2E definidos para las funcionalidades del release 
- No existen defectos de severidad crítica abiertos 
- Los defectos de severidad mayor han sido corregidos o documentados con un plan de acción 
- Las pruebas automatizadas (Compose UI Test (herramienta oficial de Android)) se ejecutan sin fallos en los flujos críticos   
- La aplicación presenta un comportamiento estable (sin crashes en escenarios principales)
- *(Sprint 3)* Se han ejecutado las pruebas de reconocimiento aleatorias y de exploración sistemática definidas para el sprint
- *(Sprint 3)* Se ha ejecutado el análisis de accesibilidad con Accessibility Scanner sobre las pantallas del MVP
- *(Sprint 3)* Los hallazgos de accesibilidad de severidad crítica han sido corregidos antes del release

### 3.6 Duración de la ejecución de las pruebas
La ejecución de pruebas se realizará durante la segunda semana de cada sprint, sobre la versión candidata a release. Las pruebas automatizadas con Compose UI Test se ejecutarán al integrar cambios en la rama principal del sprint, mediante Pull Request. Las pruebas manuales E2E y el análisis de desempeño se realizarán en los últimos tres días antes del cierre del sprint.

### 3.7 Herramientas de prueba
Para la ejecución de la estrategia de pruebas de la aplicación Vinilos se utilizarán herramientas que soportan tanto la automatización de pruebas como la gestión de defectos.

### 3.7.1 Automatización de pruebas

Se utilizará Compose UI Test (herramienta oficial de Android) como herramienta principal para la automatización de pruebas E2E en la aplicación móvil.
Esta herramienta permitirá:

- Automatizar flujos críticos de la aplicación 
- Validar el comportamiento de la interfaz de usuario 
- Ejecutar pruebas de regresión de manera repetible 
- Detectar defectos introducidos en nuevas versiones 

### 3.7.2 Gestión de defectos

Se utilizará GitHub Issues para el registro, seguimiento y control de defectos identificados durante la ejecución de pruebas. A través de esta herramienta se podrá:
- Registrar bugs encontrados durante pruebas manuales y automatizadas 
- Clasificar defectos por severidad 
- Hacer seguimiento a su resolución 
- Mantener trazabilidad entre defectos y funcionalidades

### 3.7.3 Análisis de accesibilidad

A partir del Sprint 3 se utilizará **Accessibility Scanner** (aplicación de Google para Android) para detectar problemas de accesibilidad en la interfaz de la aplicación. Esta herramienta permite:
- Analizar la pantalla activa e identificar problemas de contraste, etiquetas faltantes y tamaño de objetivos táctiles
- Generar un reporte de hallazgos clasificados por tipo y severidad
- Complementar el análisis estático de LINT con validación en tiempo de ejecución sobre el dispositivo

Los resultados serán reportados como issues en GitHub con la etiqueta `accesibilidad`.

## 3.8 Análisis de desempeño y perfilamiento

A partir del Sprint 2, la estrategia de pruebas incorpora actividades de análisis de desempeño orientadas a detectar problemas de rendimiento, uso excesivo de memoria y bloqueos del hilo principal (ANRs) en la aplicación. orientadas a detectar problemas de rendimiento, uso excesivo de memoria y bloqueos del hilo principal (ANRs) en la aplicación.

### 3.8.1 Herramienta

Se utilizará **Android Profiler** (incluido en Android Studio) para la recolección de métricas en tiempo de ejecución. Las dimensiones evaluadas son:

- **CPU:** tiempo de procesamiento por operación; detección de trabajo en el hilo principal.
- **Memoria:** consumo de heap, detección de fugas de memoria (memory leaks) durante la navegación entre pantallas.
- **Red:** latencia y tamaño de respuestas en el consumo de la API REST.

### 3.8.2 Dispositivos de perfilamiento

El análisis se realizará sobre tres dispositivos físicos Android con versiones y características distintas, con el objetivo de detectar variaciones de comportamiento según el hardware. Los dispositivos serán registrados en el reporte de desempeño al momento de la ejecución.

| # | Dispositivo | Versión Android | Notas |
|---|-------------|-----------------|-------|
| 1 | _Completar_ | _Completar_     |       |
| 2 | _Completar_ | _Completar_     |       |
| 3 | _Completar_ | _Completar_     |       |

### 3.8.3 Prevención de ANRs

Se verificará que todas las operaciones de red y acceso a datos sean ejecutadas fuera del hilo principal, haciendo uso de coroutines (`viewModelScope.launch`, `Dispatchers.IO`). Cualquier operación bloqueante detectada en el hilo principal será registrada como defecto.

### 3.8.4 Micro-optimizaciones y manejo de memoria

- Se revisará el uso de `remember` y `LaunchedEffect` en composables para evitar recomposiciones innecesarias.
- Se verificará la correcta cancelación de coroutines al salir de las pantallas.
- Se utilizará **LeakCanary** o la vista de memoria de Android Profiler para confirmar que no existen fugas en el ciclo de vida de los ViewModels.

### 3.8.5 Registro de resultados

Los hallazgos relevantes del análisis de desempeño serán documentados como issues en GitHub, clasificados con la etiqueta `performance`. El reporte de resultados se adjuntará en la página del Sprint correspondiente.

## 3.9 Pruebas de accesibilidad (Sprint 3)

A partir del Sprint 3, se incorporan pruebas de accesibilidad como parte formal de la estrategia, con el objetivo de asegurar que la aplicación sigue buenas prácticas de diseño universal para todos los usuarios.

### 3.9.1 Alcance

Se analizarán las pantallas correspondientes a las 8 historias de usuario del MVP:

| Historia | Pantalla(s) |
|----------|-------------|
| HU01–HU06 | Listados y detalles de álbumes, artistas y coleccionistas |
| HU07 | Formulario de creación de álbum |
| HU08 | Gestión de tracks de un álbum |
| HU10 | Selección de artistas favoritos |
| HU11 | Agregar álbum a coleccionista |

### 3.9.2 Herramienta y criterios evaluados

Se utilizará **Accessibility Scanner** ejecutado sobre cada pantalla en un dispositivo físico. Los criterios evaluados son:

- **Etiquetas de contenido:** todos los elementos interactivos (botones, íconos, imágenes) deben tener `contentDescription` definido.
- **Contraste:** relación mínima de contraste 4.5:1 para texto normal y 3:1 para texto grande.
- **Tamaño de objetivos táctiles:** mínimo 48 × 48 dp para elementos interactivos.
- **Orden de foco:** la navegación con TalkBack debe seguir un orden lógico y comprensible.

### 3.9.3 Registro de hallazgos

- Los hallazgos se documentan como issues en GitHub con etiqueta `accesibilidad`.
- Se clasifica cada hallazgo como: **Crítico** (bloquea la interacción), **Mayor** (dificulta el uso) o **Menor** (mejora recomendada).
- Los hallazgos críticos deben corregirse antes de la PR final del MVP; los mayores antes del release.
- Se publica un reporte consolidado en la wiki del sprint con capturas de Accessibility Scanner.

## 3.10 Pruebas de reconocimiento (Sprint 3)

Se ejecutarán dos modalidades de pruebas de reconocimiento sobre builds de Sprint 3 para detectar defectos no cubiertos por los casos E2E formales.

### 3.10.1 Pruebas de reconocimiento aleatorias

El tester navega la aplicación sin guión previo, siguiendo rutas no planificadas. Por cada sesión se registra:

- Ruta navegada (pantallas visitadas en orden)
- Datos ingresados (si aplica)
- Comportamiento observado y resultado (éxito / anomalía)
- Defectos encontrados (si aplica)

Se ejecutarán mínimo **2 sesiones aleatorias** por tester antes del cierre del sprint.

### 3.10.2 Exploración sistemática

Se definen categorías de exploración predefinidas que guían al tester de forma deliberada:

| Categoría | Descripción |
|-----------|-------------|
| Flujos de datos vacíos | Navegar pantallas sin datos cargados o con respuestas vacías |
| Estados de error de red | Simular pérdida de conexión durante carga o guardado |
| Navegación inversa | Usar botón atrás y navegación al home en distintos puntos |
| Rotación de pantalla | Rotar el dispositivo en cada pantalla y verificar estado |
| Inputs extremos | Ingresar textos muy largos, caracteres especiales o campos vacíos |
| Flujos combinados | Encadenar múltiples acciones de escritura y consulta sin reiniciar |

Por cada categoría se documenta: pantallas cubiertas, pasos ejecutados, resultado y defectos detectados.

### 3.10.3 Registro y reporte

- Los defectos encontrados se reportan como issues en GitHub con etiqueta `reconocimiento`.
- El inventario de sesiones (aleatorias y sistemáticas) se publica en la wiki del sprint.
- El reporte incluye: número de sesiones, pantallas cubiertas, defectos encontrados y estado de resolución.

## 4. Resultados de las pruebas

La siguiente imagen muestran los resultados de las pruebas E2E realizadas a la aplicación:

<img width="881" height="575" alt="Screenshot 2026-05-03 at 11 50 25 PM" src="https://github.com/user-attachments/assets/8f5419f3-4967-4ac3-bb29-ced5e3dccbf7" />

