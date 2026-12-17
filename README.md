# ECO346 – Assignment 3 (Fall 2026), Section B

**Registration No.:** FA24-BED-094  
**Language:** Python (GeoPandas, Matplotlib)  
**Focus country:** Iceland (ISL), N = 94, k = ((94 − 1) mod 217) + 1 = 94 → row 94 of `countries.csv`

All data are read directly from `https://raw.githubusercontent.com/rafi-amiruddin/DVTE/main/data/` (no local copies).

## Repository structure

```
ECO346-A3-FA24-BED-094/
├── code/
│   └── a3_analysis.py        # full analysis, runs in a single Jupyter cell
├── figures/
│   ├── fig1_remittances_2023_equal_earth.svg
│   ├── fig2_mercator_vs_equal_earth.svg
│   ├── fig3_change_2013_2023_equal_earth.svg
│   └── fig4_bonus_dorling_cartogram.svg
└── README.md
```

To reproduce: paste `code/a3_analysis.py` into one Jupyter cell and run it. It installs missing packages and prints every number reported below.

---

## Question 1 – From a raw World Bank file to a world map

**(a) Cleaning.** The raw file has 4 note lines above the header, so it was read with `skiprows=4`, reshaped from 66 year columns to one row per country-year (17,556 rows), and joined to the metadata file on country code. The join matched 265 of 266 codes (the only unmatched code is `INX`, a legacy code, which is not a country). Aggregates (no Region) were removed: 49 codes.

| Result | Value |
|---|---|
| Economies remaining | **217** |
| Economies with a 2023 value | **174** |

**(b) Three joins of 2023 values to the 177 map units.**

| Key | Map units receiving a value |
|---|---|
| `ISO_A3` | **141** |
| `ISO_A3_EH` | **143** (best key) |
| `ADM0_A3` | **142** |

**(c) Anti-joins and recode (key `ISO_A3_EH`).**
- Anti-join 1: 34 map units have no value. Anti-join 2: 31 economies with a 2023 value have no map unit.
- Recoded unit: **Kosovo** (map key `-99`, World Bank code `XKX`).
- **Final number of map units with a value: 144 of 177** (33 still without).

*Explanation (71 words):* ISO_A3 misses France and Norway because Natural Earth stores their ISO_A3 as -99, a placeholder for territories with complications; ISO_A3_EH repairs it. Many units remain blank for two reasons: 26 are World Bank economies with no 2023 observation (e.g. Cuba, Afghanistan, Iran, Somalia), and 7 are not World Bank economies at all (e.g. Taiwan, Antarctica, Somaliland). Separately, 31 economies with values, mostly small islands, have no polygon on the 1:110m map.

**(d) Focus country – Iceland (ISL).**
- 2023 value: **0.70 % of GDP** (0.6987).
- Has a map unit after the join: **Yes** (and it carries a value).

**(e) Map.** See `figures/fig1_remittances_2023_equal_earth.svg` (Equal Earth, EPSG:8857; Antarctica omitted; sequential palette; gray = no data).

![Fig 1](figures/fig1_remittances_2023_equal_earth.svg)

---

## Question 2 – Projections change what a map says

**(a) Continent share of total area (Antarctica excluded), %.**

| Continent | Web Mercator (EPSG:3857) | Equal Earth (EPSG:8857) |
|---|---|---|
| Asia | 14.4 | 23.1 |
| Africa | 10.2 | 22.2 |
| North America | 34.6 | 18.1 |
| Europe | 31.1 | 17.1 |
| South America | 6.4 | 13.2 |
| Oceania | 3.3 | 6.3 |
| Seven seas (open ocean) | 0.0 | 0.0 |
| **Total** | 100.0 | 100.0 |

**(b) Side-by-side maps.** See `figures/fig2_mercator_vs_equal_earth.svg`.

![Fig 2](figures/fig2_mercator_vs_equal_earth.svg)

**(c) Explanation (79 words):** A choropleth should use an equal-area projection such as Equal Earth. Colour fills area, so readers judge how much of the world is high or low by how much space a colour covers. Web Mercator inflates high latitudes: Europe takes 31.1% of area against 17.1% in Equal Earth, while Africa shrinks to 10.2% from 22.2%. In Mercator Africa looks one third the size of Europe; in Equal Earth it is about 1.3 times larger.

---

## Question 3 – Mapping change

**(a) Change = 2023 value − 2013 value (percentage points of GDP).**

| Item | Result |
|---|---|
| Economies with a value in both years (World Bank data) | 167 |
| **Countries on the map with a change** | **141** |
| Of which a fall | **57** (84 show a rise) |
| Largest rise | **Nicaragua, +16.34 pp** (9.85 % → 26.18 %) |
| Largest fall | **Armenia, −13.32 pp** (19.71 % → 6.40 %) |
| Focus country (Iceland) | **−0.585 pp** (1.284 % → 0.699 %) |

**(b) Map.** See `figures/fig3_change_2013_2023_equal_earth.svg`. Diverging palette (orange = fall, purple = rise), mirror-image classes from −16.5 to +16.5 pp, midpoint 0.

![Fig 3](figures/fig3_change_2013_2023_equal_earth.svg)

**(c) Explanation (78 words):** Zero is the only meaningful neutral value: it means no change. A diverging palette shows direction, so its neutral colour must sit at 0; otherwise a country with no change would appear to rise or fall. If the two sides have different lengths, the same size of change gets a different colour intensity on each side. A 10-point fall would then look weaker or stronger than a 10-point rise, so readers would misjudge which direction dominates.

---

## Bonus – Dorling cartogram

See `figures/fig4_bonus_dorling_cartogram.svg`: each country is a circle with area proportional to its 2023 population (from `wdi_multi.csv`), coloured by 2023 remittances (% of GDP). Circles start at their Equal Earth centroids and are then de-overlapped. 170 of 176 map units have a 2023 population.

![Fig 4](figures/fig4_bonus_dorling_cartogram.svg)

**Explanation (73 words):** The Question 1 map gives most space to vast, thinly populated countries such as Russia, Canada and Australia, which have low remittance dependence. The cartogram shows where people live: India (3.4%) and Pakistan (7.9%), Nigeria (4.0%) and Bangladesh dominate, while China and the USA stay pale. Countries with remittances of 10% of GDP or more hold only 2.2% of mapped population, so the dark areas on the standard map are small in people terms.
