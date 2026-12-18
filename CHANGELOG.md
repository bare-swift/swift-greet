# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed
- Minimum toolchain raised to Swift 6.4 (`swift-tools-version: 6.4`), per [RFC-0044](https://github.com/bare-swift/bare-swift/blob/main/rfcs/0044-swift-6.4-toolchain-floor.md). CI now builds and tests on Swift 6.4 on macOS and Linux. No source or API changes.

## [0.1.1] - 2026-12-18

### Changed
- Dropped the Foundation import; whitespace trimming now uses the stdlib `Character.isWhitespace`. The demo package is now Foundation-free like the rest of the ecosystem.

## [0.1.0] - 2026-05-04

### Added
- Initial release.
- `Greet.greet(name:)` — polite greeting with whitespace trimming and "friend" fallback.
