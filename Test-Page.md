# Global Passives

Some characters have a Global Passive / Exclusive Effect that is separate from their normal abilities, Major Traces, Memosprite abilities, or Elation abilities.

Global Passives should be stored in a top-level global_passives object in the character JSON.

## Basic Structure

```json
"global_passives": {
    "passive-id": {
        "name": "Passive Name",
        "tag": "Support",
        "description": "Passive description."
    }
}
```

Use a kebab-case ID for the passive.

Example:

```json
"global_passives": {
    "mcawolfee-999": {
        "name": "McAwolfee 999",
        "tag": "Support",
        "description": "After obtaining Silver Wolf LV.999 or when Silver Wolf LV.999 is present in the current team, gains the following effect..."
    }
}
```

## Where It Goes

- `global_passives` is a top-level field, alongside things such as abilities, memosprite, elation, and major_traces.

Example:

```json
{
    "abilities": {
        ...
    },

    "elation": {
        ...
    },

    "global_passives": {
        "passive-id": {
            "name": "Passive Name",
            "tag": "Support",
            "description": "Passive description."
        }
    },

    "major_traces": {
        ...
    }
}
```

For a Remembrance character, it can similarly appear alongside memosprite:

```json
{
    "abilities": {
        ...
    },

    "memosprite": {
        ...
    },

    "global_passives": {
        ...
    },

    "major_traces": {
        ...
    }
}
```

## Rules

- Do not place Global Passives inside abilities.

- Do not place them inside elation.skills.

- Do not place them inside memosprite.skills.

- Global Passives do not have Trace level sliders.

- Use description for normal non-scaling passive text.

- Tags are optional, but "Support" is appropriate for most current Global Passives.

- Passive IDs should use kebab-case.

- Current examples include Castorice and Silver Wolf LV.999.

***
# Remembrance Memosprite Abilities

Use the `memosprite` section for Remembrance characters with independently leveled Memosprite Skills and Talents.

Memosprite abilities are separate from the character's normal `abilities` section.

## Structure

```json
"memosprite": {
  "name": "Memosprite Name",
  "initial_spd": 165,
  "hp_source": "100% of max resource",

  "skills": {
    "skill": {
      "type": "Memosprite Skill",
      "name": "Memosprite Skill Name",
      "tag": "AoE",

      "min_level": 1,
      "max_level": 10,
      "default_level": 6,

      "description_template": "Deals {{damage}}% DMG to all enemies.",

      "scaling": {
        "damage": [
          20,
          24,
          28,
          32,
          36,
          40,
          44,
          48,
          52,
          56
        ]
      }
    },

    "talent": {
      "type": "Memosprite Talent",
      "name": "Memosprite Talent Name",
      "tag": "Support",
      "description": "Memosprite Talent description."
    }
  }
}
```

## Rules

- Put all Memosprite abilities under `memosprite.skills`.
- Use `type: "Memosprite Skill"` or `type: "Memosprite Talent"` as appropriate.
- Independently leveled Memosprite abilities keep their own `min_level`, `max_level`, and `default_level`.
- Each scalable Memosprite ability receives its own Trace level slider.
- Non-scaling Memosprite abilities can use a normal `description` instead of `description_template` and `scaling`.

> Do not use `variants` for independently leveled Memosprite abilities. `variants` are only for alternate forms that share another ability's Trace level.

***



# Elation Abilities

Use the `elation` section for Elation-specific abilities that have their own independent Trace levels.

These abilities are **not** `variants`, because they do not share the level slider of a normal Skill, Talent, or other ability.

## Structure

```json
"elation": {
  "skills": {
    "skill": {
      "type": "Elation Skill",
      "name": "Elation Skill Name",
      "tag": "Bounce",

      "min_level": 1,
      "max_level": 12,
      "default_level": 10,

      "description_template": "Deals {{damage}}% Elation DMG.",

      "scaling": {
        "damage": [
          50,
          55,
          60,
          65,
          70,
          75,
          80,
          85,
          90,
          95,
          100,
          105
        ]
      }
    }
  }
}
```

## Rules

- Put independently leveled Elation abilities under `elation.skills`.
- Keep `min_level`, `max_level`, and `default_level` on each Elation ability.
- Each Elation ability receives its own Trace level slider.
- Multiple Elation abilities can be added by giving each one a unique key.

Example:

```json
"elation": {
  "skills": {
    "skill": {
      ...
    },
    "skill-2": {
      ...
    }
  }
}
```

> Use `variants` instead only when an alternate ability shares the Trace level of a normal parent ability.