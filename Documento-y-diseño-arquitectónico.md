# Arquitectura de Software del proyecto Vinilos - Sprint 1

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

---

## 2. Diagramas arquitectónicos

### 2.1 Diagrama de Componentes

<img width="1263" height="255" alt="imagen" src="https://github.com/user-attachments/assets/5ab237e7-deed-4739-bc96-92f181e07f11" />

### 2.2 Diagrama de Paquetes

<img width="1819" height="1049" alt="imagen" src="https://github.com/user-attachments/assets/ce9bb193-43f4-402d-8ee5-355dc9474afd" />


### 2.3 Diagrama de contexto del sistema

<img width="676" height="149" alt="imagen" src="https://github.com/user-attachments/assets/d213d5cd-3104-4ef7-9434-9daa22db69fd" />


### 2.4 Diagrama de Clases

<img width="2423" height="950" alt="imagen" src="https://github.com/user-attachments/assets/bb6f0722-6430-4742-87b0-97b8eebde0e3" />


### 2.4 Diagrama de dominio simplificado (modelos de negocio)

<img width="714" height="937" alt="imagen" src="https://github.com/user-attachments/assets/d8d29dfd-c39e-46a4-95f5-9ae44c255ad6" />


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

- En móvil: AlbumRepository (implementado).
- En móvil: PerformerRepository y CollectorRepository (pendiente).
- En backend: repositorios TypeORM inyectados en servicios de dominio.

Problema que resuelve:
- Aísla la lógica de recuperación de datos de la capa de presentación.
- Permite sustituir origen de datos (mock, API real, caché) con impacto mínimo.

### 3.3 Service Adapter
Implementación:

- AlbumService (contrato de endpoints con Retrofit, implementado).
- RetrofitInstance (configuración HTTP y serialización, implementado con BASE_URL placeholder).
- Servicios para performers y collectors (pendiente en mobile_app).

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