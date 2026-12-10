# Contributing Content

**🇬🇧 English** | [🇩🇪 Deutsch](Contributing-Content-DE)

---

This page describes a workflow for adding new content to the PY16 App Store.

## Typical workflow

1. Create or export the content.
2. Store it in the appropriate repository folder.
3. Add or update the entry in `index.json`.
4. Optionally add screenshots or GIFs.
5. Update the Wiki in English and German if the content is featured.

## Suggested folder usage

| Content type | Location |
| --- | --- |
| Game or cartridge | `carts/` |
| PY16OS app | `apps/<app-name>/` |
| Wallpaper / canvas art | `p16canvas/` |
| Icon | `p16img/` |
| Animation | `p16mov/`, `p16sheet/` |
| Screenshots (suggested) | `screenshots/<entry-id>/` |

## Suggested media additions

- Title screenshots
- Gameplay screenshots
- Animated GIFs
- Optional video links

## Suggested game page template

```markdown
# Game Title

Short description.

![Title Screen](RAW_IMAGE_URL)

## Download
- [PDF cartridge](LINK)

## Genre
Genre goes here.

## License
License goes here.

## Notes
Controls, development notes or video links.
```

## Maintaining both languages

Use `Page-Name.md` for English and `Page-Name-DE.md` for German. Add links between the pair at the top and ensure navigation points to the appropriate language. Keep file paths, screenshots, versions and license information consistent. Screenshots can be shared.

This Wiki is a living catalog: a clear structure and a few well-presented pages are a good starting point.
