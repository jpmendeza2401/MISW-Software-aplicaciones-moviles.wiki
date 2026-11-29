<html><head></head><body><h1>Video · Recorrido de la app y pruebas de la iteración 3</h1>
<blockquote>
<p><strong>Groove · Vinilos</strong> — Android · Kotlin · MVVM
Entrega final · 28/11/2026 · Responsable de pruebas: Diana Cardozo</p>
</blockquote>
<h2>🎬 Recorrido general de la app</h2>
<p><a href="https://youtu.be/ID_VIDEO_RECORRIDO">Recorrido general de la app Vinilos</a></p>
<p><em>Duración aprox. 3 min · Dispositivo físico NAA-LX3 · Android 15 (API 35) · APK remoteDebug contra el backend desplegado.</em></p>

Minuto | Qué se ve | HU
-- | -- | --
0:00 | Ingreso como Invitado | —
0:10 | Catálogo de álbumes y detalle (información, tracks, comentarios) | HU01 · HU02
0:40 | Listado de coleccionistas y detalle (álbumes, artistas, notas) | HU05 · HU06
1:05 | El invitado no ve las acciones de crear, agregar tracks ni comentar | HU07 · HU08 · HU09
1:15 | Ingreso como Coleccionista con correo | —
1:25 | Crear un álbum (incluye validación de formulario vacío) | HU07
1:55 | Asociar un track al álbum (validación de duración) | HU08
2:20 | Publicar un comentario | HU09
2:40 | Agregar el álbum a la colección (precio y estado) | HU11


<h2>📁 Enlaces</h2>
<ul>
<li>Código de las pruebas: <a href="https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/tree/dev/e2e-kraken"><code>e2e-kraken/</code></a> (rama <code>dev</code>)</li>
<li>Videos por escenario: <a href="https://uniandes-my.sharepoint.com/:f:/r/personal/dp_cardozo_uniandes_edu_co/Documents/Attachments/Mobiles_evidencias_pruebas/evudencias_project/iteracion-3/2026-11-28_2232_NAA-LX3?d=w3254428715e94909bc7e4a9bb51a1600&amp;csf=1&amp;web=1&amp;e=5g4hWA">carpeta de evidencias</a></li>
<li>Estrategia: <a href="https://claude.ai/chat/Estrategia-de-pruebas-%C2%B7-Iteraci%C3%B3n-3">Estrategia de pruebas · Iteración 3</a></li>
</ul></body></html># Video · Recorrido de la app y pruebas de la iteración 3

> **Groove · Vinilos** — Android · Kotlin · MVVM
> Entrega final · 28/11/2026 · Responsable de pruebas: Diana Cardozo

## 🎬 Recorrido general de la app

[![[Recorrido general de la app Vinilos](https://youtu.be/ID_VIDEO_RECORRIDO)](https://img.youtube.com/vi/ID_VIDEO_RECORRIDO/maxresdefault.jpg)](https://youtu.be/ID_VIDEO_RECORRIDO)

*Duración aprox. 3 min · Dispositivo físico NAA-LX3 · Android 15 (API 35) · APK remoteDebug contra el backend desplegado.*

| Minuto | Qué se ve | HU |
|---|---|---|
| 0:00 | Ingreso como **Invitado** | — |
| 0:10 | Catálogo de álbumes y detalle (información, tracks, comentarios) | HU01 · HU02 |
| 0:40 | Listado de coleccionistas y detalle (álbumes, artistas, notas) | HU05 · HU06 |
| 1:05 | El invitado **no** ve las acciones de crear, agregar tracks ni comentar | HU07 · HU08 · HU09 |
| 1:15 | Ingreso como **Coleccionista** con correo | — |
| 1:25 | Crear un álbum (incluye validación de formulario vacío) | HU07 |
| 1:55 | Asociar un track al álbum (validación de duración) | HU08 |
| 2:20 | Publicar un comentario | HU09 |
| 2:40 | Agregar el álbum a la colección (precio y estado) | HU11 |

## 🧪 Evidencia de pruebas E2E · Iteración 3

[![[Ejecución de las pruebas E2E con Kraken](https://youtu.be/ID_VIDEO_E2E)](https://img.youtube.com/vi/ID_VIDEO_E2E/maxresdefault.jpg)](https://youtu.be/ID_VIDEO_E2E)

**Resultado: 23 de 23 escenarios pasaron** · Kraken (Cucumber + Appium) · 867 s de ejecución.

| HU | Historia | Escenarios | Resultado |
|---|---|---:|---|
| HU01 | Consultar catálogo de álbumes | 2 | ✅ 2/2 |
| HU02 | Consultar la información detallada de un álbum | 4 | ✅ 4/4 |
| HU05 | Consultar el listado de coleccionistas | 2 | ✅ 2/2 |
| HU06 | Consultar la información detallada de un coleccionista | 2 | ✅ 2/2 |
| HU07 | Crear un álbum | 4 | ✅ 4/4 |
| HU08 | Asociar tracks a un álbum | 3 | ✅ 3/3 |
| HU09 | Publicar un comentario sobre un álbum | 4 | ✅ 4/4 |
| HU11 | Agregar un álbum a la colección del coleccionista | 2 | ✅ 2/2 |

## 📁 Enlaces

- Código de las pruebas: [`[e2e-kraken/](https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/tree/dev/e2e-kraken)`](https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/tree/dev/e2e-kraken) (rama `dev`)
- Videos por escenario: [[carpeta de evidencias](https://uniandes-my.sharepoint.com/:f:/r/personal/dp_cardozo_uniandes_edu_co/Documents/Attachments/Mobiles_evidencias_pruebas/evudencias_project/iteracion-3/2026-11-28_2232_NAA-LX3?d=w3254428715e94909bc7e4a9bb51a1600&csf=1&web=1&e=5g4hWA)](https://uniandes-my.sharepoint.com/:f:/r/personal/dp_cardozo_uniandes_edu_co/Documents/Attachments/Mobiles_evidencias_pruebas/evudencias_project/iteracion-3/2026-11-28_2232_NAA-LX3?d=w3254428715e94909bc7e4a9bb51a1600&csf=1&web=1&e=5g4hWA)

## Demo
recorrido_it3_raw.mp4