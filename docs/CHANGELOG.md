# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.10.2] - 2026-12-13](#1102---2026-12-13)
- [[1.10.1] - 2026-11-26](#1101---2026-11-26)
- [[1.10.0] - 2026-11-23](#1100---2026-11-23)
- [[1.9.0] - 2026-11-16](#190---2026-11-16)
- [[1.8.3] - 2026-10-25](#183---2026-10-25)
- [[1.8.2] - 2026-10-21](#182---2026-10-21)
- [[1.8.1] - 2026-10-20](#181---2026-10-20)
- [[1.8.0] - 2026-10-13](#180---2026-10-13)
- [[1.7.0] - 2026-10-13](#170---2026-10-13)
- [[1.6.3] - 2026-10-13](#163---2026-10-13)
- [[1.6.2] - 2026-10-09](#162---2026-10-09)
- [[1.6.1] - 2026-09-27](#161---2026-09-27)
- [[1.6.0] - 2026-09-24](#160---2026-09-24)
- [[1.5.0] - 2026-09-03](#150---2026-09-03)
- [[1.4.4] - 2026-08-24](#144---2026-08-24)
- [[1.4.3] - 2026-08-20](#143---2026-08-20)
- [[1.4.2] - 2026-08-19](#142---2026-08-19)
- [[1.4.1] - 2026-08-18](#141---2026-08-18)
- [[1.4.0] - 2026-08-04](#140---2026-08-04)
- [[1.3.0] - 2026-07-29](#130---2026-07-29)
- [[1.2.0] - 2026-07-16](#120---2026-07-16)
- [[1.1.1] - 2026-07-16](#111---2026-07-16)
- [[1.1.0] - 2026-07-09](#110---2026-07-09)
- [[1.0.2] - 2026-07-02](#102---2026-07-02)
- [[1.0.1] - 2026-04-15](#101---2026-04-15)
- [[1.0.0] - 2026-04-01](#100---2026-04-01)

## [Unreleased]

## [1.10.2] - 2026-12-13

### Changed

- PHP 8.6: `composer.json` allows PHP below 8.7 (was below 8.6). CI adds a forward-compatibility workflow with a
  PHP 8.6 cell and a Symfony 8.2 cell (stable Symfony 8.2.0).
- Demo: Symfony 8.2.

[1.10.2]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.10.2

## [1.10.1] - 2026-11-26

### Fixed

- The `📦 [name] script loaded` console banner now prints once per page, even when the script is loaded twice: per-name once-guard (a `Set` on `globalThis`) in `logger.ts`, with a Vitest test and rebuilt assets (REQ-ASSETS-005).

[1.10.1]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.10.1

## [1.10.0] - 2026-11-23

### Changed

- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. The demo stylesheet (`public/demo.css`) is gone; the submitted value shows as a shell flash (translated in the controller). Demo only, no bundle change.
- Demo: aligned with UiKit (masthead menu with `demo-nav-*` test id and the UiKit theme toggle, `· Symfony 8` brand and title suffix). `demo.css` stays: it only sizes the bundle's own OTP digit boxes, which UiKit has no component for.
- **Console**: the script-loaded line of `otp-input.js` now reads `📦 [otp-input] script loaded, build: 2026-11-23 14:05 UTC`: a readable UTC build time instead of the opaque source hash. The time comes from the committed `build-info.json` (`{sourceHash, builtAt}`): the source hash stays the change detector, `builtAt` is reused while the sources are unchanged and renewed only when they change, so rebuilding unchanged sources never rewrites the committed assets (no wall-clock stamp, no git date).

### Documentation

- Demo screenshots (`docs/images/demo/overview.webp`, `interaction.webp`) are re-captured as the full demo frame (masthead, widget, WebProfiler toolbar) from the UiKit demo, and `screenshots.spec.ts` clips the frame instead of the bare card (REQ-DEMO-013).
- Spec Kit baseline maps all 35 tracked `src/` files (two Vitest files of 1.9.0); `spec.md` gains User Story 5, FR-UI-004 (no-JS fallback) and FR-I18N-002 (REQ-SPECKIT-001/003).
- `docs/SECURITY.md`: AI audit row matches the monorepo record (Pass good, re-audit 2026-09-28; 1.7.0–1.9.0 await a delta re-audit).

### Changed (demo)

- Demo `.gitignore` ignores `/.pnpm-store` (REQ-GITIGNORE-003); `demo-screenshots` help names WebP; unused `NowoIconSelectorBundle` demo translations removed.

### Added

- **Console**: quiet switch for the script-loaded line: `<html data-nowo-console="quiet">` or `globalThis.NOWO_CONSOLE = 'quiet'` prints nothing. The default is unchanged.

[1.10.0]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.10.0

## [1.9.0] - 2026-11-16

Target **1.9.0**: `OtpType` works without JavaScript. No BC break for hosts that use the bundle themes; see
[UPGRADING](UPGRADING.md#to-190) if you override `nowo_otp_input_widget`.

### Added

- **No-JS fallback (progressive enhancement).** The server-rendered field is now a real, named, single text input
  (same `name` and `id` as the former hidden input, `inputmode="numeric"`/`"text"`, `autocomplete="one-time-code"`,
  `maxlength` = 2 × `length`, `data-nowo-otp-fallback="1"`), so the code can be typed and submitted with JavaScript
  off. The loose `maxlength` leaves room for separators (`123 456`, `123-456`); the server drops them and keeps
  `length` characters, as before. The submitted value and the server-side handling are unchanged. The field is
  rendered by the host theme's own text widget (`form-control` on Bootstrap, `nowo-ui-input` on UiKit, …), with the
  class `nowo-otp-input__fallback`; host `attr` values (`maxlength`, `autocomplete`, `inputmode`, `class`,
  `placeholder`, …) win over the defaults without duplicate attributes.
- The digit boxes are still server-rendered, inside a new class-less wrapper `<div data-nowo-otp-boxes="1" hidden>`
  around the `[data-nowo-otp-render-target]` group (not displayed, not focusable, not exposed to assistive
  technology; class-less so that host CSS on `gap_class`, e.g. `display: flex`, cannot override `hidden`).
  `otp-input.js` copies anything typed before it ran into the boxes, switches the named input to `type="hidden"`,
  removes `hidden` from the boxes, points the visible `<label>` at them (group `aria-labelledby`, label `for` → first
  box) and moves `autofocus` to the first empty box. Showing and hiding depend on the `hidden` attribute and the input
  type only, never on a stylesheet rule. The host element carries `data-nowo-otp-init="1"` from then on: this
  attribute is now a **stable API** for CSS.
- Accessibility: every box has a translated `aria-label` (`otp.digit_label`, "Character 1 of 6"); help and error ids
  (`aria-describedby`) and `aria-invalid` are rendered on the fallback field and on the boxes (first box: description;
  every box: invalid state), with Symfony 6.4 and 7.x/8.x form rows.
- Translation key `otp.digit_label` in the 7 bundle locales.

### Changed

- Demo uses the UiKit base style and FormKit forms (REQ-DEMO-014/015).
- Docs (REQ-TWIG-001): USAGE states the override freeze rule (an application file at the override path always wins
  and does not pick up vendor changes until removed or merged), the upgrade-safe alternatives and how to recover the
  vendor template, with the table of overridable templates.
- Docs: new USAGE section "Using it from a DDD / hexagonal application" (where the bundle sits in a hexagonal host,
  the ports, events and DTOs to build an anti-corruption layer on, and the known limitations).
- Docs: new USAGE section "Without JavaScript (progressive enhancement)".

### Fixed

- The digit group `aria-label` showed the literal `otp.placeholder` when the field used another
  `translation_domain` (e.g. AuthKit passes its own domain for the field label) or `translation_domain: false`. The
  bundle's own labels are now always translated with the `NowoOtpInputBundle` domain, with an English fallback when
  the application has no translator.
- `form_theme: foundation_5_layout.html.twig` / `foundation_6_layout.html.twig` crashed ("cannot be used as a trait"):
  Symfony's Foundation layouts extend `form_div_layout` and cannot be `use`d. Both bundle variants now use the default
  OTP theme only (the OTP field renders through the host theme anyway).

### Tests

- No-JS fallback: render tests for the fallback markup, a11y wiring, host attributes and every theme variant;
  `NoJsSubmissionTest` reads the form with DomCrawler and posts the plain field to the kernel (no JavaScript); the
  kept-alive worker test (kernel reset false) also checks the fallback field and the per-locale box labels; Vitest
  for the enhancement; Playwright runs with JavaScript on, off and with `otp-input.js` blocked (codes typed with a
  space or a dash, Tailwind v4-like `[hidden]` layer + `display: flex` gap class), with an axe WCAG 2 A/AA scan of
  both markups.
- Tests (REQ-RUNTIME-002): `WorkerKeptAliveKernelTest` renders and submits a host form with `OtpType` 1000 times in ONE
  kernel without any reset, alternating two inputs and locales, and asserts no state carries over and flat memory.
  `docs/FRANKENPHP-WORKER-AUDIT.md` refreshed (version, test, reset-false statement, rule 7).
- Dev dependencies: `symfony/css-selector` (DomCrawler CSS filters in tests), `symfony/translation` (translated
  labels in the worker kernel); demo e2e: `@axe-core/playwright`.
- CI: the coverage run is now `composer test-coverage-100` (new script, `.scripts/check-coverage.php`), so a pull
  request that drops statement or element coverage below **100%** fails the build; before, nothing in CI checked a
  threshold. The suite is already at 100%.

[1.9.0]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.9.0

## [1.8.3] - 2026-10-25

Reproducible JS bundle: the build stamp is a hash of the sources instead of the build time. See [UPGRADING](UPGRADING.md#to-183).

### Changed

- **Assets:** reproducible bundle build. `__OTP_INPUT_BUILD_TIME__` now holds a build id (a hash of the TypeScript/CSS sources and `pnpm-lock.yaml`) instead of the build time, so rebuilding unchanged sources (`make assets`, `make release-check`) no longer rewrites the committed JS; the console line reads `script loaded, build: <id>`.
- Demo: `otp_demo/show.html.twig` renders the form through the child loop instead of `form_row(form.otp)` (REQ-TWIG-003).

[1.8.3]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.8.3

## [1.8.2] - 2026-10-21

Makefile help and release-check chain, TypeScript coverage gate, demo smoke HTTP 200, CoversClass attributes. See [UPGRADING](UPGRADING.md#to-182).

### Changed

- Makefile: new `help` target (default goal) in the canonical block order (REQ-MAKE-001); `release-check` runs sequentially from `ensure-up` and adds `check-no-raw-html-form` and `validate-translations` (REQ-MAKE-002).
- `validate-translations` also checks translation key parity across the 7 bundle locales and the demo locales (REQ-MAKE-004).
- TypeScript coverage gate: Vitest thresholds of 90% and a CI `frontend` job; new tests for keyboard edge cases, invalid input, uppercase mode, the DOM observer and the custom element registry guard (lines 100%, branches 97.33%) (REQ-TEST-003 / REQ-TEST-007).
- PHPUnit tests use `#[CoversClass]` attributes instead of `@covers` docblocks (REQ-TEST-010).
- Demo smoke follows redirects and requires a final HTTP 200; new `Demo smoke` workflow (tags, weekly, manual) (REQ-TEST-011).
- The form type relies on autoconfigure for its `form.type` tag (REQ-SF-003).
- `composer.json`: homepage and support URLs use the real repository slug `OTPInputBundle`; `support.docs` added (REQ-PKG-004 / REQ-DOCS-014).
- Demo port aligned on 8072 everywhere (compose default, smoke fallback, docs) (REQ-DEMO-005).

### Fixed

- Demo `make up` installs Composer dependencies in a one-off container before starting FrankenPHP, so a fresh checkout no longer crash-loops the worker on a missing `vendor/` (the smoke failed with HTTP 000).
- `pnpm install --frozen-lockfile` works again: the `vite` override is scoped to `vite@<6.4.3`.
- `.scripts/check-no-cursor-coauthor.sh` also runs inside git worktrees (`.git` file instead of directory).

[1.8.2]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.8.2

## [1.8.1] - 2026-10-20

Dependency refresh (bundle and demos), php-cs-fixer ParallelConfig(2). See [UPGRADING](UPGRADING.md#to-181).

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19); shipped assets rebuilt.
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- Documentation: wave-1 REQ compliance — GitHub links use the real repository slug `OTPInputBundle`, README GitHub stars + Coverage badges and canonical FrankenPHP claim, README documentation list order, canonical issue and pull request templates, CONTRIBUTING Cursor Agent settings (REQ-IDE-006), tables of contents, DEMO-FRANKENPHP development/production/troubleshooting sections, commented demo `.env.example`, demo compose project name `otp-input-bundle-demo-symfony-8`, Spec Kit inventory refresh (33/33).

[1.8.1]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.8.1

## [1.8.0] - 2026-10-13

### Fixed

- The asset package prepend (`framework.assets.packages.nowo_otp_input`) is now guarded by `class_exists(Symfony\Component\Asset\Package)`, and `symfony/asset` is declared in `require`; previously an app without `symfony/asset` failed to boot.
- The documented `otp.placeholder` translation is now used: it labels the digit boxes group (`role="group"` + translated `aria-label`, field `translation_domain`) for screen readers.

### Changed

- Development: `vitest` and `@vitest/coverage-v8` upgraded to 4.x.

[1.8.0]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.8.0

## [1.7.0] - 2026-10-13

### Fixed

- SMS / one-time-code autofill now fills the whole code. Only the first box carries `autocomplete="one-time-code"` (without `maxlength`), the other boxes use `autocomplete="off"` + `maxlength="1"`, and multi-character input on any box (autofill, IME, drag & drop) is spread across the boxes like a paste. Previously every box advertised `one-time-code` with `maxlength="1"`, so autofill only kept the first digit.
- The `placeholder_char` option is now rendered as the `placeholder` attribute of every box (it was exposed to Twig but never used).

### Changed

- `form_theme` is now an enum: unknown values are rejected at config time (they used to fall back silently to `form_div_layout.html.twig`).
- Minimum Symfony version raised from 6.0 to **6.4** (`^6.4 || ^7.0 || ^8.0`); CI now also tests Symfony 6.4.

[1.7.0]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.7.0

## [1.6.3] - 2026-10-13

### Changed

- Development: `composer.json` pins `config.platform.php` to 8.2.0 so the committed lock stays installable on the minimum PHP; CI overrides the platform per matrix cell.

### Dependencies

- `happy-dom` 20.14.5 → 20.14.6 (frontend tooling; #64).
- `vite` 8.3.2 → 8.3.4 (frontend tooling; #65).
- `@types/node` 26.6.4 → 26.6.5 (frontend tooling; #66).

[1.6.3]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.6.3

## [1.6.2] - 2026-10-09

### Added

- **REQ-DEMO-013:** Playwright e2e under `demo/symfony8/e2e/` (`make test-e2e`), `demo-screenshots` target, and README gallery cropped to <nowo-otp-input> (`docs/images/demo/overview.png`, `interaction.png`).

### Changed

- Stopped tracking `.twig-cs-fixer.cache` (now in `.gitignore`).

### Dependencies

- Bundle lock: Symfony 7.4 components -> v7.4.20, `twig/twig` v3.30.0, polyfills v1.43.
- Dev tooling: `phpstan/phpstan` 2.3.1, `phpstan/phpstan-phpunit` 2.1.1, `phpstan/phpstan-symfony` 2.1.0, `rector/rector` 2.7.0, `phpunit/phpunit` 11.5.57, `friendsofphp/php-cs-fixer` 3.95.27, `igor-php/igor-php` ^0.10 (v0.10.1), `nowo-tech/phpstan-frankenphp` v1.2.3.
- JS dev: Vite 8.3.2, `@types/node` 26.6.4.
- Demo (Symfony 8): Symfony v8.1.8, `twig/twig` v3.30.0, `twig/extra-bundle` v3.29.0, `nowo-tech/hot-reload-bundle` v1.5.5, `nowo-tech/twig-inspector-bundle` v1.1.7.

[1.6.2]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.6.2

## [1.6.1] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

[1.6.1]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.6.1

## [1.6.0] - 2026-09-24

### Added

- FrankenPHP worker audit for sticky Kernel (`FRANKENPHP_RESET_KERNEL=false`): [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md) — verdict **100% compatible** (Scenario B).
- Unit regression `OtpTypeTest::testSharedInstanceDoesNotLeakOptionsAcrossConsecutiveBuilds` (shared form type across consecutive builds without `services_resetter`).

### Changed

- PHPStan includes `ruleset-worker-strict.neon` and `ruleset-hardening.neon` (in addition to classic).
- README / demo docs: claim **100% compatible** with worker + `reset_kernel: false` (REQ-FP-001).
- Spec Kit baseline notes and code inventory date synced for FrankenPHP guarantee.

### Notes

- **No API or configuration changes** for integrators. Hosts may run FrankenPHP workers with `FRANKENPHP_RESET_KERNEL=false` without bundle-specific reset hooks.

[1.6.0]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.6.0

## [1.5.0] - 2026-09-03

### Changed

- **Web Component:** the form theme now renders `<nowo-otp-input>` (light DOM). `otp-input.js` defines the custom element and keeps initializing legacy `[data-nowo-otp-container="1"]` hosts.
- **Deps (dev):** bump `rector/rector`, `friendsofphp/php-cs-fixer`, `@types/node`, `happy-dom`; refresh Composer lockfiles.

### Notes

- Integrators: include the same `otp-input.js` asset. Custom theme overrides that copied `otp_input_theme.html.twig` should use `<nowo-otp-input>` as the outer host (legacy wrappers still work).

[1.5.0]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.5.0

## [1.4.4] - 2026-08-24

### Changed

- Raise minimum PHP to **8.2** and sync README badge (REQ-SF-001).
- **Assets:** English JSDoc on TypeScript sources (REQ-ASSETS-002).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).

### Notes

- **No API or configuration changes** for integrators unless noted above.

[1.4.4]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.4.4

## [1.4.3] - 2026-08-20

### Security

- **Dev/demo frontend:** bump `vitest` to **^3.2.6** (Critical advisory); pnpm overrides for `vite` ≥6.4.3, `postcss`, `nanoid`, `brace-expansion@>=4`.

## [1.4.2] - 2026-08-19

### Security

- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

## [1.4.1] - 2026-08-18

### Changed

- **Demos:** pin `nowo-tech/hot-reload-bundle` to `^1.4` with FrankenPHP Mercure/`hot_reload` (`dev`/`test` only).

[1.4.1]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.4.1

## [1.4.0] - 2026-08-04

### Added
- **REQ-TWIG-004:** require `twig/extra-bundle` + `twig/string-extra`; `make check-twig-extra` in `release-check`; demos register `TwigExtraBundle`.
- **Twig-CS-Fixer:** `vincentlanglet/twig-cs-fixer`, `.twig-cs-fixer.php`, `composer twig:lint` / `twig:fix`.

### Changed

### Fixed

### Removed

[1.4.0]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.4.0

## [1.3.0] - 2026-07-29

### Added

- Named Symfony asset package `nowo_otp_input` (`base_path` `/bundles/nowootpinput`) via DI `prepend` when FrameworkBundle is present.
- FrankenPHP worker-mode friendliness: README banner, `nowo-tech/phpstan-frankenphp` rulesets (classic + worker).
- Demo `FRANKENPHP_MODE` (`worker` / `classic`) with entrypoint switching; FrankenPHP PHP 8.5 demo image.
- `make demo-smoke` / `demo/Makefile` `release-verify` (HTTP smoke before teardown).
- `make coverage-check` (fail under 99% PHP coverage) and `make check-open-prs`.
- Dependabot npm ecosystem for Vite/TypeScript assets.
- Docs: asset package usage, Twig template overrides, translation overrides, demo mode switching.

### Changed

- README: declare FrankenPHP worker-mode friendly (replaces previous “not supported” note).
- CI / PHPUnit: `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0`.
- Makefile: prefer Docker Compose V2; optional `-include` for monorepo `update-deps` helpers; `release-check` runs `check-open-prs` and `coverage-check`.
- PHP-CS-Fixer: `fully_qualified_strict_types.import_symbols`.

## [1.2.0] - 2026-07-16

### Removed

- Demo application `demo/symfony7` (Symfony 7). Use `demo/symfony8` instead.

### Changed

- Demo aggregate Makefile and [Demo notes](DEMO-FRANKENPHP.md): only `demo/symfony8` remains.
- Demo dependency lock / `config/reference.php` sync for `demo/symfony8`.

## [1.1.1] - 2026-07-16

### Added

- [Contributor Covenant Code of Conduct](../CODE_OF_CONDUCT.md).
- [GitHub Actions CI requirements](GITHUB_CI.md) documenting **REQ-GIT-001** (no Cursor co-author trailers).
- Git hooks (`.githooks/commit-msg`), Makefile targets (`setup-hooks`, `check-no-cursor-coauthor`, `strip-cursor-coauthor-from-history`), and CI job `git-hygiene`.
- Cursor rule `.cursor/rules/01-git-commits.mdc` (always apply).

### Changed

- `release-check` runs `check-no-cursor-coauthor` first.
- Contributing and Release docs: hook setup and post-tag hygiene notes.
- README: links to Code of Conduct and GitHub CI docs.
- Composer lock sync (bundle and demos).

## [1.1.0] - 2026-07-09

### Added

- Bundle translations for **German**, **French**, **Italian**, **Dutch**, and **Portuguese** (`NowoOtpInputBundle.{de,fr,it,nl,pt}.yaml`).
- [GitHub Spec Kit](SPEC-KIT.md) manual, baseline spec ([`specs/001-baseline/`](../../specs/001-baseline/)), Cursor Agent skills (`.cursor/skills/speckit-*`), and `.specify/` scaffolding.
- CodeRabbit integration (`.coderabbit.yaml`, `.github/workflows/coderabbit.yml`).

### Changed

- Spanish placeholder translation corrected (`Introduce el código OTP`).
- [Spec-driven development](SPEC-DRIVEN-DEVELOPMENT.md): user stories aligned with OTP product scope; Spec Kit layer and maintainer workflow.
- README: link to Spec Kit documentation.
- Demo Dockerfiles (`symfony7`, `symfony8`): install PHP `intl` extension for locale-aware demos.
- CI / release workflows: `codecov/codecov-action` v6, `softprops/action-gh-release` v3, `actions/github-script` v9.

### Fixed

## [1.0.2] - 2026-07-02

### Added

- Makefile `update-deps` at bundle root and `update-deps-all` / per-demo `update-deps` (REQ-MAKE-008) to update Composer dependencies in the bundle and demos.
- [Spec-driven development](SPEC-DRIVEN-DEVELOPMENT.md): product scope, user stories, and `REQ-*` traceability conventions.
- CI matrix entries for Symfony **7.4** and **8.1** (alongside 7.0 and 8.0).

### Changed

- `composer.json`: corrected `homepage` and `support` repository URLs.
- README: Symfony compatibility badge wording; link to spec-driven development doc.
- Demo **symfony7**: Symfony `require` `7.0.*` → `7.4.*` with dependency sync.
- Demo **symfony8**: Symfony `require` `8.0.*` → `8.1.*` with dependency sync.
- Dev toolchain bumps: Symfony polyfills (v1.35.0), `@types/node`, rebuilt `otp-input.js` (build timestamp only; no runtime behaviour change).

### Fixed

- Demo Makefiles (`symfony7`, `symfony8`): corrected `Makefile.demo-update-deps.mk` include (missing `)`), and set `COMPOSE` / `SERVICE_PHP` so `make update-deps` runs reliably.

## [1.0.1] - 2026-04-15

### Added

- GitHub Actions: semantic PR title check (`.github/workflows/pr-lint.yml`) and scheduled stale issue/PR handling (`.github/workflows/stale.yml`).
- `.github/copilot-instructions.md` with AI contribution guidelines for this bundle.

### Changed

- Dependabot: grouped updates for Symfony (`symfony/*`) and PHPStan (`phpstan/*`) packages.
- Demo Docker Compose (`demo/symfony7`, `demo/symfony8`): optional DNS servers (`8.8.8.8`, `8.8.4.4`) to reduce Composer DNS failures on Docker/WSL.
- Demo `translations/.gitignore`: ignore common archive extensions under demo translation dirs.

## [1.0.0] - 2026-04-01

First stable release of `OtpInputBundle`.

### Added

- `OtpType` form type with `OtpCodeToStringTransformer` mapping multiple visible inputs to one string value.
- Twig form themes for div, table, Bootstrap 3–5, Foundation 5–6, and Tailwind 2 layouts.
- TypeScript behavior in `src/Resources/assets` and built asset `src/Resources/public/otp-input.js`.
- Bundle configuration under `nowo_otp_input` (`length`, `numeric_only`, `uppercase`, `form_theme`).
- Symfony Flex recipe (`.symfony/recipe/nowo-tech/otp-input-bundle/1.0/`).
- Documentation: Installation, Configuration, Usage, Security, Contributing, Release, Engram, and demo notes.
- Demo applications under `demo/symfony7` and `demo/symfony8` (with `composer test` / `test-coverage` smoke scripts using `bin/console about`).
- PHPUnit and Vitest suites with high coverage; Makefile targets for QA (`release-check`, tests, CS, PHPStan, Rector).
- Makefile `validate-translations` target that parses translation YAML without requiring `bin/console` in the bundle root.
- Development Docker image: `git config safe.directory /app` so Composer does not hit “dubious ownership” on the mounted repo.
- README demo screenshot (`docs/images/otp-demo.png`).

[1.3.0]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.3.0
[1.2.0]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.2.0
[1.1.1]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.1.1
[1.1.0]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.1.0
[1.0.2]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.0.2
[1.0.1]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.0.1
[1.0.0]: https://github.com/nowo-tech/OTPInputBundle/releases/tag/v1.0.0
