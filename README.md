# Proyecto E0 — Universo emergente

Laboratorio de investigación computacional exploratoria sobre reglas locales de
reescritura de grafos sin geometría espacial preasignada. No constituye una teoría
física validada.

## Estado y alcance

M0 establece los fundamentos, la estructura del repositorio y las decisiones de
diseño. El paquete `e0` es únicamente un punto de partida importable: todavía no
hay motor, DSL, CLI, simulaciones ni resultados científicos. La calibración y el
resto de implementaciones corresponden a hitos posteriores.

El documento rector es [PLAN.md](PLAN.md), copia íntegra de
[v0.3.1 congelada](proyecto_e0_plan_md_v0_3_1_congelado.md). El original se conserva
sin modificaciones. Los ADR concretan decisiones y registran propuestas; cualquier
cambio de axiomas o criterios requiere una revisión explícita y versionada.

## Entorno local

Requisitos: Python 3.11 o superior y `uv`. `pyproject.toml` declara dependencias y
`uv.lock` fija su resolución. La verificación de M0 se realiza en el intérprete
local indicado en la [bitácora](docs/lab-notebook.md); no implica probar todas las
versiones de Python admitidas.

```bash
uv sync --locked
uv run --locked python -c 'import e0, networkx, numpy, scipy, matplotlib, yaml, pytest; print("Entorno E0 disponible")'
uv run --locked pytest --version
uv pip check --python .venv/bin/python
```

El entorno incluye NetworkX, NumPy, SciPy, matplotlib y PyYAML. pytest está en
el grupo de desarrollo `dev`, que `uv sync` instala por defecto. Las versiones
exactas y hashes de las dependencias están en `uv.lock`; el backend de
empaquetado está fijado en `pyproject.toml`. El lockfile contiene resoluciones
condicionales según la versión de Python; la ejecución se verificó en Python
3.13.14. No se ha probado toda la matriz Python >=3.11. El historial de
resolución y verificación del entorno consta en la [bitácora](docs/lab-notebook.md).

M0 todavía no contiene pruebas del motor. `uv run --locked pytest` será el
comando de pruebas cuando existan en M1; antes de eso, pytest puede terminar con
código 5 por ausencia de pruebas. Los comandos CLI de la sección 6.2 del plan
son objetivos futuros.

## Documentos de trabajo

- [Axiomas y separación de responsabilidades](docs/axioms.md).
- [ADR-001: representación y semántica](docs/adr/ADR-001.md).
- [ADR-002: scheduler y acoplamiento](docs/adr/ADR-002.md), propuesta para M1/M5.
- [ADR-003: causalidad y trazas](docs/adr/ADR-003.md), propuesta para M5.
- [ADR-004: instrumentos](docs/adr/ADR-004.md), propuesta para M2/M3/M5.
- [ADR-005: evaluación](docs/adr/ADR-005.md), propuesta para M6/M9.
- [Métricas y controles](docs/hypotheses/measurement-protocol.md).
- [Decisiones pendientes](docs/open-decisions.md).
- [Verificación de M0](docs/m0-checklist.md), [bitácora](docs/lab-notebook.md) y
  [referencias](docs/references.md).

## Estructura

`src/e0/` contendrá la implementación; `tests/` sus pruebas; `configs/` las reglas,
experimentos y particiones de semillas; `experiments/` protocolos versionados;
`notebooks/` análisis exploratorios. Las salidas locales irán en `results/`,
ignorado por Git. No guardar datos de validación reservados en notebooks de búsqueda.

No se requieren servicios en nube ni APIs. El entorno inicial de trabajo previsto
por el plan es un MacBook Air M2 con 16 GB y dos trabajadores; todavía no se ha
medido rendimiento ni consumo de memoria.
