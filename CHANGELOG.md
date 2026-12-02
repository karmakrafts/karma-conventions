## [Unreleased]

## [1.23.0]

### Added

- `KotlinWasmWasiTargetDsl.withWasmtime` extension for adding a default Wasmtime WASI target
- `KotlinNativeStandaloneTest` to allow running Kotlin/Native tests from a pre-compiled binary and create JUnit compatible reports from its output
- `KotlinMultiplatformExtension.withLinuxArm64StandaloneTests` extension for easily registering standalone Linux arm64 tests
- `TaskContainer.ensureBuildDirectoryProvider` for lazy build-directory task dependencies
- Provider-backed Git repository and GitLab artifact locations alongside the existing `Path` accessors

### Deprecated

- `KotlinWasmWasiTargetDsl.withNodeJs` extension in favor of `withWasmtime`

### Changed

- Updated to Gradle 9.9.3
- Updated to Kotlin 2.5.0
- Updated to kotlinx.serialization 1.13.0
- Updated to Dokka 2.3.0
- Updated to AGP 9.5.3
- Keep Java version providers lazy for toolchains and compile tasks, and configure plugins applied later
- Avoid realizing tasks during `maybeRegister` lookup and build-directory dependency wiring
- Register publication Dokka JARs when the publishing plugin is applied later and use the archive file provider when publishing docs
- Stream artifact checksums and close JSON response streams

### Fixed

- Resolve JNI copy inputs from lazy artifact locations without querying extraction tasks before execution
- Find JNI libraries in archive subdirectories and flatten their paths when copying to JVM and Android destinations
- Recheck GitLab artifact checksums on subsequent builds and fail clearly when an artifact is missing in offline mode
- Respect `targetVersion` for Android Application source and target compatibility
- Prevent GitLab project-info cache collisions between projects with the same name
- Fail unsuccessful artifact downloads without replacing an existing download and allow cleaning missing artifacts

## [1.22.4]

### Changed

- Updated to Gradle 9.8.2

## [1.22.3]

The last changelog was cut off due to a manual mishap.

### Added

- `Project.withKotlin {}` extension for automatically depending on the Kotlin MP or JVM plugin

### Fixed

- `GitLabPackage.registerCopyJvmJniLibraryTasks` not registering generated source sets correctly

## [1.22.2]

### Changed

- Updated to NMCP 1.6.2

### Fixed

- Projects with signing not building when no keystore is available
- `GitLabPackage.registerCopyJvmJniLibraryTasks` not 

## [1.22.1]

### Changed

- Automatically wire task dependencies for `GitLabPackage.registerCopyJvmJniLibraryTasks`
- Automatically wire task dependencies for `GitLabPackage.registerCopyAndroidJniLibraryTasks`

## [1.22.0]

### Added

- `KotlinMultiplatformAndroidLibraryTarget.withDefaultHostTests()` extension 
- `KotlinMultiplatformAndroidLibraryTarget.withDefaultDeviceTests()` extension
- `GitLabPackage.registerCopyJvmJniLibraryTasks` extension for automatically copying prebuilt binaries for a JVM distribution
- `GitLabPackage.registerCopyAndroidJniLibraryTasks` extension for automatically copying prebuilt binaries for an Android distribution
- `karmaLabsOrganization` extension for internal Karma Labs publishing
- `TaskContainer.maybeRegister` extension for lazily registering and getting tasks

### Fixed

- Broken artifact resolution for `withCInterop` extension for iOS, tvOS and watchOS targets

### Changed

- Enable `org.gradle.tooling.parallel`

### Removed

- Deprecated Kotlin JVM and MP extensions for experimental compiler settings
- watchOS arm32 target from `withWatchos` extension

## [1.21.1]

## [1.21.0]

### Changed

- Updated to Gradle 9.8.1
- Updated to Kotlin 2.4.21
- Updated to AGP 9.4.1
- Updated to Kover 0.9.11
- Updated to NMCP 1.6.2

## [1.20.0]

### Changed

- Updated to Gradle 9.7.0
- Updated to AGP 9.3.1
- Updated to Kover 0.9.9

## [1.19.0]

### Changed

- Updated to Kotlin 2.4.10
- Updated to AGP 9.3.0
- Added groups to all Gradle tasks in build & APIs
- Added descriptions to all Gradle tasks in build & APIs
- Migrate from delegate properties to explicit calls for task container access

## [1.18.3]

### Changed

- Updated CI configuration to use new bot identities

## [1.18.2]

### Changed

- Updated to Gradle 9.6.1
- Updated to NMCP 1.6.1

## [1.18.1]

### Changed

- Updated to Gradle 9.6.0

## [1.18.0]

### Added

- `withWasmWasi` KMP target extension
- `withNodeJs` WASM WASI runtime extension

### Changed

- `withWasm` KMP target extension renamed to `withWasmJs`
- Enable unused return value checker in `defaultCompilerOptions` extensions

## [1.17.1]

### Added

- Separate `compileVersion` and `targetVersion` parameters for `configureJava` function

## [1.17.0]

### Changed

- Updated to Kotlin 2.4.0

## [1.16.4]

### Changed

- Updated to Gradle 9.5.1

## [1.16.3]

### Changed

- Replace `androidLibrary` KMP target extension with `android` for `withAndroidLibrary`

## [1.16.2]

### Changed

- Updated to Android Gradle 9.2.1

## [1.16.1]

### Changed

- `defaultCompilerOptions` does not enable experimental features by default

### Added

- `enableExperimentalFeatures` extension for Kotlin JVM and Kotlin MP project scopes

## [1.16.0]

### Changed

- Updated to Gradle 9.5.0
- Updated to Kover 0.9.8
- Updated to Kotlin 2.3.21
- Updated to Dokka 2.2.0
- Updated to Android Gradle 9.2.0
- Updated to kotlinx.serialization 1.11.0

## [1.15.1]

### Changed

- Updated to Gradle 9.4.1

## [1.15.0]

### Changed

- Updated to Kotlin 2.3.20

## [1.14.0]

### Changed

- Updated to Kotlin 2.3.20-RC3

## [1.13.0]

### Changed

- Updated to Gradle 9.4.0
- Updated to Kotlin 2.3.20-RC2

## [1.12.5]

### Fixed

- Default artifact file name for `withCInterop` not being computed correctly

## [1.12.4]

### Added

- `withCInterop` extension for `KotlinNativeTarget` to allow directly  
  consuming `GitLabPackage` artifacts based on the Konan target.

## [1.12.3]

### Added

- `defaultCompilerOptions` extension for `KotlinJvmProjectExtension`

## [1.12.2]

### Fixed

- GitLab and Git APIs are not compatible with Gradle configuration cache

## [1.12.1]

### Fixed

- Fixed documentation dependencies not wiring task graph correctly

## [1.12.0]

### Added

- Added new Dokka configuration DSL for easily linking dependency documentation

### Changed

- Updated Kotlin to 2.3.20-RC

## [1.11.4]

### Fixed

- Patch package-list for external KGP documentation to workaround broken module entries

## [1.11.3]

### Add

- Add external documentation for KGP

## [1.11.2]

### Changed

- Fix links for external Oracle and Android docs

## [1.11.1]

### Changed

- Properly link external documentation for generated docs

## [1.11.0]

### Changed

- Wire through name parameter for KMP target extensions
- Update AGP to 9.0.1

## [1.10.17]

### Fixed

- Fix Trivy CI configuration being broken due to faulty runner drive

### Changed

- Combine publishing CI task for GitLab & Maven Central

## [1.10.16]

### Changed

- defaultCompilerOptions KMP extension now looks like a DSL function
- withAndroidLibrary KMP hierarchy extension now looks like a DSL function

## [1.10.15]

### Fixed

- Fixed positioning of headers in GitHub releases

## [1.10.14]

### Added

- Add links to GitHub releases

## [1.10.13]

## [1.10.12]

## [1.10.11]

## [1.10.10]

## [1.10.9]

### Fixed

- Fix GitHub release infos not being expanded

## [1.10.9]

### Fixed

- Fixed GitHub release job not escaping body JSON correctly

## [1.10.8]

### Fixed

- Fixed GitHub release job not escaping changelog for JSON

## [1.10.7]

### Added

- Mirror releases to GitHub

## [1.10.6]

### Added

- Added Documentation and Changelog links to releases

## [1.10.5]

### Fixed

- Fixed update changelog job Git authentication in CI config

## [1.10.4]

### Fixed

- Fixed default branch name in CI changelog job configuration

## [1.10.3]

### Added

- KMP target extensions for recommended watchOS and tvOS targets

### Changed

- Split publishing tasks in CI config for snapshots and releases

## [1.10.2]

### Removed

- Automatic changelog update via CI

## [1.10.1]

### Fixed

- Fixed automatic changelog update in CI configuration

## [1.10.0]

### Added

- New changelog system

### Changed

- Updated Kotlin to 2.3.20-Beta2
- Updated kotlinx.serialization to 1.10.0
