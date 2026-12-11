# Index Specification

**🇬🇧 English** | [🇩🇪 Deutsch](Index-Specification-DE)

---

The file [`index.json`](https://github.com/ProfPlanloz/py16_appstore/blob/main/index.json) is the central catalog of the PY16 App Store. The [STORE app](Installing-Content) in PY16OS reads it directly from GitHub, so every entry has to be correct: a wrong path in `files` makes the installation fail.

## Entry structure

Entries are stored in the `apps` array. `_comment` at the top is ignored by the STORE.

| Field | Required | Description | Shown in the STORE |
| --- | --- | --- | --- |
| `id` | yes | Stable unique identifier: lowercase, no spaces, e.g. `microcity_16` | — |
| `name` | yes | Display name | list |
| `desc` | yes | Short description | list, info card |
| `version` | yes | Version as shown in the game itself | info card |
| `author` | yes | Credits, separated by ` / ` | info card (BY) |
| `created` | yes | Date `YYYY-MM-DD` | info card (DATE) |
| `license` | yes | Declared license, e.g. `GPL V3`, `CC0-1.0` | info card |
| `lang` | yes | UI languages, e.g. `["EN", "DE"]`; `[]` for language-neutral content | info card |
| `tags` | yes | See the tag rules below | info card |
| `files` | yes | Repository paths, spelled exactly as in the repository | info card, install |
| `downloads` | no | Static download count, used when no GitHub release count exists | info card |

## What the STORE does with `files`

- **Type and filter** come from the file extensions, not from the tags: `.py` → APP, `.pdf`/`.p16` → CART, `.p16img` → IMG, `.p16canvas` → CANVAS, `.p16mov` → MOV, `.p16sheet` → SHEET. The first match in this order wins, so an app with `.py` and `.p16img` counts as APP.
- **Icon:** the first `.p16img` in `files`. Entries without one get a type icon.
- **Target folder:** `.py` files and `.p16img` files from `apps/` go to the local `apps/` folder, everything else to `downloads/`. Only the file name is kept, so file names must be unique across the catalog.
- **Installed:** an entry counts as installed when all its target files exist locally.
- **Download counts:** if a GitHub release contains an asset with the same file name, the STORE downloads that asset and shows its download count.

## Tags

1. **Type** first, exactly one: `GAME`, `APP`, `SYSTEM`, `WALLPAPER`, `ICON`, `ANIMATION`.
2. **Format** for software: `CART` (PDF cartridge) or `PLUGIN` (PY16OS app).
3. **Topics** after that: uppercase, hyphen instead of spaces. `NET` marks apps that use the internet.

Topics in use: `AI`, `ARCADE`, `ART`, `BACKGAMMON`, `BOARD`, `CARDS`, `CASINO`, `CHAT`, `CHESS`, `CITY`, `CSV`, `DESKTOP`, `DRESS`, `FINANCE`, `FOOD`, `GARDEN`, `GRAPHICS`, `HORROR`, `KITCHEN`, `LAUNCHER`, `LIVE`, `NET`, `OS`, `PLATFORMER`, `PRODUCTIVITY`, `PUZZLE`, `QR`, `RSS`, `SHOOTER`, `SIMULATION`, `SOCCER`, `SPORT`, `TECH`, `TOOL`, `WEATHER`.

## Example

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

## Checklist for a new entry

1. `id` is unique, lowercase and has no spaces.
2. Every path in `files` exists in the repository; check upper and lower case and spaces.
3. `version` and `lang` match what the game shows.
4. Tags follow the rules above.
5. Install the entry once with the STORE.
6. Add screenshots and a wiki page, see [Contributing content](Contributing-Content).
