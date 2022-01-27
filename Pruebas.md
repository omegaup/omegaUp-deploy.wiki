- En este paso, escribimos pruebas que verifiquen los casos de prueba. Puedes
  escribir las pruebas en cualquier lenguaje aceptado por omegaUp.
  - En este repositorio usualmente utilizamos Python con
    [libomegaup](https://github.com/omegaup/libomegaup). Puedes revisar otros
    problemas de concursos pasados para ver cómo escribir las pruebas.
- Para problemas de C++, el evaluador debe checar que la entrada sea válida
  y que sigue _exactamente_ el formato descrito, cuidando en particular
  los espacios en blanco y saltos de línea.
- Las pruebas tienen que considerar los límites especiales que pueden
  existir para las distintas subtareas. Esto se logra dándole nombres de
  archivo a los casos conteniendo el identificador de su subtarea, para
  poder distinguir a qué subtarea pertenecen.
  [Aquí hay un ejemplo.](https://github.com/ComiteMexicanoDeInformatica/OMI-2018/tree/master/omi/Convertidor)
- Agrega el validador que creaste a `tests/tests.json`. Si tu validador se llama
  `test-validator.py`, el archivo se vería así:
  ```json
  {
    "inputs": {
      "filename": "test-validator.py"
    },
    "max_score": 100
  }
  ```
- Agrega casos _inválidos_ para asegurarte que tu validador está funcionando
  correctamente. Para hacer eso, crea la carpeta `tests/invalid-cases` y coloca
  casos que esperas que tu validador rechace. Es decir, agrega archivos `.in` y `.out`
  emparejados como los casos normales; el `.out` puede ser vacío.
  - Cada caso inválido debe tener un string asociado a él en un archivo `.expected-failure`,
    conteniendo la razón por la que esperamos que el validador rechace ese caso.
    En general, este string es el mensaje asociado a la función de aserción que esperamos
    que falle para ese caso.

## 3. Solución oficial

- La solución oficial debe guardarse en la ruta `solutions/solution.[lang]`.
  Cuando esté lista la solución oficial, se puede trabajar tanto en soluciones
  como en casos al mismo tiempo.
- Agrega la solucion a `tests/tests.json`, que ahora se vería algo así:
  ```json
  {
    "solutions": [
      {
        "filename": "../solutions/solution.[lang]",
        "verdict": "AC"
      }
    ],
    "inputs": {
      "filename": "test-validator.py"
    },
    "max_score": 100
  }
  ```
- Si la solución oficial se puede usar para autogenerar las salidas de los
  casos (los `.out`), puedes borrar todos los archivos `.out` del problema y
  después agregar un archivo llamado `.gitignore` en la raíz del problema con
  el contenido:
  ```
  **/*.out
  !tests/invalid-cases/*.out
  ```
  - No borres los `.out` asociados a los casos inválidos. Como son inválidos
    no podemos autogenerar esas salidas, ya que las soluciones no sabrían cómo
    manejarlos.