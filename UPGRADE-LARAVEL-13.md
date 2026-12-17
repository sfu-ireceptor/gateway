# Laravel 13 upgrade: dependency audit

Audit date: 2026-12-17. Versions were taken from Packagist on that date (latest Laravel 13 release: 13.48.0).

Current state: Laravel `v10.9.0` (locked), `composer.json` declares `php ^8.0.2`, the lock file effectively requires PHP 8.1+, and the `Dockerfile` still uses `php:7.4-apache`.

**Laravel 13 requires PHP `^8.3`.**

## Main blockers

| Package | Current | Target | Why it matters | Code impact |
|---|---|---|---|---|
| `jenssegers/mongodb` | `dev-master` | **`mongodb/laravel-mongodb ^5.13`** | Abandoned and renamed. Laravel 13 is supported from v5.7. | 8 models (`use Jenssegers\Mongodb\Eloquent\Model` → `MongoDB\Laravel\Eloquent\Model`), the service provider in `config/app.php:167`, and 16 `_id` references to re-test because v5 maps `id` ↔ `_id`. **High risk:** the sample cache, counts and query logs all live in MongoDB. |
| `laravelcollective/html` | `6.*` | **`spatie/laravel-html ^3.13`** | Abandoned and stops at Laravel 10. Composer will refuse to resolve. | **284 `Form::` / `Html::` calls in 19 Blade files**, plus the provider and aliases in `config/app.php:166,216-217`. Largest piece of work. |

## Simple version changes

| Package | Current | Target | Notes |
|---|---|---|---|
| `php` | `^8.0.2` | `^8.3` | PHP 8.4 would let more packages go to their latest major (see "Dev dependencies"). |
| `laravel/framework` | `^10.0` | `^13.0` | |
| `laravel/helpers` | `^1.3` | `^1.10` | Supports Laravel 13 from 1.8.3. Keeps the 234 `array_get` / `str_*` calls in 37 files working unchanged. |
| `laravel/tinker` | `^2.7` | `^3.0` | |
| `adrianorosa/laravel-geolocation` | `^1.2` | `^1.4` | v1.4.0 added Laravel 13 support. 8 call sites. |
| `guzzlehttp/guzzle` | `^7.2` | `^7.8.2` | Laravel 13 accepts 7.8.2+ or 8. Stay on 7 for now because `RestService::doRequests` depends heavily on it. |
| `symfony/http-client` | `^6.2` | `^7.4` | 8.x needs PHP 8.4. |
| `symfony/mailgun-mailer` | `^6.2` | `^7.4` | 8.x needs PHP 8.4. |
| `stripe/stripe-php` | `^21.2` | stay, or `^23.1` | Not tied to Laravel. Only 3 calls in `UtilController` (`Webhook::constructEvent`, `Event::constructFrom`, the signature exception). Can be upgraded separately. |

## Remove

| Package | Reason |
|---|---|
| `laravel/sanctum` | Unused: no references and no `config/sanctum.php`. |
| `doctrine/dbal` | Laravel 11+ no longer needs it. The only use is `getDoctrineSchemaManager()` in `database/migrations/2017_07_11_224928_alter_all_tables_timestamps_for_laravel5.php:19`, which would make `migrate` on a **fresh database** fail. Replace it with `Schema::getTableListing()`. |
| `laravel/sail` (dev) | The project uses its own `Dockerfile`, not Sail. |

## Needs a decision

- **`pda/pheanstalk ^4.0`**: Laravel 13 needs `^7` or `^8`. `.env.example` uses `QUEUE_DRIVER=sync`, but a comment in `app/Jobs/LaunchJob.php:53` mentions a "local beanstalk Job", so production probably runs beanstalkd. If it does, upgrade to `^8.0` (no app-code changes, since only Laravel's queue driver uses it). If not, remove the package. **To confirm: which queue driver does production use?**
- **`flynsarmy/csv-seeder ^1.0`**: no release since 2021. It declares `illuminate >=4.1`, so Composer will accept it, but it is untested on Laravel 13. Used by 1 seeder. Options: try v2.0.6, or replace it with a short `fgetcsv` loop.

## Dev dependencies

| Package | Current | Target (PHP 8.3) | Notes |
|---|---|---|---|
| `phpunit/phpunit` | `^9.5.10` | `^12.5` | PHPUnit 12 dropped doc-block annotations: **37 `@test` / `@dataProvider` annotations in 7 test files** must become attributes. `phpunit.xml` uses the 9.3 schema; run `--migrate-configuration`. PHPUnit 13 needs PHP 8.4. |
| `nunomaduro/collision` | `^6.1` | `^8.6` | Conflicts with Laravel below 11.48. |
| `spatie/laravel-ignition` | `^2.0` | `^2.12` | 2.13 needs PHP 8.4. |
| `laravel/pint` | `^1.0` | `^1.27` | |
| `mockery/mockery` | `^1.4.4` | `^1.6` | |
| `fakerphp/faker` | `^1.9.1` | `^1.23` | |

## Behaviour changes that won't fail Composer

- **Carbon 2 → 3 (pulled in by Laravel 11+):** `diffIn*()` now returns a signed float. In `app/JobStep.php:87` and `:112`, `$from->diffInSeconds($this->created_at)` will be negative, so the `< 5` check is always true and **job-step durations will always display as empty**. Fix with `abs()` or by passing `true`. The calls in `app/QueryLog.php:68,160,266` stay positive but become floats.
- **Leftover config:** `.env.example` still uses the pre-Laravel 7 names `MAIL_DRIVER` / `QUEUE_DRIVER`, and `composer.json` has a Pest `allow-plugins` entry. Harmless; tidy up during the upgrade.
- **Middleware:** `CheckForMaintenanceMode` still exists on the 13.x branch, so `app/Http/Kernel.php` keeps working. Laravel 11+ still accepts the old Kernel/provider structure, so no restructuring is required.

## Suggested order

1. **Before changing Laravel**, as separate commits:
   - replace `laravelcollective/html` with `spatie/laravel-html` (spatie v3 also supports Laravel 10, so this can be tested on the current version)
   - remove `sanctum`, `dbal` and `sail`, and fix the Doctrine migration
   - fix the Carbon sign issue in `app/JobStep.php`
2. Upgrade **10 → 11 → 12 → 13** following the official upgrade guides, running the tests at each step. Switch to `mongodb/laravel-mongodb` at the 11 → 12 step (v5.7+ is the first version to support Laravel 13).
3. Upgrade PHPUnit and the other dev tools, and update the `Dockerfile` to `php:8.3-apache` (or 8.4).

## Caveats

Code usage was measured by searching the source; nothing was installed or run. `composer update` and the test suite need to be run at each step to confirm.
