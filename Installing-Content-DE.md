# Inhalte installieren

[🇬🇧 English](Installing-Content) | **🇩🇪 Deutsch**

[Startseite](Home-DE) · [Erste Schritte](Getting-Started-DE) · [Anwendungsbibliothek](Application-Library-DE)

---

Spiele, Apps und Assets aus dem App Store kommen auf zwei Wegen auf deinen PY16: mit der **STORE**-App in PY16OS oder indem du die Dateien selbst herunterlädst.

## Mit der STORE-App in PY16OS

| Katalog | Eintragsdetails |
| :---: | :---: |
| ![STORE: Liste](https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/store_list.png) | ![STORE: Infokarte](https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/store_info.png) |

Der STORE liest den App-Store-Katalog [`index.json`](https://github.com/ProfPlanloz/py16_appstore/blob/main/index.json) und installiert einen Eintrag mit einem Klick.

1. **STORE holen.** Kopiere [`apps/appstore.py`](https://github.com/ProfPlanloz/py16/blob/main/apps/appstore.py) aus dem PY16-Repository in den Ordner `apps/` im Arbeitsverzeichnis, aus dem du PY16 startest. Für die Dateityp-Icons kopiere zusätzlich den Ordner [`apps/appstore/`](https://github.com/ProfPlanloz/py16/tree/main/apps/appstore). Der STORE selbst steht nicht im Katalog.
2. **Laden.** Starte PY16OS oder gib im PY16OS-Terminal (CMD) `RELOAD` ein. Das STORE-Icon erscheint auf dem Desktop.
3. **Stöbern.** Der STORE lädt den Katalog und zeigt, wie viele Einträge er gefunden hat. `<<` und `>>` wechseln den Filter: ALL, APP, CART, IMG, CANVAS, MOV, SHEET.
4. **Installieren.** Wähle einen Eintrag. INFO zeigt Autor, Datum, Lizenz, Sprachen, Tags und Dateien; INSTALL lädt sie herunter.
5. **Neu laden.** Steht in der Statuszeile `OK - TYPE RELOAD IN CMD`, gib im Terminal `RELOAD` ein, damit PY16OS neue Apps lädt.

Der STORE braucht eine Internetverbindung zu `raw.githubusercontent.com`. Er legt die Dateien hier ab (relativ zum Arbeitsverzeichnis):

| Inhalt | Ordner |
| --- | --- |
| Apps und ihre Icons (`.py`, Icons aus `apps/`) | `apps/` |
| Cartridges (`.pdf`, `.p16`) | `downloads/` |
| Wallpaper, Icons, Animationen (`.p16canvas`, `.p16img`, `.p16mov`, `.p16sheet`) | `downloads/` |

## Von Hand

- **Cartridges:** Lade die PDF auf der Spieleseite herunter und lade sie in PY16, siehe [Cartridges & PDF](https://github.com/ProfPlanloz/py16/wiki/DE-Cartridges) im PY16-Wiki.
- **PY16OS-Apps und -Spiele:** Lade die `.py`-Datei und das `.p16img`-Icon aus dem App-Ordner herunter, lege beide in `apps/` und gib `RELOAD` ein. Details: [Eine eigene PY16OS-App schreiben – Installieren](https://github.com/ProfPlanloz/py16/wiki/DE-PY16OS-App#installieren).
- **Wallpaper:** [CANVAS256](Canvas256-DE) öffnet die neueste `.p16canvas`-Datei im Arbeitsverzeichnis, nicht in `downloads/`. Verschiebe ein Wallpaper dorthin, um es zu bearbeiten.
- **Icons:** [B-IMG](B-IMG-DE) listet die `.p16img`-Dateien in `apps/`. Kopiere ein Icon dorthin, um es zu bearbeiten.

## Im Browser

Jede Cartridge-Seite hat einen Link **Im Web Player ausprobieren**, der das Spiel direkt aus diesem Repository lädt. Nicht jede Cartridge läuft im Browser, PY16OS-Apps gar nicht.

**Sicherheit:** Cartridges und Python-Apps enthalten ausführbaren Code. Die native Konsole führt Cartridges nicht in einer Sandbox aus. Verwende nur vertrauenswürdige Software.
