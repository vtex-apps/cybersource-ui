# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- Clearing a text field (e.g. Reference Suffix) in the admin now saves it as empty instead of keeping the previous value
- Enable transaction posting is now loaded correctly into the admin form (typo in the field name)

## [0.8.0] - 2023-07-07

### Added
- Added option to use order id for Device Fingerprint in place of session id

## [0.7.1] - 2023-05-04

### Fixed
- Fixed query for Merchant Defined Data settings

## [0.7.0] - 2023-03-29

### Changed
- Use custom query for app settings

## [0.6.0] - 2023-03-03

### Changed

- Uses `publicSettingsForApp` endpoint to retrieve app settings

### Changed

- GitHub reusable workflow uptaded to v2

## [0.5.0] - 2022-10-20

### Added
- Added dependency for cybersource-payer-auth

## [0.4.1] - 2022-10-07

### Changed
- Update docs

## [0.4.0] - 2022-09-21

### Added
- Added Ecuador to region select

## [0.3.0] - 2022-09-20

### Added
- (CYBRSOURCE-46) Added optional order reference suffix

## [0.2.1] - 2022-08-31

### Added
- Custom NSU field

## [0.2.0] - 2022-08-09

### Changed
- Removed date and padding MDD validation to allow for additional actions

## [0.1.5] - 2022-08-05

### Added
- (CYBRSOURCE-38) Admin navigation permissions.

## [0.1.4] - 2022-07-11

### Changed
- Updated ReadMe

## [0.1.3] - 2022-06-02

### Added

- Added fields for nexus and shipping code

## [0.1.2] - 2022-04-07

### Added

- Added a tab for user reports.

## [0.1.1] - 2022-03-14

## [0.1.0] - 2022-02-18

### Added

- Added a tab for user inputted merchant defined fields

## [0.0.1] - 2022-02-09

- Initial version
