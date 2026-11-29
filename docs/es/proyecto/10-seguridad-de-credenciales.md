[Índice](README.md) · [← Anterior](09-github-y-control-de-versiones.md) · [Siguiente →](11-stoppers-bugs-y-soluciones.md)

# 10. Seguridad de credenciales

## 10.1 Mecanismos utilizados

☒ No se almacenan contraseñas, tokens, certificados ni claves dentro del código fuente (búsqueda manual sin hallazgos).

◻ N/A · Se utilizan variables de entorno o un gestor de secretos: la aplicación no usa credenciales.

☒ Los archivos locales con secretos están excluidos mediante .gitignore (.env, .env.*, *.sqlite, *.sqlite3).

◻ N/A · Se aplican permisos mínimos a cuentas de servicio: no existen cuentas de servicio; CI usa el GITHUB_TOKEN efímero.

☒ Los logs no muestran credenciales ni datos sensibles (solo dispositivos, formatos y diagnósticos).

◻ N/A · Las credenciales se separan por ambiente: no hay credenciales de aplicación.

◻ N/A · Se documenta la rotación y revocación de credenciales: solo aplica a los tokens personales de GitHub.

☐ El repositorio cuenta con revisión o escaneo de secretos: pendiente añadir escaneo automático (DT-004).

## 10.2 Registro de configuración segura

| Secreto / credencial | Uso | Mecanismo de protección | Ambiente | Owner | Rotación |
|---|---|---|---|---|---|
| Ninguna credencial de aplicación | ORVIX funciona localmente sin servicios ni cuentas. | No aplica | DEV / QA / PRD | — | — |
| Credenciales GitHub de los integrantes | Push y Pull Requests. | Git Credential Manager / gh, fuera del repositorio | DEV | Cada integrante | Según política de GitHub; revocar al salir del equipo |
| GITHUB_TOKEN de Actions | Checkout y ejecución del CI. | Generado por GitHub por job, efímero | QA | GitHub | Automática por ejecución |

## 10.3 Evidencia de no exposición

| Control | Herramienta / método usado | Resultado | Evidencia |
|---|---|---|---|
| Revisión de repositorio | Búsqueda de patrones api_key, secret, password, token en todo el árbol | Sin hallazgos | Revisión del 29/11/2026 |
| Escaneo de secretos | **[COMPLETAR: Pendiente: gitleaks o GitHub secret scanning]** | No ejecutado | DT-004 |
| Revisión de logs | Lectura de logs/orvix-capture.log y eventos diagnostic_event | Sin credenciales ni imágenes | rf-026-structured-logging.md |
| Validación de permisos | Permiso de cámara del SO; en macOS descripción de privacidad (Info.plist) | Solo acceso a cámara local | src/native/macos/Info.plist |

---

[← Anterior](09-github-y-control-de-versiones.md) · [Siguiente →](11-stoppers-bugs-y-soluciones.md)
