# Prerrequisitos

- [Saber hacer problemas para omegaUp.](https://github.com/omegaup/omegaup/wiki/C%C3%B3mo-escribir-problemas-para-omegaUp)
- Saber usar git, y conocimiento básico de Python y C++.

El propósito es usar git para coordinar el trabajo, así como pruebas automáticas
que revisen que los problemas tienen entradas válidas y que las
soluciones de prueba saquen los puntos esperados.

La descripción del formato de estos archivos y la organización de las carpetas está en
[este documento](https://docs.google.com/document/d/1OKOIdPMv3BasGZXqVmtVBWVIATrPfyPUbK8qXjXPwGU/edit).
Te recomendamos leerlo **después** de leer la wiki.

También, no olvides leer la sección de [convenciones](Convenciones).

# Inicialización de un nuevo repositorio

1. Crea un nuevo repositorio de git.
2. Inicializa un [submódulo de git](https://git-scm.com/book/en/v2/Git-Tools-Submodules) en tu repositorio conteniendo
este repositorio ([`omegaUp-deploy`](https://github.com/omegaup/omegaUp-deploy)) bajo una carpeta llamada `utils`.
```shell
  git submodule add https://github.com/omegaup/omegaUp-deploy.git utils
```
3. Copia la carpeta de `.github` del [repositorio de ejemplo](https://github.com/omegaup/ofmi-archive) (particularmente los contenidos de `.github/workflows`), y crea
los siguientes [secretos](https://docs.github.com/en/actions/security-guides/encrypted-secrets) en tu repositorio:
  * `OMEGAUP_API_TOKEN`: Pon aquí tu [token para la API de omegaUp](https://github.com/omegaup/omegaup/blob/main/frontend/server/src/Controllers/README.md#apiusercreateapitoken).
  * `SLACK_WEBHOOK_URL`: Opcionalmente, pon aquí un [webhook url](https://api.slack.com/messaging/webhooks) para recibir notificaciones en Slack sobre tu flujo.
4. Crea un archivo `problems.json` en la raíz del proyecto con una lista de problemas vacía.
   Este es el punto de entrada de los scripts.
   [Puedes ver un ejemplo del formato en el repositorio de ejemplo.](https://github.com/omegaup/ofmi-archive/blob/main/problems.json).
5. Agrega un archivo [`.lint.config.json`](https://github.com/omegaup/ofmi-archive/blob/main/.lint.config.json) en la raíz del proyecto. Si tu proyecto utiliza Python, probablemente te interese también un [`.pylintrc`](https://github.com/omegaup/ofmi-archive/blob/main/.pylintrc).

Si todo está funcionando correctamente, debería haber corrido el flujo de `build-test-deploy` sin realizar nada, ya que la lista de problemas está vacía.

Ahora puedes avanzar a la siguiente sección, para crear un nuevo problema.

# Cómo correr los tests localmente

Cambiar el directorio a la raíz del proyecto.

Si no lo has hecho aún, la primera vez necesitas bajar el submódulo de utilidades para omegaUp:

```shell
git submodule init && git submodule update
```

Asegúrate de tener instalado lo siguiente:

- [Python 3](https://www.python.org/downloads/),
- [pipenv](https://github.com/pypa/pipenv) (`pip install pipenv`),
- **y** la versión más reciente de **[Docker](https://docs.docker.com/get-docker/)**.

Después, aún desde la raíz del proyecto, corre

```shell
./utils/lint fix --all
./utils/runtests.py --all --overwrite-outs
```
* `--all` especifica que quieres correr los tests de todos los problemas. Si no lo usas, se corren solamente tests de los problemas que se han modificado.
* `--overwrite-outs` especifica que ignore los archivos `.out` si ya existen: cuando los problemas ya tienen casos y solución oficial esto ayuda a que si cambiaron los casos o las soluciones, las salidas siempre sean acordes con la solución oficial.