# w3c/vc-di-ed25519signature2020-test-suite ChangeLog

## 1.1.1 - 2026-12-dd

### Fixed
- Set the test credential's `issuer` to the controller of the key that signs
  it. The issuer was hardcoded to a DID that only matched the signing key when
  `KEY_SEED_DB` was set, so verifiers that check issuer against the
  verification method controller failed the "valid VC" test when the default
  key seed was used.

## 1.1.0 - 2023-12-21

### Added
- Add a default key seed for test data generation.

### Fixed
- Interop test reports results more accurately.

## 1.0.0 - 2023-11-09

### Added
- Add a new reporter option that generates the JSON used to create the report.

### Changed
- Use `@digitalbazaar/mocha-w3c-interop-reporter@1.5.0`.

## Before 1.0.0

- See git history for changes.
