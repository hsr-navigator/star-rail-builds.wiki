If you are unfamiliar with GIT and Github please use the following sources as reference:

* Beginner Tutorial: https://docs.github.com/en/get-started/using-github/hello-world
* GIT Cheat Sheet: https://education.github.com/git-cheat-sheet-education.pdf
* VS Code Source Control: https://code.visualstudio.com/docs/sourcecontrol/overview

***
## Setting up
See [local setup and testing](https://github.com/coffinn/star-rail-builds/wiki/Local-Setup-and-Testing) to set up your work enviorment.

## Naming rules
* **Use stable kebab-case IDs**. Examples: "silver-wolf", "incessant-rain", "eagle-of-twilight-line".
* **IDs must match exactly across files**. The build recommendation ID must match the shared data key and translation key.
* **Do not translate folder names or IDs**. Translate the visible name in src/i18n/\<lang>/*.json.
* **English is the fallback language**. Localized notes should always include an "en" value.
* **Path and element are separate concepts**. The character folder determines element; metadata.json and character data specify Path.

> [!warning]
> **Important legacy warning**
> 
> For new Light Cone build files, the top-level key is "light_cones". Do not copy the legacy "weapons" key from older examples. The validator expects "light_cones".

## File Map
```txt
src/
|-- assets/
|   |-- ...                         # Site assets
|-- data/
|   |-- characters/
|   |   |-- <character>.json        # Character data
|   |   |-- ...
|   |-- light-cones/
|   |   |-- <path>/
|   |   |   |-- <path>.json         # Light cone shared data
|   |   |   |-- ...
|   |-- relics/
|   |   |-- relic_sets.json         # Relic shared data
|   |-- translation-aliases.json    # Alias data
|-- content/
|   |-- <element>/
|   |   |-- 4/
|   |   |   |-- <character>/
|   |   |   |   |-- metadata.json   # Character meta data
|   |   |   |   |-- <build-name>
|   |   |   |   |   |-- ...         # Build json files
|   |   |-- 5/
|   |   |   |-- <character>/
|   |   |   |   |-- <build-name>
|   |   |   |   |   |-- ...         # Build json files
|-- i18n/
|   |-- <lang>/
|   |   |-- characters.json         # Character display name
|   |   |-- relic-sets.json         # Relic display name
|   |   |-- light-cones.json        # Light Cone display name
|   |   |-- ...
```