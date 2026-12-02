# Changelog

All notable changes to this package are recorded here.

## [0.1.0] - 2026-12-02

### Added

- `.env` parser with comments, `export`, single/double quotes, escapes, and
  trailing comments.
- `Env` map wrapper with `has`, `get`, `getOr`, `set`, `remove`, `keys`,
  `toMap`, and `len`.
- `Env.load`, `Env.loadOptional`, `Env.parse`, plus top-level `load` and
  `parse` helpers.
- NUL-byte and malformed-line rejection.
- Unit tests for quoting, comments, exports, empty values, and NUL rejection.
