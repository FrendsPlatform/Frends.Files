# Changelog

## [3.1.0] - 2026-12-16
### Important
- This package adds migration file (migration.json) for automatic migration. At the time of writing, this Frends feature is not available and will be added in a future Frends release.

## [3.0.0] - 2026-10-05 (UNLISTED, use 3.1.0)
> This version has been unlisted from the official NuGet feed and is no longer available for new installations or upgrades.
> Please use 3.1.0 instead. Existing 3.0.0 installations can remain as they are.

### Changed
- Results include `Success`, `Error`, `Files`, and `FailedFiles` details.
- [Breaking Change] Added options to control failure handling:
  - `ContinueOnFailure` (default `false`) determines whether copying continues after an individual file fails. When `true`, failed files are listed in `FailedFiles` and `Success` remains `true`; when `false`, copying stops at the first failure and remaining files are listed in `FailedFiles` without an exception.
  - `ThrowErrorOnFailure` (default `true`) determines whether a task-level failure is thrown or returned as `Success = false` with error details in `Error`. This applies when copying stops after a failure.
  - `ErrorMessageOnFailure` optionally supplies a custom message for task-level failures, either in the thrown exception or the returned `Error`.

## [2.0.0] - 2026-09-10
### Changed
- Upgraded the task to .NET 8.
- [Breaking Change] Standardize pattern matching logic between tasks.
- Clarified relative input matching rules: patterns are evaluated relative to Directory, separators are normalized to /, matching is case-insensitive, glob mode supports * and **, and &lt;regex&gt; enables regex evaluation against the relative path and file name.

## [1.3.0] - 2025-03-19
### Changed
- Update packages:
  Microsoft.Extensions.FileSystemGlobbing  7.0.0  -> 9.0.3
  System.ComponentModel.Annotations        4.7.0  -> 5.0.0
  System.DirectoryServices                 7.0.0  -> 8.0.0
  coverlet.collector                       3.1.0  -> 6.0.4
  Microsoft.NET.Test.Sdk                   16.6.1 -> 17.13.0
  MSTest.TestAdapter                       2.2.7  -> 3.8.3
  MSTest.TestFramework                     2.2.8  -> 3.8.3
  nunit                                    3.12.0 -> 4.3.2
  NUnit3TestAdapter                        3.17.0 -> 5.0.0

## [1.2.0] - 2025-04-08
### Added
- New option ThrowErrorOnFail to allow task to continue despite some files failing to copy.
  - Files that failed to copy will be listed in the Result.FailedFiles property.
  - When set to false and IfTargetFileExists is set to Throw, the task will continue copying other files despite an error.

## [1.1.0] - 2025-03-13
### Fixed
- Fixed bug where regex patterns were not handled correctly in file matching.

## [1.0.2] - 2023-11-27
### Changed
- Documentational changes.

## [1.0.1] - 2023-09-21
### Fixed
- Fixed bug with file access. Changed File.Open to use FileAccess.Read, because there's no reason to give more access to the Task.

## [1.0.0] - 2023-02-14
### Added
- Initial implementation