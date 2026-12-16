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

- **Dowse**: Barrow searches the view for you. It measures the ground itself, finds mounds, hollows, rings, enclosures and straight banks, scores each one, and walks you through them with a close-up, a cross-section and a score. Answer "Possible site" or "Not a site" and Barrow learns what you care about; your answers re-rank future results. Works offline, no AI needed.
- **Inspector**: tap the magnifier (or "Inspect" on a find) for a contact sheet of the same ground in four lights (relief, low sun from the northwest and northeast, slope), the measurements, a cross-section and Barrow's own free read of what speaks for and against people having made it.
- **Scan**: sweep an area square by square (about 350 m each) and mark each one "nothing" or "possible site".
- **Finds**: flag possible sites with type, confidence and notes. Export to GeoJSON, KML (Google Earth) or CSV. Check Wikidata for recorded sites nearby.
- **Known sites**: show recorded archaeological sites from Wikidata and OpenStreetMap.
- **Learn**: what features look like, common false alarms, and practice sites.

## Optional AI (your own OpenRouter key)

Everything above works without AI. Add an OpenRouter key under More, AI settings, and three extras switch on:

- **The panel**: three different AI models look at the Inspector's four views. The Excavator argues people made it, the Skeptic argues nature or modern work, and the Judge weighs both, gives a verdict with a confidence, and names the one check that would settle it. About a cent per panel with the default models.
- **AI eyes**: while dowsing, one model looks at the whole view and points at anything it thinks Barrow's measurements missed. Spots both agree on get a gold ring.
- **Describe your hunt**: type what you're after ("small round burial mounds on ridge tops") and Barrow turns it into a dowsing preset.

The key stays on your phone and is sent only to openrouter.ai, along with the picture of the ground, the measurements and the rough area. You pick the models; Barrow shows a rough price for each and keeps a running total.

The version from before December 2026 is still at [classic.html](classic.html).

Finds are stored on your device only.

Look, don't dig. Most sites are protected by law and many are on private land.
