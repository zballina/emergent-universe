# Contratos de medición y controles — M0

Estado: especificación documental, sin instrumentos implementados. Fuente:
secciones 4–5 del plan. Los parámetros por calibrar figuran en D5/D8 del
[registro de decisiones](../open-decisions.md).

## H0: dinámica descriptiva, M3

Medir fracción de nodos/aristas modificados por ventana, diversidad y frecuencia
de motivos, autocorrelación, recurrencia, actividad y persistencia de componentes.
Declarar ventanas y normalización por tamaño/actividad. Detectar recurrencia con
isomorfismo exacto en grafos pequeños; hashes son filtros.

Clasificar estados fijos, ciclos, crecimiento, fragmentación, aparente aleatoriedad,
organización persistente o inconcluso. Conservar perfiles sin escalar universal
de complejidad. Contrastar estático, periódico, recableado con grado similar y
crecimiento simple. Ninguna clase excluye estudiar H1/H2.

## H1: geometría, M2

- `d(i,j)`: camino mínimo en saltos. Pares desconectados se registran aparte,
  sin promediar infinito como distancia finita. Registrar componentes, fracción
  gigante, tamaños por componente y fracción de pares desconectados.
- `B_i(r)`: cantidad de nodos a distancia <=r del centro, incluido el centro.
  Estimar dimensión por pendiente de `log B(r)` contra `log r`, r>0. Muestrear
  centros, excluir escalas microscópicas y saturación. Comparar crecimiento
  polinómico/exponencial, residuos y sensibilidad a ventanas.
- `ds(t) = -2 d(log P_ret(t))/d(log t)`: retorno de caminatas perezosas con
  `p_stay=0.5` en snapshots congelados. Declarar walkers, centros, horizonte,
  derivada/ventana, error Monte Carlo, transitorio y meseta estacionaria excluidos.
  El manejo de aislados y retornos cero debe quedar fijado en D5 antes de medir.

Comparar geometría inicial/final y familias iniciales distintas. No asumir igualdad
de dimensiones volumétrica, espectral y física. Exigir preliminarmente cuatro
radios útiles y estabilidad entre tamaños con tolerancia exploratoria del 20%;
evaluar además rango logarítmico, residuos e incertidumbre. Estos valores se
calibrarán y congelarán, no constituyen una prueba suficiente. Dimensión 3 no es
condición de éxito inicial.

## H2: propagación, M5

Registrar intervención E0-A (cambio mínimo de aristas con controles de grado y
conectividad) o E0-B (cambio de un bit), conjuntos de diferencias, primeras
llegadas, linaje y DAG de influencia. Distancias del grafo inicial sobre nodos
persistentes y de snapshots dinámicos son observables distintos.

Evaluar ramas acopladas al mismo horizonte local/modelado. Reportar profundidad
causal, tiempo estocástico y eventos por separado. Ajustar `r(t) ∝ t^α`, contrastar
α≈1, α≈1/2 y saturación con incertidumbre y datos reservados. Usar cuantiles de
llegada y fracción alcanzada por capa; comparar distribuciones por capas, centros
y motivos como aproximación relacional de isotropía.

Separar el alcance causal de la regla del frente emergente. Atajos topológicos
no demuestran transporte superlumínico. No convertir a km/s ni inferir `c` o
invariancia de Lorentz. Una señal explícita que no modifica el grafo es calibración.

## Matriz de controles

| Control | Observación esperada / error que detecta | Etapa |
|---|---|---|
| Cadena y anillo | Dimensión efectiva 1 fuera de bordes/saturación | M2 |
| Retículas periódicas 2D/3D | Dimensión efectiva 2/3 con ventana suficiente y tamaños L^d | M2 |
| Erdős–Rényi disperso | Posible crecimiento no polinómico y componentes; no forzar dimensión | M2 |
| Watts–Strogatz | Atajos y transición entre escalas | M2 |
| Retícula inicial con topología preservada | Distinguir geometría heredada de emergencia | M2/M6 |
| Grafo estático | Ausencia de dinámica topológica | M3 |
| Regla periódica y crecimiento simple | No confundir ciclo o crecimiento con complejidad | M3 |
| Subdivisión de arista | Aumento métrico impuesto por construcción | M1/M3 |
| Cierre de triángulo | Acortamiento impuesto; rechazar si ya existe la arista nueva | M1/M3 |
| Recableado aleatorio | Comparar organización con grado/densidad/presupuesto similares | M3 |
| Nodos aislados y componentes separados | Inmovilidad sin match y ausencia de fusión por LHS conectado | M1/M3 |
| Perturbación nula | Diferencias cero y replay discreto verificable | M5 |
| Perturbación en componente aislado | Proyección no perturbada idéntica al mismo horizonte aunque haya eventos extra | M5 |
| Señal explícita vecinal síncrona | Propagación balística conocida; no descubrimiento | M5 |
| Caminata/difusión y señal bloqueada | Distinguir difusión y ausencia de propagación | M5 |
| Variación de scheduler/tasas | Separar cambio de unidades de cambio de régimen | M5/M9 |

Controles deben tener complejidad, densidad y presupuesto comparables o declarar
la diferencia. No exigir reconocimiento a cualquier tamaño; las ventanas
insuficientes son inconclusas. No abortar por desconexión salvo que el protocolo
exija conectividad o impida medir la hipótesis; conservar resultado y motivo.

## Salidas y límites de interpretación

Guardar estimadores y distribuciones, ventanas, tamaño inicial/final, semillas,
versiones, incertidumbre entre corridas independientes, exclusiones, límites y
terminación. Las categorías científicas y terminaciones son distintas (ADR-005).
En pares censurados, usar solo ventana común válida o declarar censura.

H3 podrá explorar motivos y linaje después, sin confundir movimiento con layout.
H4/H5 no tienen evaluadores en M0 y requieren controles posteriores específicos.
