GitHooks uses [Artisan](https://laravel.com/docs/8.x/artisan), the Laravel command-line interface under the hood. You can run `githooks list` to see all available commands.

- [Conf](#conf)
  - [`githooks conf:init`](#githooks-confinit)
  - [`githooks conf:check`](#githooks-confcheck)
- [Hook](#hook)
  - [`githooks hook [hook, script]`](#githooks-hook-hook-script)
  - [`githooks hook:clean [hook]`](#githooks-hookclean-hook)
- [Tool](#tool)
  - [`githooks tool:all`](#githooks-toolall)
# Conf
## `githooks conf:init`
Creates the configuration file (`githooks.yml`) in the root of the project path. You can move to the *qa* directory. GitHooks will search these two paths for the file githooks.yml.

## `githooks conf:check`
Check if `githooks.yml` is in root or qa path. Also check the file format. As the tools can have many options, although the command indicates that the format is correct, there may be errors. Despite this, it can help you correct some errors.

# Hook
## `githooks hook [hook, script]`
Enable the execution of GitHooks in the precommit hook. Basically, copy the `hooks/pre-commit.php` script into the `.git/hooks` directory and rename it as `pre-commit`.

The `hook` command has two optional arguments:
1. Hook (default *pre-commit*): the git hook where we want GitHooks or another script to run.
2. CustomScript: your own script.

This way you can run any script when any git event occurs.

## `githooks hook:clean [hook]`
Deletes the hook passed as argument (default pre-commit).

# Tool
## `githooks tool:all`
Runs all the tools setted in githooks.yml. You can also run each tool separately in the way it is configured in `githooks.yml`:
```bash
tool:check-security
tool:parallel-lint
tool:phpcpd
tool:phpcs
tool:phpmd
tool:phpstan
```
This way GitHooks prints the command for run the tool under the hood and then runs it:
<p>
    <img src="https://i.ibb.co/QQYNWZj/Git-Hooks-Tool.png" alt="Imagen de una herramienta">
</p>
