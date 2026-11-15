# Diagrama de velocidad

Velocidad semanal del proyecto Vinilos, medida en **PRs integrados a `dev`** y **commits** (sin merges). 

Semanas de lunes a domingo, desde el 19 de octubre de 2026 hasta el 15 de noviembre de 2026.

## PRs integrados por semana

```mermaid
xychart-beta
    title "Velocidad semanal - PRs integrados a dev"
    x-axis ["19-25 oct", "26 oct-1 nov", "2-8 nov", "9-15 nov"]
    y-axis "PRs integrados" 0 --> 8
    bar [0, 2, 3, 6]
    line [0, 2, 3, 6]
```

## Commits por semana

```mermaid
xychart-beta
    title "Velocidad semanal - Commits (sin merges)"
    x-axis ["19-25 oct", "26 oct-1 nov", "2-8 nov", "9-15 nov"]
    y-axis "Commits" 0 --> 16
    bar [6, 2, 5, 15]
```

## PRs acumulados

```mermaid
xychart-beta
    title "PRs integrados acumulados"
    x-axis ["19-25 oct", "26 oct-1 nov", "2-8 nov", "9-15 nov"]
    y-axis "PRs acumulados" 0 --> 12
    line [0, 2, 5, 11]
```

## Detalle

| Semana | Inicio | PRs integrados | Commits | PRs acumulados | Entregado |
|---|---|---|---|---|---|
| 1 | 19 oct | 0 | 6 | 0 | Set up inicial, primer GET, HU01 y HU02 en desarrollo |
| 2 | 26 oct | 2 | 2 | 2 | HU01 (listado de álbumes) y pruebas E2E con Kraken |
| 3 | 2 nov | 3 | 5 | 5 | HU05, HU06 y HU02 |
| 4 | 9 nov | 6 | 15 | 11 | Ajustes HU05, login, Service Adapter, micro-optimizaciones, HU09 y perfilado |
| **Total** | | **11** | **28** | | Promedio semanal: 2.8 PRs y 7.0 commits |
