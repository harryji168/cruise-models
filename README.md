# cruise-models

Interactive 3D cruise-ship cutaways for XO Tours' 2027 cruises, built with three.js in a single HTML file.

- **3/13 MSC World Asia**: Southern Europe, 11 days (tour 7617)
- **3/29 Majestic Princess**: Ireland & Britain, 11 days (tour 7622)

Each ship opens deck by deck (pool deck, balcony cabins, theater, dining, engine room), then comes apart and sets sail. Open decks show room photos and details; the Princess balcony cabin has a 360° view.

Two buttons at the bottom open side panels:
- **🧭 Explore the ship**: 14–16 real venues per ship (restaurants, bars, theater, casino, spa, kids' clubs, pools), each marked Included / Free / Extra charge. Picking one opens the model to that deck, moves the camera there and shows its card and photos. Pins on the opened deck can also be clicked.
- **🛏 Cabins & prices**: your cabin on the tour, prices, what's included and not, hotels, and the ship's cabin types. Venue and cabin data live in each ship's `venues` and `book` fields in the script.

## Open it

Open `xotours-2027-cruises.html` in a browser. It loads three.js and fonts from public CDNs, so it needs internet access.

URL options:

| Parameter | Values |
|---|---|
| `ship` | `msc` (default), `princess` |
| `lang` | `hant` 繁體 (default), `hans` 简体, `en` English |

Example: `xotours-2027-cruises.html?ship=princess&lang=en`

## Adding photos

Rooms without a photo show a "photo needed" slot. Each room can hold one photo or a list of photos (shown as a gallery). Add licensed image URLs in the ship's `photos` section near the top of the script, e.g.

```js
cabins:{src:'https://…/cabin.jpg', pano:'https://…/cabin-360.jpg', title:{t:'…',s:'…',e:'…'}, text:{t:'…',s:'…',e:'…'}},
```

`pano` (optional) is a 2:1 360° panorama.

## Photo credits

Photos in `photos/` come from Wikimedia Commons and were resized for the web. They show sister ships with the same design: MSC World Europa (twin of MSC World Asia), and Royal Princess and Regal Princess (Royal-class, like Majestic Princess). The page labels them that way.

| File | Shows | Author | Licence | Source |
|---|---|---|---|---|
| msc-world-europa-main-pool.jpg | Main pool deck | Alberto-g-rovi | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Commons](https://commons.wikimedia.org/wiki/File:Piscinas_y_cubierta_exterior-MSC_World_Europa-2026_03.jpg) |
| msc-world-europa-roof-pool.jpg | Pool under retractable roof | Alberto-g-rovi | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Commons](https://commons.wikimedia.org/wiki/File:Piscinas_y_cubierta_exterior-MSC_World_Europa-2026_04.jpg) |
| msc-world-europa-aft-pool-deck.jpg | Aft pool and sun deck | Alberto-g-rovi | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Commons](https://commons.wikimedia.org/wiki/File:Piscinas_y_cubierta_exterior-MSC_World_Europa-2026_01.jpg) |
| msc-world-europa-aqua-park.jpg | Kids' aqua park | Alberto-g-rovi | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Commons](https://commons.wikimedia.org/wiki/File:Piscinas_y_cubierta_exterior-MSC_World_Europa-2026_05.jpg) |
| msc-world-europa-galleria.jpg | World Galleria | Alberto-g-rovi | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [Commons](https://commons.wikimedia.org/wiki/File:Cubierta_Principal-2026_06.jpg) |
| princess-pool-deck-royal-princess.jpg | Pool deck, Royal Princess | Benson Kua | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) | [Commons](https://commons.wikimedia.org/wiki/File:Royal_Princess_Lido_Deck.jpg) |
| princess-pool-deck-regal-princess.jpg | Pool deck, Regal Princess | Dave R Chasteen | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) | [Commons](https://commons.wikimedia.org/wiki/File:Pool_Deck_on_the_Regal_Princess.jpg) |
| princess-theater-regal-princess.jpg | Princess Theater, Regal Princess | Kevin Verbeem | [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/) | [Commons](https://commons.wikimedia.org/wiki/File:Regal_Princess_Theater_2018.jpg) |

Other photos (Princess aerial view, balcony cabin and 360° view, dinner) are XO Tours' own images on videos.xotours.ca.
