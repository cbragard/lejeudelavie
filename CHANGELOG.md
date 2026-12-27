# Changelog

## [1.1.14] — 2026-12-27

### Changed
- Update dependencies within their current major: `@vue/test-utils` 2.4.10 to 2.6.0, `eslint` 10.12.0 to 10.17.0, `eslint-plugin-vue` 10.11.1 to 10.14.0, `sass` 1.105.1 to 1.109.0, `vue-i18n` 11.4.27 to 11.5.3, and the lockfile. `@e-xode/vui` stays at 0.7.4.

## [1.1.13] — 2026-12-24

### Changed
- Lockfile refresh within the declared ranges, without `--force`: `axios` 1.20.0 to 1.23.0, `postcss-selector-parser` 7.1.6 to 7.2.1, `vue` 3.5.43 to 3.5.48, `@vitejs/plugin-vue` 6.0.7 to 6.1.2 and transitive packages. `@e-xode/vui` stays at 0.7.4. `npm audit`: 0 vulnerabilities.

## [1.1.12] — 2026-12-23

### Changed
- The Content-Security-Policy is now sent by the application's own nginx instead of the reverse proxy. Same policy, byte for byte.

## [1.1.11] — 2026-12-22

### Fixed
- Clear the critical `vite` advisory (GHSA-p4f5-76q4-ffq7, remote code execution through a network-exposed dev server) without `--force`: `vite` 8.3.5 to 8.4.5 (lockfile refresh; `rolldown` and `postcss` follow). The same `npm audit fix` clears `parse5` (high, dev-only via `jsdom`, 8.0.1 to 8.1.1) and `semver` (medium, 7.8.5 to 7.8.6). `npm audit`: 0 vulnerabilities.

## [1.1.10] — 2026-12-09

### Fixed
- Clear the Dependabot alerts on `cross-spawn` (critical and high, ReDoS) and `vue-i18n` with its `@intlify/core-base` and `@intlify/shared` (high, `escapeParameter` and `sanitizeTranslatedHtml` bypasses) without `--force`: `cross-spawn` 7.0.6 to 7.1.2 (lockfile refresh), `vue-i18n` 11.4.16 to 11.4.27 (same minor, pinned in `package.json`; `@intlify/*` follow). `npm audit`: 0 vulnerabilities.

## [1.1.9] — 2026-11-13

### Fixed
- Clear the Dependabot alerts on `glob` (AbortSignal cancellation bypass) and `minimatch` (globparts DoS) with `overrides` to `glob` ^14.0.2 and `minimatch` ^11.0.1 (no `--force`); both are dev-tooling only (eslint, @vue/test-utils) and never reach the production image, which ships only `dist/`. `npm audit`: 7 moderate to 0.

## [1.1.8] — 2026-11-03

### Changed
- Move the runtime to Node 26 LTS: `docker/build` (builder and runner) and `docker/dev` images on `node:26-alpine`, CI workflows on `node-version: 26`.

## [1.1.7] — 2026-10-29

### Changed
- Replace the jest 29 toolchain with vitest 4.1.12 (`vitest.config.mjs`: Vue plugin, `@` alias, jsdom); dev-only,
  `npm audit` drops from 35 findings to 0. Add a mount test for `app.vue` (`src/app.spec.mjs`).
- Dev server: allow `*.dev.e-xode.net` (plus `VITE_ALLOWED_HOSTS`) in the Vite dev server and bind the dev port
  to loopback in `docker-compose.yml`.

### Fixed
- Clear the 3 open Dependabot alerts and the 2 high `npm audit` advisories with a non-breaking lockfile
  refresh (no `--force`): `vite` 8.1.5 to 8.3.5 (dev tooling, launch-editor and dev-server advisories) and
  `follow-redirects` 1.16.0 to 1.16.1 (via `@e-xode/vui` / `axios`, GHSA-q3jh-wrc6-jgq8 and GHSA-8r9p-f939-6h3c).
- Clear the `undici` high advisories (dev-only, via `jsdom`) with a lockfile refresh: 7.30.0 to 7.30.1.
- Clear the `vue-i18n` high advisory (GHSA-83rm-6c8r-g728, XSS through `srcdoc` in translation messages): `vue-i18n` 11.4.13 to 11.4.16, with the `@intlify/*` packages following in the lockfile. `npm audit` now reports 0 vulnerabilities.

## [1.1.6] — 2026-10-15

### Changed
- Bump bundled dependencies: `vue-i18n` 11.4.5 to 11.4.13, `@fortawesome/fontawesome-free` 7.2.0 to
  7.3.1, `dayjs` 1.11.21 to 1.11.23, `sass` 1.102.0 to 1.105.1. Dev tooling: `eslint` 10.12.0,
  `eslint-plugin-vue` 10.11.1, `globals` 17.13.0. CI: `actions/checkout` and `actions/setup-node`
  to v7. The 2 open Dependabot alerts (`braces`, `sprintf-js`, jest 29 toolchain, dev-only, no
  patched version published) stay open.

## [1.1.5] — 2026-10-06

### Fixed
- Clear the 16 open Dependabot alerts (6 `axios`, 10 `undici`; 8 high) and the fixable `npm audit`
  advisories with a non-breaking lockfile refresh (no `--force`): `axios` 1.19.0 to 1.20.0 (via
  `@e-xode/vui`, the `overrides` range `^1.18.0` already allowed it), `undici` 7.29.0 to 7.30.0 (via
  `jsdom`, test tooling only), `brace-expansion` to 1.1.21 / 2.1.7 / 5.0.12, and `vue` /
  `@vue/server-renderer` to 3.5.43 (`vue` range raised to `^3.5.43`; server-renderer XSS advisory
  GHSA-g2v6-rqmx-r4w6). The 35 remaining `npm audit` findings are all the `jest` 29 toolchain
  (`braces`, `micromatch`, `js-yaml`, `sprintf-js`, `@jest/*`), dev-only and never bundled; the fix
  is `jest` 30, a breaking change blocked by `@vue/vue3-jest` (see CLAUDE.md), left for decision.
  The repo has no test specs; validation was `npm ci`, lint, `npm run build` and a local Docker
  image build, all passing.

## [1.1.4] — 2026-09-19

### Fixed
- Clear all 4 open npm audit advisories (2 high / 1 moderate / 1 low; 5 Dependabot alerts,
  `browserslist` counted twice), all counted as production since this repo has no
  `devDependencies`: bump `browserslist` to 4.29.0 (unbounded memory growth / prototype write via
  `browserslist-stats.json`), `baseline-browser-mapping` to 2.11.25 (process termination on
  invalid input), `js-yaml` to 3.15.2 (unbounded CPU via `maxTotalMergeKeys`), and
  `postcss-selector-parser` to 7.1.6 (uncontrolled AST recursion DoS). All four are transitive (via
  `@babel/preset-env`, `@vue/vue3-jest`, `eslint-plugin-vue`) — a lockfile refresh (`npm audit fix`,
  no `--force`) sufficed, `package.json` ranges unchanged. `npm audit`: 0 vulnerabilities (full and
  `--omit=dev`). lint + build pass; the repo has no test specs (`test:unit` matches nothing), so
  validation was manual: served `dist/` via `npm run preview` and confirmed `index.html` plus the
  built JS/CSS bundles return 200 with the expected byte sizes — the Game-of-Life grid interaction
  itself was not exercised in a live browser this pass.

## [1.1.3] — 2026-08-13

### Changed
- Docker runtime aligned on the fleet-standard `node:node` pattern (see `e-xode/vui`): runner image
  switched from `nginx:1.27-alpine` to `node:24-alpine` + `apk add nginx supervisor`, container now
  runs as `node` (UID/GID 1000) instead of the built-in `nginx` user (UID 101). Access/error logs
  are now real files under the bind-mounted `/app/logs` instead of stdout/stderr symlinks, so the
  same `chown -R 1000:1000` deploy-script pattern used by every other app now applies here too —
  removes the special case flagged in `e-xode/scripts#10`. SPA routing behavior unchanged.

## [1.1.2] — 2026-08-11

### Fixed
- Clear all 30 open Dependabot advisories (16 high / 14 medium): bump the `axios` override from
  `^1.17.0` to `^1.18.0` (resolves 1.19.0 — prototype pollution, NO_PROXY bypass, form-serializer
  `maxDepth`/`maxBodyLength` bypasses, deep recursion DoS), `brace-expansion` to 5.0.9/2.1.4/1.1.18
  (DoS via unbounded intermediate arrays across the three major versions present in the tree),
  `undici` to 7.29.0 (response desync, cache/cookie information disclosure, CRLF injection),
  `nanoid` to 3.3.18 (indefinite loop on zero/negative size), `immutable` to 5.1.9 (32-bit trie
  overflow, hash-collision DoS), `postcss` to 8.5.26 (sourceMappingURL arbitrary file read), and
  `js-yaml` to 3.15.1 (quadratic CPU consumption in `!!omap` resolution). All transitive; a
  lockfile refresh (`npm install` + `npm audit fix`, no `--force`) sufficed — every bump stayed on
  its existing major version. `npm audit`: 0 vulnerabilities. lint + build pass; the repo has no
  tests, so the built SPA was validated manually (served `dist/`, confirmed the grid renders and
  the simulation evolves after START).

## [1.1.1] — 2026-07-17

### Fixed
- Clear all 11 open npm audit advisories (5 high): bump `undici` to 7.28.0 (TLS certificate validation bypass via dropped `requestTls` in the SOCKS5 `ProxyAgent`, cross-origin routing through SOCKS5 pool reuse, WebSocket DoS), `form-data` to 4.0.6 (CRLF injection), `vite` to 8.1.5 (`server.fs.deny` bypass and launch-editor NTLMv2 leak), and `js-yaml` to 3.15.0 (quadratic DoS).

### Changed
- Bump `vue-i18n` to 11.4.5 and `eslint-plugin-vue` to 10.9.2.

## [1.0.0] — 2026-05-31

### Added
- Docker image build and publish to GHCR, triggered on `v*` tags.
- Dockerized development and production environments.

### Changed
- Upgrade all dependencies to their latest versions (Vite 8 and others).
- Bump the dev Docker image from Node 21 to Node 22 for npm engine compatibility.
- Improve grid rendering performance: `shallowRef` for the board and `v-memo` on cells.

### Fixed
- `docker-compose`: drop the obsolete `version` key and isolate the container's `node_modules` via an anonymous volume to avoid a host/container libc mismatch.
