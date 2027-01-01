# Changelog

All notable changes to the Agur integration for Gladys Assistant.

## [Unreleased]

## [0.1.6] - 2027-01-01

### Security

- The `ws` WebSocket library is updated to 8.23.4, which fixes two denial of
  service vulnerabilities (GHSA-rx28-c24h-x234, GHSA-w7p6-25gg-jppr).

## [0.1.5] - 2026-12-18

### Security

- The Docker image is now based on Alpine 3.25, which fixes the BusyBox and
  OpenSSL vulnerabilities of the previous base image.
- The `ws` WebSocket library is updated to 8.23, which fixes a memory-exhaustion
  denial of service (GHSA-37g9-w4hg-h9qr).
- BusyBox is upgraded in the Docker image, which fixes a heap buffer overflow
  in `wget` (CVE-2026-124747).

## [0.1.4] - 2026-11-30

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [0.1.3] - 2026-10-28

### Changed

- **Requires Gladys 5.3 or later.** The integration is now listed in the catalog
  categories of French Gladys instances only (Agur is a French water
  utility); it stays findable through the catalog search everywhere.

## [0.1.2] - 2026-10-13

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [0.1.1] - 2026-10-11

### Added

- First release: connect your Agur customer account, and follow each water
  contract in Gladys: meter index, consumption since the previous reading,
  average daily consumption, invoice amount and amount due.
- Creating a device fills its charts with the whole history of readings and
  invoices kept by the customer website.
- Requires Gladys 4.86.0 or later.
