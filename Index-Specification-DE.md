# Index-Spezifikation

[🇬🇧 English](Index-Specification) | **🇩🇪 Deutsch**

---

Die Datei [`index.json`](https://github.com/ProfPlanloz/py16_appstore/blob/main/index.json) ist der zentrale Katalog des PY16 App Store.

## Zweck

Sie definiert die sichtbaren Einträge und Metadaten für Spiele, Anwendungen und Assets. Die Einträge liegen im Array `apps`.

## Aufbau eines Eintrags

| Feld | Beschreibung |
| --- | --- |
| `id` | Stabile eindeutige Kennung |
| `name` | Anzeigename |
| `desc` | Kurzbeschreibung |
| `version` | Version |
| `author` | Autor / Mitwirkende |
| `created` | Erstellungsdatum |
| `license` | Angegebene Lizenz |
| `lang` | Liste unterstützter Sprachen |
| `tags` | Liste der Kategorien und Schlagwörter |
| `files` | Liste der Dateipfade im Repository |

## Beispiel

```json
{
  "_comment": "Illustrative catalog structure",
  "apps": [
    {
      "id": "microcity_16",
      "name": "MICROCITY_16",
      "desc": "SIMULATION",
      "version": "1.0",
      "author": "PROFPLANLOZ/ CHATGPT",
      "created": "2025-12-06",
      "license": "GPL V3",
      "lang": [
        "EN",
        "DE"
      ],
      "tags": [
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

## Aktuelle Rolle des Index

Der Index macht aus dem Repository eine strukturierte Softwarebibliothek. Er ermöglicht Listenansichten, Filter, Launcher-Integration, Katalogansichten und eine einheitliche Dokumentation.

## Empfohlene Pflegeregeln

1. Verwende stabile, eindeutige `id`-Werte.
2. Halte `desc` kurz und verständlich.
3. Verwende einheitliche Tags.
4. Achte auf korrekte Pfade in `files`.
5. Ergänze den Index bei neuen Inhalten.
6. Prüfe Lizenz- und Sprachangaben anhand der tatsächlichen Inhalte.

Ein zusätzliches Feld für deutsche Beschreibungen wäre nach einer Kompatibilitätsprüfung denkbar. Für dieses Wiki sind keine Änderungen am Index nötig.
