# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-11-24

### Added
- Initial release of Python SVG Cleaner
- Remove metadata from SVG files using svgutils and scour
- Batch processing support for directories
- Automatic removal of "pt" units from numeric values
- Error handling with automatic removal of problematic files
- Comprehensive documentation (README, CONTRIBUTING, LICENSE)
- Python docstrings for all functions

### Changed
- Removed hardcoded personal directory paths
- Made all paths configurable via command-line arguments

### Security
- Removed personal information from source code
- Added metadata removal functionality for privacy protection

## [Unreleased]

### Planned Features
- Add support for custom scour options via CLI arguments
- Optional backup of original files before cleaning
- Progress bar for large batch operations
- Recursive directory processing option
- Dry-run mode to preview changes
- Support for processing individual files (not just directories)
- Verbose and quiet mode options
- Statistics reporting (files processed, bytes saved, etc.)

---

**Note**: For a complete list of changes, see the [commit history](https://github.com/barisariburnu/python-svg-cleaner/commits/main).
