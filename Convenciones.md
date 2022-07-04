- Los tests tienen que tener comentarios explicando qué condiciones están
  evaluando de la entrada.
- Todos los archivos de texto deben de estar en encoding UTF-8, con fin de
  línea estilo UNIX (`\n` o `LF`, nunca `\r\n` o `CRLF`).
- Debes correr el linter antes de mandar un PR para asegurarnos que el estilo
  sea consistente y fácil de leer. Para correrlo localmente puedes ejecutar:

  ```shell
  ./utils/lint fix --all
  ```