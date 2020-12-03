If you detect an error and want to contribute by fixing it or want to add a new feature, you are free to do so. Please, read this document carefully.

- [1. Php Minimum Compatibility](#1-php-minimum-compatibility)
- [2. Create a Feature Branch](#2-create-a-feature-branch)
- [3. Check Static Code](#3-check-static-code)
  - [PSR-12 Coding Standard](#psr-12-coding-standard)
  - [Php Mess Detector](#php-mess-detector)
  - [Php Stan](#php-stan)
  - [Launch All Code Analyzers](#launch-all-code-analyzers)
- [4. Add tests](#4-add-tests)
- [5. CI Pipelines](#5-ci-pipelines)
- [6. Resume](#6-resume)

# 1. Php Minimum Compatibility
At this moment the php minimum compatibility is with php 7.1. Please, the modified/added code must run in this version.

# 2. Create a Feature Branch
Create a feature branch to make your changes. Please, don't make a pull request from master.

# 3. Check Static Code
## PSR-12 Coding Standard
GitHooks follow [PSR12](https://www.php-fig.org/psr/psr-12/) guidelines. This standad is implemented by Php Code Sniffer (which is a dev dependency) and the complete ruleset is `qa/psr12-ruleset.xml`.
For check if your changes are folling too PSR12, you can to launch GitHooks in this way:
```
php bin/githooks tool:phpcs
```
This fixes all autofixable errors and show you the non fixable.

## Php Mess Detector
In the same way of Phpcs, GitHooks applies some rules from Phpmd (`phpmd-ruleset.xml`).

Only the `src` code will be checked with Phpmd:
```
php bin/githooks tool:phpmd
```

## Php Stan
GitHooks pass 8 levels from phpstan. To check the code you can execute:
```
php bin/githooks tool:phpstan
```

## Launch All Code Analyzers
You can launch all code analyzers (`phpcs`, `phpmd`, `phpstan`) with the project configuration just with one command:
```
php bin/githooks tool:all
```

# 4. Add tests
Add or modify any test that you think that is needed to test your changes. For run the complete test suite you can execute `vendor/bin/phpunit`. Please, don't make a pull request without the corresponding tests.

# 5. CI Pipelines
GitHooks has two pipeline flows:
1. Feature flow (for feature branches)
    * Check php sintaxs and phpcs, phpmd and phpstan errors.
    * Launch the test suite on Linux with php 7.4.
1. Master (for master branch and PRs)
    * Check php sintaxs and phpcs, phpmd and phpstan errors.
    * Launch the test suite on Linux, Windows and Mac with all php versions supported (7.1, 7.2, 7.3 and 7.4).
1. Executable Finder (full execution in feature branch, slim execution in master)
    * Due to the complexity of creating scenarios, it is a test that must be run in the CI pipeline.
1. Code Analysis (for feature branches).

When you request for merge your feature branch with master you must ensure that your feature pipeline pass.

# 6. Resume
* **Create feature branches.** Don't make a pull request from master branch.
* **Check the code.** You can run `php bin/githooks tool:all`.
* **Add tests!** Your patch won't be accepted if it doesn't have tests. You can run `vendor/bin/phpunit`.
* **Branch flows must pass** (Code Analysis, Executable Finder and Feature flow).
