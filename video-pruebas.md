# Evidencia de pruebas E2E · Iteraciones 1 y 2

Ejecución de las pruebas automatizadas con Kraken. Dispositivo: Honor NAA-LX3 (Android 15) · APK `remoteDebug`.

## Iteración 2 · HU01, HU02, HU05, HU06 y HU09

14 escenarios, 14 pasaron · corrida del 15/11/2026.

| HU | Escenario | Resultado |
|----|-----------|:---------:|
| HU01 | CA01.1 Ver el listado de álbumes | ✅ |
| HU01 | CA01.2 Ir al detalle de un álbum | ✅ |
| HU02 | CA02.1 Información del álbum | ✅ |
| HU02 | CA02.2 Tracks | ✅ |
| HU02 | CA02.3 Comentarios | ✅ |
| HU02 | CA02.5 Volver al listado | ✅ |
| HU05 | CA05.1 Ver el listado de coleccionistas | ✅ |
| HU05 | CA05.2 Ir al detalle de un coleccionista | ✅ |
| HU06 | CA06.1 Información del coleccionista | ✅ |
| HU06 | CA06.2 Pestañas del detalle | ✅ |
| HU09 | CA09.1 Publicar un comentario (el formulario se limpia) | ✅ |
| HU09 | CA09.2 Descripción vacía | ✅ |
| HU09 | CA09.3 Visitante sin formulario de comentario | ✅ |
| HU09 | CA09.4 Cancelar el comentario | ✅ |

**Escenarios apartados por defectos abiertos** (no cuentan en los 14):

| Escenario | Defecto |
|-----------|---------|
| CA09.1b El comentario publicado aparece en la lista | [#86](https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/issues/86) |
| CA09.5 La caja de comentario sigue visible con el teclado abierto | [#87](https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/issues/87) |

- Videos de evidencia (uno por escenario): [carpeta de videos](https://uniandes-my.sharepoint.com/:f:/r/personal/dp_cardozo_uniandes_edu_co/Documents/Attachments/Mobiles_evidencias_pruebas/[2026-11-15_1955_NAA-LX3](https://uniandes-my.sharepoint.com/:f:/r/personal/dp_cardozo_uniandes_edu_co/Documents/Attachments/Mobiles_evidencias_pruebas/2026-11-15_1955_NAA-LX3?d=wfdf50ebd3b544a4ebcb70e12275e2cd3&csf=1&web=1&e=TW2Iw3)?d=wfdf50ebd3b544a4ebcb70e12275e2cd3&csf=1&web=1&e=TW2Iw3)
- Reporte con capturas: [`docs/pruebas/iteracion-2`](https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/tree/dev/docs/pruebas/iteracion-2)
- Video del defecto del comentario: PEGA-AQUI-EL-ENLACE
- Video de recorrido por la app: PEGA-AQUI-EL-ENLACE

## Iteración 1 · HU01 y HU02

6 escenarios, 6 pasaron.

| HU | Escenario | Resultado |
|----|-----------|:---------:|
| HU01 | CA01.1 Ver el listado de álbumes | ✅ |
| HU01 | CA01.2 Ir al detalle de un álbum | ✅ |
| HU02 | CA02.1 Información del álbum | ✅ |
| HU02 | CA02.2 Tracks | ✅ |
| HU02 | CA02.3 Comentarios | ✅ |
| HU02 | CA02.5 Volver al listado | ✅ |

Código de las pruebas: [`e2e-kraken/`](https://github.com/jpmendeza2401/MISW-Software-aplicaciones-moviles/tree/dev/e2e-kraken) · Estrategia: [[Estrategia de pruebas|Estrategia-Pruebas]]

**Vinilos - Demo de las 5 historias de usuario entregadas**

<div align="center">

https://github.com/user-attachments/assets/0447569c-531a-4656-8a05-4135cdb5664b

</div>
