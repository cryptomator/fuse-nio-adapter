# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The changelog starts with version 5.0.4.
Changes to prior versions can be found on the [GitHub release page](https://github.com/cryptomator/fuse-nio-adapter/releases).


## [Unreleased](https://github.com/cryptomator/fuse-nio-adapter/compare/7.1.0...HEAD)


## [7.1.0](https://github.com/cryptomator/fuse-nio-adapter/releases/tag/7.1.0) - 2026-12-02

### Added
* macOS: Set the creation time of files and directories via `setcrtime` ([#245](https://github.com/cryptomator/fuse-nio-adapter/pull/245))

### Changed
* Update dependencies
  - `org.cryptomator:jfuse` from 0.8.0 to 0.8.1


## [7.0.1](https://github.com/cryptomator/fuse-nio-adapter/releases/tag/7.0.1) - 2026-11-12

### Fixed
* Windows: JVM crash during unmount (fixed in jfuse, see [cryptomator/jfuse#176](https://github.com/cryptomator/jfuse/issues/176))

### Changed
* Update dependencies
  - `org.cryptomator:jfuse` from 0.7.3 to 0.8.0
  - `org.cryptomator:integrations-api` from 1.9.1 to 1.10.1
  - `com.github.ben-manes.caffeine:caffeine` from 3.3.0 to 3.3.1


## [7.0.0](https://github.com/cryptomator/fuse-nio-adapter/releases/tag/7.0.0) - 2026-05-10
### Added
* Maven wrapper (Maven 3.9.16)

### Fixed
* Fixed unable to find libfuse on NixOS ([#222](https://github.com/cryptomator/fuse-nio-adapter/issues/222))
* Fixed crash in GNOMEs glib (i.e. used by Nautilus file manager) when moving non-empty dir to trash ([#237](https://github.com/cryptomator/fuse-nio-adapter/pull/237))

### Changed
* **[Breaking]** Requires JVM setting `--enable-native-access=org.cryptomator.frontend.fuse` (#233, #236)
* Read the WinFsp installation directory by calling `RegGetValueW` via the FFM API instead of spawning `reg.exe`.([#233](https://github.com/cryptomator/fuse-nio-adapter/pull/233))
* Locate libfuse3 via the dynamic linker (`dladdr`) using the FFM API instead of probing hard-coded paths ([#236](https://github.com/cryptomator/fuse-nio-adapter/pull/236))
* On Linux, fill inode type during dir listing ([#237](https://github.com/cryptomator/fuse-nio-adapter/pull/237))
* Update dependenies
  - `org.cryptomator:integrations-api` from 1.7.0 to 1.9.1
  - `org.slf4j:slf4j-api` from 2.0.17 to 2.0.20
  - `com.github.ben-manes.caffeine:caffeine` from 3.2.3 to 3.3.0


## [6.0.1] - 2026-03-03
### Added
* Try default path for WinFsp dll if reading registry fails ([#220](https://github.com/cryptomator/fuse-nio-adapter/pull/220))

### Fixed
* Throw IllegalArgumentException when using macFUSE with FSKit backend ([#214](https://github.com/cryptomator/fuse-nio-adapter/issues/206))


## [6.0.0] - 2026-01-08
### Added
* Software attestation in tagged builds ([#205](https://github.com/cryptomator/fuse-nio-adapter/pull/205))

### Changed
* *[Breaking Change]* Update project to JDK 25 ([#204](https://github.com/cryptomator/fuse-nio-adapter/pull/204))
* Refactored logging to be more consistent ([#206](https://github.com/cryptomator/fuse-nio-adapter/issues/206))
* Update dependency `com.github.ben-manes.caffeine:caffeine` from 3.2.2 to 3.2.3
* Pin GitHub action versions used in CI ([#132](https://github.com/cryptomator/integrations-linux/pull/132))
 
### Fixed
* Wrong error codes returned in some cases ([#207](https://github.com/cryptomator/fuse-nio-adapter/pull/207))


## [5.1.0] - 2025-09-18
### Added
* Support fsync (#94)

### Changed
* Update `org.cryptomator:integrations-api` from 1.5.1 to 1.7.0
* Update `com.github.ben-manes.caffeine:caffeine` from 3.2.0 to 3.2.2

### Fixed
* MacFuseMountProvider does not find macFUSE library (#190)


## [5.0.5] - 2025-04-09
### Changed
* Extend list of known libfuse locations in LinuxFuseMountProvider

### Fixed
* MountFailedException thrown when using with libfuse 3.17.1 (aka ABI version 4) ([#176](https://github.com/cryptomator/fuse-nio-adapter/issues/176))


## [5.0.4] - 2025-03-24
### Added
* Changelog file
* Support libfuse3-4 on Linux (#174)

### Changed
* Switch build to JDK 23 (fe75b0a0e627ddb7196806cc7c56ece1ef268cc7)

