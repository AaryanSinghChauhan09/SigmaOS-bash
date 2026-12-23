# SigmaOS-bash

SigmaOS integration for Bash shell integration: package management, config deployment, and CLI helpers.

## Overview

`SigmaOS-bash` — SigmaOS integration for Bash shell integration: package management, config deployment, and CLI helpers. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.
See `STATUS.md` for current state and next steps.

## Debian-Track Readiness (Debian/Mint-style stability)

On the Debian track, `sigmaos-bash` integration must work with `apt`/`dpkg`-managed systems:

- [ ] Signed `.deb` publish into `trixie-sigmaos` via `SigmaOS-pkgs-deb/scripts/publish-deb.sh` (maintainer GPG key `SIGMAOS_DEB_SIGN_KEY` from CI secrets).
- [ ] Repo served over HTTPS at `SIGMAOS_DEB_REPO_URL`; referenced when building the Debian live image.
- [ ] Installed-system verification on clean trixie: `apt install sigmaos-bash`; `piuparts` install/upgrade and `autopkgtest` smoke green in CI.
- [ ] Bash helpers parse Debian `sources.list`/`.sources` correctly and never invoke pacman on Debian targets.

## Maintenance & R&D (Debian-like stability)

- Track Debian `bash` stable releases and backport safe shell semantics compatible with SigmaOS identity.
- Maintain a compatibility matrix: every bash-builtin/flag vs. Debian reference behavior, with exit-code fidelity notes.
- Regression watch: run bash integration tests on every Debian point release in CI; record results in `wiki/Regression-matrix.md`.
- Research: reproducible shell-script builds and deterministic config deployment.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet tooling and registry source
