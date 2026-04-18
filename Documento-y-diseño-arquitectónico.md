# Arquitectura de software del proyecto Vinilos - Sprint 1

## 1. Descripción general de la arquitectura

### 1.1 Visión arquitectónica del sistema
El sistema Vinilos está compuesto por dos subsistemas:

1. Aplicación móvil Android en Kotlin con Jetpack Compose.
2. API REST en NestJS con TypeORM y PostgreSQL.

El foco de desarrollo del Sprint 1 está en la aplicación móvil. El backend se usa como guía de dominio y de contratos de API para soportar la integración de endpoints necesarios durante el sprint.

### 1.2 Aplicación del patrón MVVM
La app móvil implementa una estructura MVVM con separación explícita de capas:

- Model:
  - Album, Performer, Collector, Track, Comment.
- View:
  - Home, AlbumListScreen, PerformerListScreen, CollectorListScreen.
  - Existen archivos para AlbumDetailScreen, PerformerDetailScreen, CollectorDetailScreen y AlbumEditorScreen, actualmente sin lógica implementada.
- ViewModel:
  - AlbumViewModel, PerformerListScreenViewModel, CollectorListScreenViewModel.

### 1.3 Flujo de datos
Flujo implementado de referencia (catálogo de álbumes):

1. El usuario navega desde Home a albums.
2. AlbumListScreen observa state del AlbumViewModel.
3. AlbumViewModel delega en AlbumRepository.
4. AlbumRepository consume AlbumService (Retrofit).
5. AlbumService apunta al endpoint GET /albums del backend.
6. Los datos regresan a la UI mediante StateFlow.

Nota de implementación actual:
- La vista AlbumListScreen ejecuta loadAlbumsMock(), por lo que el flujo remoto loadAlbums() existe pero no es el que se invoca en pantalla actualmente.
- Las vistas de artistas y coleccionistas cargan datos mock desde sus ViewModel.

---

## 2. Diagramas arquitectónicos

### 2.1 Diagrama de Componentes

<img width="1454" height="388" alt="imagen" src="https://github.com/user-attachments/assets/2a13fbdf-e283-4b40-a475-e5aad131d614" />


### 2.2 Diagrama de Paquetes

<img width="2026" height="1049" alt="imagen" src="https://github.com/user-attachments/assets/db71253f-d8b9-469b-9db3-95e6f0bfe9ab" />



### 2.3 Diagrama de contexto del sistema

<img width="886" height="245" alt="imagen" src="https://github.com/user-attachments/assets/1fefa7f1-5dc0-4b9b-af1b-30c7c84f1f3b" />


### 2.4 Diagrama de Clases

<img width="4034" height="1334" alt="imagen" src="https://github.com/user-attachments/assets/85f020cd-352c-4eb7-a396-cc474975eed6" />


### 2.4 Diagrama de dominio simplificado (modelos de negocio)

<img width="714" height="937" alt="imagen" src="https://github.com/user-attachments/assets/bb975a1c-f9c1-459a-9657-3b22ab55f9c5" />


---

## 3. Descripción de patrones utilizados

### 3.1 MVVM
Implementación observable en mobile_app:

- View:
  - Pantallas Compose con renderizado y navegación.
- ViewModel:
  - Manejo de estado con StateFlow y carga de datos.
- Model:
  - Estructuras de dominio para álbumes, artistas, coleccionistas, tracks y comentarios.

Beneficio:
- Reduce acoplamiento entre UI y acceso a datos, y favorece escalabilidad en siguientes sprints.

### 3.2 Repository
Implementación:

- En móvil: AlbumRepository.
- En backend: repositorios TypeORM inyectados en servicios de dominio.

Problema que resuelve:
- Aísla la lógica de recuperación de datos de la capa de presentación.
- Permite sustituir origen de datos (mock, API real, caché) con impacto mínimo.

### 3.3 Service Adapter
Implementación:

- AlbumService (contrato de endpoints con Retrofit).
- RetrofitInstance (configuración HTTP y serialización).

Problema que resuelve:
- Encapsula detalles de comunicación remota.
- Evita acoplar ViewModel con infraestructura de red.

---

## Apéndice A - Endpoints backend de referencia para Sprint 1

- Álbumes: GET /albums, GET /albums/{albumId}, POST /albums, PUT /albums/{albumId}, DELETE /albums/{albumId}
- Tracks por álbum: GET /albums/{albumId}/tracks, POST /albums/{albumId}/tracks, PUT /albums/{albumId}/tracks/{trackId}, DELETE /albums/{albumId}/tracks/{trackId}
- Artistas (bandas y músicos): GET /bands, GET /bands/{bandId}, GET /musicians, GET /musicians/{musicianId}
- Relaciones álbum-artista: POST /albums/{albumId}/bands/{bandId}, POST /albums/{albumId}/musicians/{musicianId}
- Coleccionistas: GET /collectors, GET /collectors/{collectorId}
- Favoritos y colecciones: GET /collectors/{collectorId}/performers, POST /collectors/{collectorId}/bands/{bandId}, POST /collectors/{collectorId}/musicians/{musicianId}, POST /collectors/{collectorId}/albums/{albumId}