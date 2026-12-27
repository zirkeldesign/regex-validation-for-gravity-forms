# Changelog

All notable changes to this project will be documented in this file.

## [1.1.7] - 2026-12-27

### Added

- The field editor warns under a pattern that PHP cannot compile, for example one without delimiters such as `^\d+$`. Such a pattern was skipped without notice, so the field accepted any value. A pattern that only the browser cannot run gets a milder note, because it is still checked on submit.

### Changed

- The workflows run with a read-only `GITHUB_TOKEN` and no longer keep it in the checkout, so build and install steps cannot use it.

## [1.1.6] - 2026-12-15

### Security

- Advanced Mode rules (per-input patterns for Name and Address fields) are now enforced on the server. Before, only the browser checked them, so a submission without JavaScript or through the Gravity Forms REST API was accepted with values that broke the rules.
- Custom validation messages are now escaped before Gravity Forms shows them, so a message cannot add markup or scripts to the form page.

### Fixed

- A form with an Advanced Mode field no longer fails to render with a PHP `TypeError`.

## [1.1.5] - 2026-11-27

### Fixed

- The Regex Validation section is back in the Gravity Forms field settings. Since 1.1.0 the release workflow deployed a checkout without building the editor script: `dist/` is gitignored and `deploy.yml` only ran `composer install`, so `dist/js/admin-field-editor.min.js` never reached wordpress.org and the setting stayed hidden. Patterns saved earlier were still enforced. The deploy and the test workflow now build the script and fail when it is missing.

### Changed

- Tested with WordPress 7.2. Verified against WordPress 7.2 RC1: Pint, PHPStan, 36 unit tests and Plugin Check on the built zip (0 errors, 0 warnings); the regex setting in the Gravity Forms 2.10.5 form editor. Exposure: core jQuery only in the editor script, which jQuery Migrate 3.6.0 leaves untouched.

## [1.1.4] - 2026-11-18

### Changed

- Republished so wordpress.org picks up the 1.1.3 readme and the new icon and banner. No code changes.

## [1.1.3] - 2026-11-17

### Added

- readme FAQ entries: private security reporting via GitHub Security Advisories, and where to report bugs and ideas.
- The description lists the other zirkel.design plugins on wordpress.org.

## [1.1.2] - 2026-10-28

### Fixed

- `Contributors` in `readme.txt` named `dsturm`, which WordPress.org resolves to an unrelated account (@dsturm-1). It now lists `zirkeldesign, d.sturm`: the zirkel.design organisation account and Daniel Sturm's login.

## [1.1.1] - 2026-08-13

### Changed

- **`Tested up to: 7.1`.** Verified against WordPress 7.1-RC3 with real Gravity Forms 2.10.5: Plugin Check on the built zip reports 0 errors and 0 warnings, and the field-editor and validation hooks run without a notice of our own. None of the 7.1 breaking changes apply — the plugin registers no blocks, ships no editor JS beyond what Gravity Forms itself loads, has no runtime `@wordpress/*` dependency (`@wordpress/prettier-config` is a formatting devDependency), and does not use jQuery UI.

### Fixed

- **The unit suite ran zero tests and reported success.** Every class in `src/` guards against direct file access with `if (! defined('ABSPATH')) { exit; }`, but `tests/bootstrap.php` never defined `ABSPATH` — so the first autoloaded class terminated the runner with exit code 0 before a single test executed. Pest printed nothing, PHPUnit's JUnit log came out empty, and CI went green on an empty run. `tests/bootstrap.php` now defines `ABSPATH`.
- **`tests/Unit/RegexFieldValidatorTest.php` never imported `CompoundFieldPresets`.** Invisible while the suite was a no-op; 19 of the 36 tests errored the moment it actually ran. All 36 pass now.

### Added

- `WP_VERSION` override in `bin/plugin-check.sh` (`WP_VERSION=7.1-RC3 composer pcp`), so a release candidate can be tested before readme.txt claims compatibility with it. Previously the target core was read from readme.txt's `Tested up to:` and could therefore never run ahead of it.

## [1.1.0] - 2026-06-12

### New Features

-   **Advanced Mode for Name and Address Fields** - Configure different validation rules for each input (like validating ZIP codes differently than city names)
-   **Smart Preset Suggestions** - Automatically suggests the right validation preset based on your field type
-   **Address Field Support** - Now works with Address fields, with presets for US, German, Canadian, and International addresses
-   **More Validation Presets** - Added presets for common patterns like ZIP codes, postal codes, state abbreviations, and more

### Improvements

-   Better styling that matches Gravity Forms' design
-   Validation now skips hidden inputs automatically
-   Minified JavaScript files for faster page loading

### Bug Fixes

-   Fixed: Name fields were applying the same validation to all inputs (Title, First Name, Last Name, etc.)
-   Fixed: Address fields couldn't be configured because different inputs need different validation
-   Fixed: Hidden inputs in Name/Address fields were incorrectly validated

---

**For Developers:**

-   Build system now uses Vite for asset compilation (both `.js` and `.min.js` versions)
-   New `CompoundFieldPresets` class for managing Name and Address field presets
-   New filters: `gf_regex_validation_compound_presets` and `gf_regex_validation_input_presets`
-   Comprehensive unit tests for new preset functionality
-   Translation files updated (.pot file regenerated)

## [1.0.4] - 2026-05-08

### Fixed

-   Fixed Gravity Forms form editor JavaScript timing issue by loading the admin editor script in the footer

## [1.0.4] - 2026-05-08

### Fixed
- Load admin editor script in footer to prevent Gravity Forms layout editor timing errors

## [1.0.3] - 2026-02-25

### Added

-   WordPress.org plugin directory assets (icon and banners)

## [1.0.2] - 2026-02-19

### Fixed

-   Admin scripts now load properly in Gravity Forms
-   Fixed timing issue with field settings

### Improvements

-   Cleaner JavaScript code structure
-   Better code quality with static analysis tools

## [1.0.1] - 2026-02-12

### Fixed

-   Security improvements following WordPress guidelines
-   Better error handling

## [1.0.0] - 2026-02-12

### Initial Release

-   Add custom regex validation to Gravity Forms fields
-   Built-in presets for common patterns (names, emails, phone numbers)
-   Both server-side and client-side validation
-   Support for Name fields with individual input validation
-   Unicode support for international characters
-   Custom error messages
