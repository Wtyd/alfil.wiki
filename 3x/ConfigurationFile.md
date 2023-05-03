The configuration file `githooks.yml` must be in root directory or in qa/ directory

```bash
./
  qa/
    githooks.yml # here or
  githooks.yml # here
  src/
  vendor/
```
- [1. Create Configuration File](#1-create-configuration-file)
- [2. Structure](#2-structure)
- [3. Flows](#3-flows)
- [4. Hooks](#4-hooks)
- [5. Jobs](#5-jobs)
  - [5.1. Quickly Guide](#51-quickly-guide)
  - [5.2. The Custom Type](#52-the-custom-type)
- [6. Check Configuration File](#6-check-configuration-file)
- [Keyword Reference](#keyword-reference)
  - [Jobs](#jobs)
    - [Common Keywords](#common-keywords)

# 1. Create Configuration File

Before first run you must create and set the configuration file. For this you must run the command `githooks conf:init`. It copies a `githooks.yml` file with some examples.

Once created you can move it to `qa/githookks.yml` or leave it in the project root.
# 2. Structure
This file have 3 diferent parts:
* **Flows**: a flow is a group of jobs that run together.
* **Hooks**: set which flow or job runs on which git hook.
* **Jobs**: a single task.

# 3. Flows
A flow is a group of jobs that will be executed with a certain configuration.

```yaml
flows:
    myPrecommit:
        options:
            fail-fast: true
        jobs:
        - phpcbf_src
        - phpcs_src
        - phpmd_app
        - phpmd_src
```
The jobs will be executed one by one and in order. Also, a flow has `options`. This `options` are stablished locally or globally for all flows. Local configuration override global configuration:

```yaml
flows:
    options:
      fail-fast: false
      processes: 2

    myPrecommit:
        options:
            fail-fast: true
        jobs:
        - phpcbf_src
        - phpcs_src
        - phpmd_app
        - phpmd_src

    myPrepush:
        jobs:
        - otherJob
```
Internally is like this:
```yaml
flows:
    myPrecommit:
        options:
            processes: 2
            fail-fast: true # override global option fail-fast 
        jobs:
        - phpcbf_src
        - phpcs_src
        - phpmd_app
        - phpmd_src

    myPrepush:
        options:
          processes: 2  # gets options from global configuration
          fail-fast: false
        jobs:
        - otherJob

```
In this case `myPrecommit` override `fail-fast` option but not `processes`.

# 4. Hooks
 In this section you tell the tool which flow we will execute when a Git event occurs. The supported events are [Client-Side Hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks)

```yaml
hooks:
    pre-commit: myPrecommitFlow
    pre-push: myPrepushFlow
```
You can also run a custom script:
```yaml
hooks:
    pre-commit: myCustomScript.php
```
<!-- TODO enlazar con el command hooks -->
Ver la sección de commands para más detalles.

When you run the `hooks` command it will set the hooks, ie which flow or script should be executed for each git event.

# 5. Jobs
Los jobs describen una tarea concreta.
```yaml
phpmdSrc: # Los nombres de los jobs en snake_case, camelCase, StudlyCase..
    type: phpmd
    executablePath: vendor/bin/phpmd
    paths: ['./src/']
    rules: './qa/phpmd-ruleset.xml'  # predefined rules cleancode,codesize,controversial,design,naming,unusedcode
    exclude: [vendor] 
```
Los jobs deben de tener un tipo. Los tipos permitidos son las herramientas soportadas (`phpmd`, `phpcs`, `phpcbf`, `phpcpd`, `parallel-lint`, `phpstan` y `security-checker`) o `custom` (para personalizar un script). Dependiendo del tipo soportará unas keys u otras. Ver la guía de keys (<!-- TODO enlazar con la guía -->)

## 5.1. Quickly Guide
Some options are common to all tools while others are specific to each tool. The common options are:

* **executablePath**: path to binary of the tool. If not exists, GitHooks will interpret that the binary is in the global path. <!-- TODO verificar lo del global path -->
* **otherArguments**: flags or arguments that are not covered in GitHooks. GitHooks supports a few arguments but obviously, every tool has many and it is not possible to support all of them.
* **paths**: the array of directories or files againts the tool will be runned. `security-checker` is the only tool that does not have this option.

Other options are specific to each tool. For example, for set a job type `phpcs` or `phpcbf`:
```yaml
codeLinter:
    type: phpcs
    executablePath: phpcs
    paths: [src, tests]
    ignore: [vendor]
    standard: 'PSR12'
    otherArguments: '--report=summary --parallel=2'
```

## 5.2. The Custom Type

This type of job is special. It makes GitHooks adaptable to any kind of circumstance:
* Allows running tools not supported by GitHooks.
* Allows you to run any script in bash, javascript or any language.

This way you can customize your hooks to the level you want and allows GitHooks to be the only tool needed to execute hooks in hybrid projects (php/javascript, for example).

```yaml
backend_tests:
    type: custom
    script: 'vendor/bin/phpunit --colors true --exclude-group quarantine'

lintFrontEnd:
    type: custom
    script: node pretier --
```
The custom type has just two keys:
* **script**. It is the command you want to execute.
* **ignoreErrorsOnExit**. Avoids error when the job found trouble.

# 6. Check Configuration File

To make sure that when you finish configuring the `githooks.yml`, all the options are valid, you can launch the command `githhooks conf:check`:
<!-- TODO imagen con warnings -->
<p>
    <img src="https://i.ibb.co/mJcxbzD/Conf-check.png" alt="Conf:check">
</p>

GitHooks will be able to run as long as it doesn't have any errors. Warnings allow GitHooks to run but all configured tools may not run or some may work unexpectedly.

# Keyword Reference
## Jobs

### Common Keywords
| Keyword            | Description                                                                                           | Examples                                                                                |
| ------------------ | ----------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| type               | String. The type depends on whether the job has some keys or others.                                  | `phpcs`, `phpcbf`, `phpmd`, `phpcpd`, <br>`parallel-lint`, `security-checker`, `custom` |
| executablePath     | String. Path to executable. For non-`custom` types, the global path is searched if it is not informed | phpcpd, 'vendor/bin/phpcs', 'path/to/phpmd'                                             |
| paths              | Array. Paths or files against the tool will be executed.                                              | [src], [src, './app/MiFile.php']                                                        |
| otherArguments     | String. Flags or arguments that are not covered in GitHooks.                                          | '--min-lines=5'                                                                         |
| ignoreErrorsOnExit | Boolean. The job ends with exit code 0 even if some problem is detected. Default `false`.             | true, false                                                                             |


| exclude            | Array. Paths or files to exclude.                                   | [vendor], [vendor, './app/MiFile.php']        |
y después las keys por tipo