# Eigene Inhalte beitragen

[🇬🇧 English](Contributing-Content) | **🇩🇪 Deutsch**

---

Diese Seite beschreibt, wie neue Inhalte zum PY16 App Store hinzugefügt werden.

## Typischer Ablauf

1. Erstelle oder exportiere den Inhalt.
2. Speichere ihn im passenden Repository-Ordner.
3. Ergänze oder aktualisiere den Eintrag in `index.json`.
4. Füge bei Bedarf Screenshots oder GIFs hinzu.
5. Aktualisiere bei wichtigen Inhalten das englische und deutsche Wiki.

## Empfohlene Ordnerstruktur

| Inhaltstyp | Speicherort |
| --- | --- |
| Spiel oder Cartridge | `carts/` |
| PY16OS-Anwendung | `apps/<app-name>/` |
| Hintergrundbild / Canvas-Grafik | `p16canvas/` |
| Icon | `p16img/` |
| Animation | `p16mov/`, `p16sheet/` |
| Screenshots (Vorschlag) | `screenshots/<entry-id>/` |

## Empfohlene Medien

- Screenshots des Titelbildschirms
- Gameplay-Screenshots
- Animierte GIFs
- Optionale Videolinks

## Vorlage für eine Spieleseite

```markdown
# Spieltitel

Kurzbeschreibung.

![Titelbildschirm](RAW_IMAGE_URL)

## Download
- [PDF-Cartridge](LINK)

## Genre
Genre eintragen.

## Lizenz
Lizenz eintragen.

## Hinweise
Steuerung, Entwicklungshinweise oder Videolinks.
```

## Beide Sprachen pflegen

Verwende `Page-Name.md` für Englisch und `Page-Name-DE.md` für Deutsch. Verlinke beide Seiten am Anfang miteinander und achte darauf, dass Navigationslinks zur jeweiligen Sprachversion führen. Dateipfade, Screenshots, Versionen und Lizenzangaben sollten übereinstimmen. Screenshots können gemeinsam verwendet werden.

Dieses Wiki ist ein lebendiger Katalog: Eine klare Struktur und einige gut präsentierte Seiten sind ein guter Ausgangspunkt.
