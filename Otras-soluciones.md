- Agrega tu solución en `solutions/[sol].[lang]`, así como en
  `tests/tests.json`, con el veredicto o puntaje esperado.
- Para soluciones parciales en lugar de `verdict` debes agregar `score_range`
  con el rango de puntos (entre 0 y 1) que esperas para esa solución. Si es
  un score definido, pon el mismo score en las dos posiciones.
- En este `tests.json` tenemos dos soluciones que esperamos sean aceptadas, y una
  que esperamos obtenga 20 puntos.
  ```json
  {
    "solutions": [
      {
        "filename": "../solutions/solution.[lang]",
        "verdict": "AC"
      },
      {
        "filename": "../solutions/solution2.py",
        "verdict": "AC"
      },
      {
        "filename": "../solutions/partial.cpp",
        "score_range": [0.2, 0.2]
      }
    ],
    "inputs": {
      "filename": "test-validator.py"
    },
    "max_score": 100
  }
  ```