# Phase 12 verification log — Project 72 (WRI Power Plant Knowledge Graph)

Date: 9 Dec 2026. Worker: Phase 12 (final notebook + corrected report). Parent: orchestrator.
Working directory: `~/workspace/master-research-audit/working/72/`. Final artefacts in `final/`.

## 1. Notebook format check (tokenize + AST, docstrings counted as comments)

| File | Cells | Markdown | Code | Comments | Docstrings | Exec counts | Error outputs | Inline PNGs | md5 |
|---|---|---|---|---|---|---|---|---|---|
| `final/72-final.ipynb` (unexecuted source) | 38 | 0 | 38 | 0 | 0 | — (unexecuted) | 0 | 0 | `9981e24008de10c7b7c84a93f84f4649` |
| `final/72-final-executed.ipynb` | 38 | 0 | 38 | 0 | 0 | 1–38 sequential | 0 | 15 | `9794bbdefc280563b151141b71b2ab10` |

Source notebook `72-corrected.ipynb` md5 `7be715a8a237764e8e12dbe547ac4ac8` — matches the recorded value.
Build script: `build_final.py`. Patches vs the corrected notebook: F-27 (all 13 `dpi=120` → `dpi=300`);
F7-6 polish (fig01 title "(log10 scale)"; fig03/fig05 y-label "country"; fig04 y-label "primary fuel";
fig10 title "Renewable vs fossil vs other plants in modelling subset"); F-25(b) (cell 32 computes BOTH
learning curves — fig13 = tabular HGB curve, kept model; graph curve saved as `fig13b_learning_curve_graph_dropped.png`,
dropped model; tabular train/test gap printed beside the graph gap); F-29 (cells 34–35 re-anchored to
CV-selected tabular model `acc_tab`/`hgb_tab`; 90% check, "final model: tabular HGB" print, demo); new cell 36
(inventory-only benchmark); new cell 37 (per-class F1 figure `fig14_per_class_f1.png`).

## 2. Execution record

| Attempt | Outcome | Detail |
|---|---|---|
| 1 | FAILED | Cell 5 (fig01) `FileNotFoundError: 'figures/fig01_capacity_hist.png'` — `final/run/figures/` did not exist; matplotlib `savefig` does not create directories. Recorded, not hidden. Fix: runner now `makedirs` the figures dir. Re-ran from scratch (fresh copy of the unexecuted notebook). |
| 2 | SUCCEEDED | EXIT 0, 90.8 s (1.51 min), execution counts 1–38 sequential, 0 error outputs. One pre-existing scikit-learn `UndefinedMetricWarning` in cell 27's classification-report stderr (a class with no predicted samples) — not an error, same as the corrected notebook. |

Runner: `run_final.py` (nbclient, kernel python3, per-cell timeout 7200 s, checkpoint write to
`final/run/72-final.ipynb`, cwd `final/run/` with `data/` symlinked to the original data dir;
log `phase12_run_final_log.txt`). Environment: Python 3.12.3, pandas 3.1.1, NumPy 2.5.5,
scikit-learn 1.9.1, SciPy 1.18.1, torch 2.15.0+cpu, nbclient 0.11.0.

## 3. Headline reproduction table (final run vs corrected run vs Phase 5 refit)

All values at 4 dp; delta = final − corrected. Every headline number reproduces exactly (delta 0.0000).

| Quantity | Final | Corrected | Phase 5 refit | Delta |
|---|---|---|---|---|
| Tabular HGB test / CV mean ± std | 0.9316 / 0.9335 ± 0.0072 | 0.9316 / 0.9335 ± 0.0072 | 0.9316 / 0.9335 ± 0.0072 | 0.0000 |
| Tabular CV folds | 0.9235, 0.9359, 0.9430, 0.9302, 0.9349 | same | same | 0.0000 |
| Graph HGB test / CV mean ± std | 0.9259 / 0.9253 ± 0.0055 | 0.9259 / 0.9253 ± 0.0055 | 0.9259 / 0.9253 ± 0.0055 | 0.0000 |
| Graph CV folds | 0.9243, 0.9284, 0.9169, 0.9316, 0.9254 | same | same | 0.0000 |
| LR graph test / CV | 0.7058 / 0.7099 | 0.7058 / 0.7099 | 0.7058 / 0.7099 | 0.0000 |
| Binary graph test / CV | 0.9820 / 0.9837 ± 0.0021 | 0.9820 / 0.9837 ± 0.0021 | 0.9820 / 0.9837 ± 0.0021 | 0.0000 |
| CF R² test / CV | 0.5362 / 0.5427 ± 0.0134 | 0.5362 / 0.5427 ± 0.0134 | 0.5362 / 0.5427 ± 0.0134 | 0.0000 |
| LP Hits@10 all / evaluable / degenerate | 0.1449 / 0.2434 / 0.0000 | 0.1449 / 0.2434 / 0.0000 | 0.1449 / 0.2434 / 0.0000 | 0.0000 |
| LP MRR all / evaluable; medians 521 / 66 / 5175; n 4036 / 2403 / 1633 | exact | exact | exact | 0.0000 |
| Embedding mean / std; shape (33,397, 15); no NaN/inf | −0.034 / 0.825 | −0.034 / 0.825 | −0.0337 / 0.8252 (refit) | 0.0000 |
| Cell 34 `results_summary_corrected.csv` | byte-identical to `working/72/results_summary_corrected.csv` (7 rows) | — | — | 0 bytes differ |
| Cell 32 graph curve (train/test) | 0.25→0.9347/0.8654, 0.5→0.9343/0.8921, 1.0→0.9472/0.9259 | same | same | 0.0000 |
| Cell 32 NEW tabular curve (train/test) | 0.25→0.9305/0.8966, 0.5→0.9392/0.9235, 1.0→0.9430/0.9316 | — (new) | — | — |
| Train/test gaps tabular / graph | 0.0114 / 0.0213 | — | — | — |
| Cell 35 demo (tabular model) | 3/3 (Nokh Solar, Citizens Agawam Solar, Candelaria Hydro); LP ranks 3392/1/37 | — (re-anchored) | — | — |
| Cell 36 inventory-only tabular test / CV | 0.7229 / 0.7340 ± 0.0058, folds 0.7317, 0.7356, 0.7425, 0.7266, 0.7336 | — (new cell) | Phase 9: 0.7229 / 0.7340 ± 0.0055 | test 0.0000; CV std differs 0.0003 (HGB refit jitter, R-5; means identical to 4 dp). Report uses the final notebook's own ±0.0058 and notes the Phase 9 ±0.0055. |
| Cell 37 per-class F1 (macro 0.6196 / 0.6283; weighted 0.9347 / 0.9310) | exact vs Phase 5/9 JSON | — (new cell) | exact | 0.0000 |

## 4. S1 grouped-split results (Phase 11 SHOULD-FIX S1 — DONE)

Script: `phase12_s1_grouped.py`; results `final/phase12_s1_grouped.json`; log
`phase12_s1_grouped_log.txt` (26.0 s). Same tabular HGB pipeline as the final notebook
(logcap, age, cf2017, latitude, longitude + train-only country_code; HGB random_state=42,
max_iter=150); GroupShuffleSplit test_size=0.2 random_state=42; CV 5-fold GroupKFold, sample std (ddof=1).
Random-split reference: test 0.9316, CV 0.9335 ± 0.0072 (n train 26,717 / test 6,680).

| Arm | Test acc | Delta vs 0.9316 | CV mean ± std | CV folds | Train/test n | Composition |
|---|---|---|---|---|---|---|
| (a) Country-grouped | 0.4198 | −0.5118 | 0.5477 ± 0.0832 | 0.5109, 0.5171, 0.6650, 0.5949, 0.4506 | 29,621 / 3,776 | 128 train countries, 32 test countries, 0 shared; all 32 test countries unseen → every test plant maps to country_code −1; test majority Hydro 0.3819 (Solar only 10.38%); 4 fuels absent from test (Biomass, Cogeneration, Petcoke, Storage); 9 owners straddle (owners not grouped in this arm) |
| (b) Owner-grouped | 0.9213 | −0.0103 | 0.9243 ± 0.0126 | 0.9099, 0.9370, 0.9124, 0.9349, 0.9274 | 26,559 / 6,838 | 0 shared owners; missing-owner plants (13,216 in subset, 39.57%) each given their own singleton group so they split at random while every real owner is wholly in train or wholly in test; 5 test countries unseen; Petcoke absent from test |

Caveats recorded in the report (§7): the country arm achieved 88.7/11.3, not 80/20, because whole
countries cannot be split to hit 20% by rows (the United States alone is 29% of plants); the singleton
design for missing-owner plants is stated explicitly with its rationale (a single shared MISSING group
would put all 13,216 ownerless plants on one side and destroy the ratio).
Verdict: generalisation beyond the random split does NOT hold at the random-split level for geography
(country-grouped 0.4198, barely above the test set's own majority 0.3819), but holds nearly for unseen
owners (0.9213). The 0.9316 headline is a within-distribution number.

## 5. Figure dpi check (PIL, per figure)

All 15 figures in `final/figures/` at 300 dpi (PIL reports 299.9994, matplotlib's 300). Injection script
`inject_final_figures.py` (71 pattern; matches figure filename in cell source; handles multi-figure cell 32)
injected 15 inline PNGs into `final/72-final-executed.ipynb` (verified: 15 inline PNGs, 0 errors).
Figure 13 = tabular HGB learning curve (kept model); Figure 13b = graph curve (dropped model);
Figure 14 = new per-class F1 figure (tabular + graph, test n per class). Fig13 and fig14 were visually
checked (clean, no clipped labels). fig01–fig12 re-rendered at 300 dpi from the final notebook.

| Figure | Size (px) | dpi |
|---|---|---|
| fig01_capacity_hist.png | 2400×1200 | 300 |
| fig02_fuel_counts.png | 2700×1200 | 300 |
| fig03_country_counts.png | 2700×1200 | 300 |
| fig04_capacity_by_fuel.png | 2700×1200 | 300 |
| fig05_capacity_by_country.png | 2700×1200 | 300 |
| fig06_commissioning_year.png | 2400×1200 | 300 |
| fig07_cf_hist.png | 2400×1200 | 300 |
| fig08_cf_by_fuel.png | 2700×1500 | 300 |
| fig09_locations.png | 2700×1200 | 300 |
| fig10_renewable_split.png | 2100×1200 | 300 |
| fig11_capacity_vs_age.png | 2400×1200 | 300 |
| fig12_generation_trend.png | 2400×1200 | 300 |
| fig13_learning_curve.png | 2100×1200 | 300 |
| fig13b_learning_curve_graph_dropped.png | 2100×1200 | 300 |
| fig14_per_class_f1.png | 2700×1800 | 300 |

## 6. REPORT checks (`final/REPORT-corrected.md`, 133 lines)

- Placeholder sweep: TODO 0, FIXME 0, "placeholder" 0.
- Banned-claim sweep (Phase 4 §6): hits found and context-checked — all are negations, deletion
  records, or verbatim reference titles, NOT claims: "graph neural network" ×3 (§6 "not a learned graph
  neural network"; §3 "no learned graph neural network was trained that helps"; reference 18's verbatim
  PowerGraph title); "LLM-enriched" ×1 (§10(9) deletion record); "stopped maintaining" ×2 (§2 and §10(9)
  deletion records); "generalises" ×2 (the scoped S1 conclusion "generalises to unseen owners, not to
  unseen countries", stated with the delta and the negative arm in the same sentence); "0.9912" ×1 (a CV
  fold of the tabular binary, correctly labelled tabular). No hits for: "145", "R-GCN-style",
  "exactly one kernel", "first plant–country–fuel–owner", "-0.0067"/"0.0067", "validated", "operational".
  The "~140× / ~236×" LP ratios are computed (0.1449/0.00103 = 140.7; 0.2434/0.00103 = 236.3), not the
  staged "145×".
- Number cross-check vs `final/results_summary.csv`: all 7 test values and all 5 non-empty CV means appear
  in the report (0.7058/0.7099, 0.9316/0.9335, 0.9259/0.9253, 0.9820/0.9837, 0.5362/0.5427, 0.1449, 0.2434).
- References: 23 entries, copied verbatim from Phase 4 §8 (authors, titles, years, venues, DOIs/URLs);
  Byers dated 2018 original / March 2021 update. No reference outside the approved set is cited.
- "NOT SUBMITTED" stated at the top; target Frontiers in Energy Research (Smart Grids), fallback
  Journal of Applied Science and Engineering (Tamkang), stretch NeurIPS 2024 Datasets & Benchmarks
  (only after S1, S2, S3), second fallback Energies; licence CC BY 4.0.
- Number-tracing spot checks done in this phase: owners straddling train/test = 1,136 (recomputed from
  the same split); train countries 157, test-only countries LBR/SLE/TGO (4 plants); max fuel-share diff
  0.011 pp; §5 per-fuel capacity-factor means/counts recomputed exactly (Biomass 0.461 n=156 confirmed —
  most Biomass plants lack 2017 generation data).

## 7. `final/results_summary.csv`

Copied from the run's `results_summary_corrected.csv` with one added `provenance` column:
"Phase 12 final run (final/72-final.ipynb, executed 9 Dec 2026; values identical to the corrected run)".
Verified programmatically: 7 rows; every non-provenance value identical to
`working/72/results_summary_corrected.csv` (byte-identical before the provenance column was added).

## 8. Originals md5 re-verification

Re-run from `~/workspace/kaggle-original/72-wri-power-plant-kg/` with `md5sum -c`:
- `pre_run_md5.txt`: 27 files, 27 OK, 0 FAILED.
- `post_run_md5.txt`: 28 files, 28 OK, 0 FAILED.
Originals untouched.

## 9. MUST-FIX / SHOULD-FIX accounting (Phase 11 plan: 13 MUST / 9 SHOULD / 6 NICE / 6 CANNOT)

MUST-FIX (13): DONE 12, DONE-with-documented-exception 1.
- M1 retitle + novelty sentence — DONE (report title + §3 scope sentence, −0.0057).
- M2 corrected numbers, gap sign flip, scoped 90% — DONE (§1, §8).
- M3 LP split + country-degree baseline every time — DONE (§1, §8).
- M4 binary (tabular 0.9918) + CF dropped as headline with fuel-mean — DONE (§1, §8).
- M5 cf2017 proxy as central limitation, both fuel numbers — DONE (§1, §7, §8, §10).
- M6 §7 methodology rewrite — DONE.
- M7 per-class F1 led by tabular + macro-F1 0.6196 + rare-fuel limitation — DONE (§1, §8, fig14).
- M8 SGC-style rename — DONE in the report (never "R-GCN-style"/"graph-neural" as a description of the
  method), with a DOCUMENTED EXCEPTION: the results-CSV model identifier `rgcn_message_passing` is KEPT
  unchanged in the notebook and in `final/results_summary.csv`, because the Phase 12 CSV rule requires
  numeric values identical to the corrected run with only a provenance column added. The SGC-style rename
  is applied in REPORT-corrected.md (Table 1 states the identifier and its true meaning: cosine-similarity
  link ranking on two-hop mean-propagation embeddings, not a trained R-GCN).
- M9 delete/soften unverified claims + rebuild §12 from the 23 — DONE (§12 verbatim from Phase 4 §8;
  deletion records §2/§10(9)).
- M10 7-row table + per-fold lists + train/test gap + learning curve — DONE (§8 Table 1, §1).
- M11 figures (fig13 decision, captions, 300 dpi, per-class F1 figure) — DONE (§5 above; report figure list).
- M12 re-anchor cells 34–35 + re-render reports — DONE.
- M13 borderline significance + seed-2026 flip, retire "worse at every seed" — DONE (§1, §8).

SHOULD-FIX (9): DONE 1, PARTIAL 2, NOT DONE 6.
- S1 grouped-split generalisation — DONE (§4 above).
- S2 tuned R-GCN/TabGNN — NOT DONE (future work). Reason: a tuned learned-graph attempt needs a full
  hyperparameter/training programme beyond this phase's scope; the untuned R-GCN baseline (0.7045) is
  reported and the report discloses that no learned graph model was trained that helps.
- S3 DistMult LP scorer — NOT DONE (future work). Reason: same scope bound; the cosine ranker plus the
  country-degree and global-degree counting baselines are reported instead.
- S4 Kaggle Code-tab live check — NOT DONE, PENDING FOR PARENT. Reason: needs a live browser; this
  subagent has none. Recorded in the report (§3, §10(i)); no kernel count is claimed anywhere.
- S5 repeated-split headline (10 seeds) — PARTIAL. 6 seeds total reported (seed 42 + 5 new: 1, 7, 123,
  2025, 2026; tabular mean 0.9353 ± 0.0031, graph 0.9277 ± 0.0050, gap mean −0.0076 ± 0.0050,
  range −0.0121 to +0.0009, 5/6 negative). A 10-seed headline was not computed; the 5-seed set already
  settles the sign question.
- S6 paired multiplicity-aware comparison (Holm) — NOT DONE. Reason: not computed in this phase; the
  primary comparison's McNemar p = 0.053 is reported without multiplicity adjustment and the report does
  not claim p < 0.05 significance for it.
- S7 leave-one-region-out — NOT DONE. Reason: not run; S1's country-grouped arm answers the
  geographic-generalisation question more directly (whole countries held out).
- S8 per-class F1 with bootstrap CIs — PARTIAL. Per-class F1s with n reported (fig14 + §8); bootstrap
  CIs per class NOT computed. The n per class is given so readers can see which F1s are stable.
- S9 hop/feature ablation — NOT DONE (future work). Reason: not run in this phase; the inventory-only
  ablation (cf2017 removal, −0.2087 test) and cf2017-alone (0.7530) are reported instead.

NICE-TO-HAVE (6): N1 near-dup/mojibake measured and reported (+0.0034 / −0.0066, within refit noise);
N2 missing-year-only model +0.0123 reported; N3 lr=0.05 diagnostic DROPPED — never run by any phase and
its exact procedure is not fully specified, so it is reported here as dropped, not as a result;
N4 Habib cited abstract-only as in Phase 4; KGML not cited (excluded set); N5 WRI-maintenance claim
deleted, not sourced; N6 second-inventory validation NOT DONE (single inventory).
CANNOT-FIX (6, X1–X6): carried as limitations in report §10(a)–(j) — frozen 2021 snapshot; 40.5% LP
edges unrankable; rare fuels unlearnable; cf2017 mostly modelled; single inventory/single primary split;
no learned-graph model beats tabular.

## 10. Deviations and decisions recorded

1. M8 CSV identifier exception (see §9): `rgcn_message_passing` kept in notebook + CSV; rename applied
   in the report only. Stated here, in the report (§8 Table 1 note), and in the parent report-back.
2. N3 lr=0.05 diagnostic dropped (see §9): never recomputed by any phase; no "diagnostic-only" claim made.
3. Inventory-only CV std: final notebook ±0.0058 vs Phase 9's ±0.0055 (HGB refit jitter); report uses the
   final notebook's own value and notes the difference.
4. S1 country arm achieved 88.7/11.3, not 80/20 (group sizes prevent it); actual n's stated everywhere.
5. Fig13 decision: fig13 is the NEW tabular learning curve (kept model); the graph curve is fig13b
   (dropped model), not deleted, so both curves remain auditable.
