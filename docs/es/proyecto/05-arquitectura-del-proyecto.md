[Índice](README.md) · [← Anterior](04-flujos-y-mockups.md) · [Siguiente →](06-base-de-datos-y-relacion-de-tablas.md)

# 5. Arquitectura del proyecto

## 5.1 Diagrama de arquitectura

![Figura 3. Arquitectura de ORVIX 1.0](assets/arquitectura-1.0.png)

*Figura 3. Arquitectura de ORVIX 1.0*

> Sin backend remoto, APIs web, servicios de identidad ni contenedores: es una aplicación de escritorio local.

## 5.2 Componentes

| Componente | Responsabilidad | Tecnología | Ubicación / host | Owner |
|---|---|---|---|---|
| Frontend | Interfaz de escritorio: Captura, Historial, Ajustes, Diagnóstico y gráficos. | Python 3.11/3.13, PySide6 (Qt 6.8) | Equipo del operador · src/python/src/orvix/ui/ | Equipo ORVIX |
| Backend / API | Capture: enumera, abre y lee la cámara; Bridge: publica frames en memoria compartida (ORVX v1). | C++20, CMake, Media Foundation / V4L2 / AVFoundation | Proceso orvix-capture.exe · src/native/ | Equipo ORVIX |
| Jobs / automatizaciones | Worker de visión fuera del hilo de UI; muestreo periódico de métricas; CI de compilación y pruebas. | QThread/hilos Python, GitHub Actions | Local · .github/workflows/ci.yml | Equipo ORVIX |
| Base de datos | Historial de fuentes, sesiones, muestras y eventos diagnósticos. | SQLite 3 (sqlite3) | %LOCALAPPDATA%/ORVIX/ORVIX/telemetry.sqlite3 | Equipo ORVIX |
| Autenticación / identidad | No aplica: aplicación local monousuario sin cuentas. | — | — | — |
| Integraciones externas | Drivers de cámara del SO; NumPy y OpenCV para procesamiento. | OS camera APIs, NumPy, OpenCV | Equipo del operador | Equipo ORVIX |
| Monitoreo / logs | Logs estructurados, panel de Diagnóstico y eventos en SQLite. | Logger C++ propio, diagnostic_event | logs/orvix-capture.log · app | Equipo ORVIX |

## 5.3 Ambientes

| Ambiente | Uso | Host / servicio | Configuración diferenciada | Responsable |
|---|---|---|---|---|
| DEV | Desarrollo y pruebas locales de cada integrante. | PC Windows 10 (MSVC 19.51, Windows SDK 10.0.26100, Python 3.13); Linux/macOS con scripts .sh | Entorno .venv con extras [dev,desktop,package]; build/ de CMake. | Cada desarrollador |
| QA | Validación automática en cada push a feature/** y PR a main. | GitHub Actions: windows-latest, ubuntu-latest, macos-latest | Fuente sintética (sin cámara), Qt offscreen, Python 3.11. | **[COMPLETAR: Responsable QA]** |
| PRD | Uso por el operador final. | Paquete portátil Windows x64 (ORVIX.exe + _internal) o instalador Inno Setup | Datos en %LOCALAPPDATA%/ORVIX; sin firma digital. | **[COMPLETAR: Responsable de Operaciones]** |

---

[← Anterior](04-flujos-y-mockups.md) · [Siguiente →](06-base-de-datos-y-relacion-de-tablas.md)
