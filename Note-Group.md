# Note Group
`note_group` groups similar notes across multiple json files in a build.
> [!important]
> If multiple notes exist in a build group the site may display both notes.

## Usage
```json
{
    "note_group": "group-name",
    "note": {
        "en": "note string"
    }
}
```

## Example 
Using `"note_group": "phys-affinity"` in `light-cones.json` :
```json
{
    "name": "planetary-rendezvous",
    "note_group": "phys-affinity",
    "note": {
        "en": "Requires a Physical DPS to be in the team."
    }
}
```
and `relic-sets.json` :
```json
"items": [
    {
        "name": "penacony",
        "pieces": 2,
        "note_group": "phys-affinity"
    }
]
```
Yields `Planetary Rendezvous / Penacony, Land of the Dreams (2): Requires a Physical DPS to be in the team.`