https://docs.gitlab.com/ee/ci/yaml/

<!-- TODO FAQ? Tips and Tricks? explicando que sucede cuando una herramienta crashea pj -->
Hay Jobs que se organizan en Hooks.

Los Jobs tienen tipo (cada una de las herramientas soportadas o pueden ser de tipo Script que es personalizado).
Se pueden ejecutar los Jobs por separado, los flows y los hooks.

* **Job**: a single task.
* **Flow**: una agrupación de jobs.
* **Hook**: un evento de git dónde se ejecutan uno o varios flows o jobs (se pueden ejecutar jobs directamente???).

De esta forma en los eventos de git (pre-commit, pj) se puede ejecutar un flow y en la pipeline el mismo flow con algun cambio en la configuración u otro flow. Por ejemplo, lanzar el pre-commit con fast execution y en la pipeline con full execution. O se puede ejecutar en pre-commit un flow y en la pipeline otro flow (si las variaciones son más significativas).

```yaml
flows:
    options:
        execution: full
        processes: 2
        fail-fast: true # serviría para hacerlo fallar en cuanto fallara la primera herramienta. Por defecto false.
        ignoreErrorsOnExit: false # Por defecto false. Incompatible con fail-fast

    precommit:
        options:
            execution: full
            processes: 2
            fail-fast: true # serviría para hacerlo fallar en cuanto fallara la primera herramienta. Por defecto false.
            ignoreErrorsOnExit: false # Por defecto false. Incompatible con fail-fast
        jobs:
        - phpcbf_src
        - phpcs_src
        - phpmd_app
        - phpmd_src

    pipeline: # se permiten hooks que no sean eventos de git hook? podría ser que si, pj en precommit tira la estrategi rapida y en pipeline la full
        - phpcs_src
        - custom

hooks:
    pre-commit: [precommit, pipeline]
    pre-push: [push]

jobs:
    phpcs_src:
        type: phpcs
        executablePath: tools/php71/phpcs
        paths: ['./']
        standard: './qa/psr12-ruleset.xml' # predefined rules: Squiz, PSR12, Generic, PEAR
        ignore: [ vendor, tools]
        error-severity: 1
        warning-severity: 6
        otherArguments: '--report=summary --parallel=2'

    phpmdSrc: # Los nombres de los jobs en snake_case, camelCase, StudlyCase..
        type: phpmd
        executablePath: tools/php71/phpmd
        paths: ['./src/']
        rules: './qa/phpmd-ruleset.xml'  # predefined rules cleancode,codesize,controversial,design,naming,unusedcode
        exclude: [vendor] 

    custom:
        type: custom
        command: node --version

```

El tipo de los jobs sirve para 2 cosas:
1. No hace falta poner el comando que se ejecuta en las jobs no custom (herramientas soportadas). La app montará el comando por debajo.
2. Hay etiquetas comunes pero lo importante es que habrá keys únicas para cada tipo de job. El job *custom* solo tiene dos etiquetas (*type* y *command*).


# Console Commands
* flow
* job
* conf:init
* conf:check: comprueba el fichero de configuración.    Además, muestra el fichero de configuración, es decir, la definición de los jobs y los flows.
* hook: establece todos los hooks configurados o el pasdo como parámetro.

Formas de ejecutar GitHooks:
```bash
githooks flow miPreCommit [full] [--processes=2] [--fail-fast] [--ignoreErrorsOnExit]

githooks job phpcs_src [full] [--ignoreErrorsOnExit] [--otherArguments=-s] [--executablePath=tools/phpcs] [--paths=src]
```

Mas o menos comparten opciones salvo por las que no tienen sentido en cada uno de los casos:
* **hook**: otherArguments, executablePath. Solo tiene sentido las opciones generales.
* **job**: processes, fail-fast.

## Job y Flow
La diferencia es que uno tira un conjunto de herramientas mientras que job tira una única herramienta.

### Job
```bash
githooks job phpcs_src [full/fast] [--ignoreErrorsOnExit] [--otherArguments] [--executablePath] [--paths]

# tools/phpcs ./ --standard=PSR12 -s

# phpcs Ok 3segs
```

```bash
githooks flow precommit [full/fast] [--processes=2][--fail-fast][--ignoreErrorsOnExit] [--fail-fast]
# Precommit
#     execution: fast
#     processes: 2
#     fail-fast: true
#     ignoreErrorsOnExit: false

# phpcbf_src OK 
# phpcs_src OK
# phpmd_app OK
# phpmd_src OK

# Total Run: 10 seconds
```
*fail-fast* e *ignoreErrorsOnExit* quizás no puedan estar activadas a la vez. Al menos *ignoreErrorsOnExit* a nivel de flow, si a nivel de job ya que ese job no haría fallar el flow pero otro puede que si.

# `hooks`
`hooks` sustituye a `hook` ya que no cuesta nada copiar todos los hooks de una tacada.

```bash
# Establece todos los hooks configurados
githooks hooks
```

esto ejecuta:
```bash
githooks flow $myFlow
```
Dónde $myFlow está definido en la sección hooks. Por ejemplo:

```yaml
hooks:
    pre-commit: myPrecommit
    pre-push: myPrepush
```

En este caso para el evento `pre-commit` se ejecutará `githooks flow myPrecommit` y para `pre-push` `githooks flow myPrepush`. También podrías ejecutar un script personalizado:

```yaml
hooks:
    pre-commit: myCustomScript.php
```
php myCustomScript.php