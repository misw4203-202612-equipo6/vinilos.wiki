Este documento resume la revision del capitulo 12, "Become a performance bug exterminator", aplicada al proyecto Android de Vinilos.

## Diagnostico inicial

La aplicacion ya sigue varias buenas practicas para evitar ANRs:

- Usa `ViewModel` y `viewModelScope.launch` para iniciar operaciones asincronas.
- Usa servicios Retrofit con funciones `suspend`, lo cual evita hacer llamadas de red directamente desde los Composables.
- Usa `LazyColumn` para renderizar listas, evitando componer todos los elementos al mismo tiempo.
- Usa Coil `AsyncImage` para cargar imagenes de forma asincrona.
- No se encontraron patrones peligrosos evidentes como `runBlocking`, `Thread.sleep`, manejo manual de `Bitmap`, o referencias a `Activity` almacenadas en singletons.

## Riesgos encontrados

### Cargas duplicadas

Algunas pantallas cargan datos dos veces: una desde el `init` del `ViewModel` y otra desde `LaunchedEffect(Unit)` en el Composable. Esto no necesariamente causa un ANR, pero aumenta el trabajo de red, el parseo JSON, el uso de memoria y el tiempo de respuesta.

### Falta de cache en repositorios

Los repositorios delegan cada solicitud directamente a Retrofit. Esto significa que al navegar entre pantallas se pueden repetir llamadas para datos que ya fueron obtenidos, como albumes, artistas, coleccionistas y detalles.

El capitulo recomienda cachear datos temporales cuando obtenerlos de nuevo sea mas costoso que reutilizarlos. En esta app aplica especialmente para listados y detalles consultados frecuentemente.

### Carga secuencial en detalle de artista

El detalle de artista consulta los albumes asociados uno por uno para obtener sus tracks. Si un artista tiene muchos albumes, la pantalla puede tardar mucho en responder. Aunque las llamadas `suspend` no bloquean directamente la UI, el usuario recibe una experiencia lenta y se consume mas red de la necesaria.

### Listas sin claves estables

Las listas usan `items(lista)` sin `key`. Compose puede renderizar correctamente asi, pero con claves estables como `key = { it.id }` reutiliza mejor los elementos cuando la lista cambia, se filtra o se recompone.

### Transformaciones durante composicion

Algunos datos, como fechas formateadas, se calculan dentro de los elementos de lista. Para listas pequenas no es grave, pero en listas grandes puede aumentar el costo de composicion. Es mejor preparar estos textos antes o memorizarlos cuando dependan de un solo valor.

## Recomendaciones

- Evitar llamadas duplicadas desde pantalla y `ViewModel`.
- Agregar cache simple en memoria en repositorios para listados y detalles.
- Invalidar cache cuando se creen o asocien entidades.
- Cargar detalles relacionados en paralelo cuando tenga sentido.
- Usar claves estables en `LazyColumn`.
- Reducir calculos repetidos en Composables usando `remember` o estado UI preprocesado.

## Estado de implementacion

Implementado.

## Cambios aplicados

### Cache en repositorios

Se agrego cache simple en memoria para:

- Albumes y detalle de album.
- Bandas y detalle de banda.
- Musicos y detalle de musico.
- Coleccionistas y detalle de coleccionista.
- Artistas combinados.

La cache de listados y la cache de detalles se mantienen separadas para no asumir que el endpoint de listado trae toda la informacion del endpoint de detalle. Esto evita mostrar datos incompletos en pantallas de detalle.

Los repositorios de albumes, bandas y musicos tambien permiten forzar una consulta fresca con `forceRefresh`. Esto se usa en formularios de asociacion, donde es importante calcular los elementos disponibles con el estado mas reciente del backend.

Tambien se agrego invalidacion de cache cuando:

- Se crea un album.
- Se asocia un album a una banda.
- Se asocia un album a un musico.
- Se agregan tracks a un album.

### Menos cargas duplicadas

Se eliminaron llamadas redundantes desde `LaunchedEffect(Unit)` en pantallas cuyo `ViewModel` ya carga los datos al inicializarse. Tambien se agregaron guardas en los metodos de carga para evitar pedir datos otra vez si ya hay informacion o si una carga esta en curso.

Para no dejar datos viejos despues de crear un album, la pantalla de creacion marca una senal `refreshAlbums` al completar la operacion. El listado de albumes escucha esa senal y refresca explicitamente sus datos.

Ademas, los formularios para asociar albumes y artistas usan datos frescos al abrirse. Esto evita que una cache anterior o cambios hechos fuera de la app hagan que aparezcan opciones que ya estan asignadas.

El detalle de artista tambien fuerza datos frescos para el artista y para los albumes usados al construir la lista de tracks. Esta pantalla depende de relaciones que pueden cambiar en otras pruebas o flujos, por lo que usar cache ahi podia mostrar una lista de tracks desactualizada.

### Carga paralela donde aplica

La carga combinada de artistas ahora consulta bandas y musicos en paralelo. Ademas, el detalle de artista obtiene los tracks de los albumes asociados en paralelo, en vez de pedir cada album secuencialmente.

### Listas con claves estables

Las listas principales ahora usan claves estables en `LazyColumn`:

- Albumes: `key = { it.id }`.
- Artistas: `key = { it.id }`.
- Coleccionistas: `key = { it.id }`.

Esto ayuda a Compose a reutilizar elementos durante filtros, recomposiciones y cambios de datos.

### Menos trabajo durante composicion

El formateo de fecha en cada item de album se memoriza con `remember(album.releaseDate)`, evitando repetir el calculo en recomposiciones donde la fecha no cambio.

## Impacto esperado

- Menos llamadas de red repetidas.
- Menor consumo de memoria por evitar parseos y estructuras duplicadas innecesarias.
- Menos espera en pantallas de detalle con varios albumes.
- Menor riesgo de jank por recomposiciones costosas.
- Menor probabilidad de ANRs indirectos causados por exceso de trabajo acumulado alrededor de la UI.

## Verificacion

Se ejecuto:

```bash
sh gradlew assembleDebug
```

Resultado: compilacion exitosa.

Tambien se ejecutaron las pruebas instrumentadas desde Android Studio. Resultado observado:

- 29 pruebas pasadas.
- 1 prueba omitida.
- 30 pruebas totales.
- Duracion aproximada: 2 min 3 s 500 ms.

<img width="1731" height="1045" alt="Screenshot 2026-05-10 at 12 04 05 PM" src="https://github.com/user-attachments/assets/390a1887-f195-43df-a8b5-e347a6112935" />
