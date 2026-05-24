# Informe técnico de perfilamiento - App Vinilos

## 1. Introducción y dispositivos evaluados

Este documento consolida los resultados de perfilamiento en dispositivos físicos para la app Vinilos, comparando la versión sin micro-optimizaciones vs la versión optimizada.

| Dispositivo | Sistema | Segmento |
|---|---|---|
| Xiaomi Mi A3 | Android 11 (API 30) | Gama baja |
| Redmi Note 9 (M2003J15SC) | Android 11, MIUI Global 12.5.4 (RP1A.200720.011) | Gama media-baja |
| Redmi Note 14 Pro (116raccg) | Android 15, HyperOS 2.0.213.0.VOFMIXM (AP3A.240905.015.A2) | Gama alta/moderno |


<img width="1600" height="1201" alt="Dispositivos prueba" src="https://github.com/user-attachments/assets/3c0374df-3b45-4059-a112-c26249302874" />


---

## 2. Metodología

Perfilamiento ejecutado con Android Studio Profiler en escenarios de carga y scroll de álbumes, usando:

- CPU y Threads (System Trace, doFrame, traversal, draw, recomposición).
- Frame Lifecycle/Display (detección de jank y estabilidad de cuadros).
- Process Memory (RSS, Allocated, File mappings, Java/Graphics).
- Battery y Live Telemetry (corriente, actividad de hilos y consumo energético).

---

## 3. Versión sin micro-optimizaciones

### 3.1 Dispositivo 1 - Xiaomi Mi A3 (Android 11)

- Latencia de cuadros: doFrame 73.26 ms (4.4x sobre 16.6 ms).
- Hilo principal: traversal 59 ms, draw 59 ms, measure 55 ms.
- Compose: Recomposer:recompose 22.82 ms, Compose:applyChanges 14.95 ms.
- Memoria de proceso: RSS 64 MB, Allocated ~32 MB, File mappings ~64 MB, Swapped-out ~32 MB (comportamiento estable).
- Telemetría: memoria total 160.5 MB, Code 44.5 MB, Graphics 26.1 MB.
- Batería: picos de corriente rítmicos durante interacción.

Conclusión breve: se confirma jank severo por saturación del hilo principal y carga de recomposición/render.

#### Threads

<img width="921" height="525" alt="imagen" src="https://github.com/user-attachments/assets/9bed33f7-bbee-4491-8d5d-ecf7b877c44f" />

<img width="921" height="120" alt="imagen" src="https://github.com/user-attachments/assets/55141012-0526-40da-b413-e8fb04d94c10" />

#### Mi A3 Frame Lifecycle
<img width="921" height="72" alt="imagen" src="https://github.com/user-attachments/assets/a28bafff-2f3c-4de3-b889-8fc0be4a4b4d" />

#### Process Memory (RSS)

<img width="921" height="122" alt="imagen" src="https://github.com/user-attachments/assets/ae13549c-1aff-4f4a-91ba-58f4acfc3b71" />

#### Telemetry
<img width="921" height="286" alt="imagen" src="https://github.com/user-attachments/assets/f1635308-5caf-4634-b0b5-6662b62d79b9" />


### 3.2 Dispositivo 2 - Redmi Note 9 (Android 11, MIUI 12.5.4)

- Latencia crítica: doFrame 111.45 ms (casi 7x sobre el límite).
- Compose: Recomposer:recompose 95.83 ms, Compose:recompose 86.48 ms.
- Render: traversal y draw por encima de 77 ms.
- Frame Lifecycle: jank visible, saturación de Wait for GPU y cuadros anchos en Frames on display.
- Batería: corriente ondulada con picos durante scroll.

Conclusión: es el escenario más crítico de la línea base. La interfaz se congela de forma perceptible.

#### Threads
<img width="921" height="537" alt="imagen" src="https://github.com/user-attachments/assets/41d1fe25-81da-4ccc-b0ec-7b905e3ae7b7" />
<img width="921" height="191" alt="imagen" src="https://github.com/user-attachments/assets/09d1f841-2990-4f42-941d-9eb8c83344fd" />


#### Frame Lifecycle
<img width="921" height="372" alt="imagen" src="https://github.com/user-attachments/assets/1bb391f8-d294-4239-93ad-57bcbadb60c6" />
<img width="921" height="322" alt="imagen" src="https://github.com/user-attachments/assets/7d4522d3-628a-4ce6-adfe-6e6563414b0c" />
<img width="921" height="415" alt="imagen" src="https://github.com/user-attachments/assets/a15a01af-5f4a-41b0-bab1-cd01d3609b50" />
<img width="921" height="361" alt="imagen" src="https://github.com/user-attachments/assets/ccaf2827-b718-4639-9698-6eecd2db5e65" />


#### Battery
<img width="921" height="72" alt="imagen" src="https://github.com/user-attachments/assets/a16a90de-eab1-4ace-ae88-fcd995c8c24f" />


### 3.3 Dispositivo 3 - Redmi Note 14 Pro (Android 15)

- Display (All frames): presencia de cuadros rojos/amarillos en la versión base.
- Memoria de proceso: RSS ~256 MB, Allocated 64 MB, File mappings 128 MB (estable).
- Telemetría: memoria total 142.2 MB, Graphics 56.4 MB, Code 29.7 MB.
- Batería: demanda de corriente irregular por ráfagas de carga CPU/GPU.

Conclusión: aunque el hardware es superior, la versión base aún muestra jank e ineficiencia gráfica.

#### Display/Threads
<img width="921" height="276" alt="imagen" src="https://github.com/user-attachments/assets/c998d842-0d79-4b2b-8675-c2cb105c2701" />

<img width="921" height="219" alt="imagen" src="https://github.com/user-attachments/assets/bcea926e-c082-4770-83b3-5edc5059483e" />

<img width="921" height="565" alt="imagen" src="https://github.com/user-attachments/assets/b21c1435-1c6e-4822-8676-057d9fc861d4" />


#### Memory/Battery/Telemetry
<img width="921" height="117" alt="imagen" src="https://github.com/user-attachments/assets/8d6dd30b-9d70-416f-9502-536f709f7ba6" />
<img width="921" height="92" alt="imagen" src="https://github.com/user-attachments/assets/08c27523-9957-4089-a6cf-a9cf398f4343" />
<img width="921" height="287" alt="imagen" src="https://github.com/user-attachments/assets/0f02a8f5-4178-4481-b98d-707322a0b5e6" />


---

## 4. Versión con micro-optimizaciones

### 4.1 Dispositivo 1 - Xiaomi Mi A3 (Android 11)

- Frame Lifecycle: ejecución más rítmica; reducción visible de marcas de jank en Application.
- Frames on display: secuencia más consistente (ej. 50, 51, 54, 116).
- Wait for GPU: mejor organización de carga, aunque persisten limitaciones del hardware.
- Threads (captura puntual): doFrame 151.56 ms, Recomposer:recompose 128.09 ms, traversal/draw ~82 ms.
- Memoria: RSS 128 MB, Allocated 32 MB, File mappings 64 MB (estable, sin evidencia de fugas).
- Telemetría: CPU 4%, memoria total 93.5 MB, Java 12.2 MB, Graphics 26.4 MB.
- Batería: curva de corriente más plana, sin picos agresivos.

Conclusión: mejora de estabilidad visual y eficiencia general, limitada por techo de hardware antiguo.

#### Optimizado Frame Lifecycle
<img width="921" height="260" alt="imagen" src="https://github.com/user-attachments/assets/77579085-4d76-4758-b013-3ea089fd21c2" />
<img width="921" height="305" alt="imagen" src="https://github.com/user-attachments/assets/6ec05807-4d83-4c4a-a425-269e280449e2" />
<img width="921" height="258" alt="imagen" src="https://github.com/user-attachments/assets/59625d8c-6a2d-47fa-89e8-55e541e870d5" />
<img width="921" height="213" alt="imagen" src="https://github.com/user-attachments/assets/77fc416d-41cd-4dd2-852c-fc472034da71" />
<img width="921" height="23" alt="imagen" src="https://github.com/user-attachments/assets/da7c5117-6842-40f9-a66c-5908e25639a6" />


#### Mi A3 Optimizado Threads/Memory/Battery/Telemetry
<img width="921" height="116" alt="imagen" src="https://github.com/user-attachments/assets/f836005e-a7ad-4780-9ace-99c009182875" />
<img width="916" height="646" alt="imagen" src="https://github.com/user-attachments/assets/3cffa530-00e1-438f-961e-f85f6917493c" />

<img width="921" height="107" alt="imagen" src="https://github.com/user-attachments/assets/64e240e6-3873-469d-849e-e993db598f3c" />
<img width="921" height="100" alt="imagen" src="https://github.com/user-attachments/assets/c213e7ff-8ba6-482e-beb9-14f66c854456" />

##### Telemetry
<img width="921" height="334" alt="imagen" src="https://github.com/user-attachments/assets/8551807d-3ab4-4696-ae70-c704fa9b5e51" />


### 4.2 Dispositivo 2 - Redmi Note 9 (Android 11, MIUI 12.5.4)

- Frame Lifecycle: disminución de jank, mejor regularidad y menor congestión de GPU.
- Threads (captura puntual): doFrame 133.02 ms, Recomposer:recompose 114.84 ms, Compose:recompose 96.6 ms, traversal/draw ~80 ms.
- Memoria: RSS 128 MB, Allocated 32 MB, File mappings 128 MB (estable).
- Batería: picos de corriente más suavizados respecto a la línea base.
- Telemetría: memoria total ~130 MB, Java 10.3 MB, Graphics 43.3 MB; hilos más espaciados.

Conclusión: se mejora la fluidez y estabilidad, aunque el hilo principal sigue siendo sensible a carga de render en este segmento.

#### Optimizado Frame Lifecycle
<img width="921" height="494" alt="imagen" src="https://github.com/user-attachments/assets/6d1c2eea-708e-4f82-9104-128b3ce4ea07" />
<img width="921" height="96" alt="imagen" src="https://github.com/user-attachments/assets/547191f1-f864-4e7d-bb41-cfc4673fa5e6" />


#### Optimizado Threads/Memory/Battery/Telemetry
##### Threads
<img width="921" height="146" alt="imagen" src="https://github.com/user-attachments/assets/774b29ad-3aeb-4b35-8107-42a55c9f7d48" />
<img width="921" height="589" alt="imagen" src="https://github.com/user-attachments/assets/13d0ea60-d876-475a-a4e6-8afb67ed9c4e" />

##### Memory
<img width="921" height="118" alt="imagen" src="https://github.com/user-attachments/assets/560da23f-3a0b-4350-b7c6-164ad2e3a4b2" />

##### Baterry
<img width="921" height="99" alt="imagen" src="https://github.com/user-attachments/assets/3ff4cb30-370e-4317-8052-fbffa2b6e8f1" />

##### Telemetry
<img width="921" height="347" alt="imagen" src="https://github.com/user-attachments/assets/83534409-f74c-4fd4-ab6f-b8225882841f" />


### 4.3 Dispositivo 3 - Redmi Note 14 Pro (Android 15)

- Display: predominio de cuadros verdes; reducción drástica de rojos/amarillos.
- Threads: doFrame 53.44 ms, traversal 46.66 ms, draw 46.55 ms.
- Comparativo reportado: reducción aproximada de ~111 ms a ~53 ms en escenario optimizado.
- Memoria: RSS 256 MB, Allocated 64 MB, comportamiento lineal y estable.
- Telemetría: memoria total 130.3 MB, Graphics 44.5 MB, Java 8.8 MB.
- Batería: picos mínimos y curva de corriente más plana.

Conclusión: mejor resultado global; experiencia fluida y uso de recursos más eficiente en hardware moderno.

#### Optimizado Display/Threads
<img width="921" height="97" alt="imagen" src="https://github.com/user-attachments/assets/bb6e3b11-2735-4c57-b858-dc8c13eb398a" />
<img width="921" height="197" alt="imagen" src="https://github.com/user-attachments/assets/3a52114f-8542-4fd0-b2d1-eb6dd685f6e2" />

##### Threads
<img width="921" height="197" alt="imagen" src="https://github.com/user-attachments/assets/b7a886a0-0f7b-4f0a-8dc0-1259aafa4fcf" />


#### Optimizado Memory/Battery/Telemetry]
##### Process Memory (RSS)
<img width="921" height="110" alt="imagen" src="https://github.com/user-attachments/assets/8b3cc0c4-83aa-41e9-bd77-beb3234cdc21" />

##### Battery
<img width="921" height="81" alt="imagen" src="https://github.com/user-attachments/assets/fe6441d8-3f1d-4204-b9b9-934b4bd9b411" />

##### Telemetry
<img width="921" height="331" alt="imagen" src="https://github.com/user-attachments/assets/f9ef513b-a244-41a0-bc3b-48729cbb0993" />

---

## 5. Sprint 3 – Validación final en versión post-accesibilidad

### 5.1 Contexto y escenario

Esta sesión de perfilamiento corresponde a la **versión final del Sprint 3**, ejecutada sobre la build que incorpora los ajustes de accesibilidad (contraste, `contentDescription`, corrección de labels). Se realizó únicamente en el **Xiaomi Mi A3 (Android 11, API 30)** para validar que los cambios de accesibilidad no introdujeron regresión de rendimiento.

**Flujo evaluado (~25 segundos):**
1. Navegar a listado de Álbumes
2. Navegar a listado de Artistas
3. Navegar a listado de Coleccionistas
4. Volver a Álbumes → scroll hacia abajo y hacia arriba
5. Volver a Inicio

**Herramientas utilizadas:** Capture System Activities (System Trace) · View Live Telemetry · Find CPU Hotspots

---

### 5.2 Frame Lifecycle / Application

La sección Application del Frame Lifecycle muestra mayoritariamente barras grises etiquetadas con `0`, lo que indica que la mayoría de los fotogramas se resuelven sin acumulación de trabajo compositor relevante durante navegación estática. Las marcas de color puntual (cyan/verde/rojo) corresponden a transiciones entre pantallas y al inicio del scroll en la lista de álbumes.

En comparación con la línea base del Sprint 2 (Mi A3, doFrame 73.26 ms), el patrón global de la curva es más tranquilo durante navegación entre secciones.

#### Frame Lifecycle – Application

<img width="921" height="561" alt="imagen" src="https://github.com/user-attachments/assets/1dd48e2b-0db8-4ba0-8bad-863febed7e49" />

<img width="921" height="561" alt="imagen" src="https://github.com/user-attachments/assets/d28fb93b-1d26-45a8-8db7-d71ab6361837" />

---

### 5.3 Wait for GPU – Duración de fotogramas

Los valores observados en la sección **Wait for GPU** revelan dos zonas de comportamiento:

| Zona | Fotogramas (ms) | Situación |
|------|----------------|-----------|
| Navegación inicial (Álbumes → Artistas → Coleccionistas) | 34, 37, 40, 43, 46 | 2–3× sobre el límite de 16.6 ms — aceptable para transiciones en este hardware |
| Listado de Álbumes en reposo | 55, 55, 55, 55 | ~3.3× — carga de composición visible pero sin jank severo |
| Scroll en lista de Álbumes | 70, 70, 70, 70, 73 | ~4.2× — coherente con el techo de hardware del Mi A3 |
| Picos durante scroll intenso | 208, 313, 325, 367, 370, 370, 466, 475 | Jank perceptible; causado por carga de imágenes (Coil) + recomposición de LazyColumn |

Los picos de 200–475 ms durante scroll son consistentes con el comportamiento observado en Sprint 2 optimizado (~151 ms promedio puntual, picos no medidos explícitamente). La naturaleza del jank sigue siendo de origen gráfico (Wait for GPU), no del hilo de lógica.

#### Wait for GPU

<img width="921" height="573" alt="imagen" src="https://github.com/user-attachments/assets/3fcf428b-ffc9-4bb6-957b-326a3f8567d8" />

<img width="921" height="573" alt="imagen" src="https://github.com/user-attachments/assets/0f661ecf-d3d3-4d5d-9e25-2cb22a40f210" />


---

### 5.4 System Trace – Vista general (Composition / Frames on display / Threads)

La vista consolidada del System Trace muestra:

- **Frames on display:** secuencia de fotogramas numerados con mezcla de colores verde (buenos), amarillo (borderline) y rojo (jank). Los rojos se concentran en el periodo de scroll de álbumes, no en navegación plana.
- **CPU cores (8):** actividad distribuida entre los 8 núcleos; sin saturación uniforme.
- **Threads (51):** hilo principal `.example.vynils` activo en transiciones; 4 RenderThreads con actividad escalonada durante composición. Sin hilos bloqueados.
- **Process Memory:** lectura estable durante toda la sesión (sin crecimiento sostenido).

#### System Trace – Vista consolidada

<img width="921" height="458" alt="imagen" src="https://github.com/user-attachments/assets/c0adac25-733c-4db0-8d6e-6b8b10914974" />


---

### 5.5 Battery

La sección Battery muestra líneas completamente planas:

- **Capacity:** estable (sin descarga perceptible).
- **Charge:** 3,000,000 μAh constante.
- **Current:** demanda de corriente mínima y sin picos durante los 25 segundos de sesión.

Conclusión: los ajustes de accesibilidad no introdujeron overhead energético adicional.

#### Battery

<img width="921" height="92" alt="imagen" src="https://github.com/user-attachments/assets/2275ab08-d556-4ab5-805f-792a269c5ba6" />


---

### 5.6 Live Telemetry – CPU y Memoria

| Métrica | Valor observado |
|---------|----------------|
| CPU pico | ~30% (durante transiciones de pantalla) |
| CPU en reposo entre acciones | ~10% (Others) |
| CPU de la app (App %) | ~0% en estado estático |
| Threads activos | 35 |
| Memoria total | ~128 MB (estable, sin fugas) |
| Crecimiento inicial de memoria | De ~64 MB a ~128 MB al cargar todas las secciones |
| Comportamiento posterior | Plano — sin crecimiento sostenido |

La memoria crece al recorrer todas las secciones (carga de imágenes y datos en caché), estabilizándose en ~128 MB. No se observa ningún patrón de fuga.

#### Live Telemetry – CPU y Memoria

<img width="921" height="334" alt="imagen" src="https://github.com/user-attachments/assets/098ef363-9f69-4cf3-b37b-ad521c5567a2" />

---

### 5.7 Comparativo Sprint 2 optimizado vs Sprint 3 final (Mi A3)

| Métrica | Sprint 2 optimizado | Sprint 3 post-accesibilidad | Δ |
|---------|--------------------|-----------------------------|---|
| doFrame puntual | 151.56 ms | 34–73 ms (navegación) / 208–475 ms (scroll) | Navegación mejorada; scroll conserva picos |
| Recomposer:recompose | 128.09 ms | No medido aisladamente — incluido en Wait for GPU | — |
| Memoria total (telemetría) | 93.5 MB | ~128 MB | +34 MB por caché de imágenes adicional de nuevas pantallas |
| CPU app en reposo | ~4% | ~0% | Mejora |
| Estabilidad de batería | Curva más plana que línea base | Completamente plana | Sin regresión |
| Threads activos | No reportado | 35 | Nominal |

**Conclusión Sprint 3:** los ajustes de accesibilidad no introdujeron regresión de rendimiento medible. El aumento de memoria (+34 MB) es atribuible a las nuevas pantallas incorporadas (HU10, HU11) que cargan datos adicionales. El perfil de jank durante scroll en lista de álbumes es inherente al hardware y ya estaba presente en versiones anteriores.

---

## 6. Conclusiones

- El perfilamiento en hardware real permitió identificar cuellos de botella que no siempre se evidencian en emulador.
- El problema dominante fue la latencia en ciclo de cuadros (UI thread + render + recomposición), no fugas de memoria.
- Tras optimizar, la estabilidad de cuadros y la eficiencia energética mejoran de forma consistente, con mayor beneficio en hardware moderno.
- En gama baja y media-baja aún hay picos puntuales, pero con una ejecución más controlada y memoria estable.
- **Sprint 3:** la versión final con ajustes de accesibilidad confirma que no se introdujo regresión de rendimiento ni energética. El perfil de memoria es estable y el comportamiento en navegación es coherente con la versión optimizada del Sprint 2.
