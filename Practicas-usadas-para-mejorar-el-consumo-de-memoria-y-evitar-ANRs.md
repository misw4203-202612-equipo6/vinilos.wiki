Este documento resume las practicas identificadas en la aplicación "Vinilos" para reducir consumo innecesario de memoria, evitar trabajo bloqueante en la interfaz y disminuir el riesgo de ANRs en la aplicación Android Vinilos.

## Alcance de revision

- Codigo principal en `app/src/main/java/com/example/vynils`.
- Configuracion del modulo Android en `app/build.gradle.kts`.
- Evidencias de pruebas de reconocimiento en `qa-recognition-tests-sprint-3`.

## Practicas implementadas

### 1. Operaciones de red asincronas con coroutines

Los servicios Retrofit declaran sus endpoints como funciones `suspend`, por ejemplo en `AlbumService`, `CollectorService`, `BandService` y `MusicianService`. Esto permite ejecutar llamadas HTTP sin bloquear directamente el hilo principal.

Los ViewModels ejecutan la carga de datos dentro de `viewModelScope.launch`, como se observa en:

- `ui/viewmodel/AlbumListScreenViewModel.kt`
- `ui/viewmodel/AlbumDetailScreenViewModel.kt`
- `ui/viewmodel/CollectorListScreenViewModel.kt`
- `ui/viewmodel/CollectorDetailScreenViewModel.kt`
- `ui/viewmodel/PerformerListScreenViewModel.kt`
- `ui/viewmodel/PerformerDetailScreenViewModel.kt`

Esta separacion reduce el riesgo de ANR porque las pantallas no hacen llamadas de red bloqueantes desde los composables ni desde callbacks directos de UI.

### 2. Uso de ViewModel para conservar estado y evitar recargas innecesarias

Las pantallas delegan la carga y el estado en clases `ViewModel`. Esto evita que la UI tenga que reconstruir o descargar datos cada vez que ocurre una recomposicion de Compose.

Ejemplo en `AlbumListScreenViewModel.kt`:

- Se mantiene `allAlbums`, `filteredAlbums`, `loading`, `error` y filtros dentro de `AlbumUiState`.
- `loadAlbums()` evita recargar cuando ya hay datos o cuando una carga esta en curso.
- `refreshAlbums()` fuerza una recarga solo cuando la pantalla lo solicita explicitamente.

Esta practica ayuda a controlar el numero de operaciones activas y reduce presion de memoria causada por cargas repetidas.

### 3. Estado observable con `StateFlow`

Los ViewModels exponen estados mediante `StateFlow` y actualizan el estado con objetos de UI inmutables. Esto aparece de forma consistente en los ViewModels de albumes, artistas, coleccionistas y formularios.

El beneficio principal es que la UI reacciona a cambios puntuales de estado, en lugar de mantener multiples fuentes de verdad dispersas. Esto reduce recomposiciones innecesarias y facilita limpiar estados de carga/error sin bloquear la pantalla.

### 4. Cache simple en repositorios

Los repositorios mantienen caches en memoria para listas y detalles ya consultados:

- `AlbumRepository` guarda `cachedAlbums` y `cachedAlbumDetails`.
- `CollectorRepository` guarda `cachedCollectors`, `cachedCollectorDetails` y `cachedPerformersByCollector`.
- `BandRepository` guarda `cachedBands` y `cachedBandDetails`.
- `MusicianRepository` guarda `cachedMusicians` y `cachedMusicianDetails`.

Esto evita repetir llamadas HTTP para informacion que ya fue cargada. Menos llamadas de red significa menos latencia percibida, menos trabajo de serializacion/deserializacion y menor probabilidad de que la UI quede esperando operaciones largas.

Tambien existen metodos de invalidacion, por ejemplo:

- `AlbumRepository.invalidateAlbums()`
- `AlbumRepository.invalidateAlbum(id)`
- `CollectorRepository.invalidateCollector(id)`
- `BandRepository.invalidateBand(id)`
- `MusicianRepository.invalidateMusician(id)`

La invalidacion permite mantener consistencia despues de crear albumes, asociar tracks o asociar artistas, sin conservar indefinidamente datos obsoletos.

### 5. Inicializacion diferida de Retrofit y servicios

`RetrofitInstance.kt` usa `by lazy` para crear la instancia de Retrofit y los servicios solo cuando se necesitan:

- `retrofit`
- `albumService`
- `bandService`
- `musicianService`
- `performerService`
- `collectorService`

Esta practica evita crear objetos de red al arranque si aun no se usan, lo que reduce trabajo inicial y consumo temprano de memoria.

### 6. Carga paralela controlada para artistas

`PerformerService.kt` combina bandas y musicos usando `coroutineScope` y `async`:

- `bandService.getBands()`
- `musicianService.getMusicians()`

Al ejecutar estas dos consultas en paralelo, la pantalla de artistas puede completar su informacion en menos tiempo que si las llamadas fueran secuenciales. Esto no elimina el costo de red, pero reduce el tiempo en estado de carga y ayuda a evitar percepciones de congelamiento.

### 7. Listas perezosas en Compose

Las listas principales usan `LazyColumn`, por ejemplo:

- `components/AlbumList.kt`
- `components/PerformerList.kt`
- `components/CollectorList.kt`
- `view/TrackFormScreen.kt`

`LazyColumn` compone y mantiene en memoria principalmente los elementos visibles, en lugar de crear todos los elementos de la lista al mismo tiempo. Esto mejora el consumo de memoria y el rendimiento en scroll.

Ademas, las listas de albumes, artistas y coleccionistas usan `key = { it.id }`, lo que ayuda a Compose a identificar elementos estables y reutilizar composiciones de forma mas eficiente cuando cambian los datos.

### 8. Carga de imagenes con Coil

La aplicacion usa `coil-compose` y `AsyncImage` para portadas e imagenes de artistas/coleccionistas, como en:

- `components/AlbumListElement.kt`
- `components/PerformerListElement.kt`
- `components/CollectorListElement.kt`
- `view/AlbumDetailScreen.kt`
- `view/ArtistDetailScreen.kt`
- `view/CollectorDetailScreen.kt`

Coil gestiona carga asincrona, cache y decodificacion de imagenes, evitando implementar manualmente descargas o bitmaps en memoria. Tambien se usan imagenes `placeholder` y `error`, lo que permite que la UI siga respondiendo aunque una imagen tarde o falle.

### 9. Uso de `remember` para calculos y estado local de UI

En varios composables se usa `remember` para conservar estado local o resultados calculados entre recomposiciones. Un ejemplo concreto esta en `AlbumListElement.kt`, donde la fecha formateada se calcula con:

```kotlin
val releaseDate = remember(album.releaseDate) {
    DateUtils.formatRetrofitDate(album.releaseDate).orEmpty()
}
```

Esto evita repetir transformaciones de datos en cada recomposicion cuando el valor base no cambio.

### 10. Validacion y manejo de errores en ViewModels

Los ViewModels actualizan estados de `loading`, `error` y `success` en lugar de dejar operaciones sin respuesta visual. Por ejemplo, `AlbumListScreenViewModel.kt` captura excepciones y guarda un mensaje de error en el estado.

Esta practica no solo mejora la experiencia de usuario: tambien evita flujos donde la pantalla queda esperando indefinidamente, lo que puede percibirse como bloqueo.

## Practicas de prueba relacionadas con ANRs y estabilidad

En `qa-recognition-tests-sprint-3/test-inventory.md` se documentan pruebas de reconocimiento con Monkey y Logcat. La estrategia incluye:

- Ejecuciones controladas de 100, 1.000, 5.000, 10.000 y 25.000 eventos.
- Uso de seeds reproducibles.
- Monitoreo de crashes nativos con `--monitor-native-crashes`.
- Restriccion de eventos del sistema para concentrar la prueba en la aplicacion.
- Uso de `--throttle 50` en sesiones de mayor volumen para evitar una ejecucion artificialmente agresiva.

Estas pruebas ayudan a detectar pantallas que se quedan en carga, cierres inesperados, tombstones o bloqueos bajo navegacion aleatoria sostenida.

El resumen de cobertura indica 42.100 eventos Monkey ejecutados y evidencia con Logcat, logs de Monkey y screenshots finales.

## Conclusion

La aplicacion aplica varias practicas utiles para reducir consumo de memoria y evitar ANRs: uso de coroutines, ViewModels, `StateFlow`, caches en repositorios, inicializacion diferida, listas perezosas, carga asincrona de imagenes con Coil y pruebas de estabilidad con Monkey/Logcat.

En conjunto, estas decisiones reducen trabajo repetido, evitan bloquear la interfaz con red o procesamiento innecesario y mejoran la capacidad de la app para responder bajo navegacion frecuente o aleatoria. Las principales mejoras pendientes estan relacionadas con optimizacion de build de release, analisis de tombstones y control de crecimiento de caches.
