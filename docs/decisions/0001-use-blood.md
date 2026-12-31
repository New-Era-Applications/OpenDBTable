# 0001: Use Blood

- **Status:** Accepted
- **Date:** 2026-12-31

## Context

OpenDBTable targets macOS, Windows, and Linux, with a long list of databases as future compatibility goals. The language decides how the project is organized, so it had to be chosen first.

## Decision

The project is written in [Blood](https://blood-lang.org). The workspace pins version 0.0.28, because Blood does not promise backward compatibility before 1.0.

## Consequences

**What helps**

- Its own libraries cover [native windows](https://github.com/anomalyco/blood/tree/v0.0.28/pkg/ui), a [common SQL interface](https://github.com/anomalyco/blood/tree/v0.0.28/pkg/sql), SQLite, PostgreSQL, and Redis. The Redis client is marked as early.
- Manifests limit which packages can use files, the network, and other host services.
- Tests can replace host services with in-memory versions.

**What it costs**

- **Maturity:** Blood is early pre-alpha. Its security policy says the ownership checker still accepts some unsafe programs.
- **Security:** its cryptography and TLS are unaudited, and its authors say not to use them in production. A database client depends on both to protect credentials and data.
- **Platforms:** macOS on Apple silicon and Linux x86-64 are tested in Blood's CI. Linux arm64 is cross-built, macOS on Intel is cross-compiled only, and Windows support is experimental.
- **Databases:** most of the target databases have no Blood client today. Each one will need a client written in Blood or a binding to a native library.

**Before any release that handles real credentials**

Choose how to protect connections without relying on unaudited TLS, and record it as a new decision.

## Sources

Checked on 2026-12-31, at version 0.0.28:

- [README](https://github.com/anomalyco/blood/blob/v0.0.28/README.md)
- [Security policy](https://github.com/anomalyco/blood/blob/v0.0.28/.github/SECURITY.md)
- [Build targets](https://github.com/anomalyco/blood/blob/v0.0.28/docs/targets.md)
- [Packages guide](https://github.com/anomalyco/blood/blob/v0.0.28/docs/guide/packages.md)
- [Package catalog](https://github.com/anomalyco/blood/blob/v0.0.28/pkg/README.md)
