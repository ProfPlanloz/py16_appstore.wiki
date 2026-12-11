# Eigene Inhalte beitragen

[🇬🇧 English](Contributing-Content) | **🇩🇪 Deutsch**

---

Diese Seite beschreibt, wie neue Inhalte in den PY16 App Store kommen.

## Typischer Ablauf

1. **Inhalt erstellen oder exportieren.** Fülle bei einer Cartridge den `@manual`-Block mit `@description`, `@controls` und `@credits` ([Cartridges & PDF](https://github.com/ProfPlanloz/py16/wiki/DE-Cartridges)); die Wiki-Seiten übernehmen Beschreibung und Steuerung von dort.
2. **Im passenden Ordner ablegen** (Tabelle unten). Dateinamen klein und ohne Leerzeichen; jeder Dateiname darf im Repository nur einmal vorkommen.
3. **Eintrag in `index.json` ergänzen**, nach der [Index-Spezifikation](Index-Specification-DE) und ihrer Checkliste.
4. **Einmal mit dem STORE installieren**, damit sicher alle Pfade stimmen.
5. **Vorschauen ergänzen** (Tabelle unten).
6. **Wiki-Seite anlegen** auf Englisch und Deutsch, wenn es ein Spiel oder eine App ist.

## Ordner

| Inhaltstyp | Ablageort |
| --- | --- |
| Spiel oder Cartridge | `carts/` |
| PY16OS-App | `apps/<app-name>/` mit `.py` und `.p16img` |
| Wallpaper / Canvas-Grafik | `p16canvas/` |
| Icon | `p16img/` |
| Animation | `p16mov/`, `p16sheet/` |

## Vorschauen

| Inhalt | Datei | Größe |
| --- | --- | --- |
| Cartridge | `previews/games/<id>_title.png` und `<id>_play.png` | 512 × 448 (2 × Bildschirm) |
| PY16OS-Spiel | `previews/games/<id>.png` | 512 × 448, Desktop mit App-Fenster |
| App-Icon | `previews/apps/icons/<id>.png` | 128 × 128 (4 × das 32 × 32-Icon) |
| Wallpaper / Icon / Animation | `previews/canvas/`, `previews/icons/`, `previews/animations/` | wie in den Galerien |

Mache Screenshots in PY16 oder nimm ein GIF auf (siehe Aufnahme im PY16-Wiki) und vergrößere Pixelgrafik ohne Glättung. Binde Bilder über Raw-Links von GitHub ein, damit sie in README und Wiki funktionieren, zum Beispiel `https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/games/cup16_play.png`.

## Vorlage für eine Spieleseite

```markdown
# Game Title

**🇬🇧 English** | [🇩🇪 Deutsch](Game-Title-DE)

**Genre** · PDF cartridge

Short description, based on @description in the cartridge.

| Title screen | Gameplay |
| :---: | :---: |
| ![Title screen](https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/games/<id>_title.png) | ![Gameplay](https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/games/<id>_play.png) |

## Get the game
Download link · "Try it in the Web Player" link

## Controls
Table from @controls in the cartridge.

## Game details
Version, created, languages, credits, license (from index.json)
```

## Beide Sprachen pflegen

Verwende `Seitenname.md` für Englisch und `Seitenname-DE.md` für Deutsch. Verlinke das Seitenpaar oben und lass die Navigation auf die passende Sprache zeigen. Halte Dateipfade, Screenshots, Versionen und Lizenzangaben einheitlich; Screenshots können gemeinsam genutzt werden.
