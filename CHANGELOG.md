# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.3] - 2026-12-11

### Security

- Update rusqlite to 0.43.0, bundling SQLite 3.54.1 (libsqlite3-sys 0.39) and fixing RUSTSEC-2026-0459 (CVE-2026-119375): a crafted database/WAL pair could make queries return uninitialized memory from the process.
- Update libz-sys to 1.1.31, fixing RUSTSEC-2026-0418: the build script printed the full build environment (potentially including secrets) into `target/`.

### Changed

- Update Tokio to 1.54.1, tokio-postgres to 0.7.19, clap to 4.6.10, clap_complete to 4.6.12, regex to 1.13.2, and openssl to 0.10.82.

## [0.2.2] - 2026-10-24

### Fixed

- Update ctutils to 0.4.4 and Tokio to 1.53.3 for RustSec fixes.
- Honor the configured CI report format and explicit CLI color mode.
- Enable CI exit codes in safe-migrate while preserving plan-only behavior.
- Keep database credentials out of command hints.
- Reject simultaneous TARGET and --schema inputs.
- Create config files atomically without overwriting existing paths or following dangling symlinks.

## [0.2.0] - 2026-04-06

### Added

- `.dbdiff.yml` configuration file with table/column ignore patterns
- `--config <FILE>` CLI flag (defaults to `.dbdiff.yml`)
- MySQL/MariaDB schema introspection via `information_schema`
- SQLite schema introspection via `PRAGMA` commands
- Cargo feature flags: `postgres`, `mysql`, `sqlite` (all enabled by default)
- Column ignore patterns: `*.column`, `table.*`, `table.column`

### Changed

- Database backends are now optional via feature flags
- `tokio-postgres` is now an optional dependency (feature `postgres`)

## [0.1.0] - 2024-04-06

### Added

- Initial release
- PostgreSQL schema introspection via `information_schema` and `pg_indexes`
- SQL file parser for `CREATE TABLE` and `CREATE INDEX` statements
- Schema diff engine: tables, columns, indexes (added / removed / modified)
- Migration SQL generation with safe ordering (DROP INDEX → DROP COLUMN → DROP TABLE → CREATE TABLE → ADD COLUMN → ALTER COLUMN → CREATE INDEX)
- Colored terminal output with diff markers (`+` / `-` / `~`)
- `--ci` flag with non-zero exit code on schema drift
- `--out` flag to write migration SQL to a file
- `--dry-run` flag for preview without side effects
- `--format json` for machine-readable output
- Locking warnings for dangerous ALTER operations
- `.dbdiff.yml` configuration file support (ignore tables/columns)

[Unreleased]: https://github.com/rekurt/dbdiff/compare/v0.2.3...HEAD
[0.2.3]: https://github.com/rekurt/dbdiff/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/rekurt/dbdiff/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/rekurt/dbdiff/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/rekurt/dbdiff/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/rekurt/dbdiff/releases/tag/v0.1.0
