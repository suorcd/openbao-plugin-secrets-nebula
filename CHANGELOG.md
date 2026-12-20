# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Repository is now standalone rather than a fork, with `main` as the default branch; the original fork is archived at suorcd/openbao-plugin-secrets-nebula-fork-archive. Clone and release URLs are unchanged.
- Actions pinned by commit SHA and GoReleaser pinned to v2.20.6; Dependabot enabled for Go modules and GitHub Actions; branch protection on `main`.

## [v2.10.4] - 2026-12-19

### Changed
- Upgraded `golang.org/x/crypto` v0.59.0 → v0.62.0, with indirect updates to `golang.org/x/net` v0.65.0, `golang.org/x/sys` v0.51.0, `golang.org/x/text` v0.45.0, `google.golang.org/grpc` v1.86.0, and the `google.golang.org/genproto/googleapis/rpc` snapshot to 2026-12-14
- Updated flake inputs to nixpkgs 2026-12-16, which ships Go 1.27.4 (matching `.goversion`); regenerated `vendorHash`
- OpenBao `api/v2` and `sdk/v2` stay at v2.7.1 because upstream still has not published Go module tags for server v2.7.4; validated the rebuilt plugin against an OpenBao v2.7.4 server
- `slackhq/nebula` stays at v1.12.0, which is still the latest release
- `github.com/armon/go-metrics` stays at v0.4.1 and `github.com/hashicorp/go-metrics` at v0.6.1 due to the upstream module-path/compat constraints

## [v2.10.3] - 2026-11-28

### Changed
- Refreshed indirect Go dependencies: `go-jose/go-jose/v4` v4.1.4 → v4.1.9, `hashicorp/go-uuid` v1.0.3 → v1.0.4, `mattn/go-colorable` v0.1.15 → v0.1.16, `go.yaml.in/yaml/v3` v3.0.5 → v3.0.6, `golang.org/x/net` v0.62.0 → v0.63.0, `golang.org/x/time` v0.15.0 → v0.16.0, `google.golang.org/grpc` v1.83.2 → v1.85.0, and the `google.golang.org/genproto/googleapis/rpc` snapshot to 2026-11-23
- Updated flake inputs to nixpkgs 2026-11-27, which now ships Go 1.27.4 (matching `.goversion`); regenerated `vendorHash`
- Direct dependencies are unchanged: OpenBao `api/v2` and `sdk/v2` stay at v2.7.1 because upstream still has not published Go module tags for server v2.7.2/v2.7.3, while `slackhq/nebula` v1.12.0 and `golang.org/x/crypto` v0.59.0 are already the latest releases
- `github.com/armon/go-metrics` stays at v0.4.1 and `github.com/hashicorp/go-metrics` at v0.6.1: newer `armon` tags declare the `hashicorp` module path, and go-metrics v0.7.0 drops the `compat` package the OpenBao SDK imports

## [v2.10.2] - 2026-11-18

### Added
- CI workflow (`test.yml`) running on push to `feature/main-v2-dev` and on pull requests: `go mod tidy -diff`, build, vet, test, `goreleaser check`, plus a `nix build` job that guards the flake `vendorHash`

### Changed
- Bumped `slackhq/nebula` to v1.12.0; only the `cert` package is imported, so the v1.12 embedder breaking changes do not apply and no source changes were needed. Nebula now rejects empty names or empty-string groups when signing; the plugin already enforces non-empty names and drops empty groups
- Bumped `golang.org/x/crypto` to v0.59.0, which also raised the indirect `x/net` (v0.62, up from v0.60), `x/sys`, and `x/text` modules; no other transitive modules in `go.mod` changed
- Raised the `go.mod` directive to 1.27.3 (Nebula v1.12.0's minimum) and `.goversion` to 1.27.4
- Updated flake inputs and the Nixpkgs pin so the Nix build uses Go 1.27.3; regenerated `vendorHash`
- OpenBao `api/v2` and `sdk/v2` stay at v2.7.1: the upstream v2.7.2 server release has not published Go module tags yet
- Release notes no longer exclude `chore:` commits; that filter had left the Changelog section of published releases empty

### Fixed
- Backfilled the v2.10.1 release notes with the change list

## [v2.10.1] - 2026-10-09

### Changed
- Upgraded OpenBao deps to `api/v2 v2.7.1` and `sdk/v2 v2.7.1` (includes the SDK audit-log plaintext leak fix GHSA-8xxq-mq9m-xmhw, present in sdk v2.6.3+), plus transitive module updates from `go get -u`
- Bumped `slackhq/nebula` dependency to v1.11.2 (cert API unchanged, no source changes)
- Bumped `golang.org/x/crypto` to v0.58.0
- Bumped `.goversion` to 1.27.2; release workflow moved to `actions/setup-go@v7` and now reads the pin via `go-version-file`
- Updated flake inputs and Nixpkgs pin

### Fixed
- README download URLs pointed at the nonexistent `v2.1.0` release (404); they now reference the real tag
- CHANGELOG reconciled with the actual release tags (`v2.10.0`, previously recorded as `v2.1.0`; added missing `v2.0.5`)
- Release-notes footer compared against the upstream `mkrauser` repo where the v2.x tags don't exist; it now compares on `suorcd`. The install snippet also now matches the README (`bao plugin register ... secret openbao-plugin-secrets-nebula`)
- The `-X main.version` ldflag had no target; the plugin now declares a `version` variable and logs it at startup
- LICENSE placeholders filled (Matthias Krauser 2025, suorcd 2026) and the flake metadata corrected to MIT to match the LICENSE file and README
- The Nix-built binary now stamps its version via `-X main.version` (flake `ldflags`); it previously reported `dev`
- README clone snippet and indented code fences fixed; stale AGENTS.md notes corrected and the commit-trailer convention documented

## [v2.10.0] - 2026-09-03

### Added
- Bumped `slackhq/nebula` dependency to v1.11.1 (cert API unchanged, no source changes)

### Changed
- Bumped Go toolchain to Go 1.27 (`go.mod`), with `.goversion` and release workflow on 1.27.1
- Updated flake inputs and Nixpkgs pin
- Upgraded OpenBao deps to `api/v2 v2.6.0` and `sdk/v2 v2.6.2`, plus transitive module updates from `go get -u`

## [v2.0.5] - 2026-07-23

### Fixed
- Updated GoReleaser config to the v2 schema and bumped CI Go to 1.26

## [v2.0.4] - 2026-07-23

### Added
- Bumped `slackhq/nebula` dependency to v1.11.0 (cert API unchanged, no source changes)

### Changed
- Bumped Go version to 1.26.0, updated flake inputs

## [v2.0.3] - 2026-06-30

### Fixed
- **Critical**: replaced `ed25519.GenerateKey` with native `curve25519.X25519` key
  generation for node certificates (`/issue` endpoint). Previously the cert embedded
  an Ed25519 public key but claimed `Curve_CURVE25519`, causing Nebula V2 to reject
  the keypair due to a mathematical mismatch during scalar multiplication.

## [v2.0.2] - 2026-06-26

### Added
- OpenAPI specification (`openapi.yaml`) for all plugin endpoints

### Changed
- Renamed `/sign/{name}` endpoint to `/issue/{name}` to reflect that the plugin
  generates keypairs internally
- Updated README with comprehensive usage documentation

### Fixed
- Fixed X25519 private key PEM encoding to use the raw 32-byte seed

## [v2.0.1] - 2026-06-26

### Changed
- Updated CI workflow (GitHub Actions) to latest versions
- Bumped Go version to 1.25

## [v2.0.0] - 2026-06-25

### Added
- **Nebula V2 certificate support**: upgraded `slackhq/nebula` to v1.10.3+
- Nix flake for deterministic builds and development environment
- Build and dev server targets via Makefile

### Changed
- All certificate operations now issue and parse Nebula V2 certificates exclusively
- Imported CAs must be Nebula V2 format

## [1.0.1] - 2025-08-05

### Added
- Changelog

### Changed
- Fixed typo in goreleaser config

## [1.0.0] - 2025-08-05

### Added
- Basic CA certificate management
  - Generate new CA certificates
  - Import existing CA certificates
  - Read CA certificate information
- Node certificate management
  - Issue node certificates
  - List issued certificates
  - View certificate details
  - Revoke certificates
- CA certificate rotation functionality
  - Support for rotating CA with backup preservation
  - Ability to read both current and old CA certificates
  - Automatic backup of old CA during rotation
- Automated certificate cleanup (tidy) functionality
  - Configurable cleanup of expired certificates
  - Configurable cleanup of revoked certificates
  - Safety buffer period configuration
  - Manual and scheduled cleanup operations

### Changed
- Improved CA certificate management
  - Added validation for CA rotation operations
  - Enhanced error messages for CA operations
- Updated README with comprehensive documentation
- Restructured project layout for better maintainability

### Security
- Added validation to prevent unintended CA overwrites
- Added safety checks for CA rotation operations

[Unreleased]: https://github.com/suorcd/openbao-plugin-secrets-nebula/compare/v2.10.4...HEAD
[v2.10.4]: https://github.com/suorcd/openbao-plugin-secrets-nebula/compare/v2.10.3...v2.10.4
[v2.10.3]: https://github.com/suorcd/openbao-plugin-secrets-nebula/compare/v2.10.2...v2.10.3
[v2.10.2]: https://github.com/suorcd/openbao-plugin-secrets-nebula/compare/v2.10.1...v2.10.2
[v2.10.1]: https://github.com/suorcd/openbao-plugin-secrets-nebula/compare/v2.10.0...v2.10.1
[v2.10.0]: https://github.com/suorcd/openbao-plugin-secrets-nebula/compare/v2.0.5...v2.10.0
[v2.0.5]: https://github.com/suorcd/openbao-plugin-secrets-nebula/compare/v2.0.4...v2.0.5
[v2.0.4]: https://github.com/suorcd/openbao-plugin-secrets-nebula/compare/v2.0.3...v2.0.4
[v2.0.3]: https://github.com/suorcd/openbao-plugin-secrets-nebula/compare/v2.0.2...v2.0.3
[v2.0.2]: https://github.com/suorcd/openbao-plugin-secrets-nebula/compare/v2.0.1...v2.0.2
[v2.0.1]: https://github.com/suorcd/openbao-plugin-secrets-nebula/compare/v2.0.0...v2.0.1
[v2.0.0]: https://github.com/suorcd/openbao-plugin-secrets-nebula/compare/v1.0.1...v2.0.0
[1.0.1]: https://github.com/suorcd/openbao-plugin-secrets-nebula/releases/tag/v1.0.1
[1.0.0]: https://github.com/suorcd/openbao-plugin-secrets-nebula/releases/tag/v1.0.0
