# Adding Alternate / Enhanced Abilities

Use this structure for Enhanced Skills, Enhanced Basic ATKs, Joint Attacks, transformation abilities, alternate Talent effects, or any other alternate version of a character ability.

> **Core rule:** Alternate abilities go inside the parent ability's `variants` array. They share the parent ability's Trace level slider and do not need their own `min_level`, `max_level`, or `default_level`.

## Basic Structure

Add a `variants` array inside the parent ability.

For example, an Enhanced Skill belongs inside `skill`:

```json
"skill": {
  "type": "Skill",
  "name": "Normal Skill",
  "tag": "Single Target",

  "min_level": 1,
  "max_level": 12,
  "default_level": 10,

  "description_template": "Deals {{damage}}% ATK as DMG.",

  "scaling": {
    "damage": [
      100,
      110,
      120,
      130,
      140,
      150,
      160,
      170,
      180,
      190,
      200,
      210
    ]
  },

  "variants": [
    {
      "type": "Skill (Enhanced)",
      "name": "Enhanced Skill Name",
      "tag": "Bounce",

      "description_template": "Deals {{damage}}% ATK as enhanced DMG.",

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
  ]
}
```

## Important Rules

- Do **not** create separate top-level keys such as `skill_enhanced` or `talent_joint`. They will not be displayed.
- Variants inherit the parent Trace levels, so omit `min_level`, `max_level`, and `default_level` from the variant.
- A variant can have its own `type`, `name`, `tag`, `energy_gain`, `energy_cost`, `break`, description, and scaling.
- Each scaling array should contain one value for every level supported by the parent Trace.
- Moving the parent Trace slider updates the normal ability and all of its variants together.

For example:

```text
Skill Lv. 10
├─ Normal Skill uses level 10 scaling
└─ Enhanced Skill uses level 10 scaling
```

## Multiple Alternate Abilities

A single parent ability can contain more than one variant.

This is useful for characters with multiple enhanced skills or alternate forms.

```json
"variants": [
  {
    "type": "Skill (Enhanced)",
    "name": "Enhanced Skill A",

    "description_template": "Deals {{damage}}% DMG.",

    "scaling": {
      "damage": [
        100,
        110,
        120,
        130,
        140,
        150,
        160,
        170,
        180,
        190,
        200,
        210
      ]
    }
  },
  {
    "type": "Skill (Enhanced)",
    "name": "Enhanced Skill B",

    "description_template": "Deals {{damage}}% DMG.",

    "scaling": {
      "damage": [
        80,
        88,
        96,
        104,
        112,
        120,
        128,
        136,
        144,
        152,
        160,
        168
      ]
    }
  }
]
```

## Where Variants Can Be Used

Variants can be added under any supported parent ability:

```json
"basic": {
  "variants": []
}

"skill": {
  "variants": []
}

"talent": {
  "variants": []
}

"ultimate": {
  "variants": []
}
```

Common `type` labels include:

- `Enhanced Skill`
- `Enhanced Basic ATK`
- `Joint Talent`
- `Alternate Skill`
- `Transformation Skill`

## Example: Enhanced Skill

```json
"skill": {
  "type": "Skill",
  "name": "Jeweled Sword Zelretch",

  "min_level": 1,
  "max_level": 12,
  "default_level": 10,

  "description_template": "Deals {{damage}}% ATK as DMG.",

  "scaling": {
    "damage": [
      100,
      108,
      116,
      124,
      132,
      140,
      150,
      160,
      170,
      180,
      188,
      196
    ]
  },

  "variants": [
    {
      "type": "Skill (Enhanced)",
      "name": "Second Magic Experiment",
      "tag": "Bounce",

      "description_template": "Deals {{damage}}% ATK as enhanced DMG.",

      "scaling": {
        "damage": [
          50,
          54,
          58,
          62,
          66,
          70,
          75,
          80,
          85,
          90,
          94,
          98
        ]
      }
    }
  ]
}
```

## Example: Joint Talent

A Joint Attack tied to a character's Talent should be placed inside the Talent's `variants` array:

```json
"talent": {
  "type": "Talent",
  "name": "Normal Talent",

  "min_level": 1,
  "max_level": 12,
  "default_level": 10,

  "description_template": "Normal Talent description with {{value}}% scaling.",

  "scaling": {
    "value": [
      10,
      11,
      12,
      13,
      14,
      15,
      16,
      17,
      18,
      20,
      21,
      22
    ]
  },

  "variants": [
    {
      "type": "Joint Talent",
      "name": "Joint Attack Name",
      "tag": "AoE",

      "description_template": "Deals {{damage}}% DMG.",

      "scaling": {
        "damage": [
          150,
          165,
          180,
          195,
          210,
          225,
          243.75,
          262.5,
          281.25,
          300,
          315,
          330
        ]
      }
    }
  ]
}
```

## When Not to Use `variants`

Use `variants` when the alternate ability is another form of an existing Trace and should use the same Trace level slider.

Do **not** use `variants` if the ability:

- has its own independent Trace level,
- has its own separate leveling range,
- should have its own independent slider,
- or is not logically tied to an existing parent ability.

In those cases, it should remain a separate top-level ability and the frontend may need to be updated to support it.
***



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