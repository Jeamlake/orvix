[Índice](README.md) · [← Anterior](02-objetivos-alcance-y-actores.md) · [Siguiente →](04-flujos-y-mockups.md)

# 3. Requerimientos funcionales y no funcionales

## 3.1 Requerimientos funcionales

| ID | Nombre | Descripción | Actor | Prioridad | Criterio de aceptación | Estado |
|---|---|---|---|---|---|---|
| RF-001 | Enumerar dispositivos | Enumerar los dispositivos de captura de video disponibles. | Operador | Alta | Lista dispositivos identificables o una lista vacía sin fallo. | Hecho |
| RF-002 | Seleccionar dispositivo | Permitir seleccionar un dispositivo de captura. | Operador | Alta | Acepta un índice existente y rechaza uno inválido con diagnóstico. | Hecho |
| RF-003 | Abrir cámara nativa | Abrir el dispositivo seleccionado desde C++ con la API nativa del SO. | Sistema (Capture) | Alta | Abre la cámara seleccionada y libera recursos al cerrar. | Hecho |
| RF-004 | Captura continua | Adquirir frames de manera continua. | Sistema (Capture) | Alta | Recibe muestras consecutivas hasta el fin de la sesión. | Hecho |
| RF-005 | Metadatos por frame | Exponer metadatos por frame. | Sistema (Capture) | Alta | Informa secuencia, timestamp, resolución, formato, stride y bytes. | Hecho |
| RF-006 | Publicar en memoria compartida | Publicar frames mediante memoria compartida. | Sistema (Bridge) | Alta | Metadatos y payload coherentes bajo el protocolo ORVX v1. | Hecho |
| RF-007 | Consumir desde Python | Python consume los frames sin abrir la cámara. | Sistema (Vision) | Alta | Recibe frames del productor sin acceso directo a la cámara. | Hecho |
| RF-008 | Interpretar con NumPy | Interpretar los bytes del frame mediante NumPy. | Sistema (Vision) | Alta | Imagen con geometría correcta según formato, ancho, alto y stride. | Hecho |
| RF-009 | Mostrar video | Mostrar el video recibido. | Operador | Alta | Presenta imágenes nuevas y permite cerrar la vista. | Hecho |
| RF-010 | Visualización RAW | Proporcionar visualización RAW. | Operador | Alta | Muestra el frame decodificado sin filtros. | Hecho |
| RF-011 | Escala de grises | Procesamiento en escala de grises. | Operador | Alta | Salida monocromática con la resolución del frame. | Hecho |
| RF-012 | Detección de bordes | Detección de bordes (Canny 60/150 con desenfoque gaussiano). | Operador | Alta | Mapa de bordes con parámetros controlados. | Hecho |
| RF-013 | Detector OpenCV | Detección de movimiento por diferencia de frames y contornos. | Operador | Alta | Marca regiones en movimiento sobre el área mínima configurable. | Hecho |
| RF-014 | Cambio de modo en vivo | Cambiar el modo sin reiniciar la captura. | Operador | Alta | Cambia la salida manteniendo la secuencia y el PID del proceso nativo. | Hecho |
| RF-015 | FPS de captura | Medir los FPS de captura. | Sistema (Insight) | Alta | FPS calculados con timestamps multimedia, separados de los nominales. | Hecho |
| RF-016 | FPS de procesamiento | Medir los FPS de procesamiento. | Sistema (Insight) | Alta | FPS del pipeline Python informados por separado. | Hecho |
| RF-017 | Frames omitidos | Detectar frames omitidos. | Sistema (Insight) | Alta | Contabiliza saltos entre secuencias consumidas. | Hecho |
| RF-018 | Latencia de procesamiento | Estimar la latencia de procesamiento. | Sistema (Insight) | Media | Latencia de decodificación + filtro con reloj monotónico, en ms. | Hecho |
| RF-019 | Detecciones por minuto | Contar detecciones por minuto. | Sistema (Insight) | Alta | Máx. un evento/s; cifra de los últimos 60 s. | Hecho |
| RF-020 | Ocupación del búfer | Informar la utilización de memoria compartida. | Sistema (Insight) | Alta | Ocupación 0–100 % y sobrescrituras del productor. | Hecho |
| RF-021 | Telemetría histórica | Persistir la telemetría histórica. | Sistema (Insight) | Media | Sesión y muestras recuperables tras reiniciar la app. | Hecho |
| RF-022 | Información de sesión | Exponer información de la sesión. | Operador | Media | Fuente, inicio, configuración, duración y estado de cierre visibles en Historial. | Hecho |
| RF-023 | Desconexión de cámara | Detectar la desconexión de la cámara. | Sistema (Capture) | Media | Diagnóstico y salida controlada ante fallos de lectura. | Hecho |
| RF-024 | Aislar fallos de Vision | Un fallo de Vision no finaliza Capture. | Sistema | Media | El productor continúa si el consumidor termina; la vista se reconecta. | Hecho |
| RF-025 | Fuente sintética | Proporcionar una fuente de frames sintéticos. | Desarrollador / QA | Media | Pruebas del puente completas sin cámara física. | Hecho |
| RF-026 | Registro de eventos | Registrar eventos y fallos relevantes. | Sistema | Media | Log estructurado con código de diagnóstico, sin guardar frames. | Hecho |
| RF-027 | Backends multiplataforma | Backends nativos Windows, Linux y macOS tras una interfaz común. | Sistema (Capture) | Alta | Compila y pasa pruebas en los tres SO (CI). | Hecho |

## 3.2 Requerimientos no funcionales

| ID | Categoría | Requerimiento medible | Métrica / umbral | Validación |
|---|---|---|---|---|
| RNF-001 | Rendimiento | Perfil inicial de 1280 × 720 a 30 FPS. | La resolución y el ritmo efectivos de la webcam dependen de la negociación y del hardware. | [Benchmark sintético](../evidence/benchmark-win-x64.json) y punto 12. |
| RNF-002 | Latencia | Canal de video sin archivos temporales. | Decodificación y filtro medidos por modalidad. | [Resultados de ORVIX 1.0](../release-1.0.md). |
| RNF-003 | Copias | Reducir copias entre el anillo y NumPy. | El lector copia un slot estable y comprueba su generación. | [Protocolo ORVX v1](../protocol/ipc-v1.md). |
| RNF-004 | Modularidad | Separar captura, puente, visión e historial. | Cada componente tiene una responsabilidad y una ruta identificable. | [Arquitectura](05-arquitectura-del-proyecto.md). |
| RNF-005 | Observabilidad | Registrar eventos y fallos con contexto. | El log y el panel muestran los diagnósticos. | [Diagnósticos de captura](../observability/capture-diagnostics.md). |
| RNF-006 | Reproducibilidad | Compilar y probar desde un checkout limpio. | Scripts de preparación, compilación y validación. | [Scripts](../../../tools/scripts/). |
| RNF-007 | Mantenibilidad | Mantener límites claros entre módulos. | C++ adquiere, Python procesa y Qt coordina la sesión. | [Mapa del código](../../README.md). |
| RNF-008 | Pruebas | Probar sin depender de una webcam. | La fuente sintética recorre el puente y permite comprobar el historial. | [Pruebas de Python](../../../tests/python/). |
| RNF-009 | Integración continua | Ejecutar CI para los pushes configurados y los PR hacia main. | Resultados en GitHub Actions. | [Flujo de CI](../../../.github/workflows/ci.yml). |
| RNF-010 | Privacidad | Mantener los fotogramas en memoria. | SQLite guarda métricas y diagnóstico. | [Esquema y rutas](06-base-de-datos-y-relacion-de-tablas.md). |
| RNF-011 | Robustez | Controlar fallos esperados. | Los tests cubren cancelación, caída del motor y recuperación de la vista. | [Pruebas de escritorio](../../../tests/python/test_desktop.py). |
| RNF-012 | Compatibilidad IPC | Versionar el formato del anillo. | El lector verifica la cabecera y la versión. | [Especificación IPC](../protocol/ipc-v1.md). |
| RNF-013 | Portabilidad | Compilar el motor nativo en Windows, Linux y macOS. | Matriz de compilación y pruebas nativas en CI. | [Compatibilidad de plataformas](../platform/compatibility.md). |

## 3.3 Trazabilidad mínima

| Requerimiento | Sprint | Componente / archivo | Commit / PR | Prueba | Evidencia |
|---|---|---|---|---|---|
| RF-001 | S1 | media_foundation_device_enumerator.cpp | #2 · a5ec8b8 | camera_device_tests | delivery-01/rf-001-device-enumeration.md |
| RF-002 | S1 | camera_selector.cpp | #4 · 27bd3c5 | camera_selector_tests | delivery-01/rf-002-camera-selection.md |
| RF-003 | S1 | media_foundation_camera.cpp | #6 · e994244 | media_foundation_camera_tests | delivery-01/rf-003-open-selected-camera.md |
| RF-004 | S1 | continuous_frame_capture.cpp · video_format_selector.cpp | #9 · 2fdb3a9 | continuous_frame_capture_tests | delivery-01/rf-004-continuous-frame-capture.md |
| RF-005 | S1 | continuous_frame_capture.cpp | #14 · 4c8bf1b | continuous_frame_capture_tests | delivery-01/rf-005-frame-metadata.md |
| RF-006 | S2 | ipc/shared_memory_publisher.cpp | #21 · fa99425 | shared_memory_publisher_tests | delivery-02/README.md |
| RF-007 | S2 | orvix/ipc/shared_memory_reader.py | #21 · fa99425 | test_ipc_protocol.py | delivery-02/README.md |
| RF-008 | S2 | orvix/vision/frame_decoder.py | #21 · 05c9ea9 | test_frame_decoder.py | delivery-02/README.md |
| RF-009 | S2/S3 | orvix/ui/viewer.py · desktop.py | #21 · #22 | test_viewer.py · test_desktop.py | delivery-02/desktop-validation.md |
| RF-010 | S2/S3 | orvix/ui/viewer.py | #21 · 05c9ea9 | test_viewer.py | delivery-02/desktop-validation.md |
| RF-011 | S4 | orvix/vision/pipeline.py | #23 · e0f3fcb | test_vision_pipeline.py | release-1.0.md |
| RF-012 | S4 | orvix/vision/pipeline.py | #23 · e0f3fcb | test_vision_pipeline.py | release-1.0.md |
| RF-013 | S4 | orvix/vision/pipeline.py | #23 · e0f3fcb | test_vision_pipeline.py | release-1.0.md · benchmark-win-x64.json |
| RF-014 | S4 | orvix/ui/capture_controller.py | #23 · e0f3fcb | test_desktop.py (mismo PID) | release-1.0.md |
| RF-015 | S1 | continuous_frame_capture.cpp | #14 · 4c8bf1b | continuous_frame_capture_tests | delivery-01/rf-015-capture-fps.md |
| RF-016 | S4 | orvix/ui/capture_controller.py · benchmark.py | #23 · e0f3fcb | benchmark.py | benchmark-win-x64.json |
| RF-017 | S2 | orvix/metrics/sequence_tracker.py | #21 | test_sequence_tracker.py | delivery-02/README.md |
| RF-018 | S4 | orvix/ui/capture_controller.py | #23 · e0f3fcb | test_desktop.py | release-1.0.md |
| RF-019 | S4 | orvix/vision/pipeline.py | #23 · e0f3fcb | test_vision_pipeline.py · benchmark.py | benchmark-win-x64.json |
| RF-020 | S2 | orvix/metrics/sequence_tracker.py | #21 | test_sequence_tracker.py | delivery-02/README.md |
| RF-021 | S4 | orvix/metrics/history.py | #23 · e0f3fcb | test_desktop.py (persistencia) | release-1.0.md |
| RF-022 | S4 | orvix/ui/history_page.py | #23 · e0f3fcb | test_desktop.py | release-1.0.md |
| RF-023 | S1 | diagnostic_error.cpp · continuous_frame_capture.cpp | #14 · 4c8bf1b | continuous_frame_capture_tests | delivery-01/rf-023-camera-failure-handling.md |
| RF-024 | S2 | shared_memory_publisher.cpp · desktop.py | #21 · #22 | test_bridge_process.py · test_desktop.py | delivery-02/README.md |
| RF-025 | S2 | synthetic_frame_reader.cpp | #21 | synthetic_frame_reader_tests · test_bridge_process.py | delivery-02/README.md |
| RF-026 | S1 | observability/logger.cpp | #14 · 4c8bf1b | logger_tests | delivery-01/rf-026-structured-logging.md |
| RF-027 | S1 | platform_factory.cpp · v4l2_*.cpp · av_foundation_*.mm | #17 · 4e37418 | platform_factory_tests (CI 3 SO) | cross-platform-native-validation.md |
| RNF-001 | S4 | src/orvix/ui/capture_controller.py | #23 | Perfil solicitado y formato negociado | release-1.0.md |
| RNF-002 | S4 | tools/scripts/benchmark.py | #23 | benchmark.py | benchmark-win-x64.json |
| RNF-006/009/013 | S1–S5 | .github/workflows/ci.yml | #17 · #21 · #27 | CI GitHub Actions | cross-platform-native-validation.md |
| RNF-010 | S4 | src/orvix/metrics/history.py | #23 | Revisión de esquema | release-1.0.md |

---

[← Anterior](02-objetivos-alcance-y-actores.md) · [Siguiente →](04-flujos-y-mockups.md)
