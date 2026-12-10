# Command Deck Data

Online JSON reference datasets for **Command Deck**, the CS402 Flutter personal Warhammer 40,000 game tracker.

## Files

| File | Content | Used by Flutter |
| --- | --- | --- |
| `missions.json` | 25 mission/disposition matchups with overview and scoring-reference fields | Yes |
| `space_marines.json` | Space Marines / Gladius Task Force army rules and six stratagems, in one file | Yes |
| `secondaries.json` | 18 Tactical secondary mission summaries | Yes (currently bundled and optionally fetched) |

The filenames and schemas match the existing Flutter `DataCatalog.load()` implementation, which requests `missions.json`, `space_marines.json`, and `secondaries.json` from the same HTTPS base URL. **Do not rename these files to `armies.json` or `stratagems.json` without also updating the Flutter code.**

## Connect the Flutter app

After publishing this repository publicly, open **Command Deck → Settings → Optional HTTPS JSON base URL** and enter:

```text
https://raw.githubusercontent.com/Coch8a/command-deck-data/master/
```

Use `main/` instead of `master/` if the GitHub repository's default branch is `main`. Press **Save Settings** to refresh data. The app falls back to bundled JSON when requests fail.

URLs for the three files should return raw JSON, for example:

```text
https://raw.githubusercontent.com/Coch8a/command-deck-data/master/missions.json
https://raw.githubusercontent.com/Coch8a/command-deck-data/master/space_marines.json
https://raw.githubusercontent.com/Coch8a/command-deck-data/master/secondaries.json
```

## Validate JSON

With Python installed:

```bash
python -m json.tool missions.json > /dev/null
python -m json.tool space_marines.json > /dev/null
python -m json.tool secondaries.json > /dev/null
```

## Content and verification notes

These datasets are copied from the existing Command Deck patch assets, **not independently re-verified against printed official mission cards**. Mission scoring text is generally an overview with references rather than precise complete card conditions. Deployment diagram image assets are bundled with the Flutter app, not hosted here. Secondary and faction summaries may require future corrections to match the current official card text or errata.

This repository stores public reference data only; **no user settings, scores, accounts, or match history** are uploaded.
