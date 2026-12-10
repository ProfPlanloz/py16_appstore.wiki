# Getting Started

**🇬🇧 English** | [🇩🇪 Deutsch](Getting-Started-DE)

---

This Wiki documents the content of the **PY16 App Store** repository.

## What the App Store contains

- Games and cartridges in `carts/`
- PY16OS apps in `apps/`
- Canvas artworks in `p16canvas/`
- Icons in `p16img/`
- Animations in `p16mov/` and `p16sheet/`
- The catalog index in `index.json`

## How to use the content

### 1. Play a cartridge

Install the [PY16 Fantasy Console](https://github.com/ProfPlanloz/py16#installation), download a cartridge from the [library](https://github.com/ProfPlanloz/py16_appstore/tree/main/carts), and open it in PY16. PDF cartridges contain embedded game code and may include cover art and instructions. Compatible games can also be played using the [PY16 Web Player](https://profplanloz.github.io/py16-web-player/); not all cartridges or desktop applications are supported in the browser.

### 2. Use PY16OS applications

The `apps/` directory contains applications intended for PY16OS. They are cataloged in the index and can be used as examples for developing your own desktop apps. See [PY16OS and Desktop Apps](PY16OS-and-Desktop-Apps).

### 3. Reuse assets

Explore wallpapers (`.p16canvas`), icons (`.p16img`) and animations (`.p16mov`, `.p16sheet`). Check the declared license before reuse.

**Security:** Native PY16 does not sandbox cartridges. Cartridges and Python apps contain executable code; only run software from trusted sources.

## Recommended next pages

- [Game Library](Game-Library)
- [Application Library](Application-Library)
- [PY16OS and Desktop Apps](PY16OS-and-Desktop-Apps)
- [File Types and Formats](File-Types-and-Formats)
