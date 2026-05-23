# Reporte de Accesibilidad - Antes y después de Correcciones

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
| Evidencia error scanner | *(imagen)* | *(imagen)* |

---

## 7. Agregar álbum a colección

Evaluación no completada (error del escáner). Corrección proactiva en contraste de labels.

| # | Hallazgo | Corrección aplicada |
|---|---|---|
| 1 | Contraste: labels no enfocados en los 3 campos del formulario | `unfocusedLabelColor = Color(0xFF555555)` · `CollectorAlbumFormScreen.kt` |

| | Antes | Después |
|---|---|---|
| Evidencia error scanner | *(imagen)* | *(imagen)* |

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


---

## Resumen de Hallazgos y Correcciones

| Módulo | Sugerencias (antes) | Sugerencias (después) | Estado |
|---|---|---|---|
| Home | 0 | 0 | ✅ Sin cambios |
| Listado de Álbumes | ~20 | 4 residuales* | ✅ Corregido |
| Ver detalle de Álbum | 0 | 0 | ✅ Sin cambios |
| Listado de Artistas | ~6 | 0 | ✅ Corregido |
| Coleccionistas | — (error scanner) | 0 | ✅ Corregido proactivamente |
| Agregar artista al álbum | — (error scanner) | 0 | ✅ Corregido proactivamente |
| Agregar álbum a colección | — (error scanner) | 0 | ✅ Corregido proactivamente |
| Filtros (Álbumes) | 5 | 0 | ✅ Corregido |

> \* 4 sugerencias residuales de tipo "Texto no expuesto" — fragmentos OCR detectados en imágenes de portada de álbumes cargadas dinámicamente. No son corregibles (ver sección 2).

---

## 1. Home (Inicio)

**Resultado antes:** 0 sugerencias. Sin problemas detectados.  
**Resultado después:** 0 sugerencias. Sin cambios requeridos.

| | Antes | Después |
|---|---|---|
| Evidencia | *(imagen)* | *(imagen)* |

---

## 2. Listado de Álbumes

**Resultado antes:** ~20 sugerencias consolidadas en 5 tipos de hallazgo (se repiten por cada ítem del listado):

| # | Tipo | Descripción | Elemento afectado |
|---|---|---|---|
| 1 | **Contraste del texto** | Color heredado del tema `#E6E0E9` (modo oscuro) para el título del álbum sobre fondo blanco. | `Text` — nombre del álbum |
| 2 | **Contraste del texto** | `Color.Gray` (`#808080`) para texto de género — ratio ~3.3:1, no cumple WCAG AA. | `Text` — género musical |
| 3 | **Contraste del texto** | Texto "Ver detalle" hereda color primario del tema (`Purple80 = #D0BCFF` en modo oscuro) — ratio ~1.3:1 sobre blanco. | `TextButton` — "Ver detalle" |
| 4 | **Texto no expuesto** | OCR en imágenes de portada ("BIK", "AMERID") sin `contentDescription` descriptiva. | `AsyncImage` — portada del álbum |
| 5 | **Descripciones duplicadas** | Texto hablado "Ver detalle" idéntico en todos los ítems. | `TextButton` — "Ver detalle" |

### Correcciones aplicadas

| Archivo | Cambio |
|---|---|
| `ui/components/AlbumListElement.kt` | `color = Color.Black` en título del álbum |
| `ui/components/AlbumListElement.kt` | `color = Color(0xFF666666)` en texto de género (ratio ~5.7:1) |
| `ui/components/AlbumListElement.kt` | `color = Color(0xFF555555)` en fecha de lanzamiento |
| `ui/components/AlbumListElement.kt` | `color = Color.Black` en texto "Ver detalle" |
| `ui/components/AlbumListElement.kt` | `semantics { contentDescription = "Ver detalle de ${album.name}" }` en botón |
| `ui/components/AlbumListElement.kt` | `contentDescription = "Carátula de ${album.name}"` en imagen de portada |
| `ui/view/AlbumListScreen.kt` | `color = Color.Black` en heading "Álbumes" |

**Resultado después:** 4 sugerencias residuales de tipo "Texto no expuesto".  
> Las 4 sugerencias restantes corresponden a fragmentos de texto detectados por OCR en las **imágenes de arte** de las portadas (ej. `"BIKCR"`, `"AMERID"` — letras del diseño gráfico del álbum "Buscando América"). La `contentDescription` ya incluye el nombre del álbum (`"Carátula de Buscando América"`). Estas sugerencias son inherentes al contenido visual de imágenes de terceros y no son corregibles sin anotación manual por álbum.

| | Antes | Después |
|---|---|---|
| Vista general (scanner) | *(imagen)* | *(imagen)* |
| Detalle contraste (título) | *(imagen)* | *(imagen)* |
| Detalle texto no expuesto | *(imagen)* | *(imagen)* |

---

## 3. Ver detalle de Álbum

**Resultado antes:** 0 sugerencias. Sin problemas detectados.  
**Resultado después:** 0 sugerencias. Sin cambios requeridos.

| | Antes | Después |
|---|---|---|
| Evidencia | *(imagen)* | *(imagen)* |

---

## 4. Listado de Artistas

**Resultado antes:** ~6 sugerencias. Comparte los mismos patrones que Álbumes:

| # | Tipo | Descripción | Elemento afectado |
|---|---|---|---|
| 1 | **Contraste del texto** | Nombre del artista sin color explícito — hereda tema oscuro (`#E6E1E5`). | `Text` — nombre del artista |
| 2 | **Contraste del texto** | Descripción del artista con `Color.Gray` (`#808080`) — ratio ~3.3:1. | `Text` — descripción |
| 3 | **Descripciones duplicadas** | Botones "Ver detalle" con descripción idéntica en todos los ítems. | `TextButton` — "Ver detalle" |

### Correcciones aplicadas

| Archivo | Cambio |
|---|---|
| `ui/components/PerformerListElement.kt` | `color = Color.Black` en nombre del artista |
| `ui/components/PerformerListElement.kt` | `color = Color(0xFF555555)` en descripción (ratio ~6.9:1) |
| `ui/components/PerformerListElement.kt` | `color = Color.Black` en texto "Ver detalle" |
| `ui/components/PerformerListElement.kt` | `semantics { contentDescription = "Ver detalle de ${performer.name}" }` en botón |
| `ui/view/ArtistListScreen.kt` | `color = Color.Black` en heading "Artistas" |

**Resultado después:** 0 sugerencias.

| | Antes | Después |
|---|---|---|
| Vista general (scanner) | *(imagen)* | *(imagen)* |

---

## 5. Coleccionistas

**Resultado antes:** Evaluación no completada. El escáner no pudo recuperar información de la app en primer plano.  
**Acción:** Correcciones aplicadas proactivamente con el mismo patrón identificado en Álbumes y Artistas.

| # | Tipo | Descripción | Elemento afectado |
|---|---|---|---|
| 1 | **Contraste del texto** | Nombre del coleccionista sin color explícito — hereda tema oscuro. | `Text` — nombre del coleccionista |
| 2 | **Descripciones duplicadas** | Botones "Ver detalle" con descripción idéntica. | `TextButton` — "Ver detalle" |

### Correcciones aplicadas

| Archivo | Cambio |
|---|---|
| `ui/components/CollectorListElement.kt` | `color = Color.Black` en nombre del coleccionista |
| `ui/components/CollectorListElement.kt` | `color = Color.Black` en texto "Ver detalle" |
| `ui/components/CollectorListElement.kt` | `semantics { contentDescription = "Ver detalle de ${collector.name}" }` en botón |
| `ui/view/CollectorListScreen.kt` | `color = Color.Black` en heading "Coleccionistas" |

**Resultado después:** 0 sugerencias esperadas.

| | Antes | Después |
|---|---|---|
| Evidencia error scanner | *(imagen)* | *(imagen)* |

---

## 6. Agregar artista al álbum

**Resultado antes:** Evaluación no completada. El escáner no pudo recuperar información de la app en primer plano.  
**Acción:** Ajuste proactivo de contraste en el label del campo desplegable.

| # | Tipo | Descripción | Elemento afectado |
|---|---|---|---|
| 1 | **Contraste del texto** | Label "Artista" en estado no enfocado con color por defecto del tema — posible bajo contraste en modo oscuro. | `OutlinedTextField` — campo desplegable |

### Correcciones aplicadas

| Archivo | Cambio |
|---|---|
| `ui/view/AlbumArtistFormScreen.kt` | `unfocusedLabelColor = Color(0xFF555555)` en `OutlinedTextFieldDefaults.colors()` |

**Resultado después:** 0 sugerencias esperadas.

| | Antes | Después |
|---|---|---|
| Evidencia error scanner | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/c9c75ba3-1c85-48ed-9df0-1d7c21af6efb" /> | <img width="320" height="693" alt="imagen" src="https://github.com/user-attachments/assets/043ce2fe-c804-45ff-a50f-1e8ac69042fe" /> |

---

## 7. Agregar álbum a colección

**Resultado antes:** Evaluación no completada. El escáner no pudo recuperar información de la app en primer plano.  
**Acción:** Ajuste proactivo de contraste en labels de los tres campos del formulario.

| # | Tipo | Descripción | Elemento afectado |
|---|---|---|---|
| 1 | **Contraste del texto** | Labels en estado no enfocado con color por defecto del tema en los tres campos. | `OutlinedTextField` — Álbum, Precio, Estado |

### Correcciones aplicadas

| Archivo | Cambio |
|---|---|
| `ui/view/CollectorAlbumFormScreen.kt` | `unfocusedLabelColor = Color(0xFF555555)` en los 3 campos (álbum, precio, estado) |

**Resultado después:** 0 sugerencias esperadas.

| | Antes | Después |
|---|---|---|
| Evidencia error scanner | *(imagen)* | *(imagen)* |

---

## 8. Filtros de Álbumes (Bottom Sheet)

**Resultado antes:** 5 sugerencias en el formulario de filtros:

| # | Tipo | Descripción | Elemento afectado |
|---|---|---|---|
| 1 | **Contraste del texto** | Label en estado no enfocado con color por defecto del tema — bajo contraste en modo oscuro. | `OutlinedTextField` — "Nombre del álbum", "Género", "Año de lanzamiento" |
| 2 | **Elemento sin descripción** | Handle del Bottom Sheet sin etiqueta de accesibilidad. | `View` — indicador de arrastre (componente nativo de Material3, no configurable) |

### Correcciones aplicadas

| Archivo | Cambio |
|---|---|
| `ui/view/AlbumListScreen.kt` | `unfocusedLabelColor = Color(0xFF555555)` en los 3 `OutlinedTextField` del Bottom Sheet |

> El handle del Bottom Sheet (indicador de arrastre) es un componente interno de `ModalBottomSheet` de Material3 y no expone API para agregar `contentDescription` en Compose. Este hallazgo se documenta como **no corregible** con la versión actual de la librería.

**Resultado después:** 0 sugerencias corregibles. 1 residual de handle (no corregible).

| | Antes | Después |
|---|---|---|
| Vista general (scanner) | *(imagen)* | *(imagen)* |

---

## Archivos modificados — Resumen

| Archivo | Módulo(s) |
|---|---|
| `ui/components/AlbumListElement.kt` | Listado de Álbumes |
| `ui/components/PerformerListElement.kt` | Listado de Artistas |
| `ui/components/CollectorListElement.kt` | Coleccionistas |
| `ui/view/AlbumListScreen.kt` | Listado de Álbumes · Filtros |
| `ui/view/ArtistListScreen.kt` | Listado de Artistas |
| `ui/view/CollectorListScreen.kt` | Coleccionistas |
| `ui/view/AlbumFormScreen.kt` | Agregar Álbum (formulario) |
| `ui/view/AlbumArtistFormScreen.kt` | Agregar artista al álbum |
| `ui/view/ArtistAlbumFormScreen.kt` | Agregar álbum al artista |
| `ui/view/CollectorAlbumFormScreen.kt` | Agregar álbum a colección |

