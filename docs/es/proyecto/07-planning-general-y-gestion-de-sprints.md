[Índice](README.md) · [← Anterior](06-base-de-datos-y-relacion-de-tablas.md) · [Siguiente →](08-codigo-y-documentacion-por-sprint.md)

# 7. Planning general y gestión de sprints

## 7.1 Planning de todo el proyecto

| Fase / hito | Objetivo | Inicio | Fin | Responsable | Dependencias | Criterio de salida |
|---|---|---|---|---|---|---|
| Análisis | SRS (27 RF, 13 RNF), arquitectura y ADR. | 31/08/26 | 31/08/26 | Equipo ORVIX | — | SRS y ADR en el repositorio (commit f3d296a). |
| Diseño / mockups | Flujos, mockups de Captura e Historial, modelo de datos. | 20/09/26 | 11/10/26 | Equipo ORVIX | Análisis | Documento y exposición del Avance 2. |
| Arquitectura / datos | Protocolo IPC ORVX v1 y modelo SQLite. | 31/08/26 | 11/10/26 | Equipo ORVIX | Análisis | ipc-v1.md y modelo ER aprobados. |
| Construcción | Capture, Bridge, interfaz Qt, visión e historial. | 31/08/26 | 08/11/26 | Equipo ORVIX | Arquitectura | PRs #2–#23 fusionados en main. |
| Pruebas | CTest, pytest, integración, benchmark y prueba física. | 31/08/26 | 08/11/26 | Equipo ORVIX | Construcción | 16 CTest + 20 pytest aprobadas; CI verde. |
| Despliegue | Paquete portátil e instalador Windows x64. | 12/10/26 | 08/11/26 | Equipo ORVIX | Pruebas | ORVIX.exe verificado en modo Movimiento. |
| Cierre / transferencia | Reorganización, documentación en español y entrega final. | 09/11/26 | 29/11/26 | Equipo ORVIX | Despliegue | Informe, repositorio y evidencia de validación listos para revisión académica. |

## 7.2 Plan de Sprints

| Sprint | Objetivo | Historias / requerimientos | Inicio | Fin | Responsable | Entregable |
|---|---|---|---|---|---|---|
| Sprint 1 | Captura nativa y multiplataforma (Entrega 1). | RF-001–005, 015, 023, 026, 027 | 31/08/26 | 07/09/26 | Equipo ORVIX | orvix-capture CLI + CI 3 SO (PRs #2–#19) |
| Sprint 2 | Bridge de memoria compartida y visor RAW (Entrega 2). | RF-006–010, 017, 020, 024, 025 | 08/09/26 | 08/09/26 | Equipo ORVIX | Protocolo ORVX v1 + visor RAW, v0.2.0 (PR #21) |
| Sprint 3 | Aplicación de escritorio RAW, empaquetado y Avance 2. | RF-009, 010, 024 · UX | 09/09/26 | 12/10/26 | Equipo ORVIX | Interfaz Qt v0.2.1 + informe y mockups (PR #22) |
| Sprint 4 | Visión, métricas e historial SQLite (ORVIX 1.0). | RF-011–014, 016, 018, 019, 021, 022 | 13/10/26 | 08/11/26 | Equipo ORVIX | ORVIX 1.0.0 + benchmark + portátil (PR #23) |
| Sprint 5 | Cierre: orden del repositorio y documentación. | RNF-005, RNF-009 | 09/11/26 | 29/11/26 | Equipo ORVIX | PRs #24–#27, informe final y demostración |

## 7.3 Criterios de cierre del Sprint

☒ Código revisado y fusionado (PRs #2–#26 y PR #27 de cierre).

☒ Pruebas ejecutadas y evidenciadas (CI y docs/es/evidence).

☒ Bugs críticos resueltos (sección 11.2).

☒ Documentación y rutas actualizadas en los PR #25–#27.

☒ Pruebas y criterios registrados en la matriz de trazabilidad. La evaluación corresponde al docente.

☒ Pendientes y deuda técnica registrados (sección 11.3).

---

[← Anterior](06-base-de-datos-y-relacion-de-tablas.md) · [Siguiente →](08-codigo-y-documentacion-por-sprint.md)
