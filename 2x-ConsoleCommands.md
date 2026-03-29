GitHooks is based on [Laravel Zero Framework](https://laravel-zero.com/docs/introduction) which is a micro-framework for console applications. So the way to launch commands in GitHooks is like [Laravel's Artisan commands](https://laravel.com/docs/8.x/artisan). You can run `githooks list` to see all available commands.

- [1. Conf](#1-conf)
  - [1.1. `githooks conf:init`](#11-githooks-confinit)
  - [1.2. `githooks conf:check`](#12-githooks-confcheck)
- [2. Hook](#2-hook)
  - [2.1. `githooks hook [$hook=pre-commit] [$script]`](#21-githooks-hook-hookpre-commit-script)
  - [2.2. Set Your Own Script](#22-set-your-own-script)
  - [2.3. `githooks hook:clean [$hook=pre-commit]`](#23-githooks-hookclean-hookpre-commit)
- [3. Tool](#3-tool)
  - [3.1. `githooks tool $tool`](#31-githooks-tool-tool)
    - [3.1.1. Arguments and Options](#311-arguments-and-options)
# 1. Conf
## 1.1. `githooks conf:init`
Creates the configuration file (`githooks.php`) in the root of the project path. You can move it to the *qa* directory. GitHooks searches for the configuration file in this order: `./githooks.php`, `./qa/githooks.php`, `./githooks.yml`, `./qa/githooks.yml` (first match wins). Both PHP and YAML formats are supported.

## 1.2. `githooks conf:check`
Check if the configuration file is in root or qa path. Also check the file format. As the tools can have many options, although the command indicates that the format is correct, there may be errors. Despite this, it can help you correct some errors.

From 2.5.0 or higher, also, shows a summary of options and tools settings.

From 2.8.0, also shows the path of the configuration file being checked. The `-c` or `--config` option allows specifying a custom configuration file path:
```bash
githooks conf:check -c path/to/githooks.php
```

<img src="https://i.ibb.co/mJcxbzD/Conf-check.png" alt="Conf:check">

# 2. Hook
## 2.1. `githooks hook [$hook=pre-commit] [$script]`
Enable the execution of GitHooks in the precommit hook. Basically, copies the `hooks/default.php` script into the `.git/hooks` directory and rename it as `pre-commit`.

The `hook` command has two optional arguments:
1. Hook (default *pre-commit*): the git hook where we want GitHooks or another script to run.
2. CustomScript: your own script.

This way you can run any script when any git event occurs.

## 2.2. Set Your Own Script
This command copies the `hooks/default.php`. The content of this file is:
```php
#!/bin/php
<?php

$backFiles = shell_exec('git diff --cached --name-only --diff-filter=ACM | grep ".php$\\|^composer.json$\\|^composer.lock$"');

if (!empty($backFiles)) {
    passthru('php vendor/bin/githooks tool all', $exit);

    exit($exit);
}
```

If, for example, you wanted to run phpunit after GitHooks you could create `CustomPrecommit.php`:
```php
#!/bin/php
<?php

$backFiles = shell_exec('git diff --cached --name-only --diff-filter=ACM | grep ".php$\\|^composer.json$\\|^composer.lock$"');

if (!empty($backFiles)) {
    passthru('php vendor/bin/githooks tool all', $gitHooksExit);

    if (0 !== $gitHooksExit) {
        exit(1);
    }

    passthru('vendor/bin/phpunit tests/Unit/MyClassTest.php ', $phpunitExit);

    if (0 !== $phpunitExit) {
        echo "\n❌ \e[41m\e[30mSome tests failed\033[0m\n";
        exit(1);
    }
}
```
Or something like this. Now I set like pre-commit with the command: `githooks hook pre-commit MyCustomPrecommit.php`.

To ensure that it is configured automatically, you can configure the command in the `post-update-cmd` and `post-install-cmd` events of the `composer.json` file (`scripts` section):

```json
"scripts": {
    "post-update-cmd": [
      "Wtyd\\GitHooks\\Utils\\ComposerUpdater::php72orMinorUpdate",
      "vendor/bin/githooks hook pre-commit MyCustomPrecommit.php"
    ],
    "post-install-cmd": [
      "vendor/bin/githooks hook pre-commit MyCustomPrecommit.php"
    ]
}
```


## 2.3. `githooks hook:clean [$hook=pre-commit]`
Deletes the hook passed as argument (default pre-commit).

# 3. Tool
## 3.1. `githooks tool $tool`
Runs each tool separately in the way it is configured in `githooks.php`:
```bash
githooks tool security-checker
githooks tool parallel-lint
githooks tool phpcpd
githooks tool phpcs
githooks tool phpcbf
githooks tool phpmd
githooks tool phpstan
githooks tool phpunit
githooks tool psalm
githooks tool script
```
If the `script` tool has a `name` attribute configured (e.g. `php-cs-fixer`), use that name instead:
```bash
githooks tool php-cs-fixer
```

This way GitHooks prints the command for run the tool under the hood and then runs it:
<p>
    <img src="https://i.ibb.co/tXPb9Sn/phpmd.png" alt="Imagen de una herramienta" height="225">
</p>

Is posible run all the tools setted in `githooks.php` at same time:

```bash
githooks tool all
```

### 3.1.1. Arguments and Options
This command accepts a positional argument and several options to override the values in the configuration file.

**Positional argument:**
```
execution                                  Override the execution mode of githooks.php. Values: "fast" and "full"
```

For example: `githooks tool all fast` or `githooks tool phpcs fast`.

> **Note:** The CLI execution argument overrides both the global Options and any per-tool execution settings for that run.

**Options:**
```
--ignoreErrorsOnExit[=IGNOREERRORSONEXIT]  Avoids exit error even if the tool finds some trouble. When tool is 'all' applies for all tools
--failFast[=FAILFAST]                      Stop all remaining tools when this tool fails. When tool is 'all' applies for all tools
--otherArguments[=OTHERARGUMENTS]           Other tool options not supported by GitHooks
--executablePath[=EXECUTABLEPATH]           Path to executable
--paths[=PATHS]                            Paths or files against the tool will be executed
--processes[=PROCESSES]                    Number of parallel processes in which the tools will be executed
-c, --config[=CONFIG]                      Path to configuration file
```
