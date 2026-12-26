# ddqg-composer-audit

A Composer plugin that adds advisories from [mxr576/ddqg](https://packagist.org/packages/mxr576/ddqg) (insecure, unsupported, deprecated, and non-Drupal-10-compatible package versions) to `composer audit`. Entry point: `src/Presentation/Composer/Plugin.php`, which registers one `ComposerAuditRepository` per finder.

## Runtime constraints

The plugin runs inside the user's Composer process, so:

- Code against the lowest versions `composer.json` allows: PHP syntax for the `php` constraint, Composer APIs for `composer/composer`. CI runs the e2e test with lowest dependencies.
- Build on what Composer already ships (`HttpDownloader`, `Semver`, `Platform`). Each new runtime dependency risks conflicting with the host project's dependencies.
- Send messages to STDERR with `$io->writeError()`, so `composer audit --format=json` keeps clean JSON on STDOUT.

## Architecture

`src/` has four layers: `Domain`, `Application`, `Infrastructure` and `Presentation`. `phparkitect.php` enforces the layering:

- `Domain` sees only `Domain` and a short allow-list of Composer classes.
- `Application` and `Infrastructure` see only themselves, `Domain` and external code.
- `Presentation` sees anything, and nothing sees `Presentation`.

`Presentation` is the composition root: `Plugin` and `Presentation\Composer\Wiring` build the object graph, and the event adapters and `Environment` live there too. Every `Presentation` class is `final` and `@internal`.

No phparkitect baseline exists: fix every violation in the code.

## Static analysis

PHPStan checks exceptions: every method a `RuntimeException` (or subclass) can leave needs a `@throws` tag. `phpstan.neon.dist` lists the unchecked exceptions.

`phpstan-baseline.neon` records existing debt. Fix new errors in the code, and remove an entry when you fix its error (`reportUnmatchedIgnoredErrors: true` fails the build on stale entries).

## Checks

A change is done when everything CI runs is green: the e2e test below, plus:

```shell
composer validate && composer normalize
composer install -d tools/rector
tools/rector/vendor/bin/rector process
vendor/bin/php-cs-fixer fix
vendor/bin/phpstan analyse --memory-limit=-1
vendor/bin/phparkitect check
vendor/bin/phpunit
```

When you add or change a check, edit the workflow and this section together. When you change a constraint in `composer.json`, follow `docs/agents/changing-constraints.md`.

`php-cs-fixer` rewrites `LICENSE.md` to the current year and adds the license header to PHP files. Keep those edits. CI runs it as `php-cs-fixer fix --dry-run --diff`. When it refuses to start because the local PHP is newer than it supports, rerun it with `PHP_CS_FIXER_IGNORE_ENV=1`.

Rector runs from the repo root, with the root `vendor/` installed, and before `php-cs-fixer`, because its raw output is not cs-fixer-clean. CI runs `rector process --dry-run` and fails on any diff. On Dependabot's Rector PRs, `.github/workflows/dependabot-rector.yml` commits the fixers' output. When you add a fixer to the Lint job, add it to that workflow's `fix` job too. Rector deprecations it comments on the PR need a manual `rector.php` change.

When you add or change a test, follow `docs/agents/writing-tests.md`.

The e2e test is the acceptance test for Composer integration. It runs `composer audit` against a fixture project (`tests/fixtures/e2e`) and checks the JSON in `tests/fixtures/e2e/test.php`:

```shell
composer install -d tests/fixtures/composer_home && composer install -d tests/fixtures/e2e
composer reinstall -d tests/fixtures/composer_home mxr576/ddqg-composer-audit
tests/fixtures/e2e/test.php "$(DDQG_COMPOSER_AUDIT_TEST_ENV=1 COMPOSER_HOME=$PWD/tests/fixtures/composer_home ./vendor/bin/composer --no-ansi -v -d tests/fixtures/e2e audit --format=json 2>/tmp/audit-stderr.txt)"
test "$(grep -c "DDQG Composer Audit plugin's ignore features are deprecated" /tmp/audit-stderr.txt)" -eq 2
tests/fixtures/e2e/test.php "$(DDQG_COMPOSER_AUDIT_TEST_ENV=1 COMPOSER_HOME=$PWD/tests/fixtures/composer_home ./vendor/bin/composer --no-ansi -d tests/fixtures/e2e audit --locked --format=json)"
tests/fixtures/e2e/test.php "$(DDQG_COMPOSER_AUDIT_CHECK_D10_COMPATIBILITY=false DDQG_COMPOSER_AUDIT_TEST_ENV=1 COMPOSER_HOME=$PWD/tests/fixtures/composer_home ./vendor/bin/composer --no-ansi -d tests/fixtures/e2e audit --format=json)" no-d10
```

`tests/fixtures/composer_home` holds a mirrored copy of this plugin that only installs and activates it; plugin classes load from `src/`. `composer install` leaves an existing copy as it is: run the `reinstall` line after changing this repo's `composer.json`.

`DDQG_COMPOSER_AUDIT_TEST_ENV=1` swaps the live DDQG fetch for the `PackageVersionsFromSnapshotForTesting` provider in `src/Infrastructure/Ddqg/`. A behaviour change that should show up in audit output needs those snapshots, the fixture's `composer.json`, the assertions in `test.php`, and the README's example output updated together.

## Feature lifecycle

The project deliberately offers few opt-outs; put new opt-out behaviour on Composer's own mechanisms. The `ignore-deprecated-versions` / `ignore-unsupported-versions` config is deprecated and will be removed in 2.0.0, because Composer's `audit.ignore` replaces it. The D10-compatibility check is seasonal and will be removed after Drupal 9 EOL.
