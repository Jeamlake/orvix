[Índice](README.md) · [← Índice](README.md) · [Siguiente →](02-objetivos-alcance-y-actores.md)

# 1. Caso propuesto y problemática

## 1.1 Caso propuesto

**Nombre del caso**

ORVIX: plataforma modular de ingesta de video en tiempo real y visión por computadora desde webcam (C++ + Python).

**Necesidad u oportunidad**

En la práctica de interfaces y periféricos se necesita explicar y medir qué ocurre entre la webcam y la imagen en pantalla. Los prototipos habituales abren la cámara con cv2.VideoCapture(0), lo que oculta el driver, la negociación de formato, el stride, los búferes y los fallos del sistema operativo.

La oportunidad es construir una ruta nativa observable: C++ controla la cámara, publica los frames por memoria compartida y Python los procesa, mide y guarda su telemetría, sin que un filtro lento bloquee la adquisición.

**Usuarios o áreas beneficiadas**

Operador del laboratorio (estudiante o docente) que captura y analiza video en un equipo local.

Evaluador docente del curso y equipo de desarrollo, que necesitan evidencias reproducibles de rendimiento y fallos.

**Solución propuesta a alto nivel**

Proceso nativo orvix-capture (C++20) con backends Media Foundation (Windows), V4L2 (Linux) y AVFoundation (macOS) que publica frames en un anillo de memoria compartida versionado (ORVX v1).

Aplicación de escritorio Python/Qt (PySide6) que lee el frame más reciente con NumPy, aplica RAW, grises, bordes Canny o detección de movimiento con OpenCV, muestra métricas en directo y persiste sesiones, métricas y diagnósticos en SQLite.

## 1.2 Problemática actual

**Situación actual (AS-IS)**

La aplicación de alto nivel abre la cámara directamente y captura, procesa y muestra en un único ciclo. No hay separación entre adquisición y procesamiento, ni métricas de FPS reales, omisiones o latencia, ni historial de sesiones para comparar.

| Dimensión | Problema observable | Impacto | Evidencia |
|---|---|---|---|
| Proceso | Captura, filtro y presentación comparten el mismo bucle. | Un filtro lento retrasa la lectura y se pierden frames sin aviso. | Diseño AS-IS (sección 4.1); ADR 0003 «C++ posee la cámara». |
| Personas / operación | El operador no sabe si la cámara, el driver o el filtro causan el problema. | Diagnóstico por prueba y error; demostraciones poco fiables. | Avance 2, sección «Problemática delimitada». |
| Tecnología | cv2.VideoCapture oculta formato de píxel, stride y negociación. | Conversiones implícitas y FPS nominales confundidos con reales (30 vs 19,47 FPS medidos). | docs/es/evidence/delivery-01/rf-015-capture-fps.md |
| Datos | No se registran métricas ni eventos de las sesiones. | No es posible comparar sesiones ni demostrar rendimiento. | RF-021 / RF-022 del SRS. |
| Seguridad / cumplimiento | Riesgo de guardar imágenes de personas sin necesidad. | Exposición de datos de imagen privados. | RNF-010 «frames efímeros»; SECURITY.es.md. |

## 1.3 Causa raíz y justificación

| Problema principal | Causa raíz | Consecuencia | Prioridad |
|---|---|---|---|
| Captura y procesamiento acoplados y poco observables. | Uso de una librería de alto nivel que abre la cámara y procesa en el mismo hilo, sin contrato de datos explícito. | Pérdidas de frames, fallos sin diagnóstico y métricas engañosas. | Alta |
| Ausencia de telemetría histórica. | No existe persistencia de sesiones ni métricas agregadas. | No se pueden evidenciar resultados ni comparar configuraciones. | Media |

---

[← Índice](README.md) · [Siguiente →](02-objetivos-alcance-y-actores.md)
