[Índice](README.md) · [← Anterior](05-arquitectura-del-proyecto.md) · [Siguiente →](07-planning-general-y-gestion-de-sprints.md)

# 6. Base de datos y relación de tablas

## 6.1 Motor de base de datos

| Campo | Detalle |
|---|---|
| Motor utilizado | SQLite (embebido, sin servidor) |
| Versión | Motor incluido en Python 3.11/3.13 · esquema PRAGMA user_version = 1 |
| Instancia / servicio | Archivo local telemetry.sqlite3 en la carpeta de datos de la app (Windows: %LOCALAPPDATA%/ORVIX/ORVIX) |
| Ambientes | DEV (bases temporales en pruebas pytest) / QA (CI) / PRD (equipo del operador) |
| Mantenimiento del esquema | Equipo ORVIX. El operador accede por la aplicación. |
| Método de conexión | sqlite3.connect(path, timeout=0.1) desde orvix/metrics/history.py; consultas parametrizadas; escritura fuera del hilo de la UI. |
| Backups y retención | Sin backup automático: copia manual del archivo. Sin purga automática; el historial muestra las últimas 100 sesiones y los gráficos hasta 600 muestras. |
| Cifrado | En tránsito: no aplica (sin red). En reposo: sin cifrar; no contiene imágenes, datos personales ni credenciales. |

## 6.2 Modelo entidad-relación

![Figura 4. Modelo entidad-relación implementado (history.py)](assets/modelo-er-1.0.png)

*Figura 4. Modelo entidad-relación implementado (history.py)*

## 6.3 Diccionario resumido de tablas

| Tabla | Propósito | PK | FK / relaciones | Datos sensibles | Retención |
|---|---|---|---|---|---|
| source | Fuente de video usada (cámara física o sintética). | source_id | 1:N con session | No (nombre del dispositivo) | Indefinida (local) |
| session | Ejecución: inicio/fin UTC, duración, modo inicial, perfil, slots, intervalo, área de movimiento, formato negociado, estado y versión. | session_id | FK source_id → source | No | Indefinida; se muestran las últimas 100 |
| metric_sample | Muestra periódica: FPS captura/proceso, latencia, omitidos, sobrescrituras, ocupación y detecciones. | (session_id, sequence) | FK session_id → session | No | Igual que la sesión |
| diagnostic_event | Evento diagnóstico con nivel y mensaje. | event_id | FK session_id → session | No (sin imágenes ni secretos) | Igual que la sesión |

## 6.4 Scripts y cambios de datos

| ID | Script / migración | Sprint | Descripción | Rollback | Estado |
|---|---|---|---|---|---|
| DB-001 | _SCHEMA en orvix/metrics/history.py (CREATE TABLE IF NOT EXISTS + índices, user_version = 1) | S4 | Crea las 4 tablas e índices al abrir la base por primera vez. | Eliminar telemetry.sqlite3; se recrea vacía al iniciar. | Aplicado (1.0.0) |
| DB-002 | Control de versión de esquema en History.__init__ | S4 | Rechaza una base con user_version incompatible (DatabaseError). | No requiere: no modifica datos. | Aplicado (1.0.0) |

---

[← Anterior](05-arquitectura-del-proyecto.md) · [Siguiente →](07-planning-general-y-gestion-de-sprints.md)
