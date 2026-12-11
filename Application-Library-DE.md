# Anwendungsbibliothek

[🇬🇧 English](Application-Library) | **🇩🇪 Deutsch**

[Startseite](Home-DE) · [Spielebibliothek](Game-Library-DE) · [Inhalte installieren](Installing-Content-DE)

---

Der App Store enthält 10 Desktop-Anwendungen und 6 Spiele für **PY16OS**. Es sind Python-Plugins: Installiere sie mit der STORE-App oder kopiere sie in den Ordner `apps/` ([Inhalte installieren](Installing-Content-DE)).

## Anwendungen

|  | App | Funktion | Benötigt | Sprache | Dateien |
| --- | --- | --- | --- | --- | --- |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/b-img_app.png" width="32" alt=""> | **[B-IMG](B-IMG-DE)** | Pixel-Editor für 16×16-Icons, speichert `.p16img` | — | DE | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/b-img_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/calendar_app.png" width="32" alt=""> | **CALENDAR** | Monatskalender | — | EN | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/calendar_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/canvas256_app.png" width="32" alt=""> | **[CANVAS256](Canvas256-DE)** | Malprogramm für 256×224-Wallpaper (`.p16canvas`) | — | EN | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/canvas256_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/crypto_app.png" width="32" alt=""> | **CRYPTO** | Live-Kryptokurse mit Chart | Internet: Binance-API | EN | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/crypto_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/exchange_app.png" width="32" alt=""> | **EXCHANGE** | Live-Wechselkurse | Internet: open.er-api.com | EN | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/exchange_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/news_app.png" width="32" alt=""> | **NEWS** | RSS-Feedreader | Internet: RSS-Feeds (Standard: tagesschau.de, heise.de) | DE | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/news_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/ollama_chat_app.png" width="32" alt=""> | **OLLAMA** | Chat mit einem lokalen KI-Modell | Lokaler Ollama-Server auf `localhost:11434` | EN | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/ollama_chat_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/qr_code_generator.png" width="32" alt=""> | **QRCODE** | QR-Codes mit Bildschirmtastatur erstellen | Python-Paket `segno` (`pip install segno`); beim Importieren eines QR-Bildes Upload zu api.qrserver.com | DE | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/qr_code_generator) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/sheets_app.png" width="32" alt=""> | **SHEETS** | Tabellenkalkulation für `.csv`-Dateien | — | EN | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/sheets_app) |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/weather_app.png" width="32" alt=""> | **WEATHER** | Live-Wetter | Internet: wttr.in (sendet den Ortsnamen) | EN | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/weather_app) |

Apps mit Internetzugriff senden Anfragen an die oben genannten Dienste. QRCODE erzeugt Codes mit `segno` auf deinem Rechner; nur der Bildimport nutzt den Onlinedienst.

## Spiele für PY16OS

|  | Spiel | Sprache |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/arkanoid_app.png" width="32" alt=""> | **[ARKANOID](Arkanoid-DE)** | DE |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/mahjong_app.png" width="32" alt=""> | **[MAHJONG](Mahjong-DE)** | EN |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/minesweeper_app.png" width="32" alt=""> | **[MINEN (Minesweeper)](Minesweeper-DE)** | — |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/oichikabu_app.png" width="32" alt=""> | **[OICHIKABU](Oichi-Kabu-DE)** | EN |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/sudoku_app.png" width="32" alt=""> | **[SUDOKU](Sudoku-DE)** | DE |
| <img src="https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/icons/vpoker_app.png" width="32" alt=""> | **[V-POKER](Video-Poker-DE)** | EN |

## Für Entwickler

Jede App in `apps/` ist eine einzelne `.py`-Datei mit einem `APP`-Dictionary und den Funktionen `update` und `draw`. Das PY16-Wiki erklärt die Schnittstelle: [Plugin-Schnittstelle](https://github.com/ProfPlanloz/py16/wiki/DE-PY16OS-Plugins) · [Eine eigene PY16OS-App schreiben](https://github.com/ProfPlanloz/py16/wiki/DE-PY16OS-App). Die Apps hier eignen sich gut als Vorlage.

[App-Dateien ansehen](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps) · [Katalogindex](https://github.com/ProfPlanloz/py16_appstore/blob/main/index.json)

**Sicherheit:** Cartridges und Python-Apps enthalten ausführbaren Code. Die native Konsole führt Cartridges nicht in einer Sandbox aus. Verwende nur vertrauenswürdige Software.
