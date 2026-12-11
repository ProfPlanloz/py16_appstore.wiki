# Application Library

**🇬🇧 English** | [🇩🇪 Deutsch](Application-Library-DE)

[Home](Home) · [Game Library](Game-Library) · [Installing content](Installing-Content)

---

The App Store contains 10 desktop applications and 6 games for **PY16OS**. They are Python plugins: install them with the STORE app or copy them into the `apps/` folder ([Installing content](Installing-Content)).

## Applications

|  | App | What it does | Needs | Language | Files |
| --- | --- | --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/b-img_app.png" width="32" alt=""> | **[B-IMG](B-IMG)** | Pixel editor for 16×16 icons, saved as `.p16img` | — | DE | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/b-img_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/calendar_app.png" width="32" alt=""> | **CALENDAR** | Month calendar | — | EN | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/calendar_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/canvas256_app.png" width="32" alt=""> | **[CANVAS256](Canvas256)** | Paint program for 256×224 wallpapers (`.p16canvas`) | — | EN | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/canvas256_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/crypto_app.png" width="32" alt=""> | **CRYPTO** | Live crypto prices with chart | Internet: Binance API | EN | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/crypto_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/exchange_app.png" width="32" alt=""> | **EXCHANGE** | Live exchange rates | Internet: open.er-api.com | EN | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/exchange_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/news_app.png" width="32" alt=""> | **NEWS** | RSS feed reader | Internet: RSS feeds (default: tagesschau.de, heise.de) | DE | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/news_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/ollama_chat_app.png" width="32" alt=""> | **OLLAMA** | Chat with a local AI model | Local Ollama server on `localhost:11434` | EN | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/ollama_chat_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/qr_code_generator.png" width="32" alt=""> | **QRCODE** | Create QR codes with an on-screen keyboard | Python package `segno` (`pip install segno`); importing a QR image uploads it to api.qrserver.com | DE | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/qr_code_generator) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/sheets_app.png" width="32" alt=""> | **SHEETS** | Spreadsheet for `.csv` files | — | EN | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/sheets_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/weather_app.png" width="32" alt=""> | **WEATHER** | Live weather | Internet: wttr.in (sends the city name) | EN | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/weather_app) |

Apps that use the internet send requests to the services listed above. QRCODE creates codes on your computer with `segno`; only the image import uses the online service.

## Games for PY16OS

|  | Game | Language |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/arkanoid_app.png" width="32" alt=""> | **[ARKANOID](Arkanoid)** | DE |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/mahjong_app.png" width="32" alt=""> | **[MAHJONG](Mahjong)** | EN |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/minesweeper_app.png" width="32" alt=""> | **[MINEN (Minesweeper)](Minesweeper)** | — |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/oichikabu_app.png" width="32" alt=""> | **[OICHIKABU](Oichi-Kabu)** | EN |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/sudoku_app.png" width="32" alt=""> | **[SUDOKU](Sudoku)** | DE |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/vpoker_app.png" width="32" alt=""> | **[V-POKER](Video-Poker)** | EN |

## For developers

Every app in `apps/` is a single `.py` file with an `APP` dictionary and `update` and `draw` functions. The PY16 wiki explains the interface: [Plugin interface](https://github.com/ProfPlanloz/py16/wiki/EN-PY16OS-Plugins) · [Write your own PY16OS app](https://github.com/ProfPlanloz/py16/wiki/EN-PY16OS-App). The apps here are good examples to learn from.

[Browse app files](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps) · [Catalog index](https://github.com/ProfPlanloz/py16_appstore/blob/main/index.json)

**Security:** Cartridges and Python apps contain executable code. The native console does not sandbox cartridges. Run only trusted software.
