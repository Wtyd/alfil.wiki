If you detect an error and want to contribute by fixing it or want to add a new feature, you are free to do so. Please, read this document carefully.

- [1. Php Minimum Compatibility](#1-php-minimum-compatibility)
- [2. Create a Feature Branch](#2-create-a-feature-branch)
- [3. Check Static Code](#3-check-static-code)
  - [3.1. Launch All Code Analyzers](#31-launch-all-code-analyzers)
  - [3.2. Run Individual Tools](#32-run-individual-tools)
- [4. Add tests](#4-add-tests)
- [5. CI Pipelines](#5-ci-pipelines)
- [6. Resume](#6-resume)

# 1. Php Minimum Compatibility
The PHP minimum compatibility is **PHP 7.4**. The modified/added code must run in this version.

The project builds two binary tiers:
- `builds/php7.4/githooks` — compatible with PHP 7.4 and 8.0
- `builds/githooks` — compatible with PHP 8.1+

# 2. Create a Feature Branch
Create a feature branch from master to make your changes.

# 3. Check Static Code

## 3.1. Launch All Code Analyzers
Run all configured QA tools with one command:
```bash
php7.4 githooks flow qa
```

This runs phpstan, phpcs, phpcbf, phpmd, phpcpd, parallel-lint, phpunit, and composer audit as configured in `qa/githooks.php`.

## 3.2. Run Individual Tools
You can run any individual job:
```bash
php7.4 githooks job "Phpstan Src"
php7.4 githooks job "Phpmd Src"
php7.4 githooks job "Phpcs"
php7.4 githooks job "Phpunit"
```

The job names are defined in `qa/githooks.php` and are case-sensitive.

# 4. Add tests
Add or modify any test needed to cover your changes. The test suite runs with:
```bash
php7.4 vendor/bin/phpunit --order-by random
```

Tests that require git staging operations use `@group git` and are excluded by default:
```bash
php7.4 vendor/bin/phpunit --group git
```

Please, don't make a pull request without the corresponding tests.

# 5. CI Pipelines
GitHooks uses GitHub Actions. The workflows check static code and run the test suite across PHP 7.4, 8.0, 8.1, and 8.5.

When you request to merge your feature branch with master, ensure that your CI pipeline passes.

# 6. Resume
* **Create feature branches.**
* **Check the code.** Run `php7.4 githooks flow qa` — all 8 jobs must pass.
* **Add tests!** Your patch won't be accepted without tests. Run `php7.4 vendor/bin/phpunit --order-by random`.
* **CI flows must pass.**
