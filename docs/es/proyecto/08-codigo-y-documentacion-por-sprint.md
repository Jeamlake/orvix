[Índice](README.md) · [← Anterior](07-planning-general-y-gestion-de-sprints.md) · [Siguiente →](09-github-y-control-de-versiones.md)

# 8. Código y documentación por Sprint

> Instrucción  
> Repita esta ficha para cada Sprint o historia relevante. Registre únicamente las porciones de código que expliquen la lógica implementada, no repositorios completos.

## 8.1 Ficha del Sprint

| Campo | Detalle |
|---|---|
| Sprint | Sprint 4 · ORVIX 1.0.0 (fichas de los Sprints 1–3 en docs/es/evidence/delivery-01 y delivery-02) |
| Objetivo | Añadir visión en vivo, métricas de procesamiento e historial SQLite a la aplicación de escritorio. |
| Requerimientos incluidos | RF-011, RF-012, RF-013, RF-014, RF-016, RF-018, RF-019, RF-021, RF-022 |
| Responsable(s) | Equipo ORVIX · PR #23 (Andre Alexander Alvarado Lira) |
| Periodo | 13/10/2026 – 08/11/2026 |
| Resultado | Completado |

## 8.2 Porciones de código implementadas

| ID | Archivo / función | Propósito | Requerimiento | Commit / PR |
|---|---|---|---|---|
| COD-01 | src/native/src/capture/continuous_frame_capture.cpp | Adquisición continua, metadatos y FPS de captura. | RF-004, RF-005, RF-015 | #9 · #14 (S1) |
| COD-02 | src/native/src/ipc/shared_memory_publisher.cpp | Publicación en anillo de 3 slots con seqlock. | RF-006, RF-020 | #21 · fa99425 (S2) |
| COD-03 | src/python/src/orvix/ipc/shared_memory_reader.py | Lectura estable del frame más reciente sin abrir la cámara. | RF-007, RF-017 | #21 (S2) |
| COD-04 | src/python/src/orvix/vision/pipeline.py · VisionPipeline.process | Modos RAW, grises, Canny y movimiento; detecciones/min. | RF-011–RF-013, RF-019 | #23 · e0f3fcb (S4) |
| COD-05 | src/python/src/orvix/metrics/history.py · History | Persistencia de sesiones, muestras y eventos en SQLite. | RF-021, RF-022 | #23 · e0f3fcb (S4) |
| COD-06 | src/python/src/orvix/ui/capture_controller.py | Control del proceso nativo, cambio de modo en vivo, latencia y FPS de proceso. | RF-014, RF-016, RF-018 | #23 · e0f3fcb (S4) |

**Código relevante**

```python
# COD-04 · Detección de movimiento (src/python/src/orvix/vision/pipeline.py)
current = cv2.GaussianBlur(gray, (5, 5), 0)
previous, self.previous_gray = self.previous_gray, current
difference = cv2.absdiff(previous, current)
_, mask = cv2.threshold(difference, 25, 255, cv2.THRESH_BINARY)
mask = cv2.dilate(mask, None, iterations=2)
regions, _ = cv2.findContours(mask, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
area_limit = max(20, current.size * self.motion_area_percent / 100)
boxes = [cv2.boundingRect(r) for r in regions if cv2.contourArea(r) >= area_limit]
if boxes and (self.last_detection is None or now - self.last_detection >= 1.0):
    self.detection_times.append(now)   # ventana de 60 s para detecciones/min
```

**Explicación del código y decisiones técnicas**

El detector compara dos imágenes consecutivas suavizadas, umbraliza la diferencia, dilata la máscara y conserva solo los contornos con un área mínima configurable (Ajustes). Se cuenta como máximo un evento por segundo y la cifra por minuto usa los últimos 60 s, de forma que una escena en movimiento continuo no infla el contador.

Decisiones técnicas: el procesamiento se hace en un worker fuera del hilo de la UI, que solo muestra la última imagen disponible; cambiar de modo reinicia la referencia del detector, pero conserva la secuencia y el proceso nativo (RF-014). C++ conserva la propiedad de la cámara (ADR 0003) y el transporte usa memoria compartida (ADR 0004/0005).

**Configuración o variables necesarias**

Ajustes de la app (siguiente sesión): perfil 480p/720p/1080p a 30 FPS, número de slots del anillo, intervalo de muestreo y área mínima del detector. Ejemplo de configuración: docs/examples/orvix.example.toml.

Variable usada en pruebas: QT_QPA_PLATFORM=offscreen. No se requieren variables de entorno ni credenciales para ejecutar.

## 8.3 Pruebas y resultado del Sprint

| Prueba | Resultado esperado | Resultado obtenido | Estado | Evidencia |
|---|---|---|---|---|
| CTest nativo (16 pruebas) | Todas aprobadas | 16/16 aprobadas (Release x64, MSVC 19.51) | Aprobado | release-1.0.md |
| pytest (20 pruebas, incl. Qt e integración) | Todas aprobadas | 20/20 aprobadas | Aprobado | release-1.0.md |
| Cambio de modo sin reiniciar captura | Mismo PID nativo tras cambiar de modo | PID conservado | Aprobado | test_desktop.py |
| Benchmark NV12 1280×720, 180 frames/modo | ≥ 27 FPS consumidor | RAW 30,05 · Grises 29,25 · Bordes 27,42 · Mov. 29,99 | Aprobado | docs/es/evidence/benchmark-win-x64.json |
| Ejecutable portátil en modo Movimiento | Sesión cerrada y guardada en SQLite | 6 muestras guardadas; integrity_check correcto | Aprobado | release-1.0.md |

---

[← Anterior](07-planning-general-y-gestion-de-sprints.md) · [Siguiente →](09-github-y-control-de-versiones.md)
