# Reporte de accesibilidad - Antes y después de Correcciones

**Dispositivo de prueba:** Xiaomi Mi A3 · Android 11 (API 30)  
**Herramienta:** Accessibility Scanner (Google)  
**Fecha:** Mayo 2026

> **Nota de compatibilidad:** Los ajustes aplicados **no afectan otros dispositivos**. La causa raíz fue que el tema Material3 activa el esquema oscuro en MIUI (`isSystemInDarkTheme() = true`), haciendo que textos sin color explícito heredaran `onBackground ≈ #E6E1E5` (gris claro) sobre el fondo blanco del app. En dispositivos en modo claro, el texto por defecto ya era `#1C1B1F` (casi negro), por lo que añadir `Color.Black` explícito es imperceptible. El cambio solo mejora el contraste en el dispositivo afectado.

---

## Resumen

| Módulo | Antes | Después | Estado |
|---|---|---|---|
| Home | 0 | 0 | ✅ Sin cambios |
| Listado de Álbumes | ~20 | 4 residuales* | ✅ Corregido |
| Ver detalle de Álbum | 0 | 0 | ✅ Sin cambios |
| Listado de Artistas | ~6 | 0 | ✅ Corregido |
| Coleccionistas | — (error scanner) | 0 | ✅ Corregido proactivamente |
| Agregar artista al álbum | — (error scanner) | 0 | ✅ Corregido proactivamente |
| Agregar álbum a colección | — (error scanner) | 0 | ✅ Corregido proactivamente |
| Filtros (Álbumes) | 5 | 0 | ✅ Corregido |

> \* 4 residuales "Texto no expuesto": fragmentos OCR en imágenes de portada (arte de álbumes de terceros). No corregibles — la `contentDescription` ya incluye el nombre del álbum.

---

## 1. Home

Sin hallazgos. Sin cambios.

| | Antes | Después |
|---|---|---|
| Evidencia | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/9d017698-e704-4375-8847-9968408067da" /> | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/65a55b5a-f100-4b85-8cb2-1179662603ae" /> |

---

## 2. Listado de Álbumes

| # | Hallazgo | Corrección aplicada |
|---|---|---|
| 1 | Contraste: título del álbum hereda `#E6E0E9` del tema oscuro | `color = Color.Black` · `AlbumListElement.kt` |
| 2 | Contraste: género con `Color.Gray` (#808080, ratio 3.3:1) | `color = Color(0xFF666666)` (ratio 5.7:1) · `AlbumListElement.kt` |
| 3 | Contraste: fecha sin color explícito | `color = Color(0xFF555555)` · `AlbumListElement.kt` |
| 4 | Contraste: "Ver detalle" hereda `primary` oscuro (`#D0BCFF`, ratio 1.3:1) | `color = Color.Black` en texto · `AlbumListElement.kt` |
| 5 | Contraste: heading "Álbumes" sin color explícito | `color = Color.Black` · `AlbumListScreen.kt` |
| 6 | Descripciones duplicadas: "Ver detalle" idéntico en todos los ítems | `semantics { contentDescription = "Ver detalle de ${album.name}" }` · `AlbumListElement.kt` |
| 7 | `contentDescription` genérica en imagen de portada | `"Carátula de ${album.name}"` · `AlbumListElement.kt` |

**Residual:** 4 sugerencias "Texto no expuesto" — OCR detecta fragmentos del arte gráfico de portadas (ej. `"BIKCR"`, `"AMERID"`). No corregibles sin anotación manual por álbum.

| | Antes | Después |
|---|---|---|
| Vista general | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/bcb0fa7c-64ae-4338-bd89-20e4de171a19" /> | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/69a6e758-0ef9-41e7-bbe7-98cadd2a9da8" /> |
| Detalle contraste | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/23dd22bf-bf1e-4aad-b630-6e02a5fff959" /> | Solucionado |
| Detalle texto no expuesto | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/156ca92c-197f-4f10-847e-ec330911b238" /> | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/e6e6512d-c10f-49ef-9d5b-3e918a44c5b7" /> |

---

## 3. Ver detalle de Álbum

Sin hallazgos. Sin cambios.

| | Antes | Después |
|---|---|---|
| Evidencia | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/0b115cf7-c0b6-45f7-b2fa-c9224becc020" /> |  <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/0a665107-1198-4ce7-a2d9-14169dcfc67a" /> |

---

## 4. Listado de Artistas

| # | Hallazgo | Corrección aplicada |
|---|---|---|
| 1 | Contraste: nombre del artista hereda tema oscuro | `color = Color.Black` · `PerformerListElement.kt` |
| 2 | Contraste: descripción con `Color.Gray` (ratio 3.3:1) | `color = Color(0xFF555555)` (ratio 6.9:1) · `PerformerListElement.kt` |
| 3 | Contraste: heading "Artistas" sin color explícito | `color = Color.Black` · `ArtistListScreen.kt` |
| 4 | Descripciones duplicadas: "Ver detalle" idéntico en todos los ítems | `semantics { contentDescription = "Ver detalle de ${performer.name}" }` · `PerformerListElement.kt` |

| | Antes | Después |
|---|---|---|
| Vista general | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/0b34b2f7-1912-4639-b292-2c6e87ad08cf" /> | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/d8ac574c-9d40-44b1-8d3e-55e13f812982" /> |

---

## 5. Coleccionistas

Evaluación no completada (error del escáner). Correcciones aplicadas proactivamente con el mismo patrón identificado.

| # | Hallazgo | Corrección aplicada |
|---|---|---|
| 1 | Contraste: nombre del coleccionista sin color explícito | `color = Color.Black` · `CollectorListElement.kt` |
| 2 | Contraste: heading "Coleccionistas" sin color explícito | `color = Color.Black` · `CollectorListScreen.kt` |
| 3 | Descripciones duplicadas: "Ver detalle" idéntico | `semantics { contentDescription = "Ver detalle de ${collector.name}" }` · `CollectorListElement.kt` |

| | Antes | Después |
|---|---|---|
| Evidencia error scanner | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/ad956119-1918-4091-8a9f-8624fb96933b" /> | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/be6d3a87-0e79-4525-916c-bc81aae1be49" /> |

---

## 6. Agregar artista al álbum

Evaluación no completada (error del escáner). Corrección proactiva en contraste de label.

| # | Hallazgo | Corrección aplicada |
|---|---|---|
| 1 | Contraste: label no enfocado hereda color del tema oscuro | `unfocusedLabelColor = Color(0xFF555555)` · `AlbumArtistFormScreen.kt` |

| | Antes | Después |
|---|---|---|
| Evidencia error scanner | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/c9c75ba3-1c85-48ed-9df0-1d7c21af6efb" /> | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/043ce2fe-c804-45ff-a50f-1e8ac69042fe" /> |

---

## 7. Agregar álbum a colección

Evaluación no completada (error del escáner). Corrección proactiva en contraste de labels.

| # | Hallazgo | Corrección aplicada |
|---|---|---|
| 1 | Contraste: labels no enfocados en los 3 campos del formulario | `unfocusedLabelColor = Color(0xFF555555)` · `CollectorAlbumFormScreen.kt` |

| | Antes | Después |
|---|---|---|
| Evidencia error scanner | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/5c6bf9ec-5ea5-4cad-9dc9-afdfa6392904" /> | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/9011235e-f3e9-4406-bc5c-a5adc530fa02" /> 

---

## 8. Filtros de Álbumes (Bottom Sheet)

| # | Hallazgo | Corrección aplicada |
|---|---|---|
| 1 | Contraste: labels no enfocados en los 3 campos de filtro | `unfocusedLabelColor = Color(0xFF555555)` · `AlbumListScreen.kt` |
| 2 | Handle del Bottom Sheet sin etiqueta | No corregible — componente interno de `ModalBottomSheet` (Material3) sin API pública |

| | Antes | Después |
|---|---|---|
| Vista general | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/c3cee79d-1a6d-4f27-a4e1-76d9fbba5855" /> | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/7e87c6f3-919a-4531-85d5-1b0d297a41af" /> |

---

## Archivos modificados

| Archivo | Módulo(s) |
|---|---|
| `ui/components/AlbumListElement.kt` | Listado de Álbumes |
| `ui/components/PerformerListElement.kt` | Listado de Artistas |
| `ui/components/CollectorListElement.kt` | Coleccionistas |
| `ui/view/AlbumListScreen.kt` | Listado de Álbumes · Filtros |
| `ui/view/ArtistListScreen.kt` | Listado de Artistas |
| `ui/view/CollectorListScreen.kt` | Coleccionistas |
| `ui/view/AlbumFormScreen.kt` | Formulario Agregar Álbum |
| `ui/view/AlbumArtistFormScreen.kt` | Agregar artista al álbum |
| `ui/view/ArtistAlbumFormScreen.kt` | Agregar álbum al artista |
| `ui/view/CollectorAlbumFormScreen.kt` | Agregar álbum a colección |

## Anexos
### Visualización en emulador Resizable
<img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/6364f217-3eb7-4616-9818-4a3b3855258b" />


### Visualización Pixel 5
<img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/33acfd60-15ae-4637-aac3-855ac6aba0bf" />


### Visualización Pixel 9
<img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/934734b3-d7ce-46d5-ac62-0f6601558612" />

<img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/51a4cdc6-f342-4433-a1ab-5b4928cf9d5b" />


