# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.4.0] - 2026-12-16

### Added

- Added strict type declarations to `WordExtractorInterface` and the example scripts.

### Changed

- Updated the CI workflow to run on `main` and added PHP 8.6 to the test matrix.
- Updated the ECS and Rector configurations to their current set APIs.

### Fixed

- Adjusted the development requirements to PHPUnit `^11.0` and `symfony/var-dumper` `^7.0 || ^8.0`.

## [1.3.1] - 2026-04-10

### Fixed

- Prevented a potential recursion loop when handling words inside HTML content.

## [1.3.0] - 2026-04-10

### Added

- Added HTML support to `getWithWordsHandled()`: words in text nodes and in `alt` and `title` attributes are now handled while the markup is preserved.
- Added the optional `$ignoreHtml` parameter to skip HTML-aware handling and process the raw input string.

### Changed

- Added CI pipelines.

## [1.2.0] - 2026-03-03

### Added

- Added `WordExtractorInterface`, which `WordExtractor` now implements.

### Changed

- Improved code quality and ignored system files in version control.

## [1.1.1] - 2026-02-16

### Added

- Added `.gitattributes` to keep development files out of distribution archives.

### Fixed

- Improved the pattern to handle gender variants such as `Mutmacher/innen`, `Mutmacher:innen`, `Mutmacher_innen` and `Mutmacher*innen`.
- Fixed the example file path.

## [1.1.0] - 2026-02-10

### Added

- Added `getWithWordsHandled()` to apply a handler callback to every extracted word while keeping the original string.
- Added an example for handling words and updated the README documentation.

## [1.0.0] - 2026-02-10

### Added

- Initial release with `WordExtractor::getWords()` and a configurable minimum word length.

[1.4.0]: https://github.com/BitAndBlack/word-extract/compare/1.3.1...1.4.0
[1.3.1]: https://github.com/BitAndBlack/word-extract/compare/1.3.0...1.3.1
[1.3.0]: https://github.com/BitAndBlack/word-extract/compare/1.2.0...1.3.0
[1.2.0]: https://github.com/BitAndBlack/word-extract/compare/1.1.1...1.2.0
[1.1.1]: https://github.com/BitAndBlack/word-extract/compare/1.1.0...1.1.1
[1.1.0]: https://github.com/BitAndBlack/word-extract/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/BitAndBlack/word-extract/releases/tag/1.0.0
