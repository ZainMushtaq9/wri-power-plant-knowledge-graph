# Phases 7+8 — Graph/Figure Audit + Internal-Consistency Audit — Project 72

**Project:** WRI Power Plant Knowledge Graph — Global Power Plant Inventory
**Date:** 9 Dec 2026 (audit run; times PKT)
**Auditor:** Phases 7+8 worker (Master Research Audit program)
**Inputs:** `~/workspace/master-research-audit/audit_logs/audit_log_72.md` (Phases 2–6),
`working/72/phase2_dataset_audit.md`, `working/72/phase3_code_audit.md`,
`working/72/phase4_novelty.md`, `working/72/phase5_6_model_validation.md` +
`phase5_6_results.json`, corrected notebook `working/72/72-corrected.ipynb` (executed copy
`working/72/rerun_corrected/72-corrected.ipynb`), staged reports
`backups/kaggle-original/72-wri-power-plant-kg/report.md` / `.docx` / `.pdf` / `.html`,
staged `results_summary.csv`, corrected `working/72/results_summary_corrected.csv`,
staged figures `backups/kaggle-original/72-wri-power-plant-kg/figures/fig01–fig13`,
re-executed figures `working/72/rerun/figures/` and `working/72/rerun_corrected/figures/`,
`working/72/fig13_learning_curve_corrected.png`.
**Method:** every figure opened and visually inspected (13/13 staged files); PNG metadata
(size/dpi/md5) compared across original / rerun / corrected-rerun copies; figure-generating
code read from `notebook_source_dump.txt` and both notebooks' stored cell outputs; report
text extracted from all four renders (python-docx, pdftotext, HTML text, `render_report.py`
read in full) and compared number-by-number against the corrected notebook outputs, the
corrected CSV, and the Phase 5 independent refit (`phase5_6_results.json`); docx embedded
images md5-checked; PDF embedded images extracted with `pdfimages` and the fig13 image
visually confirmed.
**Verdict: Phase 7 — 0 PASS / 13 NEEDS CORRECTION / 0 FAIL (no figure has a content FAIL;
fig01–fig12 need only report-level caption/dpi fixes, fig13 needs a file swap plus a model
decision). Phase 8 — 22 mismatches found, 0 internal mismatches between the four staged
renders (they are mechanically identical), 6 items confirmed consistent, 4 blocks of
missing Phase 5 content. MUST-FIX list for Phase 12: 31 items.**

## §0 — Settled facts (baseline, not re-derived)

Corrected numbers (Phase 3 corrected notebook, confirmed by the Phase 5 independent refit
with delta 0.0000 at 4 dp on every headline):

| Model / task | Test | 5-fold CV (sample std, ddof=1) | Folds |
|---|---|---|---|
| LR graph, 14-class fuel | 0.7058 | 0.7099 ± 0.0062 | 0.7006, 0.7129, 0.7127, 0.7164, 0.7070 |
| HGB tabular, 14-class fuel (**KEPT**) | 0.9316 | **0.9335 ± 0.0072** | 0.9235, 0.9359, 0.9430, 0.9302, 0.9349 |
| HGB graph, 14-class fuel (DROPPED) | 0.9259 | 0.9253 ± 0.0055 | 0.9243, 0.9284, 0.9169, 0.9316, 0.9254 |
| HGB graph, binary renewable (DROPPED) | 0.9820 | 0.9837 ± 0.0021 | 0.9856, 0.9810, 0.9825, 0.9834, 0.9859 |
| HGB **tabular**, binary renewable (NEW, Phase 5 — not in any notebook) | **0.9918** | **0.9892 ± 0.0015** | 0.9901, 0.9885, 0.9888, 0.9874, 0.9912 |
| HGB tabular, CF regression R² (DROPPED as headline) | 0.5362 (MAE 0.0694) | 0.5427 ± 0.0134 | 0.5372, 0.5256, 0.5435, 0.5624, 0.5448 |
| LP Hits@10, all edges (n=4,036) | 0.1449 | — | Hits@1 0.0461, MRR 0.0801, median rank 521 |
| LP Hits@10, evaluable (n=2,403) | **0.2434** | — | Hits@1 0.0774, MRR 0.1343, median rank 66 |
| LP Hits@10, degenerate (n=1,633) | 0.0000 | — | MRR 0.0002, median rank 5,175 |

- Graph-vs-tabular test gap is **−0.0057** (0.9259 − 0.9316), CV gap −0.0082. The −0.0067
  figure carried in Phase 3 §§6/9, Phase 4 (incl. its §5 scope sentence) and the task brief
  is an arithmetic slip (0.9326 − 0.9259 = original-graph minus corrected-graph), corrected
  by Phase 5 finding F5-9. See mismatch M22.
- Learning curve, corrected (graph model): 0.25 → train 0.9347 / test 0.8654; 0.50 →
  0.9343 / 0.8921; 1.00 → 0.9472 / 0.9259; train−test gap at full data 0.0213.
- Train accuracies: tabular 0.9430, graph 0.9472. Embedding (corrected): mean −0.034,
  std 0.825 (Phase 5 refit: −0.0337 / 0.8252).
- Random LP baseline Hits@10 = 10/9,685 = **0.00103** (not 0.001); precise ratios ~140×
  (blended 0.1449) and ~236× (evaluable 0.2434).
- Phase 4 verdict: WEAK-TO-MODERATE novelty; §6 banned-claims list (19 items) and §5 scope
  sentence are authoritative for wording (subject to the M22 −0.0057 correction).
- Phase 5 verdict: KEEP tabular HGB fuel only; graph fuel, graph binary, LR, LP "R-GCN"
  and CF regression DROPPED as headline models. Phase 6 tally: 5 PASS, 3 qualified PASS,
  0 PARTIAL, 0 FAIL; 12 findings F5-1–F5-12.
- The staged report.md / .docx / .pdf / .html still carry the contaminated staged numbers
  (graph 0.9326/0.9329, binary 0.9912, "+0.0010 graph gain", false §7 "split before any
  fitting") and must be rewritten in Phases 8/12/22.

## §1 — Phase 7: per-figure audit

### §1.1 Provenance (all figures)

- All 13 figures exist on disk in three copies: staged originals
  (`backups/kaggle-original/72-wri-power-plant-kg/figures/`), clean re-execution of the
  original notebook (`working/72/rerun/figures/`), clean re-execution of the corrected
  notebook (`working/72/rerun_corrected/figures/`).
- **fig01–fig12 are md5-identical across all three copies** (Phase 3 already established
  this; re-verified here by md5 — e.g. fig01 `407ce37db632`, fig08 `c4642b578b54` in all
  three). They are therefore produced by the corrected notebook exactly as by the
  original: the EDA cells are byte-identical between the two notebooks (Phase 3 §7), so
  no EDA figure carries any staged-model contamination.
- **fig13 differs only in the corrected run**: staged md5 `65bb5a63698a` (41,113 B) vs
  corrected md5 `52f9e976207a` (40,264 B). The standalone
  `working/72/fig13_learning_curve_corrected.png` is md5-identical to the corrected
  rerun's fig13 (`52f9e976207a`) — its provenance as the corrected notebook's output is
  established. The staged fig13 is still the file embedded in all four report renders
  (docx image13.png md5 `65bb5a63698a`; PDF fig13 visually confirmed staged — test point
  at 25% ≈ 0.889, train ≈ 0.9215; HTML references `figures/fig13_learning_curve.png`).
- All 13 figures are PNG, RGBA, **dpi 120** (119.9896 recorded), sizes 840×480
  (fig10, fig13) to 1080×600 (fig08). At the docx's 6-inch display width that is
  140–180 dpi effective — screen resolution, below the usual 300 dpi print standard.
- In-figure titles (from `notebook_source_dump.txt`, verified against the rendered
  images) match the report.md alt texts exactly for all 13 figures. No figure embeds a
  headline model number in its title or axes — **except fig13**, whose title names the
  model ("Learning curve, graph-augmented HGB") and whose plotted points are the staged
  graph-model accuracies in the staged file / corrected graph-model accuracies in the
  corrected file.
- **No figure carries a figure number, a caption, or an n annotation** in any render:
  report.md uses bare `![alt](figures/figNN.png)` embeds; a text search of report.md,
  report.docx (paragraphs + tables), report.html and report.pdf finds zero occurrences
  of "Figure N" / "Fig. N". The only n stated in-image is "4000 sampled" in the fig09
  and fig11 titles (verified: both use a seeded 4,000-plant sample, cell 15/19).
- **No per-class F1 figure exists anywhere.** `classification_report` is printed as
  stdout text only (cells 27–29 of both notebooks); no figure-generating code for F1,
  confusion matrices or per-class diagnostics exists in either notebook. This closes
  Phase 4 §7 item 5 at the data level but not at the presentation level: corrected
  per-class F1s exist in the corrected notebook's stored outputs (cells 27–29, read in
  full this phase) and in `phase5_6_results.json`, and they match each other exactly —
  but no figure or report table presents them.
- Visual inspection (13/13 staged files opened and read): **no clipped axis, label,
  legend or title in any figure**; no misleading axis (fig01's log10 x-axis is labelled
  "log10 capacity (MW)"; fig12's y-axis uses "1e7" offset notation and the report text
  explains the 2017 estimated-total jump as a coverage artefact; fig08's "Wave and
  Tidal" row is empty, which is honest — that fuel has no 2017 generation and drops out
  of modelling). Minor polish notes: fig03/fig05 y-axis labels are raw column names
  ("country_long"), fig04's is "primary_fuel"; fig10's title ("Renewable vs fossil")
  does not mention the third "Other" bar it plots; fig01's title does not say the
  x-axis is log-scaled (the axis label does).
- Report-text ↔ figure-content agreement: fig01–fig12 content matches what the report
  text says about them (Phase 2 verified every §2/§4/§5 count the figures rest on).
  fig13's content (staged file) matches the report §8 text's staged curve values — and
  that is precisely the problem: both are staged, and both must change together.

### §1.2 Per-figure verdict table

Verdict key: PASS = file correct as-is; NEEDS CORRECTION = usable but must change before
the final report; FAIL = wrong/misleading content that must be replaced. "Caption/dpi"
below = the figure-set defect F7-1/F7-2 (no figure number/caption in any render;
120 dpi screen resolution) — a report-level fix, no re-execution, no content change.

| Fig | Title (in-image) | On disk | Produced by corrected nb | Matches corrected numbers | Fig no. / caption / n | dpi | Clipped / misleading | Verdict |
|---|---|---|---|---|---|---|---|---|
| fig01 | Distribution of plant capacity | yes, md5-identical ×3 | yes (identical output) | n/a (EDA; no model numbers) | none | 120 | no; title omits "log" (axis label states it) | **NEEDS CORRECTION** — caption/dpi only |
| fig02 | Plants by primary fuel | yes, md5-identical ×3 | yes | n/a (EDA) | none | 120 | no | **NEEDS CORRECTION** — caption/dpi only |
| fig03 | Top 15 countries by plant count | yes, md5-identical ×3 | yes | n/a (EDA) | none | 120 | no; y-label is raw column name "country_long" | **NEEDS CORRECTION** — caption/dpi only |
| fig04 | Total capacity by primary fuel | yes, md5-identical ×3 | yes | n/a (EDA) | none | 120 | no; y-label is raw column name "primary_fuel" | **NEEDS CORRECTION** — caption/dpi only |
| fig05 | Top 15 countries by total capacity | yes, md5-identical ×3 | yes | n/a (EDA) | none | 120 | no; y-label "country_long" | **NEEDS CORRECTION** — caption/dpi only |
| fig06 | Commissioning year distribution | yes, md5-identical ×3 | yes | n/a (EDA) | none | 120 | no | **NEEDS CORRECTION** — caption/dpi only |
| fig07 | Capacity factor distribution 2017 | yes, md5-identical ×3 | yes | n/a (EDA) | none | 120 | no | **NEEDS CORRECTION** — caption/dpi only |
| fig08 | Capacity factor by primary fuel | yes, md5-identical ×3 | yes | n/a (EDA) | none | 120 | no; empty "Wave and Tidal" row is honest (no data) | **NEEDS CORRECTION** — caption/dpi only |
| fig09 | Plant locations (4000 sampled) | yes, md5-identical ×3 | yes | n/a (EDA) | none; n=4,000 in title | 120 | no | **NEEDS CORRECTION** — caption/dpi only |
| fig10 | Renewable vs fossil plants in modelling subset | yes, md5-identical ×3 | yes | n/a (EDA) | none | 120 | no; title omits the third "Other" bar | **NEEDS CORRECTION** — caption/dpi only |
| fig11 | Capacity vs age (4000 sampled) | yes, md5-identical ×3 | yes | n/a (EDA) | none; n=4,000 in title | 120 | no | **NEEDS CORRECTION** — caption/dpi only |
| fig12 | Reported and estimated generation totals | yes, md5-identical ×3 | yes | n/a (EDA) | none | 120 | no; estimated series correctly stops at 2017 (code: `range(2013, 2018)`); y-axis "1e7" offset is fine; text explains the 2017 jump as a coverage artefact | **NEEDS CORRECTION** — caption/dpi only |
| fig13 | Learning curve, graph-augmented HGB | yes (staged in renders; corrected file exists separately) | **only the corrected copy** (`fig13_learning_curve_corrected.png`, md5 `52f9e976207a` = corrected rerun output); the file the renders embed is the **staged** one (md5 `65bb5a63698a`) | **NO** — staged file plots staged accuracies (0.9215/0.8889, 0.9241/0.9013, 0.9459/0.9326); corrected values are 0.9347/0.8654, 0.9343/0.8921, 0.9472/0.9259 | none | 120 | no clipping; **title names the DROPPED model** (graph HGB; kept model is tabular HGB) and the corrected curve is still of the graph model (corrected nb cell 32 uses `hgb_g`) | **NEEDS CORRECTION** — swap staged→corrected file in all renders; decide graph-vs-tabular curve (Phase 12); retitle/caption; caption/dpi |

**Phase 7 counts: PASS 0, NEEDS CORRECTION 13, FAIL 0.**

Reading of the counts: no figure is factually wrong as a plot — fig01–fig12 are
byte-identical outputs of the corrected notebook and their content is verified. The
NEEDS CORRECTION verdicts are driven by (a) the missing figure numbers/captions in every
render, (b) 120 dpi screen resolution, and (c) for fig13 alone, the staged file still
being the one published in the reports plus a title that names a dropped model. No
figure needs re-computation except fig13 if Phase 12 chooses a tabular-model learning
curve (that would be a new cell-32 run), and none needs re-plotting for content.

### §1.3 Phase 7 findings (new)

| # | Severity | Finding |
|---|---|---|
| F7-1 | Minor | No figure has a number or caption in any render (report.md bare image embeds; zero "Figure N" in md/docx/pdf/html). Every figure needs "Figure N — <caption> (n=…)" added in Phase 12. Text-only fix. |
| F7-2 | Minor | All figures are 120 dpi (840–1080 px wide; 140–180 dpi effective at the docx's 6-inch width) — screen resolution, below the usual 300 dpi print standard. Re-render at dpi=300 for the final report (re-execution of figure cells). |
| F7-3 | Major | fig13 embedded in all four renders is the STAGED learning curve (md5 `65bb5a63698a`; docx image13.png identical; PDF image visually confirmed staged; HTML references `figures/fig13_learning_curve.png`). The corrected file exists (`fig13_learning_curve_corrected.png`, md5 `52f9e976207a`) but is not referenced by any report. File swap required in Phase 12. |
| F7-4 | Major | fig13 (even corrected) plots the learning curve of the graph-augmented HGB — the model Phase 5 DROPPED as a fuel classifier. The kept model (tabular HGB) has no learning curve anywhere. Phase 12 must decide: (a) add a tabular-model learning curve (needs a modified cell-32 run — re-execution), or (b) keep the graph curve explicitly captioned as the dropped model's curve. Do not publish the graph curve as "the" learning curve of the final model. |
| F7-5 | Minor | No per-class F1 figure (or table) exists in the project. Corrected per-class F1s are available on disk (corrected notebook cells 27–29 stored outputs; `phase5_6_results.json` — they agree exactly), so a figure/table can be built without re-execution. The report §8 per-class paragraph must be rewritten from the corrected values in any case (see M8). |
| F7-6 | Minor | Cosmetic axis/title polish: fig03/fig05 y-label "country_long" and fig04 y-label "primary_fuel" are raw column names; fig10 title omits the plotted "Other" category; fig01 title omits "log" (axis label states it). Fix on re-render. |

## §2 — Phase 8: internal-consistency mismatches

### §2.0 Renders vs each other — 0 mismatches

report.md, report.docx, report.pdf and report.html are **mechanically identical in text**:
`render_report.py` generates the docx/pdf/html from report.md (read in full this phase).
Verified: every key number below is present with the same value in all four renders
(checked: 0.9326, 0.9329, 0.7307, 0.9273, 0.9912, 0.9897, 0.5362, 0.5411, 0.1449, 0.0801,
"145 times", 0.0010, 0.0056, 0.9459, 0.0132, 0.9215, 0.8889, 0.9241, 0.9013, 0.9484);
the docx results table is cell-identical to the report.md §8 table and to the staged
`results_summary.csv`; all 13 docx embedded images are md5-identical to the staged
figures (incl. staged fig13); the PDF's 13 embedded images are the same 13 staged
figures (fig13 visually confirmed staged); the HTML references `figures/fig01…fig13.png`
(the staged paths). **Every mismatch in §2.1 is therefore staged-renders vs corrected
evidence, not render-vs-render.**

### §2.1 Mismatches (staged renders vs corrected notebook / corrected CSV / Phases 2–6)

Locations are given as report.md section (identical text in .docx/.pdf/.html). "Staged"
= value in all four renders; "Correct" = corrected notebook stored outputs and/or
`results_summary_corrected.csv` and/or `phase5_6_results.json` (Phase 5 refit, delta
0.0000). All four renders carry the staged value unless stated otherwise.

| # | Location | Staged (in all 4 renders) | Correct value | Source of correct value |
|---|---|---|---|---|
| M1 | §1, §8 table, §8 text | Best model = graph-augmented HGB, test **0.9326**, CV **0.9329 ± 0.0030** | Best model = **tabular HGB, test 0.9316, CV 0.9335 ± 0.0072** (CV-selected); graph HGB test **0.9259**, CV **0.9253 ± 0.0055** | Corrected nb cells 28–31, 34; corrected CSV; Phase 5 §2 |
| M2 | §1, §8, §10(c) | "the graph adds **+0.0010** test accuracy and **+0.0056** CV mean over tabular — a real but small gain" / "the graph helps a little" / §10(c) "adds almost nothing … (+0.0010 test)" | Graph is **−0.0057 test / −0.0082 CV** vs tabular (graph worse). Staged +0.0010 is leakage + noise (McNemar exact p = 0.725; net +7 of 6,680). §10(c)'s *conclusion* (KG's value is LP, not the fuel classifier) survives and is strengthened — the sign must flip. | Corrected nb; Phase 3 §6; Phase 5 §3.1–3.2 (F5-1, F5-9); Phase 4 §6 item 1 |
| M3 | §1, §8 table, §8 text | Tabular HGB CV **0.9273 ± 0.0016** (3-fold, population std ddof=0) | Tabular HGB CV **0.9335 ± 0.0072** (5-fold, sample std ddof=1) | Corrected nb cell 31; corrected CSV |
| M4 | §1, §8 table, §8 text | LR graph test **0.7307**, CV **0.7330 ± 0.0044** | LR graph test **0.7058**, CV **0.7099 ± 0.0062** | Corrected nb cells 27, 31; corrected CSV |
| M5 | §1, §8 table, §8 text | Binary renewable (graph) test **0.9912**, CV **0.9897 ± 0.0010** (3-fold) | Graph binary test **0.9820**, CV **0.9837 ± 0.0021** (5-fold). Kept binary model is the never-tried **tabular binary HGB: test 0.9918, CV 0.9892 ± 0.0015** (Phase 5, not in any notebook). | Corrected nb cell 33; corrected CSV; Phase 5 §3.7 (F5-4) |
| M6 | §1, §8 table, §8 text | CF regression CV R² **0.5411 ± 0.0073** (3-fold, ddof=0) | CF regression CV R² **0.5427 ± 0.0134** (5-fold, ddof=1). Test R² 0.5362 / MAE 0.0694 unchanged. (Also: the model is DROPPED as a headline predictor — fuel-mean baseline R² 0.6750 beats it; see §2.3.) | Corrected nb cell 33; corrected CSV; Phase 5 §3.6 (F5-3) |
| M7 | §8 text | Per-fold lists (staged): graph **[0.9283, 0.9325, 0.9353, 0.9370, 0.9316]**; LR **[0.7268, 0.7361, 0.7311, 0.7395, 0.7317]**; tabular **[0.9252, 0.9275, 0.9291]** (3-fold); binary **[0.9904, 0.9883, 0.9905]** (3-fold); regression **[0.5309, 0.5449, 0.5476]** (3-fold) | Graph **[0.9243, 0.9284, 0.9169, 0.9316, 0.9254]**; LR **[0.7006, 0.7129, 0.7127, 0.7164, 0.7070]**; tabular **[0.9235, 0.9359, 0.9430, 0.9302, 0.9349]** (5-fold); binary **[0.9856, 0.9810, 0.9825, 0.9834, 0.9859]** (5-fold); regression **[0.5372, 0.5256, 0.5435, 0.5624, 0.5448]** (5-fold) | Corrected nb cells 30, 31, 33; Phase 5 §2 |
| M8 | §8 text | Per-class F1 for "the final model" (staged graph): Solar **0.977** (P 0.967, R 0.987), Wind 0.935, Coal 0.934, Gas 0.930, Oil 0.930, Hydro 0.922, Waste 0.885, Nuclear 0.846, Geothermal 0.703, Biomass 0.328, Storage 0.211, Other 0.074, Cogeneration 0.000, Petcoke 0.000; macro F1 **0.620**, weighted **0.935** | Corrected **graph** F1: Solar 0.974, Wind 0.925, Coal 0.923, Gas 0.935, Oil 0.932, Hydro 0.917, Waste 0.897, Nuclear 0.700, Geothermal 0.704, Biomass 0.156, Storage 0.625, Other 0.038, Cogeneration 0.069, Petcoke 0.000; macro **0.628**, weighted **0.931**. Corrected **tabular (kept model)** F1: Solar 0.976, Wind 0.931, Coal 0.940, Gas 0.935, Oil 0.937, Hydro 0.917, Waste 0.919, Nuclear 0.657, Geothermal 0.761, Biomass 0.282, Storage 0.182, Other 0.057, Cogeneration 0.182, Petcoke 0.000; macro **0.620**, weighted **0.935**. (Note: the staged macro 0.620 / weighted 0.935 coincidentally equal the corrected *tabular* values — but the report attributes them to the graph model.) Largest single-class staged-vs-corrected gaps: Nuclear 0.846→0.700 (graph), Storage 0.211→0.625 (graph), Biomass 0.328→0.156 (graph). | Corrected nb cells 28–29 stored outputs (read in full this phase); `phase5_6_results.json` `per_class_f1_test` (agrees exactly). Staged values verified against original nb cell 29 outputs — they reproduce exactly, so this is contamination, not a transcription error. |
| M9 | §8 text | "Train accuracy for the final model is **0.9459** against test **0.9326**, a gap of **0.0132** — no overfitting" | Graph (corrected): train **0.9472** / test **0.9259** / gap **0.0213**. Tabular (kept): train **0.9430** / test **0.9316** / gap **0.0114**. "No material overfitting" still holds for both. | Corrected nb cells 28, 29, 32; Phase 5 §2 |
| M10 | §8 text, §10(4) | Learning curve: 0.25 → **0.9215/0.8889**, 0.50 → **0.9241/0.9013**, 1.00 → **0.9459/0.9326** ("smooth after the fix") | Corrected (graph model): 0.25 → **0.9347/0.8654**, 0.50 → **0.9343/0.8921**, 1.00 → **0.9472/0.9259**. Note the 25% test point falls to 0.8654 (was 0.8889) — the "smooth" description needs re-wording beside the new values. | Corrected nb cell 32; Phase 3 §7 |
| M11 | §1, §8, §10(b) | LP reported as blended only: Hits@10 **0.1449**, MRR **0.0801**, median rank **521**; "**145 times** the random baseline (0.001)" | Blended numbers are unchanged (0.1449 / 0.0801 / 521, n=4,036) but must be reported **with** the split: evaluable Hits@10 **0.2434**, Hits@1 0.0774, MRR **0.1343**, median rank **66** (n=2,403); degenerate Hits@10 **0.0000**, MRR 0.0002, median rank 5,175 (n=1,633, 40.5%). Random baseline is **0.00103** (10/9,685), so the ratios are **~140×** blended and **~236×** evaluable — "145×" uses the rounded 0.001 baseline. | Corrected nb cell 26; corrected CSV (7th row); Phase 3 §5; Phase 4 §6 item 7–8 |
| M12 | §7 | "The stratified 80/20 split happens before any fitting, and all imputation medians, standardisation means and standard deviations and the country-code mapping are fitted on train rows only; every cross-validation fold refits its own medians" | **FALSE for the graph pipeline** (F3-1, F3-6): original cell 25 built embeddings once from the FULL graph (test plants included) and reused them in CV; country codes were fitted on all 160 countries, not train's 157. True only of the corrected notebook (train-only / per-fold aggregates, train-only country codes, 157 codes, 3 test countries → −1). Must be rewritten, not patched. | Phase 3 §4/§6; Phase 4 §1.4 |
| M13 | §7 | "The final model is the graph-augmented HistGradientBoosting, cross-validated with 5-fold stratified CV; logistic regression also has 5-fold CV, tabular HistGradientBoosting 3-fold CV" | Final (CV-selected) model is **tabular HGB**; **5-fold CV everywhere** in the corrected notebook (stratified for classification, KFold for regression). The 5-fold/3-fold mismatch (F3-3) is fixed. | Corrected nb cells 30–34; Phase 3 §7; Phase 5 check 1 |
| M14 | Title (§0) | "First Plant–Country–Fuel–Owner Knowledge Graph over the WRI Global Power Plant Inventory" | **FALSE twice over** (Phase 4 §1.1): the graph has **no fuel nodes** (33,397 plant + 160 country + 9,685 owner nodes); Yuan et al. 2026 (PowerKG-IMS) built a power-plant KG with the same entity types a month earlier. Retitle per Phase 4 §5 (plant–country–owner; "first … over the WRI inventory" only, with the Code-tab caveat). | Phase 4 §1.1, §5; Phase 2 §9 (graph counts) |
| M15 | §3 | "Novelty claim: first plant–country–fuel–owner knowledge graph with graph-neural link prediction and capacity-factor prediction over the full WRI inventory" | **FALSE as written** (Phase 4 §1.3): no fuel nodes; method is not "graph-neural" (fixed 2-hop mean propagation, no learned weights — SGC-style); a power-plant KG predates it (Yuan 2026); CF prediction is published. Replace with the Phase 4 §5 scope sentence (subject to the M22 −0.0057 correction). | Phase 4 §1.3, §5, §6 items 3–4 |
| M16 | §3 | "the Kaggle dataset carries exactly one kernel" | **UNVERIFIED** — the starter notebook exists and is EDA-only (verified 3 ways), but the count of one was never verified: the fetched Kaggle page text contains no Code-tab listing. Live Code-tab read still open (Phase 4 §7 item 1). Until then: "the dataset's own starter notebook (18 cells, EDA only, no model) — no other notebook on this dataset was found by web search; the Code-tab count is unverified". | Phase 4 §1.3, §7 item 1 |
| M17 | §3 | "A separate LLM-enriched Kaggle copy of the same 34,936 plants exists" | **UNVERIFIED — no evidence found anywhere** (Phase 4 §1.3). No slug/URL in the report, build log or verification log. The samyakrajbayar copy's own "enriched" description refers to its 16 derived columns, not LLM enrichment. **Delete unless a citation is supplied.** | Phase 4 §1.3, §6 item 11 |
| M18 | §2, §10(e) | "WRI stopped maintaining the database at v1.3.0 (2021), so plants built after 2021 are absent" | "Stopped maintaining" **not re-verified** against a WRI source (verification log item 7, Phase 4 §1.2). Soften to: "v1.3.0 (2021) is the latest version found; plants built after 2021 are absent from it". The second half (0 commissioning years after 2021) is verified from the data. | Phase 4 §1.2, §6 item 14; Phase 2 |
| M19 | §3, §12 | Byers et al. "**(2019/2021)**" | Wrong years. Correct: **Byers et al. (2018; updated March 2021)** — original April 2018, March 2021 update for v1.3.0. No 2019 in the retrieved record. | Phase 4 §1.6, §6 item 15 |
| M20 | §6, §7, §8 table | "two-layer relational (**R-GCN-style**) propagation" / model name "**rgcn_message_passing**" | **Misnomer** (F5-6; Phase 4 §1.4): no learned parameters, no training step — it is 2-hop mean propagation plus cosine ranking. Correct label: "**two-hop mean (SGC-style) feature propagation**" (Wu et al. 2019) and "**cosine-similarity link ranking**". The CSV model name `rgcn_message_passing` is also wrong and should be renamed in the final results file. | Phase 4 §1.4; Phase 5 §3.5 (F5-6) |
| M21 | §6 | Embeddings "mean **−0.035** and standard deviation **0.832**" | Corrected embeddings: mean **−0.034**, std **0.825** (Phase 5 refit: −0.0337 / 0.8252). Shape (33,397, 15), no NaN/inf, unchanged. | Corrected nb cell 25 output; Phase 5 §2 |
| M22 | Audit record itself (Phase 4 §5 scope sentence; audit-log Phase 4 summary; Phase 3 §§6/9) | Test gap stated as **−0.0067** ("graph is −0.0067 test / −0.0082 CV vs tabular") | Correct test gap is **−0.0057** (0.9259 − 0.9316). −0.0067 is original-graph minus corrected-graph (0.9326 − 0.9259). CV gap −0.0082 is correct. **This is an internal inconsistency inside the audit record**: Phase 4's authoritative §5 scope sentence itself carries the slip that Phase 5 (F5-9) corrected. The scope sentence must be corrected to −0.0057 before Phase 12 reuses it. | Phase 5 §3.2 (F5-9); `phase5_6_results.json` `test_gap_correction` |

**Mismatch count: 22 (M1–M22).**

### §2.2 Items checked and confirmed consistent (not mismatches)

| # | Item | Evidence |
|---|---|---|
| C1 | §2 dataset identity/size/licence (34,936 × 52, 167 countries, 5,706,975.4 MW, CC BY 4.0, Kaggle slug) | Phase 2 verified from disk + on-disk metadata + 3 web sources; Phase 4 re-confirmed from the fetched Kaggle page text. All four renders agree. |
| C2 | §4/§5 EDA numbers (fuel counts, capacity by fuel/country, top-5 shares, commissioning-year stats, owner stats, generation coverage, CF2017 derivation, graph counts 43,242 nodes / 53,578 edges, subset 33,397 rows / 14 fuels / 160 countries) | Phase 2: "All report §2/§4 counts reproduce exactly". All four renders agree. |
| C3 | §8 "Logistic regression never predicts Biomass, Cogeneration or Petcoke at all" | Still true under correction: corrected LR per-class F1 0.000 for Biomass, Cogeneration and Petcoke (corrected nb cell 27 output). Keep the sentence. |
| C4 | §9 final 3 samples 3/3 correct (Nokh Solar, Citizens Agawam Solar, Candelaria Hydro); LP ranks 3392 / 1 / 37 | Unchanged by the correction (Phase 3 §7; Phase 5 check 8). All four renders agree. Caveat carried: the demo uses the graph model, not the CV-selected tabular model (F5-8) — see MUST-FIX F-29. A 3-sample demo proves nothing; keep it labelled as a demo. |
| C5 | §10(a) "The graph is a two-hop mean-propagation embedding, not a learned GNN … no learned link scorer" | VERIFIED (Phase 4 §1.5) — the most honest paragraph in the report; promote it, it contradicts §3's "graph-neural" wording. |
| C6 | §10(d)(e)(f)(g) limitations (modelled CF, frozen inventory/no retirement arm, rare fuels unpredictable, published tasks not novelty) + §10 defects (1)–(4) history | VERIFIED (Phase 4 §1.5). Keep. §10(e) carries the M18 "stopped maintaining" caveat. |

### §2.3 Missing content (not number mismatches — Phase 5 evidence absent from the report entirely)

| # | Missing disclosure | Correct values (Phase 5) | Where it must go |
|---|---|---|---|
| X1 | LP model loses to a trivial counting baseline | Country-degree baseline: evaluable Hits@10 **0.3387** vs model 0.2434; all-edges 0.2017 vs 0.1449; MRR evaluable 0.1942 vs 0.1343; median 37 vs 66 (train edges only; two independent code paths, identical ranks) | Results + limitations; LP claim reframed as a baseline comparison (F5-2) |
| X2 | CF regression loses to a one-line baseline | Fuel-mean baseline: R² **0.6750** / MAE 0.0603 vs model 0.5362 / 0.0694 (Δ −0.1388 R²) | Results + limitations (F5-3) |
| X3 | cf2017 dominance / fuel-proxy qualification | cf2017 alone predicts fuel at **0.7530** (with logcap 0.8087); dropping it collapses tabular accuracy 0.9316 → **0.7229** (CV 0.9335 → 0.7340). CF is mostly WRI-modelled generation (F2-1). Not split leakage (probe 0.0) — a central scientific-thinness limitation | Results + limitations, as a central limitation (F5-5) |
| X4 | Never-tried baselines that frame the headlines | Global-majority (Solar) 0.3193; country-majority 0.4317; binary majority 0.7030; LP random 0.0010; LP global-degree 0.0431/0.0724 | Results (baseline table) |

## §3 — MUST-FIX list for Phase 12

Each item: what is wrong, where, the correct value/wording, and whether it needs
re-execution or is a text-only fix. "Text-only" = edit report.md and re-render via
`render_report.py` (F-30). No item here requires new modelling except F-25(a)/F-29,
which need a notebook edit + clean re-execution to regenerate stored outputs.

| # | What is wrong | Where | Correct value / wording | Fix type |
|---|---|---|---|---|
| F-01 | Title is false twice over (no fuel nodes; Yuan 2026 precedes the KG idea) | Title, all 4 renders | Retitle per Phase 4 §5: plant–country–owner graph over the WRI inventory; "first" scoped to "over the WRI inventory" only, with the Code-tab caveat | Text-only |
| F-02 | Best model stated as graph HGB 0.9326 / 0.9329 ± 0.0030 | §1, §8 table + text | Best model = **tabular HGB, test 0.9316, CV 0.9335 ± 0.0072** (CV-selected); graph HGB test 0.9259, CV 0.9253 ± 0.0055 | Text-only |
| F-03 | "+0.0010 test / +0.0056 CV — a real but small gain" / "the graph helps a little" | §1, §8, §10(c) | Graph is **−0.0057 test / −0.0082 CV** vs tabular; staged gain is leakage + noise (McNemar p = 0.725). Keep §10(c)'s conclusion (KG's value is LP, not fuel classification) with the corrected sign | Text-only |
| F-04 | "The 90% target was reached" attributed to the graph model as best model | §1 | "90% reached by tabular HGB on 14-class fuel (test 0.9316); the graph-augmented model also clears 0.90 (0.9259) but is not the best model" (Phase 4 §6 item 6) | Text-only |
| F-05 | LP reported as blended 0.1449 only; "145 times random" | §1, §8, §10(b) | Report evaluable **0.2434** (n=2,403, MRR 0.1343, median 66) + degenerate **0.0000** (n=1,633, median 5,175) + blended 0.1449 together, every time; ratios **~140×** blended / **~236×** evaluable (baseline 0.00103) | Text-only |
| F-06 | Binary task scores 0.9912 | §1, §8 | Graph binary **0.9820 / 0.9837**; kept binary model is **tabular HGB 0.9918 / 0.9892 ± 0.0015** (Phase 5). Task stays "baseline only" (published — Darmanto 2026); never compare 0.9820 accuracy with Darmanto's 0.960 AUC | Text-only |
| F-07 | "WRI stopped maintaining the database at v1.3.0 (2021)" | §2, §10(e) | "v1.3.0 (2021) is the latest version found; plants built after 2021 are absent from it" (until a WRI source is supplied) | Text-only |
| F-08 | Novelty sentence: "first … with graph-neural link prediction and capacity-factor prediction" | §3 | Phase 4 §5 scope sentence, **with the test gap corrected to −0.0057** (see F-31). Method described as SGC-style, never "graph-neural"/"R-GCN" | Text-only |
| F-09 | "exactly one kernel" | §3 | Either supply the live Code-tab read (open item O-1) or use the Phase 4 wording: starter notebook verified EDA-only; "no other notebook on this dataset was found by web search; the Code-tab count is unverified" | Text-only until a live-browser read is done (O-1) |
| F-10 | "A separate LLM-enriched Kaggle copy … exists" | §3 | **Delete** unless a slug/URL citation is supplied (none found by any search) | Text-only |
| F-11 | "R-GCN-style" propagation; model name "rgcn_message_passing" | §6, §7, §8 table | "**Two-hop mean (SGC-style) feature propagation**" (Wu et al. 2019); LP is "**cosine-similarity link ranking**". Rename the model in the final results file too | Text-only (+ CSV rename) |
| F-12 | Embeddings "mean −0.035, std 0.832" | §6 | Corrected embeddings: mean **−0.034**, std **0.825** | Text-only |
| F-13 | §7 "split before any fitting … fitted on train rows only" | §7 | Rewrite for the corrected notebook: split precedes fitting **and** graph aggregates are train-only / per-fold, country codes train-only (157 codes; 3 test countries → −1); state the LP transductive scope (node features are inputs, edges are the target) | Text-only |
| F-14 | "The final model is the graph-augmented HGB … tabular HGB 3-fold CV" | §7 | Final (CV-selected) model is **tabular HGB**; **5-fold CV everywhere** (stratified for classification, KFold for regression), sample std (ddof=1) stated | Text-only |
| F-15 | §8 results table (6 staged rows) | §8 | Corrected **7-row** table from `results_summary_corrected.csv` (adds the evaluable-subset LP row, n=2,403), with the model name renamed per F-11 | Text-only |
| F-16 | §8 per-fold lists (staged; tabular/binary/regression 3-fold) | §8 | Corrected 5-fold lists from M7 | Text-only |
| F-17 | §8 per-class F1 paragraph (staged graph values) | §8 | Corrected values from M8 — lead with the **kept tabular model** (Solar 0.976 … Petcoke 0.000; macro 0.620, weighted 0.935), give the corrected graph values for comparison, keep the "rare fuels effectively unpredictable" conclusion (it is strengthened, not overturned) | Text-only (values already on disk) |
| F-18 | §8 train/test gap 0.9459/0.9326/0.0132 + learning-curve paragraph (staged) | §8 | Graph: train **0.9472** / test **0.9259** / gap **0.0213**; tabular: train **0.9430** / test **0.9316** / gap **0.0114**; curve 0.9347/0.8654, 0.9343/0.8921, 0.9472/0.9259 — re-word "smooth" beside the lower 25% test point (0.8654) | Text-only |
| F-19 | §10(4) learning-curve defect text repeats staged values | §10 | Same corrected curve values as F-18 | Text-only |
| F-20 | §10(c) "adds almost nothing … (+0.0010 test)" | §10 | "Adds **−0.0057 test / −0.0082 CV** — it subtracts a small amount"; keep the conclusion (KG's value is LP, not the fuel classifier) | Text-only |
| F-21 | Byers et al. "(2019/2021)" | §3, §12 | **Byers et al. (2018; updated March 2021)** | Text-only |
| F-22 | "There are 0 duplicate full rows" (unqualified) | §4 | "No exact duplicate rows; **7 near-duplicate pairs unexamined**" (Phase 4 §6 item 13; Phase 2 F2-7) | Text-only |
| F-23 | Phase 5 baselines absent from the report | §8, §10 | Add the baseline disclosures X1–X4 (§2.3): country-degree LP baseline beats the LP model; fuel-mean baseline beats CF regression; tabular binary 0.9918; cf2017 dominance + global/country-majority baselines | Text-only (numbers already computed) |
| F-24 | cf2017 fuel-proxy qualification absent | §8, §10 | Add as a **central limitation**: the 0.93 fuel headline is largely a CF→fuel mapping (cf2017 alone 0.7530; without it 0.7229), and CF is mostly WRI-modelled generation (F2-1). Not split leakage (probe 0.0) | Text-only |
| F-25 | fig13 embedded in all renders is the staged curve of the dropped model | §8 figure + all renders | (a) Swap the embedded file to `fig13_learning_curve_corrected.png` (file swap, text-only); (b) **decide**: add a tabular-model learning curve (needs a modified cell-32 run — re-execution) or keep the graph curve explicitly captioned as the dropped model's curve. Do not publish it as the final model's curve | (a) text-only; (b) re-execution if a tabular curve is added |
| F-26 | No figure numbers or captions anywhere | All 13 figures, all renders | Add "**Figure N — <caption> (n=…)**" for every figure in report.md and re-render; n stated for fig09/fig11 (4,000 sampled) and fig13 (n train 26,717 / n test 6,680) | Text-only |
| F-27 | All figures 120 dpi (screen resolution) | All 13 figures | Re-render figures at **dpi=300** for the final report | Re-execution (figure cells) |
| F-28 | No per-class F1 figure/table | §8 | Add a per-class F1 table (or figure) for the kept tabular model + graph comparison, from the corrected values in M8 | Plotting only (values on disk; no model re-execution) |
| F-29 | Corrected notebook cells 34–35 still anchor the 90% check, the "final model" print and the demo to the graph model (F5-8) | `72-corrected.ipynb` cells 34–35 | Re-anchor the 90% check, the "final model" print and the §9 demo to the **CV-selected tabular model** (test 0.9316); re-execute cleanly to regenerate stored outputs | Notebook edit + re-execution |
| F-30 | report.md/.docx/.pdf/.html all carry staged numbers and the false §7 claim | All 4 renders | After the text rewrite, re-render all four from the corrected report.md via `render_report.py` and verify the renders match the corrected numbers (repeat this phase's §2.0 checks) | Re-render step |
| F-31 | Phase 4 §5 scope sentence (and audit-log Phase 4 summary) states the test gap as −0.0067 | Audit record (Phase 4 §5; audit_log_72.md Phase 4 section) | Correct to **−0.0057** before Phase 12 reuses the scope sentence. (This phase's §0 already uses −0.0057.) | Audit-record correction (this log's Phase 7+8 entry records it; Phase 4's own file is not edited — the correction is carried here) |

**MUST-FIX count: 31 (F-01–F-31).** Of these, 26 are text-only, 2 need a notebook edit +
re-execution (F-25(b) if a tabular curve is added; F-29), 1 needs figure-cell re-execution
(F-27), 1 is plotting-only from values on disk (F-28), and 1 is a re-render step (F-30).
No new modelling is required for any item.

## §4 — Open items carried forward

| # | Item | Status / next step |
|---|---|---|
| O-1 | **Kaggle Code-tab live-browser read** (Phase 4 §7 item 1; highest-priority verification gap). Decides whether "exactly one kernel" / "first modelled work on this Kaggle copy" survives. | Needs a live browser (subagent has none). Read https://www.kaggle.com/datasets/samyakrajbayar/global-power-plant-inventory/code (or the Kaggle API kernel list), record every notebook on the dataset, check whether this project's notebook was ever published there. Until then, F-09 wording applies. |
| O-2 | "LLM-enriched Kaggle copy" — deletion recommended (F-10) | Open until Phase 12 acts (delete or cite). |
| O-3 | "WRI stopped maintaining at v1.3.0" source | Open until a WRI source is supplied; F-07 softening applies meanwhile. |
| O-4 | Learned-graph baseline (real R-GCN/DistMult, or TabGNN-style) | Phase 4 §7 item 7 / Phase 5. Not run. Until it exists, every novelty sentence must say "this (fixed mean) propagation does not help", never "graph methods do not help". Future work, not a Phase 12 text fix. |
| O-5 | Corrected notebook cells 34–35 anchoring (F5-8) | Open until F-29 is done (notebook edit + re-execution). |
| O-6 | fig13 model decision (F7-4 / F-25(b)) | Open until Phase 12 decides graph-caption vs new tabular curve. |
| O-7 | lr=0.05 diagnostic (test 0.9484 on 25% of training data, report §10(h)) | Never recomputed by any phase; correctly labelled "diagnostic-only observation, not a claimed result". Keep that label; never promote to a result. Recompute or drop in Phase 12 if the final report keeps it. |
| O-8 | Habib & Kumar 2022 full text; Geoinformatics-guided KGML (arXiv:2502.01039) authors/venue | Optional; verify before citing beyond what Phase 4 established (Phase 4 §7 items 6, 9; §6 item 19). |
| O-9 | Grouped-split generalisation untested (F5-10) | 1,136 owners straddle the random stratified split; geographic/owner-grouped generalisation untested. Recommended for Phase 10. |
| O-10 | Phase 4 §5 scope sentence −0.0067 slip (M22 / F-31) | Corrected to −0.0057 in this phase's §0 and in the MUST-FIX list; the Phase 4 file itself is not edited (originals never modified) — the correction is carried in this document and the audit-log entry. |

---

*End of Phases 7+8 report. No notebook re-execution was required for these phases: every
figure's provenance was established from files on disk (md5 + stored notebook outputs),
and every number was traced to the corrected notebook's stored outputs, the corrected CSV,
or the Phase 5 independent refit. No original file was modified.*
