[Índice](README.md) · [← Anterior](11-stoppers-bugs-y-soluciones.md) · [Índice](README.md)

# 12. Evidencias, conclusiones y cierre

## 12.1 Registro de evidencias

| ID | Tipo | Descripción | Req. / Sprint / Bug | Ubicación / enlace | Responsable |
|---|---|---|---|---|---|
| EV-001 | Reporte | Evidencias de la Entrega 1 (RF-001–005, 015, 023, 026). | Sprint 1 | docs/es/evidence/delivery-01/ | Equipo ORVIX |
| EV-002 | Reporte / log | Validación multiplataforma y CI en Windows, Linux y macOS. | RF-027 · Sprint 1 | docs/es/evidence/cross-platform-native-validation.md | Equipo ORVIX |
| EV-003 | Reporte | Evidencia del Bridge y visor RAW, guía de demostración. | Sprint 2 | docs/es/evidence/delivery-02/ | Equipo ORVIX |
| EV-004 | Captura / reporte | Validación de escritorio 0.2.1 con webcam física (1280×720 NV12, ~19,46 FPS). | Sprint 3 | docs/es/evidence/delivery-02/desktop-validation.md | Equipo ORVIX |
| EV-005 | Reporte | Validación de ORVIX 1.0: 16 CTest + 20 pytest, ejecutable portátil. | Sprint 4 | docs/es/release-1.0.md | Equipo ORVIX |
| EV-006 | Reporte (JSON) | Benchmark de los cuatro modos. | RF-016, RF-019 · RNF-002 | docs/es/evidence/benchmark-win-x64.json | Equipo ORVIX |
| EV-007 | Log CI | Ejecuciones de GitHub Actions por push y PR. | RNF-005/006 | https://github.com/Jeamlake/orvix/actions | GitHub Actions |
| EV-008 | Diseño | Informe, exposición y mockups del Avance 2. | Sprint 3 | https://github.com/Jeamlake/orvix/tree/8e88e67/entregables/Avance2_ORVIX_2026-10-11 | Equipo ORVIX |

## 12.2 Resultados finales

| Aspecto | Resultado | Observación |
|---|---|---|
| Requerimientos funcionales | 27/27 implementados y verificados. | Matriz de trazabilidad (3.3). |
| Requerimientos no funcionales | Cumplidos con evidencia. | 30 FPS dependen de la webcam: la física midió ~19,5 FPS efectivos. |
| Arquitectura y base de datos | Arquitectura de 4 módulos + SQLite de 4 tablas implementadas. | Python no abre la cámara (RF-ARCH-001). |
| Pruebas y bugs | 16 CTest + 20 pytest aprobadas; 7 bugs cerrados. | Pruebas de 1.0 con fuente sintética. |
| Seguridad de credenciales | Sin secretos en el código; frames efímeros. | Falta escaneo automático (DT-004). |
| Despliegue / operación | Paquete portátil Windows x64 e instalador Inno Setup. | Ejecutable sin firma digital (DT-003). |

## 12.3 Conclusiones

**Conclusiones del proyecto**

ORVIX 1.0.0 cumple los 27 requisitos funcionales: la cámara se controla desde C++ con APIs nativas de Windows, Linux y macOS, los frames viajan por memoria compartida versionada y Python los procesa con NumPy y OpenCV sin abrir la cámara.

La separación Capture–Bridge–Vision–Insight hizo observable el recorrido del video: el sistema distingue FPS nominales, de captura y de proceso, frames omitidos, sobrescrituras y latencia, y conserva cada sesión en SQLite para compararla.

Las pruebas independientes del hardware (fuente sintética) y el CI en tres sistemas operativos permitieron detectar y corregir siete bugs, entre ellos la caída abrupta del productor y la propagación de errores en los scripts.

El benchmark muestra que los cuatro modos sostienen entre 27 y 30 FPS a 1280×720; con webcam física el límite lo pone el hardware (≈19,5 FPS efectivos), lo que confirma la importancia de medir en lugar de suponer.

## 12.4 Recomendaciones

**Recomendaciones técnicas y operativas**

Repetir la validación con webcam física sobre la versión 1.0 y publicar tags/Releases de cada versión (DT-001, DT-002).

Añadir escaneo de secretos en CI, firmar el ejecutable y actualizar el SRS a la versión 1.0 con criterios de la Entrega 3.

Evolucionar el detector (sustracción de fondo), incorporar exportación CSV y una opción de limpieza/backup del historial.

## 12.5 Aprobación

| Rol | Nombre | Conformidad | Fecha |
|---|---|---|---|
| Product Owner | **[COMPLETAR: Nombre]** | **[COMPLETAR: Sí / No]** | **[COMPLETAR: dd/mm/aaaa]** |
| Owner técnico | **[COMPLETAR: Nombre]** | **[COMPLETAR: Sí / No]** | **[COMPLETAR: dd/mm/aaaa]** |
| Operaciones / usuario solicitante | **[COMPLETAR: Docente del curso]** | **[COMPLETAR: Sí / No]** | **[COMPLETAR: dd/mm/aaaa]** |

---

[← Anterior](11-stoppers-bugs-y-soluciones.md) · [Índice](README.md)
