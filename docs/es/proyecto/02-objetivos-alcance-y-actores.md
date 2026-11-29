[Índice](README.md) · [← Anterior](01-caso-propuesto-y-problematica.md) · [Siguiente →](03-requerimientos-funcionales-y-no-funcionales.md)

# 2. Objetivos, alcance y actores

## 2.1 Objetivo general

**Objetivo del proyecto**

Desarrollar una aplicación modular de escritorio que capture video mediante APIs nativas del sistema operativo en C++, transporte los frames por memoria compartida y permita visualizarlos, procesarlos con OpenCV y analizar su rendimiento desde Python, conservando la telemetría de cada sesión en SQLite.

## 2.2 Alcance

| Incluido | Fuera del alcance |
|---|---|
| Enumeración, selección y apertura nativa de webcams en Windows, Linux y macOS (RF-001–RF-005, RF-027). | Reconocimiento facial o de identidad. |
| Bridge de memoria compartida ORVX v1 y lector Python (RF-006–RF-008). | Vigilancia remota, streaming por red o servicios en la nube. |
| Interfaz Qt con modos RAW, grises, bordes y movimiento intercambiables en vivo (RF-009–RF-014). | Grabación automática de video o guardado de frames. |
| Métricas (FPS, latencia, omitidos, ocupación, detecciones/min), historial SQLite, diagnósticos y paquete portátil Windows x64 (RF-015–RF-026). | Aplicaciones móviles, cuentas de usuario y exportación CSV (propuesta, no implementada). |

## 2.3 Lista de roles y responsables

| Rol | Responsabilidad | Titular | Suplente / apoyo |
|---|---|---|---|
| Sponsor | Aprueba y desbloquea decisiones. | Docente del curso: **[COMPLETAR: Nombre]** | — |
| Product Owner | Prioriza y acepta entregables. | **[COMPLETAR: Nombre]** | **[COMPLETAR: Nombre]** |
| Owner técnico | Define arquitectura y estándares. | **[COMPLETAR: Nombre]** | **[COMPLETAR: Nombre]** |
| Líder / PM / Scrum Master | Planifica y hace seguimiento. | **[COMPLETAR: Nombre]** | **[COMPLETAR: Nombre]** |
| Desarrollador | Construye, documenta y prueba. | Andre Alexander Alvarado Lira · Jose Eduardo Alvarado Mejia · Javier Gomez Correa | Revisión cruzada por Pull Request |
| QA | Ejecuta pruebas y registra evidencias. | **[COMPLETAR: Nombre]** | CI GitHub Actions (pruebas automáticas) |
| DBA / Datos | Valida modelo, accesos y rendimiento. | **[COMPLETAR: Nombre]** | Equipo de desarrollo |
| Operaciones | Despliega, monitorea y soporta. | **[COMPLETAR: Nombre]** | Equipo de desarrollo |

---

[← Anterior](01-caso-propuesto-y-problematica.md) · [Siguiente →](03-requerimientos-funcionales-y-no-funcionales.md)
