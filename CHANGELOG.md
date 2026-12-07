# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.2] - 2026-12-07

### Security
- Resolved all `npm audit` findings (12 → 0: 1 critical, 7 high, 3 moderate, 1 low) by updating transitive dependencies:
  - `proxy-addr` 2.0.8 — IP spoofing via IPv4-mapped IPv6 trust subnet (critical)
  - `body-parser` 2.4.0 — denial of service via invalid limit / trailing compressed bytes
  - `ws` 8.23.1 — uninitialized memory disclosure and memory-exhaustion DoS
  - `zod` 4.6.7 — memory exhaustion validating oversized constrained collections
  - `qs` 6.17.1 — DoS and array-limit bypass
  - `vitest` 4.1.12 / `@vitest/mocker` — path traversal and code injection via mock registration (dev)
  - `vite` 8.4.1, `postcss` 8.5.34, `nanoid` 3.3.20, `source-map-js` 1.3.0, `esbuild` 0.28.2 (dev)

### Changed
- Bumped `tsx` dev dependency to `^4.23.15` (pulls patched `esbuild` 0.28.x)

## [0.1.1] - 2026-04-25

### Added
- `schwab-auth install` — interactive setup: credentials, HTTPS certs, OAuth flow, launchd plist install
- `schwab-auth login` — re-authenticate with Schwab via browser OAuth flow
- `schwab-auth logout` — clear stored token from keychain
- `schwab-auth configure` — update stored API credentials with optional immediate re-auth
- `schwab-auth status` — display current token state and refresh token expiry countdown
- `schwab-auth daemon` — background token refresh loop (used internally by launchd)
- `schwab-auth uninstall` — stop and remove daemon, optionally clear keychain credentials
- `KeychainTokenStore` — exported class for consumer apps to read the shared token via `createDelegatedAuth()`
- macOS notification when refresh token nears expiry (7-day window)
- `SCHWAB_KEYCHAIN_SERVICE` and `SCHWAB_REFRESH_INTERVAL_MS` env var overrides

[0.1.2]: https://github.com/MisterPea/schwab-auth-daemon/releases/tag/v0.1.2
[0.1.1]: https://github.com/MisterPea/schwab-auth-daemon/releases/tag/v0.1.1
