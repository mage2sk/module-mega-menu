# Changelog

All notable changes to this extension are documented here. The format
is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.24] - 2026-11-29

### Added
- PHP 8.5 support. Magento 2.4.9 runs on PHP 8.5; the module was linted and its unit tests pass on PHP 8.5 with no deprecation notices.

### Fixed
- Building the menu tree no longer looks up top-level items with a null parent ID as an array key, which PHP 8.5 deprecates.
- The menu edit form no longer uses null as an array key when it reopens after a failed save, which PHP 8.5 deprecates.

## [1.0.23] - 2026-10-30

### Changed
- Released under the MIT License: this module is free and open-source software.

## [1.0.22] - 2026-10-07

### Fixed
- Admin menu grid: the Items range filter no longer fails with "Unknown column item_count". The item count is computed in SQL (item rows, or the menu items JSON when there are none), so filtering and sorting by Items both work and match the count shown in the grid.
