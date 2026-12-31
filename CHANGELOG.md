# Changelog

## [Unreleased]

## [0.4.0] - 2026-12-31

### Changed

- Local package version now tracks release tags (0.3.7 for v0.3.7); release workflow validates and stamps npm plugin versions.

## [0.3.7] - 2026-12-29

### Changed

- Regression-tested on DSH 0.4.0-rc.2 macOS desktop on 2026-12-29: telemetry audit found the same seven rows, `verify-web.mjs` passed 6/6, and the README compatibility table gained the rc.2 row.

## [0.3.6] - 2026-12-28

## [0.3.5] - 2026-12-27

## [0.3.4] - 2026-12-27

### Changed

- Updated README.md compatibility table, top tested note, Verified result section, and Verify it yourself section to personal testing only: DSH 0.3.0-rc.5 macOS desktop/Linux web and 0.4.0-rc.1 macOS desktop; removed upstream Windows 0.2.2-rc.5 claims and used the fork verifier.
- Updated LICENSE copyright holder and package.json author to Kinsman4249/Ethan Antonio while preserving upstream attribution.

## [0.3.3] - 2026-12-27

### Changed

- Added a `## Pinning for cybersecurity` note to README.md explaining that upstream fork ScarletKc/dsh-no-telemetry commit 5e77b4c (package 0.1.0) is pinned for cybersecurity reasons and the automated tooling chain checks downloaded upstream code.
- Genericized README install and verification directions with direct GitHub and local-clone options using `<profile>` and `<path-to-repo>` placeholders.

## [0.3.2] - 2026-12-27

### Changed

- Added upstream attribution link to README.md naming ScarletKc/dsh-no-telemetry.

## [0.3.1] - 2026-12-27

### Added

- Added a `## DSH compatibility` table to README.md mapping tested DSH versions to release/branch and verification notes.

## [0.3.0] - 2026-12-27

### Added

- Added a "Changes in this fork" section to README.md highlighting the package rename, English-only rewrite, icon wiring, local verifier change, and release history.
- Added template scaffolding: `.github/workflows/release.yml` (bundles `.tar.gz` and `.zip` release assets), `lint-ascii.yml`, issue templates, PR template, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, and `SECURITY.md`.

## [0.2.0] - 2026-12-27

### Changed

- Renamed the package to `@Kinsman4249/dsh-no-telemetry`; updated the bundle row, host export name, package metadata, and README install links.
- Rewrote README.md in English-only direct voice and removed README.zh.md.
- Wired the existing icon.svg into package.json icon metadata.

## [0.1.1] - 2026-12-27

### Changed

- Ignored macOS `.DS_Store` metadata in `.gitignore`; documentation and
  verification notes remain current for DSH 0.4.0-rc.1.

## [0.1.0-local.1] - 2026-12-25

### Added

- Created the Kinsman4249 fork at upstream commit `5e77b4c`, package version
  0.1.0.
- Added the custom `verify/verify-web.mjs` verification script.
