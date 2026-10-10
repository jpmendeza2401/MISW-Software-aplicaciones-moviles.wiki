<head></head><h1 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Modelo de datos</span></h1><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>1. Descripción general</span></h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>El modelo de datos de Vinilos representa la información relacionada con álbumes musicales, intérpretes, coleccionistas, canciones, comentarios y premios.</span></p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>La estructura identificada a partir del script SQL está compuesta por<span class="Apple-converted-space"> </span></span><strong><span>10 tablas</span></strong><span>, de las cuales ocho corresponden a entidades con atributos propios y dos funcionan como tablas de asociación para representar relaciones de muchos a muchos.</span></p><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>2. Entidades del sistema</span></h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>2.1. Album</span></h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>Representa los álbumes musicales disponibles en la aplicación.</span></p>
Atributo | Tipo de dato inferido | Descripción
-- | -- | --
id | Integer | Identificador único del álbum.
name | String | Nombre del álbum.
cover | String (URL) | Dirección de la imagen de portada.
releaseDate | Date | Fecha de lanzamiento del álbum.
description | Text | Descripción del álbum.
genre | String | Género musical.
recordLabel | String | Sello discográfico.

<h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>5. Consideraciones técnicas</span></h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li><p><span>Los tipos de datos son aproximaciones obtenidas a partir de los valores insertados en el script SQL. Para confirmar los tipos reales, deben consultarse las definiciones de las tablas en PostgreSQL.</span></p></li><li><p><span>Los campos<span class="Apple-converted-space"> </span></span><code><span>birthDate</span></code><span>,<span class="Apple-converted-space"> </span></span><code><span>creationDate</span></code><span><span class="Apple-converted-space"> </span>y<span class="Apple-converted-space"> </span></span><code><span>bandId</span></code><span><span class="Apple-converted-space"> </span>admiten valores nulos en los datos de ejemplo.</span></p></li><li><p><span>El atributo<span class="Apple-converted-space"> </span></span><code><span>type</span></code><span><span class="Apple-converted-space"> </span>de<span class="Apple-converted-space"> </span></span><code><span>Performer</span></code><span><span class="Apple-converted-space"> </span>permite distinguir entre músicos individuales (</span><code><span>Musician</span></code><span>) y bandas (</span><code><span>Band</span></code><span>).</span></p></li><li><p><code><span>CollectorAlbum</span></code><span><span class="Apple-converted-space"> </span>y<span class="Apple-converted-space"> </span></span><code><span>PerformerPrize</span></code><span><span class="Apple-converted-space"> </span>contienen atributos propios, por lo que se documentan como entidades asociativas.</span></p></li><li><p><span>Las tablas<span class="Apple-converted-space"> </span></span><code><span>performer_albums_album</span></code><span><span class="Apple-converted-space"> </span>y<span class="Apple-converted-space"> </span></span><code><span>performer_collectors_collector</span></code><span><span class="Apple-converted-space"> </span>implementan relaciones de muchos a muchos.</span></p></li><li><p><span>Las claves primarias y foráneas se describen conceptualmente; su configuración exacta debe verificarse en el esquema de la base de datos.</span></p></li></ul><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><span>6. Documentación relacionada</span></h2><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255);"><li><p><a href="Home"><span>Inicio de la Wiki</span></a></p></li><li><p><a href="Vision-del-proyecto"><span>Visión del proyecto</span></a></p></li><li><p><a href="Arquitectura-y-diseno"><span>Arquitectura y diseño</span></a></p></li><li><p><a href="Historias-de-usuario"><span>Historias de usuario</span></a></p></li></ul># Modelo de datos

## 1. Descripción general

El modelo de datos de Vinilos representa la información relacionada con álbumes musicales, intérpretes, coleccionistas, canciones, comentarios y premios.

La estructura identificada a partir del script SQL está compuesta por **10 tablas**, de las cuales ocho corresponden a entidades con atributos propios y dos funcionan como tablas de asociación para representar relaciones de muchos a muchos.

## 2. Entidades del sistema

### 2.1. Album

Representa los álbumes musicales disponibles en la aplicación.

| Atributo | Tipo de dato inferido | Descripción |
|---|---|---|
| `id` | Integer | Identificador único del álbum. |
| `name` | String | Nombre del álbum. |
| `cover` | String (URL) | Dirección de la imagen de portada. |
| `releaseDate` | Date | Fecha de lanzamiento del álbum. |
| `description` | Text | Descripción del álbum. |
| `genre` | String | Género musical. |
| `recordLabel` | String | Sello discográfico. |

### 2.2. Performer

Representa a los intérpretes musicales, tanto músicos individuales como bandas.

| Atributo | Tipo de dato inferido | Descripción |
|---|---|---|
| `id` | Integer | Identificador único del intérprete. |
| `name` | String | Nombre del músico o banda. |
| `image` | String (URL) | Dirección de la imagen del intérprete. |
| `description` | Text | Descripción del intérprete. |
| `birthDate` | Date | Fecha de nacimiento del músico. |
| `creationDate` | Date | Fecha de creación de la banda. |
| `type` | String | Tipo de intérprete: `Musician` o `Band`. |
| `bandId` | Integer | Identificador de banda, cuando corresponda. |

### 2.3. Collector

Representa a los usuarios coleccionistas de álbumes musicales.

| Atributo | Tipo de dato inferido | Descripción |
|---|---|---|
| `id` | Integer | Identificador único del coleccionista. |
| `name` | String | Nombre completo del coleccionista. |
| `telephone` | String | Número de contacto. |
| `email` | String | Dirección de correo electrónico. |

### 2.4. Track

Representa las canciones asociadas a un álbum musical.

| Atributo | Tipo de dato inferido | Descripción |
|---|---|---|
| `id` | Integer | Identificador único de la canción. |
| `name` | String | Nombre de la canción. |
| `duration` | Time o String | Duración de la canción. |
| `albumId` | Integer | Referencia al álbum al que pertenece. |

### 2.5. Comment

Representa los comentarios y las calificaciones que los coleccionistas realizan sobre los álbumes.

| Atributo | Tipo de dato inferido | Descripción |
|---|---|---|
| `id` | Integer | Identificador único del comentario. |
| `description` | Text | Contenido del comentario. |
| `rating` | Integer | Calificación asignada al álbum. |
| `albumId` | Integer | Referencia al álbum comentado. |
| `collectorId` | Integer | Referencia al coleccionista que realiza el comentario. |

### 2.6. Prize

Representa los premios y reconocimientos musicales.

| Atributo | Tipo de dato inferido | Descripción |
|---|---|---|
| `id` | Integer | Identificador único del premio. |
| `organization` | String | Organización que otorga el premio. |
| `name` | String | Nombre del premio. |
| `description` | Text | Descripción del premio. |

### 2.7. CollectorAlbum

Representa la asociación entre un coleccionista y un álbum perteneciente a su colección. Esta entidad corresponde a la tabla `collector_album` y contiene información adicional sobre dicha asociación.

| Atributo | Tipo de dato inferido | Descripción |
|---|---|---|
| `id` | Integer | Identificador único del registro. |
| `price` | Numérico | Precio registrado para el álbum. |
| `status` | String | Estado del álbum en la colección. |
| `albumId` | Integer | Referencia al álbum. |
| `collectorId` | Integer | Referencia al coleccionista. |

### 2.8. PerformerPrize

Representa la relación entre un intérprete y un premio recibido, incluyendo la fecha de premiación.

| Atributo | Tipo de dato inferido | Descripción |
|---|---|---|
| `id` | Integer | Identificador único del registro. |
| `premiationDate` | Date | Fecha de entrega del premio. |
| `prizeId` | Integer | Referencia al premio otorgado. |
| `performerId` | Integer | Referencia al intérprete premiado. |

## 3. Tablas de asociación

### 3.1. PerformerAlbumsAlbum

Tabla de asociación que relaciona intérpretes con álbumes musicales.

**Tabla:** `performer_albums_album`

| Atributo | Tipo de dato inferido | Descripción |
|---|---|---|
| `performerId` | Integer | Referencia al intérprete. |
| `albumId` | Integer | Referencia al álbum. |

**Cardinalidad:** muchos a muchos. Un intérprete puede estar asociado a varios álbumes y un álbum puede tener varios intérpretes.

### 3.2. PerformerCollectorsCollector

Tabla de asociación que relaciona intérpretes con coleccionistas.

**Tabla:** `performer_collectors_collector`

| Atributo | Tipo de dato inferido | Descripción |
|---|---|---|
| `performerId` | Integer | Referencia al intérprete. |
| `collectorId` | Integer | Referencia al coleccionista. |

**Cardinalidad:** muchos a muchos. Un intérprete puede estar relacionado con varios coleccionistas y un coleccionista puede estar relacionado con varios intérpretes.

## 4. Relaciones entre entidades

| Entidad de origen | Entidad de destino | Relación | Implementación |
|---|---|---|---|
| `Album` | `Track` | Uno a muchos | `albumId` en `track` |
| `Album` | `Comment` | Uno a muchos | `albumId` en `comment` |
| `Collector` | `Comment` | Uno a muchos | `collectorId` en `comment` |
| `Album` | `Collector` | Muchos a muchos | `collector_album` |
| `Performer` | `Album` | Muchos a muchos | `performer_albums_album` |
| `Performer` | `Collector` | Muchos a muchos | `performer_collectors_collector` |
| `Performer` | `Prize` | Muchos a muchos | `performer_prize` |

## 5. Consideraciones técnicas

- Los tipos de datos son aproximaciones obtenidas a partir de los valores insertados en el script SQL. Para confirmar los tipos reales, deben consultarse las definiciones de las tablas en PostgreSQL.
- Los campos `birthDate`, `creationDate` y `bandId` admiten valores nulos en los datos de ejemplo.
- El atributo `type` de `Performer` permite distinguir entre músicos individuales (`Musician`) y bandas (`Band`).
- `CollectorAlbum` y `PerformerPrize` contienen atributos propios, por lo que se documentan como entidades asociativas.
- Las tablas `performer_albums_album` y `performer_collectors_collector` implementan relaciones de muchos a muchos.
- Las claves primarias y foráneas se describen conceptualmente; su configuración exacta debe verificarse en el esquema de la base de datos.

## 6. Documentación relacionada

- [[Inicio de la Wiki](https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/wiki/Entidades-del-proyecto/Home)](Home)
- [[Visión del proyecto](https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/wiki/Entidades-del-proyecto/Vision-del-proyecto)](Vision-del-proyecto)
- [[Arquitectura y diseño](https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/wiki/Entidades-del-proyecto/Arquitectura-y-diseno)](Arquitectura-y-diseno)
- [[Historias de usuario](https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/wiki/Entidades-del-proyecto/Historias-de-usuario)](Historias-de-usuario)