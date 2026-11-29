[Índice](README.md) · [← Anterior](03-requerimientos-funcionales-y-no-funcionales.md) · [Siguiente →](05-arquitectura-del-proyecto.md)

# 4. Flujos y mockups

## 4.1 Diagrama de flujo actual (AS-IS)

*Guía de llenado: Inserte el flujo actual e identifique inicio, responsables, decisiones, demoras, errores y salida.*

![Figura 1. Flujo AS-IS: prototipo con cv2.VideoCapture y puntos de dolor](assets/flujo-as-is.png)

*Figura 1. Flujo AS-IS: prototipo con cv2.VideoCapture y puntos de dolor*

**Descripción y puntos de dolor**

Inicio: el script Python abre la cámara. Captura, filtro y presentación ocurren en el mismo ciclo, sin responsables separados ni decisiones explícitas. Puntos de dolor: formato y driver ocultos, demoras de un filtro lento que retrasan la lectura, errores sin diagnóstico y ninguna salida persistente (no hay métricas ni historial).

## 4.2 Diagrama de flujo propuesto (TO-BE)

*Guía de llenado: Muestre automatizaciones, validaciones, aprobaciones, excepciones y registros de auditoría.*

![Figura 2. Flujo TO-BE de ORVIX 1.0 con excepciones controladas](assets/flujo-to-be.png)

*Figura 2. Flujo TO-BE de ORVIX 1.0 con excepciones controladas*

**Descripción del flujo propuesto**

El operador elige una fuente (Buscar o Demo sintética) y pulsa Iniciar. C++ valida la fuente, negocia el formato y publica frames en el Bridge. Python lee siempre el frame más reciente, aplica el modo elegido y muestra el resultado; el modo puede cambiarse sin reiniciar la captura. Insight registra métricas cada intervalo en SQLite. Detener libera la cámara y cierra la sesión, que se consulta en Historial con sus gráficos y diagnósticos.

Excepciones: cámara inválida o desconectada (diagnóstico y nueva búsqueda), fallo del consumidor (Reconectar vista sin reiniciar el motor) y motor sin respuesta (parada acotada; la sesión queda marcada «Sin cierre registrado» si no se persistió).

## 4.3 Mockups del software

| ID | Pantalla / módulo | Objetivo | Estado | Enlace / evidencia |
|---|---|---|---|---|
| MK-01 | Captura en vivo | Video, selección de fuente/resolución/modo, controles de sesión y métricas. | Aprobado · implementado en 1.0 | Avance 2 (commit 8e88e67) · docs/es/academic/avance-02/assets/mockup-captura.png |
| MK-02 | Historial de sesiones | Lista de sesiones con detalle, gráficos y diagnósticos. | Aprobado · implementado en 1.0 | Avance 2 (commit 8e88e67) · mockup-historial.png |
| MK-03 | Ajustes | Perfil 480p/720p/1080p, slots, intervalo de muestreo y área mínima del detector. | Implementado sin mockup previo | **[COMPLETAR: Pegar captura de la pantalla Ajustes de ORVIX 1.0]** |

![MK-01 · Captura en vivo · versión 1.0 del diseño (Avance 2)](assets/mockup-captura.png)

*MK-01 · Captura en vivo · versión 1.0 del diseño (Avance 2)*

![MK-02 · Historial · versión 1.0 del diseño (Avance 2)](assets/mockup-historial.png)

*MK-02 · Historial · versión 1.0 del diseño (Avance 2)*

> Los mockups son el diseño aprobado en el Avance 2. **[COMPLETAR: Recomendado: añadir capturas reales de ORVIX 1.0 (Captura, Historial y Ajustes).]**

---

[← Anterior](03-requerimientos-funcionales-y-no-funcionales.md) · [Siguiente →](05-arquitectura-del-proyecto.md)
