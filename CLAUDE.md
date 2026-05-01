# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Module Does

**Sheet-Only** is a FoundryVTT module for in-person tabletop sessions. When enabled for a player, it hides the entire Foundry UI and shows only their character sheet fullscreen — designed for tablet use. The GM selects which users get this treatment via a settings menu. The module supports multi-character switching, browser-specific zoom, draggable UI panels, and optional Plus features (Targeting, Journal, Movement) gated behind a Patreon companion module (`sheet-only-plus`).

## Commands

```bash
npm run dev      # Vite dev server on port 30001, proxies to Foundry at port 30000
npm run build    # Bundle to dist/
npm run preview  # Preview the built output
```

There are no tests or linters configured.

**Dev workflow:** Requires a live FoundryVTT instance running on `localhost:30000`. The dev server at `localhost:30001` proxies all non-module requests (including WebSocket) to Foundry, so hot-reload works while Foundry is running.

**Build output (`dist/`):** `index.js`, `style.css`, plus copies of `module.json`, `LICENSE`, `templates/`, and `lang/`.

## Architecture

### Entry Point & Hook Flow

`src/index.js` registers all FoundryVTT lifecycle hooks and delegates each to a dedicated file:

| Hook | Handler | Purpose |
|------|---------|---------|
| `init` | `initHook.js` | Registers all settings |
| `setup` | `setupHook.js` | Controls canvas (disable/hide/ignore) |
| `ready` | `readyHook.js` | Builds UI, opens initial sheet, attaches resize listener |
| `renderActorSheetV2` / `renderActorSheet` | `sheetHook.js` | Resizes sheet to fullscreen |
| `createActor` / `deleteActor` | `actorHook.js` | Rebuilds actor list, switches sheets |
| `closeUserConfig` | `configHook.js` | Re-opens sheet after character selection |

### Central Gate: `isSheetOnly()`

Every handler in every file starts with `if (!isSheetOnly()) return`. This function (in `utils.js`) checks whether the current user is configured for sheet-only mode and whether the screen width qualifies. All feature logic is downstream of this check.

### State

- **`actorStorage`** (`src/actorStorage.js`): A plain mutable object `{ current: null }` holding the currently displayed actor. Passed around by import reference rather than prop-drilling.
- **`playerdata`** (world-scoped setting): Object keyed by user ID, storing per-user config (`display`, `screenwidth`, `allowObserver`). Written only by the GM via `PlayerSelectionMenu`.
- **`currentSheet`** (`src/sheetHook.js`): Module-level variable tracking the active sheet application instance, used to close previous sheets when switching actors.

### Public API

Exposed at `game.modules.get('sheet-only').api` in `src/api.js`:
- `getCurrentActor()` — returns `actorStorage.current`
- `isSheetOnly()` — exposes the gate function
- `plusCompatibility` — semver string for compatible `sheet-only-plus` version

### Plus Features

`src/compatibility.js` exports `sheetOnlyPlusActive()`. Buttons for Targeting and Movement call `game.modules.get('sheet-only-plus').api.*` if the Plus module is active, otherwise show a Patreon dialog. Journal (`src/journal.js`) is partially open.

### System-Specific Logic

Isolated in `src/system-specific/dnd5e/dnd5e.js`. Contains:
- `isDnd5e()` — gate for DnD5e-specific features
- `dnd5eReadyHook()` — attaches chat listener (auto-opens chat on item use) and tooltip fix
- `onTransformActor()` — updates `actorStorage.current` on polymorph/wildshape

### Zoom

Two strategies, selected at runtime in `readyHook.js`:
- **Firefox** (`firefoxZoom.js`): Adjusts `document.documentElement` font size (works only with `rem`-based sheets)
- **Non-Firefox** (`defaultZoom.js`): Uses the CSS `zoom` property on `.sheet-only-sheet`

### Drag

`src/drag.js` implements long-press-to-drag for any element with class `.so-draggable`. After drop, it converts the CSS `transform: translate()` back to `left`/`top` so Foundry re-renders don't reset position. The long-press duration is configurable via settings.

### Sidebar Panels

Chat (`src/chat.js`) and Journal (`src/journal.js`) use Foundry's `renderPopout()` to detach panels. On wide screens (>800px), `src/sidebar.js` docks these alongside the sheet by shrinking `.sheet-only-sheet`'s width. On narrow screens, they float as draggable overlays.

### Settings

All registered in `src/settings.js`. Key scopes:
- `scope: "world"` — `playerdata` (GM-only, who gets sheet-only and with what config)
- `scope: "client"` — everything else (zoom state, canvas behavior, volume, etc.)

The `moduleId` constant (`"sheet-only"`) is exported from `settings.js` and used everywhere instead of inline strings.

## Release Process

GitHub Actions (`.github/workflows/main.yml`) triggers on published releases. It substitutes `version`, `url`, `manifest`, and `download` placeholders in `module.json`, then uploads `module.json` and `module.zip` to both the versioned release and a rolling `latest` tag.

When incrementing the version, update it in `module.json` (the `package.json` version is `0.0.0` and not used for releases).
