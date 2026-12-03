# Manifiesto de axiomas E0 — v1

Estado: base documental de M0, derivada de las secciones 2–3 del plan v0.3.1.
Una revisión debe conservar la versión anterior, explicar el cambio y declarar
qué experimentos dejan de ser comparables. No hay observaciones experimentales.

## Axiomas del modelo

| ID | Enunciado | Consecuencia que no cuenta como hallazgo |
|---|---|---|
| A1 | El estado es un grafo relacional simple, no dirigido, sin lazos. | La representación ya presupone relaciones discretas. |
| A2 | E0-A no tiene atributos físicos; E0-B permite un bit por nodo en M5. | Un nodo no es por definición una partícula física. |
| A3 | No hay coordenadas, métrica continua, fuerzas o geometría espacial preasignada. | Un layout no mide posición, movimiento ni isotropía física. |
| A4 | Las reglas son locales y universales; no consultan métricas globales, IDs absolutos o reloj de CPU. | Existe localidad relacional por construcción; la geometría macroscópica es lo que se investiga. |
| A5 | El LHS es conectado y tiene inicialmente 2–5 nodos; la unión de variables LHS/RHS tiene como máximo 5. | Componentes separados no se fusionan; nodos aislados no activan estas reglas. |
| A6 | Las familias conservativa, generativa y destructiva se distinguen explícitamente. | Sin eliminación, N no decrece; eso no demuestra expansión métrica. |

## Convenciones operacionales, no leyes físicas

- Distancia diagnóstica: camino mínimo en saltos; los pares desconectados se
  contabilizan por separado. No atribuir unidades físicas a los saltos.
- Semántica de aplicación: matching inyectivo no inducido y diferencias explícitas
  LHS/RHS con condición dangling; detalle en [ADR-001](adr/ADR-001.md).
- El scheduler es una decisión del simulador, separada de la regla y del grafo.
  Número de eventos, profundidad causal y tiempo estocástico son relojes distintos.
- Las identidades y hashes sirven al registro y acoplamiento, no son observables
  físicos. Renombrar nodos no debe modificar la ley de evolución.
- Las semillas iniciales, tasas y límites de recursos forman parte del protocolo;
  no son evidencia de universalidad ni de divergencia matemática.
- H0 describe dinámicas; H1/H2 son el núcleo del MVP. H3 es exploratoria y H4/H5
  quedan fuera del MVP inicial. Ninguna analogía confirma relatividad o gravedad.

## Evidencia que aún falta

La geometría, los regímenes de propagación, la robustez al scheduler y la posible
organización persistente requieren instrumentos calibrados y pruebas reservadas.
La invariancia ante renombrado, el replay de implementación y la independencia
causal son propiedades diferentes: deberán verificarse con controles separados.
