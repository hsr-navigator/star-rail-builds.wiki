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