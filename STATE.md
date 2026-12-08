# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

1.2.3 is released (PUC 6.0, Requires PHP 8.1). `develop` carries the fleet "current and consistent" pass: PHPStan at level 5 with a day-one baseline (90 errors), `config.platform.php` pinned to `Requires PHP` 8.1, the fleet exclusion list in `.distignore` and `.gitattributes`, the shared PHPStan workflow, and `mai-sites.json` gitignored.

## Next

- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it.
- Work down the PHPStan baseline. Worth a look first: undefined `$fields` and `$summary_atts` variables, and `Mai_List`/`Mai_List_Item` methods documented as `void` that return values.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-lists` prints only the plugin name.
- `zsh ~/Plugins/.agents/stan-baseline.sh mai-lists check` reports no errors.
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- Smoke: larrybrownsports.test, sportsdataio.test and stadiumnews.test symlink this repo. Plugin active, homepage 200, no new Mai or PUC lines in `debug.log`.

## Gotchas

- Paid plugin: pushing an annotated `X.Y.Z` tag creates the GitHub Release through `.github/workflows/release.yml`.
- Depends on Mai Engine functions (`mai_get_columns_atts`, `mai_get_svg_icon_url` and others) and ACF `get_field`. PHPStan has no stubs for either, so those calls sit in the baseline.
- No test suite and no npm build.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.
