Ahora teniendo en cuenta el proyecto y las nuevas funcionalidades agregadas. Ve necesario actualizar la documentación tecnicas. Adjunto

# Arquitectura de Software del proyecto Vinilos

## 1. Descripción general de la arquitectura

### 1.1 Visión arquitectónica del sistema
El sistema Vinilos está compuesto por dos subsistemas:

1. Aplicación móvil Android en Kotlin con Jetpack Compose.
2. API REST en NestJS con TypeORM y PostgreSQL.

El foco de desarrollo es la aplicación móvil. El backend se usa como guía de dominio y de contratos de API para soportar la integración de endpoints necesarios. La arquitectura se ha mantenido estable desde Sprint 1 y se ha expandido de forma incremental en Sprint 2 (HU03–HU09) y Sprint 3 (HU10, HU11, HU15).

### 1.2 Aplicación del patrón MVVM
La app móvil implementa una estructura MVVM con separación explícita de capas:

- Model:
  - Album, AlbumRequest, Performer, PerformerItem, Musician, Band, Collector, CollectorAlbumRequest, Track, Comment.
- View:
  - Home, AlbumListScreen, AlbumDetailScreen, AlbumFormScreen, AlbumEditorScreen, AlbumArtistFormScreen.
  - ArtistListScreen, ArtistDetailScreen, ArtistAlbumFormScreen.
  - CollectorListScreen, CollectorDetailScreen, CollectorAlbumFormScreen, CollectorArtistFormScreen.
  - TrackFormScreen.
- ViewModel:
  - AlbumListScreenViewModel, AlbumDetailScreenViewModel, AlbumFormViewModel, AlbumArtistFormViewModel.
  - PerformerListScreenViewModel, PerformerDetailScreenViewModel, ArtistAlbumFormViewModel.
  - CollectorListScreenViewModel, CollectorDetailScreenViewModel, CollectorAlbumFormViewModel, CollectorArtistFormViewModel.
  - TrackFormScreenViewModel.

### 1.3 Flujo de datos
Flujo implementado de referencia (catálogo de álbumes):

1. El usuario navega desde Home a albums.
2. AlbumListScreen observa state del AlbumViewModel.
3. AlbumViewModel delega en AlbumRepository.
4. AlbumRepository consume AlbumService (Retrofit).
5. AlbumService apunta al endpoint GET /albums del backend.
6. Los datos regresan a la UI mediante StateFlow.

---

## 2. Diagramas arquitectónicos

### 2.1 Diagrama de Componentes

<img width="1263" height="255" alt="imagen" src="https://github.com/user-attachments/assets/5ab237e7-deed-4739-bc96-92f181e07f11" />

### 2.2 Diagrama de Paquetes

<img width="1848" height="1146" alt="imagen" src="https://github.com/user-attachments/assets/83de9937-8c8d-416b-ab39-d54c808f99df" />


### 2.3 Diagrama de contexto del sistema

<img width="676" height="149" alt="imagen" src="https://github.com/user-attachments/assets/d213d5cd-3104-4ef7-9434-9daa22db69fd" />


### 2.4 Diagrama de Clases

<img width="2423" height="950" alt="imagen" src="https://github.com/user-attachments/assets/bb6f0722-6430-4742-87b0-97b8eebde0e3" />


### 2.4 Diagrama de dominio simplificado (modelos de negocio)

<img width="1036" height="815" alt="imagen" src="https://github.com/user-attachments/assets/4fccd46f-c8cf-4a85-8efa-0e5071e2edd7" />


El diagrama muestra las entidades centrales del dominio Vinilos y sus relaciones. `Performer` es una interfaz implementada por `Musician` y `Band`, lo que permite que tanto músicos como bandas sean asociados a álbumes y coleccionistas de forma uniforme. `Album` agrega `Track`s y recibe `Comment`s. `Collector` puede tener álbumes en su colección y artistas favoritos; la relación con `Album` es una clase de asociación (`CollectorAlbum`) que registra el precio y estado de cada ítem en la colección. Los objetos de valor `Genre` y `RecordLabel` restringen los valores válidos del álbum.

> **Nota:** `genre` y `recordLabel` se almacenan como `String` en la app móvil (serializados desde la API REST). Los enums representan los valores de dominio válidos definidos en el backend.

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

- En móvil: AlbumRepository, PerformerRepository, CollectorRepository, MusicianRepository, BandRepository (todos implementados).
- En backend: repositorios TypeORM inyectados en servicios de dominio.

Problema que resuelve:
- Aísla la lógica de recuperación de datos de la capa de presentación.
- Permite sustituir origen de datos (mock, API real, caché) con impacto mínimo.

### 3.3 Service Adapter
Implementación:

- AlbumService, PerformerService, CollectorService, MusicianService, BandService (todos implementados con Retrofit).
- RetrofitInstance (configuración HTTP y serialización, implementado).

Problema que resuelve:
- Encapsula detalles de comunicación remota.
- Evita acoplar ViewModel con infraestructura de red.

---

## Apéndice A - Endpoints backend de referencia (MVP completo)

- Álbumes: GET /albums, GET /albums/{albumId}, POST /albums, PUT /albums/{albumId}, DELETE /albums/{albumId}
- Tracks por álbum: GET /albums/{albumId}/tracks, POST /albums/{albumId}/tracks, PUT /albums/{albumId}/tracks/{trackId}, DELETE /albums/{albumId}/tracks/{trackId}
- Artistas (bandas y músicos): GET /bands, GET /bands/{bandId}, GET /musicians, GET /musicians/{musicianId}
- Relaciones álbum-artista: POST /albums/{albumId}/bands/{bandId}, POST /albums/{albumId}/musicians/{musicianId}
- Coleccionistas: GET /collectors, GET /collectors/{collectorId}
- Favoritos y colecciones: GET /collectors/{collectorId}/performers, POST /collectors/{collectorId}/bands/{bandId}, POST /collectors/{collectorId}/musicians/{musicianId}, POST /collectors/{collectorId}/albums/{albumId}