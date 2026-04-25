# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm install --force` — install deps (the `--force` is required; the readme calls it out).
- `npm run dev` — Vite dev server (mode `development`). Entry: `sources/index.html` → `sources/index.js`. Static assets are served from `static/` (configured in `vite.config.js`).
- `npm run build` — production build to `dist/` (mode `production`, no sourcemaps).
- `npm run preview` — preview the built bundle.
- `npm run compress` — `node scripts/compress.js static/`. Walks `static/` and produces compressed copies of `.glb` (KTX2 / etc1s) and `png|jpg` textures, plus WebP for `static/ui.*`. Originals are preserved; the build chooses originals vs compressed via the `VITE_COMPRESSED` env var.

There is no test runner, linter, or type checker configured.

## Environment

Copy `.env.example` to `.env`. `vite.config.js` sets `envDir: '../'`, so the `.env` file lives at the repo root (not under `sources/`). Notable flags read at runtime in `sources/index.js` and `sources/Game/Game.js`:

- `VITE_COMPRESSED` — when set, loads `*-compressed.glb` and `.ktx` textures instead of `.glb`/`.png`. Run `npm run compress` first if you enable this locally.
- `VITE_GAME_PUBLIC` — exposes the `Game` instance on `window.game` for debugging.
- `VITE_PLAYER_SPAWN` — overrides initial respawn point (default `'landing'`).
- `VITE_DAY_CYCLE_PROGRESS` / `VITE_YEAR_CYCLE_PROGRESS` — pin cycles for testing.
- `VITE_LOG`, `VITE_MUSIC`, `VITE_WHISPERS_COUNT`, `VITE_SERVER_URL`, `VITE_ANALYTICS_TAG`.

## Architecture

This is a Three.js (WebGPU) interactive 3D portfolio in the style of Bruno Simon's folio. Single-page app, no framework. All game logic lives under `sources/Game/`.

### Singleton root + module graph

`Game` (`sources/Game/Game.js`) is a singleton. Every other module calls `Game.getInstance()` in its constructor and reaches siblings via `this.game.<module>` (e.g. `this.game.physics`, `this.game.player`, `this.game.world`). This means **construction order in `Game.init()` matters**: a module instantiated earlier cannot reference a later one in its constructor body. Two phases:

1. **Pre-resources phase** — minimal systems for the intro (debug, resources loader, ticker, time, inputs, audio, rendering, scene).
2. **Post-resources phase** — after `ResourcesLoader.load(...)` resolves and Rapier3D WASM is imported, the heavy world systems are instantiated (physics, player, world, interactive points, achievements, tornado, map, title, overlay).

`world.intro.updateProgress(...)` is the loading-screen hook.

### Game loop ordering (Ticker + Events)

`Ticker` (`sources/Game/Ticker.js`) owns the per-frame clock and exposes TSL `uniform()`s (`elapsedUniform`, `deltaUniform`, etc.) consumed by node-material shaders. Its `update(elapsed)` triggers a single `'tick'` event on its `Events` bus.

`Events.on(name, callback, order)` orders listeners by an integer `order` arg. The numeric phases in `readme.md` (0, 1, 2, … 999) are these `order` values — that is the canonical reference for what runs before what within a frame:

- 0 inputs → 1 player pre-physics → 2 vehicle pre-physics → 3 physics step → 4 wireframe/objects → 5–6 vehicle/player post-physics → 7 view → 8–10 visuals → 13 instanced groups → 14 audio/notifications/title → 998 rendering → 999 monitoring.

When adding a new system, pick its `tick`-listener order from this scheme; do not append at order 1 by default.

### Resource loading

`ResourcesLoader` is called twice: once for the small "intro" batch, then for the bulk of GLBs/textures. Each entry is `[ key, path, type, postProcess? ]`. Texture filtering / wrapping / colorSpace is set in those inline post-process callbacks — not on the GLTF side.

### Physics

Rapier3D is loaded dynamically (`import('@dimforge/rapier3d')`) and stored on `game.RAPIER`. The pre-physics → physics → post-physics ordering above keeps player input, vehicle controller, and post-step view updates aligned with a fixed simulation step.

### Rendering

`three/webgpu` is the renderer (note the import path in `Game.js`). `Rendering.setRenderer()` is `await`ed (WebGPU init); postprocessing is configured after `View` exists. `PreRenderer.render()` runs once on first frame for high-quality runs to warm up shaders. Custom passes live in `sources/Game/Passes/` and shader-graph materials in `sources/Game/Materials/`. There is also a global `sources/threejs-override.js` shim imported before anything else.

### World content

`sources/Game/World/` holds the visual world (foliage, weather effects, scenery, tornado visual, areas/zones). `World/Areas/` contains the discrete interactive zones the player drives between (bowling, cookie, toilet, social, etc.) — `Game.reset()` shows the canonical list of resettable areas and is the easiest place to discover what exists.

### Asset compression pipeline

Authored `.glb`/`.png` files are committed under `static/`. `scripts/compress.js` produces siblings (`*-compressed.glb`, `.ktx`) using `@gltf-transform` + KTX-Software. Production builds typically run with `VITE_COMPRESSED=1`. When adding new assets, check whether the loader entry uses `${compressedModelSuffix}` / `${compressedTextureExtension}` so both code paths work.
