
- [1. Create Configuration File](#1-create-configuration-file)
- [2. Structure](#2-structure)
- [3. Flows](#3-flows)
- [4. Hooks](#4-hooks)
- [5. Jobs](#5-jobs)
  - [5.1. Quick Guide](#51-quick-guide)
  - [5.2. Job Inheritance (`extends`)](#52-job-inheritance-extends)
  - [5.3. The Custom Type](#53-the-custom-type)
- [6. Check Configuration File](#6-check-configuration-file)
- [7. Keyword Reference](#7-keyword-reference)
  - [7.1. Jobs](#71-jobs)
    - [7.1.1. Common Keywords](#711-common-keywords)
    - [7.1.2. Type Phpstan](#712-type-phpstan)
    - [7.1.3. Type Parallel-lint](#713-type-parallel-lint)
    - [7.1.4. Types Phpcs and Phpcbf](#714-types-phpcs-and-phpcbf)
    - [7.1.5. Type Phpmd](#715-type-phpmd)
    - [7.1.6. Type Phpcpd](#716-type-phpcpd)
    - [7.1.7. Type Phpunit](#717-type-phpunit)
    - [7.1.8. Type Psalm](#718-type-psalm)
  - [7.2. Flows](#72-flows)
    - [7.2.1. Fail-fast and IgnoreErrorsOnExit](#721-fail-fast-and-ignoreerrorsonexit)

# 1. Create Configuration File

Before first run you must create and set the configuration file. Run the command `githooks conf:init` to generate a `githooks.php` file with examples.

The configuration file must be in the root directory or in the `qa/` directory:

```
./
  qa/
    githooks.php  # here
  src/
  vendor/
  githooks.php    # or here (default)
```

PHP is the primary format. YAML (`githooks.yml`) is still supported but **deprecated since v3.0** and will be removed in v4.0.

# 2. Structure

The configuration file has 3 sections:
* **Flows**: a flow is a group of jobs that run together with shared options.
* **Hooks**: maps git events to flows and/or jobs.
* **Jobs**: each job is a single QA task with its own configuration.

```php
<?php
return [
    'hooks' => [
        'pre-commit' => ['lint', 'test'],
    ],

    'flows' => [
        'options' => ['fail-fast' => false, 'processes' => 2],
        'lint'    => ['jobs' => ['phpcs_src', 'phpmd_src']],
        'test'    => ['jobs' => ['phpunit_all']],
    ],

    'jobs' => [
        'phpcs_src' => [
            'type'     => 'phpcs',
            'paths'    => ['src'],
            'standard' => 'PSR12',
        ],
        'phpmd_src' => [
            'type'  => 'phpmd',
            'paths' => ['src'],
            'rules' => 'cleancode,codesize,naming',
        ],
        'phpunit_all' => [
            'type'   => 'phpunit',
            'config' => 'phpunit.xml',
        ],
    ],
];
```

# 3. Flows

A flow is a group of jobs that will be executed with a certain configuration.

```php
'flows' => [
    'myPrecommit' => [
        'options' => ['fail-fast' => true],
        'jobs'    => ['phpcbf_src', 'phpcs_src', 'phpmd_src'],
    ],
],
```

Jobs are executed one by one and in order. A flow has `options` that can be set globally (for all flows) or locally (per flow). Local options override global options:

```php
'flows' => [
    'options' => [
        'fail-fast' => false,
        'processes' => 2,
    ],

    'myPrecommit' => [
        'options' => ['fail-fast' => true],  // overrides global fail-fast
        'jobs'    => ['phpcbf_src', 'phpcs_src', 'phpmd_src'],
    ],

    'myPrepush' => [
        // inherits global options: fail-fast=false, processes=2
        'jobs' => ['phpstan_src', 'phpunit_all'],
    ],
],
```

In this case `myPrecommit` overrides `fail-fast` but inherits `processes` from global options.

# 4. Hooks

In this section you map git events to flows and/or jobs. Supported events are all [Client-Side Hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) (e.g. `pre-commit`, `pre-push`, `commit-msg`, etc.).

```php
'hooks' => [
    'pre-commit' => ['lint'],
    'pre-push'   => ['lint', 'test'],
],
```

Each hook references one or more flows (or jobs) by name. They are executed in order.

### Conditional execution

Hook refs can include conditions that control when a flow/job is executed:

```php
'hooks' => [
    'pre-commit' => [
        'qa',                                                      // always runs
        ['flow' => 'heavy', 'only-on' => ['main', 'develop']],    // only on these branches
        ['job' => 'audit', 'only-files' => ['*.php', 'src/**']],   // only if matching files are staged
    ],
    'pre-push' => [
        ['flow' => 'fullAnalysis', 'only-on' => ['release/*']],   // supports glob patterns
    ],
],
```

- **`only-on`**: array of branch names or glob patterns (uses `fnmatch`). The ref is skipped if the current branch doesn't match any pattern.
- **`only-files`**: array of file glob patterns. The ref is skipped if no staged files match any pattern. Patterns use `fnmatch` with `FNM_PATHNAME`.
- When both conditions are present, they are **AND-ed** — both must be true for the ref to execute.
- Simple string refs (retrocompatible) have no conditions and always execute.

When you run `githooks hook`, GitHooks:
1. Creates a universal script in `.githooks/<event>` for each configured event.
2. Runs `git config core.hooksPath .githooks` so git uses these scripts.

The generated scripts are identical — each one calls `githooks hook run <event>` which resolves the event to its flows/jobs and executes them.

**Advantages over v2.x:**
- `.githooks/` directory is versionable (committable to git).
- No manual regeneration needed after config changes — the scripts are universal.
- Supports all git hook events, not just `pre-commit`.

See the [Console Commands](3x-ConsoleCommands) page for details.

# 5. Jobs

A job describes a single QA task.

```php
'phpmd_src' => [
    'type'           => 'phpmd',
    'executablePath' => 'vendor/bin/phpmd',
    'paths'          => ['src'],
    'rules'          => './qa/phpmd-ruleset.xml',
    'exclude'        => ['vendor'],
],
```

Every job must have a `type`. The supported types are: `phpstan`, `phpcs`, `phpcbf`, `phpmd`, `phpcpd`, `parallel-lint`, `phpunit`, `psalm`, and `custom`. Depending on the type, the job accepts different keywords (see [Keyword Reference](#7-keyword-reference)).

## 5.1. Quick Guide

Some options are common to all types while others are specific to each tool:

* **`type`** (mandatory): determines the job's tool and accepted keywords.
* **`executablePath`**: path to the tool binary. If omitted, GitHooks auto-detects the binary: first checks `vendor/bin/{tool}`, then falls back to the tool name resolved via system PATH. Does not apply to `custom` or `script` types.
* **`otherArguments`**: extra CLI flags not natively supported by GitHooks.
* **`paths`**: directories or files the tool runs against.
* **`ignoreErrorsOnExit`**: the job returns exit code 0 even if it detects problems.
* **`failFast`**: if this job fails, skip all remaining jobs in the flow.

Example:
```php
'codeLinter' => [
    'type'     => 'phpcs',
    'paths'    => ['src', 'tests'],
    'ignore'   => ['vendor'],
    'standard' => 'PSR12',
    // executablePath omitted: auto-detects vendor/bin/phpcs
],
```

## 5.2. Job Inheritance (`extends`)

A job can inherit configuration from another job using the `extends` key. The child job inherits all keys from the parent, and can override any of them:

```php
'jobs' => [
    'phpmd_base' => [
        'type'    => 'phpmd',
        'rules'   => 'cleancode,codesize,naming,unusedcode',
        'exclude' => ['vendor'],
    ],
    'phpmd_src' => [
        'extends' => 'phpmd_base',
        'paths'   => ['src'],
    ],
    'phpmd_app' => [
        'extends' => 'phpmd_base',
        'paths'   => ['app'],
    ],
],
```

`phpmd_src` and `phpmd_app` both inherit `type`, `rules`, and `exclude` from `phpmd_base`, each adding its own `paths`. The child can override any inherited key:

```php
'phpmd_light' => [
    'extends' => 'phpmd_base',
    'rules'   => 'unusedcode',   // overrides parent's rules
    'paths'   => ['tests'],
],
```

**Rules:**
- Chained inheritance works: A extends B extends C.
- Circular references are detected and reported as errors.
- The `extends` key is removed from the resolved job — it does not appear in the final configuration.
- The parent job can also be used directly in flows; it doesn't need to be abstract.

## 5.3. The Custom Type

The `custom` type makes GitHooks adaptable to any scenario:
* Run tools not natively supported by GitHooks.
* Run scripts in any language (bash, javascript, python, etc.).
* Replace removed tools (e.g. `composer audit` replaces `security-checker`).

```php
'backend_tests' => [
    'type'   => 'custom',
    'script' => 'vendor/bin/phpunit --colors true --exclude-group quarantine',
],

'lint_frontend' => [
    'type'   => 'custom',
    'script' => 'npx eslint src/',
],

'composer_audit' => [
    'type'   => 'custom',
    'script' => 'composer audit',
],
```

The custom type accepts these keys:
* **`script`** (mandatory): the command to execute.
* **`ignoreErrorsOnExit`**: avoids error when the job finds trouble.
* **`failFast`**: stop remaining jobs if this one fails.

### Fast mode and `$GITHOOKS_STAGED_FILES`

When running in fast mode (`--fast` flag, or automatically during `pre-commit` hooks), GitHooks exposes the `$GITHOOKS_STAGED_FILES` environment variable to custom job scripts. It contains the list of staged files separated by newlines.

This allows custom jobs to only analyze files that are about to be committed:

```php
'eslint_staged' => [
    'type'   => 'custom',
    'script' => 'echo "$GITHOOKS_STAGED_FILES" | xargs npx eslint',
],
```

# 6. Check Configuration File

To validate your configuration file, run `githooks conf:check`:

```bash
githooks conf:check
```

GitHooks will report errors and warnings. It can run as long as there are no errors. Warnings indicate that some jobs may not work as expected.

# 7. Keyword Reference

Below is a complete guide to all options. The top-level keys `jobs`, `hooks`, and `flows` are supported. The order is indifferent but each can only appear once.

## 7.1. Jobs

The accepted keywords depend on the job's `type`. The only mandatory key is `type`; all others are optional.

**Important**: missing keys can cause the job to fail at runtime. For example, a `type: phpcs` job without `standard` may fail if no standard is configured in the tool's own config file.

### 7.1.1. Common Keywords

The following keys are common to most job types (except `custom`).

| Keyword              | Description                                                                                | Examples                                       |
| -------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------- |
| `type`               | String. Determines accepted keywords. **Mandatory**.                                       | `phpcs`, `phpcbf`, `phpmd`, `phpunit`, `custom`|
| `executablePath`     | String. Path to executable. Auto-detects `vendor/bin/{tool}`, then falls back to PATH.     | `vendor/bin/phpcs`, `tools/phpmd`              |
| `paths`              | Array. Directories or files to analyze.                                                    | `['src']`, `['src', 'app/MyFile.php']`         |
| `otherArguments`     | String. Extra CLI flags not natively supported.                                            | `'--min-lines=5'`                              |
| `ignoreErrorsOnExit` | Boolean. Job returns exit 0 even with problems. Default `false`.                           | `true`, `false`                                |
| `failFast`           | Boolean. Stop remaining jobs if this one fails. Default `false`.                           | `true`, `false`                                |

### 7.1.2. Type Phpstan

| Keyword              | Description                                                    | Examples                                |
| -------------------- | -------------------------------------------------------------- | --------------------------------------- |
| `config`             | String. Path to configuration file.                            | `'phpstan.neon'`, `'qa/phpstan.neon'`   |
| `level`              | Integer. Analysis level 0-10. Default 0.                       | `0`, `5`, `8`, `9`                      |
| `memory-limit`       | String. PHP memory limit for the analysis.                     | `'1G'`, `'512M'`                        |
| `error-format`       | String. Output format.                                         | `'table'`, `'json'`, `'github'`         |
| `no-progress`        | Boolean. Suppress progress output.                             | `true`, `false`                         |
| `clear-result-cache` | Boolean. Clear result cache before analysis.                   | `true`, `false`                         |
| `paths`              | Array. Directories to analyze.                                 | `['src']`, `['src', 'app']`             |

### 7.1.3. Type Parallel-lint

| Keyword              | Description                                                    | Examples                                |
| -------------------- | -------------------------------------------------------------- | --------------------------------------- |
| `paths`              | Array. Directories to check.                                   | `['./']`, `['src', 'app']`              |
| `exclude`            | Array. Paths to exclude.                                       | `['vendor']`, `['vendor', 'tools']`     |
| `jobs`               | Integer. Number of parallel jobs (`-j` flag).                  | `4`, `10`                               |

### 7.1.4. Types Phpcs and Phpcbf

Both types share the same keywords. `phpcbf` inherits the `ARGUMENT_MAP` from `phpcs`.

| Keyword              | Description                                                    | Examples                                |
| -------------------- | -------------------------------------------------------------- | --------------------------------------- |
| `standard`           | String. Ruleset or configuration file.                         | `'PSR12'`, `'Squiz'`, `'myrules.xml'`  |
| `ignore`             | Array. Paths to exclude (comma-separated internally).          | `['vendor']`, `['vendor', 'tools']`     |
| `error-severity`     | Integer. Error severity level to report.                       | `1`, `5`                                |
| `warning-severity`   | Integer. Warning severity level to report.                     | `5`, `7`                                |
| `cache`              | Boolean. Enable result caching.                                | `true`, `false`                         |
| `no-cache`           | Boolean. Disable caching (overrides `cache`).                  | `true`, `false`                         |
| `report`             | String. Report format.                                         | `'summary'`, `'json'`, `'checkstyle'`   |
| `parallel`           | Integer. Number of parallel processes.                         | `2`, `4`                                |
| `paths`              | Array. Directories to check.                                   | `['src']`, `['src', 'tests']`           |

> **Note**: The v2.x `usePhpcsConfiguration` option is no longer supported. Configure `phpcbf` jobs with their own explicit keywords.

#### Phpcbf Auto-Staging

When phpcbf fixes files during a `pre-commit` hook run (exit code 1 = fixes applied), GitHooks automatically re-stages the fixed files. This ensures that the commit includes the corrected code, not the pre-fix version. Deleted files are excluded from re-staging. No configuration is needed — this is automatic behavior.

### 7.1.5. Type Phpmd

| Keyword              | Description                                                    | Examples                                     |
| -------------------- | -------------------------------------------------------------- | -------------------------------------------- |
| `paths`              | Array. Directories to analyze.                                 | `['src']`, `['src', 'app']`                  |
| `rules`              | String. Rulesets or configuration file.                        | `'cleancode,codesize'`, `'myrules.xml'`      |
| `exclude`            | Array. Paths to exclude.                                       | `['vendor']`, `['vendor', 'tests']`          |
| `cache`              | Boolean. Enable caching (PHPMD 2.13.0+).                       | `true`, `false`                              |
| `cache-file`         | String. Custom cache file path.                                | `'.phpmd.cache'`                             |
| `cache-strategy`     | String. Cache strategy.                                        | `'content'`, `'timestamp'`                   |
| `suffixes`           | String. File suffixes to check.                                | `'php'`, `'php,inc'`                         |
| `baseline-file`      | String. Baseline file to ignore known violations.              | `'phpmd-baseline.xml'`                       |

### 7.1.6. Type Phpcpd

| Keyword              | Description                                                    | Examples                                |
| -------------------- | -------------------------------------------------------------- | --------------------------------------- |
| `paths`              | Array. Directories to check.                                   | `['src']`, `['./']`                     |
| `exclude`            | Array. Paths to exclude.                                       | `['vendor']`, `['vendor', 'tests']`     |
| `min-lines`          | Integer. Minimum identical lines to detect.                    | `5`, `10`                               |
| `min-tokens`         | Integer. Minimum identical tokens to detect.                   | `70`, `100`                             |

### 7.1.7. Type Phpunit

| Keyword              | Description                                                    | Examples                                |
| -------------------- | -------------------------------------------------------------- | --------------------------------------- |
| `config`             | String. Path to PHPUnit XML configuration file.                | `'phpunit.xml'`, `'tests/phpunit.xml'`  |
| `configuration`      | String. Alias for `config`.                                    | `'phpunit.xml'`                         |
| `group`              | String. Run only tests from specified group(s).                | `'integration'`, `'unit,fast'`          |
| `exclude-group`      | String. Exclude tests from specified group(s).                 | `'slow'`, `'quarantine'`                |
| `filter`             | String. Filter which tests to run by regex pattern.            | `'testSomething'`, `'MyClass'`          |
| `log-junit`          | String. Log test execution in JUnit XML format.                | `'junit.xml'`                           |

### 7.1.8. Type Psalm

| Keyword              | Description                                                    | Examples                                |
| -------------------- | -------------------------------------------------------------- | --------------------------------------- |
| `config`             | String. Path to Psalm XML configuration file.                  | `'psalm.xml'`, `'qa/psalm.xml'`         |
| `memory-limit`       | String. PHP memory limit.                                      | `'1G'`, `'512M'`                        |
| `threads`            | Integer. Number of threads for parallel analysis.              | `1`, `4`, `8`                           |
| `output-format`      | String. Output format.                                         | `'console'`, `'json'`, `'checkstyle'`   |
| `plugin`             | String. Path to a Psalm plugin.                                | `'path/to/plugin.php'`                  |
| `use-baseline`       | String. Baseline file to ignore known issues.                  | `'psalm-baseline.xml'`                  |
| `report`             | String. Generate a report file (format inferred from extension)| `'psalm-report.xml'`                    |
| `no-diff`            | Boolean. Disable diff mode (analyze all files).                | `true`, `false`                         |
| `paths`              | Array. Directories to analyze.                                 | `['src']`, `['src', 'app']`             |

## 7.2. Flows

A flow is a group of jobs that run together. A job can appear in multiple flows.

| Keyword   | Description                                                                         | Examples            |
| --------- | ----------------------------------------------------------------------------------- | ------------------- |
| `options`  | Array. Execution options for the flow.                                              | See below           |
| `jobs`     | Array. Names of jobs to execute.                                                    | `['phpcs_src', 'phpunit_all']` |

**Flow options:**

| Keyword              | Description                                                                                     | Examples         |
| -------------------- | ----------------------------------------------------------------------------------------------- | ---------------- |
| `processes`          | Integer. Total CPU cores budget for parallel execution. Default `1`.                            | `1`, `2`, `4`    |
| `fail-fast`          | Boolean. Stop the flow when a job fails. Default `false`.                                       | `true`, `false`  |
| `ignoreErrorsOnExit` | Boolean. Flow returns exit 0 even if any job has errors. Overrides job-level setting. Default `false`. | `true`, `false` |

#### Thread budget

The `processes` option controls the **total CPU cores** available, not just the number of parallel jobs. When `processes > 1`, GitHooks distributes threads across jobs respecting each tool's capabilities:

- **phpcs/phpcbf**: `--parallel` flag adjusted
- **parallel-lint**: `-j` flag adjusted
- **psalm**: `--threads` flag adjusted
- **phpstan**: worker count detected from `.neon` config (not adjustable at runtime)

For example, with `processes: 4` and two threadable jobs, each gets ~2 threads. Use `githooks flow <name> --monitor` to see the peak thread usage after execution.

### 7.2.1. Fail-fast and IgnoreErrorsOnExit

`fail-fast` and `ignoreErrorsOnExit` are not compatible at flow level. If both are `true`, `ignoreErrorsOnExit` is ignored.

However, `fail-fast` is compatible with `ignoreErrorsOnExit` at **job** level. A job with `ignoreErrorsOnExit: true` will not trigger the flow's fail-fast, even if it detects problems.

The `ignoreErrorsOnExit` at flow level overrides the same option for all jobs in that flow.

```php
'flows' => [
    'myFirstFlow' => [
        'options' => ['ignoreErrorsOnExit' => true],
        'jobs'    => ['first_job', 'second_job'],
    ],

    'mySecondFlow' => [
        'options' => ['processes' => 2, 'fail-fast' => true],
        'jobs'    => ['first_job', 'third_job'],
    ],
],
```
