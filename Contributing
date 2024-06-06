If you detect an error and want to contribute by fixing it or want to add a new feature, you are free to do so. Please, read this document carefully.

- [1. Php Minimum Compatibility](#1-php-minimum-compatibility)
- [2. Create a Feature Branch](#2-create-a-feature-branch)
- [3. Check Static Code](#3-check-static-code)
  - [3.1. PSR-12 Coding Standard](#31-psr-12-coding-standard)
  - [3.2. Php Mess Detector](#32-php-mess-detector)
  - [3.3. Php Stan](#33-php-stan)
  - [3.4. Launch All Code Analyzers](#34-launch-all-code-analyzers)
- [4. Add tests](#4-add-tests)
- [5. CI Pipelines](#5-ci-pipelines)
- [6. Resume](#6-resume)

# 1. Php Minimum Compatibility
At this moment the php minimum compatibility is with php 7.1. Please, the modified/added code must run in this version.

# 2. Create a Feature Branch
Create a feature branch from master to make your changes.

# 3. Check Static Code
## 3.1. PSR-12 Coding Standard
GitHooks follow [PSR12](https://www.php-fig.org/psr/psr-12/) guidelines. This standad is implemented by Php Code Sniffer (which is a dev dependency) and the complete ruleset is `qa/psr12-ruleset.xml`.
For check if your changes are folling too PSR12, you can to launch GitHooks in this way:
```bash
php githooks tool:phpcs
```
This fixes all autofixable errors and show you the non fixable.

## 3.2. Php Mess Detector
In the same way of Phpcs, GitHooks applies some rules from Phpmd (`phpmd-ruleset.xml`).

Only the `src` code will be checked with Phpmd:
```bash
php githooks tool:phpmd
```

## 3.3. Php Stan
GitHooks pass 8 levels from phpstan. To check the code you can execute:
```bash
php githooks tool:phpstan
```

## 3.4. Launch All Code Analyzers
You can launch all code analyzers (`phpcs`, `phpmd`, `phpstan`) with the project configuration just with one command:
```bash
php githooks tool all
```

# 4. Add tests
Add or modify any test that you think that is needed to test your changes. For run the complete test suite you can execute `vendor/bin/phpunit`. Please, don't make a pull request without the corresponding tests.

# 5. CI Pipelines
GitHooks has setted GitHub Actions flows. This flows check static code and run the tests suite.

When you request for merge your feature branch with master you must ensure that your ci pipeline pass.

# 6. Resume
* **Create feature branches.**
* **Check the code.** You can run `php githooks tool all`.
* **Add tests!** Your patch won't be accepted if it doesn't have tests. You can run `vendor/bin/phpunit`.
* **CI flows must pass**.
