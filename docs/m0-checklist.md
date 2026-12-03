# Verificación de M0

Fecha: 2026-12-02. Alcance: fundamentos, repositorio y ADR de la sección 8 del
plan v0.3.1. Estado: criterios documentales de M0 cubiertos y entorno científico
instalado y verificado en Python 3.13.14; D9 cerrada.

| Criterio | Evidencia | Estado |
|---|---|---|
| Documento rector y trazabilidad | `PLAN.md` idéntico byte a byte al original congelado, conservado intacto | Cumplido |
| Repositorio y estructura inicial | Repositorio Git ya existente; `src/e0`, `configs`, `tests`, `docs`, `experiments`, `notebooks` | Cumplido, sin mutaciones Git |
| Entorno y lockfile | `pyproject.toml`, `uv.lock`, paquete `e0` instalable; backend fijado, cinco bibliotecas científicas y pytest en `dev` | Cumplido para entorno M0 |
| Axiomas explícitos | `docs/axioms.md` distingue axiomas, convenciones y observaciones pendientes | Cumplido |
| Representación y semántica | ADR-001: matching no inducido, contexto externo, dangling, duplicados, atomicidad, familias y multiplicidad | Cumplido como contrato para M1 |
| Métricas y controles definidos | `docs/hypotheses/measurement-protocol.md`, ADR-004/005 | Cumplido como especificación, sin mediciones |
| Decisiones pendientes registradas | `docs/open-decisions.md`, propuestas ADR-002–005 con etapas y evidencia exigida | Cumplido |
| Bitácora y referencias | `docs/lab-notebook.md`, `docs/references.md` | Cumplido, bibliografía sin verificación independiente |
| Políticas del proyecto | `AGENTS.md` acota alcance, integridad científica, contratos, datos y validación | Cumplido |

## Validación realizada

- Sincronización offline con lockfile usando caché temporal de empaquetado.
- Resolución completa desde PyPI y sincronización con `--locked`, incluyendo `dev`.
- Importación de `e0` y metadatos de versión `0.0.0` en Python 3.13.14.
- Importación de NetworkX, NumPy, SciPy, matplotlib, PyYAML y pytest.
- Comprobaciones básicas de camino mínimo, resolución lineal, roundtrip YAML y
  renderizado PNG con backend `Agg`; sin simulación ni calibración científica.
- Arranque de pytest (`--version`) y consistencia del lockfile (`uv lock --check`).
- Construcción de distribución fuente y wheel en directorio temporal.
- `uv pip check`: paquete instalado compatible.
- Verificación de TOML, metadatos, sintaxis Python, enlaces documentales locales
  y copia íntegra del plan. Revisión de whitespace y estado Git.

Los comandos y limitaciones se registran en la bitácora. No hay simulador ni
suite de pruebas del motor que ejecutar, ni evidencia sobre física o rendimiento.
No se ha comprobado la matriz completa Python >=3.11 ni el equipo M2 objetivo.

## Restricción inicial mitigada

El bloqueo original de PyPI quedó mitigado: resolución y descarga completas con
autorización fuera del sandbox. Dentro de esta sesión el sandbox aún presentó
un fallo DNS; no se afirma que tenga acceso irrestricto de red. Las verificaciones
posteriores se ejecutaron con las dependencias instaladas y la caché temporal.
D9 quedó cerrada. No hay dependencias científicas pendientes para preparar M0.

## Límite con hitos posteriores

No se crearon grafo ejecutable, reglas DSL, matcher, motor, CLI, instrumentos,
schedulers, DAG, semillas reservadas ni experimentos. La calibración de grafos
estáticos mencionada como primer experimento en el plan queda para M2: ejecutarla
en esta entrega excedería la solicitud de limitarse a M0.
