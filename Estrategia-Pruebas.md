# Estrategia de pruebas · Aplicación Vinilos

Proyecto: aplicación móvil Android para coleccionistas de música
Responsable de la estrategia: _[nombre]_
Versión: 2.0 (pruebas E2E con Kraken) · Fecha: 31/10/2026

---

## 1. Objetivo

Comprobar, con pruebas automatizadas que cualquier integrante pueda ejecutar, que:

1. Cada historia de usuario (HU) de la iteración cumple sus criterios de aceptación.
2. La aplicación se instala y funciona sin errores en Android desde la versión 5.0 Lollipop (API 21) hasta una versión reciente.
3. Los resultados quedan publicados en el repositorio y cada falla queda registrada como issue.

## 2. Alcance

### HU por iteración

| HU | Nombre | Rol | Responsable | Iteración |
|----|--------|-----|-------------|-----------|
| HU01 | Consultar catálogo de álbumes | Visitante | Diani | 1 |
| HU02 | Consultar la información detallada de un álbum | Visitante | Diani | 1 |
| HU05 | Consultar listado de coleccionistas | Visitante | Juan Pablo | 1 |
| HU06 | Consultar la información detallada de un coleccionista | Visitante | Juan Pablo | 1 |
| HU07 | Crear un álbum | Coleccionista | Johon Al | 1 |
| HU08 | Asociar tracks con un álbum | Coleccionista | Alejandro | 1 |
| HU09 | Comentar un álbum | Coleccionista | Johon Al | 1 |
| HU11 | Agregar álbum a coleccionista | Coleccionista | Alejandro | 1 |

Son las 8 HU definidas en la fase de diseño (prototipo y flujo de usuario «Vinilos · Flujo de usuario»). Además se prueban la pantalla de inicio (elección de rol) y la navegación por la barra inferior.

### Fuera del alcance

- La lógica del backend Vinilos: se trata como sistema externo; solo se prueba que la app lo consume y muestra bien sus datos.
- Autenticación y registro (no hay HU que los defina).
- iOS y tabletas.

## 3. Tipos de prueba

| Tipo | Objetivo | Herramienta | Obligatorio |
|---|---|---|---|
| **E2E automatizadas** | Verificar cada criterio de aceptación desde la interfaz, como lo haría el usuario. | **Kraken** (Cucumber + Appium) | Sí, al menos un escenario por HU |
| **Compatibilidad** | Ejecutar las mismas pruebas E2E en Android 5.0 (API 21) y en una versión reciente. | Kraken + emuladores de Android Studio | Sí |
| **Exploratorias manuales** | Buscar fallas que los escenarios no cubren (rotar pantalla, sin internet, volver atrás). | Lista guía (sección 8) | Sí, antes de cada entrega |
| **Unitarias** | Validar la lógica de ViewModels y repositorios. | JUnit | Complementarias, si hay tiempo |

La estrategia pone el peso en las pruebas E2E, porque son las que verifican directamente los criterios de aceptación y las que evalúa la entrega.

## 4. ¿Por qué Kraken?

- **Escenarios en lenguaje natural (Gherkin).** Los criterios de aceptación ya están escritos como *Dado / Cuando / Entonces*, así que pasan casi directo a archivos `.feature`.
- **Caja negra.** Kraken prueba el APK instalado; no hay que escribir pruebas en Kotlin ni tocar el código de la app.
- **Un mismo proyecto de pruebas para todo el equipo**, independiente de quién desarrolló cada HU.

A tener en cuenta: Kraken necesita Node.js, Appium, Java y el Android SDK con ADB configurados. La sección 6 explica la instalación.

## 5. Entorno de pruebas

### 5.1 Dispositivos

| Dispositivo | Versión de Android | API | Uso |
|---|---|---|---|
| Emulador A (p. ej. Nexus 5) | 5.0 Lollipop | 21 | Versión mínima exigida |
| Emulador B (p. ej. Pixel 6) | 14 o superior | 34+ | Versión actual |
| Celular físico (si hay) | La que tenga | — | Verificación adicional |

### 5.2 Requisito en el proyecto Android

En `app/build.gradle.kts` el valor debe ser:

```kotlin
defaultConfig {
    minSdk = 21   // Android 5.0 Lollipop
}
```

> ⚠️ Las plantillas recientes de Android Studio suelen dejar `minSdk = 24`. Si está en 24, la app ni siquiera se instala en Lollipop. Además, algunas versiones recientes de librerías AndroidX exigen un `minSdk` mayor; si al bajarlo a 21 el build falla, hay que usar versiones compatibles de esas librerías. Esto debe resolverse **antes** de ejecutar las pruebas de compatibilidad.

### 5.3 APK bajo prueba

Se prueba la variante `remoteDebug`, que apunta al backend desplegado:

```bash
./gradlew assembleRemoteDebug
# APK generado en: app/build/outputs/apk/remote/debug/
```

### 5.4 Backend

`https://backvynils-q6yc.onrender.com/`. Render duerme el servidor cuando no se usa y la primera petición puede tardar cerca de un minuto. Antes de ejecutar las pruebas se abre `.../albums` en el navegador para despertarlo, y los escenarios esperan a que la pantalla termine de cargar (sección 7.3).

## 6. Instalación y ejecución de Kraken

### 6.1 Estructura en el repositorio

```
MISW-Software-aplicaciones-moviles/
├── app/                        ← proyecto Android
├── e2e-kraken/                 ← pruebas E2E
│   ├── package.json
│   ├── mobile.json             ← APK, paquete y actividad
│   ├── properties.json         ← datos de prueba
│   └── features/
│       ├── hu01_listado_albumes.feature
│       ├── hu02_detalle_album.feature
│       ├── hu05_listado_coleccionistas.feature
│       ├── hu06_detalle_coleccionista.feature
│       ├── hu07_crear_album.feature
│       ├── hu08_agregar_track.feature
│       ├── hu09_comentar_album.feature
│       ├── hu11_agregar_album_coleccion.feature
│       ├── mobile/step_definitions/step.js
│       └── mobile/support/hooks.js
└── docs/pruebas/               ← resultados (sección 9)
```

### 6.2 Instalación (una vez por computador)

```bash
# Prerrequisitos: Node.js, Java, Android SDK con adb y aapt en el PATH
npm install -g appium
appium driver install uiautomator2

cd e2e-kraken
npm init -y
npm install kraken-node --save
npx kraken-node gen          # crea la carpeta features/ y mobile.json
npx kraken-node doctor       # verifica que todo esté instalado
```

### 6.3 Configurar el APK

```bash
npx kraken-node apk-info ../app/build/outputs/apk/remote/debug/<nombre>.apk
```

Este comando muestra el paquete y la actividad de inicio. Con eso se completa `mobile.json`:

```json
{
  "type": "singular",
  "apk_path": "../app/build/outputs/apk/remote/debug/<nombre>.apk",
  "apk_package": "<paquete de la app>",
  "apk_launch_activity": "<actividad de inicio>"
}
```

### 6.4 Ejecutar

```bash
# 1. Encender el emulador (Android Studio → Device Manager)
# 2. Confirmar que se detecta
adb devices
# 3. Ejecutar todas las pruebas
npx kraken-node run
```

Se ejecuta una vez con el emulador de API 21 y otra con el de API 34+, y se guardan ambos reportes.

## 7. Diseño de los escenarios

### 7.1 Reglas

- **Un archivo `.feature` por HU**, con un escenario por criterio de aceptación.
- **Nombre del escenario = identificador del criterio**, para la trazabilidad (p. ej. `CA01.1 Ver el listado de álbumes`).
- Cada escenario lleva las etiquetas `@user1 @mobile`, que Kraken usa para asignarlo al dispositivo.
- Los escenarios **no dependen de IDs fijos** ni de datos que otro compañero pueda borrar: toman el primer elemento de la lista.

### 7.2 Identificadores en la interfaz

Para que Kraken encuentre los elementos de forma estable, cada componente que se prueba debe tener un `android:id` claro (y las imágenes y botones de solo ícono, un `contentDescription`, que además mejora la accesibilidad). Ejemplos:

| Pantalla | Elemento | id |
|---|---|---|
| Barra inferior | Pestaña Álbumes | `nav_albums` |
| Listado de álbumes | Lista | `rv_albums` |
| Ítem de álbum | Nombre / artista | `tv_album_name`, `tv_album_artist` |
| Detalle de álbum | Nombre, tracks, comentarios | `tv_detail_name`, `rv_tracks`, `rv_comments` |
| Estados | Mensaje vacío / error / reintentar | `tv_empty`, `tv_error`, `btn_retry` |

> El equipo acuerda la lista final de ids y la deja en este documento, para que el desarrollador y quien escribe la prueba usen los mismos.

### 7.3 Ejemplo de escenario (HU01)

```gherkin
Feature: HU01 Consultar catálogo de álbumes

  @user1 @mobile
  Scenario: CA01.1 Ver el listado de álbumes
    Given entro a la aplicación como "visitante"
    When espero a que cargue la lista "rv_albums"
    Then veo al menos un álbum con nombre y artista

  @user1 @mobile
  Scenario: CA01.2 Ir al detalle de un álbum
    Given entro a la aplicación como "visitante"
    When espero a que cargue la lista "rv_albums"
    And toco el primer álbum de la lista
    Then veo la pantalla de detalle del álbum

  @user1 @mobile
  Scenario: CA01.4 El visitante no ve el botón de crear álbum
    Given entro a la aplicación como "visitante"
    When espero a que cargue la lista "rv_albums"
    Then no veo el elemento "fab_create_album"

  @user1 @mobile
  Scenario: CA01.4 El coleccionista ve el botón de crear álbum
    Given entro a la aplicación como "coleccionista"
    When espero a que cargue la lista "rv_albums"
    Then veo el elemento "fab_create_album"
```

> En el flujo, después de elegir el rol la app abre directamente el listado de álbumes, así que no hace falta tocar la pestaña.

### 7.4 Ejemplo de pasos (`features/mobile/step_definitions/step.js`)

```javascript
const { Given, When, Then } = require('@cucumber/cucumber');
const assert = require('assert');

const PKG = '<paquete de la app>';
const byId = (id) => `id=${PKG}:id/${id}`;

Given('entro a la aplicación como {string}', async function (rol) {
  // Botones de la pantalla de inicio: «Ingresar como visitante» / «Ingresar como coleccionista»
  const opcion = await this.driver.$(`android=new UiSelector().text("Ingresar como ${rol}")`);
  await opcion.click();
});

Then('veo el elemento {string}', async function (id) {
  const el = await this.driver.$(byId(id));
  await el.waitForDisplayed({ timeout: 30000 });
});

Then('no veo el elemento {string}', async function (id) {
  const els = await this.driver.$$(byId(id));
  assert.strictEqual(els.length, 0, `El elemento "${id}" no debería verse`);
});

When('toco la pestaña {string}', async function (texto) {
  const tab = await this.driver.$(`android=new UiSelector().text("${texto}")`);
  await tab.click();
});

When('espero a que cargue la lista {string}', async function (id) {
  // Hasta 90 s por si el servidor de Render estaba dormido
  const lista = await this.driver.$(byId(id));
  await lista.waitForDisplayed({ timeout: 90000 });
});

When('toco el primer álbum de la lista', async function () {
  const items = await this.driver.$$(byId('tv_album_name'));
  await items[0].click();
});

Then('veo al menos un álbum con nombre y artista', async function () {
  const nombres = await this.driver.$$(byId('tv_album_name'));
  const artistas = await this.driver.$$(byId('tv_album_artist'));
  assert.ok(nombres.length > 0, 'La lista de álbumes está vacía');
  assert.ok(artistas.length > 0, 'Los álbumes no muestran artista');
});

Then('veo la pantalla de detalle del álbum', async function () {
  const titulo = await this.driver.$(byId('tv_detail_name'));
  await titulo.waitForDisplayed({ timeout: 30000 });
});

Then('no veo el botón {string}', async function (texto) {
  const botones = await this.driver.$$(`android=new UiSelector().textContains("${texto}")`);
  assert.strictEqual(botones.length, 0, `El botón "${texto}" no debería verse`);
});
```

> Los pasos son reutilizables: el mismo «toco la pestaña» sirve para «Coleccionistas» en HU05.

### 7.5 Matriz de trazabilidad · Iteración 1

Los textos entre comillas («») son los del flujo de usuario de la fase de diseño. Si la app final usa otros, se actualizan aquí y en el `.feature`.

**Consultas (rol visitante, salvo donde se indica)**

| HU | Criterio | Escenario Kraken | Archivo |
|---|---|---|---|
| HU01 | CA01.1 Ver listado | Al entrar como visitante se muestran álbumes con nombre y artista | `hu01_listado_albumes.feature` |
| HU01 | CA01.2 Ir al detalle | Tocar un álbum abre su detalle | `hu01_listado_albumes.feature` |
| HU01 | CA01.4 Rol visitante | El visitante no ve el botón «+» | `hu01_listado_albumes.feature` |
| HU01 | CA01.4 Rol coleccionista | El coleccionista sí ve el botón «+» | `hu01_listado_albumes.feature` |
| HU02 | CA02.1 Información | Se ven nombre, artista, año, género, sello y descripción | `hu02_detalle_album.feature` |
| HU02 | CA02.2 Tracks | La sección «Tracks» muestra nombre y duración | `hu02_detalle_album.feature` |
| HU02 | CA02.3 Comentarios | La sección «Comentarios» muestra estrellas y texto | `hu02_detalle_album.feature` |
| HU02 | CA02.5 Volver | La flecha atrás regresa al listado | `hu02_detalle_album.feature` |
| HU02 | CA02.6 Rol visitante | No se ven «Agregar a mi colección», «Agregar track» ni «Comentar» | `hu02_detalle_album.feature` |
| HU02 | CA02.6 Rol coleccionista | Sí se ven los tres botones | `hu02_detalle_album.feature` |
| HU05 | CA05.1 Ver listado | La pestaña «Coleccionistas» muestra seudónimos (@…), sin contacto | `hu05_listado_coleccionistas.feature` |
| HU05 | CA05.2 Buscar | Escribir en «Buscar coleccionista» filtra la lista | `hu05_listado_coleccionistas.feature` |
| HU05 | CA05.3 Sin resultados | Una búsqueda sin coincidencias muestra un mensaje | `hu05_listado_coleccionistas.feature` |
| HU05 | CA05.4 Ir al detalle | Tocar un coleccionista abre su detalle | `hu05_listado_coleccionistas.feature` |
| HU06 | CA06.1 Perfil | Se ve el seudónimo, sin datos de contacto | `hu06_detalle_coleccionista.feature` |
| HU06 | CA06.2 Su colección | Cada álbum muestra nombre, precio y estado («Activo»/«Inactivo») | `hu06_detalle_coleccionista.feature` |
| HU06 | Comentarios | La sección «Comentarios» muestra estrellas y texto | `hu06_detalle_coleccionista.feature` |
| HU06 | Ir a un álbum | Tocar un álbum de su colección abre el detalle del álbum (HU02) | `hu06_detalle_coleccionista.feature` |

**Acciones (rol coleccionista)**

| HU | Criterio | Escenario Kraken | Archivo |
|---|---|---|---|
| HU07 | Crear álbum | Tocar «+», llenar el formulario y «Guardar» muestra «Álbum creado» y el álbum aparece en el listado | `hu07_crear_album.feature` |
| HU07 | Campos obligatorios | «Guardar» con el formulario vacío muestra «Revisa los campos marcados» y «El nombre es obligatorio» | `hu07_crear_album.feature` |
| HU07 | Fecha inválida | Una fecha como `32/13/1984` muestra «Ingresa una fecha válida (dd/mm/aaaa)» | `hu07_crear_album.feature` |
| HU07 | Cancelar | «Cancelar» vuelve al listado sin crear el álbum | `hu07_crear_album.feature` |
| HU08 | Agregar track | Desde el detalle, «Agregar track», nombre y duración `04:10`, «Guardar» muestra «Track agregado» y el track aparece en «Tracks» | `hu08_agregar_track.feature` |
| HU08 | Duración inválida | Una duración fuera del formato minutos:segundos no se guarda | `hu08_agregar_track.feature` |
| HU08 | Cancelar | «Cancelar» vuelve al detalle sin agregar el track | `hu08_agregar_track.feature` |
| HU09 | Comentar | Elegir estrellas, escribir el comentario y «Publicar» muestra «Comentario publicado» y el comentario aparece en el detalle | `hu09_comentar_album.feature` |
| HU09 | Datos incompletos | Sin calificación o sin texto no se publica | `hu09_comentar_album.feature` |
| HU09 | Cancelar | «Cancelar» vuelve al detalle sin publicar | `hu09_comentar_album.feature` |
| HU11 | Agregar a colección | «Agregar a mi colección», precio, estado «Activo» y «Guardar»: el álbum aparece en la colección del coleccionista | `hu11_agregar_album_coleccion.feature` |
| HU11 | Precio vacío | Sin precio no se guarda | `hu11_agregar_album_coleccion.feature` |
| HU11 | Cancelar | «Cancelar» vuelve al detalle sin agregar | `hu11_agregar_album_coleccion.feature` |

**Total: 31 escenarios** (18 de consulta y 13 de acciones).

> Los nombres de los escenarios de HU07, HU08, HU09 y HU11 deben llevar el identificador del criterio que verifican (CA07.x, CA08.x…), tal como aparece en `historias_de_usuario.md`.

**Reglas para los escenarios que crean datos** (HU07, HU08, HU09, HU11):

- Usan nombres únicos con la marca de tiempo (p. ej. `Album E2E 1730390400`, `Track E2E 1730390400`) para no chocar con otras ejecuciones ni con datos de los compañeros.
- Verifican el resultado buscando ese nombre único en pantalla, no contando elementos.
- HU08, HU09 y HU11 trabajan sobre el primer álbum del listado, o mejor, sobre el álbum que crea el escenario de HU07 en la misma ejecución.

**Criterios que no se automatizan con Kraken** (no se pueden provocar en el backend compartido): listado vacío y error de carga. Se verifican manualmente con el modo avión del emulador y se documentan en los resultados.

## 8. Pruebas exploratorias manuales

Antes de cada entrega, cada integrante explora durante 30 minutos una HU que **no** desarrolló, en el emulador de API 21:

- [ ] Girar la pantalla en cada vista.
- [ ] Activar modo avión y reintentar.
- [ ] Volver atrás desde cada pantalla.
- [ ] Desplazarse rápido por los listados.
- [ ] Abrir la app con el servidor dormido.
- [ ] Revisar que no aparezcan datos de contacto de coleccionistas.

Toda falla encontrada se registra como issue.

## 9. Reporte de resultados en el repositorio

### 9.1 Dónde

Por cada ejecución oficial se publica en `docs/pruebas/` (o en la Wiki del repositorio, si el equipo lo prefiere):

```
docs/pruebas/
├── iteracion-1/
│   ├── resultados.md               ← resumen (plantilla abajo)
│   ├── reporte-kraken-api21/       ← reporte HTML generado por Kraken
│   ├── reporte-kraken-api34/
│   └── capturas/
```

### 9.2 Plantilla de `resultados.md`

```markdown
# Resultados de pruebas · Iteración 1
Fecha: __ · APK: remoteDebug, commit __ · Ejecutó: __

## Resumen
| Dispositivo | API | Escenarios | Pasaron | Fallaron |
|---|---|---|---|---|
| Emulador Nexus 5 | 21 | 31 | | |
| Emulador Pixel 6 | 34 | 31 | | |

## Detalle por escenario
| HU | Escenario | API 21 | API 34 | Issue |
|---|---|---|---|---|
| HU01 | CA01.1 Ver listado | ✅ | ✅ | — |
| HU02 | CA02.2 Tracks | ❌ | ✅ | #12 |

## Pruebas manuales
| Caso | Resultado | Issue |
|---|---|---|
| Listado vacío / error (modo avión) | | |
| Exploratoria HU__ | | |
```

### 9.3 Errores como issues

Cada escenario que falle y cada hallazgo exploratorio se registra como **issue de GitHub** con la etiqueta `bug` y una etiqueta de la HU (`HU01`, `HU02`…). Contenido:

- **Título:** `[HU02] Los tracks no aparecen en Android 5.0`
- **Criterio afectado:** CA02.2
- **Pasos para reproducir**, **resultado esperado** y **resultado obtenido**
- **Dispositivo y API**, variante del APK y commit
- **Evidencia:** captura del reporte de Kraken y, si la app se cierra, las líneas de Logcat
- **Severidad:** Crítica (cierre de la app o HU bloqueada), Alta (criterio no se cumple), Media (se cumple con fallas visibles), Baja (cosmética)

Cuando se corrige, el PR menciona el issue (`Fixes #12`), se vuelve a ejecutar el escenario y se actualiza `resultados.md`.

## 10. Proceso en cada sprint

1. **Inicio:** se confirman las HU de la iteración y se actualiza la matriz (sección 7.5).
2. **Durante el desarrollo:** el responsable de cada HU agrega los `id` acordados y escribe el `.feature` de su HU en su rama `feature/HUxx-...`.
3. **Antes del PR a `dev`:** ejecuta `npx kraken-node run` con sus escenarios y adjunta una captura del resultado en el PR.
4. **Cierre:** la responsable de pruebas ejecuta **todos** los escenarios en API 21 y API 34+, publica los resultados (sección 9) y abre los issues.

## 11. Criterios de salida

Una iteración se considera lista para entregar cuando:

- [ ] Cada HU de la iteración tiene al menos un escenario Kraken.
- [ ] Todos los escenarios pasan en API 21 y en API 34+.
- [ ] La app no se cierra en ningún escenario ni en la exploración manual.
- [ ] `docs/pruebas/iteracion-N/resultados.md` está publicado con los reportes.
- [ ] Todo error encontrado tiene su issue, y no quedan issues críticos ni altos abiertos.

## 12. Riesgos y mitigación

| Riesgo | Mitigación |
|---|---|
| La app no se instala en Android 5.0 por `minSdk` o por librerías que exigen una versión mayor. | Revisar `minSdk = 21` y las versiones de librerías al inicio del sprint, no al final. |
| El servidor de Render dormido hace fallar los primeros escenarios. | Despertarlo antes de ejecutar; esperas de hasta 90 s en los pasos de carga. |
| Instalación de Kraken/Appium distinta en cada máquina. | Seguir la sección 6 y validar con `npx kraken-node doctor`. |
| Elementos sin `id` estable hacen que los escenarios se rompan al cambiar textos. | Lista de ids acordada (sección 7.2). |
| Emulador de API 21 lento en computadores con pocos recursos. | Usar una imagen sin Google Play y cerrar aplicaciones pesadas; si no funciona, que lo ejecute otro integrante. |
| Datos del backend compartido cambian entre ejecuciones. | Escenarios sin IDs fijos; nombres únicos al crear datos. |

## 13. Cómo responde esta estrategia a la evaluación

| Aspecto evaluado | Dónde se cubre |
|---|---|
| La estrategia es clara | Estructura por secciones, ejemplos concretos y comandos listos para copiar. |
| Tiene los componentes esperados | Objetivo, alcance, tipos de prueba, entorno, herramientas, diseño de casos, trazabilidad, proceso, criterios de salida, riesgos y reporte (secciones 1–12). |
| Incluye pruebas E2E | Secciones 3, 6 y 7: E2E con Kraken. |
| Implementa las HU de la iteración 1 | Criterio de salida: cada HU con escenario aprobado (sección 11). |
| Sin errores desde Android L | Sección 5: `minSdk = 21` y ejecución en emulador API 21 y API 34+. |
| Cada HU tiene casos automatizados | Matriz de trazabilidad (sección 7.5). |
| E2E con Kraken que se ejecutan exitosamente | Sección 6.4 y reportes de Kraken publicados (sección 9). |
| Resultados en el repositorio y errores como issues | Sección 9: `docs/pruebas/` y issues con etiqueta `bug`. |

---

### Pendientes de confirmar con el equipo
- [ ] Revisar el `minSdk` actual del proyecto.
