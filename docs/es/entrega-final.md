# ORVIX · Informe técnico de cierre

**Programación de Interfases y Dispositivos Periféricos · Sección 32688**

Docente Bryan Luis Solano Condor

Integrantes Andre Alexander Alvarado Lira, José Eduardo Alvarado Mejía y Javier Gomez Correa

Versión del producto: 1.0.0 · Revisión local de cierre: 29 de noviembre de 2026

## 1. Caso propuesto y problemática

Un operador necesita ver y analizar video de una webcam en tiempo real y saber dónde se producen demoras o interrupciones. En un prototipo que abre la cámara directamente desde una biblioteca de alto nivel, la adquisición, el procesamiento y la vista quedan acoplados. Eso dificulta distinguir una negociación de formato fallida de una demora del procesamiento o de la pérdida de fotogramas.

ORVIX permite observar ese recorrido. El motor nativo adquiere fotogramas, una memoria compartida los transporta y la aplicación de escritorio muestra el video, mide cada etapa y registra datos de la sesión.

## 2. Objetivos, alcance y actores

- **Objetivo general.** Capturar, procesar y visualizar video en vivo mediante un enlace local entre el motor C++ y la aplicación Python.
- **Objetivos específicos.** Enumerar cámaras y negociar un formato, publicar fotogramas con metadatos, alternar modos de visión sin detener la fuente y consultar métricas y diagnósticos de sesiones anteriores.
- **Alcance.** Webcam o fuente sintética, interfaz Qt, cuatro modos de visión, historial SQLite, preferencias y exportación manual de diagnóstico. Cuentas, nube, grabación de video y reconocimiento de personas están fuera del alcance.
- **Actores.** El operador elige una fuente y consulta resultados. El equipo implementa y valida. El docente inspecciona la solución y su evidencia.

## 3. Requerimientos funcionales y no funcionales

| Requisitos funcionales | Criterio comprobable |
| --- | --- |
| RF-001–005 · Fuente y captura | La aplicación enumera y selecciona fuentes. El motor adquiere fotogramas y reporta dimensiones, formato y secuencia. |
| RF-006–010 · IPC y vista RAW | Python abre la región del productor y decodifica fotogramas sin tomar control de la cámara. |
| RF-011–014 · Procesamiento | RAW, Grises, Bordes y Movimiento pueden alternarse conservando el PID del mismo motor. |
| RF-015–020 · Métricas | La vista distingue FPS de captura y de proceso, latencia de proceso, omisiones, sobrescrituras, ocupación y detecciones. |
| RF-021–026 · Historial y recuperación | La sesión permanece en SQLite. Diagnóstico informa errores, existe una opción para reconectar el lector y una fuente sintética para probar. |
| RF-027 · Portabilidad | La API nativa se selecciona por plataforma. La validación local de este cierre se realizó en Windows. |

| Requisitos no funcionales | Evidencia o límite |
| --- | --- |
| RNF-001–003 · Perfil y rendimiento | Perfil inicial solicitado de 1280 × 720 a 30 FPS. El anillo acota la memoria. El ritmo físico depende de la cámara y del controlador. |
| RNF-004–009 · Separación, observabilidad y reproducibilidad | Responsabilidades por módulo, diagnósticos con nivel, scripts y CI. Las mediciones comparan adquisición y procesamiento. |
| RNF-010–013 · Privacidad, robustez y compatibilidad | Fotogramas efímeros, protocolo versionado, fallos visibles y motor con backends de plataforma. |

La especificación completa y sus referencias se consultan en [requisitos](requirements/software-requirements.md) y [trazabilidad](requirements/traceability.md).

## 4. Flujos y mockups

Los mockups de Captura e Historial del Avance 2 forman parte de la [revisión académica archivada](https://github.com/Jeamlake/orvix/tree/8e88e67e717c72a161c509cb90a50161f63f7f48/docs/es/academic/avance-02). Las vistas de la versión final son **Captura**, **Historial**, **Diagnóstico**, **Ajustes** y **Acerca de**. La evidencia de cierre corresponde a la aplicación ejecutada.

```mermaid
flowchart TD
    A[Abrir ORVIX] --> B{Fuente}
    B -->|Cámara| C[Buscar y seleccionar dispositivo]
    B -->|Sintética| S[Elegir Demo sintética]
    C -->|Disponible| I[Iniciar captura]
    C -->|Sin dispositivo| E[Revisar diagnóstico o elegir demo]
    S --> I
    E --> C
    E --> S
    I --> J{¿Motor y lector conectados?}
    J -->|Sí| K[Vista en vivo y métricas]
    J -->|Falla de inicio o cancelación| D[Mostrar estado y liberar recursos]
    K --> F[Cambiar filtro conservando el motor]
    F --> K
    K -->|Falla solo el lector| R[Reconectar vista o detener]
    R -->|Lector reconectado| K
    R -->|Detener| T[Parar productor y cerrar sesión]
    K -->|Cae el motor| D
    K -->|Detener| T
    D --> C
    T --> H[Consultar sesión, gráficos y eventos]
```

```mermaid
flowchart LR
    A[Ajustes] --> B[Elegir perfil, slots, muestreo y área]
    B --> C[Guardar preferencias]
    C --> D[Aplicar al iniciar la próxima sesión]
    E[Diagnóstico] --> F[Consultar eventos]
    F --> G[Guardar diagnóstico y elegir ruta]
    G -->|Cancelar| F
    G -->|Aceptar| H[Escribir texto en la ruta elegida]
    I[Historial] --> J{¿Hay sesiones?}
    J -->|Sí| K[Elegir sesión y ver resumen, gráfico y eventos]
    J -->|No| L[Mostrar estado vacío]
    M[Acerca de] --> N[Consultar versión y atajos]
```

## 5. Arquitectura del proyecto

ORVIX es una **aplicación de escritorio modular con un motor nativo separado**. El proyecto se organizó como [monorepositorio](adr/0008-monorepo.md) para versionar ambos procesos y su documentación juntos. CMake selecciona el backend del motor según el sistema operativo.

```mermaid
flowchart LR
    S[Webcam o generador sintético] --> N[C++20 · ORVIX Capture]
    N -->|Escritura de slots| O[Memoria compartida · ORVX v1]
    O -->|Lectura estable| W[Worker Python · NumPy y OpenCV]
    W -->|Última imagen y métricas| Q[Interfaz Qt]
    Q -->|QProcess y argumentos| N
    Q -->|Sesiones, métricas y eventos| D[(SQLite local)]
```

- **Control.** Qt ejecuta `orvix-capture` con `QProcess`. `devices` enumera las cámaras. `bridge` inicia la captura y recibe, entre otros argumentos, `--name`, que identifica la región compartida. Python solicita una parada normal por IPC.
- **Datos.** C++ publica bytes y metadatos en un anillo. Un contador impar indica escritura. El consumidor valida la generación antes y después de copiar el slot para descartar una lectura sobrescrita. El hilo Python decodifica la imagen, aplica el filtro y entrega la última imagen disponible al hilo de Qt.
- **Ubicación.** C++ está en [src/native](../../src/native/), Python en [src/orvix](../../src/orvix/) y compilación y distribución en [tools](../../tools/). El [diagrama técnico](architecture/overview.md) documenta backends y observabilidad.

## 6. Base de datos y relación de tablas

```mermaid
erDiagram
    source ||--o{ session : identifica
    session ||--o{ metric_sample : registra
    session ||--o{ diagnostic_event : registra
```

| Tabla | Claves | Contenido |
| --- | --- | --- |
| `source` | PK `source_id` | Tipo, nombre y backend de la fuente. |
| `session` | PK `session_id`; FK `source_id` | Inicio y fin UTC, perfil, formato negociado y estado. |
| `metric_sample` | PK compuesta `session_id, sequence`; FK `session_id` | Modo, tiempo relativo, FPS, latencia, omisiones, ocupación y detecciones. |
| `diagnostic_event` | PK `event_id`; FK `session_id` | Nivel, tiempo relativo y mensaje. |

La ventana abre `History(self.controller.work_dir / "telemetry.sqlite3")`. [History](../../src/orvix/metrics/history.py) usa `sqlite3.connect(str(path), timeout=0.1)`, activa claves foráneas y crea el esquema v1 en una transacción. Las operaciones de escritura utilizan argumentos SQL parametrizados.

| Archivo o configuración | Ubicación |
| --- | --- |
| `telemetry.sqlite3` | Datos locales de la aplicación, normalmente `%LOCALAPPDATA%\ORVIX\ORVIX` en Windows. |
| `logs/orvix-capture.log` | Subcarpeta `logs` del directorio de trabajo que el controlador asigna al motor. |
| Preferencias `QSettings` | Configuración propia de Qt. Con `--data-dir`, ORVIX usa `orvix.ini` en esa carpeta. |
| Exportación de diagnóstico | Archivo de texto en la ruta elegida por el operador. |

El parámetro `--data-dir` permite aislar SQLite, los logs y las preferencias de una demostración. Los fotogramas viven en memoria durante la captura.

## 7. Planning general y gestión de sprints

| Sprint | Resultado de la planificación | Evidencia |
| --- | --- | --- |
| S1 · Capture | Enumeración, negociación, adquisición, metadatos, diagnósticos y backends. | PR #2, #4, #6, #9, #14 y #17. |
| S2 · Bridge y RAW | Contrato IPC, fuente sintética y vista RAW, seguidos de la coordinación de escritorio. | PR #21 y #22. |
| S3 · Visión y métricas | Filtros en vivo y medidas del productor y consumidor. | PR #23 y pruebas de visión y escritorio. |
| S4 · Historial y consolidación | SQLite, gráficos, ajustes, pruebas y paquete Windows x64. | PR #23 e informe de PC3. |
| S5 · Cierre y sustentación | Simplificar árbol, documentar el enlace real, cerrar los puntos 11 y 12 y ensayar la versión que se presentará. | Rama local de cierre y lista de aceptación de este documento. |

S2 depende de la captura de S1. S3 consume el puente de S2. S4 registra lo producido por S3. S5 se apoya en una versión que compile, conserve el contrato IPC y permita demostrar los flujos.

## 8. Código y documentación por sprint

| Sprint | Código que se puede abrir durante la sustentación | Qué explicar |
| --- | --- | --- |
| S1 | [capture_cli.cpp](../../src/native/src/cli/capture_cli.cpp) | Enumeración y selección del productor, negociación y uso de un backend por sistema operativo. |
| S2 | [capture_controller.py](../../src/orvix/ui/capture_controller.py), [shared_memory_publisher.cpp](../../src/native/src/ipc/shared_memory_publisher.cpp) y [shared_memory_reader.py](../../src/orvix/ipc/shared_memory_reader.py) | Python lanza al productor nativo, ambos usan el mismo nombre IPC y la vista recibe un slot estable. |
| S3 | [pipeline.py](../../src/orvix/vision/pipeline.py) | RAW, conversión a grises, Canny y movimiento por diferencia de imágenes. Cambia el filtro del worker, se conserva el proceso nativo. |
| S4 | [desktop.py](../../src/orvix/ui/desktop.py), [history.py](../../src/orvix/metrics/history.py) y [history_page.py](../../src/orvix/ui/history_page.py) | Apertura del archivo, alta y cierre de sesión, registro de muestras y consultas del historial. |
| S5 | [Mapa](../README.md), [pruebas de Python](../../tests/python/) y [pruebas nativas](../../src/native/tests/) | Rutas vigentes de código y verificación de compatibilidad tras el cambio de estructura. |

Para explicar el punto de conexión C–Python del profesor, abrir `CaptureController.start` en el archivo de Qt. Mostrar `self.process.start(str(self.engine), args)` y la bandera `--name`. Seguir al `SharedMemoryPublisher` que crea la región con ese nombre y al `SharedMemoryReader` que la abre. El lenguaje nativo del proyecto es C++20. La comunicación entre procesos se hace mediante memoria compartida.

## 9. GitHub y control de versiones

El historial está en [Jeamlake/orvix](https://github.com/Jeamlake/orvix). PC3 usó la versión 1.0.0 de [8e88e67](https://github.com/Jeamlake/orvix/commit/8e88e67e717c72a161c509cb90a50161f63f7f48). Después, [PR #24](https://github.com/Jeamlake/orvix/pull/24) archivó el Avance 2 y [PR #25](https://github.com/Jeamlake/orvix/pull/25) agrupó fuentes y herramientas. La rama local `entrega/orvix-cierre` parte de `6ba4da0`, el estado remoto de `main` comprobado para esta revisión. La publicación y aprobación del cierre siguen pendientes.

## 10. Seguridad de credenciales

En el flujo documentado, la app ejecuta dos procesos locales y abre una base SQLite por archivo. Esa conexión no requiere usuario, contraseña ni token. Los argumentos del proceso se pasan como lista. Las escrituras a SQLite usan parámetros. Git ignora archivos `.env`, bases locales, logs y configuraciones privadas. En la demostración se usa un directorio de datos separado. Revisar nombres de dispositivos y mensajes antes de compartir un diagnóstico exportado.

## 11. Stoppers, bugs y soluciones

| Situación | Impacto | Tratamiento y evidencia |
| --- | --- | --- |
| Cámara ocupada, desconectada o formato no admitido | Bloquea la captura física. | El motor informa el fallo o el formato que puede negociar. Diagnóstico permite investigar y la demo sintética permite probar el resto de la solución. Evidencia histórica de captura y suite nativa. |
| Apertura cancelada o índice inválido | La sesión puede quedar iniciando sin imagen. | Validación, cancelación, liberación del proceso y reporte de estado. Prueba de escritorio de índice inválido y cancelación. |
| Lector que pierde el puente mientras el motor sigue vivo | La vista deja de actualizarse. | **Reconectar vista** crea otro lector sin matar el motor. Cubierto en la prueba de reconexión. |
| Fin inesperado del motor o parada bloqueada | Se interrumpe video y puede quedar incompleto el cierre. | Diagnóstico y parada acotada del proceso hijo. Historial muestra el estado de la sesión. Cubierto en la prueba de caída y reinicio. |
| Rutas anidadas y descripción de control desactualizada | Dificulta encontrar los módulos para revisar o exponer. | Paquete Python directo, pruebas identificables, enlaces actualizados e índice único. Compilación, suites y empaquetado verificados tras el movimiento. |

[Validación técnica de la Entrega 1](evidence/delivery-01/README.md) · [Pruebas de escritorio](../../tests/python/test_desktop.py) · [Diagnósticos del motor](observability/capture-diagnostics.md)

## 12. Evidencias, conclusiones y cierre

- Windows x64 Release compilado. **16/16** pruebas nativas y **20/20** pruebas Python aprobadas, incluidas la integración entre procesos y la persistencia del historial al reabrir.
- Aplicación de escritorio ejecutada con fuente sintética. Se alternaron los cuatro filtros con el mismo PID. La captura se cerró en NV12 a 1280 × 720. SQLite conservó seis muestras y cuatro eventos en esa ejecución, con integridad y claves foráneas verificadas.
- Empaquetado portátil de Windows x64 y ZIP del código reconstruidos. El portátil cerró la demo con código 0 y guardó seis muestras. Se comprobó también la escritura UTF-8 del diagnóstico con un destino de prueba. Las pantallas de la demo se guardaron en la evidencia local de cierre.
- Windows Media Foundation enumeró una webcam en el equipo. Queda pendiente ensayar la captura con la webcam que se usará en el aula, probar la exportación en esa máquina y acordar la versión final con el equipo.

El proyecto demuestra que el motor puede adquirir y publicar fotogramas mientras Python controla la sesión, aplica filtros y presenta métricas. Para la sustentación, el criterio de éxito es recorrer los flujos en una compilación identificada y poder ubicar el código que explica el comportamiento observado.

## Guía del PPT final y aceptación del Sprint 5

Los diez requisitos del PPT se pueden distribuir entre las láminas necesarias. Mantener el orden de exposición acordado en PC3 según el mensaje del profesor.

| Punto del PPT | Evidencia para colocar o mostrar |
| --- | --- |
| 1 · Arquitectura | Diagrama del punto 5 con Qt, proceso C++, anillo ORVX y SQLite. |
| 2 · BD y almacenamiento | Diagrama y tabla de rutas del punto 6. Explicar la opción `--data-dir`. |
| 3 · Vistas terminadas | Capturas reales de Captura, Historial, Diagnóstico y Ajustes. Acerca de da contexto de versión y atajos. |
| 4 · Código de persistencia | Línea que construye la ruta en `MainWindow`, llamada a `sqlite3.connect`, claves foráneas y escritura parametrizada en `History`. |
| 5 · Enlace C–Python | `QProcess.start`, argumento `--name`, escritura y lectura del slot. Mostrar un fragmento corto de cada lado. |
| 6 · Diagramas de flujos | Usar los dos diagramas del punto 4. Incluir el flujo principal y las alternativas de inicio, stop, reconexión, historial y diagnóstico. |
| 7 · Solución en vivo | Demo sintética → cambiar RAW/Grises/Bordes/Movimiento → Detener → consultar Historial y Diagnóstico. Después mostrar webcam y el flujo alternativo acordado. |
| 8 · Stack | C++20 adquiere video con Media Foundation, V4L2 o AVFoundation según el sistema. IPC lo transporta. Python 3 y PySide6 coordinan procesos y dibujan la vista. NumPy interpreta la imagen y OpenCV aplica filtros. SQLite conserva telemetría. CMake compila, Git versiona, GitHub Actions valida y PyInstaller distribuye. |
| 9 · Planning de sprints | Mostrar S1–S5 con dependencias, evidencia y estado del ensayo. |
| 10 · Bugs y stoppers | Exponer caso, efecto, solución y evidencia con la tabla del punto 11. |

**Criterio de cierre del Sprint 5.** Verificar que el equipo abre el mismo portátil, demostrar un flujo completo con la webcam del aula, exportar el diagnóstico, decidir quién muestra cada lámina según el orden de PC3 y comprobar que el informe, el PPT y el código correspondan a la revisión aprobada.
