## [Unreleased]

### Added

- Android host and device tests

### Fixed

- Broken zero-size reads on JVM and Android
- Broken JNA pointer instantiation on Android

### Changed

- Updated to Gradle 9.8.2
- Updated to AGP 9.5.0
- Updated to Karma Conventions 1.23.0.317-SNAPSHOT
- Updated to Kotlin 2.5.0-Beta2
- Updated to kotlinx.io 0.9.2
- Updated to Dokka 2.3.0-Beta
- Updated to NMCP 1.6.2

## [2.3.1]

### Changed

- Updated to Gradle 9.6.1
- Updated to Karma Conventions 1.18.3
- Updated to kotlinx.io 0.9.1
- Updated to JNA 5.19.1
- Migrated to NMCP based Maven Central publishing

## [2.3.0]

### Changed

- Downgraded Gradle to 9.4.1 because of IDEA compatibility regression
- Updated Kotlin to 2.4.0
- Updated Karma Conventions to 1.17.0
- Updated JNA to 5.19.0

## [2.2.2]

### Changed

- Updated Karma Conventions to 1.16.3
- Updated Android Gradle to 9.2.1
- Fix deprecation of `apply<T>()` in root buildscript

## [2.2.1]

### Changed

- Updated Gradle to 9.5.0
- Updated Kotlin to 2.3.21
- Updated Karma Conventions to 1.16.1
- Updated Dokka to 2.2.0
- Updated Android Gradle to 9.2.0

## [2.2.0]

### Changed

- Updated Gradle to 9.4.0
- Updated Kotlin to 2.3.20
- Updated Karma Conventions to 1.15.0

## [2.1.1]

### Changed

- Updated Karma Conventions to 1.10.17
- Changed Android namespace from dev.karmakrafts.kmmio.kmmio-core to dev.karmakrafts.kmmio.core

### Fixed

- Fixed Trivy path in CI configuration due to faulty runner disk

## [2.1.0]

### Added

- Added CHANGELOG.md and automatic release notes

### Changed

- Updated to Kotlin 2.3.20-Beta2
- Updated to Gradle 9.3.1
- Updated Karma Conventions to 1.10.16