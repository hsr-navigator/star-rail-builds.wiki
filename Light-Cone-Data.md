# Light Cone Data

Light Cone data is split by path.

Each Light Cone entry uses the same ID as the matching i18n entry:

```txt
src/i18n/<lang>/light-cones.json
src/data/light-cones/<light-cone-path>.json
```

A Light Cone entry can include:

- `rarity`: Light Cone rarity.
- `passive`: localized effect text.
- `level_1`: base stats at level 1.
- `level_max`: base stats at max level.
- `s1` to `s5`: superimposition values inserted into the passive text.

Effect text can use `{{value}}` placeholders. The popover replaces these with
the correct superimposition values.

## 1. Numbers and Strings

When adding stats, both numbers and strings are supported. For example:
```
"s1": [
    8,
    "3.0"
],
"s2": [
    9,
    "3.5"
],
...
```

Strings are required to display any decimals ending with `.0`, such as `"3.0"`. If `3.0` would be used instead, the trailing zero would be removed, displaying `3`.