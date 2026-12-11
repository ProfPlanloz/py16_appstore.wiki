# Index-Spezifikation

[🇬🇧 English](Index-Specification) | **🇩🇪 Deutsch**

---

Die Datei [`index.json`](https://github.com/ProfPlanloz/py16_appstore/blob/main/index.json) ist der zentrale Katalog des PY16 App Store. Die [STORE-App](Installing-Content-DE) in PY16OS liest sie direkt von GitHub. Deshalb muss jeder Eintrag stimmen: Ein falscher Pfad in `files` lässt die Installation scheitern.

## Aufbau eines Eintrags

Die Einträge liegen im Array `apps`. `_comment` am Anfang ignoriert der STORE.

| Feld | Pflicht | Beschreibung | Anzeige im STORE |
| --- | --- | --- | --- |
| `id` | ja | Stabile, eindeutige Kennung: klein, ohne Leerzeichen, z. B. `microcity_16` | — |
| `name` | ja | Anzeigename | Liste |
| `desc` | ja | Kurzbeschreibung | Liste, Infokarte |
| `version` | ja | Version, wie sie im Spiel selbst steht | Infokarte |
| `author` | ja | Mitwirkende, getrennt durch ` / ` | Infokarte (BY) |
| `created` | ja | Datum `JJJJ-MM-TT` | Infokarte (DATE) |
| `license` | ja | Angegebene Lizenz, z. B. `GPL V3`, `CC0-1.0` | Infokarte |
| `lang` | ja | Sprachen der Oberfläche, z. B. `["EN", "DE"]`; `[]` bei sprachneutralen Inhalten | Infokarte |
| `tags` | ja | Siehe Tag-Regeln unten | Infokarte |
| `files` | ja | Pfade im Repository, exakt so geschrieben wie dort | Infokarte, Installation |
| `downloads` | nein | Feste Downloadzahl, falls es keine Zählung aus GitHub-Releases gibt | Infokarte |

## Was der STORE mit `files` macht

- **Typ und Filter** ergeben sich aus den Dateiendungen, nicht aus den Tags: `.py` → APP, `.pdf`/`.p16` → CART, `.p16img` → IMG, `.p16canvas` → CANVAS, `.p16mov` → MOV, `.p16sheet` → SHEET. Der erste Treffer in dieser Reihenfolge gilt; eine App mit `.py` und `.p16img` zählt also als APP.
- **Icon:** die erste `.p16img` in `files`. Einträge ohne eigenes Icon bekommen ein Typ-Icon.
- **Zielordner:** `.py`-Dateien und `.p16img`-Dateien aus `apps/` landen im lokalen Ordner `apps/`, alles andere in `downloads/`. Dabei bleibt nur der Dateiname erhalten; Dateinamen müssen im ganzen Katalog eindeutig sein.
- **Installiert:** Ein Eintrag gilt als installiert, wenn alle Zieldateien lokal vorhanden sind.
- **Downloadzahlen:** Enthält ein GitHub-Release eine Datei mit demselben Namen, lädt der STORE diese herunter und zeigt ihre Downloadzahl.

## Tags

1. **Typ** zuerst, genau einer: `GAME`, `APP`, `SYSTEM`, `WALLPAPER`, `ICON`, `ANIMATION`.
2. **Format** bei Software: `CART` (PDF-Cartridge) oder `PLUGIN` (PY16OS-App).
3. **Themen** danach: Großbuchstaben, Bindestrich statt Leerzeichen. `NET` markiert Apps mit Internetzugriff.

Verwendete Themen: `AI`, `ARCADE`, `ART`, `BACKGAMMON`, `BOARD`, `CARDS`, `CASINO`, `CHAT`, `CHESS`, `CITY`, `CSV`, `DESKTOP`, `DRESS`, `FINANCE`, `FOOD`, `GARDEN`, `GRAPHICS`, `HORROR`, `KITCHEN`, `LAUNCHER`, `LIVE`, `NET`, `OS`, `PLATFORMER`, `PRODUCTIVITY`, `PUZZLE`, `QR`, `RSS`, `SHOOTER`, `SIMULATION`, `SOCCER`, `SPORT`, `TECH`, `TOOL`, `WEATHER`.

## Beispiel

```json
{
  "apps": [
    {
      "id": "microcity_16",
      "name": "MICROCITY_16",
      "desc": "SIMULATION",
      "version": "2.5.1",
      "author": "PROFPLANLOZ / CHATGPT",
      "created": "2025-12-06",
      "license": "GPL V3",
      "lang": [
        "EN",
        "DE"
      ],
      "tags": [
        "GAME",
        "CART",
        "SIMULATION",
        "CITY"
      ],
      "files": [
        "carts/microcity_16.pdf"
      ]
    }
  ]
}
```

## Checkliste für einen neuen Eintrag

1. `id` ist eindeutig, klein geschrieben und ohne Leerzeichen.
2. Jeder Pfad in `files` existiert im Repository; achte auf Groß- und Kleinschreibung und Leerzeichen.
3. `version` und `lang` stimmen mit dem überein, was das Spiel zeigt.
4. Die Tags folgen den Regeln oben.
5. Den Eintrag einmal mit dem STORE installieren.
6. Screenshots und eine Wiki-Seite ergänzen, siehe [Eigene Inhalte beitragen](Contributing-Content-DE).
