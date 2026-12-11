# Contributing Content

**🇬🇧 English** | [🇩🇪 Deutsch](Contributing-Content-DE)

---

This page describes how to add new content to the PY16 App Store.

## Typical workflow

1. **Create or export the content.** For a cartridge, fill in the `@manual` block with `@description`, `@controls` and `@credits` ([Cartridges & PDF](https://github.com/ProfPlanloz/py16/wiki/EN-Cartridges)); the wiki pages take their description and controls from there.
2. **Store it in the right folder** (table below). Use lowercase file names without spaces; file names must be unique across the repository.
3. **Add an entry to `index.json`** following the [Index Specification](Index-Specification) and its checklist.
4. **Install it once with the STORE** to make sure every path works.
5. **Add previews** (table below).
6. **Add a wiki page** in English and German if the content is a game or app.

## Folders

| Content type | Location |
| --- | --- |
| Game or cartridge | `carts/` |
| PY16OS app | `apps/<app-name>/` with `.py` and `.p16img` |
| Wallpaper / canvas art | `p16canvas/` |
| Icon | `p16img/` |
| Animation | `p16mov/`, `p16sheet/` |

## Previews

| Content | File | Size |
| --- | --- | --- |
| Cartridge | `previews/games/<id>_title.png` and `<id>_play.png` | 512 × 448 (2 × screen) |
| PY16OS game | `previews/games/<id>.png` | 512 × 448, desktop with the app window |
| App icon | `previews/apps/icons/<id>.png` | 128 × 128 (4 × the 32 × 32 icon) |
| Wallpaper / icon / animation | `previews/canvas/`, `previews/icons/`, `previews/animations/` | as in the galleries |

Take screenshots in PY16 or record a GIF (see Recording in the PY16 wiki) and scale pixel art up without smoothing. Reference images with raw GitHub links so they work in the README and the wiki, for example `https://raw.githubusercontent.com/ProfPlanloz/py16_appstore/main/previews/games/cup16_play.png`.

## Game page template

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

## Maintaining both languages

Use `Page-Name.md` for English and `Page-Name-DE.md` for German. Link the pair at the top and make navigation point to the matching language. Keep file paths, screenshots, versions and license information consistent; screenshots can be shared.
