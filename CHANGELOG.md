# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] - 2026-12-22

### Fixed

- Support the Biome 2.4+ `location.path` format (plain string) in addition to
  the legacy format (`{ "file" => "..." }`). Previously, running against
  Biome 2.4+ raised `TypeError: String does not have #dig method`.
- Support the other Biome 2.4+ JSON reporter changes: `start`/`end` line
  positions, plain string messages, and formatter diagnostics without a diff
- Normalize absolute and relative diagnostic paths before matching changed files
- Correct line resolution for multibyte UTF-8 source code with Biome < 2.4

### Security

- Prefix changed file paths starting with `-` with `./`. A changed file named like a
  Biome option (e.g. `--write`) was interpreted as an option, which could
  silence diagnostics or rewrite files in the working tree.

## [0.1.1] - 2026-01-12

### Fixed

- Suppress Biome's non-actionable stderr warnings (e.g., "--json option is unstable")

## [0.1.0] - 2026-01-09

### Added

- Pronto runner for Biome linter
- Support for JS, TS, JSX, TSX, JSON files
- Configuration via `.pronto.yml` or `.pronto_biome.yml`
- `BIOME_EXECUTABLE` environment variable
