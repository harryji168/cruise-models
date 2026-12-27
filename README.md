# cruise-models

Interactive 3D cruise-ship cutaways for XO Tours' 2027 cruises, built with three.js in a single HTML file.

- **3/13 MSC World Asia**: Southern Europe, 11 days (tour 7617)
- **3/29 Majestic Princess**: Ireland & Britain, 11 days (tour 7622)

Each ship opens deck by deck (pool deck, balcony cabins, theater, dining, engine room), then comes apart and sets sail. Open decks show room photos and details; the Princess balcony cabin has a 360° view.

## Open it

Open `xotours-2027-cruises.html` in a browser. It loads three.js and fonts from public CDNs, so it needs internet access.

URL options:

| Parameter | Values |
|---|---|
| `ship` | `msc` (default), `princess` |
| `lang` | `hant` 繁體 (default), `hans` 简体, `en` English |

Example: `xotours-2027-cruises.html?ship=princess&lang=en`

## Adding photos

Rooms without a photo show a "photo needed" slot. Add a licensed image URL in the ship's `photos` section near the top of the script, e.g.

```js
cabins:{src:'https://…/cabin.jpg', pano:'https://…/cabin-360.jpg', title:{t:'…',s:'…',e:'…'}, text:{t:'…',s:'…',e:'…'}},
```

`pano` (optional) is a 2:1 360° panorama.
