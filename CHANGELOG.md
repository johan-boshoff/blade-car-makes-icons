# Changelog

This changelog follows [the Keep a Changelog standard](https://keepachangelog.com).


## [1.0.9 (2026-12-12)](https://github.com/johan-boshoff/blade-car-makes-icons/compare/v1.0.8...v1.0.9)

Final release. This package is abandoned and no longer maintained.

### Changed

- Mark the package as abandoned in `composer.json`.
- Add a deprecation notice and migration steps to the README for moving the icons into an app-managed Blade Icons set.
- Remove the Tests and Coding Standards workflows.


## [1.0.2 (2026-07-01)](https://github.com/johan-boshoff/blade-car-makes-icons/compare/v1.0.1...v1.0.2)

### Fixed

- Update development dependencies to resolve security advisories.
- Remove abandoned icon generation helper dependency and replace it with local SVG normalization.
- Correct Blade component usage examples to use the configured `carmakes` prefix.
- Add coverage for rendering icons as Blade components.


## [1.0.1 (2025-03-23)](https://github.com/johan-boshoff/blade-car-makes-icons/compare/v1.0.0...v1.0.1)

Remove style elements from icons so they don't override styles from applies classes

## 1.0.0 (2025-03-22)

* Initial release.
* Extend support for PHP 8.0 or higher and Laravel 9.0 or higher
