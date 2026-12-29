# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### CI & Dependencies
- **Security & Lockfile Hygiene**: Resolved `RUSTSEC-2026-0649`, `RUSTSEC-2026-0650`, and `RUSTSEC-2026-0659` by upgrading `serde_json` (`1.0.157`), replaced yanked `serde` crates (`1.0.230`), raised direct dependency minimums in `Cargo.toml` (`serde`, `serde_json`, `rand`), and updated MSRV-compatible lockfile dependencies without duplicating `windows-sys`.
- **Workflow Modernization**: Migrated from EOL `rustsec/audit-check` to `rustsec/actions/cargo-audit-install`, switched macOS test and release runners to `macos-15-intel` with a `30` minute test timeout, upgraded GitHub Actions to Node 24-compatible majors (`checkout@v7`, `upload-artifact@v7`, `download-artifact@v8`, `action-gh-release@v3`), and added `x86_64-pc-windows-gnu` to `deny.toml`.

## [0.3.0] - 2026-11-28

### Added
- **Curriculum & Telemetry**: Isolated weak-key heatmaps per course, tracked average WPM across Speed and Review modes, added configurable difficulty modes, and added post-lesson return handling (`#4`).

### CI & Packaging
- **Multi-OS CI & Checksums**: Added `cargo-deny` supply-chain and license checks, expanded multi-OS test matrix and musl/docs validation, fixed release checksum ordering, and synchronized v0.3.0 package manifests (`#5`).

## [0.2.0] - 2026-11-22

### Changed
- **Toolchain & Compatibility**: Trimmed unused `ratatui` features, eliminated let-chains for clean MSRV `1.88.0` compilation, and fixed openSUSE Leap 15.6 offline vendored builds.

### Documentation & Packaging
- **Distribution Parity**: Documented the multi-OS package manager install matrix (`#3`) and synchronized `0.2.0` manifests across Copr/RPM, openSUSE OBS, Debian, AUR, KISS, Nix, Gentoo, Alpine, Void, Homebrew, and Scoop.

## [0.1.1] - 2026-11-22

### Added
- **Release & Security Pipeline**: Modernized toolchain to Rust Edition 2024 (MSRV `1.88.0`), added automated multi-OS release and packaging pipelines (`#1`, `#2`), and published `SECURITY.md`.
