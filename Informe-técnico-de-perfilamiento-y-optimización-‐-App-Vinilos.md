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

[ADJUNTAR IMAGEN 2 - CPU/Threads]
[ADJUNTAR IMAGEN 3 - Frame Lifecycle]
[ADJUNTAR IMAGEN 4 - Memory]
[ADJUNTAR IMAGEN 5 - Battery/Telemetry]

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

####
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

Conclusión breve: aunque el hardware es superior, la versión base aún muestra jank e ineficiencia gráfica.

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

Conclusión breve: mejora de estabilidad visual y eficiencia general, limitada por techo de hardware antiguo.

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

Conclusión breve: se mejora la fluidez y estabilidad, aunque el hilo principal sigue siendo sensible a carga de render en este segmento.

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

## 6. Conclusiones

- El perfilamiento en hardware real permitió identificar cuellos de botella que no siempre se evidencian en emulador.
- El problema dominante fue la latencia en ciclo de cuadros (UI thread + render + recomposición), no fugas de memoria.
- Tras optimizar, la estabilidad de cuadros y la eficiencia energética mejoran de forma consistente, con mayor beneficio en hardware moderno.
- En gama baja y media-baja aún hay picos puntuales, pero con una ejecución más controlada y memoria estable.
