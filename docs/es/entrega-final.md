# Sustentación final de ORVIX

El [informe académico](proyecto/Documentacion_ORVIX_1.0.docx) cubre los 12 puntos del proyecto. El [índice del proyecto](proyecto/README.md) conserva las fichas técnicas. La propuesta de turnos sigue la secuencia documentada en el guion de PC3.

| Turno | Láminas | Expositor | Tarea durante la demostración |
| --- | --- | --- | --- |
| 1 | 1–6 | Andre Alexander Alvarado Lira | Explica problema, arquitectura y flujos. Inicia la captura. |
| 2 | 7–8 | Javier Gomez Correa | Abre el código del puente C++–Python y cambia de filtro sin reiniciar. |
| 3 | 9–11 | José Eduardo Alvarado Mejía | Explica SQLite, detiene la captura y muestra la sesión en Historial. |
| 4 | 12–14 | Javier Gomez Correa | Explica stack, GitHub, los cinco sprints y el tratamiento de errores. |
| 5 | 15–16 | José Eduardo Alvarado Mejía | Muestra Diagnóstico, exportación, privacidad y resultados de las pruebas. |

## Requisitos del PowerPoint

| Pedido del docente | Láminas |
| --- | --- |
| Arquitectura de proyecto | 3 |
| Diagrama de base de datos y estructura de guardado | 9–10 |
| Vistas terminadas | 6, 11 y 15 |
| Código de conexión a la base de datos | 10 |
| Código del enlace C++–Python | 7 |
| Diagramas de las casuísticas | 4–5 |
| Solución y demostración | 6, 8, 11 y 15 |
| Stack tecnológico | 3, 8–10 y 12 |
| Planificación de sprints | 13 |
| Stoppers y bugs | 14 |

## Ejecución de la demostración

1. Abrir el ejecutable junto a su carpeta `_internal`.
2. Empezar con Demo sintética, iniciar y comprobar el formato y el PID.
3. Cambiar el modo entre RAW, Grises, Bordes y Movimiento. El PID debe mantenerse.
4. Detener, abrir Historial, seleccionar la sesión y mostrar el gráfico y los eventos.
5. Desde Diagnóstico, exportar el registro a una carpeta de ensayo.
6. Seleccionar la webcam disponible y repetir el caso. Si la cámara no aparece, explicar el diagnóstico y volver a la fuente sintética.

En la PC de desarrollo se verificaron 16 pruebas nativas, 20 de Python, la aplicación portátil y la persistencia de sesiones sintética y física. Ensayar con el proyector y la webcam de la estación del aula antes de exponer.

[PR de cierre](https://github.com/Jeamlake/orvix/pull/27) · [Pruebas de escritorio](../../tests/python/test_desktop.py)
