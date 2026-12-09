# Watuppa Ponds and Pocasset Swamp: predicted metal hotspots and the sampling plan (public version)

Interactive map of where soil and peat around six waters in the Quequechan River watershed (Fall River and Westport, Massachusetts; Tiverton, Rhode Island) are most likely to exceed a residential soil standard for metals, and of the sample drawn to test that prediction. The six study units are North Watuppa Pond, the Wilson Road pond-swamp at the head of the reservoir, South Watuppa Pond, Stafford Pond, Sucker Brook and the Pocasset Cedar Swamp.

The map carries the shoreline hazard index (1,050 stretches of 50 m), the swamp evidence model (hazard classes in 5 m cells), the 350-point GRTS sample (338 base points and 12 oversample points), the regulated sites whose runoff reaches each unit, and the units' drainage. Nine stories walk through the model, Indian Town on North Watuppa, the reservoir, the Wilson Road wetland, South Watuppa, Stafford Pond, Sucker Brook, the swamp and how the sample was drawn.

The base map is leaf-off imagery (MassGIS spring 2025 and RIGIS March 2026), with USGS 3DEP lidar relief as the alternative.

Produced by **PPLT AGIKS**, Pocasset Pokanoket Land Trust.

**Live map:** https://ryanpocasset.github.io/WatuppaPollutionMap/

**Companion map:** the source map, https://ryanpocasset.github.io/WatuppaSourceMap/ (repo `WatuppaSourceMap`), lists every state and EPA pollution-source record in the watershed, sorted by where its runoff goes, with land use from 1971 to 2020. The two pages link to each other.

**This public build leaves out** owner names and owner lookups, field records, cultural-resource and burial locations, and records for private homes (5 Massachusetts cleanup sites, 1 use limitation and 27 home heating-oil tank sites in Rhode Island). PPLT lot lines come from RIDEM's tax-parcel layer and carry no owner data.

**Before posting publicly:** the High and Moderate classes and many sample points fall on private land. They are a model's ranking for where to test first, not test results; no soil or peat here has been sampled for metals yet.

## Contents

| Path | What it holds | Files |
|---|---|---|
| `index.html` | The map page | 1 |
| `data.js` | All map layers, stories and summary numbers | 1 |
| `lib/` | Leaflet 1.9.4 script, stylesheet and license | 3 |
| `base/` | Leaf-off base map: an overview and 28 tiles | 29 |
| `relief/` | Lidar relief | 1 |
| `data/` | The sample points as a field sheet (CSV), GPX, KML and GeoJSON, and the study-unit outlines | 5 |
| `LICENSE` | Copyright notice (all rights reserved) | 1 |
| `.nojekyll` | Tells GitHub Pages to serve files as-is | 1 |

About 19 MB in total. Everything loads by relative path, Leaflet included, except Google Fonts (the page falls back to system fonts without them).

## Downloads

The Map tab's **Download for fieldwork** section builds files from what you pick:

- **Points from** all six units or one unit, the **first N points per unit and class** in draw order (any first few stay evenly spread), with or without the oversample points.
- **Field sheet (CSV):** one row per point (ID, unit, predicted class, base or oversample, draw order, small-stratum flag, latitude, longitude) and blank columns for sample date, crew, depth, sample type, notes, lab ID and results in mg/kg for lead, arsenic, cadmium, chromium, copper, nickel, zinc and mercury.
- **GPS and GIS files (ZIP):** the same points as GPX for handheld GPS units, KML for Google Earth and GeoJSON for GIS, with the field sheet, the study-unit outlines and a README.
- **Sources upstream (CSV):** the regulated sites whose runoff reaches the chosen unit.

On GitHub Pages these are ordinary browser downloads. In the claude.ai artifact viewer, each download asks the viewer to confirm. The full set also sits in `data/` for anyone who wants the files without the page. The hazard classes themselves (shoreline stretches and swamp cells) are not offered as downloads.

## Hosting

This repo is the whole site: GitHub Pages serves it from `main` / `(root)` (Settings → Pages → Deploy from a branch), with the empty `.nojekyll` file telling Pages to serve files as they are. The companion link and the address written into downloaded READMEs come from `companion_url` and `self_url` at the start of `data.js`; change them if either repo moves or is renamed.

GitHub's browser uploader takes up to 100 files per commit, and this repo is 43 files, so it fits in one. Drag in the folder's contents with their subfolders (`lib`, `base`, `relief`, `data`) so the paths are kept.

## Embed in ArcGIS StoryMaps

1. Add a block → **Embed** → paste the page URL → choose the interactive **Embed** display, not Card.
2. 650–800 px tall works well. In narrow frames the side panel starts closed, and readers open it with **Layers & info**.
3. In sidecars and guided slides, embed the same page several times with different URL parameters so each slide opens on its own view.

## URL parameters

| Parameter | Values | Effect |
|---|---|---|
| `place` | `all`, `NW`, `WR`, `SW`, `ST`, `SB`, `PS`, `park`, `narrows`, `corys`, `bearsden` | Zooms there and shows its numbers |
| `base` | `leafoff`, `relief`, `none` | Base map |
| `shore` | `cls`, `p`, `o`, `r`, `l`, `t`, `d` | Colors the shoreline stretches by the overall class or by one term of the index |
| `layers` | Comma list of layer keys | Only these layers start on |
| `story` | Story key | Opens the story, turns on its layers and zooms to it |
| `tab` | `map`, `stories`, `about` | Which panel tab is open |
| `panel` | `0` closed, `1` open | Side panel state |

Where a host passes only the part of a link after `#` (the claude.ai artifact viewer, for one), `#story-<key>`, `#place-<key>` and `#about` do the same jobs.

Place keys: `NW` North Watuppa Pond, `WR` Wilson Road pond-swamp, `SW` South Watuppa Pond, `ST` Stafford Pond, `SB` Sucker Brook, `PS` Pocasset Cedar Swamp, `park` the industrial park at the head of North Watuppa, `narrows` The Narrows and I-195, `corys` Cory's Lane Disposal Area in Tiverton, `bearsden` Bears Den Road and the swamp's north edge.

Shoreline terms: `cls` overall class, `p` nearest regulated site, `o` stormwater outfalls, `r` nearest major road, `l` land use behind the shore, `t` tributary mouth, `d` dam pool.

Layer keys:

- Hazard: `strata` (swamp and wetland hazard classes), `band` (shoreline hazard index)
- Sampling: `pts` (GRTS sample points; filled = base, ring = oversample)
- Sources: `srcs` (regulated sites whose runoff reaches a unit)
- Water and land: `units` (the six study units), `huc` (Quequechan River watershed), `water` (ponds and lakes), `streams`, `pplt` (PPLT lands), `towns` (town and state lines), `roads`

Story keys: `model`, `indiantown`, `northwatuppa`, `wilsonrd`, `southwatuppa`, `stafford`, `suckerbrook`, `swamp`, `sampling`.

Examples, appended to the page URL:

- `?story=swamp&panel=0` opens on the Pocasset Cedar Swamp's hazard classes and sample points.
- `?story=sampling&panel=0` shows how the sample was drawn.
- `?place=NW&shore=r&layers=band,units,roads&panel=0` colors North Watuppa's shore by distance to the nearest major road.
- `?place=bearsden&base=relief&layers=strata,pts,pplt&panel=0` shows the swamp's north edge and PPLT's Bears Den tract on lidar relief.

## How the numbers were made

- **Shoreline index:** each shore cut into 50 m stretches of a 5 m band inland. Six terms add up: the nearest regulated site (its triage score, fading with distance over about 250 m), RIDEM stormwater outfalls (about 75 m), the nearest major road (about 60 m), land use 15–45 m inland, and bonuses where a tributary enters and in a dam pool. Scores run 0–100, classed across all four waters: High 48–90 (the top tenth of the 1,050 stretches), Moderate 25–48, Low 10–25, Background below 10.
- **Swamp model:** each 5 m cell starts at a 15% chance of exceeding a residential soil standard for at least one metal (a Beta(3,17) prior) and is updated with likelihood ratios from 12 to 14 evidence layers. Three to four hundred simulations carry the uncertainty; classes bin the average: High 50% or more, Moderate 30–50%, Low 15–30%, Background under 15%.
- **Sample:** GRTS (Stevens and Olsen 2004), one stratum per unit and class (24 strata), 20 m minimum spacing, the first 15 points of each stratum in draw order.
- **Drainage:** USGS 3DEP 10 m elevation, labelled by priority-flood routing (Barnes and others 2014) from the six units, with the Quequechan River, Cook Pond, tidewater and the map edge as other outlets. Checked against the state water-supply watersheds (7,316 acres to North Watuppa with the Wilson Road wetland, MassDEP 7,385; 9,106 to South Watuppa with Stafford Pond and Sucker Brook, MassDEP 9,561; 1,431 to Stafford Pond, RIDEM 1,297). Routing follows the ground surface: it cannot see culverts, pipes or storm drains, and says nothing about groundwater.
- **Imagery:** MassGIS and RIGIS tiles mosaicked and color-matched across the state line, then cut into WebP tiles; nothing in the photos is altered.

**Check before relying on it.** The models were run in September 2026 on that month's records; the regulated sites shown are December 2026 records. The drum release near Wilson Road (MassDEP RTN 4-0050108), which the shoreline index leaned on, is no longer on MassDEP's active Tier-classified list, so the North Watuppa stretches nearest it may now score too high. The Wilson Road pond-swamp layer is the model's first run.

## Sources and credits

- Models and sample: PPLT AGIKS, published on ArcGIS Online as WatuppaWatershedfinal and Watuppa_watershedContaminationPredictionMap (September 2026).
- Regulated sites: MassDEP Chapter 21E Tier-classified sites, activity and use limitations, solid waste sites, TURA, hazardous waste and major facilities, groundwater discharge permits (MassGIS); RIDEM regulated facilities (site remediation, ELUR, CERCLIS, landfills, solid waste, tanks, leaking tanks, Tier II, RIPDES, outfalls), as of December 2026.
- Water: USGS NHD and Watershed Boundary Dataset; MassDEP surface water supply watersheds; RIDEM drinking water supply watersheds; MassDEP draft 2024/2026 Integrated List; RIDEM lakes and rivers with listing status.
- Imagery and terrain: MassGIS 2025 aerial imagery; RIGIS March 2026 orthophotography; USGS 3DEP 10 m elevation and multidirectional hillshade.
- Roads and boundaries: US Census TIGER; PPLT lands from RIDEM tax parcels.
- History: Dubuque (1907); Earle (1861); Acts of 1907, c. 493; Appellate Tax Board (2007).
- Leaflet 1.9.4, BSD-2-Clause (`lib/LEAFLET-LICENSE.txt`).

Data layers keep their providers' terms.

Cite as: Pocasset Pokanoket Land Trust, AGIKS. 2026. *Watuppa Ponds and Pocasset Swamp: predicted metal hotspots and the sampling plan* [interactive map]. Version of December 2026.

## License

© 2026 Pocasset Pokanoket Land Trust. All rights reserved. You're welcome to use the site, link to it and embed it unchanged with its credit; the code, text and data aren't licensed for reuse without permission. Third-party data and libraries keep their own terms. See [`LICENSE`](LICENSE).
