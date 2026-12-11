# Phase 3 — Notebook Code Audit (line-by-line + clean-kernel re-execution) — Project 72

**Project:** WRI Power Plant Knowledge Graph — Global Power Plant Inventory
**Date:** 9 Dec 2026 (audit run; times PKT)
**Auditor:** Phases 2+3 worker (Master Research Audit program)
**Original notebook (read-only):** `~/workspace/kaggle-original/72-wri-power-plant-kg/72-wri-power-plant-kg-original.ipynb`
(36 code cells, 0 md / 0 comments / 0 docstrings — verified programmatically with
`tokenize` + `ast`)
**Corrected notebook:** `~/workspace/master-research-audit/working/72/72-corrected.ipynb`
(36 code cells, 0 md / 0 comments / 0 docstrings — verified the same way)
**Verdict: NEEDS CORRECTION — corrected notebook supplied and verified**

The original notebook executes cleanly and every headline number reproduces exactly, so this is
not a "does not run" failure. It is a **methodology failure**: the headline result — graph features
adding +0.0010 test accuracy over tabular — is an artefact of transductive leakage plus noise.
Once the leakage is removed (corrected notebook, same data, same split seed, same models), the
graph-augmented model scores **0.9259 test / 0.9253 CV, below tabular 0.9316 test / 0.9335 CV**,
and the +0.0010 gain is not significant (McNemar exact p = 0.725). The 90% target is still reached
(0.9259 ≥ 0.90), but the honest best model is tabular HGB, selected by CV. The link-prediction
headline (Hits@10 0.1449) also mixes two populations: on the 59.5% of held-out edges whose owner
is actually rankable it is 0.2434; on the other 40.5% it is exactly 0.0000 by construction.

## 1. Re-execution summary (original notebook)

| Item | Result |
|---|---|
| Method | `nbclient`, `~/workspace/venv_nb/bin/python` (Python 3.12.3, pandas 3.1.1, numpy 2.5.5, scikit-learn 1.9.1, matplotlib 3.11.2, scipy 1.18.1 — identical to report §11), clean kernel, sequential, cwd = `working/72/rerun/` with `data/` symlinked to the read-only originals, so no original file could be written |
| Runtime | **82.0 s (1.37 min)** — build log's ~13 min was machine load, not compute |
| Execution | **36/36 cells, execution counts 1–36 in order, 0 error outputs** |
| `results_summary.csv` | **Byte-identical** to the staged file (diff empty) |
| Figures | **13/13 md5-identical** to staged `figures/fig01–fig13` |
| Stored-output comparison | All numeric stdout identical. Diffs are only: (a) fit/message-passing seconds (e.g. LR 24.0 s → 5.2 s, tabular HGB 14.2 s → 0.9 s — machine load); (b) `/tmp/ipykernel_<pid>/` paths in the two warnings; (c) stderr/stdout interleave order in cells 2, 14, 27; (d) the rerun has **no inline `image/png` outputs** (see §2) |
| Warnings reproduced | Pandas4Warning (cell 2, `select_dtypes`), MatplotlibDeprecationWarning (cell 14, boxplot `vert`), UndefinedMetricWarning ×3 (cell 27, LR classification report) — same 3 stderr outputs as stored |
| Originals after run | md5 pre/post identical — **no original file modified** (`pre_run_md5.txt` vs `post_run_md5.txt`, diff empty) |

### Stored-output anomaly (Info, not a numeric failure)

The stored notebook carries 13 inline `image/png` `display_data` outputs (one per figure cell),
each byte-identical to its `figures/*.png` file (verified by base64-decode + md5, 13/13 match).
The clean nbclient re-execution produces **no** inline images: cell 0 sets the Agg backend and
each figure is `savefig`'d then `plt.close`'d, which emits no display output under nbclient.
The stored images therefore come from the original execution environment (interactive Jupyter,
where the inline backend displayed the figures), not from anything the code does under a clean
nbclient run. Numbers and figure *files* reproduce byte-identically, so this is a display-output
artifact only — but it means "13 embedded images" is not a property a clean re-execution
reproduces. The corrected notebook has the same property (0 embedded images, files identical
except fig13).

## 2. Headline reproduction table (original notebook, clean re-execution)

| # | Headline (report / `results_summary.csv`) | Re-executed | Delta | Verdict |
|---|---|---|---|---|
| 1 | Graph HGB 14-class test accuracy **0.9326** | 0.9326 | 0 | REPRODUCED |
| 2 | Graph HGB 5-fold CV **0.9329 ± 0.0030** (folds 0.9283/0.9325/0.9353/0.9370/0.9316) | 0.9329 ± 0.0030, same folds | 0 | REPRODUCED |
| 3 | Tabular HGB test **0.9316** | 0.9316 | 0 | REPRODUCED |
| 4 | Tabular HGB 3-fold CV 0.9273 ± 0.0016 (folds 0.9252/0.9275/0.9291) | 0.9273 ± 0.0016, same folds | 0 | REPRODUCED |
| 5 | LR graph test 0.7307, CV 0.7330 ± 0.0044 | 0.7307 / 0.7330 ± 0.0044 | 0 | REPRODUCED |
| 6 | Renewable binary test **0.9912**, CV 0.9897 ± 0.0010 | 0.9912 / 0.9897 ± 0.0010 | 0 | REPRODUCED |
| 7 | Capacity-factor R² **0.5362**, MAE 0.0694, CV 0.5411 ± 0.0073 | 0.5362 / 0.0694 / 0.5411 ± 0.0073 | 0 | REPRODUCED |
| 8 | Link prediction Hits@10 **0.1449**, MRR 0.0801, median rank 521/9,685, Hits@1 0.0461 | 0.1449 / 0.0801 / 521 / 0.0461 | 0 | REPRODUCED |
| 9 | Graph nodes 43,242 (33,397 + 160 + 9,685); edges 53,578 (33,397 + 20,181) | 43,242 / 53,578 | 0 | REPRODUCED |
| 10 | Embedding (33,397, 15), mean −0.035, std 0.832, no NaN/inf | (33,397, 15), −0.035, 0.832, no NaN/inf | 0 | REPRODUCED |
| 11 | Train 26,717 / test 6,680; train acc 0.9459; gap 0.0132 | 26,717 / 6,680 / 0.9459 / 0.0132 | 0 | REPRODUCED |
| 12 | Learning curve 0.25→0.9215/0.8889, 0.50→0.9241/0.9013, 1.00→0.9459/0.9326 | identical | 0 | REPRODUCED |
| 13 | Final 3 samples 3/3 correct (Nokh Solar, Citizens Agawam Solar, Candelaria Hydro); LP ranks 3392 / 1 / 37 | identical | 0 | REPRODUCED |
| 14 | 90% target reached (0.9326 ≥ 0.90) | True | 0 | REPRODUCED |

**Every headline number reproduces exactly.** The notebook is deterministic given seed 42
(HGB `random_state=42`, `train_test_split` seed 42, sampling seed 42). The audit failures below
are therefore methodological, not computational.

## 3. Line-by-line cell audit (all 36 cells read; source dump: `notebook_source_dump.txt`)

| Cell | What it does | Problem | Severity |
|---|---|---|---|
| 0 | Imports, thread caps, `RANDOM_STATE=42` | None. `matplotlib.use("Agg")` before pyplot import is correct. | — |
| 1 | Loads `data/power_plants.csv`, prints shape/bytes/head | Correct path (Kaggle file, not fallback — verified in Phase 2). | — |
| 2 | dtypes, memory, numeric/object columns | **F3-7 (Minor):** `select_dtypes(include=[object])` triggers Pandas4Warning (pandas 3 includes `str` dtype). Cosmetic only. | Minor |
| 3 | Missingness table | Correct; reproduces 20 zero-missing / 32 any-missing. | — |
| 4 | Duplicates, uniques | **F3-8 (Minor):** checks exact duplicates + `gppd_idnr` only; 7 same-name/country/capacity near-duplicate pairs (Phase 2 F2-7) never examined. Claim "no duplicates" is exact-only. | Minor |
| 5–9 | Capacity/fuel/country EDA + fig01–05 | Correct; all numbers reproduce (Phase 2). | — |
| 10 | Commissioning-year EDA + fig06 | Correct; 6 plants fractionally >2020 is a float artefact, correctly described. | — |
| 11 | Owner EDA | Correct. | — |
| 12 | Generation coverage | Correct. | — |
| 13 | Derives `cf2017`, clips [0,1], fig07 | Correct formula. Note: `cf2017` is built from estimated (modelled) generation — Phase 2 F2-1. | — |
| 14 | CF by fuel + fig08 | **F3-7 (Minor):** boxplot `vert=False` triggers MatplotlibDeprecationWarning (deprecated in 3.11, removed in 3.13). Cosmetic only. | Minor |
| 15 | Coordinates + fig09 | Correct; 4,000-plant sample is seeded. | — |
| 16 | Noise audit | Correct counts (raw CF >1: 21, <0: 29, >2: 18; reported 2017 negatives 160). Incomplete in one place: supplied `mean_capacity_factor_pct` negatives (184, min −579.59%) not counted (Phase 2 F2-9). | Minor |
| 17 | Cleaning rules, modelling subset 33,397 | Correct. Rule 1 affects 50 plants (21+29). Wave and Tidal lost. | — |
| 18 | Renewable mapping + fig10 | Correct; mapping agrees 100% with Kaggle flag (verified Phase 2). **Note:** overwrites the Kaggle `is_renewable` column in `model` with the mapping — harmless here since they agree, but silently replaces a source column. | Info |
| 19 | Age + fig11 | Correct. `age = 2021 - commissioning_year` (snapshot year, consistent). | — |
| 20 | Generation totals + fig12 | Correct totals. The 2017 estimated-total jump is a coverage artefact, correctly flagged in the report. **Note:** `generation_gwh_2019` is float64 in fact (dictionary says string — Phase 2 F2-12); the `.sum()` works only because of that. | Info |
| 21 | Country renewable shares | Correct. | — |
| 22 | Modelling-subset summary | Correct. Smallest class Petcoke 11. | — |
| 23 | Stratified 80/20 split; train medians/means/stds | **Mostly correct — split precedes fitting, stats are train-only.** Two leaks: **(a) F3-6 (Minor):** `country_codes` is built from `model["country"].unique()` — the FULL file (160 countries), not train (157). 3 test countries (LBR, SLE, TGO; 4 plants) are unseen in train, so the mapping leaks their existence into the encoder (harmless numerically — they map to codes the model never saw in training — but it is a full-data fit, and the report's claim "the country-code mapping [is] fitted on train rows only" (§7) is false as written). **(b)** `train_means`/`train_stds` use pandas `.std()` (ddof=1) while CV stds use numpy `.std()` (ddof=0) — inconsistent conventions in the same notebook (see F3-4). | Minor |
| 24 | Graph construction, node/edge counts | Correct counts. Fuel nodes deliberately excluded (correct anti-leakage choice). | — |
| 25 | Message passing; `EMB_FULL = propagate(X0, plant_owner)` | **F3-1 (CRITICAL): transductive leakage — see §4.** `propagate` is called ONCE on the full 33,397-plant graph: every train plant's hop-1/hop-2 embedding averages in the standardised features (logcap, age, cf2017, lat, lon) of TEST plants sharing its country/owner, and vice versa. The split in cell 23 is thereby undone for the graph features. The report §7 claim that the split "happens before any fitting" is true for the tabular statistics but false for the graph embeddings. | **Critical** |
| 26 | Link prediction, held-out `owned_by` edges | Edge-level split is genuinely clean (held-out edges removed from `train_owner`, owner embeddings from train edges only). **But F3-5 (Major):** 1,633/4,036 held-out edges (40.5%) have a true owner with zero train plants, so that owner's embedding is the zero vector and the ranking is degenerate — Hits@10 on that subset is exactly 0.0000, median rank 5,175 (§5). The headline 0.1449 averages a real 0.2434 (evaluable, n=2,403) with a structural 0.0000. Also: `EMB_LP` is built with `propagate(X0, train_owner)` over ALL plants, so held-out-edge plants' features still enter country means — acceptable in transductive LP (node features are inputs, edges are the target), but the notebook never states this scope choice. | Major |
| 27 | LR on graph features | Correct given `EMB_FULL`. Suffers F3-1 via its inputs. UndefinedMetricWarning (3 labels never predicted) is expected for rare classes, not an error. | — (via F3-1) |
| 28 | Tabular HGB | Correct; no graph features, no F3-1. This is the only fuel model whose test number is leakage-free. | — |
| 29 | Graph HGB | Correct code; suffers F3-1 via `EMB_FULL`. Its test accuracy 0.9326 is the contaminated headline. | — (via F3-1) |
| 30 | Graph HGB 5-fold CV | **F3-1 again, worse:** every fold reuses `EMB_FULL`, which was built from the FULL graph including each fold's validation rows. Fold-validation accuracy is therefore measured on embeddings that saw the validation rows' features. The CV 0.9329 is not an honest out-of-sample estimate. Also **F3-4 (Minor):** `fold_scores.std()` is numpy population std (ddof=0); the report never states the convention. | Critical (F3-1) + Minor (F3-4) |
| 31 | LR 5-fold CV + tabular HGB **3-fold** CV | **F3-3 (Major):** tabular HGB gets 3 folds while graph HGB and LR get 5 — the CV comparison (0.9329 vs 0.9273, "+0.0056") compares estimates with different variance and different fold partitions. No reason is given. Also: LR CV reuses `EMB_FULL` (F3-1); tabular CV is clean but its fold medians are refit while `country_codes` stays full-data (F3-6). The shared `sc = StandardScaler()` is refit per fold — correct despite the reuse. | Major |
| 32 | Learning curve (train fractions, test acc) | Uses test accuracy at each fraction as the diagnostic — standard practice for a curve, but the curve's test numbers then also reflect F3-1 (graph embeddings). `early_stopping=True` fix is present and works. | — (via F3-1) |
| 33 | Binary renewable (graph) + CF regression (tabular) | Binary CV is 3-fold (F3-3) and reuses `EMB_FULL` (F3-1); regression is 3-fold `KFold` (F3-3) but is otherwise clean — it correctly excludes CF from its own features and uses no graph embeddings. Regression test R² 0.5362 is leakage-free. | Major (binary via F3-1/F3-3) |
| 34 | `results_summary.csv` + 90% verdict | Correct arithmetic; writes the contaminated numbers faithfully. **F3-2 (Major):** the "best model" is chosen by test accuracy (graph 0.9326 > tabular 0.9316) — test-based selection with no validation-based selection anywhere. The 90% verdict is printed from the test accuracy of the test-selected model. | Major |
| 35 | Final 3 samples + LP per-sample | Correct; samples are genuinely held-out test plants / held-out edges (the build log's earlier defect here was fixed before the final run — verified: LP ranks 3392/1/37 reproduce). | — |

## 4. Finding F3-1 — transductive leakage in the graph embeddings (CRITICAL)

**Mechanism.** Cell 25 builds ONE embedding matrix for all 33,397 plants:

```python
EMB_FULL = propagate(X0, plant_owner)
```

`propagate` computes, for each country, the MEAN of the standardised features of ALL plants in
that country (both hops), and likewise per owner; each plant's hop-1/hop-2 features are those
means. Test plants (20% of every country on average — USA test plants are ~1,955 of 9,776)
therefore contribute their own `cf2017`, `logcap`, `age`, latitude and longitude to the training
rows' features, and training rows contribute to test rows' features. The 80/20 split in cell 23
is undone for the 10 propagated columns. The same matrix is then reused verbatim in the 5-fold
CV (cells 30–31) and the binary task (cell 33), so validation rows leak into their own
embeddings there too. Only the tabular model (cell 28) and the regression (cell 33, second half)
are unaffected.

**Measured magnitude** (`phase3_diagnostics.py`, independent recomputation):

| Measure (train rows, hop cols 5–14) | Value |
|---|---|
| Mean \|EMB_FULL − EMB_inductive\| | 0.0069 |
| Max \|diff\| | 0.8879 |
| Per-column Pearson r (FULL vs inductive) | 0.9976 – 1.0000 |
| Train rows with max hop \|diff\| > 0.1 | 3.44% |
| Train rows with max hop \|diff\| > 0.5 | 0.08% |

The leakage is small in absolute embedding units (test rows are a minority of each group mean)
but it is **systematic, not random**: it is concentrated exactly where groups are small (a
single-plant country/owner means the group mean IS that plant's features), and it is enough to
move the headline. The corrected notebook (§7) shows the honest effect: graph test accuracy
falls 0.9326 → **0.9259** (−0.0067) and CV falls 0.9329 → **0.9253** (−0.0076) once aggregates are
fitted on train rows only. The leakage therefore accounts for the entire claimed graph gain and
then some.

**Why it matters beyond the 0.0067.** The report §7 states the split "happens before any
fitting" and that "all imputation medians, standardisation means and standard deviations and
the country-code mapping are fitted on train rows only". That is true for the tabular pipeline
and false for the graph pipeline — the single most load-bearing methodological claim in the
report is wrong for the headline model. The graph construction is the claimed novelty (§3, §6);
its evaluation must be the cleanest part of the notebook, and it is the leakiest.

## 5. Finding F3-5 — link-prediction evaluation mixes rankable and unrankable edges (Major)

With the notebook's seed (42), 4,036 `owned_by` edges are held out. Recomputed independently
(`phase3_diagnostics.py`, same seed/sampling):

| Subset | n | Share | Hits@1 | Hits@10 | MRR | Median rank |
|---|---|---|---|---|---|---|
| All held-out edges (reported) | 4,036 | 100% | 0.0461 | **0.1449** | 0.0801 | 521 |
| Evaluable (true owner has ≥1 other train plant) | 2,403 | 59.5% | 0.0774 | **0.2434** | 0.1343 | 66 |
| Degenerate (true owner embedding = zero vector) | 1,633 | 40.5% | 0.0000 | **0.0000** | 0.0002 | 5,175 |

The degenerate 1,633 edges cannot be ranked by construction: after removing the held-out edge,
their owner has no plants left, `owner_emb` is the zero vector, cosine similarity is 0 against
every plant embedding, and the rank is 1 + (number of owners with cosine > 0) — median 5,175 of
9,685, Hits@10 exactly 0.0000 (rank deciles 2,691/3,784/5,175/5,647/5,807). The reported 0.1449
is therefore a weighted average of a real 0.2434 and a structural 0.0000. Neither number is
"wrong" — but reporting only the blended 0.1449 without the split understates the model on
rankable owners by ~40% relative and hides that 40.5% of the test set is unrankable by design.
The honest headline is the evaluable-subset 0.2434 (MRR 0.1343, median rank 66) **with** the
degenerate share disclosed. The corrected notebook reports both (cell 26) and adds an
evaluable-subset row to the results file. (Counts note: Phase 2 initially counted 1,570
single-plant owners; the correct degenerate count is 1,633 because 63 further edges belong to
owners whose every plant was drawn into the held-out set. Phase 2 §9/§12 have been corrected
to 1,633 / 40.5%.)

Also for scale: the random baseline is 10/9,685 = 0.00103, so the evaluable Hits@10 is ~236×
random and the blended 0.1449 is ~140× random — the report's "145 times the random baseline"
uses the rounded 0.001 baseline (0.1449/0.001 = 144.9). Minor rounding artefact; the precise
ratio for the blended number is ~140×.

## 6. Finding F3-2/F3-3/F3-4 — selection, folds, std convention

**F3-2 (Major) — model selection on test.** The three fuel models are compared on test accuracy
(LR 0.7307, tabular 0.9316, graph 0.9326) and the graph model is declared "the final model" /
"best model" on that basis (report §1, §7–§8; notebook cell 34). No validation-based selection
exists anywhere. With the test set used to pick the winner, the reported test accuracy of the
winner is optimistically biased (selection bias), however small the margin.

**The +0.0010 gain is noise (paired test).** On the 6,680 test plants, graph beats tabular by a
net of **7** correct predictions (discordant pairs: graph-right/tabular-wrong 149,
tabular-right/graph-wrong 142). McNemar exact two-sided p = **0.725**; continuity-corrected
χ² = 0.124. The gain is statistically indistinguishable from zero. The CV comparison (+0.0056)
is the only thing that made the gain look real — and that CV was both leaky (F3-1) and
fold-mismatched (F3-3). After correction, the CV gap reverses: tabular 0.9335 vs graph 0.9253
(−0.0082). The inductive graph model is also worse on test by a net 38 predictions
(McNemar p = 0.053, borderline).

**F3-3 (Major) — inconsistent CV folds.** Graph HGB and LR use 5-fold stratified CV; tabular HGB,
binary and regression use 3-fold. The headline CV comparison (graph 0.9329 vs tabular 0.9273) is
therefore a comparison of two different estimators. No justification is given. The corrected
notebook uses 5-fold everywhere (stratified for classification, plain KFold for regression).

**F3-4 (Minor) — unstated std convention.** Every CV "±" in the report/notebook is
`numpy.ndarray.std()` with the default **ddof=0 (population std)**. Verified by recomputation
from the printed folds: graph 0.0030 (ddof=0) vs 0.0034 (ddof=1); tabular 0.0016 vs 0.0020;
LR 0.0044 vs 0.0049; binary 0.0010 vs 0.0012; regression 0.0073 vs 0.0090. The sample std
(ddof=1) is the conventional choice for a 3–5 fold mean, and it is larger in every case — the
reported intervals are systematically ~13–23% too narrow. The corrected notebook uses ddof=1
and prints the convention.

**F3-6 (Minor) — `country_codes` fitted on all 160 countries.** See cell 23 in §3. Effect is
nil-to-tiny (4 test plants from LBR/SLE/TGO map to −1 in the corrected notebook; in the
original they mapped to codes never seen in training, which HGB treats as an unseen categorical
level). Fixed in the corrected notebook.

## 7. Corrected notebook — what changed and what happened

**File:** `working/72/72-corrected.ipynb` (md5 `7be715a8a237764e8e12dbe547ac4ac8`),
executed clean from scratch: **EXIT 0, 91.6 s (1.53 min), 36/36 cells, 0 errors**.
Build script: `working/72/build_corrected.py` (first run failed at cell 25 with
`ValueError: too many values to unpack` — `group_mean` returned only the means while the
caller unpacked a tuple; fixed in the generator, regenerated, re-executed cleanly; the failure
is recorded here, not hidden). Format verified after execution: **0 md / 0 comments /
0 docstrings** (tokenize + AST). Changed cells: 2, 14, 23, 25, 26, 27, 28, 29, 30, 31, 32,
33, 34, 35 (14 of 36); EDA cells 0–1, 3–13, 15–22, 24 are byte-identical to the original.

| Fix | Change |
|---|---|
| F3-1 | `fit_propagator` / `apply_propagator`: country/owner mean aggregates fitted on **train rows only** (main fit) or **fold-train rows only** (CV, with per-fold standardisation via `standardize_for`); test/validation rows are embedded by applying the fitted aggregates — never contributing to them. LP keeps the original semantics (aggregates over all plants with train-owner edges, since node features are legitimate inputs there and edges are the target). |
| F3-2 | Cell 34 selects the model by **5-fold CV mean** (`hgb_tabular`, 0.9335) and prints that test accuracy is reported only, never used for selection. |
| F3-3 | All CV is 5-fold (stratified for classification, KFold for regression). |
| F3-4 | All CV stds are sample std (ddof=1), printed as such. |
| F3-5 | Cell 26 prints evaluable/degenerate breakdown; `results_summary_corrected.csv` gains a 7th row (evaluable subset, n=2,403). |
| F3-6 | `country_codes` from train countries only (157 codes; 3 unseen test countries, 4 plants → −1). |
| F3-7 | `select_dtypes(include=["object", "str"])`; boxplot `orientation="horizontal"`. Both warnings gone (only the LR UndefinedMetricWarning remains, which is expected behaviour). |

### Corrected results vs original (same data, same split seed 42, same models)

| Model / task | Original test | Corrected test | Δ test | Original CV | Corrected CV | Δ CV |
|---|---|---|---|---|---|---|
| LR graph, 14-class | 0.7307 | 0.7058 | −0.0249 | 0.7330 ± 0.0044 (5f, ddof=0) | 0.7099 ± 0.0062 (5f, ddof=1) | −0.0231 |
| HGB tabular, 14-class | 0.9316 | 0.9316 | 0 | 0.9273 ± 0.0016 (3f, ddof=0) | **0.9335 ± 0.0072 (5f, ddof=1)** | +0.0062 |
| HGB graph, 14-class | 0.9326 | 0.9259 | **−0.0067** | 0.9329 ± 0.0030 (5f, ddof=0) | 0.9253 ± 0.0055 (5f, ddof=1) | **−0.0076** |
| HGB graph, binary renewable | 0.9912 | 0.9820 | −0.0092 | 0.9897 ± 0.0010 (3f) | 0.9837 ± 0.0021 (5f) | −0.0060 |
| HGB tabular, CF regression R² | 0.5362 | 0.5362 | 0 | 0.5411 ± 0.0073 (3f) | 0.5427 ± 0.0134 (5f) | +0.0016 |
| LP Hits@10 (all edges) | 0.1449 | 0.1449 | 0 | — | — | — |
| LP Hits@10 (evaluable, n=2,403) | not reported | **0.2434** (MRR 0.1343, median rank 66) | — | — | — | — |

**Reading of the corrected results:**
- The graph features do **not** help fuel classification once leakage is removed: graph is
  below tabular on both test (−0.0067) and CV (−0.0082). The corrected best model is **tabular
  HGB (CV 0.9335)**, selected by CV.
- The 90% target is still reached: corrected graph test 0.9259 ≥ 0.90, tabular 0.9316 ≥ 0.90.
  The "90% REACHED" claim survives; the "graph adds +0.0010" claim does not.
- The binary task drops 0.9912 → 0.9820 (leakage removal) but stays very high — it was already
  disclosed as published work (Darmanto 2026), not novelty.
- Regression is unchanged on test (0.5362) — it never used graph features, as designed.
- LP all-edges numbers are unchanged by construction (0.1449 / 0.0801 / 521); the new
  evaluable-subset numbers (0.2434 / 0.1343 / 66) are the honest LP headline.
- Learning curve changes (corrected fig13, saved as `fig13_learning_curve_corrected.png`):
  0.25 → train 0.9347 / test 0.8654; 0.50 → 0.9343 / 0.8921; 1.00 → 0.9472 / 0.9259
  (original: 0.9215/0.8889, 0.9241/0.9013, 0.9459/0.9326). Train−test gap at full data is now
  0.0213 (was 0.0132) — still no material overfitting. fig01–fig12 are md5-identical to the
  originals; only fig13 differs, as expected.
- Final 3 fuel samples still 3/3 correct; LP per-sample ranks unchanged (3392 / 1 / 37).
- Corrected embedding: shape (33,397, 15), mean −0.034, std 0.825 (original −0.035/0.832),
  no NaN/inf.

## 8. Findings register (Phase 3)

| # | Severity | Finding | Evidence |
|---|---|---|---|
| F3-1 | **Critical** | Transductive leakage: graph embeddings built once from the FULL graph (train + test plants); CV folds reuse them. Report §7 "split before any fitting" is false for the graph pipeline. Leakage accounts for the whole claimed graph gain (corrected: graph 0.9259 < tabular 0.9316). | §4; `phase3_diagnostics.py` (mean \|diff\| 0.0069, 3.44% rows >0.1); corrected run |
| F3-2 | Major | Model selection on test accuracy (graph declared best on 0.9326 vs 0.9316); no validation-based selection. | §6; cells 29/34 |
| F3-3 | Major | Inconsistent CV folds: 5-fold for graph/LR, 3-fold for tabular/binary/regression — headline CV comparison is between different estimators. | §6; cells 30/31/33 |
| F3-4 | Minor | CV "±" is population std (ddof=0), unstated; sample std is 13–23% larger in every case. | §6; fold recomputation |
| F3-5 | Major | Link-prediction headline blends rankable (0.2434) with structurally unrankable (0.0000) edges; 40.5% of held-out edges are degenerate by construction. | §5; diagnostics (n=1,633) |
| F3-6 | Minor | `country_codes` fitted on all 160 countries, not train (157); report §7 claim false as written. 3 test countries unseen (4 plants). | §3 cell 23; corrected cell 23 output |
| F3-7 | Minor | Two cosmetic warnings (Pandas4Warning cell 2; MatplotlibDeprecationWarning cell 14). Fixed in corrected notebook. | §3; corrected run (both gone) |
| F3-8 | Minor | Duplicate check is exact-only; 7 near-duplicate pairs never examined (carried from Phase 2 F2-7). | §3 cell 4; Phase 2 §7 |
| F3-9 | Info | Stored notebook's 13 inline images are not reproduced by a clean nbclient run (Agg backend); figure files reproduce byte-identically. Display artifact, not a numeric failure. | §1 |
| F3-10 | Info | Cell 18 overwrites Kaggle's `is_renewable` column in `model` with the notebook mapping (they agree 100%, so harmless, but it silently replaces a source column). | §3 cell 18 |
| F3-11 | Info | Report's "145× random" uses the rounded 0.001 baseline; precise ratio is ~140× (blended) / ~236× (evaluable). | §5 |

**Counts: Critical 1, Major 3, Minor 4, Info 3. Total 11 findings.**

## 9. Phase 3 verdict

**NEEDS CORRECTION — corrected notebook supplied and verified.** The original notebook is
computationally reproducible to the last digit (all 6 `results_summary.csv` rows byte-identical
on re-execution, 13/13 figures md5-identical), and the dataset audit (Phase 2) passed with
qualifications. But its headline scientific claim — that graph augmentation improves fuel
classification — does not survive a leakage-free evaluation: the +0.0010 test gain is
statistically null (McNemar p = 0.725) and reverses to −0.0067 once train-only graph aggregates
are used, with CV reversing from +0.0056 to −0.0082. The corrected notebook
(`working/72/72-corrected.ipynb`, executed clean: EXIT 0, 91.6 s, 36/36, 0 errors, 0 md /
0 comments / 0 docstrings) fixes all Major/Critical issues (F3-1, F3-2, F3-3, F3-5) and the
Minor ones (F3-4, F3-6, F3-7). **The 90% target is still reached** (corrected best honest model:
tabular HGB test 0.9316, CV 0.9335 ± 0.0072; graph model 0.9259), so the project's headline
achievement stands — but the report's §1/§7/§8 narrative must be rewritten around the corrected
numbers: tabular HGB is the best fuel classifier, graph features add nothing to that task, and
the knowledge graph's value is the link-prediction task (evaluable Hits@10 0.2434, MRR 0.1343),
not the fuel classifier. The original `report.md` (and its .docx/.pdf/.html renders) still
contain the contaminated numbers and the false §7 "split before any fitting" claim; they must
not be carried forward unamended — that is work for Phases 8/12/22, flagged here as an open item.
