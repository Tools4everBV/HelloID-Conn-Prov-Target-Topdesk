# Change Log

All notable changes to this project will be documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com), and this project adheres to [Semantic Versioning](https://semver.org).

## [3.6.0] - 28-12-2026

### Changed
- `delete.ps1` now sets `mainframeLoginName` to `Deleted by HelloID` by default when the delete is triggered by reconciliation (previously a commented-out example)
- `import.ps1` now skips persons with `mainframeLoginName` set to `Deleted by HelloID` by default (previously a commented-out example)
- `mainframeLoginName` in `fieldMapping.json` is no longer mapped for the `Enable` and `Disable` actions
- Updated `README.md` with an explanation of the delete action and reconciliation

## [3.5.6] - 05-11-2026

List of changes:
- `Get-TopdeskIdentifier` in the incident `grantPermission.ps1` and `revokePermission.ps1` now URL-encodes the query value. Values containing a single quote are wrapped in double quotes
- The `templateName` asset filter in the incident and change `grantPermission.ps1` and `revokePermission.ps1` is now URL-encoded


## [3.5.5] - 13-10-2026

### Fixed
- Updated the AdditionalEndPoints READMEs to clarify that mapping a required field is no longer mandatory, making implementation easier.
- Fix redundant `-` in error checking condition in `enable.ps1`, `update.ps1`, `disable.ps1` and `delete.ps1`.

## [3.5.4] - 22-09-2026

List of changes:
- `Get-TopdeskBranch` in `create.ps1` and `update.ps1` now uses a server-side query (`?query=<LookupField>==<value>`) instead of retrieving all branches and filtering client-side
- Added `LookupField` parameter to `Get-TopdeskBranch`, so the branch can be looked up on a configurable field (default `name`)
- Added error handling when multiple branches match the lookup value

## [3.5.3] - 02-03-2026

List of changes:
- Added `SkipAssetsFound` option for change and incident notifications to skip creating a TOPdesk change/incident when one or multiple assets are found
- Updated change and incident grant/revoke scripts to support the new skip flow and improved action-skip audit logging
- Updated example permission JSON files for change and incident with `SkipAssetsFound` configuration
- Updated documentation (`README.md`) with the new asset-skip behavior and refreshed connector setup/reference sections

## [3.4.3] - 06-02-2026

List of changes:
- Removed `lookupErrorTopdesk` [#44](https://github.com/Tools4everBV/HelloID-Conn-Prov-Target-Topdesk/issues/44)
- `Confirm-Description` now shorten the `BriefDescription` and `requestShort`
- Added support to not update branch in update script (when not update is not selected on `branch.name`)
- Fixed [#37](https://github.com/Tools4everBV/HelloID-Conn-Prov-Target-Topdesk/issues/37)

## [3.4.2] - 19-01-2026

Updated contract endpoint datetime conversion for better timezone support.
Added better logging when isManager flag is changed.

## [3.4.1] - 19-01-2026

Added MainframeLoginName field mapping with fixed values for managed/deleted states

## [3.4.0] - 27-05-2025

Added support for specifying the status field (firstLine or secondLine) on incidents

## [3.4.0] - 14-03-2025

List of changes:
- Added account import script
- Enhanced error handling resource scripts ([#32](https://github.com/Tools4everBV/HelloID-Conn-Prov-Target-Topdesk/issues/32))
- Optimized audit logging

## [3.3.0] - 10-12-2024

Added examples for adding additional endpoints and removed debug toggle

## [3.2.0] - 25-11-2024

Added query assets support

## [3.1.1] - 28-08-2024

Small fixes

## [3.1.0] - 11-07-2024

Added fieldmapping and rework readme

## [3.0.0] - 14-01-2024

This is the first release of powershell v2

## [2.0.3] - 22-12-2023

Latest release of powershell v1

### Added

### Changed

### Deprecated

### Removed
