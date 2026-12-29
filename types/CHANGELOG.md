# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.0](https://github.com/near/near-api-rs/compare/near-api-types-v0.8.7...near-api-types-v0.9.0) - 2026-12-29

### Added

- [**breaking**] add ML-DSA-65 (post-quantum) key and signature support ([#155](https://github.com/near/near-api-rs/pull/155))

## [0.8.6](https://github.com/near/near-api-rs/compare/near-api-types-v0.8.5...near-api-types-v0.8.6) - 2026-04-15

### Other

- update Cargo.toml dependencies

## [0.8.5](https://github.com/near/near-api-rs/compare/near-api-types-v0.8.4...near-api-types-v0.8.5) - 2026-03-05

### Other

- upgrade near-openapi-client to v0.8.0 via git ref ([#130](https://github.com/near/near-api-rs/pull/130))

## [0.8.4](https://github.com/near/near-api-rs/compare/near-api-types-v0.8.3...near-api-types-v0.8.4) - 2026-03-03

### Added

- handle minimal tx response for NONE/INCLUDED wait_until ([#128](https://github.com/near/near-api-rs/pull/128))
- Implement Deref for NonDelegateAction and format output ([#119](https://github.com/near/near-api-rs/pull/119))

### Other

- upgrade to Rust edition 2024 ([#118](https://github.com/near/near-api-rs/pull/118))

## [0.8.3](https://github.com/near/near-api-rs/compare/near-api-types-v0.8.2...near-api-types-v0.8.3) - 2026-01-21

### Added

- serialize U128 and U64 as JSON strings ([#112](https://github.com/near/near-api-rs/pull/112))
- updated openapi types to 0.7 ([#104](https://github.com/near/near-api-rs/pull/104))

## [0.8.2](https://github.com/near/near-api-rs/compare/near-api-types-v0.8.1...near-api-types-v0.8.2) - 2025-12-14

### Fixed

- race in `Signer::fetch_tx_nonce` ([#101](https://github.com/near/near-api-rs/pull/101))

## [0.8.0](https://github.com/near/near-api-rs/compare/near-api-types-v0.7.8...near-api-types-v0.8.0) - 2025-12-04

### Added

- Add NEP-413 message verification ([#98](https://github.com/near/near-api-rs/pull/98))
- updated account id to v2, updated openapi-types, fixed DeterministicStateInit action serialization ([#97](https://github.com/near/near-api-rs/pull/97))

### Other

- restricted usage of unwrap and expects, removed some unwraps in signing ([#96](https://github.com/near/near-api-rs/pull/96))
- [**breaking**] defer errors for contract interaction ([#93](https://github.com/near/near-api-rs/pull/93))

## [0.7.8](https://github.com/near/near-api-rs/compare/near-api-types-v0.7.7...near-api-types-v0.7.8) - 2025-11-26

Synchronize version with near-api


## [0.7.3](https://github.com/near/near-api-rs/compare/near-api-types-v0.7.2...near-api-types-v0.7.3) - 2025-11-10

### Added

- added assert_failure method similar to assert_success
- helper methods to improve dev and test experience ([#83](https://github.com/near/near-api-rs/pull/83))

## [0.7.2](https://github.com/near/near-api-rs/compare/near-api-types-v0.7.1...near-api-types-v0.7.2) - 2025-11-03

### Other

- restored back to 2021 edition

## [0.7.1](https://github.com/near/near-api-rs/compare/near-api-types-v0.7.0...near-api-types-v0.7.1) - 2025-10-28

### Fixed

- *(types)* do not encode in base64 twice ([#71](https://github.com/near/near-api-rs/pull/71))

## [0.7.0](https://github.com/near/near-api-rs/compare/near-api-types-v0.6.1...near-api-types-v0.7.0) - 2025-10-13

### Added

- removed near-sandbox from near-api ([#69](https://github.com/near/near-api-rs/pull/69))
- updated types to the latest version, added support for DeterministicAccountStateInit ([#68](https://github.com/near/near-api-rs/pull/68))
