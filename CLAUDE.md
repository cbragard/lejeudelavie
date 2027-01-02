# CLAUDE.md — Le Jeu de la Vie

> Conway's Game of Life as a Vue 3 rendering benchmark. Open source (MIT), single-component SPA (`src/app.vue`,
> `<script setup>`), built with Vite, served as static files by nginx.

## Stack

Vue 3, vue-i18n, `@e-xode/vui`, Vite, Vitest, SCSS. `package.json` is authoritative for versions; CI runs on Node 26.

## Commands

| Task | Command |
| --- | --- |
| Install | `npm ci` |
| Develop (Vite, port from `NODE_PORT`) | `npm run dev` |
| Lint | `npm run lint` |
| Test | `npm run test:unit` |
| Build | `npm run build` |
| Preview the production build | `npm run preview` |

No pull request check runs lint, tests or build: run all three before opening a pull request.

## Code rules

- Composition API only, always `<script setup>`.
- 4-space indentation (`.editorconfig`), single quotes, no semicolons, no trailing commas (ESLint).
- No code comments (`//`, `/* */`, `<!-- -->`) in `.vue`, `.mjs` and `.scss` files.
- No `console.*`.
- Styles stay out of `app.vue`: `<style lang="scss" src="./app.scss" />`.
- Theme colors come from the variables of `src/style.scss`, loaded with `@use './style' as *`.
- Library stylesheets are imported from `src/main.mjs`, never with SCSS `@import`.
- All visible text goes through `i18n.t('key')`, with the key in both `en` and `fr` of `src/messages.json`.
- This is a one-component benchmark: keep it simple.
- Never commit a credential, a token, or a private host name or address.

## Gotchas

- The only spec, `src/app.spec.mjs`, mounts `app.vue`: it catches a broken component or a missing library, not the
  game logic.
- The `fr` locale of `src/messages.json` is incomplete. Keep parity when adding keys.
- axios comes in through `@e-xode/vui`; the `overrides` entry of `package.json` sets its minimum version.
