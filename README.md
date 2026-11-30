# THE_M3NU

A retro-styled, pixel-art web menu system — a digital "device" that serves as a launcher for Undertale/Deltarune fan games and web experiments.

![THE_M3NU Preview](assets/og/device-2.png)

## 🎮 What is this?

**THE_M3NU** (pronounced "the menu") is a single-page web application designed to look and feel like a retro terminal/console interface. It loads a pixel-art "room" rendered to a `<canvas>`, complete with:

- A **CRT-style TV** displaying the game menu
- **Pixel-perfect rendering** with `image-rendering: pixelated`
- **Keyboard & touch controls** (virtual D-pad + Z/X buttons on mobile)
- **Persistent preferences** (sound, boot state) via `localStorage`
- **Easter eggs** (rare visual glitches, title changes)

The menu acts as a hub linking to various fan projects — primarily Undertale/Deltarune web ports and demos.

## 🕹️ Featured Games / Projects

| Project | Description |
|---------|-------------|
| **Deltarune** | Chapter 1 & 2 battle recreations, menus, and cutscenes |
| **Undertale Web (ut-web)** | Browser port of Undertale's battle system |
| **DR Web (dr-web)** | Deltarune web experiments |
| **Jevil** | Jevil boss fight recreation |
| **Knight** | Knight boss fight / test |
| **Win11** | Windows 11 parody desktop environment |
| **BB Web (bb-web)** | Love2D game running via WebAssembly |
| **ADOFAI Web** | A Dance of Fire and Ice level player |

Each project lives in `/games/<project>/` with its own `index.html`.

## 🚀 Quick Start

### Local Development

```bash
# Serve the root directory (required for ES modules + correct base paths)
python3 -m http.server 8000
# Then open http://localhost:8000
```

> **Important:** Due to ES module imports and hardcoded `/M3NU/` base paths in the code, you must serve from the repository root. Opening `index.html` directly via `file://` will not work.

### GitHub Pages Deployment

This project is configured for GitHub Pages at `https://rrumeerd-sirk.github.io/M3NU/`.

The `_config.yml` disables Jekyll processing so the site is served as static files.

Push to `main` branch → GitHub Actions (or Pages settings) builds/deploys automatically.

## 🎮 Controls

| Platform | Controls |
|----------|----------|
| **Desktop** | `Arrow Keys` — Navigate  ·  `Z` — Confirm/Interact  ·  `X` — Back/Cancel |
| **Mobile/Touch** | On-screen D-pad + **Z** / **X** buttons (appear automatically on touch devices) |

## 🏗️ Architecture

```
/
├── index.html           # Entry point — boots the "room"
├── _config.yml          # GitHub Pages config (no Jekyll)
├── favicon.svg          # App icon
├── assets/              # Static assets (room graphics, TV overlays, mantle sprites)
│   ├── room/
│   ├── mantle/
│   └── tv/
├── shared/              # Core runtime modules (ES modules)
│   ├── room.js          # Main room engine — canvas rendering, state machine, TV logic
│   ├── device.js        # Preferences persistence (localStorage)
│   ├── gm-font.js       # GameMaker-style font rendering
│   └── wingdings.js     # Wingdings/Gaster text renderer
└── games/               # Individual game projects (each self-contained)
    ├── deltarune/
    ├── ut-web/
    ├── dr-web/
    ├── jevil/
    ├── knight/
    ├── win11/
    ├── bb-web/
    └── adofai/
```

### Key Modules

- **`shared/room.js`** — The heart of the menu. Handles:
  - Canvas rendering loop (60fps target)
  - Room state machine (boot → idle → menu → game select → launch)
  - TV sprite animation + scanline effects
  - Input handling (keyboard + synthesized touch events)
  - Asset loading with progress
- **`shared/device.js`** — Tiny wrapper around `localStorage` for:
  - `soundOn` (boolean)
  - `booted` (has user completed first boot animation)
  - `flickerOK` (allows rare visual glitches)
- **`shared/gm-font.js`** — Renders text using a custom pixel font atlas (GameMaker style)
- **`shared/wingdings.js`** — Converts text to Wingdings/Gaster symbols for "mysterious" UI text

## 🎨 Customization

### Adding a New Game

1. Create a folder under `/games/<your-game>/`
2. Add an `index.html` (self-contained or loads its own assets)
3. Update the room's game list in `shared/room.js` (search for the menu definition)

### Theming

- Core colors: `#000` background, `#fff` foreground, `#ff9bd5` (pink), `#ffff00` (yellow)
- Font: `'Courier New', Courier, monospace` (uppercase, bold, pixelated)
- Modify CSS variables in `index.html` `<style>` block

## 📱 Mobile / Touch Support

- Virtual D-pad (bottom-left) + Z/X buttons (bottom-right)
- Auto-hides after 3.2s of inactivity; tap anywhere to wake
- Respects `prefers-reduced-motion` for accessibility
- Landscape orientation repositions controls

## ♿ Accessibility

- `prefers-reduced-motion: reduce` disables:
  - Boot animation skip
  - Rare "eyes" easter egg
  - Screen flash transitions
- Semantic HTML (`<canvas aria-label="DEVICE_MENU">`)
- Focus-visible styles for skip link
- Color contrast meets WCAG AA for UI text

## 🐛 Known Quirks / Easter Eggs

- **2% chance** on load: "eyes" appear briefly in corner (if `flickerOK` + no reduced motion)
- **5% chance** after 20s: Page title changes to `*(do not trust the empty slots.)` for 4s
- First boot plays a "device startup" animation (saved to `localStorage`)

## 📄 License

This is a fan project. Undertale/Deltarune characters and assets belong to **Toby Fox**.

Code in `/shared/` and `index.html` is MIT-licensed — feel free to reuse the menu framework for your own projects.

Individual games in `/games/` may have their own licenses (check each subfolder).

## 🙏 Credits

- **Toby Fox** — Undertale / Deltarune (inspiration, characters, music)
- **Original menu concept** — "DEVICE" from Deltarune Chapter 2
- **Font** — Custom pixel font (GameMaker style)
- **Wingdings/Gaster** — `wingdings.js` mapping

---

*Built with vanilla JS, ES modules, and ✨determination✨*
