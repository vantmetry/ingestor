# vantmetry-ingestor

Binary releases for the Vantmetry ingestor service.

The ingestor is the server-side component of [Vantmetry](https://vantmetry.com) that accepts browser error and log events over WebTransport (QUIC/HTTP3) and HTTP, storing them in DuckDB for fast analytical queries.

**Source code is not public.** This repository exists solely to distribute compiled binaries via GitHub Releases.

## Downloads

Find the latest release on the [Releases page](../../releases).

Each release includes:

- `vantmetry-ingestor_linux_amd64` — Linux AMD64 binary
- `checksums.txt` — SHA256 checksums for verification

## Versioning

Releases follow `vX.Y.Z` semver. Tags are pushed from the private source repository and CI builds the binary automatically.
