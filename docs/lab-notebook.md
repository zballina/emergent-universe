# Bitácora del laboratorio

## 2026-12-02 — Fundamentos M0

### Contexto y alcance

Punto de partida: repositorio Git existente con un único archivo, el plan
v0.3.1 congelado; revisión inicial `5dc533c`, árbol de trabajo inicialmente limpio.
Solicitud: implementar solo M0 y añadir políticas del proyecto en `AGENTS.md`.
No se realizó staging, commit, push ni otra mutación Git.

La inspección local del plan y del contenido disponible no identificó DynamoDB,
código de aplicación AWS ni infraestructura serverless. No corresponde auditoría
de operaciones de datos ni aplicación de estándares Lambda/CDK en este alcance.

### Cambios

Se conservó el original y se copió íntegramente a `PLAN.md`. Se añadieron README,
políticas del proyecto, manifiesto de axiomas, ADR-001 de representación/semántica,
propuestas ADR-002–005 separadas por responsabilidad, protocolo de medición con
matriz de controles y registro de decisiones abiertas D1–D9. Se prepararon las
carpetas de código, configuraciones, pruebas y análisis, con salidas ignoradas.

El paquete base `e0` versión `0.0.0` no implementa dinámica. Python >=3.11 se
declara como requisito; el backend de construcción es `setuptools==84.0.0`.
`uv.lock` fija el proyecto local sin dependencias de ejecución en M0. No se
añadieron bibliotecas que no pudieran resolverse y verificarse.

### Restricción de red y adaptación

El intento inicial de resolver NetworkX, PyYAML, NumPy, SciPy, matplotlib, pytest
y hatchling falló por política de acceso a `pypi.org`. Los reintentos devolvieron
`domain is not on the allowlist for the current sandbox mode`; un intento HTTP
devolvió `403 Forbidden` y `x-proxy-error: blocked-by-allowlist`. No es evidencia
de un error del proyecto y no se obtuvo descarga de esas dependencias.

La caché global no contiene las bibliotecas científicas requeridas y su ruta no
es escribible en este entorno. Para verificar el empaquetado se copiaron únicamente
metadatos y archivos cacheados de setuptools, wheel y packaging a una caché
temporal escribible, preservando sus enlaces de archivo. La primera copia no
preservaba esos enlaces y la sincronización offline falló; al restaurarlos pasó.
No se modificó la caché global ni se usó otro registro para sortear el bloqueo.

D9 registra la incorporación posterior de NetworkX/PyYAML/pytest en M1 y
NumPy/SciPy/matplotlib en M2, con resolución y validación reales. Se trata de una
limitación explícita respecto a la preparación anticipada del stack completo.

### Verificación técnica

Herramientas utilizadas: uv 0.11.29 y Python 3.13.14 seleccionado por uv.
Comandos ejecutados con éxito:

```bash
uv lock --offline --cache-dir /private/tmp/e0-uv-cache
uv sync --locked --offline --cache-dir /private/tmp/e0-uv-cache
uv run --locked --offline --cache-dir /private/tmp/e0-uv-cache python -c 'import sys; from importlib.metadata import version; import e0; print(sys.version); print(e0.__file__); print(version("emergent-universe"))'
uv build --offline --cache-dir /private/tmp/e0-uv-cache --out-dir /private/tmp/e0-m0-build
uv pip check --python .venv/bin/python --cache-dir /private/tmp/e0-uv-cache
git diff --check
```

Resultados: importación desde `src/e0/__init__.py`, versión `0.0.0`, wheel
`emergent_universe-0.0.0-py3-none-any.whl` y distribución fuente construidos en
directorio temporal, paquete instalado compatible. Una comprobación local con
biblioteca estándar validó TOML, metadatos coincidentes, sintaxis Python, enlaces
Markdown locales y copia byte a byte del plan. La primera comprobación de enlaces
detectó la bitácora y checklist aún no creados; se completaron para el cierre.

### Interpretación y límites

La evidencia valida el empaquetado base y la coherencia documental. No se
ejecutaron simulaciones ni calibraciones, ni se midieron memoria, throughput,
causalidad o independencia del scheduler. No se verificó toda la matriz de
versiones Python ni el equipo M2 objetivo. No se consultaron las referencias
bibliográficas externas. Los comandos CLI del plan siguen siendo objetivos futuros.

Los detalles pendientes están en `docs/open-decisions.md`; el cierre de M0 se
evalúa contra `docs/m0-checklist.md`. Esta entrega no inicia M1.

## 2026-12-02 — Preparación completa del entorno M0

### Solicitud y cambios

Tras mitigar el bloqueo, se solicitó explícitamente completar el entorno.
Se incorporaron NetworkX, NumPy, SciPy, matplotlib y PyYAML como dependencias
de ejecución, y pytest en el grupo de desarrollo `dev`. Se mantuvieron el
backend fijado, el requisito Python >=3.11 y la estructura del paquete.
Se actualizaron `uv.lock`, README y checklist, y se cerró D9 conservando
su trazabilidad. D1–D8 permanecen abiertas para sus etapas correspondientes.

### Acceso de red y sincronización

El usuario deshabilitó el proxy en su configuración global de Codex. Una prueba
HTTP fuera del sandbox respondió 200, pero la resolución de dependencias dentro
del sandbox de esta sesión siguió fallando por DNS. Se solicitó autorización y
se ejecutaron la resolución y descarga fuera del sandbox; no se modificaron
políticas globales ni archivos de configuración de Codex como parte de esta tarea.

```bash
uv lock --cache-dir /private/tmp/e0-uv-cache
uv sync --locked --cache-dir /private/tmp/e0-uv-cache
uv lock --check --offline --cache-dir /private/tmp/e0-uv-cache
uv pip check --python .venv/bin/python --cache-dir /private/tmp/e0-uv-cache
uv run --locked --offline --cache-dir /private/tmp/e0-uv-cache pytest --version
uv sync --locked --offline --cache-dir /private/tmp/e0-uv-cache
uv build --offline --cache-dir /private/tmp/e0-uv-cache --out-dir /private/tmp/e0-m0-build
```

Resolución: 24 entradas de paquete en el lockfile, con versiones condicionales
para Python <3.12 y >=3.12. Entorno instalado: 19 distribuciones, incluido `e0`.
Las descargas procedieron de PyPI; el lockfile guarda sus hashes. No se cambiaron
reglas, axiomas, métricas ni el plan congelado.

### Evidencia de ejecución

Intérprete verificado: Python 3.13.14, macOS (`Darwin`), arquitectura `x86_64`.
Versiones directas instaladas:

| Distribución | Versión |
|---|---|
| emergent-universe | 0.0.0 |
| networkx | 3.7 |
| numpy | 2.5.5 |
| scipy | 1.18.1 |
| matplotlib | 3.11.2 |
| pyyaml | 6.0.4 |
| pytest | 9.2.0 |

`uv pip check` confirmó compatibilidad de las 19 distribuciones. `uv lock --check`
confirmó que el lockfile corresponde al manifiesto. pytest arrancó y reportó
su versión; no se ejecutó una suite inexistente ni se declararon pruebas del motor.

Una comprobación temporal importó `e0` y las seis dependencias directas y verificó:
camino mínimo de longitud 3 en `networkx.path_graph(4)`, solución de un sistema
2x2 con NumPy/SciPy contrastada mediante `assert_allclose`, serialización YAML
segura de ida y vuelta y generación de un PNG con matplotlib usando backend
`Agg`. PNG y caché de matplotlib se crearon en un directorio temporal que se
limpió al terminar. Fontconfig emitió avisos sobre sus rutas de caché no escribibles
en el sandbox; el renderizado finalizó correctamente con código 0.

La resincronización offline final pasó y se reconstruyeron distribución fuente
y wheel con las nuevas dependencias. Se comprobó que el wheel declara las cinco
bibliotecas de ejecución y excluye pytest, que pertenece a desarrollo. También
se verificaron hashes SHA-256 de los artefactos del lockfile, enlaces documentales,
whitespace y la copia íntegra del plan congelado.

### Estado final y límites

El entorno científico de M0 está preparado. El acceso de red del sandbox sigue
siendo independiente de la verificación exitosa con autorización. El lockfile
contempla Python >=3.11, pero solo se ejecutó validación en el intérprete y
arquitectura anteriores: no se afirma validación de todo Python ni del M2 objetivo.
Las comprobaciones son de integración del entorno, no calibración H1, simulación,
pruebas del motor ni benchmark. No se inició M1 ni se efectuaron mutaciones Git.
