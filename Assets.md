# Assets
Character metadata lives inside the character folder. Matching local images
mirror that path under `src/assets/character-assets`:

```txt
src/content/quantum/5/silver-wolf/metadata.json
src/assets/character-assets/quamtum/5/silver-wolf/splash_art.png
src/assets/character-assets/quantum/5/silver-wolf/portrait.png
```

`metadata.json` is used for character display data and the home page character
filters. Character images render only from the matching local WebP files under
`src/assets/character-assets`.

## File  Map
```txt
.../src/assets/
|-- character-assets/
|   |-- <path>/
|   |   |-- 4/
|   |   |   |-- <character>/
|   |   |   |   |-- portrait.png
|   |   |   |   |-- splash_art.png
|   |   |-- 5/
|   |   |   |-- ...
|-- filter-icons/
|   |-- elements/
|   |   |-- <element>.png
|   |-- paths/
|   |   |-- <path>.png
|-- item-assets/
|   |-- relics/
|   |   |-- <relic-name>.webp
|   |-- light-cones/
|   |   |-- <path>/
|   |   |   |-- <light-cone-name>.png
```
## Item Images

Download matching WebPs from HoYoWiki with:

```sh
npm run download:character-assets -- <character-id>
npm run download:light-cone-assets -- <light-cone-id>
npm run download:relic-assets -- <relic-id>
```

Both commands also accept `--all`, `--file <path>`, `--force`, and `--dry-run`.
The downloaded files are written to the matching `src/assets/item-assets` folder.
