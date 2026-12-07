# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [1.0.2] 2026-12-07

### Changed

- Validated and pinned `BuildHelpers` at `2.0.16`.
- Validated and pinned `Pester` at `6.3.0`.
- Validated and pinned `Plaster` at `2.1.5`.
- Validated and pinned `PowerShellBuild` at `0.8.2`.
- Validated and pinned `psake` at `5.0.4`.
- Validated and pinned `PSDepend` at `0.6.0`.
- Validated and pinned `PSScriptAnalyzer` at `1.25.0`.

## [1.0.1] 2026-10-05

### Changed

- Validated and pinned `BuildHelpers` at `2.0.16`.
- Validated and pinned `Pester` at `6.2.0`.
- Validated and pinned `Plaster` at `2.1.5`.
- Validated and pinned `PowerShellBuild` at `0.8.2`.
- Validated and pinned `psake` at `5.0.4`.
- Validated and pinned `PSDepend` at `0.6.0`.
- Validated and pinned `PSScriptAnalyzer` at `1.25.0`.

## [1.0.0] 2026-08-06

### Changed

- Forked and rebranded PSStucco as PSLath.
- Renamed the public commands to `Get-LathTemplate` and `New-LathModule`.
- Updated dependency constraints and modernized the generated project template.
- Added guarded PSGallery publishing to the generated GitHub Actions, GitLab CI, Azure Pipelines, and AppVeyor configurations.
- Split generated GitHub Actions into `test.yml` and `publish.yml` workflows.
- Updated generated CI configurations to test both Windows PowerShell 5.1 and PowerShell 7 when a Windows runner is available.
- Aligned PSLath's own GitHub Actions testing and version-gated publishing workflows with the generated project template.
- Added a weekly dependency canary that validates clean PowerShell 5.1 and PowerShell 7 environments before opening a versioned dependency-update PR.
- Pinned generated-module build dependencies while keeping PSLath's root build requirements rolling on `latest`.
- Changed PSLath runtime dependency constraints to exact `RequiredVersion` pins.
- Made dependency canary releases update the module manifest, generated requirements, and changelog together.
- Moved PSLath and generated module source into the cleaner `src/<ModuleName>` layout.

### Fixed

- Made generated module loaders tolerate empty or missing `Classes`, `Public`, and `Private` directories ([PSStucco#10](https://github.com/jimbrig/PSStucco/issues/10)).
- Run ScriptAnalyzer before Pester to avoid a PowerShell 7.6.4 analyzer runspace null-reference failure.

## [0.5.0] 2022-09-15

### Added

[**#28**](https://github.com/jimbrig/PSStucco/pull/28) Add argument completer to -Task parameter of `build.ps1` in module template (via [@webtroter](https://github.com/webtroter))

### Fixed

[**#PR27**](https://github.com/jimbrig/PSStucco/pull/27) - Fix comment-based help tests and filtering out common parameters (via [@HeyItsGilbert](https://github.com/HeyItsGilbert))

## [0.4.0] 2021-04-08

### Changed

- Bumped `PowerShellBuild` dependency to `0.6.1`.
- The `-DestinationPath` parameter in `New-StuccoModule` is explicitly set to `Position=0` so the
parameter name is no longer mandatory (e.g.: `New-StuccoModule C:\my\path\to\module`) now works as expected.
- Add `-WhatIf` support to `New-StuccoModule`

### Fixed

- Removed logic trying to dot source `Initialize.ps1`. This file doesn't exist in the templated module.

## [0.3.1] 2021-02-27

### Fixed

- [PowerShellBuild](https://github.com/psake/PowerShellBuild) dependency is now correctly set to 0.5.0

## [0.3.0] 2021-02-27

### Added

- [**#PR16**](https://github.com/jimbrig/PSStucco/pull/16) - Add parameter description to example function in template module (via [@mikejwhat](https://github.com/mikejwhat))
- You can now pass psake [parameters](https://psake.readthedocs.io/en/latest/pass-parameters/) via the template module build script.
- Added optional VSCode dev container support to Plaster template
- Added function `Get-StuccoTemplate`
  - Returns Stucco's Plaster template object
- Added function `New-StuccoModule`
  - Creates a new module based on the Stucco module template

### Changed

- Required Pester version in template module has been bumped to `5.1.1`
- Clean up Pester tests in template module

### Fixed

- [**#PR22**](https://github.com/jimbrig/PSStucco/pull/22) - Update dependencies for psake, BuildHelpers, and PSScriptAnalzyer (via [@HP41](https://github.com/HP41))
- [**#PR19**](https://github.com/jimbrig/PSStucco/pull/19) - Update tests to support Pester v5 (via [@andrewwillett](https://github.com/andrewwillett))
- Classes are now properly supported if the option to include them is selected when creating a module from the template

## [0.2.0] 2019-11-09

### Added

- **#11** - Added support for GitLab CI in module template (via [@sk82jack](https://github.com/sk82jack))
- Added support for GitHub Actions in module template

### Changed

- Bumped versions of dependent modules [Pester](https://github.com/pester/Pester), [BuildHelpers](https://github.com/RamblingCookieMonster/BuildHelpers), and [PowerShellBuild](https://github.com/psake/PowerShellBuild)

### Fixed

- **#11** - Fixed casing of `tests` folder and for `public/private` folders in psm1 (via [@sk82jack](https://github.com/sk82jack))

## [0.1.1] 2019-04-23

### Fixed

- Azure Pipelines yaml file wasn't being output if it was chosen during Plaster execution

## [0.1.0] 2019-04-23

### Added

- Initial release
