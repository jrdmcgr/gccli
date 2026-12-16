# Changelog

## [Unreleased]

### Added

- `create` adds a Google Meet link to timed events with attendees; `--meet` and `--no-meet` override
- `update --meet` adds a Meet link to an event that has none
- `create`, `update` and `event` print the Meet link

## [0.1.2] - 2025-12-12

### Fixed

- Document `acl` command in README

## [0.1.1] - 2025-12-12

### Added

- `acl` command to list calendar access control rules

### Fixed

- Handle both Google download format and gmcli credential format

## [0.1.0] - 2025-12-12

### Added

- Initial release
- Account management (credentials, add, remove, list)
- List calendars
- List, get, create, update, delete events
- Free/busy queries
