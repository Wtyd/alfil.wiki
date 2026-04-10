GitHooks is based on [Laravel Zero Framework](https://laravel-zero.com/docs/introduction) which is a micro-framework for console applications. You can run `githooks list` to see all available commands.

- [1. Conf](#1-conf)
  - [1.1. `conf:init`](#11-confinit)
  - [1.2. `conf:check`](#12-confcheck)
  - [1.3. `conf:migrate`](#13-confmigrate)
- [2. Hook](#2-hook)
  - [2.1. `hook`](#21-hook)
  - [2.2. `hook:clean`](#22-hookclean)
  - [2.3. `hook:run <event>`](#23-hookrun-event)
- [3. Flow](#3-flow)
- [4. Job](#4-job)
- [5. Cache](#5-cache)
- [6. Status and Info](#6-status-and-info)
  - [6.1. `status`](#61-status)
  - [6.2. `system:info`](#62-systeminfo)
- [7. Deprecated: Tool](#7-deprecated-tool)

All commands that read a configuration file accept `--config=path` to specify a custom path (absolute or relative).

# 1. Conf

## 1.1. `conf:init`

Creates the configuration file `githooks.php` in the root of the project. You can then move it to the `qa/` directory. GitHooks searches both paths for the configuration file.

### Interactive mode (default)

When run interactively, `conf:init` detects QA tools installed in `vendor/bin/` and guides you through the setup:

1. Shows detected tools and asks which to include.
2. Asks for source directories (comma-separated, default `src`).
3. Asks which hook events to configure (`pre-commit`, `pre-push`, both, or none).
4. Generates a tailored `githooks.php` with the selected tools, paths, and hooks.

```bash
githooks conf:init             # Interactive setup (detects tools in vendor/bin/)
```

### Non-interactive mode

With `--no-interaction` (or `-n`), `conf:init` copies a template file with examples of all supported job types. Use `--legacy` to generate v2 format.

```bash
githooks conf:init -n          # Copy template (non-interactive)
githooks conf:init --legacy    # Generate v2 legacy format
```

## 1.2. `conf:check`

Validates the configuration file. Checks that:
- The file exists in the root or `qa/` directory.
- The format is correct (hooks/flows/jobs structure).
- Job types are supported.
- Job argument types are valid (paths must be array, rules must be string, etc.).
- Flow and hook references point to existing jobs/flows.
- Hook names are valid git events.
- Unknown configuration keys are detected with warnings.

Reports errors (prevent execution) and warnings (execution continues but results may be unexpected). Shows tables with Options, Hooks, Flows, Jobs and the full command each job will execute. The Jobs table includes a **Status** column with deep validation:

- **Executable**: checks that the binary exists in the filesystem or PATH.
- **Paths**: checks that configured directories exist.
- **Config files**: checks that referenced config files (`.neon`, `.xml`) are accessible.

```bash
githooks conf:check
githooks conf:check --config=qa/custom-githooks.php
```

## 1.3. `conf:migrate`

Migrates a v2 configuration file (Options/Tools format) to v3 format (hooks/flows/jobs). Creates an automatic backup (`.v2.bak`) of the original file.

- If the source is YAML, it is converted to PHP and the `.yml` file is removed.
- The `script` tool is converted to a `custom` job type.
- The `usePhpcsConfiguration` key is dropped (not supported in v3).

```bash
githooks conf:migrate
githooks conf:migrate --config=qa/githooks.php
```

# 2. Hook

## 2.1. `hook`

Install git hooks. For each event defined in the `hooks` section of the configuration file, GitHooks:

1. Creates a `.githooks/<event>` script file.
2. Runs `git config core.hooksPath .githooks`.

The generated scripts are universal and identical — each one calls `githooks hook:run <event>`, which resolves the event to its configured flows/jobs. The command prefix is taken from the `hooks.command` config key (defaults to `php vendor/bin/githooks`). See [Configuration File — Custom hook command](3x-ConfigurationFile#custom-hook-command).

```bash
githooks hook                  # Install all configured hooks via core.hooksPath
githooks hook --legacy         # Install pre-commit in .git/hooks/ (for Git < 2.9)
githooks hook pre-push --legacy  # Install specific hook in .git/hooks/
```

**It is recommended** to run this command after `composer install` and `composer update`. Add it to the `scripts` section of `composer.json`:

```json
"scripts": {
    "post-update-cmd": [
        "vendor/bin/githooks hook"
    ],
    "post-install-cmd": [
        "vendor/bin/githooks hook"
    ]
}
```

The `.githooks/` directory should be committed to version control. Since the scripts are universal, they never need to be regenerated after config changes.

### Legacy mode

The `--legacy` flag installs hooks by copying a script file to `.git/hooks/`. This is needed for environments with Git < 2.9 which does not support `core.hooksPath`. You can also pass a custom script file:

```bash
githooks hook pre-commit MyCustomPrecommit.php --legacy
```

## 2.2. `hook:clean`

Removes installed hooks.

```bash
githooks hook:clean                     # Remove .githooks/ dir + unset core.hooksPath
githooks hook:clean --legacy            # Remove pre-commit from .git/hooks/
githooks hook:clean pre-push --legacy   # Remove specific hook from .git/hooks/
```

Without `--legacy`, removes the entire `.githooks/` directory and unsets `core.hooksPath`. With `--legacy`, removes individual hooks from `.git/hooks/`.

## 2.3. `hook:run <event>`

Executes all flows and jobs associated with a git hook event. This is the command that the universal hook script calls internally — you normally don't need to run it manually.

```bash
githooks hook:run pre-commit  # Run all flows/jobs mapped to pre-commit
githooks hook:run pre-push    # Run all flows/jobs mapped to pre-push
```

For `pre-commit` events, fast mode is activated automatically — accelerable jobs analyze only staged files instead of full directory paths. See [Configuration File — Fast mode](3x-ConfigurationFile#fast-mode---fast-and-the-accelerable-keyword) for details.

# 3. Flow

Run a flow by name. A flow executes its configured jobs with the flow's options.

```bash
githooks flow <name> [options]
```

| Option           | Description                                              |
| ---------------- | -------------------------------------------------------- |
| `--fail-fast`    | Stop on first job failure. Overrides config value.       |
| `--processes=N`  | Number of parallel processes. Overrides config value.    |
| `--exclude-jobs` | Comma-separated list of jobs to skip.                    |
| `--only-jobs`    | Comma-separated list of jobs to run (others skipped). Cannot be combined with `--exclude-jobs`. |
| `--dry-run`      | Show commands without executing. Works with all `--format` options. |
| `--format`       | Output format: `text` (default), `json`, `junit`.        |
| `--fast`         | Fast mode — accelerable jobs analyze only staged files instead of full paths. |
| `--fast-branch`  | Fast-branch mode — accelerable jobs analyze files that differ between the current branch and the main branch (staged + branch diff). Ideal for CI/CD. |
| `--monitor`      | Show thread usage report after execution.                |
| `--config`       | Path to configuration file (absolute or relative).       |

Examples:
```bash
githooks flow qa                                    # Run the 'qa' flow
githooks flow lint --fail-fast                      # Run 'lint' with fail-fast
githooks flow qa --exclude-jobs=phpunit,phpcpd      # Skip specific jobs
githooks flow qa --only-jobs=phpstan_src,phpmd_src  # Run only these jobs
githooks flow qa --dry-run                          # Show commands without running
githooks flow qa --dry-run --format=json            # Dry-run with JSON output (includes 'command' field)
githooks flow qa --processes=4                      # Run with 4 parallel processes
githooks flow qa --format=json                      # JSON output for CI integration
githooks flow qa --format=junit                     # JUnit XML for test reporting
githooks flow qa --fast-branch                       # Analyze only branch diff files (CI/CD)
githooks flow qa --monitor                          # Show thread usage report
githooks flow qa --config=qa/custom-githooks.php    # Use custom config file
```

### Structured output

The `--format=json` option outputs a JSON object with the flow name, overall success, total time, and an array of job results (name, success, time, output, fixApplied).

The `--format=junit` option outputs JUnit XML compatible with CI test reporting tools.

### Thread budget

When `--processes=N` (or `processes` in config) is greater than 1, GitHooks distributes CPU cores across jobs. Tools that support internal parallelism (phpcs `--parallel`, parallel-lint `-j`, psalm `--threads`) get their thread count adjusted to stay within the budget. Use `--monitor` to see the peak thread usage.

# 4. Job

Run a single job in isolation. Useful for debugging job configuration.

```bash
githooks job <name> [options]
```

| Option                     | Description                                              |
| -------------------------- | -------------------------------------------------------- |
| `--dry-run`                | Show command without executing.                          |
| `--format`                 | Output format: `text` (default), `json`, `junit`.        |
| `--fast`                   | Fast mode — accelerable jobs analyze only staged files instead of full paths. |
| `--fast-branch`            | Fast-branch mode — accelerable jobs analyze branch diff files instead of full paths. |
| `--config`                 | Path to configuration file (absolute or relative).       |

Examples:
```bash
githooks job phpstan_src                  # Run a single job
githooks job phpstan_src --dry-run        # Show command without running
githooks job phpunit_all --format=json    # JSON output
```

# 5. Cache

## 5.1. `cache:clear`

Delete cache files generated by QA tools.

```bash
githooks cache:clear                               # Clear all job caches
githooks cache:clear phpstan_src phpmd_src          # Clear specific job caches
githooks cache:clear qa                            # Clear caches for all jobs in flow 'qa'
githooks cache:clear qa phpmd_src                  # Mix flow and job names
githooks cache:clear --config=qa/githooks.php       # Use custom config
```

Accepts job names, flow names (resolved to their jobs), or a mix. Unknown names produce a warning while valid names are still processed.

For each job, GitHooks knows the default cache location:

| Tool          | Default cache                  |
| ------------- | ------------------------------ |
| PHPStan       | `{sys_get_temp_dir}/phpstan/` (or `tmpDir` from `.neon` config) |
| PHPMD         | `.phpmd.cache` (or `cache-file` from job config) |
| PHPCS         | `.phpcs.cache`                 |
| Psalm         | `.psalm/cache/`                |
| PHPUnit       | `.phpunit.result.cache`        |

Without arguments, clears caches for all configured jobs. With names, clears only those. Reports what was deleted and what was not found.

# 6. Status and Info

## 6.1. `status`

Shows the state of installed hooks and their synchronization with the configuration.

```bash
githooks status
githooks status --config=qa/githooks.php
```

Output shows:
- **hooks path**: whether `core.hooksPath` is configured to `.githooks/`.
- **Event table**: each configured hook event with its status:
  - **synced**: installed and matches configuration.
  - **missing**: configured but not installed (run `githooks hook` to fix).
  - **orphan**: installed but not in configuration.
- **Targets**: the flows/jobs each hook event maps to.

## 6.2. `system:info`

Shows detected CPU count and current `processes` configuration. Warns if `processes` exceeds available CPUs.

```bash
githooks system:info
githooks system:info --config=qa/githooks.php
```

# 7. Deprecated: Tool

> **Deprecated since v3.0.** Will be removed in v4.0. Use `flow` and `job` instead.

The `tool` command from v2.x still works with legacy configuration files (Options/Tools format) but shows a deprecation warning. It does **not** work with the new v3 configuration format.

```bash
# Legacy (deprecated)
githooks tool all full
githooks tool phpstan

# v3 equivalents
githooks flow qa
githooks job phpstan_src
```
