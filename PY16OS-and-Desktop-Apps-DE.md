# PY16OS und Desktop-Anwendungen

[🇬🇧 English](PY16OS-and-Desktop-Apps) | **🇩🇪 Deutsch**

---

Der App Store enthält Inhalte für **PY16OS**.

## Was PY16OS ist

PY16OS ist eine fensterbasierte Desktop-Umgebung auf Basis der PY16 Fantasy Console, mit Taskleiste, sieben eingebauten Apps und einem Plugin-System für weitere Apps. Der App Store liefert dafür 10 Anwendungen und 6 Spiele.

![MAHJONG auf dem PY16OS-Desktop](https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/games/mahjong_app.png)

[![Gameplay ansehen](https://img.youtube.com/vi/VWWxktw2q8Y/hqdefault.jpg)](https://www.youtube.com/shorts/VWWxktw2q8Y)

[PY16OS-Cartridge](https://github.com/ProfPlanloz/py16_appstore/blob/main/carts/py16os.pdf) · [PY16OS-Handbuch im PY16-Wiki](https://github.com/ProfPlanloz/py16/wiki/DE-PY16OS-Handbuch)

## Apps installieren

Nutze die STORE-App in PY16OS oder kopiere die `.py`-Datei und das Icon einer App in den Ordner `apps/` und gib im PY16OS-Terminal `RELOAD` ein: [Inhalte installieren](Installing-Content-DE).

## App-Kategorien

- Produktivität: **CALENDAR**, **SHEETS**
- Werkzeuge: **QRCODE**, **WEATHER**, **NEWS**
- KI / Chat: **OLLAMA**
- Grafik: **[B-IMG](B-IMG-DE)**, **[CANVAS256](Canvas256-DE)**
- Finanzen: **CRYPTO**, **EXCHANGE**
- Spiele: [ARKANOID](Arkanoid-DE), [MAHJONG](Mahjong-DE), [MINEN](Minesweeper-DE), [OICHIKABU](Oichi-Kabu-DE), [SUDOKU](Sudoku-DE), [V-POKER](Video-Poker-DE)

Details, Voraussetzungen und Sprachen: [Anwendungsbibliothek](Application-Library-DE).

**Bekanntes Problem (PY16OS 1.1):** PY16OS gibt Rechtsklick und X-Taste noch nicht an Apps weiter. Funktionen, die darauf aufbauen, etwa die Pause in ARKANOID oder Flaggen in MINEN, funktionieren derzeit nicht.

## App-Entwicklung

Jede App ist eine einzelne Python-Datei. Das PY16-Wiki erklärt die Schnittstelle und wie du eine eigene App schreibst und installierst: [Plugin-Schnittstelle](https://github.com/ProfPlanloz/py16/wiki/DE-PY16OS-Plugins) · [Eine eigene PY16OS-App schreiben](https://github.com/ProfPlanloz/py16/wiki/DE-PY16OS-App) · [PY16OS für Fortgeschrittene](https://github.com/ProfPlanloz/py16/wiki/DE-PY16OS-Fortgeschritten).

Das PY16-Repository enthält außerdem einen KI-Spickzettel für PY16OS-Apps: [`ai_cheatsheets/ai_cheatsheet(py16OS_apps).md`](https://github.com/ProfPlanloz/py16/blob/main/ai_cheatsheets/ai_cheatsheet%28py16OS_apps%29.md). Auch die Apps im App Store sind gute Beispiele.
