# Barrow

Hunt for ancient sites in the world's free LiDAR scans, from your phone.

Barrow automatically loads the best free bare-earth LiDAR for wherever the map is pointed, and gives you the views archaeologists use to spot mounds, ditches, enclosures, old roads and lost farms.

## Views

- **Relief**: paints anything higher than its surroundings warm and anything lower cool, so mounds glow and ditches show blue. Adjustable feature size and sensitivity.
- **Low sun**: shading from any direction and height.
- **All-round light**: shading from six directions at once.
- **Slope**: darkens steep ground.

Relief, Low sun and the other adjustable views work wherever Barrow gets the raw elevation numbers: the USA, England, the Netherlands, Japan and the global terrain layer. Elsewhere it shows the provider's own shading.

## Coverage

| Area | Source | Resolution |
|---|---|---|
| USA | USGS 3D Elevation Program | 1 m where flown |
| England | Environment Agency | 1 m |
| Netherlands | AHN (PDOK) | 0.5 m |
| Japan | GSI | 5 m |
| France | IGN LiDAR HD | 0.5 m, coverage growing |
| Flanders | Digitaal Vlaanderen | 0.25 m |
| Germany (NRW, Bavaria, Saxony) | State survey offices | 1–2 m |
| Austria | basemap.at | 1 m |
| Switzerland | swisstopo | 0.5 m |
| Czechia | ČÚZK | 2 m |
| Poland | GUGiK | 1 m |
| Norway | Kartverket | 1 m |
| Luxembourg | Geoportail.lu | 0.5 m |
| Canada | NRCan HRDEM | 1–2 m where flown |
| Australia | Geoscience Australia | 5 m where flown |
| Everywhere else | Global terrain tiles | 3–90 m, mostly not LiDAR |

## Tools

- **Scan**: sweep an area square by square (about 350 m each) and mark each one "nothing" or "possible site".
- **Finds**: flag possible sites with type, confidence and notes. Export to GeoJSON, KML (Google Earth) or CSV. Check Wikidata for recorded sites nearby.
- **Known sites**: show recorded archaeological sites from Wikidata and OpenStreetMap.
- **Learn**: what features look like, common false alarms, and practice sites.

Finds are stored on your device only.

Look, don't dig. Most sites are protected by law and many are on private land.
