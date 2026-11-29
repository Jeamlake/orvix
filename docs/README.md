# ORVIX Documentation / Documentación de ORVIX

Choose a language / Selecciona un idioma:

- [English](en/README.md)
- [Español](es/README.md)

Both sections follow the same structure and describe the same implementation,
requirements and validation evidence.

Ambas secciones conservan la misma estructura y describen la misma
implementación, requisitos y evidencia de validación.

## Repository map / Mapa del repositorio

| Area / Área | Find it here / Ubicación |
| --- | --- |
| Native capture / Captura nativa C++ | [src/native](../src/native/) |
| Desktop, coordination / Escritorio, coordinación | [src/orvix/ui](../src/orvix/ui/) |
| Frame transport / Transporte de fotogramas | [C++](../src/native/src/ipc/) · [Python](../src/orvix/ipc/) · [ORVX v1](es/protocol/ipc-v1.md) |
| Image processing / Procesamiento de imagen | [src/orvix/vision](../src/orvix/vision/) |
| SQLite history / Historial SQLite | [src/orvix/metrics/history.py](../src/orvix/metrics/history.py) |
| Tests / Pruebas | [Python](../tests/python/) · [C++](../src/native/tests/) |
| Build and packaging / Compilación y distribución | [tools/scripts](../tools/scripts/) · [tools/packaging](../tools/packaging/) |
| Current architecture / Arquitectura vigente | [English](en/architecture/overview.md) · [Español](es/architecture/overview.md) |
| Run and validate / Ejecutar y validar | [English](en/release-1.0.md) · [Español](es/release-1.0.md) |
| Academic final / Cierre académico | [Informe y guía del PPT](es/entrega-final.md) |

Cada sección por idioma conserva los requisitos, las decisiones de arquitectura
y la evidencia por entrega. Los archivos académicos antiguos se consultan en
la [revisión del Avance 2](https://github.com/Jeamlake/orvix/tree/8e88e67e717c72a161c509cb90a50161f63f7f48/entregables/Avance2_ORVIX_2026-10-11).
