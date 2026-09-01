# Light Cone Data

Light Cone data is split by path.

Each Light Cone entry uses the same ID as the matching i18n entry:

```txt
src/i18n/<lang>/light-cones.json
src/data/light-cones/<light-cone-path>.json
```

A Light Cone entry can include:

- `rarity`: Light Cone rarity.
- `passive`: Localized effect text.
- `source` : Light cone source(s).
- `level_1`: Base stats at level 1.
- `level_max`: Base stats at max level.
- `s1` to `s5`: Superimposition values inserted into the passive text.

Effect text can use `{{value}}` placeholders. The popover replaces these with
the correct superimposition values.

## Numbers and Strings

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

## Example
```json
"multiplication": {
        "rarity": 3,
        "version_released": "1.0",
        "source": "warp",
        "passive": {
            "en": "After the wearer uses their Basic ATK, their next action will be Advanced Forward by {{value}}%.",
            "ru": "После использования владельцем базовой атаки его следующее действие продвигается вперёд на {{value}}%.",
            "vn": "Sau khi người trang bị thi triển tấn công thường sẽ Ưu Tiên Hành Động {{value}}% cho lần tiếp theo."
        },
        "s1": [
            12
        ],
        "s2": [
            14
        ],
        "s3": [
            16
        ],
        "s4": [
            18
        ],
        "s5": [
            20
        ],
        "level_1": {
            "hp": 43,
            "atk": 14,
            "def": 9
        },
        "level_max": {
            "hp": 952,
            "atk": 317,
            "def": 198
        }
}
```