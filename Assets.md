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
