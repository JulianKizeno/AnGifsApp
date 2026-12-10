# Security review — 2026-12-10

This updates the existing security PR. These changes have not been merged into the default branch. OSV advisory ranges were matched locally against lockfiles; no dependency inventory was uploaded to npm. Counts are advisory matches per package path, including development dependencies, not unique CVEs. High/moderate/low findings remain.

## AnGifsApp

Critical matches: 2 → 0. Remaining counts: {"HIGH": 121, "MODERATE": 148, "LOW": 13}.
Updates: cross-spawn, websocket-driver, tar.

- Resolved `cross-spawn` match: https://github.com/advisories/GHSA-ghv9-86vm-4v8m
- Resolved `websocket-driver` match: https://github.com/advisories/GHSA-v36f-rjg3-3v46

Build result: `{   "project": "AnGifsApp",   "manifest_sha256": "85433099d0fc90a8e6032a529eaa13c72793d469c78679cb41551c40293a5559",   "lock_sha256": "9e662f00f6e91be47f1bb426841524885da5a38284e9584784bf2a7efbeb846e",   "install_exit": 0,   "build_exit": 0 }`.

Validation uses npm installs with --ignore-scripts --legacy-peer-deps --no-audit. Legacy web builds use Node.js 24 and NODE_OPTIONS=--openssl-legacy-provider. Private applications are tested without publishing inventory data. Browser E2E, signed native releases and real external email/API delivery are not certified.
