# Translation Alias

Alias defines a word that is to be replaced with associated text

Aliases can be found in `src/data/translation-aliases.json`.

## Example
for example, `src/content/quantum/5/silver-wolf/support/relic-sets.json` could include:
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
Instead of:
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
Likewise for light cones, `src/content/quantum/5/silver-wolf/support/light-cones.json` could include :
```json
"items": [
    {
        "name": "pearls",
        "superimposition": 1,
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
        "superimposition": 1,
        "note": {
            "en": "test note."
        }
    }
]
```