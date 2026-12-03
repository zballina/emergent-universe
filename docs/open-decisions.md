# Registro de decisiones pendientes

Las decisiones aceptadas en ADR-001 son contratos de diseño, todavía sin evidencia
de implementación. Las propuestas ADR-002–005 preservan restricciones del plan,
pero sus detalles deben cerrarse antes de la etapa indicada. Responsable: quien
implemente el hito, con revisión del responsable del proyecto para cambios de
axiomas o evaluación científica.

| ID | Decisión abierta | Debe cerrarse antes de | Evidencia necesaria / documento |
|---|---|---|---|
| D1 | Serialización canónica, algoritmo/versionado de hash y RNG; codificación de claves/IDs de creación, simetrías y colisiones | M1 | Especificación y fixtures de renombrado, repetición y replay; ADR-001/002 |
| D2 | Contexto causal de un match, activación/invalidez/reprogramación, tasas, empates y equidad de relojes acoplados | Scheduler acoplado M5 | Protocolo explícito, controles nulo/aislado, incluyendo creaciones extra; ADR-002 |
| D3 | Esquemas de manifiesto/eventos/snapshots, versión semántica y tratamiento de errores/terminación | Replay M1 | Archivos mínimos reproducibles con estado inicial, decisiones y razón de parada; ADR-003 |
| D4 | Granularidad lectura/escritura y predicados, elegibilidad y sobreestimación por matcher | DAG M5 | Casos adversariales con dependencias esperadas; ADR-003 |
| D5 | Centros, walkers, ventanas, manejo de aislados/ceros, estimadores, tolerancias y criterios de ajuste | Instrumentos M2/M3/M5; congelación antes de M9 | Calibración con controles/tamaños, incertidumbre y versión de protocolo; ADR-004/005 |
| D6 | Generación, partición, almacenamiento y acceso a semillas/familias reservadas | Búsqueda M6 | Protocolo sin filtración de prueba, candidatos congelados y baseline; ADR-005 |
| D7 | RAM por trabajador, tiempo CPU/pared, watchdog, concurrencia y necesidad de incremental | Piloto M3 / escala M4 | Perfil de matching, medición, I/O, memoria pico y degradación sostenida; ADR-005 |
| D8 | Perturbaciones estructurales, correspondencia/linaje e isotropía relacional | Experimentos H2 M5 | Controles de grado/conectividad, distancia inicial/dinámica y censura común; ADR-004 |

No iniciar un experimento si requiere una decisión pendiente sin fijar. M0 queda
completo al registrar estas dependencias, no al afirmar resueltos sus resultados.

## Decisiones cerradas

| ID | Resolución | Evidencia |
|---|---|---|
| D9 | Cerrada el 2026-12-02 por solicitud explícita de completar el entorno M0: NetworkX, NumPy, SciPy, matplotlib y PyYAML como dependencias; pytest en grupo `dev` | `pyproject.toml`, resolución y sincronización de `uv.lock` desde PyPI, importaciones y `uv pip check`; detalle en la bitácora |

La instalación anticipada de estas bibliotecas prepara M1/M2; no implementa sus
consumidores ni cierra las decisiones científicas D1–D8.
