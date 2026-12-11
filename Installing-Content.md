# Installing content

**🇬🇧 English** | [🇩🇪 Deutsch](Installing-Content-DE)

[Home](Home) · [Getting Started](Getting-Started) · [Application Library](Application-Library)

---

There are two ways to get games, apps and assets from the App Store onto your PY16: the **STORE** app inside PY16OS, or downloading the files yourself.

## With the STORE app in PY16OS

| Catalog | Entry details |
| :---: | :---: |
| ![STORE: list](https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/store_list.png) | ![STORE: info card](https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/apps/store_info.png) |

The STORE reads the App Store catalog [`index.json`](https://github.com/ProfPlanloz/py16_appstore/blob/main/index.json) and installs an entry with one click.

1. **Get the STORE.** Copy [`apps/appstore.py`](https://github.com/ProfPlanloz/py16/blob/main/apps/appstore.py) from the PY16 repository into the `apps/` folder of the working directory you start PY16 from. For the file-type icons, also copy the [`apps/appstore/`](https://github.com/ProfPlanloz/py16/tree/main/apps/appstore) folder. The STORE itself is not listed in the catalog.
2. **Load it.** Start PY16OS or type `RELOAD` in the PY16OS terminal (CMD). The STORE icon appears on the desktop.
3. **Browse.** The STORE loads the catalog and shows how many entries it found. `<<` and `>>` switch the filter: ALL, APP, CART, IMG, CANVAS, MOV, SHEET.
4. **Install.** Select an entry. INFO shows author, date, license, languages, tags and files; INSTALL downloads them.
5. **Reload.** When the status line says `OK - TYPE RELOAD IN CMD`, type `RELOAD` in the terminal so PY16OS loads new apps.

The STORE needs an internet connection to `raw.githubusercontent.com`. It writes the files here (relative to the working directory):

| Content | Folder |
| --- | --- |
| Apps and their icons (`.py`, icons from `apps/`) | `apps/` |
| Cartridges (`.pdf`, `.p16`) | `downloads/` |
| Wallpapers, icons, animations (`.p16canvas`, `.p16img`, `.p16mov`, `.p16sheet`) | `downloads/` |

## By hand

- **Cartridges:** Download the PDF from the game page and load it in PY16, see [Cartridges & PDF](https://github.com/ProfPlanloz/py16/wiki/EN-Cartridges) in the PY16 wiki.
- **PY16OS apps and games:** Download the `.py` file and the `.p16img` icon from the app folder, put both into `apps/` and type `RELOAD`. Details: [Write your own PY16OS app – Install](https://github.com/ProfPlanloz/py16/wiki/EN-PY16OS-App#install).
- **Wallpapers:** [CANVAS256](Canvas256) opens the newest `.p16canvas` file in the working directory, not in `downloads/`. Move a wallpaper there to edit it.
- **Icons:** [B-IMG](B-IMG) lists the `.p16img` files in `apps/`. Copy an icon there to edit it.

## In the browser

Each cartridge page has a **Try it in the Web Player** link that loads the game directly from this repository. Not every cartridge runs in the browser, and PY16OS apps do not.

**Security:** Cartridges and Python apps contain executable code. The native console does not sandbox cartridges. Run only trusted software.
