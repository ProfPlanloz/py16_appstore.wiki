# PY16OS and Desktop Apps

**🇬🇧 English** | [🇩🇪 Deutsch](PY16OS-and-Desktop-Apps-DE)

---

The App Store includes content designed for **PY16OS**.

## What PY16OS is

PY16OS is a windowed desktop environment built on the PY16 fantasy console, with a taskbar, seven built-in apps and a plugin system for more apps. The App Store provides 10 applications and 6 games for it.

![MAHJONG on the PY16OS desktop](https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/games/mahjong_app.png)

[![Watch Gameplay](https://img.youtube.com/vi/VWWxktw2q8Y/hqdefault.jpg)](https://www.youtube.com/shorts/VWWxktw2q8Y)

[PY16OS cartridge](https://github.com/ProfPlanloz/py16_appstore/blob/main/carts/py16os.pdf) · [PY16OS guide in the PY16 wiki](https://github.com/ProfPlanloz/py16/wiki/EN-PY16OS-Guide)

## Installing apps

Use the STORE app inside PY16OS, or copy an app's `.py` file and icon into the `apps/` folder and type `RELOAD` in the PY16OS terminal: [Installing content](Installing-Content).

## App categories

- Productivity: **CALENDAR**, **SHEETS**
- Utilities: **QRCODE**, **WEATHER**, **NEWS**
- AI / chat: **OLLAMA**
- Graphics: **[B-IMG](B-IMG)**, **[CANVAS256](Canvas256)**
- Finance: **CRYPTO**, **EXCHANGE**
- Games: [ARKANOID](Arkanoid), [MAHJONG](Mahjong), [MINEN](Minesweeper), [OICHIKABU](Oichi-Kabu), [SUDOKU](Sudoku), [V-POKER](Video-Poker)

Details, requirements and languages: [Application Library](Application-Library).

**Known issue (PY16OS 1.1):** PY16OS does not pass right-clicks and the X key to apps yet. Functions that rely on them, such as pausing ARKANOID or setting flags in MINEN, do not work at the moment.

## App development

Every app is a single Python file. The PY16 wiki explains the interface and how to write and install your own app: [Plugin interface](https://github.com/ProfPlanloz/py16/wiki/EN-PY16OS-Plugins) · [Write your own PY16OS app](https://github.com/ProfPlanloz/py16/wiki/EN-PY16OS-App) · [Advanced PY16OS](https://github.com/ProfPlanloz/py16/wiki/EN-Advanced-PY16OS).

The PY16 repository also contains an AI cheat sheet for PY16OS apps: [`ai_cheatsheets/ai_cheatsheet(py16OS_apps).md`](https://github.com/ProfPlanloz/py16/blob/main/ai_cheatsheets/ai_cheatsheet%28py16OS_apps%29.md). The apps in the App Store are useful examples too.
