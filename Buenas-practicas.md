# Buenas prácticas: memoria, ANR y accesibilidad

Esta página resume las prácticas aplicadas en la app Vinilos para reducir el consumo de memoria, evitar ANR (*Application Not Responding*) y mejorar la accesibilidad. Cada práctica indica dónde está en el código.

---

## 1. Consumo de memoria

### 1.1 Carga de imágenes con Glide ajustada al tamaño de la vista
Las portadas se piden a Glide con `.override(px, px)` y `.centerCrop()`. Así el bitmap se decodifica al tamaño en que se muestra (64 dp en el listado) y no a la resolución original de la imagen remota. Una portada de 1000×1000 px ocupa unos 4 MB en memoria. Reducida a 64 dp ocupa unos pocos KB.

- `ui/adapters/AlbumListAdapter.kt`: `COVER_DP = 64`, convertido a píxeles con `displayMetrics.density`.
- `ui/CreateAlbumActivity.kt`: la vista previa de la portada usa `.override(PREVIEW_PX)`.

### 1.2 Liberación de bitmaps al reciclar celdas
`AlbumListAdapter` sobrescribe `onViewRecycled` y llama a `Glide.with(view).clear(view)`. Cuando una celda sale de la pantalla, Glide libera su bitmap y cancela las cargas pendientes. Durante el scroll no se acumulan imágenes que ya no se ven.

### 1.3 `ListAdapter` + `DiffUtil` en todas las listas
Todos los adaptadores (`AlbumListAdapter`, `CollectorAdapter`, `CollectorAlbumAdapter`, `CommentAdapter`, `CollectorCommentAdapter`, `FavoritePerformerAdapter`, `TrackAdapter`) extienden `ListAdapter` y se actualizan con `submitList`.

- `DiffUtil` calcula las diferencias en un hilo de fondo y redibuja solo las filas que cambian. No usa `notifyDataSetChanged()`.
- `ItemDiffCallback<T>` es genérico y lo comparten `TrackAdapter` y `CommentAdapter`. Los modelos son `data class`, así que `==` compara por contenido.
- La regla está en `ui/adapters/README.md`.

### 1.4 Singletons perezosos para la red
`RetrofitClient` es un `object` con `OkHttpClient`, `Retrofit` y los servicios declarados `by lazy`. Solo se crea una instancia de cada uno, y solo cuando se usa por primera vez. Así se reutilizan el pool de conexiones y los hilos de OkHttp, y no se reservan recursos al arrancar.

### 1.5 Estado en `ViewModel` y observación ligada al ciclo de vida
- Las Activities obtienen su ViewModel con `by viewModels()`. Los datos sobreviven a la rotación sin volver a pedirlos a la red ni duplicarlos en memoria.
- Los `LiveData` se observan con `observe(this)`. La suscripción se cancela sola al destruir la Activity, lo que evita fugas de la Activity a través de callbacks.
- Las corrutinas se lanzan en `viewModelScope` y se cancelan al limpiarse el ViewModel.

### 1.6 Menos overdraw y menos recursos
Con los reportes de Lint (iteraciones 2 y 3) se hizo lo siguiente:
- **Overdraw:** se quitó el fondo de la vista raíz en login, detalle de álbum, listados y detalle de coleccionista. Ese color ahora lo pinta la ventana desde el tema `Theme.AplicacionVinilos.FondoOscuro`, y cada píxel se dibuja una sola vez.
- **`UnusedResources`:** se eliminaron 9 recursos sin uso (colores y cadenas). El APK y `resources.arsc` quedan más pequeños.
- **`UseCompoundDrawables`:** el ícono y el texto del pie del login pasaron de `LinearLayout` + `ImageView` + `TextView` a un solo `TextView` con drawable. La jerarquía tiene menos vistas.
- Los íconos son *vector drawables* (`ic_chevron_right`, `ic_nav_*`) y no PNG por densidad.

### 1.7 Medición
Con `docs/optimizacion/medir.sh` se midieron Java Heap, Native Heap y `TOTAL PSS` por historia de usuario (`dumpsys meminfo`). Los resultados están en `docs/optimizacion/perfilado.md` y `perfilado-iteracion-3.md`. En los emuladores 2 y 3, el `TOTAL PSS` queda entre 78 y 92 MB, con un Java Heap de 15 a 18 MB.

---

## 2. Evitar ANR

### 2.1 Nada de red ni de I/O en el hilo principal
- Las llamadas a Retrofit son funciones `suspend` y se ejecutan desde `viewModelScope`. Retrofit las saca del hilo principal.
- La UI (Activities) no hace red ni lógica de negocio. Solo observa `UiState<T>` (`Idle`/`Loading`/`Success`/`Error`). Cada paquete define esta regla en su `README.md`.

### 2.2 Cálculo fuera del hilo principal con `Dispatchers.Default`
Los repositorios reciben un `computeDispatcher` (por defecto `Dispatchers.Default`, inyectable para las pruebas) y ejecutan con `withContext` el trabajo que puede crecer con los datos:
- `CollectorRepository.login`: busca el correo en la lista completa de `GET /collectors` en `Dispatchers.Default`. Recorre la lista una sola vez y sin copias intermedias.
- `AlbumRepository.createAlbum`: arma el `AlbumRequest` (trim y formato de fecha) fuera del hilo principal.

### 2.3 Timeouts explícitos en OkHttp
`RetrofitClient` define `connectTimeout(10 s)`, `readTimeout(15 s)` y `callTimeout(30 s)`. Una petición colgada no retiene recursos sin límite, y el usuario ve un error en vez de una pantalla que carga para siempre.

### 2.4 Manejo centralizado de errores
`network/ApiCall.execute` es el único `try/catch` de red. Convierte `HttpException`, `IOException` y `JsonParseException` en `Result.failure` con mensajes legibles ("Sin conexión con el servidor", "Respuesta inválida del servidor"). Ninguna excepción llega sin capturar al hilo principal. Los logs solo se escriben en builds debug.

### 2.5 Controles deshabilitados durante la carga
Mientras una operación está en `Loading`, los botones y campos se deshabilitan con `isEnabled = !loading` (login, crear álbum, agregar track, publicar comentario). Así se evitan envíos repetidos y la acumulación de peticiones por toques múltiples.

### 2.6 StrictMode en debug
`App.kt` activa `StrictMode` (`ThreadPolicy` y `VmPolicy` con `detectAll().penaltyLog()`) solo cuando `BuildConfig.DEBUG` es verdadero. Durante el desarrollo, logcat avisa de cualquier lectura de disco o de red en el hilo principal (la causa típica de ANR) y de fugas de objetos como Activities o cursores.

---

## 3. Accesibilidad

### 3.1 Etiquetas para el lector de pantalla (TalkBack)
- **Imágenes con significado:** `contentDescription` con un recurso de texto: portada del álbum (`@string/portada_album`, `@string/portada`), imagen del artista (`@string/imagen_artista`) y botón flotante de crear álbum (`@string/crear_album`).
- **Imágenes decorativas:** `android:importantForAccessibility="no"` o `contentDescription="@null"` (íconos del login, chevrons de las tarjetas, ícono del formulario). TalkBack las omite y no lee ruido.
- **Botón Volver:** `app:navigationContentDescription="@string/volver"` en la toolbar.
- **Campos de formulario:** cada `TextView` de etiqueta usa `android:labelFor="@id/..."` y apunta a su `EditText` (crear álbum, agregar track, comentario). TalkBack anuncia la etiqueta al enfocar el campo.

### 3.2 Contraste de color
Se aclaró el color del texto secundario (`groove_text_subtle`), del pie del login y de la barra inferior para cumplir el contraste mínimo WCAG (4.5:1 para texto normal). La barra inferior usa además un indicador activo (`Groove.BottomNav.ActiveIndicator`). Así el estado seleccionado no depende solo del color.

### 3.3 Áreas táctiles y tamaño de texto escalable
- Las alturas fijas cambiaron a mínimos: `layout_height="wrap_content"` + `minHeight="?attr/actionBarSize"` en las toolbars, `minHeight="64dp"` en las filas de tracks y `minHeight="48dp"` en el campo de correo. Los objetivos táctiles miden al menos 48 dp, y el contenido crece si el usuario aumenta el tamaño de fuente del sistema sin cortarse.
- Las iniciales del coleccionista usan `autoSizeTextType="uniform"` (8 a 25 sp) con `maxLines="1"` y se ajustan sin desbordar.
- Todos los tamaños de texto están en `sp`.

### 3.4 Textos en recursos y pluralización
- Todos los textos de los layouts y del código están en `strings*.xml` (corrección de `HardcodedText` y `SetTextI18n`). Los textos con datos usan cadenas con parámetros. TalkBack los lee completos y la app se puede traducir.
- Los mensajes de validación con cantidades usan `plurals` y `getQuantityString` ("1 carácter" / "N caracteres").
- La flecha de texto "›" de las tarjetas se reemplazó por el ícono `ic_chevron_right`, marcado como decorativo. TalkBack ya no lee un símbolo suelto.

### 3.5 Tipos de entrada y autocompletado
- Se usa un `inputType` adecuado para cada campo: `textEmailAddress`, `textUri`, `number`, `date`, `textCapWords` y `textMultiLine|textCapSentences`. El sistema muestra el teclado correcto.
- El campo de correo del login declara `autofillHints="emailAddress"`.
- Las pantallas con formularios usan `windowSoftInputMode="adjustResize"`, para que el teclado no tape los campos ni los botones.

### 3.6 Compatibilidad de estilos y fuentes con APIs antiguas
- `android:textFontWeight` (API 28) se marcó con `tools:targetApi="28"`.
- Las familias de fuentes se dividen entre `res/font/` (atributos `app:`, API 24-25) y `res/font-v26/` (atributos `android:`). Así se mantiene la misma jerarquía tipográfica en todos los dispositivos que la app soporta (minSdk 24).

---

## 4. Verificación

| Herramienta | Resultado |
|---|---|
| Android Lint (iteración 3) | De 52 a 1 hallazgo. 0 errores. Queda pendiente `AndroidGradlePluginVersion`. |
| Perfilado (`medir.sh`) | 3 dispositivos × 8 HU. Todos los arranques en frío terminan en `ok`. |
| Accessibility Scanner | Ajustes aplicados en `fix/accesibilidad-scanner`. |
| Pruebas unitarias | `testLocalDebugUnitTest`: 61 pruebas, 0 fallos. |
