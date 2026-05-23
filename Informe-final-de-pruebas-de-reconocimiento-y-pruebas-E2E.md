# Reporte de pruebas de reconocimiento - Sprint 3

## Criterios de aceptación cubiertos

| Criterio de aceptación | Estado | Evidencia en este documento |
|---|---:|---|
| Se define inventario de sesiones de prueba aleatoria y de exploración sistemática. | Cumplido | Sección 4 |
| Se documentan rutas navegadas, datos usados y resultado por sesión. | Cumplido | Secciones 5 y 6 |
| Se registran defectos encontrados como issues con evidencia reproducible. | Cumplido | Sección 7 |
| Se incluye resumen de cobertura y calidad en la wiki del sprint. | Cumplido | Secciones 8 y 9, listas para copiar a la wiki |

---

## 1. Alcance

Se ejecutaron pruebas de reconocimiento sobre la aplicación móvil **Vinilos**, usando sesiones de Monkey contenidas en el paquete `com.example.vynils` y revisión exploratoria basada en las pantallas alcanzadas durante la ejecución.

El objetivo principal fue identificar problemas de estabilidad, navegación, pantallas vacías, estados de carga indefinidos, problemas visuales y defectos funcionales que podrían no estar cubiertos por los casos E2E existentes.

---

## 2. Build bajo prueba

| Campo | Valor |
|---|---|
| Sprint | Sprint 3 |
| Aplicación | Vinilos |
| Package name | `com.example.vynils` |
| Tipo de build | Debug APK |
| Ambiente | Android Emulator |
| Herramientas | ADB, Monkey, Logcat, screenshots, exploración manual sistemática |
| Estrategia Monkey | Sesiones contenidas en la app, evitando system keys, app switch, eventos de sistema, motion y eventos aleatorios fuera del flujo principal |

---

## 3. Comando base usado

Para evitar que Monkey saliera de la aplicación o abriera elementos de sistema como la barra superior, se usó `-p com.example.vynils` y se deshabilitaron eventos de sistema.

```bash
adb shell monkey \
  -p com.example.vynils \
  --ignore-security-exceptions \
  --monitor-native-crashes \
  --pct-syskeys 0 \
  --pct-appswitch 0 \
  --pct-anyevent 0 \
  --pct-motion 0 \
  --pct-majornav 0 \
  --pct-trackball 0 \
  --pct-nav 10 \
  --pct-touch 90 \
  -s <SEED> \
  -v -v \
  <EVENT_COUNT>
```

Para las sesiones largas se agregó `--throttle 50` con el fin de disminuir la velocidad de inyección de eventos y obtener un comportamiento más cercano a interacción humana.

```bash
adb shell monkey \
  -p com.example.vynils \
  --ignore-security-exceptions \
  --monitor-native-crashes \
  --pct-syskeys 0 \
  --pct-appswitch 0 \
  --pct-anyevent 0 \
  --pct-motion 0 \
  --pct-majornav 0 \
  --pct-trackball 0 \
  --pct-nav 10 \
  --pct-touch 90 \
  --throttle 50 \
  -s <SEED> \
  -v -v \
  <EVENT_COUNT>
```

---

## 4. Inventario de sesiones ejecutadas

| ID | Tipo | Objetivo | Seed | Eventos | Resultado Monkey | Evidencia |
|---|---|---|---:|---:|---|---|
| M-001 | Monkey aleatorio básico | Validar estabilidad general inicial | 1001 | 100 | Finalizado correctamente | `M-001-contained-100-events-seed-1001.txt`, `M-001-contained-logcat.txt`, `M-001-contained-final-screen.png` |
| M-002 | Monkey aleatorio medio | Detectar fallas por navegación aleatoria | 1002 | 1,000 | Finalizado correctamente | `M-002-contained-1000-events-seed-1002.txt`, `M-002-contained-logcat.txt`, `M-002-contained-final-screen.png` |
| M-003 | Monkey con seed reproducible | Permitir repetición exacta si aparece una falla | 12345 | 1,000 | Finalizado correctamente | `M-003-contained-1000-events-seed-12345.txt`, `M-003-contained-logcat.txt`, `M-003-contained-final-screen.png` |
| M-004 | Monkey stress | Explorar comportamiento bajo mayor volumen de eventos | 5001 | 5,000 | Finalizado correctamente | `M-004-contained-5000-events-seed-5001.txt`, `M-004-contained-logcat.txt`, `M-004-contained-final-screen.png` |
| M-005 | Monkey stress extendido | Validar estabilidad en flujo extendido | 10000 | 10,000 | Finalizado correctamente | `M-005-contained-10000-events-seed-10000.txt`, `M-005-contained-logcat.txt`, `M-005-contained-final-screen.png` |
| M-006 | Monkey stress extendido | Validar navegación sostenida y drawer | 25000 | 25,000 | Finalizado correctamente | `M-006-contained-25000-events-seed-25000.txt`, `M-006-contained-logcat.txt`, `M-006-contained-final-screen.png` |

**Total de eventos inyectados:** 42,100.

---

## 5. Resumen técnico de ejecución Monkey

| ID | Eventos inyectados | Dropped keys | Dropped pointers | Dropped trackballs | Dropped flips | Dropped rotations | Tiempo reportado | Estado |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| M-001 | 100 | 0 | 0 | 0 | 0 | 0 | 10.362 s | `// Monkey finished` |
| M-002 | 1,000 | 0 | 0 | 0 | 0 | 0 | 11.611 s | `// Monkey finished` |
| M-003 | 1,000 | 0 | 0 | 0 | 0 | 0 | 12.365 s | `// Monkey finished` |
| M-004 | 5,000 | 0 | 0 | 0 | 0 | 0 | 16.513 s | `// Monkey finished` |
| M-005 | 10,000 | 0 | 0 | 0 | 0 | 0 | 273.746 s | `// Monkey finished` |
| M-006 | 25,000 | 0 | 0 | 0 | 0 | 0 | 669.310 s | `// Monkey finished` |

### Observación de estabilidad

No se observaron abortos de Monkey, ANR ni `FATAL EXCEPTION` asociados a `com.example.vynils` en los logcats entregados. Todas las sesiones terminaron con `// Monkey finished`.

Se observaron referencias a tombstones en las sesiones, pero en los logcats no aparecen como crash Java de la app ni como `FATAL EXCEPTION` del proceso `com.example.vynils`. Se recomienda limpiar tombstones antes de una próxima corrida para evitar falsos positivos:

```bash
adb shell su 0 rm -f /data/tombstones/*
# Si el emulador no permite su:
adb shell ls /data/tombstones
```

---

## 6. Rutas navegadas, datos usados y resultado por sesión

### M-001 — Monkey aleatorio básico

**Comando reproducible:**

```bash
adb shell monkey -p com.example.vynils --ignore-security-exceptions --monitor-native-crashes --pct-syskeys 0 --pct-appswitch 0 --pct-anyevent 0 --pct-motion 0 --pct-majornav 0 --pct-trackball 0 --pct-nav 10 --pct-touch 90 -s 1001 -v -v 100
```

**Rutas/pantallas alcanzadas:**

- Pantalla `Coleccionistas`.
- Bottom sheet de filtro: `Filtrar Coleccionistas`.
- Campo visible: `Nombre del coleccionista`.

**Datos usados:** datos existentes/default de la app. No se ingresaron datos manuales.

**Resultado:** sesión finalizada sin crash. La pantalla final muestra un estado de carga detrás del bottom sheet, lo cual se registra como posible problema de UX/estado de carga para validación.

**Evidencia:** `M-001-contained-final-screen.png`.

---

### M-002 — Monkey aleatorio medio

**Comando reproducible:**

```bash
adb shell monkey -p com.example.vynils --ignore-security-exceptions --monitor-native-crashes --pct-syskeys 0 --pct-appswitch 0 --pct-anyevent 0 --pct-motion 0 --pct-majornav 0 --pct-trackball 0 --pct-nav 10 --pct-touch 90 -s 1002 -v -v 1000
```

**Rutas/pantallas alcanzadas:**

- Pantalla `Artistas`.
- Header principal `Vinilos`.
- Botón de menú lateral visible.
- Botón de filtro visible.

**Datos usados:** datos existentes/default de la app.

**Resultado:** sesión finalizada sin crash. La pantalla final queda en estado de loading con spinner en `Artistas`.

**Evidencia:** `M-002-contained-final-screen.png`.

---

### M-003 — Monkey con seed reproducible

**Comando reproducible:**

```bash
adb shell monkey -p com.example.vynils --ignore-security-exceptions --monitor-native-crashes --pct-syskeys 0 --pct-appswitch 0 --pct-anyevent 0 --pct-motion 0 --pct-majornav 0 --pct-trackball 0 --pct-nav 10 --pct-touch 90 -s 12345 -v -v 1000
```

**Rutas/pantallas alcanzadas:**

- Pantalla `Agregar Álbum`.
- Campo `Nombre del álbum`.
- Selector `Artista` abierto.
- Selector de género con valor `Salsa`.
- Campos visibles: `URL de la carátula`, `Fecha de lanzamiento (YYYY-MM-DD)`, `Sello discográfico`, `Descripción`.

**Datos usados:** datos existentes/default. El selector de artista muestra al menos `Queen` y `Rubén Blades Bellido de Luna`.

**Resultado:** sesión finalizada sin crash. Se evidencia un posible problema visual/UX: el dropdown de artista se sobrepone a campos inferiores y el foco visual parece permanecer en otro selector.

**Evidencia:** `M-003-contained-final-screen.png`.

---

### M-004 — Monkey stress

**Comando reproducible:**

```bash
adb shell monkey -p com.example.vynils --ignore-security-exceptions --monitor-native-crashes --pct-syskeys 0 --pct-appswitch 0 --pct-anyevent 0 --pct-motion 0 --pct-majornav 0 --pct-trackball 0 --pct-nav 10 --pct-touch 90 -s 5001 -v -v 5000
```

**Rutas/pantallas alcanzadas:**

- Pantalla de detalle de artista.
- Artista: `Rubén Blades Bellido de Luna`.
- Secciones visibles: `Biografía`, `Álbumes`, `Tracks`.
- Acción visible: botón `+` en sección de álbumes.

**Datos usados:** datos existentes/default.

**Resultado:** sesión finalizada sin crash. La pantalla muestra `No hay álbumes disponibles` y `No hay tracks disponibles` para el artista, lo cual puede ser válido si el dataset lo define así. Requiere validación con requisitos funcionales.

**Evidencia:** `M-004-contained-final-screen.png`.

---

### M-005 — Monkey stress extendido

**Comando reproducible:**

```bash
adb shell monkey -p com.example.vynils --ignore-security-exceptions --monitor-native-crashes --pct-syskeys 0 --pct-appswitch 0 --pct-anyevent 0 --pct-motion 0 --pct-majornav 0 --pct-trackball 0 --pct-nav 10 --pct-touch 90 --throttle 50 -s 10000 -v -v 10000
```

**Rutas/pantallas alcanzadas:**

- Pantalla de detalle de artista.
- Artista: `Rubén Blades Bellido de Luna`.
- Secciones `Biografía`, `Álbumes` y `Tracks`.

**Datos usados:** datos existentes/default.

**Resultado:** sesión finalizada sin crash. La pantalla final es estable y no muestra errores bloqueantes. Persisten los estados vacíos para álbumes y tracks.

**Evidencia:** `M-005-contained-final-screen.png`.

---

### M-006 — Monkey stress extendido

**Comando reproducible:**

```bash
adb shell monkey -p com.example.vynils --ignore-security-exceptions --monitor-native-crashes --pct-syskeys 0 --pct-appswitch 0 --pct-anyevent 0 --pct-motion 0 --pct-majornav 0 --pct-trackball 0 --pct-nav 10 --pct-touch 90 --throttle 50 -s 25000 -v -v 25000
```

**Rutas/pantallas alcanzadas:**

- Drawer lateral de navegación.
- Opciones visibles: `Inicio`, `Álbumes`, `Artistas`, `Coleccionistas`.
- Pantalla base `Vinilos` visible detrás del drawer.

**Datos usados:** datos existentes/default.

**Resultado:** sesión finalizada sin crash. El drawer se mantiene visible y la app continúa en primer plano.

**Evidencia:** `M-006-contained-final-screen.png`.

---

## 7. Issues registrados / candidatos

### ISSUE-QA-001 — Estados de carga persistentes sin mensaje de error o vacío en listas

| Campo | Detalle |
|---|---|
| Severidad sugerida | Media |
| Prioridad sugerida | Media |
| Módulo | Listados de `Artistas` y `Coleccionistas` |
| Evidencia | `M-001-contained-final-screen.png`, `M-002-contained-final-screen.png` |
| Sesiones relacionadas | M-001, M-002 |

**Descripción:**  
Durante la navegación aleatoria contenida, algunas pantallas de listado quedan mostrando spinner de carga sin presentar información, mensaje de error, estado vacío o acción de reintento visible.

**Resultado observado:**

- En `Coleccionistas`, se observa spinner detrás del bottom sheet de filtro.
- En `Artistas`, se observa pantalla blanca con spinner central.

**Resultado esperado:**

- Si la información está cargando, el spinner debería resolverse en un tiempo razonable.
- Si falla la carga, la app debería mostrar un mensaje de error y una acción de reintento.
- Si no hay datos, la app debería mostrar un estado vacío explícito.

**Pasos reproducibles sugeridos:**

```bash
adb shell monkey -p com.example.vynils --ignore-security-exceptions --monitor-native-crashes --pct-syskeys 0 --pct-appswitch 0 --pct-anyevent 0 --pct-motion 0 --pct-majornav 0 --pct-trackball 0 --pct-nav 10 --pct-touch 90 -s 1002 -v -v 1000
```

Luego revisar la pantalla final y el logcat asociado:

```bash
adb logcat -d > M-002-contained-logcat.txt
adb exec-out screencap -p > M-002-contained-final-screen.png
```

**Nota:** este issue debe validarse contra disponibilidad de backend/datos. Si el ambiente de prueba no tenía conectividad o API disponible, el hallazgo sigue siendo válido desde UX resiliente: la app debería informar la falla en lugar de quedar indefinidamente en loading.

---

### ISSUE-QA-002 — Dropdown de artista en `Agregar Álbum` se sobrepone a campos inferiores

| Campo | Detalle |
|---|---|
| Severidad sugerida | Baja / Media |
| Prioridad sugerida | Media |
| Módulo | Formulario `Agregar Álbum` |
| Evidencia | `M-003-contained-final-screen.png` |
| Sesiones relacionadas | M-003 |

**Descripción:**  
En el formulario `Agregar Álbum`, al abrir el selector `Artista`, el menú desplegable se muestra por encima de otros campos del formulario. Visualmente también parece existir foco activo en otro selector inferior, lo cual puede confundir al usuario sobre cuál campo está siendo editado.

**Resultado observado:**

- El dropdown de `Artista` muestra opciones como `Queen` y `Rubén Blades Bellido de Luna`.
- El menú se superpone sobre la zona del siguiente campo.
- El campo de género `Salsa` aparece con borde/foco marcado mientras el dropdown abierto corresponde a `Artista`.

**Resultado esperado:**

- El dropdown debería abrirse con alineación clara al campo `Artista`.
- No debería producir ambigüedad visual con el foco de otro campo.
- El formulario debería mantener jerarquía visual clara entre selector activo y campos no activos.

**Pasos reproducibles sugeridos:**

```bash
adb shell monkey -p com.example.vynils --ignore-security-exceptions --monitor-native-crashes --pct-syskeys 0 --pct-appswitch 0 --pct-anyevent 0 --pct-motion 0 --pct-majornav 0 --pct-trackball 0 --pct-nav 10 --pct-touch 90 -s 12345 -v -v 1000
```

También se puede reproducir manualmente:

1. Abrir la app `Vinilos`.
2. Navegar a detalle de artista o sección que permita agregar álbum.
3. Abrir `Agregar Álbum`.
4. Tocar el selector `Artista`.
5. Observar la superposición y foco visual del formulario.

---

### ISSUE-QA-003 — Validar consistencia de datos para artista sin álbumes/tracks

| Campo | Detalle |
|---|---|
| Severidad sugerida | Baja |
| Prioridad sugerida | Baja |
| Módulo | Detalle de artista |
| Evidencia | `M-004-contained-final-screen.png`, `M-005-contained-final-screen.png` |
| Sesiones relacionadas | M-004, M-005 |

**Descripción:**  
El detalle de `Rubén Blades Bellido de Luna` muestra `No hay álbumes disponibles` y `No hay tracks disponibles`. Esto puede ser correcto si el dataset de Sprint 3 no tiene relaciones cargadas para ese artista. Sin embargo, como el formulario `Agregar Álbum` permite seleccionar ese artista, conviene validar si el estado vacío es esperado o si hay un problema de relación/carga de datos.

**Resultado observado:**

- El detalle del artista carga correctamente la biografía.
- Las secciones `Álbumes` y `Tracks` aparecen vacías.

**Resultado esperado:**

- Si el artista no tiene álbumes/tracks, el estado vacío es aceptable.
- Si el backend/dataset sí contiene relaciones, deberían mostrarse en el detalle.

**Pasos de validación sugeridos:**

1. Revisar en backend/API si `Rubén Blades Bellido de Luna` tiene álbumes asociados.
2. Revisar si los tracks se obtienen por artista o por álbum.
3. Confirmar si el estado vacío corresponde al criterio funcional esperado.

---

## 8. Resumen de cobertura

| Área cubierta | Evidencia | Resultado |
|---|---|---|
| Navegación principal | Drawer con `Inicio`, `Álbumes`, `Artistas`, `Coleccionistas` | Cubierta |
| Listado de artistas | Pantalla `Artistas` con spinner | Cubierta con hallazgo |
| Listado de coleccionistas | Pantalla `Coleccionistas` + filtro | Cubierta con hallazgo |
| Filtro de coleccionistas | Bottom sheet `Filtrar Coleccionistas` | Cubierta |
| Detalle de artista | `Rubén Blades Bellido de Luna` | Cubierta |
| Estados vacíos | `No hay álbumes disponibles`, `No hay tracks disponibles` | Cubierta, requiere validación funcional |
| Formulario agregar álbum | Campos y selectores principales | Cubierta con hallazgo visual |
| Estabilidad ante eventos aleatorios | 42,100 eventos Monkey | Sin crash/ANR app detectado |
| Restricción de Monkey dentro de la app | `-p com.example.vynils` + eventos de sistema en 0% | Cubierta |
| Suite E2E instrumentada | 36/38 pruebas aprobadas en `Pixel_10_Pro` | Cubierta con 2 fallos a corregir |

---

## 9. Resumen de calidad para wiki del sprint

Durante Sprint 3 se ejecutaron seis sesiones de pruebas de reconocimiento sobre la app móvil `Vinilos`, combinando Monkey testing contenido dentro del paquete `com.example.vynils`, logcat y revisión visual de pantallas finales. En total se inyectaron **42,100 eventos** con seeds reproducibles. Todas las sesiones finalizaron correctamente con `// Monkey finished`, sin evidenciar `FATAL EXCEPTION` ni ANR asociados al proceso de la aplicación.

La estabilidad general del build es aceptable bajo navegación aleatoria contenida. Los principales riesgos detectados no corresponden a crashes, sino a experiencia de usuario y consistencia funcional: pantallas de listado que pueden quedar en estado de carga sin mensaje de error o vacío, posible superposición/foco confuso en el formulario `Agregar Álbum`, y necesidad de validar si los estados vacíos de álbumes/tracks en el detalle de artista son correctos frente al dataset esperado.

La suite E2E instrumentada ejecutada en `Pixel_10_Pro` obtuvo **36 de 38 pruebas aprobadas** en **1 min 45 s**. Los fallos observados corresponden a `F003_consultar_coleccionistas.permite_filtrar_por_nombre` y `F011_agregar_album_coleccionista.permite_asociar_album_cuando_precio_tiene_decimales`.

Se recomienda priorizar la validación de estados de carga/error en listados, porque afecta la percepción de disponibilidad de la aplicación y puede ocultar fallas de integración con backend. También se recomienda agregar casos E2E o pruebas manuales sistemáticas para formularios con selectores, estados vacíos y navegación por drawer.

---

## 10. Recomendaciones

1. **Agregar estados de error y reintento** en listados cuando la carga de datos falle o tarde demasiado.
2. **Definir timeout de carga visible para usuario**, evitando spinners indefinidos.
3. **Agregar pruebas E2E para navegación principal**, cubriendo drawer, tabs/secciones y retorno a home.
4. **Agregar pruebas E2E para formularios**, especialmente `Agregar Álbum`, validando foco, dropdowns, campos requeridos y validaciones de fecha.
5. **Validar dataset de Sprint 3**, especialmente relaciones artista–álbum–tracks.
6. **Limpiar o revisar tombstones antes de cada ejecución**, para diferenciar fallas reales de la app frente a artefactos previos del emulador.
7. **Mantener seeds reproducibles** en la wiki para repetir sesiones que generen hallazgos.
8. **Corregir los 2 casos E2E fallidos** antes de cerrar la suite como estable: filtro por nombre en coleccionistas y precio decimal al asociar álbum a coleccionista.

---

## 11. Evidencias adjuntas

### Inventario

- `test-inventory.md`

### Logs Monkey

- `M-001-contained-100-events-seed-1001.txt`
- `M-002-contained-1000-events-seed-1002.txt`
- `M-003-contained-1000-events-seed-12345.txt`
- `M-004-contained-5000-events-seed-5001.txt`
- `M-005-contained-10000-events-seed-10000.txt`
- `M-006-contained-25000-events-seed-25000.txt`

### Logcat

- `M-001-contained-logcat.txt`
- `M-002-contained-logcat.txt`
- `M-003-contained-logcat.txt`
- `M-004-contained-logcat.txt`
- `M-005-contained-logcat.txt`
- `M-006-contained-logcat.txt`

### Screenshots finales

- `M-001-contained-final-screen.png`
- `M-002-contained-final-screen.png`
- `M-003-contained-final-screen.png`
- `M-004-contained-final-screen.png`
- `M-005-contained-final-screen.png`
- `M-006-contained-final-screen.png`

### Evidencia E2E

- Captura de resultados E2E en `Pixel_10_Pro`.

---

## 12. Checklist final de aceptación

- [x] Inventario de sesiones definido.
- [x] Sesiones Monkey ejecutadas con seeds reproducibles.
- [x] Rutas navegadas documentadas.
- [x] Datos usados documentados.
- [x] Resultado por sesión documentado.
- [x] Evidencia asociada por sesión.
- [x] Defectos/candidatos registrados como issues.
- [x] Resumen de cobertura incluido.
- [x] Resumen de calidad listo para wiki del sprint.
- [x] Resultados E2E instrumentados documentados.

---

## 13. Resultados de pruebas E2E instrumentadas

La suite E2E instrumentada fue ejecutada en el emulador `Pixel_10_Pro`. Según la evidencia enviada, el resultado global fue **36/38 pruebas aprobadas** con duración total de **1 min 45 s**.

| Métrica | Resultado |
|---|---:|
| Duración total | 1 min 45 s |
| Pruebas aprobadas | 36 |
| Pruebas totales | 38 |
| Pruebas fallidas | 2 |
| Dispositivo | `Pixel_10_Pro` |

### Resumen por clase

| Clase de prueba | Duración | Resultado |
|---|---:|---:|
| `F001_consultar_albumes` | 8 s | 3/3 |
| `F002_consultar_artistas` | 5 s | 3/3 |
| `F003_consultar_coleccionistas` | 5 s | 2/3 |
| `F004_detalle_artista` | 8 s | 3/3 |
| `F005_listado_coleccionista` | 8 s | 4/4 |
| `F006_detalle_coleccionista` | 5 s | 3/3 |
| `F007_crear_album` | 6 s | 4/4 |
| `F008_asociar_track_album` | 8 s | 4/4 |
| `F010_agregar_artista_coleccionista` | 6 s | 2/2 |
| `F011_agregar_album_coleccionista` | 19 s | 2/3 |
| `F015_agregar_album_artista` | 21 s | 6/6 |

### Casos fallidos

| Clase | Caso | Duración | Estado |
|---|---|---:|---|
| `F003_consultar_coleccionistas` | `permite_filtrar_por_nombre` | 2 s | Fallido |
| `F011_agregar_album_coleccionista` | `permite_asociar_album_cuando_precio_tiene_decimales` | 12 s | Fallido |

### Caso omitido

| Clase | Caso | Duración | Estado |
|---|---|---:|---|
| `F004_detalle_artista` | `muestra_lista_de_musicos_si_el_artista_es_agrupacion` | 1 s | Omitido |

### Casos aprobados observados

| Clase | Casos aprobados |
|---|---|
| `F002_consultar_artistas` | `muestra_lista_con_nombre_y_foto`, `cada_elemento_tiene_opcion_ver_detalle`, `permite_filtrar_por_nombre` |
| `F003_consultar_coleccionistas` | `cada_elemento_tiene_opcion_ver_detalle`, `muestra_lista_con_nombre` |
| `F004_detalle_artista` | `muestra_lista_de_tracks_de_forma_simplificada`, `muestra_lista_de_albumes_del_artista`, `muestra_nombre_imagen_y_biografia` |
| `F005_listado_coleccionista` | `muestra_titulo_y_listado_de_coleccionistas`, `permite_limpiar_filtro_y_restaurar_el_listado`, `permite_filtrar_el_listado_por_nombre_de_coleccionista`, `cada_elemento_del_listado_muestra_nombre_imagen_y_opcion_detalle` |
| `F006_detalle_coleccionista` | `muestra_nombre`, `muestra_lista_de_artistas_favoritos`, `muestra_lista_de_albumes_en_su_coleccion` |
| `F007_crear_album` | `cancelar_descarta_datos_y_retorna_a_la_vista_anterior`, `guardar_con_datos_validos_registra_album_y_muestra_feedback`, `guardar_valida_campos_obligatorios`, `presenta_formulario_con_campos_y_controles_requeridos` |
| `F008_asociar_track_album` | `presenta_formulario_gestion_tracks_y_controles_requeridos`, `cancelar_descarta_cambios_y_retorna_a_la_vista_anterior`, `guardar_valida_datos_asocia_tracks_y_muestra_feedback`, `permite_agregar_multiples_tracks_y_visualiza_opciones_edicion_y_eliminacion` |
| `F010_agregar_artista_coleccionista` | `permite_seleccionar_un_artista_guardar_y_reflejar_favoritos`, `cancelar_descarta_las_selecciones_y_no_modifica_favoritos` |
| `F011_agregar_album_coleccionista` | `cancelar_descarta_el_album_seleccionado_y_no_modifica_coleccion`, `permite_seleccionar_album_guardar_y_actualizar_coleccion` |
| `F015_agregar_album_artista` | `desde_detalle_artista_permite_agregar_album_filtra_asignados_y_guarda`, `desde_detalle_album_boton_atras_regresa_a_la_pantalla_anterior`, `desde_detalle_album_muestra_advertencia_si_todos_los_artistas_ya_estan_asignados`, `desde_detalle_album_permite_agregar_artista_filtra_asignados_y_guarda`, `desde_detalle_artista_boton_atras_regresa_a_la_pantalla_anterior`, `desde_detalle_artista_muestra_advertencia_si_todos_los_albumes_ya_estan_asignados` |
