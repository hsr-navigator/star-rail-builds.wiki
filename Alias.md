# Translation Alias

Alias defines a word that is to be replaced with associated text

Aliases can be found in `src/data/translation-aliases.json`.

## Adding Alias
Aliases fall under one of two objects, `lightcone` or `sets` and follow a `<alias>:<id>` format. 
```json

{
    "lightcone": {
      "vow": "a-secret-vow",
    ...
    },
    "sets": {
      "amphoreus": "amphoreus-the-eternal-land",
    ...
    }
}
```

## Example Alias Usage
`src/content/quantum/5/silver-wolf/support/relic-sets.json` uses:
```json
"items": [
    {
        "name": "eagle",
        "pieces": 4,
        "note": {
            "en": "The Action Advance from the 4-Pc effect can be especially valuable for faster rotations."
        }
    }
]
```
instead of:
```json
"items": [
    {
        "name": "eagle-of-twilight-line",
        "pieces": 4,
        "note": {
            "en": "The Action Advance from the 4-Pc effect can be especially valuable for faster rotations."
        }
    }
]
```
Likewise for light cones, `src/content/quantum/5/silver-wolf/support/light-cones.json` uses:
```json
"items": [
    {
        "name": "pearls",
        "superimposition": 5,
        "note": {
            "en": "test note."
        }
    }
]
```
Instead of
```json
"items": [
    {
        "name": "resolution-shines-as-pearls-of-sweat",
        "superimposition": 5,
        "note": {
            "en": "test note."
        }
    }
]
```