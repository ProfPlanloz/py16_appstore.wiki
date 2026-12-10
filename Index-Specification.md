# Index Specification

**🇬🇧 English** | [🇩🇪 Deutsch](Index-Specification-DE)

---

The file [`index.json`](https://github.com/ProfPlanloz/py16_appstore/blob/main/index.json) is the central catalog of the PY16 App Store.

## Purpose

It defines the visible entries and metadata for games, applications and assets. Entries are stored in the `apps` array.

## Entry structure

| Field | Description |
| --- | --- |
| `id` | Stable unique identifier |
| `name` | Display name |
| `desc` | Short description |
| `version` | Version |
| `author` | Author / credits |
| `created` | Creation date |
| `license` | Declared license |
| `lang` | List of supported languages |
| `tags` | List of categories and tags |
| `files` | List of repository file paths |

## Example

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

## Current role of the index

The index makes the repository a structured software library rather than a file dump. It supports listings, filtering, launcher integration, catalog views and consistent documentation.

## Suggested maintenance rules

1. Use stable, unique `id` values.
2. Keep `desc` short and clear.
3. Use consistent tags.
4. Keep `files` paths accurate.
5. Add entries when new content is added.
6. Verify licenses and language metadata against the actual content.

A future bilingual description field could be added after checking runtime compatibility; this Wiki does not require any changes to the index.
