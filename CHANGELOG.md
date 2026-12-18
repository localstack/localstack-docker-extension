# Change Log

All notable changes to this project will be documented in this file. The format is based on [Keep a Changelog](http://keepachangelog.com/) and this project uses calendar versioning (`<year>.<month>.<patch>`).

## [2026.12.4] — 2026-12-18

### Changed

- Security update — clears CVE-2025-60876, CVE-2026-124747, CVE-2026-38755

## [2026.12.3] — 2026-12-17

### Changed

- Security update — clears CVE-2026-38753, CVE-2026-38754

## [2026.12.2] — 2026-12-09

### Changed

- Security update — clears CVE-2026-97044, CVE-2026-97047, CVE-2026-97050

## [2026.12.1] — 2026-12-09

### Changed

- Security update — clears CVE-2026-97048, CVE-2026-97049, CVE-2026-97053

## [2026.12.0] — 2026-12-02

### Changed

- Security update — clears CVE-2026-107493, CVE-2026-107494, CVE-2026-120666, CVE-2026-121482, CVE-2026-124709, CVE-2026-140044, CVE-2026-84785, CVE-2026-84786

## [2026.11.3] — 2026-11-19

### Changed

- Security update — clears CVE-2026-107496, CVE-2026-88822, CVE-2026-88823, CVE-2026-95691, CVE-2026-95692

## [2026.11.2] — 2026-11-12

### Changed

- Security update — clears CVE-2026-97054

## [2026.11.1] — 2026-11-07

### Changed

- Security update — clears CVE-2026-4738

## [2026.11.0] — 2026-11-04

### Changed

- Security update — clears CVE-2026-78661, CVE-2026-97045, GO-2026-5932

## [2026.10.1] — 2026-10-27

### Changed

- Security update — clears CVE-2026-107891, CVE-2026-111943

## [2026.10.0] — 2026-10-14

### Changed

- Security update — clears CVE-2026-78667, CVE-2026-78669, CVE-2026-97031

## [2026.9.0] — 2026-09-01

### Changed

- Security update — clears CVE-2026-14456

## [2026.8.0] — 2026-08-19

### Changed

- Security update

## [2026.7.2] — 2026-07-29

### Changed

- Security update

## [2026.7.1] — 2026-07-21

### Changed

- Security update

## [2026.7.0] — 2026-07-06

### Changed

- Security update

## [2026.6.0] — 2026-06-22

### Changed

- Security update

## [2026.5.0] — 2026-05-20

### Changed

- Security update

## [2026.4.1] — 2026-04-24

### Changed

- Security update

## [2026.4.0] — 2026-04-07

### Changed

- Security update

## [2026.3.0] — 2026-03-16

### Changed

- Dependencies update and introduction of calendar versioning format
- 
## [0.5.9] — 2026-02-18

### Changed

- Security update

## [0.5.8] — 2026-01-27

### Changed

- Dependencies update and api-key text removal

### Changed

- Refactoring and dependencies update

## [0.5.7] — 2025-10-17

### Changed

- Refactoring and dependencies update

## [0.5.6] — 2025-06-24

### Changed

- Fixed white theme button disappearing issue

## [0.5.4] — 2025-06-12

### Changed

- Fixed bug that prevented correct startup of extension

## [0.5.3] — 2024-01-11

### Changed

- Fixed error on Windows
 
## [0.5.2] — 2023-12-06

### Changed

- Added support for auth token
  
## [0.5.1] — 2023-11-16

### Fixed

- Fixed UI inconsistencies

## [0.5.0] — 2023-11-02

### Changed

- Improved and enhanced onboarding and configuration management experience

### Fixed

- Fixed the logic to get the users
- Fixed the issue of downloading correct Docker image
- Fixed the issue of container startup

## [0.4.0] — 2023-03-24

### Changed

- Refactoring and UX improvements
- Full support on Windows

## [0.3.0] - 2023-01-10

### Added

- Interval of 2 seconds after which extension will refresh to check if an instance is running.
- Added section to choose the LocalStack volume directory.
- Added a button to change the LocalStack volume directory.
- Added Card around logs to enhance their view.

### Changed

- Enhanced the **Update Images** button.
- Removed the `EXTRA_CORS_ALLOWED_ORIGIN` from default configuration.

## [0.2.0] - 2022-12-16

### Added

- You can now update your LocalStack images from the UI.

### Changed

- We have made some changes in the UI:
    - Updates in the control section
    - Moved to a table to display saved configurations
    - Improved UI for inserting a new configuration

### Fixed

- Made configuration persistent
- Logs are correctly displayed

## [0.1.0] - 2022-10-27

### Added

- Initial version of extension
- Environment variables addition
- UI and files hierarchy changes
- Add `docker` build and publish action 
- Refactor the `README` page 
