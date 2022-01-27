- Agrega tu solución en `solutions/[sol].[lang]`, así como en
  `tests/tests.json`, con el veredicto o puntaje esperado.
  Para soluciones parciales en lugar de `verdict` debes agregar `score_range`
  con el rango de puntos (entre 0 y 1) que esperas para esa solución. Si es
  un score definido, pon el mismo score en las dos posiciones. Por ejemplo,
  si tienes una solución que esperas que obtenga 20 puntos, debes agregar:
  ```json
  "solutions": [
    {
      "filename": "../solutions/[partial].[lang]",
      "score_range": [0.2, 0.2]
    }
  ]
  ```