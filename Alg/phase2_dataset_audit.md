# Phase 2 — Dataset Authenticity & Quality Audit — Project 72

**Project:** WRI Power Plant Knowledge Graph — Global Power Plant Inventory
**Date:** 9 Dec 2026 (audit run; times PKT)
**Auditor:** Phases 2+3 worker (Master Research Audit program)
**Files audited (read-only):** `~/workspace/kaggle-original/72-wri-power-plant-kg/`
**Recomputation script:** `~/workspace/master-research-audit/working/72/phase2_recompute.py`
**Recomputation output:** `~/workspace/master-research-audit/working/72/phase2_recompute.txt` (361 lines)
**Verdict: PASS WITH QUALIFICATIONS**

All headline dataset claims in `report.md` §2/§4 reproduce exactly from disk. The dataset is authentic
(WRI Global Power Plant Database v1.3.0, CC BY 4.0, via the Kaggle copy), the Kaggle file and the
top-level WRI fallback copy contain the identical 34,936-plant inventory, and the notebook loads the
Kaggle file. Qualifications are real but bounded: heavy missingness in commissioning year / owner /
generation, extreme class imbalance, geographic concentration, a frozen 2021 snapshot, modelled
(rather than reported) generation behind the capacity factor, and small data-quality defects
(encoding mojibake in owner names, near-duplicate plant rows, a wrong `generation_gwh_2019` type in
the data dictionary). None of these overturns the dataset's fitness for the stated task, but all must
be carried as limitations (several already are in the report).

## 1. Identity, provenance, licence

| Claim | Stated | Recomputed from disk | Result |
|---|---|---|---|
| File | `data/power_plants.csv` | 16,085,797 B, md5 `d9d5a991adbdde8d3e32ee63d971809f` | CONFIRMED |
| Rows × columns | 34,936 × 52 | 34,936 × 52 | CONFIRMED |
| Countries | 167 | 167 ISO-3 codes, 167 long names, 0 codes with >1 long name | CONFIRMED |
| Total capacity | 5,706,975.4 MW (5,707.0 GW) | 5,706,975.4 MW | CONFIRMED |
| Source | Kaggle `samyakrajbayar/global-power-plant-inventory`, "Global Power Plant Inventory v2", snapshot 20 Nov 2026 | `dataset-metadata.json`: datasetId 13641491, slug `global-power-plant-inventory`, owner `samyakrajbayar`, title "Global Power Plant Inventory v2"; `data/KAGGLE_README.md` states the same snapshot date | CONFIRMED (on-disk metadata) |
| Upstream | WRI Global Power Plant Database v1.3.0 | README + metadata + `data_raw_wri.csv` (see §2); independent web sources confirm v1.3.0, released 2021-06-02, ~35,000 plants, 167 countries, ~72% of world capacity, grid-scale ≥1 MW, facility level | CONFIRMED |
| Licence | CC BY 4.0 | `data/KAGGLE_README.md` front matter `license: cc-by-4.0` + "Creative Commons Attribution 4.0 (CC BY 4.0) — World Resources Institute"; `dataset-metadata.json` licenses: "Attribution 4.0 International (CC BY 4.0)"; WRI technical note (Mar 2021, files.wri.org) states CC BY 4.0; Google Earth Engine catalogue and Kaggle's own WRI dataset page likewise state CC BY 4.0 | CONFIRMED (on-disk + 3 independent web sources) |
| Notebook load path | `data/power_plants.csv` | Notebook cell 1: `pd.read_csv("data/power_plants.csv", low_memory=False)` | CONFIRMED — Kaggle file, not the fallback |

Licence note: CC BY 4.0 permits this use (analysis, redistribution with attribution). Attribution to
WRI and per-record `source` is required; the report §12 cites WRI/GPPD v1.3.0. No live-browser check
of the Kaggle dataset page was performed (subagent has no live browser); the licence is verified
from on-disk Kaggle metadata plus independent web sources, not from a Kaggle page visit. The Kaggle
page itself was not returned by web search (only mirrors and the separate Kaggle WRI dataset
`pythonafroz/global-power-plant-data`); this is a verification-route gap, not evidence against the
licence — the on-disk `dataset-metadata.json` is the Kaggle API record for this exact dataset.

### What the dataset actually is (WRI GPPD v1.3.0)

- Open inventory of grid-scale (≥1 MW) electricity generating facilities, facility level (one row
  per transmission grid connection point; no unit-level data), compiled by WRI from >600 sources
  (national registers, company disclosures, crowdsourced/satellite analysis).
- v1.3.0 released 2021-06-02; WRI stopped maintaining it (final version). **No plants built after
  2021, no retirement/decommissioning dates, no operating status.** The report states this (§2, §10e).
- Coverage is ~72% of world installed capacity (WRI's own figure); small distributed generation
  (rooftop solar, small hydro <1 MW) is absent by design — minimum capacity in file is exactly
  1 MW, 932 plants sit exactly at 1 MW, none below.
- Generation: reported net generation 2013–2019 for a minority of plants; WRI-modelled estimated
  generation 2013–2017 for most plants (Yin et al. 2020 technical note). Estimated 2017 coverage
  jumps to 94.85% from 50.29% in 2016 — a coverage artefact the report correctly flags (§5).
- Coordinates rounded to 4 decimals upstream; a small number point at corporate offices rather
  than plant sites (README caveat; not independently checkable from disk).

## 2. `data/` vs `data_raw_wri.csv` (fallback copy)

| Check | Result |
|---|---|
| Fallback shape | 34,936 rows × 36 columns, 11,973,385 B |
| Column relationship | All 36 fallback columns are present in `power_plants.csv`; the Kaggle file adds exactly 16 publisher-derived columns (continent, region, subregion, fuel_group, is_renewable, plant_age_years, capacity_class, capacity_share_country_pct, capacity_share_global_pct, capacity_per_capita_w, mean_capacity_factor_pct, latest_generation_gwh, latest_generation_year, has_generation_data, gdp_per_capita_usd, grid_zone_class) |
| Row identity | `gppd_idnr` sets identical: 34,936 unique in both, 34,936/34,936 fallback rows match by `gppd_idnr` |
| Fuel counts | Identical in both files (Solar 10,665; Hydro 7,156; Wind 5,344; Gas 3,998; Coal 2,330; Oil 2,320; Biomass 1,430; …) |
| Total capacity | Identical: 5,706,975.4 MW in both |
| Countries | 167 in both; commissioning-year missingness 50.06% in both; range 1896–2020.0000000000002 in both |
| **Conclusion** | **Same inventory, same version (v1.3.0).** The fallback is the raw 36-column WRI CSV; the Kaggle file is that CSV plus 16 derived/enrichment columns. The notebook loads the Kaggle file (cell 1). The fallback is correctly kept for audit only. |

## 3. Counts recomputed (all from `phase2_recompute.txt`)

- Shape 34,936 × 52; memory 25.06 MB (report §4: 25.06 MB — confirmed).
- 20 columns zero missing / 32 with any missing (report: 20/32 — confirmed).
- Countries: 167; top by count USA 9,833, China 4,235, UK 2,751, Brazil 2,360, France 2,155;
  7 countries with a single plant; median 16 plants/country (all confirmed).
- Top-5 countries by count hold 61.07% of plants; USA+China alone hold 14,068 plants (40.27%).
- Top-5 countries by capacity hold 59.21% (China 1,415.1 GW, USA 1,204.6 GW, India 316.1 GW,
  Russia 228.2 GW, Japan 215.4 GW — confirmed).
- Capacity: min 1 MW, median 16.745 MW, mean 163.355148 MW (report 163.36), max 22,500 MW
  (Three Gorges Dam); exactly 1 MW: 932; <1 MW: 0; >1,000 MW: 1,569; 0 zero/negative (all confirmed).
- Capacity by fuel: Coal 1,965.5 GW, Gas 1,493.1 GW, Hydro 1,053.2 GW, Nuclear 407.9 GW,
  Wind 263.1 GW, Oil 261.9 GW, Solar 188.3 GW (report §4 lists Coal/Gas/Hydro/Solar — confirmed).

## 4. Fuel classes and label quality

Full file — 15 distinct `primary_fuel` values, 0 missing:

| Fuel | Plants | Share % | | Fuel | Plants | Share % |
|---|---|---|---|---|---|---|
| Solar | 10,665 | 30.53 | | Nuclear | 195 | 0.56 |
| Hydro | 7,156 | 20.48 | | Geothermal | 189 | 0.54 |
| Wind | 5,344 | 15.30 | | Storage | 135 | 0.39 |
| Gas | 3,998 | 11.44 | | Other | 43 | 0.12 |
| Coal | 2,330 | 6.67 | | Cogeneration | 41 | 0.12 |
| Oil | 2,320 | 6.64 | | Petcoke | 12 | 0.03 |
| Biomass | 1,430 | 4.09 | | Wave and Tidal | 10 | 0.03 |
| Waste | 1,068 | 3.06 | | | | |

- No "unknown"/"mixed"/blank fuel labels; no missing `primary_fuel`. Label column is clean.
- 1,944 plants (5.57%) carry a secondary fuel (`other_fuel1`); 276 a third, 92 a fourth. The
  single-label `primary_fuel` target therefore discards secondary-fuel information for ~1 in 18
  plants — a modelling simplification, disclosed implicitly by the 14-class framing, not an error.
- `fuel_group`: Renewable 24,794 / Fossil 8,701 / Other 1,111 / Nuclear 195 / Storage 135.
  `is_renewable` True for 24,794 (70.97%). The notebook's renewable mapping
  {Solar, Hydro, Wind, Geothermal, Biomass, Wave and Tidal} agrees with the Kaggle `is_renewable`
  flag on **34,936/34,936** full-file rows and 33,397/33,397 modelling-subset rows (confirmed).
- **Imbalance (modelling subset, 14 classes):** Solar 10,665 vs Petcoke 11 — a **969.5:1** ratio.
  Classes <100 plants: Storage 56, Other 42, Cogeneration 32, Petcoke 11. Majority-class (Solar)
  baseline accuracy is 0.3193 on the subset (0.3053 full file) — the 0.9326 headline is far above
  it, but per-class F1 collapses for the rare fuels (report §8: Petcoke/Cogeneration F1 0.000).
  The imbalance is inherent to the inventory, not a defect, but it means the headline accuracy is
  carried by the 6 large fuels.

## 5. Missingness

Worst columns (missing / %): `other_fuel3` 34,844 (99.74%), `other_fuel2` 34,660 (99.21%),
`other_fuel1` 32,992 (94.44%), `generation_gwh_2013` 28,519 (81.63%),
`generation_gwh_2019` 25,277 (72.35%), `generation_data_source` / `latest_generation_year` /
`mean_capacity_factor_pct` / `latest_generation_gwh` 23,536 each (67.37%),
`year_of_capacity_data` 20,049 (57.39%), `estimated_generation_gwh_2013` 18,816 (53.86%),
`wepp_id` 18,702 (53.53%), `commissioning_year` 17,489 (50.06%, and identically
`plant_age_years` 17,489), `owner` 14,068 (40.27%), `estimated_generation_gwh_2017` 1,798 (5.15%),
`geolocation_source` 419 (1.20%), `gdp_per_capita_usd` 83 (0.24%),
`capacity_per_capita_w` 50 (0.14%), `url` 18, `source` 15, `subregion`/`continent`/`region` 2–4.

Key points:
- **Commissioning year missing for 50.06%** — plant age is unknown for half the inventory; the
  age feature is median-imputed downstream. Recorded years: n=17,447, mean 1997.41, median 2007,
  range 1896–2020.0000000000002; 6 plants fractionally above 2020 (float artefact, confirmed);
  919 before 1950; 2 before 1900; 0 after 2021, 0 before 1890 (all confirmed).
- **Owner missing for 40.27%** — 13,216 of the 33,397 modelling-subset plants (39.6%) have no
  owner edge; this directly caps the link-prediction task (see Phase 3).
- **Reported generation is sparse:** any reported generation 2013–2019 for only 11,400 plants
  (32.64%); reported 2017 for 9,500 (27.19%). Estimated generation 2013–2017 covers 33,138
  (94.85%); estimated 2017 alone covers 33,138 (94.85%) vs 50.29% in 2016 — the coverage jump
  behind the fig12 artefact.
- `year_of_capacity_data` is missing for 57.39%; where present it is 2000–2019 (mode 2019,
  10,281 plants). Capacity figures therefore refer to different reference years across rows —
  an unmodelled heterogeneity the report does not mention (Minor).
- `gdp_per_capita_usd` missing for 83 plants in 7 countries/territories (Antarctica, Eritrea,
  French Guiana, Kosovo, North Korea, Taiwan, Western Sahara); `continent` missing for 2 plants.

## 6. Capacity factor — supplied column vs notebook derivation

- Supplied `mean_capacity_factor_pct`: n=11,400, mean 32.69%, median 21.19%, **max 32,848.27%**,
  **42 plants >100%**, **184 plants <0%** (min −579.59%). The report cites the 42 >100% and the
  32,848.3% max (confirmed); the 184 negative values are **not** mentioned in the report
  (Minor — same conclusion, incomplete audit detail).
- Notebook derivation (cell 13): estimated 2017 generation, falling back to reported 2017,
  ×1000/(capacity×8760), clipped to [0,1]. Recomputed: coverage 33,397/34,936 (95.59%),
  mean 0.304432, median 0.264840, std 0.159615; raw CF >1: 21, <0: 29, >2: 18; CF==0: 176;
  CF==1 after clipping: 21; clipped plants 50 (all confirmed vs report §5).
- Mean CF by fuel recomputed: Nuclear 0.821, Geothermal 0.659, Other 0.603 (n=42), Coal 0.557,
  Biomass 0.461 (n=156), Gas 0.449, Hydro 0.376, Cogeneration 0.299 (n=32), Wind 0.279,
  Solar 0.195, Oil 0.177, Petcoke 0.168 (n=11), Waste 0.072, Storage 0.013 (n=56);
  Wave and Tidal has no 2017 generation of either kind (confirmed vs report §5).
- **Substantive caveat (already in the report, confirmed):** the capacity factor is computed
  overwhelmingly from WRI-*modelled* estimated generation, not reported generation. Only 11,400
  plants report any generation; the estimated-generation note column shows the 2017 estimates are
  model outputs (`CAPACITY-FACTOR-V1` 14,942; `SOLAR-V1-NO-AGE` 7,165; `HYDRO-V1` 7,106;
  `WIND-V1` 2,033; `SOLAR-V1` 1,892). The CF feature is therefore partly a model output used as
  a model input — legitimate as a covariate, but its "observed" character must not be overstated.
- Reported generation contains negative values in every year (2013: 113 … 2017: 160, 2019: 216
  plants) — physically impossible values the notebook's noise audit counts only for 2017
  (160, confirmed). Estimated generation has 0 negatives in all years (confirmed).

## 7. Duplicates and near-duplicates

- Exact duplicate full rows: **0**. Duplicate `gppd_idnr`: **0** (34,936 unique). Duplicate
  plant names: 408 (names repeat across countries/plants — expected).
- **Near-duplicates, same name + country + capacity: 14 rows (7 pairs).** Examples: Coldham
  (GBR, Wind, 16 MW, two distinct `gppd_idnr`); Cruachan (GBR, Hydro, 440 MW, two distinct ids);
  Jebel Aulia Dam (SDN, Hydro, 15.2 MW, two ids); Villerest (FRA, Hydro, 58 MW, two ids);
  Alvorada/Buriti (BRA — same name/capacity but *different* fuels, likely genuinely distinct
  neighbouring plants). Same name + country: 569 rows; same lat/lon + capacity: 269 rows.
  The notebook checks only exact duplicates and `gppd_idnr` (cell 4) and concludes "nothing
  removed". The 7 same-name/country/capacity pairs are plausibly duplicate WRI records for the
  same facility (notably the two same-fuel pairs Coldham, Cruachan, Jebel Aulia, Villerest) but
  were never investigated — Minor: at most 7 plants (0.02%) either way, no material effect on
  headline metrics, but the "no duplicates" claim is exact-duplicate-only and should say so.
- **Duplicate `wepp_id`: 971** among 16,234 non-null values — the WEPP cross-reference is not
  unique in the file. Not checked by the notebook; Info/Minor (wepp_id is unused downstream).

## 8. Owners, encoding, coordinates

- Owners: 10,144 unique (full file), 9,685 in the modelling subset; top owner Cypress Creek
  Renewables 185 plants; 8,033 owners own exactly 1 plant (full file), 7,641 in the subset;
  290 own ≥10 (confirmed).
- **Encoding mojibake in owner names (Minor):** 10 owner strings (7 unique owners) contain the
  `Ã` mojibake marker, e.g. "SociÃ©te AlgÃ©rienne de Production de l'ElectricitÃ©" vs the
  correctly-encoded "Société…" variant present elsewhere — the *same* real-world owner is split
  across two differently-encoded strings, inflating the owner-node count and fragmenting its
  degree. 17 plant `name` strings also contain `Ã`. 473 owner strings contain non-ASCII
  characters (expected — international names). The file was evidently written with a UTF-8 /
  Latin-1 mismatch for a handful of rows. Effect is small (≤7 owners) but it is a genuine
  identity-fragmentation defect in the graph's owner nodes, and the notebook never checks
  encoding. (Upstream evidence: the datasette.io mirror of the same WRI file shows the clean
  "Sociéte Algérienne…" spelling, confirming the Kaggle copy's mojibake is a copy-level defect.)
- Coordinates: latitude −77.847 to 71.292, longitude −179.978 to 179.389; 0 invalid, 0 missing,
  0 at (0,0) (confirmed). Latitude max 71.292 (no plants above ~71°N — Arctic coverage gap is
  inherent to the inventory).

## 9. Modelling subset and graph counts (recomputed — feed Phase 3)

- Subset (CF2017 non-null): **33,397 rows (95.59%)**, 14 fuels (Wave and Tidal lost, 10 plants).
  7 countries drop out entirely (ATA, DJI, ESH, GMB, GNB, GUY, KOS — 14 plants total, all
  lacking any 2017 generation): subset has **160 countries**, not 167. The report says "160
  country nodes" (§6) but never states that 7 countries vanish from modelling — Minor gap in
  reporting, not in the numbers.
- Graph: 33,397 plant + 160 country + 9,685 owner = **43,242 nodes**; 33,397 `located_in` +
  20,181 `owned_by` = **53,578 edges**; 13,216 plants (39.6%) with no owner edge (all confirmed).
- Owner degree mean 2.08, max 185; country degree mean 208.73, max 9,776 (USA in subset;
  full-file USA count is 9,833) (confirmed).
- **Link-prediction degenerate-owner quantification (feeds Phase 3, Major):** with the notebook's
  seed (42) and 20% held-out edge sampling, **1,633 of 4,036 held-out edges (40.5%)** have a true
  owner with no other plant left in training after the held-out edge is removed — i.e. that
  owner's embedding is the zero vector and the ranking task for that edge is degenerate.
  (1,570 of the 1,633 are single-plant owners; the other 63 belong to owners whose every plant
  was drawn into the held-out set.) This is
  a property of the data (long tail) interacting with the evaluation design, not a data error.

## 10. Sampling / bias assessment

- **Geographic concentration:** top-5 countries hold 61.07% of plants; USA+China 40.27%.
  The single largest `source` is the U.S. EIA (9,789 plants, 28.0%), then Wiki-Solar (3,690),
  UK REPD (2,582), Open Power System Data (2,404), ANEEL Brazil (2,340). The inventory is
  effectively a US/Europe/Brazil/China inventory with thin coverage elsewhere (Africa: 631
  plants, 1.8%; Oceania 556). Any "global" claim must carry this.
- **Temporal bias:** commissioning years are recorded for only 49.94% of plants, and recorded
  years skew recent (2000–2021: 11,932 of 17,447 recorded, 68.4%); pre-1950 plants are 945
  recorded. Age-based analyses rest on the recorded half, which is younger and better-documented.
- **Fuel-count vs fuel-capacity inversion:** Solar is 30.53% of plants but 3.30% of capacity;
  Coal is 6.67% of plants but 34.43% of capacity. Count-based and capacity-based statements
  about the same inventory diverge sharply — the report handles this correctly (§4).
- **Snapshot freeze:** v1.3.0 (2021) — the solar/wind build-out of 2022–2026 is absent; the
  inventory is ~5 years stale at build time (Dec 2026). Disclosed in the report (§2, §10e).
- **No leakage-relevant label errors found:** `primary_fuel` has no missing/unknown values;
  the renewable mapping agrees 100% with the supplied flag.

## 11. Data dictionary discrepancy (Minor)

`data/data_dictionary.csv` lists `generation_gwh_2019` as type **string**; the CSV actually parses
as **float64** (9,659 non-null numeric values, sample 2.467/1.332/1.417; reported 2019 total
4,094,666.8 GWh recomputes exactly). The dictionary is wrong, the file is fine — and the
notebook's cell-20 summation works only because the column is numeric in fact. If the column
had been strings, `sum()` would have concatenated. Worth a one-line correction in the dictionary,
not in the notebook.

## 12. Findings register (Phase 2)

| # | Severity | Finding | Evidence |
|---|---|---|---|
| F2-1 | Major | Capacity factor (the strongest fuel-prediction feature) is computed mostly from WRI-*modelled* estimated generation, not reported generation; only 11,400/34,936 plants report any generation; estimated-2017 coverage jumps 50.29%→94.85% | §6; recompute: estimated 2017 n=33,138; note values `CAPACITY-FACTOR-V1` etc. Report discloses it (§5, §10d) — qualification, not a hidden defect |
| F2-2 | Major | 40.5% of held-out link-prediction edges (1,633/4,036, seed 42) have a true owner with no other plant left in training — degenerate zero-embedding ranking (data long tail × evaluation design) | §9; recompute script + Phase 3 diagnostics |
| F2-3 | Minor | Commissioning year missing 50.06%; age imputed for half the inventory; recorded years skew recent | §5, §10 |
| F2-4 | Minor | Owner missing 40.27%; 39.6% of subset plants have no owner edge — caps link prediction | §5, §9 |
| F2-5 | Minor | Extreme class imbalance 969.5:1 (Solar 10,665 vs Petcoke 11); 4 classes <100 plants; rare-fuel F1 ≈ 0 | §4 |
| F2-6 | Minor | Geographic concentration: USA+China 40.27% of plants; Africa 1.8%; top source US EIA 28.0% | §10 |
| F2-7 | Minor | 7 same-name/country/capacity near-duplicate pairs (14 rows) never investigated; "no duplicates" claim is exact-duplicates-only; 971 duplicate non-null `wepp_id` | §7 |
| F2-8 | Minor | Owner-name encoding mojibake (`Ã`, 10 strings / 7 owners) splits real owners across two node identities; 17 plant names affected | §8 |
| F2-9 | Minor | Supplied `mean_capacity_factor_pct` also has 184 negative values (min −579.59%) — report cites only the 42 >100% | §6 |
| F2-10 | Minor | 7 countries (14 plants) vanish from the modelling subset; report never states this | §9 |
| F2-11 | Minor | `year_of_capacity_data` missing 57.39%; capacity figures refer to different reference years (2000–2019) | §5 |
| F2-12 | Minor | Data dictionary mislabels `generation_gwh_2019` as string (actually float64) | §11 |
| F2-13 | Info | Snapshot frozen at v1.3.0 (2021); 2022–2026 build-out absent; no retirement dates/status | §1, §10 — disclosed in report |
| F2-14 | Info | Secondary fuels exist for 1,944 plants but the target is primary-fuel only | §4 |
| F2-15 | Info | Reported generation contains negative values in every year 2013–2019 (113–216 plants/yr); notebook audits only 2017 | §6 |

**Counts: Critical 0, Major 2, Minor 10, Info 3. Total 15 findings.**

## 13. Phase 2 verdict

**PASS WITH QUALIFICATIONS.** The dataset is authentic, correctly identified, correctly licensed
(CC BY 4.0), and every headline count in the report reproduces exactly from disk. The Kaggle file
is the WRI v1.3.0 inventory plus 16 documented derived columns; the fallback copy is the same
inventory in its raw 36-column form. No fabricated or corrupted data was found. The qualifications
(F2-1–F2-15) are limitations to be carried forward — above all the modelled-generation basis of
the capacity factor, the long-tailed owner graph behind link prediction, the 50% missing
commissioning year, and the 969:1 class imbalance. No dataset finding alone blocks the project;
F2-2 materially conditions the Phase 3 link-prediction verdict.
