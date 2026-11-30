# Changelog

All notable changes to `laravel-sluggable` will be documented in this file

## 6.0.1 - 2026-11-30

### Fixes

- Keep zero-padded slug suffixes distinct when finding the next available slug. If `example` and `example-01` exist, a new `Example` now receives `example-1` instead of `example-2`. Existing stored slugs are not changed. Thanks to @FarjadAkbar for the fix and regression test in #325.

**Full changelog**: https://github.com/spatie/laravel-sluggable/compare/6.0.0...6.0.1

## 6.0.0 - 2026-11-13

### Breaking changes

- `HasSlug` and `HasTranslatableSlug` now implement `resolveRouteBindingQuery()`. Laravel's `HasUuids` and `HasUlids` define the same method, so UUID and ULID models must use one of the new combined traits instead, even when self-healing is disabled: `HasSlugWithUuids`, `HasSlugWithUlids`, `HasTranslatableSlugWithUuids` or `HasTranslatableSlugWithUlids`. See #322.
- `resolveRouteBindingQuery()` has a `Builder|Relation` return type. Models overriding it need a compatible return type.
- Apply a slug trait only once per model inheritance chain. Adding a slug trait again in a child of a slug-enabled base model can cause recursive route binding.
- For self-healing translatable models, named slug bindings such as `{post:slug}` now match the slug of the current locale instead of comparing the entire JSON column.

### What's new

- Self-healing keys now work automatically in scoped route bindings and other query-based lookups, including `scopeBindings()`. The opt-in method from 5.0.1 is no longer needed. Parent relationship constraints, global scopes and soft-delete filtering stay in place. See #319.
- Scoped and query-based lookups accept stale keys without redirecting. Ordinary implicit bindings keep their 308 redirects, and non-scoped named-column bindings such as `{post:id}` stay literal.
- Malformed UUID and ULID identifiers in self-healing keys go through Laravel's identifier validation and return a 404 instead of reaching the database.
- Named-column and trashed bindings keep the restrictions of a model's own `resolveRouteBindingQuery()`.
- The bundled Laravel Boost skill covers scoped bindings and the combined UUID and ULID traits.

### Upgrading from 5.x

Update your Composer constraint to `spatie/laravel-sluggable:^6.0` and follow the [upgrade guide](https://github.com/spatie/laravel-sluggable/blob/main/UPGRADING.md#from-v5-to-v6). PHP 8.4+ and Laravel 13 are still required. The URL format is unchanged, and no database migration or slug regeneration is needed.

**Full changelog**: https://github.com/spatie/laravel-sluggable/compare/5.0.1...6.0.0

## 5.0.1 - 2026-11-13

### Fixes

- Add opt-in support for self-healing keys in scoped route bindings and query-based lookups. Models can delegate `resolveRouteBindingQuery()` to the protected `resolveSelfHealingRouteBindingQuery()` helper without introducing a trait conflict with Laravel’s `HasUuids` or `HasUlids`. See #321 and #319.
- Preserve parent relationship constraints, global scopes and soft-delete filtering. Query-based lookups accept stale keys without redirects; ordinary self-healing route bindings retain their 308 redirects.
- Document the opt-in and UUID separator requirement. Existing applications do not change behavior until they opt in; PHP and Laravel requirements are unchanged.

**Full changelog**: https://github.com/spatie/laravel-sluggable/compare/5.0.0...5.0.1

## 5.0.0 - 2026-11-13

### Breaking changes

- Require PHP 8.4 or higher and Laravel 13. PHP 8.3 and Laravel 12 are no longer supported. See #318.
- Package development now uses Pest 5 and Orchestra Testbench 11; CI covers PHP 8.4, 8.5 and 8.6.

### Fixes

- Restore named-column route binding for self-healing models, including soft-deleted models on routes that allow trashed bindings. Routes such as `{post:id}` and `{post:slug}` use Laravel column lookups; unnamed `{post}` bindings retain self-healing keys and stale-key 308 redirects. Thanks to @skybleak333 in #320.
- Scoped child binding and `resolveRouteBindingQuery()` behavior remain unchanged. This release does not resolve #319.

### Upgrading from 4.x

Use PHP 8.4+ and Laravel 13, then update your Composer constraint to `spatie/laravel-sluggable:^5.0`. No application API changes are required beyond these platform requirements.

**Full changelog**: https://github.com/spatie/laravel-sluggable/compare/4.0.6...5.0.0

## 4.0.6 - 2026-10-27

### What's Changed

* Restore the released 4.0.4 runtime code in a new forward corrective patch by @MohannadElemary and the maintainers in https://github.com/spatie/laravel-sluggable/pull/317 (fixes #316).
* Fix the fatal trait-composition regression introduced in 4.0.5 when a model combines `HasSlug` with Laravel's `HasUuids` or `HasUlids`.
* Intentionally withdraw the automatic self-healing `resolveRouteBindingQuery()` support added in 4.0.5, for both `HasSlug` and `HasTranslatableSlug`. The associated Filament/query-lookup and scoped child-binding improvements are not retained. This recovery does not introduce a new opt-in API.
* Retain 4.0.4's normal self-healing route binding, canonical URLs and stale-key 308 redirects, including soft-deletable route binding.
* Add real consuming-model UUID/ULID regressions and restored-baseline scoped HTTP coverage; remove documentation and tests for the withdrawn query feature.

The complete `src/` tree and runtime dependency requirements match 4.0.4 exactly. PHP/Laravel support requirements are unchanged. The Spatie-hosted README images and all published release history are preserved; no existing tags or releases were moved or replaced.

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/4.0.5...4.0.6

## 4.0.5 - 2026-10-26

### What’s Changed

* Fix self-healing route keys returning 404 through `resolveRouteBindingQuery()`, including Filament record lookups and Laravel scoped child bindings, by @MohannadElemary in https://github.com/spatie/laravel-sluggable/pull/315 (fixes #314).
* Preserve supplied relationship constraints and global scopes. Support explicit, qualified and custom route key fields, translated slugs and custom separators.
* Query-based lookups accept stale keys without redirecting, so records remain resolvable after edits. Normal route binding retains its existing 308 redirects.
* Add regression coverage for wrong-parent rejection, soft-delete scopes, field selection and stale keys, and document query-based lookup behavior.
* Use the Spatie-hosted README ad image.

No PHP or Laravel requirements changed.

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/4.0.4...4.0.5

## 4.0.4 - 2026-10-17

### What’s Changed

* Fix self-healing URLs returning 404 on routes using `->withTrashed()` by @MohannadElemary in https://github.com/spatie/laravel-sluggable/pull/313 (fixes #312).
  
  Canonical URLs now resolve for both active and soft-deleted models on routes that allow trashed bindings. Stale slugs redirect to the canonical URL with 308; routes without `withTrashed()` continue to exclude deleted models.
  

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/4.0.3...4.0.4

## 4.0.3 - 2026-07-28

### What's Changed

* Fix unique slug generation when the slug or separator contains a `LIKE` wildcard (`_`, `%`, `\`) by @amrachraf6699 in https://github.com/spatie/laravel-sluggable/pull/311
  
  On drivers without a default `LIKE` escape character (SQLite), the slug-variant lookup silently matched nothing, so a separator like `_` caused suffixes to be reused (`foo_bar_1` twice instead of `foo_bar_2`).
  

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/4.0.2...4.0.3

## 4.0.2 - 2026-04-30

- Shorten the bundled Laravel Boost skill description so it loads in OpenAI Codex (1024 character limit).

## 4.0.1 - 2026-04-29

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/4.0.0...4.0.1

## 4.0.0 - 2026-04-27

v4 is mostly additive. Breaking changes are limited to minimum versions and a small handful of API removals. Full details in [UPGRADING.md](https://github.com/spatie/laravel-sluggable/blob/main/UPGRADING.md).

### Highlights

- **`#[Sluggable]` attribute** as a drop-in alternative to the `HasSlug` trait. Trait-based models keep working unchanged.
- **Self-healing URLs**: route keys that combine the slug with the primary key (`hello-world-5`) so renaming a model never breaks an existing link. Stale URLs return a `308` (was `301`) so `PUT`/`PATCH`/`DELETE` keep working.
- **Overridable actions**: swap the slug generator or self-healing URL builder/parser via `config/sluggable.php`.
- **Laravel Boost skill** bundled with the package for AI assistants.

### Breaking changes

- Minimum **PHP 8.3** and **Laravel 12**. `spatie/laravel-translatable` v6+ when using `HasTranslatableSlug`. Pest 4 / Testbench 10+ in your test suite.
- `skipGenerateWhen()` is now evaluated on every save instead of once. The `SlugOptions::\$skipGenerate` boolean is gone in favor of `\$skipGenerateWhen`.
- The closure-shaped options (`generateSlugsFrom`, `extraScope`, `usingSuffixGenerator`, `skipGenerateWhen`) are typed as `Closure`. Array/string callables need wrapping in a `fn`.
- `HasSlug` no longer keeps a `protected \$slugOptions` cache; override `generateSlugAction()` to inject custom behavior instead.
- Self-healing redirects default to `308 Permanent Redirect`.
- The `Sluggable` facade was renamed to `SelfHealing`.

See [UPGRADING.md](https://github.com/spatie/laravel-sluggable/blob/main/UPGRADING.md) for migration steps.

## 3.8.1 - 2026-03-23

### What's Changed

* Fix `preventOverwrite` for translatable slugs (#304)

Thanks to @jyrkidn for reporting and providing the initial fix in #302.

## 3.8.0 - 2026-02-21

### What's Changed

- Add Laravel 13 and PHP 8.5 support
- Drop Laravel 8/9 and PHP 8.0/8.1 (EOL)

## 3.7.5 - 2025-04-24

### What's Changed

* Also account for HasManyThrough / BelongsToMany relations by @mabdullahsari in https://github.com/spatie/laravel-sluggable/pull/291

### New Contributors

* @mabdullahsari made their first contribution in https://github.com/spatie/laravel-sluggable/pull/291

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.7.4...3.7.5

## 3.7.4 - 2025-02-28

### What's Changed

* Allow to generate custom suffixes by @josepdecid in https://github.com/spatie/laravel-sluggable/pull/289

### New Contributors

* @josepdecid made their first contribution in https://github.com/spatie/laravel-sluggable/pull/289

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.7.3...3.7.4

## 3.7.3 - 2025-02-20

### What's Changed

* Bump dependabot/fetch-metadata from 2.2.0 to 2.3.0 by @dependabot in https://github.com/spatie/laravel-sluggable/pull/287
* Laravel 12.x Compatibility by @laravel-shift in https://github.com/spatie/laravel-sluggable/pull/288

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.7.2...3.7.3

## 3.7.2 - 2024-12-30

### What's Changed

* Fix query for translatable slug by @andrii-trush in https://github.com/spatie/laravel-sluggable/pull/285

### New Contributors

* @andrii-trush made their first contribution in https://github.com/spatie/laravel-sluggable/pull/285

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.7.1...3.7.2

## 3.7.1 - 2024-12-23

### What's Changed

* Add explicit nullable type for additionalQuery parameter by @RomkaLTU in https://github.com/spatie/laravel-sluggable/pull/286

### New Contributors

* @RomkaLTU made their first contribution in https://github.com/spatie/laravel-sluggable/pull/286

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.7.0...3.7.1

## 3.7.0 - 2024-12-09

### What's Changed

* Changing reference to Laravel docs without Laravel version by @abishekrsrikaanth in https://github.com/spatie/laravel-sluggable/pull/274
* Bump dependabot/fetch-metadata from 1.6.0 to 2.1.0 by @dependabot in https://github.com/spatie/laravel-sluggable/pull/278
* Bump dependabot/fetch-metadata from 2.1.0 to 2.2.0 by @dependabot in https://github.com/spatie/laravel-sluggable/pull/281
* Add Fallback Locale and Additional Query Support to `findBySlug` by @mkeremcansev in https://github.com/spatie/laravel-sluggable/pull/284

### New Contributors

* @abishekrsrikaanth made their first contribution in https://github.com/spatie/laravel-sluggable/pull/274
* @mkeremcansev made their first contribution in https://github.com/spatie/laravel-sluggable/pull/284

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.6.0...3.7.0

## 3.6.0 - 2024-02-26

### What's Changed

* Bump dependabot/fetch-metadata from 1.4.0 to 1.5.1 by @dependabot in https://github.com/spatie/laravel-sluggable/pull/257
* Bump dependabot/fetch-metadata from 1.5.1 to 1.6.0 by @dependabot in https://github.com/spatie/laravel-sluggable/pull/261
* Bump actions/checkout from 3 to 4 by @dependabot in https://github.com/spatie/laravel-sluggable/pull/264
* Add laravel 11 support by @mokhosh in https://github.com/spatie/laravel-sluggable/pull/271

### New Contributors

* @mokhosh made their first contribution in https://github.com/spatie/laravel-sluggable/pull/271

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.5.0...3.6.0

## 3.5.0 - 2023-05-29

### What's Changed

- Bump dependabot/fetch-metadata from 1.3.5 to 1.3.6 by @dependabot in https://github.com/spatie/laravel-sluggable/pull/250
- Fix badge with `build` status in `README.md` by @gomzyakov in https://github.com/spatie/laravel-sluggable/pull/252
- Bump dependabot/fetch-metadata from 1.3.6 to 1.4.0 by @dependabot in https://github.com/spatie/laravel-sluggable/pull/255
- feat: add findBySlug alias by @IsraelOrtuno in https://github.com/spatie/laravel-sluggable/pull/256

### New Contributors

- @gomzyakov made their first contribution in https://github.com/spatie/laravel-sluggable/pull/252
- @IsraelOrtuno made their first contribution in https://github.com/spatie/laravel-sluggable/pull/256

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.4.2...3.5.0

## 3.4.2 - 2023-01-23

- update for Laravel 10

## 3.4.1 - 2022-12-07

### What's Changed

- Update README.md by @furiouskj in https://github.com/spatie/laravel-sluggable/pull/240
- composer allow-plugins config by @hotsaucejake in https://github.com/spatie/laravel-sluggable/pull/241
- Normalize composer.json by @patinthehat in https://github.com/spatie/laravel-sluggable/pull/247
- Add Dependabot Automation by @patinthehat in https://github.com/spatie/laravel-sluggable/pull/246
- Add PHP 8.2 Support by @patinthehat in https://github.com/spatie/laravel-sluggable/pull/245
- Bump actions/checkout from 2 to 3 by @dependabot in https://github.com/spatie/laravel-sluggable/pull/248
- Allow set slug suffix starting number by @Vediovis in https://github.com/spatie/laravel-sluggable/pull/249

### New Contributors

- @furiouskj made their first contribution in https://github.com/spatie/laravel-sluggable/pull/240
- @hotsaucejake made their first contribution in https://github.com/spatie/laravel-sluggable/pull/241
- @dependabot made their first contribution in https://github.com/spatie/laravel-sluggable/pull/248
- @Vediovis made their first contribution in https://github.com/spatie/laravel-sluggable/pull/249

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.4.0...3.4.1

## 3.4.0 - 2022-03-28

## What's Changed

- Converts Test cases to Pest tests by @marvin-wtt in https://github.com/spatie/laravel-sluggable/pull/223
- Add ability to skip the slug generation by a condition by @masterix21 in https://github.com/spatie/laravel-sluggable/pull/227

## New Contributors

- @masterix21 made their first contribution in https://github.com/spatie/laravel-sluggable/pull/227

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.3.1...3.4.0

## 3.3.1 - 2022-03-09

## What's Changed

- Add support for spatie/laravel-translatable:^6.0 by @mziraki in https://github.com/spatie/laravel-sluggable/pull/224

## New Contributors

- @mziraki made their first contribution in https://github.com/spatie/laravel-sluggable/pull/224

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.3.0...3.3.1

## 3.3.0 - 2022-01-13

- support Laravel 9

## 3.2.0 - 2021-12-15

## What's Changed

- Adds support for implicit route model binding with translated slugs by @marvin-wtt in https://github.com/spatie/laravel-sluggable/pull/213

## New Contributors

- @marvin-wtt made their first contribution in https://github.com/spatie/laravel-sluggable/pull/213

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.1.1...3.2.0

## 3.1.1 - 2021-12-13

## What's Changed

- Migrate to PHP-CS-Fixer 3.x by @shuvroroy in https://github.com/spatie/laravel-sluggable/pull/203
- Adds test case for replicate method by @eduarguz in https://github.com/spatie/laravel-sluggable/pull/212
- Fix Deprecation: currentSlug is null by @phh in https://github.com/spatie/laravel-sluggable/pull/218

## New Contributors

- @shuvroroy made their first contribution in https://github.com/spatie/laravel-sluggable/pull/203
- @eduarguz made their first contribution in https://github.com/spatie/laravel-sluggable/pull/212
- @phh made their first contribution in https://github.com/spatie/laravel-sluggable/pull/218

**Full Changelog**: https://github.com/spatie/laravel-sluggable/compare/3.1.0...3.1.1

## 3.1.0 - 2021-06-04

- add extra scope callback option (#201)

## 3.0.2 - 2021-05-07

- bugfix for updating slugs generated from a callback (#200)

## 3.0.1 - 2021-04-22

- update slug on non unique names (#195)

## 3.0.0 - 2021-03-01

- require PHP 8+
- drop support for PHP 7.x
- convert syntax to PHP 8
- move Exceptions to `Exceptions` folder to match structure of other packages

## 2.6.2 - 2021-03-20

- Added translatable slug overriding (#190)

## 2.6.1 - 2020-01-31

- fix Eloquent model checking (#186)

## 2.6.0 - 2020-10-28

- add `preventOverwrite`
- add support for PHP 8

## 2.5.2 - 2020-10-01

- fixed an incompatibility bug with postgresql uuid column (#173)

## 2.5.1 - 2020-09-07

- add support for Laravel 8

## 2.5.0 - 2020-06-15

- add helper trait to integrate with `laravel-translatable` #155

## 2.4.2 - 2020-04-20

- fix bug that causes empty slugs when dealing with multi-bytes chars (#152)

## 2.4.1 - 2020-04-09

- use method for retrieving incrementing status of the model (#151)

## 2.4.0 - 2020-03-03

- add support for Laravel 7, drop support for Laravel 6

## 2.3.0 - 2019-12-06

- drop support for anything below PHP 7.4 and Laravel 6

## 2.2.1 - 2019-09-16

- Changed: Updated Laravel 6 compatibility for future versions

## 2.2.0 - 2019-09-04

- Drop support for PHP 7.1
- Add support for Laravel 6.0

## 2.1.8 - 2019-06-08

- ensure slugs are unique when using soft deletes

## 2.1.7 - 2019-02-26

- Add support for Laravel 5.8

## 2.1.6 - 2018-02-14

- performance improvements

## 2.1.5 - 2018-01-10

- improve compatibility with json fields

## 2.1.4 - 2018-08-28

- add support for Laravel 5.7

## 2.1.3 - 2018-02-15

- fix for models with non incrementing primary keys

## 2.1.2 - 2018-02-08

- Support Laravel 5.6

## 2.1.1 - 2017-01-28

- improve compatibility with Lumen

## 2.1.0 - 2017-09-13

- add `usingLanguage`

## 2.0.0 - 2017-08-31

- add support for Laravel 5.5, drop support for all older versions of the framework

## 1.5.2 - 2018-05-08

- make compatible with PHP 7.2

## 1.5.1 - 2017-08-19

- fix bugs when using a custom separator

## 1.5.0 - 2017-04-13

- add `usingSeparator()`

## 1.4.1 - 2017-04-11

- ignore global scopes when determining a unique slug

## 1.4.0 - 2017-01-24

- add support for Laravel 5.4

## 1.3.0 - 2016-11-14

- add `doNotGenerateSlugsOnCreate` and `doNotGenerateSlugsOnUpdate`

## 1.2.0 - 2016-06-13

- Added the ability to generate slugs from a callable

## 1.1.0 - 2016-01-24

- Allow custom slugs

## 1.0.2 - 2016-01-12

- Fix bug when creating slugs from null values

## 1.0.1 - 2015-12-27

- Fix Postgres bug

## 1.0.0 - 2015-12-24

- Initial release
