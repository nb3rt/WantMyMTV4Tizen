# CLAUDE.md — AI Assistant Guide for WantMyMTV4Tizen

## Project Overview

WantMyMTV4Tizen is a Samsung Tizen 3.0 TV port of [WantMyMTV.xyz / MTVReWind](https://wantmymtv.xyz/) — a nostalgic MTV music video player that streams YouTube-hosted music videos with a retro 80s CRT aesthetic. The original app was created by [flexasaurusrex](https://buymeacoffee.com/flexasaurusrex).

**Target platforms:** Samsung Tizen 3.0+ Smart TVs (primary), LG WebOS TVs (secondary), standard web browsers (tertiary).

## Repository Structure

```
WantMyMTV4Tizen/
├── index.html          # Single-page entry point (1080p viewport, loads APIs and assets)
├── app.js              # Core application logic (~1000 lines, ES5 IIFE)
├── styles.css          # Full styling with CRT effects, responsive breakpoints (~1900 lines)
├── favicon.ico         # Browser icon
├── rewindlogo.png      # MTV Rewind logo overlay asset
├── LICENSE             # GNU GPLv3
├── README.md           # Basic project description and remote control instructions
└── original/           # Upstream source files from wantmymtv.xyz (reference only)
    ├── README.md
    ├── embed.html
    ├── player.js
    └── player.es5.js
```

## Technology Stack

- **Language:** Vanilla JavaScript (ES5 — no modern syntax like arrow functions, classes, `let`/`const`)
- **Markup:** HTML5 + inline `<style>` block for layout-critical CSS
- **Styling:** CSS3 with animations, CRT effects, and TV-optimized responsive breakpoints
- **Build system:** None — static files served directly
- **Package manager:** None — zero npm/yarn dependencies
- **Bundler:** None — no webpack, rollup, or similar
- **Testing framework:** None — manual QA only
- **External runtime dependencies:**
  - YouTube IFrame API (`https://www.youtube.com/iframe_api`)
  - Playlist data from `https://wantmymtv.xyz/public/mtv-playlists.json`
  - Google Fonts: Staatliches (display), VT323 (retro monospace)

## Architecture

### app.js — Single IIFE Pattern

All application code lives in a single self-executing function `(function() { ... })()` to avoid polluting the global scope. There are no modules, imports, or exports.

**Key sections (in order):**

| Lines (approx) | Section | Description |
|---|---|---|
| 1-40 | Constants & state | Configuration, playlist URL, storage keys, DOM references |
| 41-102 | Logging & errors | Debug logging, error persistence, toast notifications, YouTube error mapping |
| 104-155 | Blacklist | Persistent video blacklist with 7-day TTL for failed YouTube videos |
| 157-246 | Helpers | State load/save, channel building, playlist entry normalization |
| 248-432 | Playlist system | Shuffle (Fisher-Yates with seeded RNG), sequential mode, interleave mixing |
| 447-478 | Favorites | Add/remove videos to "My MTV Favs" channel via localStorage |
| 480-518 | Title bar | Parse "Artist - Song" from YouTube titles, auto-hide after 6 seconds |
| 537-668 | YouTube player | IFrame API integration, ad-skip triple-seek, watchdog timer, error handling |
| 673-743 | Playback control | `playCurrent()`, `nextVideo()`, `prevVideo()`, `channelUp()`, `channelDown()` |
| 745-863 | Remote control | Keycode handling for Tizen, WebOS, and standard keyboards |
| 865-877 | Tizen HW keys | `tizenhwkey` event listener for back button |
| 881-998 | Bootstrap | Playlist fetch with retry, YouTube API init, startup sequencing |

### State Management

All mutable state is held in closure variables — no global variables are used.

**Persistent state** is stored in `localStorage` under versioned keys:

| Key | Purpose |
|---|---|
| `wmmtv-state-v1` | Channel, positions, shuffle orders, interleave metadata, favorites |
| `wmmtv-playlists-v1` | Cached playlist JSON (fallback when network unavailable) |
| `wmmtv-blacklist-v1` | Failed video IDs with error codes and timestamps (7-day TTL) |
| `wmmtv-error-log` | Last 20 error entries for debugging |

### Remote Control Keycodes

The app maps keycodes for multiple platforms:

- **Navigation:** Arrow keys (37-40), channel keys (427/428, 33/34)
- **Playback:** OK/Enter (13), media play/pause (415/19/463/10252/179/32), stop (413/178)
- **Track:** Forward/back (417/412, 176/177)
- **System:** Back (461/10182/8), Exit (10009), Info (457)
- **Color buttons:** Red (403), Green (404), Yellow (405), Blue (406) — reserved
- **Long-press OK:** Toggles favorite (detected via 600ms timer)

## Coding Conventions

### JavaScript Style

- **ES5 only** — use `var`, not `let`/`const`. No arrow functions, no template literals, no destructuring, no classes.
- **camelCase** for variables and functions.
- **UPPER_SNAKE_CASE** for constants (e.g., `PLAYLIST_URL`, `BLACKLIST_MAX_AGE`).
- **IIFE pattern** — all new code must go inside the existing `(function() { ... })()` wrapper.
- **`Array.prototype.slice.call(arguments)`** for variadic functions (no rest parameters).
- Comments are acceptable; some existing comments are in Polish.

### CSS Style

- Hyphenated class names (e.g., `.mtv-logo`, `.channel-btn`, `.notification-toast`).
- IDs for JavaScript-targeted elements (e.g., `#player`, `#titleBar`).
- Color palette: gold `#ffd700`, black `#0a0a0a`/`#000`, white `#fff`, orange `#ff6b00`, hot pink `#ff0080`.
- Fonts: `'Staatliches'` for headings, `'VT323'` for body/retro text.

### File Organization

- All application JavaScript in `app.js` — no splitting into modules.
- Layout-critical styles inline in `index.html`; decorative/complex styles in `styles.css`.
- The `original/` directory is reference-only; do not modify those files.

## Key Technical Details

### YouTube Ad Skip (Triple-Seek)

Lines ~584-613 in `app.js` implement a triple-seek technique to bypass YouTube pre-roll ads. The player seeks to near the end of the video, then back to the start, which triggers YouTube to skip the ad.

### Watchdog Timer

A 15-second watchdog timer (`playWatchdog`) auto-advances to the next video if playback doesn't start. This accounts for slower Tizen TV hardware and network conditions.

### Autoplay Strategy

Videos start muted to satisfy browser/Tizen autoplay policies, then unmute after a 100ms stabilization delay. The `Permissions-Policy` header in `index.html` enables autoplay with sound.

### Multi-Platform Exit

The back/exit button handler chains through platform-specific APIs:
1. `tizen.application.getCurrentApplication().exit()` (Tizen)
2. `webOS.platformBack()` (LG WebOS)
3. `window.history.back()` (browser fallback)

## Development Workflow

### Running Locally

Open `index.html` directly in a browser, or serve the directory with any static HTTP server:

```sh
# Python
python3 -m http.server 8080

# Node.js (npx)
npx serve .
```

No build step, no compilation, no dependency installation required.

### Testing on Tizen TV

The app is designed to run inside the Tizen webview. Deployment involves packaging the static files for the Tizen platform. Refer to Samsung's Tizen developer documentation for `.wgt` packaging.

### Debugging

- `DEBUG_MODE = true` is currently enabled in `app.js` (line 34). Logs are prefixed with `[MTV HH:MM:SS]`.
- Error history is stored in `localStorage` key `wmmtv-error-log`.
- The loading overlay (`#loadingOverlay`) hides YouTube error messages during transitions.

## Common Pitfalls

- **Do not use ES6+ syntax.** The app targets Tizen 3.0 which uses an older WebKit engine without full ES6 support. Stick to ES5.
- **Do not add npm dependencies or a build system.** This is intentionally a zero-dependency static app.
- **Do not modify files in `original/`.** That directory preserves the upstream source for reference.
- **The viewport is fixed at 1920x1080.** All layout assumes a 1080p TV screen.
- **YouTube IFrame API is loaded externally.** It cannot be bundled or cached locally.
- **localStorage is the only persistence layer.** There is no backend, no database, no user accounts.

## License

GNU General Public License v3 (GPLv3). See `LICENSE` file.
