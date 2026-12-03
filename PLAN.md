# Proyecto E0 — Universo emergente

**Plan de investigación computacional exploratoria · v0.3.1 (congelado) · 2 de diciembre de 2026**

Estado: propuesta congelada para implementación; no constituye una teoría física validada. Sustituye la v0.2 y v0.3 del plan. Trabajo a ritmo propio, sin fechas límite.

## 1. Motivación y pregunta científica

¿Puede un conjunto pequeño de reglas de interacción entre entidades sin geometría espacial preasignada producir colectivamente propiedades análogas a la distancia, la causalidad, una velocidad límite, la materia, la gravitación y la expansión cosmológica?

La inspiración es la vida artificial: comportamientos macroscópicos complejos pueden surgir de reglas microscópicas sencillas. La estrategia recuerda metodológicamente al problema inverso de Alcubierre: partir de propiedades observables y buscar mecanismos que las reproduzcan. Esto no presupone que la métrica de Alcubierre sea físicamente realizable, que el universo sea discreto o que existan dimensiones adicionales.

**Objetivo:** construir un laboratorio reproducible, calibrar sus instrumentos y explorar sistemáticamente reglas elementales. El resultado esperado del MVP es un catálogo verificable de dinámicas y candidatos, incluidos resultados negativos; no demostrar una teoría del universo ni construir una nave.

## 2. Principios de investigación

- No introducir coordenadas espaciales, fuerzas gravitatorias, partículas físicas ni una métrica continua en las reglas del MVP. Los layouts de visualización son exclusivamente gráficos.
- Separar axiomas, decisiones del simulador y observaciones. No presentar como descubrimiento lo garantizado por construcción.
- Permitir hipótesis fallidas e inconclusas; conservar reglas descartadas y causas de terminación.
- Preferir reglas pequeñas, locales, universales e independientes de identificadores arbitrarios.
- Separar búsqueda, validación y prueba final mediante semillas, tamaños y condiciones iniciales reservadas.
- Comparar con controles de complejidad, densidad y presupuesto semejantes. Una analogía visual no demuestra equivalencia física.
- Separar reproducibilidad de una implementación, invariancia estadística ante renombrado, independencia causal e independencia del planificador.
- No asumir que complejidad implica gravedad ni que existe una frontera universal entre orden y caos. H0 es una pregunta exploratoria, no un filtro obligatorio para H1/H2.

## 3. Modelo inicial: grafo dinámico relacional

Estado microscópico `G = (V, E, S)`: entidades abstractas, relaciones no dirigidas simples y estados discretos opcionales. Los nodos no son átomos físicos; las aristas no representan necesariamente distancias físicas. El grafo introduce localidad relacional por construcción: se busca localidad geométrica macroscópica, no localidad desde la nada.

| Familia | Estado | Uso |
|---|---|---|
| E0-A | Grafo sin atributos | Geometría, dinámica topológica y perturbaciones estructurales |
| E0-B | Grafo con un bit opcional por nodo | Señales, excitaciones y comparación con E0-A |

E0-A es el primer motor ejecutable. E0-B se implementa antes de los experimentos principales de H2. Los hipergrafos, estados múltiples y mecánica cuántica quedan fuera del MVP.

### 3.1 Gramática y semántica de reescritura

Cada regla contiene LHS (patrón de entrada), RHS (patrón de salida) y correspondencia explícita entre nodos conservados, creados y eliminados. LHS conectado, inicialmente 2–5 nodos; establecer también un máximo de 5 nodos en la unión de variables LHS/RHS para la enumeración inicial. El RHS puede desconectar componentes si el protocolo lo permite. Las reglas no consultan métricas globales, coordenadas, relojes de CPU ni identificadores absolutos.

Semántica inicial: matching inyectivo de subgrafo no inducido; aristas no incluidas en LHS no se eliminan implícitamente. Aplicar diferencias explícitas LHS/RHS, conservar aristas externas de nodos preservados, rechazar conflictos y referencias inválidas. Usar la condición dangling al eliminar nodos (estilo DPO): ninguna arista incidente puede quedar sin extremo. Las aristas duplicadas se rechazan en la política inicial; documentar qué sucede si una arista que se pretende crear ya existe. Los guards, estados y condiciones de ausencia forman parte de la semántica y del conjunto de lecturas.

| Familia de reglas | Restricción | Prioridad |
|---|---|---|
| Conservativa | No crea ni elimina nodos | MVP, primera búsqueda |
| Generativa | Crea nodos, sin eliminar | MVP, búsqueda separada |
| Destructiva | Elimina nodos de forma válida, o los sustituye | Soporte del DSL desde M1; búsqueda posterior |

No mezclar resultados de familias sin reportar sus restricciones. La ausencia de eliminación impone crecimiento no decreciente del número de nodos, pero no necesariamente expansión métrica. No asumir que dangling impide borrar casi todos los nodos: depende del patrón y del grado real.

Ejemplos de control: subdividir `A—B → A—C—B` (distancia entre extremos aumenta localmente por construcción); cerrar un triángulo `A—B—C → A—B—C` más `A—C` (acorta esa distancia); intercambio `A—B—C—D → A—C—B—D` preservando relaciones externas; propagación explícita de un bit (control positivo, no descubrimiento). Incluir reglas inversas cuando sean válidas.

### 3.2 Condiciones iniciales y conectividad

Familias: cadena/anillo, árbol, grafo aleatorio disperso conectado, grafo de mundo pequeño, semilla mínima (una arista o motivo), componentes aislados y grafos de conectividad relativamente alta dentro del presupuesto de grado. Retículas 2D/3D como calibración y control de memoria geométrica, no como única semilla de búsqueda.

Con LHS conectado, componentes inicialmente separados no pueden fusionarse mediante una reescritura local de ese patrón. Un conjunto de nodos aislados será un control negativo inmóvil si el LHS mínimo tiene dos nodos. No interpretar la ausencia de unión como hallazgo. Explorar reglas de creación de relaciones entre componentes únicamente en una fase separada, declarando el nuevo axioma de interacción no local o de encuentros. No introducirlo silenciosamente.

Registrar número de componentes, fracción gigante, pares desconectados y tamaño por componente. La desconexión no es un error universal: abortar solo si el protocolo exige conectividad o si no es posible medir la hipótesis. Conservar el resultado y el motivo.

### 3.3 Tiempo, planificación y causalidad

Definir una interfaz `Scheduler` que no modifique por sí misma el grafo. Cada ejecución declara la política, las tasas y el reloj empleado. Implementaciones:

| Scheduler | Rol |
|---|---|
| Aleatorio secuencial uniforme entre matches válidos | Referencia sencilla; no usar RNG global secuencial para H2 pareada |
| Relojes locales acoplados | H2; candidatos compartidos reciben la misma fuente aleatoria |
| Lotes de eventos independientes | Comparar efectos del orden y concurrencia; posterior al motor de referencia |
| Gillespie / siguiente reacción | Comparar dinámica de tiempo continuo con tasas explícitas; opcional |

El contador global de eventos es un presupuesto computacional, no tiempo físico. Registrar también profundidad causal y, cuando corresponda, tiempo estocástico del modelo. No comparar dos ramas con el mismo número de eventos globales como si fuera un reloj local común.

**Acoplamiento:** asignar claves estables a eventos/matches correspondientes, con identidad de linaje, regla canónica y contador local de activación. Usar una fuente pseudoaleatoria por clave (p. ej., hash con semilla, versión y contador), no por posición en una lista global. Una prioridad de hash por sí sola no define un reloj ni garantiza equidad: especificar cuándo se activa/invalida un match, cómo se reprograma, cómo se resuelven empates y cómo se evita inanición. Para H2 preferir tiempos de disparo locales acumulados con incrementos exponenciales de tasa declarada y cola de prioridad; los matches compartidos conservan sus relojes mientras no cambie su contexto causal. Evaluar hasta el mismo horizonte del reloj del modelo, no por número de eventos.

**Identidad de nodos creados:** los nodos nuevos generados por reglas generativas nunca deben recibir identificadores de un contador global secuencial (`next_node_id += 1`), ya que una creación extra en una rama perturbada desplazaría los IDs en regiones causalmente aisladas y rompería el acoplamiento. Cada nodo nuevo debe recibir un identificador determinista derivado del hash de `(clave_canónica_del_evento_padre, variable_rhs)` (estilo *content-addressed*). Así, dos ramas que ejecutan la misma reescritura en regiones independientes producen exactamente los mismos identificadores sin depender de la historia global del grafo.

La clave de identidad estable sirve al acoplamiento, no a la física. Bajo renombrado transportar las claves aleatorias con la correspondencia de nodos; verificar equivalencia por isomorfismo. Con semillas independientes, evaluar invariancia en distribución, no exigir trayectoria idéntica. Evitar resolver simetrías con IDs físicos implícitos; documentar el tratamiento de automorfismos y multiplicidad de matches.

Registrar DAG causal por dependencias lectura/escritura de nodos, estados, aristas y predicados de existencia/ausencia relevantes. Incluir cambios en elegibilidad de matches, no solo aristas modificadas. El DAG de implementación es una aproximación operacional a influencia; comprobar si sobreestima dependencias debido a lecturas del matcher. No introducir una dependencia por el mero orden secuencial global. Conservar trazas suficientes para auditar perturbaciones y replay.

### 3.4 Dos motores, un contrato

- `ReferenceEngine`: matching exhaustivo con NetworkX, reescritura clara y trazas completas. Es oráculo de implementación, no de física. Por el coste combinatorio de VF2 global en cada paso, su uso en exploración (M1 y M3) queda acotado a grafos pequeños (`N ≤ 128`, grado máximo `≤ 20` y hasta `1 000` eventos por corrida); cualquier experimento que supere ese techo requiere perfilar y activar `IncrementalEngine` en M4.
- `IncrementalEngine`: índices por ancla y vecindad, caché de matches y actualización local. Introducir solo tras calibración y perfilado. Determinar vecindades afectadas en los grafos anterior y posterior, incluyendo aristas borradas y guards; no asumir que un radio igual al diámetro del LHS basta en cualquier semántica.
- Pruebas diferenciales: comparar conjuntos de matches válidos, resultados de aplicar el mismo match, estados canónicos y trazas bajo un mismo planificador. Para algoritmos de muestreo distintos comparar distribuciones, no secuencias idénticas.

## 4. Hipótesis y pruebas falsables

| ID | Hipótesis operacional | Medición | Criterio de evaluación |
|---|---|---|---|
| H0 | Aparecen dinámicas persistentes y no triviales | Motivos, recurrencia, actividad, estabilidad y sensibilidad | Diferencias reproducibles frente a controles; no confundir ruido o crecimiento con complejidad |
| H1 | Emerge geometría de dimensión finita | Volumen de bolas, dimensión espectral, escalamiento | Meseta reproducible antes de saturación, robusta a tamaño y semillas; distinguir geometría heredada |
| H2 | Aparece propagación efectiva balística y aproximadamente isotrópica | Perturbaciones acopladas, primeras llegadas, capas causales | Mejor explicación lineal que difusiva/saturada en datos reservados; robustez y controles del planificador |
| H3 | Aparecen estructuras persistentes y móviles | Motivos, linaje, vida útil y desplazamiento | Persistencia superior a controles y movimiento identificable sin confundir cambios del layout |
| H4 | Estructuras modifican geometría y trayectorias de otras excitaciones | Curvatura discreta, distancias, difusión | Efecto cuantitativo reproducible con controles de grado/densidad; no equivale automáticamente a gravedad |
| H5 | Emerge expansión relacional coherente | Distancias entre marcadores persistentes y volumen | Crecimiento por escala, no explicado solo por subdivisión, desconexión o selección de marcadores |

H0 es exploratoria y transversal. H1/H2 son el núcleo del MVP. H3 puede registrarse de forma exploratoria; H4/H5 corresponden a una segunda etapa. No exigir que una regla apruebe H0 para estudiarla en H1/H2 (una geometría estable podría ser útil).

### 4.1 H0 — dinámica y complejidad

Medir fracción de nodos/aristas modificados por ventana, diversidad y frecuencia de motivos, autocorrelación de observables, recurrencia, persistencia de componentes y respuesta a perturbaciones. Normalizar por tamaño y actividad. Usar isomorfismo exacto en grafos pequeños para detectar recurrencia; hashes aproximados son filtros, no pruebas.

Clasificar descriptivamente: estado fijo, ciclo, crecimiento, fragmentación, dinámica aparentemente aleatoria, organización persistente o inconcluso. Comparar con grafo estático, reglas periódicas, recableado aleatorio con grado similar y crecimiento simple. Evitar un escalar universal de complejidad; conservar perfiles de métricas y ejemplos. Un tope computacional alcanzado no demuestra divergencia matemática.

### 4.2 H1 — geometría

Distancia operacional `d(i,j)`: mínimo número de aristas entre nodos conectados; para pares desconectados reportar infinito/separación por separado. Volumen `B_i(r)` = nodos alcanzables en hasta `r` saltos. Estimar dimensión de volumen por pendiente de `log B(r)` frente a `log r`. Muestrear centros, excluir radios microscópicos y saturación, comparar ajustes polinómico/exponencial y registrar incertidumbre y sensibilidad a ventanas.

Dimensión espectral `ds = -2 d(log P_ret(t))/d(log t)` mediante caminatas aleatorias perezosas (`p_stay = 0.5`) sobre snapshots congelados. Registrar número de walkers, horizonte y error Monte Carlo; excluir transitorios y meseta estacionaria finita. El tiempo de caminata es un parámetro diagnóstico, no el reloj físico del grafo.

Comparar dimensión inicial y final; buscar convergencia desde familias iniciales sin dimensión objetivo preprogramada. Calibrar con retículas 1D/2D/3D y controles aleatorios. No asumir igualdad entre dimensión espectral, volumétrica y espacial física. `d ≈ 3` es objetivo posterior, no condición de éxito inicial.

### 4.3 H2 — propagación

Ejecutar ramas pareadas control/perturbada con acoplamiento local. E0-A: modificación mínima de aristas con controles de grado/conectividad; E0-B: cambio de un bit, con las mismas reglas y topología inicial. Registrar el tipo de intervención. Utilizar variantes de señal que no modifiquen el grafo como calibración, no como prueba de una velocidad emergente.

Controles indispensables:

- Perturbación nula: divergencia cero y replay verificable.
- Componentes aislados: proyección de la región no perturbada idéntica hasta el mismo horizonte local/modelado, aunque se intercalen eventos de otra región.
- Propagación explícita a un vecino por paso (balística en actualización síncrona), caminata/difusión y señal bloqueada.
- Comparar planificadores y tasas; distinguir cambio de unidades de cambio en el régimen dinámico.

Registrar conjuntos de diferencias, primeras llegadas, linaje de aristas/nodos y DAG de influencias. Comparar distancias respecto al grafo inicial (nodos persistentes) y snapshots dinámicos por separado; no identificar atajos topológicos con transporte superlumínico. Medir profundidad causal, reloj estocástico y contadores de eventos como observables distintos.

Ajustar frentes `r(t) ∝ t^α` con intervalos de incertidumbre: α cercano a 1 (balístico), 1/2 (difusivo), saturación y otros regímenes. Usar cuantiles de llegada y fracción de nodos alcanzados por capa, no únicamente el máximo extremo. Para isotropía sin coordenadas, comparar distribuciones dentro de capas de distancia, distintos centros y ramas/motivos; esto es una aproximación relacional, no isotropía física demostrada.

Distinguir el límite causal impuesto por el alcance de la regla del frente típico emergente. En relojes exponenciales no existe necesariamente un límite determinista estricto de velocidad en tiempo continuo; evaluar colas y cotas probabilísticas. Una velocidad efectiva puede depender de la escala o tasas. Investigar si el régimen persiste para varias excitaciones, semillas y planificadores comparables sin imponerlo en el evaluador.

No convertir unidades a km/s. Una velocidad finita no demuestra la existencia de `c` ni invariancia de Lorentz; requeriría observadores internos, simetrías, relaciones de dispersión y transformaciones entre marcos.

### 4.4 H3 — estructuras persistentes

Detectar motivos recurrentes y seguir correspondencias por nodos preservados y linaje de reescritura. Distinguir persistencia de inmovilidad, desplazamiento de cambios de layout y reproducción de simple crecimiento. Comparar vida útil y movilidad con recableados y controles aleatorios de grado similar. Registrar ambigüedad de identidad cuando existan motivos indistinguibles.

### 4.5 H4/H5 — gravedad y expansión (posterior al MVP)

H4: utilizar curvatura discreta (p. ej., Ollivier–Ricci), difusión y trayectorias de excitaciones en presencia/ausencia de estructuras. Controlar grado, densidad y conectividad. Investigar posteriormente universalidad de caída, dependencia con distancia y lente gravitatoria; no introducir fuerza atractiva explícita y denominarla emergente.

H5: seguir pares de marcadores persistentes, reportar supervivencia y sesgo de selección. Definir `a(t) = mediana[d_t(i,j)/d_0(i,j)]` para pares válidos con distancia inicial positiva. Contrastar por escala y con familias de tamaño constante, generativas y destructivas; diferenciar aumento de nodos, distancia y desconexión. La subdivisión explícita es control positivo, no resultado de descubrimiento. Expansión superlumínica solo sería interpretable con relojes y velocidades locales comparables.

## 5. Controles y protocolo experimental

### 5.1 Calibración

| Control | Resultado que se espera distinguir |
|---|---|
| Cadena y anillo | Dimensión efectiva 1 lejos de bordes y saturación |
| Retículas periódicas 2D/3D | Dimensión efectiva 2/3 en ventana intermedia suficiente |
| Erdős–Rényi disperso | Crecimiento no necesariamente polinómico y posibles componentes aislados |
| Watts–Strogatz | Transición de escalas y atajos |
| Grafo estático | Ausencia de dinámica topológica |
| Subdivisión/cierre | Cambios métricos impuestos explícitamente |
| Recableado aleatorio | Control de grado y organización estructural |
| Señal explícita / difusión / señal bloqueada | Regímenes de propagación conocidos |
| Perturbación nula y componentes aislados | Ausencia de divergencias espurias |

No exigir identificar todos los controles a cualquier tamaño. Una dimensión no estimable por falta de escalas es un resultado inconcluso. Calibrar en tamaños compatibles con retículas cúbicas y cuadradas, por ejemplo `L^d`, además de los tamaños nominales de búsqueda. Comparar retículas iniciales con controles que preservan su topología para detectar geometría heredada.

### 5.2 Tamaños, semillas y límites

- `N = 64`: tests y depuración, no inferencia 3D robusta.
- `N = 256, 1024, 4096`: tamaños nominales de exploración y escalamiento; adaptar al tipo de control.
- `N = 8192`: objetivo inicial de finalistas, no garantía de ventana geométrica suficiente. Escalar si hay presupuesto y evidencia de saturación; registrar N inicial y final.
- 10 semillas de exploración por candidato; 30 semillas reservadas por finalista. Semillas y familias iniciales de validación no vistas durante búsqueda.
- Topes piloto: 10 000 eventos, 8192 nodos, grado máximo 50, 30 s de CPU/tiempo de pared según política explícita y memoria por trabajador medida previamente. Registrar cualquier aborto, sin confundirlo con rechazo científico. Los controles densos deben respetar límites o usar una configuración separada.
- Para ramas pareadas, presupuestos equivalentes y horizonte común; si una rama se interrumpe, analizar únicamente la ventana común válida o marcar censura. No comparar una rama completa con otra truncada.

### 5.3 Presupuesto y ejecución escalonada

1. Smoke test: 10 reglas × 3 semillas × un tamaño pequeño, validar instrumentación y límites.
2. Piloto: hasta 100 candidatos × 10 semillas × un tamaño seleccionado, ampliando progresivamente. A 30 s por corrida y 2 trabajadores, el máximo ideal aproximado es 4.17 h para corridas simples, 8.33 h para pares de corridas si ambas agotan ese tope. Multiplicar por tamaños y familias si se usan en todos los candidatos. No incluye métricas, I/O ni pérdidas de concurrencia.
3. Escalar candidatos a tamaños adicionales; aumentar hasta 1000 reglas solo si el perfil de ejecución y presupuesto lo justifican.
4. Finalistas: 30 semillas reservadas, tamaños y condiciones no vistas, ablaciones y comparación entre planificadores.

Comenzar con dos trabajadores en el MacBook Air M2 de 16 GB. Medir memoria pico, throughput, temperatura indirectamente mediante degradación sostenida del rendimiento, y coste del matching/medición. Aumentar a cuatro únicamente si el benchmark lo justifica. Definir límite de RAM basado en medidas; no asumir una tasa de ejecución ni contratar nube antes de tener perfil real.

### 5.4 Análisis y decisión

H1: ventana preliminar de al menos cuatro radios útiles y estabilidad de pendiente entre tamaños (tolerancia exploratoria 20%). Cuatro puntos no bastan por sí mismos para inferir una dimensión; evaluar rango logarítmico, residuos, saturación e incertidumbre. H2: ajustar alternativas balística/difusiva/saturada en datos reservados. H0: comparar perfiles descriptivos con controles, sin umbral universal arbitrario.

Reportar tamaños de efecto, intervalos por corridas/semillas independientes (no tratar nodos correlacionados como réplicas), sensibilidad a ventanas, distribuciones y exclusiones. Definir umbrales tras calibración y congelarlos antes de la prueba final. Si se hacen afirmaciones inferenciales múltiples, controlar el error por búsqueda múltiple o reservar inferencia a un conjunto confirmatorio. Diferenciar `supported`, `not_supported`, `inconclusive`, `resource_censored` y `invalid_run`. Registrar también reglas sin matches y estados absorbentes.

## 6. Arquitectura de software

Python primero; NumPy, SciPy, NetworkX para el motor de referencia, pytest, matplotlib, argparse, YAML/JSON. Fijar versiones en lockfile; Python 3.11+ como base propuesta. No usar microservicios, Kubernetes ni AWS inicialmente. Evaluar igraph, extensiones compiladas o Go solo tras perfilado. Separar instrumentos de medición del motor y el LLM del evaluador.

```text
emergent-universe/
  README.md
  PLAN.md
  pyproject.toml
  configs/
    rules/
    experiments/
    seeds/
  src/e0/
    graph.py
    rules.py
    matcher.py
    engine/
      reference.py
      incremental.py
    scheduler/
      base.py
      random.py
      coupled.py
      batch.py
    causal.py
    metrics/
      dynamics.py
      geometry.py
      propagation.py
      motifs.py
    search/
    storage.py
    cli.py
  tests/
    unit/
    properties/
    differential/
    controls/
  notebooks/
  experiments/
  results/             # datos locales ignorados por Git
  docs/
    adr/
    hypotheses/
    references.md
    lab-notebook.md
```

### 6.1 DSL de reglas

```yaml
id: subdivide_edge
lhs:
  nodes: [a, b]
  edges: [[a, b]]
rhs:
  nodes: [a, b, c]
  edges: [[a, c], [c, b]]
preserve: [a, b]
new: [c]
delete: []
```

La extensión E0-B admite estados binarios, predicados de lectura y modificaciones explícitas. Los nodos creados deben tener estado inicial definido por la regla o por un valor por defecto declarado. Validar referencias, consistencia de preserve/new/delete, conectividad del LHS, lazos, duplicados, límites y política de aristas externas. El validador del DSL no garantiza que exista un match en un grafo concreto.

Canonicalización exacta inicial: para `k ≤ 5` variables totales, enumerar hasta `k! ≤ 120` permutaciones, normalizar aristas no dirigidas y seleccionar representación lexicográfica mínima del contrato completo (LHS/RHS, estados, correspondencias, guards, tasas si forman parte de la regla). Hash criptográfico versionado para deduplicación. Mantener aparte ID humano y metadatos. No confundir equivalencia sintáctica por renombrado con equivalencia dinámica. Contabilizar automorfismos de matching conforme a la política de tasas.

### 6.2 CLI objetivo

```bash
python -m e0.cli validate configs/rules/subdivide.yaml
python -m e0.cli calibrate --config configs/calibration.yaml
python -m e0.cli run --config configs/experiments/baseline.yaml --seed 42
python -m e0.cli search --config configs/search.yaml
python -m e0.cli report --run-id RUN_ID
python -m e0.cli replay --run-id RUN_ID
```

### 6.3 Reproducibilidad y datos

Cada corrida guarda `manifest.json`, `events.jsonl`, snapshots, métricas JSON/CSV y razón de terminación. El manifiesto incluye commit, versión y hash de regla, grafo inicial, configuración, semilla, algoritmo RNG/hash, política de matching, scheduler/tasas, límites, entorno y versión de métricas. Para experimentos pareados guardar IDs de ramas, intervención y mecanismo de correspondencia.

Usar serialización canónica, orden explícito de iteración, RNG versionado y trazas de decisiones. Exigir replay exacto de eventos y estados discretos en un entorno fijado; para métricas de punto flotante entre plataformas declarar tolerancias. No prometer igualdad bit a bit universal. Introducir SQLite/Parquet cuando el volumen de datos lo justifique. El layout visual nunca alimenta reglas ni métricas.

## 7. IA y descubrimiento automatizado

No iniciar con LLM que genere y ejecute código arbitrario. Primero gramática, motor de referencia y evaluador calibrado; después automatizar búsqueda.

1. Enumerar reglas pequeñas por familias conservativa/generativa; añadir destructivas en su etapa.
2. Canonicalizar y deduplicar; identificar reglas triviales o sin matches sin ocultar esos resultados.
3. Ejecutar pilotos con presupuesto fijo y registrar estados, límites y causas de descarte.
4. Mantener un frente de Pareto de métricas relevantes (geometría, propagación, robustez, coste y complejidad de regla). H0 aporta información descriptiva, no veto automático.
5. Introducir mutación, recombinación y búsqueda evolutiva. Comparar contra enumeración y búsqueda aleatoria con igual número de evaluaciones y, adicionalmente, coste computacional registrado.
6. Incorporar IA generativa como proponente de reglas en DSL, sugerencias de ablaciones, contraejemplos y síntesis de resultados. Registrar modelo, versión, prompt, respuesta y reglas generadas. No otorgarle autoridad para modificar evaluadores ni acceder a semillas/datos de prueba reservados.
7. Congelar candidatos y métricas antes de validación final. Publicar resultados negativos e inconclusos.

Evitar ajustar el evaluador para que una propuesta del LLM apruebe; una revisión metodológica exige nueva versión y nueva validación reservada. No ejecutar código generado sin revisión, ni incluir credenciales en prompts. Registrar coste de API cuando se use; el MVP no depende de una API.

## 8. Hoja de ruta por hitos (sin fechas límite)

| Hito | Alcance | Definition of Done |
|---|---|---|
| M0 | Fundamentos, repositorio y ADR | Axiomas explícitos, semántica, métricas y controles definidos; decisiones pendientes registradas |
| M1 | DSL y motor de referencia E0-A | Tests de reglas válidas/inválidas, invariancia ante renombrado, aristas externas, automorfismos, familias y replay discreto |
| M2 | Calibración geométrica H1 | Instrumentos distinguen controles en ventanas adecuadas; casos insuficientes se marcan inconclusos |
| M3 | Dinámica elemental H0 | Catálogo reproducible en régimen acotado (`ReferenceEngine`: `N ≤ 128`, `≤ 1 000` eventos) de estados fijos, ciclos, crecimiento, fragmentación y candidatos organizados; controles aleatorios |
| M4 | Optimización y pruebas diferenciales | Perfil documentado; si se requiere backend incremental, equivalencia con referencia en casos aleatorios y adversariales. Si no se requiere, decisión documentada |
| M5 | E0-B, causalidad y H2 | Estado binario opcional, scheduler acoplado, controles nulo/aislado sin divergencia, frentes conocidos diferenciados y comparación básica entre planificadores |
| M6 | Exploración sistemática H1/H2 | CLI batch, catálogo de reglas/manifest, métricas congelables y baseline aleatorio reproducible |
| M7 | Búsqueda evolutiva | Comparación con baseline bajo presupuesto equivalente, ablaciones y frente de Pareto |
| M8 | IA generativa | Propuestas DSL auditables y comparación bajo presupuesto común; opcional para cerrar MVP científico |
| M9 | Validación reservada | Informe con tamaños, semillas, condiciones nuevas, incertidumbres, fallos y limitaciones; replay de finalistas |

M4 no es un requisito de rendimiento artificial: basta el perfil si el motor de referencia resulta suficiente. M8 es una ampliación, no dependencia de la validación. Se puede validar un lote sin IA antes de M8, reservando otro conjunto independiente para experimentos posteriores. El MVP queda cerrado al cumplir M0–M7 y M9 en el alcance disponible, con M8 explícitamente opcional.

## 9. Backlog y definición de terminado

### P0 — imprescindible

- [ ] Crear repo, lockfile, bitácora, ADR-001 y manifiesto de axiomas.
- [ ] Implementar grafo, DSL, canonicalizador, matcher exhaustivo y motor de referencia.
- [ ] Verificar conservación de aristas externas, dangling, reglas destructivas válidas y renombrado.
- [ ] Calibrar geometría antes de optimizar el motor.
- [ ] Instrumentar H0 y clasificar dinámicas sin filtrar prematuramente candidatos H1/H2.
- [ ] Perfilar y, si procede, implementar matching incremental con pruebas diferenciales.
- [ ] Implementar estado binario opcional y scheduler desacoplado/acoplado para H2.
- [ ] Probar DAG y controles nulo/aislado a horizonte común, además de frentes conocidos.
- [ ] Ejecutar búsquedas controladas, registrar todos los resultados y comparar con baseline.
- [ ] Validar con conjuntos reservados y elaborar informe reproducible.

### P1 — ampliaciones

- [ ] IA generativa como proponente; búsqueda evolutiva avanzada.
- [ ] Rastreo avanzado de motivos persistentes H3.
- [ ] Planificadores adicionales, observadores internos y dispersión.
- [ ] Exploración destructiva y reglas que permiten unir componentes bajo axiomas explícitos.
- [ ] Backend Go, hipergrafos, SQLite/Parquet si existe justificación técnica.
- [ ] Curvatura discreta y expansión H4/H5.
- [ ] Revisión por especialista en física matemática antes de atribuir significado físico a los resultados.

**Éxito del MVP:** otra persona puede clonar el repo, reproducir una corrida desde su manifiesto, verificar controles y entender por qué una regla fue seleccionada, descartada o considerada inconclusa. No se exige descubrir una ley nueva.

## 10. Ruta científica a largo plazo

Solo si aparecen candidatos robustos: derivar límites continuos, estudiar simetrías, conservación, causalidad y dinámica efectiva. Comparar con relatividad especial únicamente después de establecer observadores y conos causales adecuados; comparar con Einstein únicamente cuando exista una dinámica gravitacional cuantitativa. Explorar configuraciones análogas a Alcubierre después de esas etapas, no antes.

Una dimensión espacial adicional es una hipótesis opcional futura. El modelo clásico no establece gravedad cuántica ni permite inferir que la manipulación de relaciones sea físicamente accesible o posibilite comunicación superlumínica. Toda predicción física requiere contraste independiente con el universo observado.

## 11. Referencias de partida

Referencias heredadas de la v0.2; no se presentan como validación del modelo E0.

- Konopka, Markopoulou y Severini (2008). *Quantum Graphity: a model of emergent locality*. https://arxiv.org/abs/0801.0861 — modelo relacional cuántico; E0 no lo reproduce en su MVP clásico.
- Wolfram Physics Project. https://www.wolframphysics.org/ — programa especulativo de reescritura de hipergrafos, relatividad e invariancia causal.
- Wolfram Institute — Hypergraph Rewriting Engine. Referencia de implementación para comparación posterior.
- Jacobson (1995). *Thermodynamics of Spacetime: The Einstein Equation of State*. https://arxiv.org/abs/gr-qc/9504004 — derivación termodinámica bajo hipótesis específicas.
- Ambjørn, Jurkiewicz y Loll (2004). *Emergence of a 4D World from Causal Quantum Gravity*. https://arxiv.org/abs/hep-th/0404156 — emergencia macroscópica en un modelo con restricciones geométricas y causales previas.

## 12. Primera decisión al iniciar

Crear `emergent-universe`, guardar este documento como `PLAN.md` y redactar `docs/adr/ADR-001.md`. Fijar representación, semántica estilo DPO, multiplicidad de matches, tratamiento de aristas externas y límites. Separar ADR posteriores del scheduler/acoplamiento, causalidad, instrumentos y política de evaluación.

Primer experimento de código (independiente del motor de reescritura): calibrar `B(r)` y `ds` en cadena, retículas periódicas 2D/3D y grafo aleatorio. Después, implementar una regla conservativa y una generativa en el motor de referencia, probar renombrado, replay y conservación de contexto. No comenzar por el matcher incremental ni por el LLM.

### Registro de cambios v0.2 → v0.3.1

| Cambio | Justificación |
|---|---|
| H0 exploratoria | Clasificar dinámica no trivial sin convertir complejidad en requisito universal |
| E0-A / E0-B | Separar perturbación estructural de señal local; adelantar estados a H2 |
| Condiciones iniciales ampliadas | Detectar sesgo geométrico y usar componentes aislados como controles |
| Familias de reglas | Hacer explícita la asimetría de creación/eliminación |
| Scheduler desacoplado y relojes acoplados | Evitar divergencias por RNG global y confundir contador con tiempo físico |
| IDs deterministas por linaje (v0.3.1) | Evitar que un contador global de nodos rompa el acoplamiento en regiones aisladas |
| Dos motores, techo de `ReferenceEngine` y perfilado (v0.3.1) | Validar semántica antes de optimizar y acotar VF2 global a `N ≤ 128`, `≤ 1 000` eventos en M1/M3 |
| H2 refinada | Distinguir causalidad impuesta, frente típico, isotropía relacional e invariancia relativista |
| Calibración y presupuesto escalonado | Evitar resultados espurios por saturación o límites de recursos |
| Hitos reorganizados | Obtener evidencia temprana y hacer IA/optimización dependientes de necesidad real |

**Alcance de esta revisión:** integración documental y diseño conceptual; no se han implementado ni ejecutado simulaciones, demostrado propiedades del scheduler, medido rendimiento ni verificado las referencias bibliográficas de forma independiente. Los límites, tamaños y criterios numéricos son propuestas iniciales sujetas a calibración.