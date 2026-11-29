[Índice](README.md) · [← Anterior](10-seguridad-de-credenciales.md) · [Siguiente →](12-evidencias-conclusiones-y-cierre.md)

# 11. Stoppers, bugs y soluciones

## 11.1 Stoppers durante codificación, ejecución o pruebas

| ID | Etapa | Descripción | Impacto | Causa | Acción tomada | Owner | Estado |
|---|---|---|---|---|---|---|---|
| ST-001 | Ejecución | La webcam negocia 30 FPS pero entrega ~19,47 FPS efectivos. | Riesgo de no cumplir RNF de 30 FPS con cámara física. | Hardware, driver e iluminación de la webcam. | Informar FPS nominales y efectivos por separado; benchmark con fuente sintética. | Equipo ORVIX | Cerrado (documentado) |
| ST-002 | Codificación | Compilación multiplataforma: MinGW no es válido en Windows; se requiere toolchain por SO. | Bloqueo de compilación en Windows. | Diferencias de toolchain. | ADR 0011: MSVC + Windows SDK + CMake; GCC en Linux y Apple Clang en macOS. | Equipo ORVIX | Cerrado |
| ST-003 | Pruebas | No siempre hay una webcam disponible para pruebas y CI. | Pruebas no reproducibles. | Dependencia de hardware. | Fuente sintética NV12 (ADR 0009, RF-025). | Equipo ORVIX | Cerrado |
| ST-004 | Codificación | Qt 6.8 no soporta Windows 7. | La interfaz no hereda la compatibilidad heredada del motor. | Plataformas soportadas por Qt. | Fijar PySide6 6.8 para Windows 10/11 y mantener ruta Python 3.8 aparte. | Equipo ORVIX | Cerrado |

## 11.2 Bugs detectados y solución

| ID | Bug / síntoma | Ambiente | Severidad | Causa raíz | Solución aplicada | Prueba de corrección | Estado |
|---|---|---|---|---|---|---|---|
| BUG-001 | Si el productor moría bruscamente, el consumidor seguía y el estado compartido quedaba en RUNNING. | DEV (Windows) | Alta | El estado declarado no se complementaba con la vida del proceso. | Supervisión del proceso nativo y parada acotada en la app de escritorio. | test_desktop_real_bridge_start_stop_restart_and_crash | Cerrado |
| BUG-002 | El visor no atendía teclado/cierre cuando no llegaban frames. | DEV | Alta | waitKey solo se llamaba al presentar un frame nuevo. | Procesar eventos durante el estancamiento y separar timeout de conexión y de video. | test_window_events_are_processed_during_frame_stall | Cerrado |
| BUG-003 | test.ps1 terminaba en 0 aunque fallara CTest. | DEV | Media | No se comprobaba $LASTEXITCODE tras cada herramienta. | throw si $LASTEXITCODE ≠ 0 tras CTest y pytest. | Simulación de fallo de CTest | Cerrado |
| BUG-004 | La captura continua sumaba pausas aisladas como fallo. | DEV | Media | Se contaban lecturas vacías no consecutivas. | Diagnosticar solo lecturas vacías consecutivas. | continuous_frame_capture_tests | Cerrado |
| BUG-005 | Conversión de hora UTC del logger no portable en Linux/macOS. | QA (CI) | Media | Función de conversión específica de Windows. | Conversión UTC portable (PR #17). | logger_tests en CI 3 SO | Cerrado |
| BUG-006 | Scripts .sh fallaban en Git Bash de Windows. | DEV | Baja | Rutas y comandos POSIX no compatibles. | Soporte de Git Bash en scripts (PR #17). | CI: sh -n y ejecución | Cerrado |
| BUG-007 | El cierre del escritorio fallaba si la búsqueda de cámaras no arrancaba. | DEV | Media | Excepción no manejada al iniciar la búsqueda. | Manejo del fallo al cerrar (0.2.1). | test_desktop.py | Cerrado |

## 11.3 Deuda técnica o pendientes

| ID | Pendiente | Riesgo | Acción futura | Owner | Sprint objetivo |
|---|---|---|---|---|---|
| DT-001 | No existen tags Git de versiones (0.2.0, 0.2.1, 1.0.0). | Baja | Crear tags y GitHub Releases sobre los merges de cada versión. | **[COMPLETAR: Nombre]** | Post-entrega |
| DT-002 | La validación de 1.0 usó video sintético; la última prueba con webcam física es de 0.2.1. | Media | Repetir prueba física con 1.0 y registrar FPS y detecciones. | **[COMPLETAR: Nombre]** | Post-entrega |
| DT-003 | El ejecutable Windows no tiene firma digital. | Media | Firmar el instalador o documentar la advertencia de SmartScreen. | **[COMPLETAR: Nombre]** | Futuro |
| DT-004 | Sin escaneo automático de secretos en CI. | Baja | Añadir gitleaks o activar GitHub secret scanning. | **[COMPLETAR: Nombre]** | Post-entrega |
| DT-005 | SRS en versión 0.2 sin criterios de aceptación de la Entrega 3. | Baja | Actualizar software-requirements.md a 1.0 con CA3. | **[COMPLETAR: Nombre]** | Post-entrega |
| DT-006 | Rama codex/sqlite-db-slide-12 sin fusionar y obsoleta. | Baja | Renombrar o eliminar la rama; conservar el diagrama .drawio si se necesita. | **[COMPLETAR: Nombre]** | Post-entrega |
| DT-007 | Detector de movimiento sensible a cambios de iluminación. | Media | Evaluar sustracción de fondo (MOG2) o umbral adaptativo. | **[COMPLETAR: Nombre]** | Futuro |
| DT-008 | Exportación CSV de métricas y backup/purga del historial no implementados. | Baja | Añadir exportación CSV y opción de limpieza del historial. | **[COMPLETAR: Nombre]** | Futuro |

---

[← Anterior](10-seguridad-de-credenciales.md) · [Siguiente →](12-evidencias-conclusiones-y-cierre.md)
