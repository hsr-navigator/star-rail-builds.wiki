If you are unfamiliar with GIT and Github please use the following sources as reference:

* Beginner Tutorial: https://docs.github.com/en/get-started/using-github/hello-world
* GIT Cheat Sheet: https://education.github.com/git-cheat-sheet-education.pdf
* VS Code Source Control: https://code.visualstudio.com/docs/sourcecontrol/overview

***
## Naming rules
* **Use stable kebab-case IDs**. Examples: "silver-wolf", "incessant-rain", "eagle-of-twilight-line".
* **IDs must match exactly across files**. The build recommendation ID must match the shared data key and translation key.
* **Do not translate folder names or IDs**. Translate the visible name in src/i18n/<lang>/*.json.
* **English is the fallback language**. Localized notes should always include an "en" value.
* **Path and element are separate concepts**. The character folder determines element; metadata.json and character data specify Path.

## File Map
For character, relics, and light cones...
```txt
src/data/
|-- characters/
|   |-- <character>.json   # Character data here
|-- light-cones/
|   |-- <path>/
|   |   |-- <path>.json   # Light cone data here
|-- relics/
|   |-- relic_sets.json   # relic data here
```
For builds...
```txt
src/content/
|-- <element>/
|   |-- 4/
|   |   |-- <character>/
|   |   |   |-- <build-name>
|   |   |   |   |-- ...   # Build json files here
|   |-- 5/
|   |   |-- <character>/
|   |   |   |-- <build-name>
|   |   |   |   |-- ...   # Build json files here
```