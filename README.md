# From Rooftop to Tunnel

**Urban waste heat in London and Hong Kong: how much is there, and is it worth harnessing?**

An interactive 3D map that walks through a two-year research plan in seven steps. It runs in the browser on real map data, with no install and no sign-in.

### ▶ Live demo: **https://reailab-works.github.io/rooftop-to-tunnel/**

Click the cards along the bottom, or use ← / →. Drag the map to look around. The camera slowly orbits on its own and pauses when you touch it.

![Overview](docs/01_overview.jpg)

---

## The idea in one paragraph

Cities reject a lot of low-grade heat: supermarket refrigeration, data centres, and the warm ground around Underground tunnels. Heat networks can reuse some of it, but not every source is worth connecting. A large system built for a small, distant, or badly timed source loses money. The project therefore asks two questions in order:

1. **How much heat is there?** Quantify each source, with stated uncertainty.
2. **Is it worth harnessing?** Test each source against four things: temperature, distance to demand, timing, and cost.

Year 1 answers both for one London district. Year 2 applies the same method to Hong Kong. There, cooling dominates, so buildings reject heat all year, and hotels and hospitals could reuse it for hot water.

---

## The seven steps

| # | Step | What you see |
|---|------|--------------|
| 0 | **Today** | A city that throws heat away. 3D buildings across Islington, central London. |
| 1 | **Q1 · Find the heat from above** | Three passes over the aerial image: every roof in view, then roofs over 1,000 m², then refrigeration sites matched to the roof they sit in, with the roof area. Click a pass to step through. |
| 2 | **Q1 · How much, and how sure** | Public buildings of the kind that hold energy certificates, used to test demand estimates, and Gate G1 at month 6. |
| 3 | **Q1 · The heat beneath the streets** | Buildings fade, Underground lines and stations show, and a cross-section explains what sits below the street: heated basements, tunnels, a vent shaft and a borehole. |
| 4 | **Q2 · Which heat is worth harnessing** | A live ranking. Drag the *reach* slider: buildings within reach of a source light up, sources re-rank, and sources with too little demand in reach are ruled out and stay dark. |
| 5 | **Year 2 · Hong Kong** | Same method, reversed: rank hotels and hospitals that could reuse rejected heat for hot water. |
| 6 | **The plan** | The kind of answer the project delivers, on the map, beside a 24-month plan with three gates and what comes out at each. |

<table>
<tr>
<td><img src="docs/02_satellite.jpg" alt="1 · Find the heat from above"><br><sub>1 · Find the heat from above</sub></td>
<td><img src="docs/03_measure.jpg" alt="2 · How much, and how sure"><br><sub>2 · How much, and how sure</sub></td>
</tr>
<tr>
<td><img src="docs/04_tunnel.jpg" alt="3 · The heat beneath the streets"><br><sub>3 · The heat beneath the streets</sub></td>
<td><img src="docs/05_rank_london.jpg" alt="4 · Which heat is worth harnessing"><br><sub>4 · Which heat is worth harnessing (live ranking)</sub></td>
</tr>
<tr>
<td><img src="docs/06_hongkong.jpg" alt="5 · Hong Kong"><br><sub>5 · Hong Kong: the same two questions, in reverse</sub></td>
<td><img src="docs/07_plan.jpg" alt="6 · The plan"><br><sub>6 · Two years, three gates</sub></td>
</tr>
</table>

---

## How the points on the map are chosen

Nothing on the map is placed by hand except the Bunhill 2 marker.

- **Roofs (step 1).** Every building footprint within 650 m of the centre of the view, from the OpenStreetMap building layer. "Large roofs" are footprints over 1,000 m². Counts are approximate, because footprints that cross a map-tile edge are counted in both tiles.
- **Heat sources (steps 1, 4 and 6).** Every point tagged as a supermarket in OpenStreetMap within 750 m of the centre, with points closer than 90 m to each other merged. Each is matched to the footprint it falls inside, and that roof's area is shown.
- **Public buildings (step 2).** Schools, colleges, hospitals, libraries and town halls in OpenStreetMap within 650 m. They stand in for buildings with Display Energy Certificates; the demo does not read the certificate register.
- **Hong Kong (step 5).** Hotels and hospitals in OpenStreetMap within 750 m of the centre.
- **Ranking (steps 4 to 6).** Each source is scored by the volume (footprint area times height) of the buildings within the chosen reach. A source scoring under half of the best one is shown as ruled out. That cut-off is illustrative.

Supermarkets are the only source type shown, because the map tiles carry them reliably. Data centres and cold stores, which the project also covers, are not in this tile set.

## What is real and what is simplified

**Real**
- Buildings, footprints and heights, supermarkets, hotels, hospitals, Underground lines and stations all come from OpenStreetMap, through OpenFreeMap vector tiles.
- Satellite imagery is from Esri World Imagery.
- Every headline number on screen has a source (below).

**Simplified, on purpose**
- The live ranking uses **one proxy**: the building volume that lies within the chosen reach of each source. The full project ranks on all four tests (temperature, distance, timing, cost), with stated uncertainty.
- Step 1 uses map footprints and tagged supermarkets. In the project, sources come from detecting and sizing heat-rejection units in the imagery.
- The cross-section in step 3 is a schematic and is not to scale.

## Sources for the numbers on screen

| Figure | Source |
|--------|--------|
| 38 % of London's heat demand could come from secondary heat via heat networks | Greater London Authority, *London's Zero Carbon Energy Resource: Secondary Heat*, 2013 |
| 50–75 % of a London district's gas demand could be supported by shallow geothermal energy | Bidarmaghz, Choudhary et al., 2021 |
| 31 % of Hong Kong's electricity goes to air conditioning | EMSD, Hong Kong Energy End-use Data, 2017 data year |
| 462 MW Kai Tak District Cooling System | EMSD |

---

## How it is built

- **One self-contained `index.html`** of about 0.9 MB. [MapLibre GL JS](https://maplibre.org/) 4.7 is bundled inline, so nothing has to be installed.
- **Map data:** [OpenFreeMap](https://openfreemap.org/), with © OpenStreetMap contributors. **Imagery:** Esri, Maxar, Earthstar Geographics.
- **Rendering:** `fill-extrusion` draws the 3D buildings. Animated line dashes show heat flow. A ripple filter (`distance ≤ r`, eased each frame) makes buildings light up outwards from each source that is still in the ranking.
- **Ranking:** the sources and buildings come from the vector tiles at runtime. Each source is scored by the building volume within the reach slider, and the top five are numbered on the map.

Run it locally by opening `index.html` in a browser. It needs an internet connection for the map tiles.

## Status

This is a concept demo for a proposed research fellowship project. It is an illustration of the plan, not a finished model, and it is not an official product of any university.
