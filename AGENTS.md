# Instrucciones para trabajar en E0

## Alcance y fuentes de verdad

- Consultar `README.md`, `PLAN.md`, `docs/axioms.md`, los ADR afectados y
  `docs/open-decisions.md` antes de cambiar el proyecto.
- El plan v0.3.1 es una propuesta científica congelada. Conservar intactos
  `proyecto_e0_plan_md_v0_3_1_congelado.md` y su copia `PLAN.md`; documentar
  revisiones posteriores por separado y solicitar autorización para cambiar el
  alcance científico.
- Implementar únicamente el hito o cambio solicitado, sin adelantar entregables
  de hitos posteriores (p. ej., en M0 no se autorizan motor, matcher, DSL,
  métricas ejecutables, búsqueda ni CLI). Las propuestas de ADR posteriores no
  equivalen a funcionalidades implementadas.
- Antes de implementar un hito o ejecutar un experimento, verificar y cerrar
  sus decisiones bloqueantes en `docs/open-decisions.md` (p. ej., D1/D3 para
  M1) y registrar la resolución en el ADR correspondiente; no improvisar
  contratos pendientes.
- Estas políticas complementan las instrucciones globales; no reducen sus
  límites de autorización. No ejecutar `git add`, `git commit`, `git push` ni
  otros cambios de estado Git sin la autorización explícita correspondiente.
  No desplegar ni modificar infraestructura por inferencia.

## Integridad científica

- Separar axiomas, decisiones de implementación y observaciones. Registrar
  resultados negativos, inconclusos y censurados; no presentar controles
  positivos ni efectos impuestos por construcción como descubrimientos.
- Mantener las reglas locales, universales e independientes de IDs arbitrarios.
  No introducir coordenadas, fuerzas, partículas físicas ni métricas continuas.
  Los layouts sirven solo para visualización y nunca alimentan reglas o métricas.
- No usar H0 como veto de H1/H2 ni interpretar analogías como evidencia física.
- No unir componentes con LHS conectado mediante mecanismos ocultos. Toda
  ampliación del axioma de interacción requiere una decisión explícita.
- El contador global de eventos es presupuesto, no tiempo físico. Para H2,
  preservar el acoplamiento local y el horizonte común: no usar RNG global
  secuencial ni IDs de nodos creados con un contador global.
- No ejecutar código arbitrario propuesto por LLM. Las futuras propuestas deben
  usar el DSL y no modificar el evaluador ni acceder a datos reservados.

## Implementación y validación

- Python >=3.11, estructura `src/e0`, identificadores, docstrings y comentarios
  nuevos de código en inglés, PEP 8. Mantener la documentación del repositorio
  (`README.md`, `docs/`, `AGENTS.md`) en español, salvo instrucción explícita
  en contrario.
- Usar `uv sync --locked` para reproducir el entorno. Modificar dependencias solo
  si el cambio lo requiere, actualizar `uv.lock` y verificar la sincronización.
- Inspeccionar módulos afectados, contratos, callers y pruebas antes de editar;
  preservar funcionalidad y evitar refactors ajenos al alcance.
- Mantener el motor separado de scheduler, mediciones, almacenamiento y búsqueda.
  NetworkX será el oráculo de referencia de implementación, no de física.
- Respetar matching inyectivo no inducido, aristas externas, dangling, rechazo
  de aristas duplicadas, atomicidad y multiplicidad sin cociente por
  automorfismos (selección uniforme sobre pares `(regla, mapping)` válidos)
  definidos en ADR-001. No simplificar esos contratos.
- Para exploración con `ReferenceEngine`, respetar N <=128, grado máximo <=20
  y <=1000 eventos. No aplicar ese límite a controles estáticos de calibración.
  Perfilar antes de optimizar o aumentar escala; no implementar el incremental
  por anticipación.
- Cuando existan pruebas, ejecutar `uv run --locked pytest` o la selección
  pertinente. Priorizar casos adversariales de semántica, renombrado, replay,
  contexto externo y pruebas diferenciales al añadir otro motor. No afirmar
  cobertura de funciones todavía inexistentes.
- Guardar las pruebas y fixtures en `tests/`, fuera del paquete. Mantener
  decisiones y evidencia de validación en los ADR y en `docs/lab-notebook.md`,
  sin inventar resultados.

## Arquitectura y organización del código

- Respetar la estructura de módulos de la sección 6 de `PLAN.md`. Crear módulos
  conforme se necesiten en el hito autorizado; no generar implementaciones vacías
  de componentes futuros ni imponer un archivo por clase.
- Agrupar cada módulo alrededor de un concepto del dominio y mantener sus
  responsabilidades acotadas. Evitar módulos genéricos como `utils.py` y clases
  que concentren motor, planificación, medición, almacenamiento y búsqueda.
- Usar clases para componentes con estado, invariantes o ciclo de vida, como
  motores y schedulers. Usar funciones puras para validación, canonicalización,
  transformaciones y cálculos cuando no necesiten estado persistente. No exigir
  clases para toda operación ni envolver funciones en clases sin responsabilidad.
- Representar conceptos centrales como `Rule`, `Match`, `Event` y `RunConfig`
  mediante objetos de datos tipados, preferentemente `dataclass` inmutables
  cuando su contrato lo permita. Evitar diccionarios genéricos en interfaces
  internas del dominio; reservar YAML/JSON para las fronteras de serialización.
  `frozen=True` no vuelve inmutables las colecciones internas: usar colecciones
  inmutables o copias defensivas para evitar referencias mutables compartidas.
- Declarar qué estado posee cada componente y quién puede modificarlo. Durante
  la ejecución, el motor controla las mutaciones del grafo y conserva la
  atomicidad de ADR-001; puede delegar en operaciones internas de reescritura.
  Matcher, scheduler y métricas no modifican el grafo. Las mediciones reciben
  snapshots o vistas con garantías explícitas de estabilidad y solo lectura;
  una vista de NetworkX no implica por sí sola aislamiento o inmutabilidad.
- El matcher de referencia puede comenzar con funciones sin efectos secundarios.
  Introducir una clase si necesita configuración persistente, índices o cachés,
  sin anticipar el motor incremental. El almacenamiento puede comenzar con
  funciones y adoptar clases cuando gestione recursos abiertos o un ciclo de vida.
- Inyectar explícitamente configuración y dependencias, incluido scheduler y
  fuente aleatoria, mediante constructores o parámetros. Evitar variables globales
  mutables, singletons y RNG global. Respetar las restricciones de acoplamiento
  H2; inyectar un RNG secuencial no lo convierte en una fuente local acoplada.
- Preferir composición sobre herencia. Definir contratos pequeños con tipos
  explícitos y usar `Protocol` cuando exista una frontera real de sustitución,
  como schedulers o motores. Evitar jerarquías extensas, clases base genéricas y
  abstracciones para necesidades hipotéticas.
- Mantener una dirección clara de dependencias: la CLI interpreta argumentos y
  conecta componentes; almacenamiento maneja archivos; motor, reglas y matching
  no dependen de la CLI, notebooks, gráficos ni búsqueda. Separar la orquestación
  de corridas y sus efectos de entrada/salida de la semántica de reescritura.
  La lógica central recibe datos ya interpretados y no lee argumentos CLI,
  variables de entorno o archivos de configuración por su cuenta.
- Anotar tipos en interfaces de componentes, parámetros y resultados. Documentar
  invariantes, efectos secundarios, errores y decisiones científicas relevantes;
  evitar comentarios que solo repitan el código. No exponer estado mutable sin
  especificar propiedad, duración y permisos de modificación.
- Verificar contratos observables y límites de responsabilidad: los lectores no
  mutan el grafo, los rechazos no dejan cambios parciales y las dependencias se
  pueden sustituir en pruebas. Mantener el comportamiento verificable entre
  motores sin acoplar las pruebas a métodos privados ni duplicar la implementación.
- Registrar cambios materiales de arquitectura y sus motivos en el ADR pertinente.
  Las convenciones de estructura no autorizan cambiar axiomas, semántica o alcance
  científico, ni adelantar implementaciones de hitos posteriores.

## Datos y trabajo local

- Versionar configuraciones y protocolos; escribir salidas en `results/`.
  No registrar credenciales, entornos locales, cachés ni archivos generados.
- En corridas futuras, registrar configuración, entorno, regla y hash versionado,
  RNG, semilla, scheduler, límites y terminación. No prometer replay universal
  bit a bit de métricas flotantes entre plataformas.
- Mantener separados búsqueda, validación y prueba final; no seleccionar ni
  consultar semillas reservadas durante la búsqueda. Congelar candidatos y
  evaluadores antes de su evaluación final.
- Excluir `.venv/`, `venv/`, `dist/`, `build/`, cachés y `results/` de búsquedas
  generales. No añadir servicios externos, AWS, microservicios o dependencias
  de APIs sin necesidad justificada y autorización de alcance.
- Para planes solicitados, escribir Markdown en `docs/plans/PLAN-<task-slug>.md`
  y detenerse para revisión (sin modificar `PLAN.md`). Usar Mermaid para diagramas.
