# Upgrading

## Table of contents

- [Unreleased](#unreleased)
- [To 1.10.2](#to-1102)
- [To 1.10.1](#to-1101)
- [To 1.10.0](#to-1100)
- [To 1.9.0](#to-190)
- [To 1.8.3](#to-183)
- [To 1.8.2](#to-182)
- [To 1.8.1](#to-181)
- [To 1.8.0](#to-180)
- [To 1.7.0](#to-170)
- [To 1.6.3](#to-163)
- [To 1.6.2](#to-162)
- [To 1.6.1](#to-161)
- [From 1.5.0 to 1.6.0](#from-150-to-160)
- [From 1.4.4 to 1.5.0](#from-144-to-150)
- [From 1.4.3 to 1.4.4](#from-143-to-144)
- [From 1.4.3 to 1.4.4](#from-143-to-144-1)
- [To 1.4.3](#to-143)
- [To 1.4.2](#to-142)
- [To 1.4.1](#to-141)
- [To 1.4.0](#to-140)
  - [Twig Extra Bundle (REQ-TWIG-004)](#twig-extra-bundle-req-twig-004)
  - [Twig-CS-Fixer (maintainers)](#twig-cs-fixer-maintainers)
- [Current compatibility baseline](#current-compatibility-baseline)
- [Public API reminders](#public-api-reminders)
- [1.3.0 (2026-07-29)](#130-2026-07-29)
- [1.2.0 (2026-07-16)](#120-2026-07-16)
- [1.1.1 (2026-07-16)](#111-2026-07-16)
- [1.1.0 (2026-07-09)](#110-2026-07-09)
- [1.0.2 (2026-07-02)](#102-2026-07-02)
- [1.0.1 (2026-04-15)](#101-2026-04-15)
- [1.0.0 (2026-04-01)](#100-2026-04-01)
- [Breaking changes](#breaking-changes)

## Unreleased

## To 1.10.2

From **1.10.1**:

```bash
composer update nowo-tech/otp-input-bundle
```

## To 1.10.1

From **1.10.0**:

```bash
composer update nowo-tech/otp-input-bundle
```

## To 1.10.0

From **1.9.0**:

```bash
composer update nowo-tech/otp-input-bundle
```

## To 1.9.0

From **1.8.3**:

```bash
composer update nowo-tech/otp-input-bundle
```

Target **1.9.0** (from 1.8.x): `composer update nowo-tech/otp-input-bundle`, then `php bin/console assets:install`
(the JS changed). Nothing else to do if you use the bundle themes.

**What changes in the markup.** The named field is no longer `type="hidden"`: it is a visible text input (no-JS
fallback, class `nowo-otp-input__fallback`, `data-nowo-otp-fallback="1"`) and the boxes group sits in a new
class-less `<div data-nowo-otp-boxes="1" hidden>` wrapper (CSS with a child combinator such as
`nowo-otp-input > .my-gap` must become a descendant selector). The field gets `maxlength` = 2 × `length` (room for
`123 456`; the server keeps `length` characters); pass `attr: {maxlength: ...}` to change it. `otp-input.js` switches
the field to `type="hidden"`, removes `hidden` from the boxes and sets `data-nowo-otp-init="1"` on the host; no
stylesheet rule is involved. Without the script (or with JavaScript off) users type the code in the field;
the submitted value is the same.

- **You load `otp-input.js` on every page with the field** (required before, too): nothing changes for users with
  JavaScript, except that the field can show briefly before the boxes replace it. Loading the script early (in
  `<head>` with `defer`) reduces that flash. Do not hide the fallback field with CSS until init: when the script
  never runs (CSP, ad blocker, missed `assets:install`, an earlier JS error) it is the only way to enter the code.
- **You override `nowo_otp_input_widget`** in your own form theme (or override `otp_input_theme.html.twig` under
  `templates/bundles/NowoOtpInputBundle/`): your markup keeps working unchanged (hidden named input + visible boxes are
  left as they are by the script), but it has no no-JS fallback. To get it, merge the 1.9.0 block: render the named
  field with `{{ form_widget(form, {type: 'text', value: ..., attr: ...}) }}` from inside the block (it renders the
  parent text widget of your theme, so REQ-TWIG-005 holds), wrap the `[data-nowo-otp-render-target]` group in
  `<div data-nowo-otp-boxes="1" hidden>` and give each box an `id` (`{{ id }}_digit_N`) and an `aria-label`.
  Convention (shared with AuthKit): field visible and boxes `hidden` in the server markup; the script removes
  `hidden` from the boxes, switches the field to `type="hidden"` and sets `data-nowo-otp-init="1"`.
- **You select the field with `input[type="hidden"]`** in your own JS or tests: select it with
  `input[data-controller~="nowo-otp-input"]` (or by `name`) instead; it is only hidden after the script runs.
- **Foundation themes**: `form_theme: foundation_5_layout.html.twig` / `foundation_6_layout.html.twig` work now
  (they crashed before).

## To 1.8.3

From **1.8.2**:

```bash
composer update nowo-tech/otp-input-bundle
```

## To 1.8.2

From **1.8.1**:

```bash
composer update nowo-tech/otp-input-bundle
```

## To 1.8.1

From **1.8.0**:

```bash
composer update nowo-tech/otp-input-bundle
```

## To 1.8.0

From **1.7.0** — asset prepend guarded, accessible digit group label, vitest 4.

```bash
composer update nowo-tech/otp-input-bundle
```

- `symfony/asset` is now a required dependency (Composer installs it). No configuration change.
- The digit boxes wrapper now renders `role="group"` and `aria-label="{{ 'otp.placeholder'|trans }}"` (field `translation_domain`, default `NowoOtpInputBundle`). If you override the `nowo_otp_input_widget` block, add the same attributes for accessibility; override the `otp.placeholder` key to change the text.

## To 1.7.0

From **1.6.3** — SMS one-time-code autofill fills every box; placeholder rendered; strict form_theme; Symfony >=6.4.

```bash
composer update nowo-tech/otp-input-bundle
php bin/console assets:install
```

- Custom themes overriding `nowo_otp_input_widget` should copy the first-box pattern (`autocomplete="one-time-code"` without `maxlength` on the first input only).
- Unknown `form_theme` values are rejected; Symfony 6.4 is the minimum.

## To 1.6.3

From **1.6.2** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/otp-input-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.6.2

From **1.6.1** — dependency updates and demo Playwright e2e (REQ-DEMO-013).

```bash
composer update nowo-tech/otp-input-bundle
```

No breaking changes. No application upgrade steps.

## To 1.6.1

From **1.6.0** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/otp-input-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

This document describes upgrade notes for `OtpInputBundle`.

## From 1.5.0 to 1.6.0

Confirmed compatible with FrankenPHP **worker** mode when the host runs with **`FRANKENPHP_RESET_KERNEL=false`** (sticky Kernel). See [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md).

No application code or `nowo_otp_input` configuration changes are required.

```bash
composer update nowo-tech/otp-input-bundle
```

## From 1.4.4 to 1.5.0

The default form theme now wraps the widget in `<nowo-otp-input>`. Include the same `otp-input.js` asset as before. Custom theme overrides that copied `otp_input_theme.html.twig` should switch the outer `<div>` to `<nowo-otp-input>` (legacy `data-nowo-otp-container="1"` wrappers still initialize).

```bash
composer update nowo-tech/otp-input-bundle
php bin/console assets:install
```

## From 1.4.3 to 1.4.4

Review the [CHANGELOG](CHANGELOG.md) entry. PHP **8.2+** may now be required.

```bash
composer update nowo-tech/otp-input-bundle
```

## From 1.4.3 to 1.4.4

Review the [CHANGELOG](CHANGELOG.md) entry. PHP **8.2+** may now be required.

```bash
composer update nowo-tech/otp-input-bundle
```

## To 1.4.3

From **1.4.2** — No application upgrade steps (dev/demo frontend Dependabot bumps only).

```bash
composer update nowo-tech/otp-input-bundle
```

## To 1.4.2

From **1.4.1** — No application upgrade steps.

```bash
composer update nowo-tech/otp-input-bundle
```

## To 1.4.1

From **1.4.0** — No application upgrade steps. **Demos only:** Hot Reload Bundle `^1.4` (FrankenPHP Mercure/`hot_reload`, `dev`/`test`).

```bash
composer update nowo-tech/otp-input-bundle
```

## To 1.4.0

From **1.3.0** — Adds required Twig Extra (REQ-TWIG-004) and Twig-CS-Fixer. Register TwigExtraBundle if Flex did not.

```bash
composer update nowo-tech/otp-input-bundle
php bin/console cache:clear
```

### Twig Extra Bundle (REQ-TWIG-004)

Hosts that render this bundle's Twig templates must install:

```bash
composer require twig/extra-bundle twig/string-extra
```

and enable `Twig\Extra\TwigExtraBundle\TwigExtraBundle`. Flex recipes usually register it automatically.

### Twig-CS-Fixer (maintainers)

Package maintainers: `composer twig:lint` / `composer twig:fix` use `.twig-cs-fixer.php` over `src/` (and `templates/` when present).

## Current compatibility baseline

- PHP: `>=8.1 <8.6`
- Symfony components: `^6.0 || ^7.0 || ^8.0`

## Public API reminders

- Main form type: `Nowo\OtpInputBundle\Form\OtpType`
- Root config key: `nowo_otp_input`
- Config options:
  - `length` (3..12, default `6`)
  - `numeric_only` (default `true`)
  - `uppercase` (default `true`)
  - `form_theme` (default `form_div_layout.html.twig`)
- Asset package name: `nowo_otp_input` (maps to `/bundles/nowootpinput`)

## 1.3.0 (2026-07-29)

**Recommended:** load the OTP script with the named asset package:

```twig
<script src="{{ asset('otp-input.js', 'nowo_otp_input') }}"></script>
```

Hard-coded paths such as `/bundles/nowootpinput/otp-input.js` still work after `assets:install`, but the package name is the supported integration.

No changes are required to `nowo_otp_input` YAML configuration or `OtpType` form options when upgrading from `1.2.0`.

Demo maintainers: set `FRANKENPHP_MODE=worker|classic` in `demo/symfony8/.env` and recreate the container after changing it.

## 1.2.0 (2026-07-16)

The Symfony 7 demo (`demo/symfony7`) was removed. For local demos use `demo/symfony8` only (`make -C demo up-symfony8` or `make -C demo/symfony8 up`).

The Packagist package still supports Symfony `^6.0 || ^7.0 || ^8.0`. No application code or configuration changes are required when upgrading from `1.1.1`.

## 1.1.1 (2026-07-16)

Repository hygiene and contributor tooling only (Code of Conduct, REQ-GIT-001 git hooks/CI, docs). The bundle API, configuration, and runtime behaviour are unchanged. Upgrade from `1.1.0` with no application code changes.

## 1.1.0 (2026-07-09)

New bundled translation locales (**de**, **fr**, **it**, **nl**, **pt**) and corrected Spanish placeholder. Enable Symfony Translator in your app as usual; no configuration or code changes required beyond upgrading the package version.

Repository-only additions (Spec Kit baseline, CodeRabbit, CI workflow bumps) do not affect the bundle API or runtime behaviour.

## 1.0.2 (2026-07-02)

Repository, CI, demo, and Makefile tooling only (`update-deps`, demo Symfony bumps, CI matrix). The bundle API, configuration, and runtime behaviour are unchanged. Upgrade from `1.0.1` with no application code changes.

## 1.0.1 (2026-04-15)

Repository and demo tooling only (CI, Dependabot groups, Copilot guidelines, demo Docker DNS and translation ignores). The bundle API, configuration, and runtime behaviour are unchanged. Upgrade from `1.0.0` with no application code changes.

## 1.0.0 (2026-04-01)

Initial public release. There is no earlier tagged version to migrate from.

If you adopted code from an older scaffold that used another bundle name, ensure your app references `Nowo\OtpInputBundle\NowoOtpInputBundle`, `nowo_otp_input` configuration, and `OtpType` as described in [Installation](INSTALLATION.md) and [Configuration](CONFIGURATION.md).

## Breaking changes

No breaking changes are documented after `1.0.0`.

When a future release introduces BC breaks, this file will include:

- affected version
- old behavior vs new behavior
- migration steps
