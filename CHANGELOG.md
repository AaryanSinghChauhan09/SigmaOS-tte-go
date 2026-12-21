# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `09a4ffb`)
- Add SECURITY.md (2026-12-02, `291d7ac`)
- Add docs directory (2026-12-02, `af2db2f`)
- Add CHANGELOG.md (2026-12-02, `d1c4edc`)
- Add shell CI workflow (2026-11-30, `0127659`)
- Add missing component files (2026-11-30, `801b2e1`)
- Add README with Wiki documentation link (2026-11-24, `723baf4`)
- Add AGENTS.md and COMPONENT.tomL (2026-11-23, `c1e79a8`)
- Add .gitignore and remove tracked binary (2026-02-07, `deb21af`)
- Add scene easing support and fix waves effect (2026-01-17, `1bcb9bc`)
- Implement thunderstorm effect with rain, lightning, and sparks (2026-01-17, `db968fc`)
- Implement waves effect with traveling wave animation (2026-01-16, `1642394`)
- Implement spray effect with character spray from origin (2026-01-16, `c3e5427`)
- Implement spotlights effect with search and expand phases (2026-01-16, `588db76`)
- Implement smoke effect with BFS spreading animation (2026-01-16, `3c64d8f`)

### Fixed

- Fix scene completion and blackhole explosion transition (2026-01-17, `86dda70`)
- Fix colorshift effect to properly terminate after cycles complete (2026-01-17, `eccd39c`)
- Fix unstable effect: proper motion paths and phase transitions (2026-01-17, `a88c66b`)
- Fix laseretch sparks to fade out after animation completes (2026-01-16, `50469ed`)
- Fix errorcorrect, highlight, and laseretch effects (2026-01-16, `16c7b97`)
- eliminate frame flickering with cursor-based rendering (2026-01-16, `f495dd1`)

### Changed

- Harden CI: least-privilege permissions, concurrency, job timeout (2026-12-07, `86074ca`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `441b083`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `13fc3a5`)
- SigmaOS fork branding (2026-11-23, `2e07a3c`)
- Update version (2026-02-07, `a62a1be`)
- Rewrite blackhole effect to match Python behavior (2026-01-17, `0a91284`)
- Rewrite vhstape effect to match Python behavior (2026-01-17, `d63ee29`)
