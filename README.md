# A year of electricity across Europe's borders

34,000 power plant sites in 34 European countries, and the electricity that crossed 71 borders in every hour of 2025, on one animated map. The dots leave the map to show Europe's plants by type, by decade and by country, then the flows start: play the whole year, open any day hour by hour, or follow one country.

**Animated map:** https://likrentai.github.io/electricityeurope/

**Case study:** https://likrentai.github.io/electricityeurope/case-study.html

**Case study as PDF:** https://likrentai.github.io/electricityeurope/case-study.pdf

## Findings

- **Germany changes direction.** It was a net importer over the year (23.9 TWh), but it changed sides 100 times from one day to the next: 13.3 GW of net import on 28 August, 12.1 GW of net export on 26 October, a stormy Sunday.
- **France nearly always sends, Italy nearly always receives.** France was a net exporter in 98% of hours and Sweden in 99%, Italy in 1.3%.
- **Switzerland changes with the seasons.** 4.5 TWh of net export from April to September and 4.8 TWh of net import in the other months leave a yearly balance of only -0.4 TWh.
- **The blackout of 28 April.** The flow from Spain to Portugal fell from 2.3 GW to zero within two hours.
- **Built in waves.** 79 of the 112 GW of nuclear capacity stand at sites opened in the 1980s; 76% of the capacity at sites opened since 2010 is wind or solar.

## What the data does not show

- **Flows are physical, and only over the borders on the map.** The licence does not cover two cables to Britain (IFA and Nemo Link), and links to countries outside the map, such as Ukraine, Morocco and Türkiye, are left out. The exports of France and Belgium and the imports of Britain are therefore larger than shown.
- **Luxembourg is counted with Germany**, because no flow between the two is published. Ireland includes Northern Ireland for the flows.
- **Small plants are missing.** Compared with Eurostat (31 countries, end of 2024) the plant list holds 86% of thermal capacity, 82% of hydro and onshore wind, and 41% of all solar, because rooftops are not in it.
- **About 10% of the capacity has only an approximate position**, often the nearest town. The lines join the middle of the countries, not the real cables.
- **Gaps:** up to three missing hours are filled with a straight line (138 border hours), longer ones stay empty (119 border hours).

## Corrections to the plant list

The plant list is the Global Integrated Power Tracker of Global Energy Monitor with corrections, each listed with its reason in `data/clean`: `plants_2025_changes.csv`, `offshore_changes.csv` and `bigplants_changes.csv`. Offshore wind farms were compared with the outlines of EMODnet (20 farms were 13 to 142 km from their true place), and land plants of 500 MW and more with Wikidata. Plants that were never built, double entries, and units placed at the middle point of a country were left out.

## Notebooks

Run them in order. Each one says at the top what it reads and writes.

| Notebook | What it does |
|---|---|
| `00flows.ipynb` | Downloads the hourly flows from ENTSO-E; can be stopped and restarted |
| `01plants.ipynb` | Reads the plant database and keeps the units in service in 2025 |
| `02flows.ipynb` | Turns the flows into one hourly table with net flows, fills short gaps, compares with published totals |
| `03capacity.ipynb` | Corrects the plant list and compares it with Eurostat |
| `04offshore.ipynb` | Checks and corrects the offshore wind farms |
| `05bigplants.ipynb` | Checks and corrects the large plants on land |
| `06webdata.ipynb` | Writes the files the page reads and proves that nothing was lost |
| `07casestudy.ipynb` | Computes every number in the case study and draws its charts |

To run them:

1. `python -m venv .venv`, then `pip install -r requirements.txt` (Python 3.14).
2. For `00flows`: ask ENTSO-E for API access and put your token in a text file `entsoe_token.txt` next to the notebooks. The file is listed in `.gitignore`; never upload it.
3. For `01plants`: download the Global Integrated Power Tracker by hand from globalenergymonitor.org into `data/raw/gem`.

The raw downloads and three in-between plant tables are not in the repository. `06webdata` and `07casestudy` run with the files that are here.

To view the page on your own computer: `cd docs`, then `python -m http.server 8000`, and open http://localhost:8000. The page uses plain HTML and JavaScript without libraries.

## Files

- `data/clean/flows_2025_hourly.csv`: net flow per border and hour in MW. The column `FR-IT` is positive when power flows from France to Italy.
- `data/clean/plants_2025_page.csv`: the corrected plant list, one row per unit.
- `data/clean/casestudy_numbers.json`: every number the case study quotes.
- `docs/data`: the compact files the page reads. In `hours_01.bin` to `hours_12.bin` each value is a 16-bit integer in MW, hour after hour, in the border order of `flows.json`; -32768 means no data.

## Data credits and licences

- **Flows:** ENTSO-E Transparency Platform, cross-border physical flows (12.1.G), CC BY 4.0. Changed: converted to hourly net flows, short gaps filled. The flow tables here are CC BY 4.0.
- **Plants:** Global Energy Monitor, Global Integrated Power Tracker, September 2026 release, CC BY 4.0, including solar records from TransitionZero, Solar Asset Mapper, August 2025, CC BY-NC 4.0 (column `tz_ncl`). Changed: corrected as described above and merged by site for the page. **`plants_2025_page.csv` and `docs/data/plants.json` are therefore CC BY-NC 4.0: not for commercial use.**
- **Offshore wind farm outlines:** EMODnet Human Activities, Energy, Wind Farms.
- **Capacity comparison:** Eurostat, nrg_inf_epc and nrg_inf_epcrw, CC BY 4.0, with own calculations.
- **Position checks:** Wikidata, CC0.
- **Country shapes** (`docs/data/countries.json`): Natural Earth, public domain.
- **Zone codes:** as listed in the entsoe-py package (MIT licence).
- **Fonts:** Bricolage Grotesque and Newsreader, SIL Open Font License.

The code is under the MIT licence (see `LICENSE`).

## Author

Lik Ren Tai, December 2026. An independent project, not affiliated with any of the organisations above.
