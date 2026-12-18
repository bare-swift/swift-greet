# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.1.1] - 2026-12-18

### Changed
- Dropped the Foundation import; whitespace trimming now uses the stdlib `Character.isWhitespace`. The demo package is now Foundation-free like the rest of the ecosystem.

## [0.1.0] - 2026-05-04

### Added
- Initial release.
- `Greet.greet(name:)` — polite greeting with whitespace trimming and "friend" fallback.
