## Character Data

Character data lives in

```txt
src/data/characters/<character-name>.json
```

Each character entry uses the same ID as the matching i18n entry:

```txt
src/i18n/<lang>/characters.json
src/data/characters/<character-name>.json
```

A character entry can include:

- `name`: character's name.
- `rarity`: character's rarity.
- `element`: character's type.
- `path`: character's path.
- `level_80_stats`: character's hp, atk, def, and spd stats at level 80.
- `abilities`: character's abilities (Basic ATK, Skill, Ultimate, Talent, etc.).
- `variants`: alternate variants of character's traces, such as Himeko Nova's Assist Skill "Trailblaze, By Your Side" or Phainon's Enhanced Skill "Foundation: Stardeath Verdict".
- `major_traces`: character's major trace names and descriptions.
- `stat_bonuses`: what stats character's gain from their minor traces.
- `eidolons`: character's eidolon names and descriptions.
- `global_passives`: character's global passive.
- `memosprite`: character's Memosprite-specific abilities that are independently leveled.
- `elation`: character's Elation specific abilities that are independently leveled.