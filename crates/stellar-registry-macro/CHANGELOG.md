# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.6](https://github.com/stellar-registry/cli/compare/stellar-registry-macro-v0.1.5...stellar-registry-macro-v0.1.6) - 2026-12-17

### Other

- update Cargo.toml dependencies

## [0.1.5](https://github.com/stellar-registry/cli/compare/stellar-registry-macro-v0.1.4...stellar-registry-macro-v0.1.5) - 2026-12-03

### Added

- suggest Stellar Scaffold when a local registry lookup fails ([#113](https://github.com/stellar-registry/cli/pull/113))

## [0.1.4](https://github.com/stellar-registry/cli/compare/stellar-registry-macro-v0.1.3...stellar-registry-macro-v0.1.4) - 2026-11-09

### Added

- support Stellar Asset Contracts in register_import! ([#82](https://github.com/stellar-registry/cli/pull/82))
- add register_import! for testing import_contract! callers ([#77](https://github.com/stellar-registry/cli/pull/77))

## [0.1.3](https://github.com/stellar-registry/cli/compare/stellar-registry-macro-v0.1.2...stellar-registry-macro-v0.1.3) - 2026-10-25

### Other

- update Cargo.toml dependencies

## [0.1.2](https://github.com/stellar-registry/cli/compare/stellar-registry-macro-v0.1.1...stellar-registry-macro-v0.1.2) - 2026-10-24

### Fixed

- derive asset addresses at runtime and rebuild on network change ([#97](https://github.com/stellar-registry/cli/pull/97))

## [0.1.1](https://github.com/stellar-registry/cli/compare/stellar-registry-macro-v0.1.0...stellar-registry-macro-v0.1.1) - 2026-09-11

### Added

- support SAC and XLM in import_contract! ([#64](https://github.com/stellar-registry/cli/pull/64))

## [0.1.0](https://github.com/stellar-registry/cli/releases/tag/stellar-registry-macro-v0.1.0) - 2026-07-27

### Added

- [**breaking**] `import_contract!` macro + consolidate registry macros (stellar-scaffold/cli#419) ([#17](https://github.com/stellar-registry/cli/pull/17))
