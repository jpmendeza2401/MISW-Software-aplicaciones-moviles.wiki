# Video · Recorrido de la app y pruebas de la iteración 3

> **Groove · Vinilos** — Android · Kotlin · MVVM
> Entrega final · 28/11/2026 · Responsable de pruebas: Diana Cardozo

## 🎬 Recorrido general de la app

https://github.com/user-attachments/assets/819c897d-0e8f-4e6c-9048-b9aa455b64cb

*Duración 3:15 · Honor NAA-LX3 (dispositivo físico) · Android 15 (API 35) · APK remoteDebug contra el backend desplegado.*

| Minuto | Qué se ve | HU |
|---|---|---|
| 0:00 | Inicio de la app e ingreso como **Coleccionista** | — |
| 0:16 | Detalle de un álbum: información, tracks y comentarios | HU02 |
| 0:30 | Agregar un track al álbum | HU08 |
| 0:58 | Publicar un comentario | HU09 |
| 1:10 | Catálogo de álbumes | HU01 |
| 1:18 | Crear un álbum | HU07 |
| 2:00 | Agregar el álbum nuevo a la colección (precio y estado) | HU11 |
| 2:16 | El álbum creado aparece en el catálogo | HU07 |
| 2:22 | Coleccionistas: detalle con álbumes, artistas y notas | HU05 · HU06 |
| 2:40 | Cierre: catálogo y detalle de álbum | HU01 · HU02 |

## 🧪 Evidencia de pruebas E2E · Iteración 3

[![Ejecución de las pruebas E2E con Kraken](https://img.youtube.com/vi/7FaE2SqyY7E/hqdefault.jpg)](https://www.youtube.com/watch?v=7FaE2SqyY7E)

*Clic en la imagen para ver la ejecución en YouTube.*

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

- Código de las pruebas: [carpeta e2e-kraken (rama dev)](https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/tree/dev/e2e-kraken)
- Videos por escenario: [carpeta de evidencias en SharePoint](https://uniandes-my.sharepoint.com/:f:/r/personal/dp_cardozo_uniandes_edu_co/Documents/Attachments/Mobiles_evidencias_pruebas/evudencias_project/iteracion-3/2026-11-28_2232_NAA-LX3?d=w3254428715e94909bc7e4a9bb51a1600&csf=1&web=1&e=5g4hWA)
- Estrategia: [Estrategia de pruebas · Iteración 3](https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/wiki/Estrategia-de-pruebas-%C2%B7-Iteraci%C3%B3n-3)
