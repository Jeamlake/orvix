[Índice](README.md) · [← Anterior](08-codigo-y-documentacion-por-sprint.md) · [Siguiente →](10-seguridad-de-credenciales.md)

# 9. GitHub y control de versiones

## 9.1 Repositorio

| Campo | Detalle |
|---|---|
| Plataforma | GitHub |
| Organización / propietario | Jeamlake |
| Repositorio | orvix |
| URL | https://github.com/Jeamlake/orvix.git |
| Visibilidad | Público |
| Owner del repositorio | Jeamlake (**[COMPLETAR: nombre del integrante titular de la cuenta]**) |
| Política de respaldo | Copias distribuidas en los clones de cada integrante; ramas y PRs en GitHub; ZIP de código fuente generado con tools/scripts/package-source.ps1 en cada entrega. |

## 9.2 Estrategia de ramas

| Rama / patrón | Uso | Regla de protección |
|---|---|---|
| main | Código estable; base de las entregas. | Integración solo por Pull Request (PRs #2–#25) con CI obligatorio. **[COMPLETAR: Confirmar regla de protección en Settings › Branches]** |
| develop | No se utiliza: las ramas feature/* se integran directamente en main. | — |
| feature/* | Nueva funcionalidad (p. ej. feature/orvix-1.0.0). | CI se ejecuta en cada push a feature/**; nombre obligatorio (CONTRIBUTING.es.md). |
| hotfix/* · docs/* | hotfix/* no se ha necesitado; docs/* para documentación (PRs #24, #25). | Revisión por PR y CI. |

## 9.3 Control de cambios

| Versión / tag | Fecha | Cambios | Commit / PR | Responsable | Ambiente |
|---|---|---|---|---|---|
| Entrega 1 (sin tag) | 07/09/2026 | Captura nativa Windows/Linux/macOS, metadatos, FPS, diagnósticos, logs. | #2–#19 · c37d83d | Jeamlake | DEV/QA (CI) |
| 0.2.0 | 08/09/2026 | Bridge ORVX v1, lector Python, visor RAW, fuente sintética. | #21 · ecd60a1 | Jeamlake | QA |
| 0.2.1 | 12/10/2026 | Aplicación Qt RAW, reconexión, empaquetado Windows y Avance 2. | #22 · 253168e | Jeamlake | PRD (portátil) |
| 1.0.0 | 08/11/2026 | Modos grises/bordes/movimiento, historial SQLite, gráficos, ajustes, benchmark. | #23 · 8e88e67 | andrealva | PRD (portátil) |
| 1.0.0 (docs) | 09/11/2026 | Reorganización de src/ y tools/, documentación en español. | #24, #25 · 6ba4da0 | Jeamlake | — |

---

[← Anterior](08-codigo-y-documentacion-por-sprint.md) · [Siguiente →](10-seguridad-de-credenciales.md)
