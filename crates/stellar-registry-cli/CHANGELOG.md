# Changelog

All notable changes to this project will be documented in this file. Do not edit manually.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.3](https://github.com/stellar-registry/cli/compare/stellar-registry-cli-v0.3.2...stellar-registry-cli-v0.3.3) - 2026-12-17

### Fixed

- preauthorize says preauths expire after about 7 days ([#145](https://github.com/stellar-registry/cli/pull/145))

### Other

- move to stellar-cli 30.1.0 and soroban-sdk 30 ([#119](https://github.com/stellar-registry/cli/pull/119))
- update CLI crate authors to The Aha Company ([#146](https://github.com/stellar-registry/cli/pull/146))

## [0.3.2](https://github.com/stellar-registry/cli/compare/stellar-registry-cli-v0.3.1...stellar-registry-cli-v0.3.2) - 2026-12-03

### Fixed

- support Secure Store and Ledger keys in deploy ([#117](https://github.com/stellar-registry/cli/pull/117))

## [0.3.1](https://github.com/stellar-registry/cli/compare/stellar-registry-cli-v0.3.0...stellar-registry-cli-v0.3.1) - 2026-11-09

### Added

- add register_import! for testing import_contract! callers ([#77](https://github.com/stellar-registry/cli/pull/77))

### Fixed

- read-only commands don't require a source account ([#112](https://github.com/stellar-registry/cli/pull/112))

### Other

- *(deps)* bump shlex from 1.3.0 to 2.0.1 ([#105](https://github.com/stellar-registry/cli/pull/105))

## [0.3.0](https://github.com/stellar-registry/cli/compare/stellar-registry-cli-v0.2.0...stellar-registry-cli-v0.3.0) - 2026-10-25

### Fixed

- report oversized simulated fees instead of TxMalformed ([#100](https://github.com/stellar-registry/cli/pull/100))

## [0.2.0](https://github.com/stellar-registry/cli/compare/stellar-registry-cli-v0.1.3...stellar-registry-cli-v0.2.0) - 2026-10-24

### Added

- commands for named accounts ([#84](https://github.com/stellar-registry/cli/pull/84))

### Fixed

- don't report success when the CLI can't sign for a contract's operator ([#90](https://github.com/stellar-registry/cli/pull/90))

## [0.1.3](https://github.com/stellar-registry/cli/compare/stellar-registry-cli-v0.1.2...stellar-registry-cli-v0.1.3) - 2026-10-24

### Other

- *(deps)* bump ed25519-dalek from 2.2.0 to 3.0.0 ([#86](https://github.com/stellar-registry/cli/pull/86))
- Use --inclusion-fee instead of deprecated --fee ([#96](https://github.com/stellar-registry/cli/pull/96))

## [0.1.2](https://github.com/stellar-registry/cli/compare/stellar-registry-cli-v0.1.1...stellar-registry-cli-v0.1.2) - 2026-09-29

### Other

- add stellar-registry agent skill ([#66](https://github.com/stellar-registry/cli/pull/66))
- *(deps)* bump crate-git-revision from 0.0.6 to 0.0.9 ([#2](https://github.com/stellar-registry/cli/pull/2))

## [0.1.1](https://github.com/stellar-registry/cli/compare/stellar-registry-cli-v0.1.0...stellar-registry-cli-v0.1.1) - 2026-09-11

### Other

- test fetch_contract_id default fails for flagged ([#60](https://github.com/stellar-registry/cli/pull/60))

## [0.1.0](https://github.com/stellar-registry/cli/compare/stellar-registry-cli-v0.0.22...stellar-registry-cli-v0.1.0) - 2026-07-27

### Added

- [**breaking**] `import_contract!` macro + consolidate registry macros (stellar-scaffold/cli#419) ([#17](https://github.com/stellar-registry/cli/pull/17))

## [0.0.22](https://github.com/stellar-registry/cli/compare/stellar-registry-cli-v0.0.21...stellar-registry-cli-v0.0.22) - 2026-07-06

### Added

- [**breaking**] update to stellar-cli v27.0.0 ([#13](https://github.com/stellar-registry/cli/pull/13))
- hide 'publish --from-github' option ([#18](https://github.com/stellar-registry/cli/pull/18))

### Fixed

- disable stellar-cli `additional-libs` (keyring/ledger/wasm-opt) again, dropping the D-Bus/udev system dependencies from the binary — restores [scaffold-stellar#283](https://github.com/theahaco/scaffold-stellar/pull/283), accidentally reverted by [#13](https://github.com/stellar-registry/cli/pull/13)

### Other

- Split out of the `scaffold-stellar` monorepo into `stellar-registry/cli`

## [0.0.21](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.20...stellar-registry-cli-v0.0.21) - 2026-04-27

### Added

- deploy from external subregistries ([#484](https://github.com/theahaco/scaffold-stellar/pull/484))

### Fixed

- align deps and struct shapes for stellar-cli 26.0.0 ([#486](https://github.com/theahaco/scaffold-stellar/pull/486))

## [0.0.20](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.19...stellar-registry-cli-v0.0.20) - 2026-04-16

### Other

- update Cargo.lock dependencies

## [0.0.19](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.18...stellar-registry-cli-v0.0.19) - 2026-03-19

### Other

- updated the following local packages: stellar-registry-build

## [0.0.18](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.17...stellar-registry-cli-v0.0.18) - 2026-03-18

### Added

- *(registry)* add batch registration and contract management ([#404](https://github.com/theahaco/scaffold-stellar/pull/404))

## [0.0.17](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.16...stellar-registry-cli-v0.0.17) - 2026-03-02

### Added

- *(create-alias)* check collision; allow override ([#396](https://github.com/theahaco/scaffold-stellar/pull/396))

## [0.0.16](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.15...stellar-registry-cli-v0.0.16) - 2026-02-16

### Added

- add managed contracts and `stellar-registry-build` ([#322](https://github.com/theahaco/scaffold-stellar/pull/322))
- update stellar-cli and fix breaking changes ([#324](https://github.com/theahaco/scaffold-stellar/pull/324))

### Fixed

- reorganize RPC tests to simplify filters and fix flaky example tests ([#386](https://github.com/theahaco/scaffold-stellar/pull/386))
- update code for stellar-cli v25, soroban-sdk v25, and admin-sep API changes ([#383](https://github.com/theahaco/scaffold-stellar/pull/383))
- use pedantic clippy and apply suggestions ([#379](https://github.com/theahaco/scaffold-stellar/pull/379))
- create parent directories if they don't exist ([#334](https://github.com/theahaco/scaffold-stellar/pull/334))

### Other

- Update editions to 2024 across crates ([#292](https://github.com/theahaco/scaffold-stellar/pull/292))

## [0.0.15](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.14...stellar-registry-cli-v0.0.15) - 2025-11-10

### Added

- remove openssl dependency by using rustls-tls feature in reqwest ([#282](https://github.com/theahaco/scaffold-stellar/pull/282))

### Other

- *(deps)* bump the cargo-minor group across 1 directory with 17 updates ([#284](https://github.com/theahaco/scaffold-stellar/pull/284))
- *(deps)* bump predicates from 2.1.5 to 3.1.3 ([#233](https://github.com/theahaco/scaffold-stellar/pull/233))
- *(deps)* bump thiserror from 1.0.69 to 2.0.12 ([#232](https://github.com/theahaco/scaffold-stellar/pull/232))

## [0.0.14](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.13...stellar-registry-cli-v0.0.14) - 2025-10-29

### Fixed

- update stellar-cli; remove unneeded features for smaller binaries ([#237](https://github.com/theahaco/scaffold-stellar/pull/237))

## [0.0.13](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.12...stellar-registry-cli-v0.0.13) - 2025-10-20

### Other

- recommend to use --locked when installing binary crates ([#235](https://github.com/theahaco/scaffold-stellar/pull/235))
- Add website ([#212](https://github.com/theahaco/scaffold-stellar/pull/212))

## [0.0.12](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.11...stellar-registry-cli-v0.0.12) - 2025-10-03

### Added

- *(registry-cli)* add download, create-alias, upgrade commands ([#176](https://github.com/theahaco/scaffold-stellar/pull/176))

## [0.0.11](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.10...stellar-registry-cli-v0.0.11) - 2025-09-26

### Fixed

- update all links ([#198](https://github.com/theahaco/scaffold-stellar/pull/198))

## [0.0.10](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.9...stellar-registry-cli-v0.0.10) - 2025-09-11

### Added

- update CD github actions to do a dry run on a release PR ([#183](https://github.com/theahaco/scaffold-stellar/pull/183))

## [0.0.9](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.8...stellar-registry-cli-v0.0.9) - 2025-09-03

### Other

- better help docs for root commands ([#173](https://github.com/theahaco/scaffold-stellar/pull/173))

## [0.0.8](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.7...stellar-registry-cli-v0.0.8) - 2025-08-19

### Fixed

- update registry guide with proper args ([#163](https://github.com/theahaco/scaffold-stellar/pull/163))

### Other

- fix typo in help doc for registry cli ([#157](https://github.com/theahaco/scaffold-stellar/pull/157))

## [0.0.7](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.6...stellar-registry-cli-v0.0.7) - 2025-07-17

### Fixed

- update to newest CLI ([#144](https://github.com/theahaco/scaffold-stellar/pull/144))

### Other

- Add version command ([#140](https://github.com/theahaco/scaffold-stellar/pull/140))

## [0.0.6](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.5...stellar-registry-cli-v0.0.6) - 2025-07-08

### Other

- add publish documentation, remove unecessary config docs at top level ([#121](https://github.com/theahaco/scaffold-stellar/pull/121))

## [0.0.5](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.4...stellar-registry-cli-v0.0.5) - 2025-06-26

### Fixed

- *(registry-cli)* update mainnet instructions to inform about security practices and docs ([#112](https://github.com/theahaco/scaffold-stellar/pull/112))

## [0.0.4](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.3...stellar-registry-cli-v0.0.4) - 2025-06-18

### Fixed

- update readmes to point to current directory instead of project ([#109](https://github.com/theahaco/scaffold-stellar/pull/109))
- [registry-cli] add wasm_name arg to publish  ([#90](https://github.com/theahaco/scaffold-stellar/pull/90))

## [0.0.3](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.2...stellar-registry-cli-v0.0.3) - 2025-06-11

### Fixed

- CD binary builds  ([#97](https://github.com/theahaco/scaffold-stellar/pull/97))
- use correct repo in cargo.toml's

### Other

- Update README.md ([#96](https://github.com/theahaco/scaffold-stellar/pull/96))

## [0.0.2](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.1...stellar-registry-cli-v0.0.2) - 2025-06-05

### Added

- *(registry)* Update readme with instructions for mainnet; Update to newest loam_sdk; Use correct contract Ids ([#86](https://github.com/theahaco/scaffold-stellar/pull/86))

## [0.0.1-alpha.2](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.1-alpha.1...stellar-registry-cli-v0.0.1-alpha.2) - 2025-05-19

### Added

- Add metadata to wasm and use in registry publish ([#46](https://github.com/theahaco/scaffold-stellar/pull/46))
- initial deploy work ([#57](https://github.com/theahaco/scaffold-stellar/pull/57))
- deterministically derive contract id ([#52](https://github.com/theahaco/scaffold-stellar/pull/52))

## [0.0.1-alpha.1](https://github.com/theahaco/scaffold-stellar/compare/stellar-registry-cli-v0.0.1-alpha...stellar-registry-cli-v0.0.1-alpha.1) - 2025-05-13

### Other

- docs ([#39](https://github.com/theahaco/scaffold-stellar/pull/39))

