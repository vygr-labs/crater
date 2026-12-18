# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Crater is a free, GPL-3.0 scripture projection app for churches — an alternative to EasyWorship. It is an **Electron desktop app** whose renderer is built with **Astro + SolidJS**, styled with **Panda CSS**, and backed by **SQLite** (via `better-sqlite3`) for Bible / song / theme storage. A separate **Vite + Solid** web bundle implements the phone/tablet remote control surface.

## Commands

Package manager is **Yarn 4** (`packageManager: yarn@4.10.3`). Node + Electron native modules are rebuilt automatically by `postinstall` (`electron-builder install-app-deps`).

Day-to-day development:

- `yarn start` — runs the Astro dev server (port **7241**) and, once it's up, builds the backend (`tsc` + `tsc-alias`) and launches Electron pointing at the dev server. Use this for nearly all work.
- `yarn start:remote` — same as `start` but also runs the remote-web Vite dev server, for working on the phone remote UI.
- `yarn dev` / `yarn frontend:dev` — Astro dev server only (no Electron).
- `yarn remote:dev` — Vite dev server for `src/backend/remote/web` only.
- `yarn boot` — rebuild backend and launch Electron against an already-running frontend.

Builds & packaging:

- `yarn pre-build` — frontend (`astro build`) + remote (`vite build`) + backend (`tsc` + `tsc-alias`). Required before packaging.
- `yarn build` — runs `pre-build` then `electron-builder` (config in `electron-builder.yml`). Use the `build.yml` GitHub Action for releases — it auto-increments versions; manual git tags are no longer required.
- `yarn prepare` — runs `panda codegen` to regenerate `styled-system/`. Re-run after editing `panda.config.ts` or anything under `src/theme/`.

Lint / format:

- `yarn lint` — Prettier check + `backend:lint` + `frontend:lint`.
- `yarn lint:fix` — Prettier write across the repo.
- `yarn frontend:lint` — ESLint over `pages`, `components`, `layouts`, `utils`.
- `yarn backend:lint` — ESLint over `src/backend`.

There is **no test runner configured**. `src/backend/test.ts` is a scratch script, not a suite.

## Architecture

### Three build surfaces, one app

| Surface | Source | Builder | Output |
| --- | --- | --- | --- |
| Renderer (windows) | `src/pages/`, `src/components/`, `src/layouts/` | Astro 5 + Solid | `dist/` |
| Electron main process | `src/backend/` (excludes `remote/web/`) | `tsc -p src/backend` + `tsc-alias` | `src/backend/build/` |
| Phone remote UI | `src/backend/remote/web/` | Vite | `src/backend/remote/web/dist/` |

`package.json#main` points at `src/backend/build/main.js`, so the backend **must** be compiled before Electron starts — that's what `yarn boot` does. The two TS projects use different tsconfigs: the root `tsconfig.json` (Astro/strict) and `src/backend/tsconfig.json` (Node/ESNext, output to `build/`). Both share the `~/*` → `src/*` path alias, but only the backend pipes through `tsc-alias` to rewrite those imports for runtime.

### Renderer windows

Astro produces three pages, each loaded as a separate Electron `BrowserWindow` from `src/backend/main.ts`:

- `src/pages/index.astro` — **projection output** (the "stage" shown to the congregation; also used as the hidden NDI source window).
- `src/pages/controls.astro` — **operator controls** (schedule, song/scripture pickers, transport bar, theme editor, etc.).
- `src/pages/loader.astro` — splash/loading window shown during DB init.

The Astro dev server runs on **port 7241** (see `astro.config.mjs`); `yarn start` waits on `tcp:127.0.0.1:7241` before booting Electron, so changing that port requires updating both files.

### State

State lives in two layers and they are bridged carefully — read both before changing either:

1. **Renderer Redux store** (`src/utils/redux/store.ts`) with `appSlice` and `settingsSlice`, persisted via `redux-persist` (custom `ArrayTransform` JSON-stringifies the persisted slice). `electron-redux` syncs the store across BrowserWindows; `redux-state-sync` syncs across tabs/iframes inside a window.
2. **Backend SQLite databases** in `src/backend/database/` — separate dbs for the app (`app-db.ts`), Bible content (`bible-db.ts`), songs (`songs-db.ts`), and Strong's concordance (`strongs-db.ts`). Each db has a paired `*-operations.ts` module exposing typed query functions. Full-text search uses SQLite FTS via `fts-logic.ts`; FTS indexes are lazily initialized on first run (`initialize*FtsIndexIfEmpty`) and can be rebuilt (`rebuild*FtsIndex`).

The renderer talks to the backend via Electron IPC handlers wired up in `src/backend/main.ts` — that file is the canonical place to find which IPC channels exist.

### Remote control

`src/backend/remote/` runs an in-process WebSocket + HTTP server (`server.ts`, `manager.ts`) that serves the built `remote/web/dist/` bundle and pushes app state to phone/tablet clients. State pushed to remotes is shaped by `remote/types.ts` (separate from the renderer Redux types — keep them in sync intentionally). `manager.ts` is the seam: `updateRemoteState`, `setRemoteCommandHandler`, `registerRemoteIpcHandlers` are how `main.ts` plugs the remote into the app. Settings UI for this lives at `src/components/app/RemoteControlSettings.tsx`.

### NDI streaming

`src/backend/ndi/` (with `@vygr-labs/ndi-node`) exposes the projection output as an NDI source so OBS/vMix/Streamlabs can pick it up without going Live. When streaming is enabled but the app is not Live, `main.ts` spawns a hidden projection window so receivers always have a frame. Settings UI: `src/components/app/NDISettings.tsx`.

### Styling — Panda CSS

Panda generates `styled-system/` from `panda.config.ts` and the modules under `src/theme/` (tokens, recipes, slot recipes, animation styles, etc.). Multiple color palettes (`defaultPalette`, `neutralPalette`, `defaultSupportingPalette`, `defaultAbsenteePalette` from `src/utils/constants.ts`) are expanded across the standard 50–950 scale at codegen time, so adding a new palette means editing both `src/utils/constants.ts` and `panda.config.ts`, then re-running `yarn prepare`. Atomic recipes live in `src/utils/atomic-recipes.ts`.

### Component layout

`src/components/app/` holds the operator-facing UI; the rendering pipeline for the projection window is in `src/components/app/projection/` (`ProjectionDisplay.tsx`, `RenderProjection.tsx`, plus per-content renderers `RenderImage`, `RenderVideo`, `RenderStrongs`, `LogoBackground`). The recently refactored video flow (current branch `video-flow-rework`) splits responsibilities into **VideoStage** (the on-stage player), **VideoThumbnail** (lazy-loaded preview), and **VideoBackground** — keep this separation when extending video behavior; do not collapse them back into a single component.

## Conventions

- **Path alias**: import from `~/...` (mapped to `src/*`) rather than long relatives. The backend tsconfig has the same alias and relies on `tsc-alias` to rewrite at build.
- **Module system**: `"type": "module"` in `package.json`. Backend imports must use the `.js` extension on relative paths (e.g. `import { ... } from "./constants.js"`) because output is ESM Node.
- **Prettier** is the formatter of record (`.prettierrc`); `yarn lint` will fail on formatting drift. Run `yarn lint:fix` before committing.
- **Licensing**: GPL-3.0-or-later. Per `CONTRIBUTING.md`, contributions must not introduce proprietary dependencies and must preserve license/attribution. NDI usage requires the trademark attribution already added in repo.
- **Releases**: handled via the manual `build.yml` GitHub Action (auto-increments version). Do not add `git tag v*.*.*` steps — that workflow was removed.
