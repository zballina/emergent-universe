# Pruebas — desde M1

No hay pruebas del simulador en M0, porque todavía no existe implementación.
Ubicación prevista de las suites:

- `unit/`: validación DSL, grafo y aplicación atómica de reescrituras en M1.
- `properties/`: renombrado, contexto externo, dangling, multiplicidad y replay M1.
- `differential/`: equivalencia referencia/incremental si M4 requiere ese backend.
- `controls/`: calibración H1 M2, H0 M3 y perturbaciones nula/aislada H2 M5.

Mantener fixtures y datos de prueba fuera de `src/e0/`. Al añadir pruebas, ejecutar
`uv run --locked pytest` o la suite afectada. No convertir controles estadísticos
en aserciones de dimensión independientes del tamaño y la ventana.
