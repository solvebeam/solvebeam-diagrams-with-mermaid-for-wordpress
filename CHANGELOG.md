# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-12-31

### Fixed

- Diagrams broke in the block editor when they were saved by users without the `unfiltered_html` capability, such as authors. The editor now reads the Mermaid code from the HTML of the block instead of the block comment, where WordPress filters it. Existing diagrams are repaired when you open them in the editor.

## [1.0.0] - 2026-03-19

### Added

- Initial release.

[unreleased]: https://github.com/solvebeam/solvebeam-diagrams-with-mermaid-for-wordpress/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/solvebeam/solvebeam-diagrams-with-mermaid-for-wordpress/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/solvebeam/solvebeam-diagrams-with-mermaid-for-wordpress/releases/tag/v1.0.0
