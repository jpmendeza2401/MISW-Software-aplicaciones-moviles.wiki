# Diseño arquitectónico – Aplicación Vinilos

## Documento de arquitectura

Este documento presenta una explicación del diseño arquitectónico de la aplicación móvil **Vinilos**, tomando como alcance las cinco historias de usuario documentadas: consulta del catálogo de álbumes (HU01), consulta del detalle de un álbum (HU02), consulta del listado de coleccionistas (HU05), consulta del detalle de un coleccionista (HU06) y publicación de comentarios sobre un álbum (HU09).

El análisis se organiza a partir de los diagramas de clases, paquetes, componentes y despliegue. Estos diagramas permiten comprender la estructura del dominio, la distribución de responsabilidades dentro de la aplicación, la colaboración entre sus módulos y la comunicación con el backend.

[Documento_Arquitectura_Vinilos_Grupo06.docx](https://github.com/user-attachments/files/34887504/Documento_Arquitectura_Vinilos_Grupo06.docx)


## 1. Introducción

La aplicación móvil Vinilos se estructura mediante una arquitectura por capas que separa la interfaz de usuario, la lógica de presentación, el acceso a datos y la comunicación con los servicios remotos.

El diseño contempla dos módulos funcionales principales:

- **Módulo de Álbumes:** agrupa la consulta del catálogo, la visualización del detalle de un álbum y la publicación de comentarios.
- **Módulo de Coleccionistas:** agrupa la consulta del listado de coleccionistas y la visualización de su información detallada.

Las cinco historias de usuario comparten componentes de infraestructura, especialmente repositorios y adaptadores de servicio, con el propósito de reutilizar la comunicación con el backend y evitar la duplicación de lógica.

## 2. Objetivo

Describir la arquitectura de la aplicación móvil Vinilos y explicar cómo se relacionan sus componentes para implementar las cinco historias de usuario. Se busca identificar las responsabilidades de las capas, los elementos que participan en cada flujo funcional y los mecanismos de comunicación entre la aplicación Android, la API REST y la base de datos.

## 3. Alcance de las historias de usuario

### 3.1 HU01 – Consultar catálogo de álbumes

Esta historia permite que el usuario consulte el conjunto de álbumes disponibles en Vinilos. La aplicación presenta un listado de álbumes y utiliza un adaptador para organizar los elementos visuales de la lista. La información es solicitada desde la capa de presentación, pasa por el ViewModel y el repositorio, y finalmente se obtiene mediante el servicio de comunicación con la API.

- **Vista principal:** `AlbumListActivity`.
- **Adaptador de listado:** `AlbumListAdapter`.
- **Lógica de presentación:** `AlbumListViewModel`.
- **Acceso a datos:** `AlbumListRepository`.
- **Comunicación remota:** `AlbumService` y `ApiService`.
- **Modelo principal involucrado:** `Album`.

### 3.2 HU02 – Consultar información detallada del álbum

Esta historia permite seleccionar un álbum del catálogo y consultar su información ampliada. La vista de detalle presenta los atributos propios del álbum y la información relacionada, como canciones, comentarios, intérpretes y banda, de acuerdo con los datos disponibles en el servicio.

- **Vista de detalle:** `AlbumDetailActivity`.
- **Adaptador de comentarios:** `CommentAdapter`.
- **Lógica de presentación:** `AlbumViewModel` y `AlbumBandViewModel`.
- **Acceso a datos:** `AlbumViewRepository` y `AlbumBandRepository`.
- **Comunicación remota compartida:** `AlbumService` y `ApiService`.
- **Modelos relacionados:** `Album`, `Track`, `Comment`, `Performer` y `Band`.

### 3.3 HU05 – Consultar listado de coleccionistas

Esta historia permite que el usuario consulte el listado de coleccionistas registrados en Vinilos. La aplicación presenta una lista con la información principal de cada coleccionista, incluyendo su nombre, iniciales y estadísticas relacionadas con la cantidad de álbumes y artistas favoritos. El listado se obtiene desde el servicio remoto y se organiza visualmente mediante un adaptador. Además, permite seleccionar un coleccionista para acceder a su información detallada.

- **Vista principal:** `CollectorListActivity`.
- **Adaptador de listado:** `CollectorAdapter`.
- **Lógica de presentación:** `CollectorViewModel`.
- **Acceso a datos:** `CollectorRepository`.
- **Adaptador de servicio:** `CollectorServiceAdapter`.
- **Comunicación remota:** `ApiService`.
- **Modelo principal involucrado:** `Collector`.
- **Modelos relacionados:** `CollectorAlbum`, `Performer` y `Comment`.

### 3.4 HU06 – Consultar información detallada de coleccionista

Esta historia permite seleccionar un coleccionista del listado y consultar su información detallada. La aplicación presenta sus datos personales, como nombre, identificador, teléfono y correo electrónico. Adicionalmente, permite consultar mediante pestañas los álbumes que tiene asociados, sus intérpretes favoritos y los comentarios realizados. La información se obtiene mediante una solicitud específica al servicio remoto utilizando el identificador del coleccionista seleccionado.

- **Vista de detalle:** `CollectorDetailActivity`.
- **Adaptador de álbumes del coleccionista:** `CollectorAlbumAdapter`.
- **Adaptador de intérpretes favoritos:** `FavoritePerformerAdapter`.
- **Adaptador de comentarios:** `CollectorCommentAdapter`.
- **Lógica de presentación:** `CollectorDetailViewModel`.
- **Acceso a datos:** `CollectorRepository`.
- **Adaptador de servicio:** `CollectorServiceAdapter`.
- **Comunicación remota:** `ApiService`.
- **Modelos principales involucrados:** `Collector`, `CollectorAlbum`, `Performer` y `Comment`.

### 3.5 HU09 – Comentar un álbum

Esta historia permite que un coleccionista autenticado publique comentarios sobre un álbum desde su pantalla de detalle. La aplicación presenta un formulario para ingresar la descripción del comentario y seleccionar una calificación de una a cinco estrellas. Antes de enviar la información, se realizan validaciones para verificar que la descripción no esté vacía, que no supere los 600 caracteres y que la calificación se encuentre dentro del rango permitido. Una vez validado el formulario, la información se envía al servicio remoto mediante una solicitud POST, asociando el comentario con el álbum y el coleccionista que inició sesión. Cuando la publicación es exitosa, se actualiza la información del álbum para mostrar el nuevo comentario en el listado.

- **Vista donde se publica el comentario:** `AlbumDetailActivity`.
- **Adaptador de visualización de comentarios:** `CommentAdapter`.
- **Lógica de presentación y publicación:** `AlbumViewModel`.
- **Validación del formulario:** `CommentValidator`.
- **Acceso a datos:** `AlbumRepository`.
- **Adaptador de servicio:** `AlbumServiceAdapter`.
- **Comunicación remota:** `AlbumService`.
- **Gestión de sesión del coleccionista:** `CollectorSession`.
- **Modelos involucrados:** `Comment`, `CommentRequest` y `CollectorRef`.

## 4. Arquitectura de la aplicación

La aplicación móvil se organiza mediante capas que separan las responsabilidades y reducen el acoplamiento entre la interfaz, la lógica de presentación, el acceso a datos y la comunicación con el backend.

### 4.1 Capa de presentación (UI / View)

Contiene las Activities y los adaptadores que interactúan directamente con el usuario y presentan la información.

Entre sus componentes se encuentran:

- `MainActivity`: gestiona la navegación principal mediante `BottomNavigationView`.
- `AlbumListActivity`: presenta el catálogo de álbumes.
- `AlbumDetailActivity`: presenta la información detallada de un álbum y permite publicar comentarios.
- `CollectorListActivity`: presenta el listado de coleccionistas.
- `CollectorDetailActivity`: presenta la información detallada de un coleccionista.
- `LoginActivity`: permite iniciar sesión.

También agrupa adaptadores como `AlbumListAdapter`, `CommentAdapter`, `TrackAdapter`, `CollectorAdapter`, `CollectorAlbumAdapter`, `FavoritePerformerAdapter` y `CollectorCommentAdapter`, encargados de representar colecciones de datos en la interfaz.

### 4.2 Capa ViewModel

Gestiona la lógica de presentación y actúa como intermediaria entre las vistas y los repositorios. Recibe las acciones de la interfaz, coordina las consultas y expone el estado mediante `LiveData`. La vista observa esos estados mediante ViewBinding y envía comandos al ViewModel sin conocer los detalles de la capa de datos.

Los componentes identificados son:

- `AlbumListViewModel`.
- `AlbumViewModel`.
- `AlbumBandViewModel`.
- `CollectorViewModel`.
- `CollectorDetailViewModel`.
- `LoginViewModel`.

### 4.3 Capa Data / Repository

Se encarga de gestionar el acceso a los datos y abstraer las fuentes de información utilizadas por los ViewModels. Los repositorios aíslan la lógica de presentación de los detalles de obtención de datos y devuelven resultados mediante `Result<T>`.

Está conformada por:

- `AlbumListRepository`: obtiene la información del catálogo.
- `AlbumRepository`: gestiona operaciones de datos relacionadas con álbumes, incluida la publicación de comentarios.
- `AlbumBandRepository`: obtiene información complementaria de bandas e intérpretes.
- `CollectorRepository`: obtiene el listado y la información detallada de los coleccionistas.

### 4.4 Capa Network (Service Adapter)

Cada repositorio accede a la API REST a través de un adaptador de servicio (*Service Adapter*), en lugar de comunicarse directamente con Retrofit. Los adaptadores adaptan las interfaces de los servicios al contrato esperado por cada repositorio.

Los adaptadores identificados son:

- `AlbumListServiceAdapter`.
- `AlbumServiceAdapter`.
- `AlbumBandServiceAdapter`.
- `CollectorServiceAdapter`.

La clase `ApiCall` centraliza el manejo de errores HTTP, de red y de parseo. En particular, `AlbumServiceAdapter` utiliza `AlbumService` y delega el manejo común de errores en `ApiCall`, mientras que `CollectorServiceAdapter` utiliza directamente `ApiService`.

### 4.5 Capa Network y Data / Model

La capa Network contiene los servicios y adaptadores que realizan las operaciones de comunicación remota. `AlbumService` y `ApiService` definen las operaciones disponibles para comunicarse con el backend.

La capa Data / Model contiene las entidades que representan los datos utilizados por la aplicación y que se reciben de la API ya parseados. Entre ellas se encuentran:

- `Album`.
- `Band`.
- `Comment`.
- `Performer`.
- `Track`.
- `Collector`.
- `CollectorAlbum`.
- `CommentRequest`.
- `CollectorRef`.

## 5. Análisis del diagrama de clases

El diagrama de clases representa las entidades del dominio Vinilos, sus atributos y las relaciones entre ellas.

La clase `Album` es central para HU01 y HU02: en la consulta del catálogo permite identificar cada álbum y, en la consulta detallada, sirve como punto de entrada para recuperar sus datos y relaciones.

Para el catálogo, `Album` contiene atributos como identificador, nombre, portada, fecha de lanzamiento, descripción, género y sello discográfico. En el detalle, sus relaciones con `Track`, `Comment` y `Performer` permiten ampliar la información presentada. La asociación `PerformerAlbumsAlbum` representa la relación entre álbumes e intérpretes.

El modelo también contempla las entidades `Collector` y `CollectorAlbum`, junto con las relaciones de coleccionistas, comentarios e intérpretes. Estas entidades son relevantes para HU05 y HU06, mientras que `Comment` participa tanto en la consulta del detalle como en la publicación de comentarios de HU09.

En conjunto, el diagrama muestra cómo las entidades principales del dominio se relacionan para soportar las funcionalidades de álbumes y coleccionistas.

**Figura 1. Diagrama de clases del dominio Vinilos.**

## 6. Análisis del diagrama de paquetes

El diagrama de paquetes organiza la aplicación móvil por capas. Esta separación permite mantener delimitadas las responsabilidades y reduce el acoplamiento entre la interfaz, la lógica de presentación, el acceso a datos y la comunicación con el backend.

Los paquetes principales son:

- **UI (View):** contiene las Activities y los adaptadores que presentan la información y permiten la interacción del usuario.
- **ViewModel:** agrupa los componentes que coordinan las acciones de la interfaz, las consultas y los estados de presentación.
- **Data / Repository:** contiene los repositorios que aíslan a los ViewModels de los detalles de obtención de datos.
- **Network (Service Adapter):** contiene los adaptadores que conectan los repositorios con los servicios de comunicación.
- **Network:** contiene las interfaces de servicio, como `AlbumService` y `ApiService`, y el manejo común de llamadas mediante `ApiCall`.
- **Data / Model:** contiene las entidades que representan la información utilizada por las funcionalidades.

La incorporación de los adaptadores de servicio permite que los repositorios no dependan directamente de Retrofit. De esta manera, la comunicación remota queda encapsulada y se facilita el manejo uniforme de respuestas y errores.

**Figura 2. Diagrama de paquetes de la aplicación móvil.**

## 7. Análisis del diagrama de componentes

El diagrama de componentes representa la organización y colaboración de los módulos que conforman la aplicación móvil Vinilos para implementar las cinco historias de usuario analizadas.

La arquitectura se organiza en dos módulos funcionales principales: **Álbumes** y **Coleccionistas**. Ambos son accesibles mediante la barra de navegación inferior (*Bottom Navigation*), que permite cambiar entre las funcionalidades principales de la aplicación. Cada módulo mantiene una separación de responsabilidades entre la interfaz de usuario, la lógica de presentación, el acceso a datos y la comunicación con los servicios remotos.

### 7.1 Navegación principal

La navegación principal está gestionada por `MainActivity`, que contiene el componente `BottomNavigationView`. Este componente permite acceder a las dos secciones principales de la aplicación: Álbumes y Coleccionistas.

Desde Álbumes, el usuario puede consultar el catálogo y seleccionar un álbum para acceder a su información detallada. Desde Coleccionistas, puede consultar el listado y seleccionar un coleccionista para visualizar su información.

### 7.2 Módulo de Álbumes

Este módulo agrupa las funcionalidades relacionadas con la consulta de álbumes y la publicación de comentarios. Comprende HU01, HU02 y HU09.

#### HU01 – Consultar catálogo de álbumes

El usuario accede a `AlbumListActivity`, donde los álbumes se presentan mediante `AlbumListAdapter`. La actividad se comunica con `AlbumListViewModel`, que coordina la consulta a través de `AlbumListRepository`. Este repositorio utiliza `AlbumListServiceAdapter` para obtener la información del servicio remoto y actualizar el listado presentado en pantalla.

#### HU02 – Consultar detalle del álbum

Cuando el usuario selecciona un álbum, se accede a `AlbumDetailActivity`, que utiliza `AlbumViewModel` para coordinar la consulta de información detallada. El repositorio `AlbumViewRepository` gestiona la recuperación de los datos del álbum mediante `AlbumServiceAdapter`.

Cuando se requiere información complementaria sobre bandas e intérpretes, intervienen `AlbumBandViewModel` y `AlbumBandRepository`, que utilizan `AlbumBandServiceAdapter`. Los comentarios asociados al álbum se presentan mediante `CommentAdapter`.

#### HU09 – Publicar comentarios sobre un álbum

Esta funcionalidad reutiliza `AlbumDetailActivity` y `AlbumViewModel`, incorporando componentes adicionales para publicar comentarios. `CommentValidator` realiza las validaciones de la descripción y la calificación ingresadas por el usuario, mientras que `CollectorSession` proporciona la información de la sesión del coleccionista autenticado.

Una vez validados los datos, `AlbumViewModel` coordina la operación mediante `AlbumRepository`, que utiliza `AlbumServiceAdapter` para gestionar la solicitud de publicación hacia el backend. Cuando la operación es exitosa, se actualiza la información del álbum para permitir la visualización del nuevo comentario mediante `CommentAdapter`.

### 7.3 Módulo de Coleccionistas

Este módulo agrupa las funcionalidades relacionadas con la consulta de coleccionistas y su información detallada. Comprende HU05 y HU06.

#### HU05 – Consultar listado de coleccionistas

El usuario accede a `CollectorListActivity`, donde los coleccionistas se presentan mediante `CollectorAdapter`. La actividad utiliza `CollectorViewModel` para coordinar la consulta del listado a través de `CollectorRepository`.

El repositorio delega la comunicación remota en `CollectorServiceAdapter`, que adapta las operaciones de `ApiService` y gestiona las respuestas y errores asociados a las solicitudes HTTP.

#### HU06 – Consultar detalle del coleccionista

Al seleccionar un coleccionista, se accede a `CollectorDetailActivity`, que utiliza `CollectorDetailViewModel` para consultar la información correspondiente mediante `CollectorRepository`.

La información obtenida se organiza en diferentes secciones de la interfaz, utilizando `CollectorAlbumAdapter` para los álbumes asociados, `FavoritePerformerAdapter` para los intérpretes favoritos y `CollectorCommentAdapter` para los comentarios realizados por el coleccionista.

### 7.4 Capa Network y comunicación con el backend

La capa Network centraliza la comunicación entre la aplicación móvil y el backend REST de Vinilos. En esta capa se encuentran los adaptadores de servicio, `AlbumService`, `ApiService` y `ApiCall`.

Los componentes Service Adapter actúan como intermediarios entre los repositorios y los servicios de comunicación, adaptando las operaciones remotas y facilitando el manejo de respuestas y errores. `AlbumServiceAdapter` utiliza `AlbumService` y delega el manejo común de errores en `ApiCall`, mientras que `CollectorServiceAdapter` utiliza directamente `ApiService`.

`ApiService` permite ejecutar solicitudes hacia el backend utilizando HTTP y REST para el intercambio de información en formato JSON. Así, las funcionalidades reutilizan la infraestructura de comunicación sin implementar las solicitudes remotas directamente desde las Activities o los ViewModels.

### 7.5 Reutilización de componentes

El diseño evidencia la reutilización de componentes entre las historias de usuario:

- En el módulo de Álbumes, HU09 comparte `AlbumDetailActivity` y `AlbumViewModel` con HU02, incorporando componentes adicionales para la validación y publicación de comentarios.
- En el módulo de Coleccionistas, HU05 y HU06 comparten `CollectorRepository` y `CollectorServiceAdapter`, reutilizando los mecanismos de consulta y comunicación con el backend.
- La capa Network centraliza las operaciones de comunicación remota y mantiene separados los componentes de presentación, acceso a datos y servicios.

Esta organización favorece la modularidad, reduce la duplicación de lógica y facilita el mantenimiento y la evolución de la aplicación móvil.

**Figura 3. Diagrama de componentes para las historias de usuario.**

## 8. Análisis del diagrama de despliegue

El diagrama de despliegue representa dónde se ejecutan los elementos de la solución y cómo se comunican en tiempo de ejecución. La arquitectura se distribuye en el dispositivo móvil, la red Internet, el servidor de aplicaciones y el servidor de persistencia.

### 8.1 Dispositivo móvil

La aplicación Vinilos se instala como un APK y se ejecuta sobre Android OS. Dentro de la aplicación se organizan las responsabilidades en UI (View), ViewModel y Repository. La interfaz presenta los datos; los ViewModels coordinan las acciones y el estado de presentación; y los repositorios solicitan la información remota.

### 8.2 Comunicación por Internet

El dispositivo móvil se comunica con el backend mediante solicitudes y respuestas HTTP, utilizando HTTPS para proteger el transporte cuando está habilitado en el entorno. La API expone recursos REST y utiliza JSON como formato de intercambio de datos.

### 8.3 Servidor de aplicaciones

El servidor aloja la API REST Vinilos. Las peticiones recibidas son atendidas por los controladores, que delegan las operaciones en los servicios responsables de ejecutar la lógica de negocio. Esta separación mantiene los puntos de entrada HTTP separados de las reglas y operaciones del sistema.

### 8.4 Servidor de persistencia

El servidor de persistencia aloja la base de datos Vinilos. Los servicios del backend realizan las consultas y transacciones necesarias para recuperar la información solicitada. La comunicación entre la capa de servicios y la base de datos se representa mediante SQL.

**Figura 4. Diagrama de despliegue de la aplicación Vinilos.**

## 9. Relación y trazabilidad entre los diagramas

Los diagramas describen diferentes perspectivas de una misma solución. La trazabilidad permite comprobar que los elementos funcionales identificados en las historias de usuario se reflejan en las clases, paquetes, componentes y nodos de despliegue.

| Perspectiva | HU01 – Catálogo | HU02 – Detalle de álbum | HU05 – Listado de coleccionistas | HU06 – Detalle de coleccionista | HU09 – Comentar álbum |
|---|---|---|---|---|---|
| **Clases / modelos** | `Album` | `Album`, `Track`, `Comment`, `Performer`, `Band` | `Collector` y modelos relacionados | `Collector`, `CollectorAlbum`, `Performer`, `Comment` | `Comment`, `CommentRequest`, `CollectorRef` |
| **Presentación** | `AlbumListActivity`, `AlbumListAdapter` | `AlbumDetailActivity`, `CommentAdapter` | `CollectorListActivity`, `CollectorAdapter` | `CollectorDetailActivity` y sus adaptadores | `AlbumDetailActivity`, `CommentAdapter` |
| **ViewModel** | `AlbumListViewModel` | `AlbumViewModel`, `AlbumBandViewModel` | `CollectorViewModel` | `CollectorDetailViewModel` | `AlbumViewModel` |
| **Repositorio** | `AlbumListRepository` | `AlbumViewRepository`, `AlbumBandRepository` | `CollectorRepository` | `CollectorRepository` | `AlbumRepository` |
| **Comunicación** | `AlbumListServiceAdapter` | `AlbumServiceAdapter`, `AlbumBandServiceAdapter` | `CollectorServiceAdapter` | `CollectorServiceAdapter` | `AlbumServiceAdapter` |
| **Propósito** | Consultar el catálogo | Consultar los datos y relaciones del álbum | Consultar coleccionistas | Consultar la información de un coleccionista | Validar y publicar un comentario |

En el despliegue, las cinco historias utilizan el mismo esquema general de ejecución: la aplicación Android realiza solicitudes a la API REST a través de Internet; el servidor de aplicaciones procesa las solicitudes y accede a la base de datos para recuperar o modificar la información correspondiente.

## 10. Consideraciones y recomendaciones

- Mantener una única responsabilidad por capa: las Activities no deberían contener lógica de acceso a datos ni ejecutar directamente las consultas HTTP.
- Centralizar la comunicación remota en los servicios y adaptadores para reutilizar la configuración de red, el manejo de errores y la serialización.
- Mantener los repositorios como intermediarios entre los ViewModels y las fuentes de datos, evitando que los ViewModels dependan directamente de detalles de Retrofit, HTTP o persistencia.
- Verificar que el identificador del álbum seleccionado desde el catálogo se transfiera a la pantalla de detalle para consultar el recurso correcto.
- Definir y documentar qué datos entrega cada endpoint. Si comentarios, canciones, intérpretes o información de coleccionistas se consultan mediante endpoints separados, reflejar esas solicitudes en el diagrama de componentes.
- En el diagrama de despliegue, distinguir claramente el protocolo de transporte (HTTPS), el estilo de integración (REST), el formato de intercambio (JSON) y el protocolo de acceso a base de datos (por ejemplo, SQL).
- Asegurar que los nombres de los componentes coincidan con los paquetes y clases reales del proyecto. Si un componente propuesto no existe en la implementación, ajustar el diagrama.
- Mantener actualizados los diagramas cuando se incorporen nuevas funcionalidades o se modifiquen las responsabilidades de los componentes.

## 11. Conclusiones

La arquitectura de la aplicación móvil Vinilos separa las responsabilidades de presentación, lógica de presentación, acceso a datos y comunicación con el backend. Esta organización permite implementar las cinco historias de usuario mediante dos módulos funcionales principales: Álbumes y Coleccionistas.

El módulo de Álbumes utiliza `AlbumListActivity`, `AlbumDetailActivity`, sus ViewModels y repositorios para consultar el catálogo y el detalle de los álbumes. HU09 reutiliza la pantalla de detalle y la lógica de presentación para incorporar la validación y publicación de comentarios.

El módulo de Coleccionistas utiliza `CollectorListActivity` y `CollectorDetailActivity`, junto con sus respectivos ViewModels, adaptadores y el repositorio compartido, para consultar el listado y la información detallada de los coleccionistas.

La incorporación de Service Adapters permite centralizar la comunicación con los servicios remotos y mantener a los repositorios desacoplados de los detalles de implementación de la red. Finalmente, los diagramas de clases, paquetes, componentes y despliegue ofrecen perspectivas complementarias que facilitan la comprensión, el mantenimiento y la evolución de la aplicación.

---

## Observación para la publicación en la Wiki

El documento Word contiene los cuatro diagramas como imágenes. Para que también aparezcan en la Wiki, es necesario subir esas imágenes como archivos adjuntos y reemplazar las referencias a las figuras por sus rutas o enlaces correspondientes.

Además, en el documento original, el pie de la Figura 3 dice que el diagrama de componentes corresponde a las historias HU01 y HU02, aunque el análisis de la sección 5 describe los cinco flujos HU01, HU02, HU05, HU06 y HU09. Conviene ajustar ese pie de figura para que coincida con el alcance real del diagrama.
