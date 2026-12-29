# Changelog

All notable changes to this package are recorded here.

## [0.1.1] - 2026-12-29

Targets PickleScript 0.4.2. The API is unchanged, so this is a patch release.

### Fixed

- `rejects_nul` used the literal text `\u0000`, which is not a NUL byte, so the
  test never exercised the NUL check and failed on every compiler. It now builds
  a real NUL byte with `str([0 as byte])` and the check passes as intended.

### Changed

- The registry default points at `https://picklescript.xyz/api` instead of the
  legacy `picklescript.dpdns.org` host, so dependency traffic uses one canonical
  HTTPS origin.
- README documents that `.env` is read at run time, so a compiled binary picks
  up configuration changes on restart without a rebuild.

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
