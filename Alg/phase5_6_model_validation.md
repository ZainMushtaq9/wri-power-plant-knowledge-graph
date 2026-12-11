# Phase 5 — Model & Technology Audit + Phase 6 — Training & Validation Verification — Project 72

**Project:** WRI Power Plant Knowledge Graph — Global Power Plant Inventory
**Date:** 9 Dec 2026 (audit run; times PKT)
**Auditor:** Phases 5+6 worker (Master Research Audit program)
**Inputs:** `~/workspace/master-research-audit/audit_logs/audit_log_72.md` (Phases 2+3 DONE),
`working/72/phase2_dataset_audit.md`, `working/72/phase3_code_audit.md`,
corrected notebook `working/72/72-corrected.ipynb`,
`working/72/results_summary_corrected.csv`
**Scripts (this phase):** `working/72/phase5_6_refit.py` (log `phase5_6_refit_log.txt`),
`working/72/phase5_6_verify.py` (log `phase5_6_verify_log.txt`)
**Numbers file:** `working/72/phase5_6_results.json` (every number with n, method, source)
**Raw predictions:** `working/72/phase5_6_predictions.npz`
**Environment:** `~/workspace/venv_nb/bin/python` (Python 3.12.3, pandas 3.1.1, numpy 2.5.5,
scikit-learn 1.9.1, scipy 1.18.1 — same as Phase 3); OMP/OPENBLAS threads = 2.
**Verdict: Phase 5 — KEEP tabular HGB fuel classifier only; graph fuel, graph binary, LR and
the LP "R-GCN" are DROPPED as headline models, and the CF regression is DROPPED as a headline
predictor. Phase 6 — 5 PASS, 3 qualified PASS, 0 PARTIAL, 0 FAIL.**

The corrected notebook's numbers are real: an independent refit from the raw CSV — written
from scratch, not a notebook re-run — reproduces **every** corrected headline number with
delta **0.0000 at 4 dp**, including all five CV fold sets for all five CV'd models. What does
not survive this phase is the *model portfolio*: three of the project's headline models are
beaten by baselines the project never tried, and the graph — the claimed novelty — helps
nothing. Two of those baselines were re-derived by a second, independent code path with
identical results, so they are not coding artefacts.

## 1. What was refit (Phase 5 method)

Every model in the corrected notebook was refit from the raw `power_plants.csv` on disk by
`phase5_6_refit.py`, an independently written script that re-implements the corrected
pipeline (cf2017 derivation, modelling subset 33,397, stratified 80/20 split seed 42,
train-only country codes, train-only/per-fold graph aggregates via `fit_propagator` /
`apply_propagator`, per-fold standardisation, 5-fold CV with per-fold refits). It is not a
notebook re-execution — that was Phase 3's job, already done. Refits: tabular HGB (fuel),
graph HGB (fuel), LR (graph features, fuel), graph HGB (binary renewable), tabular HGB
(CF regression), and the link-prediction model (2-hop mean propagation + cosine ranking over
held-out `owned_by` edges — refit in the sense that embeddings, owner embeddings and ranks
were recomputed from scratch; there are no learned weights to refit, see F5-6). Total refit
runtime 2.1 min. All raw test predictions were saved to `phase5_6_predictions.npz` and every
metric was then recomputed from those saved predictions by a second script
(`phase5_6_verify.py`), never by trusting the CSV.

## 2. Independent refit vs corrected notebook (headline reproducibility)

| Model / task | Corrected test | Refit test | Δ | Corrected CV | Refit CV | Δ |
|---|---|---|---|---|---|---|
| LR graph, 14-class fuel | 0.7058 | 0.7058 | 0 | 0.7099 ± 0.0062 | 0.7099 ± 0.0062 | 0 |
| HGB tabular, 14-class fuel | 0.9316 | 0.9316 | 0 | 0.9335 ± 0.0072 | 0.9335 ± 0.0072 | 0 |
| HGB graph, 14-class fuel | 0.9259 | 0.9259 | 0 | 0.9253 ± 0.0055 | 0.9253 ± 0.0055 | 0 |
| HGB graph, binary renewable | 0.9820 | 0.9820 | 0 | 0.9837 ± 0.0021 | 0.9837 ± 0.0021 | 0 |
| HGB tabular, CF regression R² | 0.5362 | 0.5362 | 0 | 0.5427 ± 0.0134 | 0.5427 ± 0.0134 | 0 |
| LP Hits@10, all edges (n=4,036) | 0.1449 | 0.1449 | 0 | — | — | — |
| LP Hits@10, evaluable (n=2,403) | 0.2434 | 0.2434 | 0 | — | — | — |

CV fold scores reproduce exactly (all five folds, every model): tabular
[0.9235, 0.9359, 0.9430, 0.9302, 0.9349]; graph [0.9243, 0.9284, 0.9169, 0.9316, 0.9254];
LR [0.7006, 0.7129, 0.7127, 0.7164, 0.7070]; binary [0.9856, 0.9810, 0.9825, 0.9834, 0.9859];
regression R² [0.5372, 0.5256, 0.5435, 0.5624, 0.5448]. LP detail also exact: MRR all
0.0801 / evaluable 0.1343, median rank 521 / 66, degenerate n=1,633 (Hits@10 0.0000, median
5,175), embedding mean −0.0337 / std 0.8252 (notebook prints −0.034 / 0.825 — rounding only),
train accuracy tabular 0.9430 / graph 0.9472. **Every corrected headline number reproduces
from an independent refit. Phase 3's correction is computationally sound.**

## 3. Model comparison table and KEEP / DROP verdicts

| Model | Test | CV (5-fold, ddof=1) | Verdict |
|---|---|---|---|
| **HGB tabular, fuel (14-class)** | **0.9316** | **0.9335 ± 0.0072** | **KEEP — headline / kept model** |
| HGB graph, fuel | 0.9259 | 0.9253 ± 0.0055 | **DROP** as a fuel classifier |
| LR graph, fuel | 0.7058 | 0.7099 ± 0.0062 | **DROP** as a candidate (weak baseline only) |
| HGB graph, binary renewable | 0.9820 | 0.9837 ± 0.0021 | **DROP** (graph version) |
| HGB **tabular**, binary renewable *(new — notebook never tried it)* | **0.9918** | **0.9892 ± 0.0015** | **KEEP** as the binary model |
| HGB tabular, CF regression (R²) | 0.5362 (MAE 0.0694) | 0.5427 ± 0.0134 | **DROP** as a headline predictor |
| "R-GCN" message passing, LP | Hits@10 0.1449 all / 0.2434 evaluable; MRR 0.0801 / 0.1343 | — | **DROP** as a link-prediction model |

### 3.1 Kept-model decision: tabular HGB is the fuel classifier

**Kept: tabular HGB (test 0.9316, CV 0.9335 ± 0.0072, weighted F1 0.9347).** It is the
highest model on CV mean — the selection rule the corrected notebook itself states (cell 34)
— and on test, and it wins 3 of the 5 CV folds. The graph-vs-tabular gap is **test −0.0057
and CV −0.0082** (see §3.2 for the −0.0067 correction). The paired evidence:

- **McNemar (test, n=6,680):** graph-only-right 164, tabular-only-right 202, net −38 correct
  for graph, exact two-sided **p = 0.053** (reproduces Phase 3's value).
- **Paired bootstrap on the test set (10,000 resamples, seed 20261209):** mean diff
  graph−tabular −0.0057, 95% CI **[−0.0114, −0.0001]** — just excludes 0.
- **Paired CV (same 5 folds):** per-fold diffs [0.0007, −0.0075, −0.0261, 0.0013, −0.0094],
  mean −0.0082, t 95% CI (df=4) **[−0.0219, 0.0056]** — includes 0; graph wins 2/5 folds.
- **Bootstrap 95% CIs (10,000 resamples):** tabular [0.9256, 0.9376]; graph [0.9196, 0.9320];
  LR [0.6946, 0.7168]. CV-mean t 95% CIs (df=4): tabular [0.9245, 0.9424], graph
  [0.9185, 0.9321] — overlapping.
- **Seed sensitivity (seeds 0, 1, 123 — split seed, model seed and LP edge seed varied
  together):** tabular 0.9332 / 0.9341 / 0.9335 (range over all four seeds 0.9316–0.9341);
  graph 0.9238 / 0.9257 / 0.9244 (range 0.9238–0.9259); graph−tabular −0.0094 / −0.0084 /
  −0.0091 (seed 42: −0.0057). Direction is stable at every seed; magnitude −0.006 to −0.009.

**Honest caveat (read this before quoting a p-value):** the gap is *borderline* significant —
McNemar p = 0.053 just fails to reject, the CV paired t-interval includes 0, and the bootstrap
paired interval just excludes 0. The kept-model decision therefore rests on the pre-stated
CV-mean selection rule plus a consistent direction across four seeds and both test and CV —
not on a decisive p < 0.05. What *is* decisive is the absence of any evidence *for* the graph:
no comparison (test, CV, any seed, weighted F1, no-cf ablation) favours it, and it costs an
extra pipeline plus a leakage surface. LR vs tabular is not close: McNemar p < 1e-6
(discordant 157 vs 1,665).

### 3.2 Correction: the test gap is −0.0057, not −0.0067 (F5-9, Minor)

0.9259 − 0.9316 = **−0.0057**. The −0.0067 figure in the task brief and in Phase 3 §§6/9 is
0.9326 − 0.9259 — original-graph minus corrected-graph, not graph-minus-tabular. The CV gap
−0.0082 (0.9253 − 0.9335) is correct. This is a 0.0010 arithmetic slip in the Phase 3 text,
not in any computed result; it slightly *overstates* the graph's deficit on test and is
corrected here and in `phase5_6_results.json`.

### 3.3 Was the graph ever worth it for fuel classification? No.

Once leakage is removed the graph is below tabular on test (−0.0057), CV (−0.0082), every
extra seed (−0.0084 to −0.0094), weighted F1 (0.9310 vs 0.9347, −0.0037), and the no-cf
ablation (graph cf-zeroed 0.6957 vs tabular no-cf 0.7229, −0.0272). Its only favourable
aggregate is macro-F1 (0.6283 vs 0.6196, +0.0087), driven by two tiny classes — Storage
(F1 0.625 vs 0.182, test n=11) and Nuclear (0.700 vs 0.657, n=39) — while it is *worse* on
Biomass (0.156 vs 0.282, n=31) and Cogeneration (0.069 vs 0.182, n=6); Petcoke is 0.000 for
both (n=2). The graph's value in this project is the link-prediction task, not fuel
classification — and §3.5 shows even that needs a real model.

### 3.4 Baselines the project never tried (fuel)

- **Global majority (Solar): 0.3193** test accuracy (train share 0.3193). The 0.9316 headline
  is far above it, as Phase 2 already noted — but Solar alone being ~1/3 of plants is exactly
  why this baseline matters, and it is now computed.
- **Country-majority: 0.4317** test accuracy — predict the train-majority fuel within the
  plant's country (train only; unseen country → global majority; 6,676/6,680 test plants had
  a seen country). The models beat it by ~0.50, so the task is genuinely learnable beyond
  geography — but country alone already explains a large share of the signal, which is
  consistent with the country code being a strong tabular feature.
- **cf2017 alone: 0.7530** test accuracy with a single-feature HGB; cf2017 + logcap: 0.8087
  (see §3.6 / F5-5).

### 3.5 Link prediction: the "R-GCN" loses to a counting baseline (F5-2, Major)

Recomputed LP (seed 42): all-edges Hits@10 0.1449, evaluable 0.2434, MRR 0.1343, median 66.
Baselines on the same held-out edges (train edges only, no held-out information):

| Ranker | Hits@10 all (n=4,036) | Hits@10 evaluable (n=2,403) | MRR evaluable | Median rank evaluable |
|---|---|---|---|---|
| Random (10/9,685) | 0.0010 | 0.0010 | — | — |
| Global degree (popularity) | 0.0431 | 0.0724 | 0.0386 | 280 |
| **Country-degree (counting)** | **0.2017** | **0.3387** | **0.1942** | **37** |
| "R-GCN" message passing (project) | 0.1449 | 0.2434 | 0.1343 | 66 |

The country-degree baseline — rank owners by (number of train plants in the plant's country,
then global train degree, then owner id) — **beats the project model by +0.0568 all-edges and
+0.0953 evaluable on Hits@10**, with MRR 0.1942 vs 0.1343 and median rank 37 vs 66. It was
re-derived by a second, independent code path (lexicographic counting over a country×owner
matrix) producing **identical ranks** for all 4,036 edges, so this is not a coding artefact.
It uses only train edges and the plant's (known) country — a legitimate baseline the project
never tried. The model does beat random (~140×) and the global-degree baseline (~3.4×), so
it is not a null model — but a model that loses to counting is not a headline model.
**Verdict: DROP.** The LP task and the evaluable/degenerate reporting stay; a real learned
model (trained embeddings, proper R-GCN with parameters) is needed to beat the counting
baseline. Related: the name is a misnomer (F5-6) — there are no learned parameters and no
training step; it is 2-hop mean propagation plus cosine ranking. Seed sensitivity for LP:
all-edges Hits@10 0.1449–0.1529, evaluable 0.2434–0.2530 across seeds 42/0/1/123
(n evaluable 2,403–2,445) — stable, and the country-degree baseline wins at every seed
implicitly (it is deterministic given the edge sample; recomputed at seed 42 only, where the
margin is large).

### 3.6 Capacity-factor regression: beaten by a one-line baseline (F5-3, Major)

Refit: test R² 0.5362, MAE 0.0694; CV 0.5427 ± 0.0134 (bootstrap 95% CI for test R²
[0.5124, 0.5589]). Baselines, same test set (train statistics only):

| Predictor | Test R² | Test MAE |
|---|---|---|
| Train mean CF | −0.0001 | — |
| Country-mean CF | 0.1583 | — |
| **Fuel-mean CF (train mean CF within primary fuel)** | **0.6750** | **0.0603** |
| HGB tabular (project) | 0.5362 | 0.0694 |

The fuel-mean baseline beats the model by **+0.1388 R²** and −0.0091 MAE, verified by two
independent code paths. Fuel is a known attribute of every plant in the inventory (it is the
other task's label, not a held-out secret), so this is a legitimate baseline: a CF predictor
that cannot beat "the average CF for this fuel" is not a useful predictor. The model is far
above the train-mean and country-mean baselines, so it is not null — but it is not headline
material. **Verdict: DROP as a headline predictor;** retain only as a reported secondary
result with the fuel-mean baseline disclosed.

### 3.7 Binary renewable: the graph version is unnecessary (F5-4, Major)

Graph binary: test 0.9820, CV 0.9837 ± 0.0021 (bootstrap 95% CI [0.9787, 0.9852]).
The notebook never tried a tabular binary model. Refit here: **tabular binary HGB test
0.9918, CV 0.9892 ± 0.0015** (folds [0.9901, 0.9885, 0.9888, 0.9874, 0.9912]) — better than
the graph binary by +0.0098 test / +0.0055 CV, and better even than the *original contaminated*
graph binary (0.9912). Majority (all-renewable) baseline: 0.7030. **Verdict: DROP the graph
binary; KEEP tabular binary** as the binary model, at most as a secondary check — the task
is near-saturated with limited headroom and, per the report, published prior work (F5-12).

### 3.8 cf2017 is the dominant fuel feature — a fuel proxy, not just a feature (F5-5, Major)

- cf2017 alone (single-feature HGB): test accuracy **0.7530**.
- cf2017 + logcap: **0.8087**.
- Tabular HGB without cf2017: test **0.7229** (from 0.9316, −0.2087), CV **0.7340 ± 0.0058**
  (from 0.9335, −0.1995). Graph HGB with cf2017 zeroed before propagation: **0.6957**.
- Mean CF by fuel (Phase 2, confirmed): Nuclear 0.821, Geothermal 0.659, Coal 0.557, Solar
  0.195, Oil 0.177, Storage 0.013 — CF distributions are strongly fuel-specific, and CF is
  computed mostly from WRI-*modelled* estimated generation (F2-1), i.e. a model output used
  as a model input.

This is **not** train/test leakage (see Phase 6 check 3 — the leak probe is exactly 0.0), but
it means the 0.93 fuel headline is largely a CF→fuel mapping: without CF the task sits at
~0.72–0.73, still far above the country-majority baseline (0.4317), but a different scientific
claim. The report must carry this as a central limitation: the fuel classifier's headline
accuracy is carried by a fuel-proxy feature whose values are themselves modelled, not
observed, for most plants.

## 4. Phase 6 — Training & validation verification (8 checks)

**Tally: 5 PASS, 3 qualified PASS, 0 PARTIAL, 0 FAIL.**

| # | Check | Verdict |
|---|---|---|
| 1 | Model selection by validation/CV only | **qualified PASS** |
| 2 | Split integrity | **PASS** |
| 3 | Leakage (F3-1 fixed; any remaining) | **qualified PASS** |
| 4 | CV honesty | **PASS** |
| 5 | Metric correctness (recomputed from raw predictions) | **PASS** |
| 6 | Headline reproducibility | **PASS** |
| 7 | Robustness (seeds + bootstrap CIs) | **PASS** |
| 8 | Demo reproduction | **qualified PASS** |

### Check 1 — Model selection: qualified PASS

Corrected notebook cell 34 selects by 5-fold CV mean (`hgb_tabular`, 0.9335). Text audit of
`72-corrected.ipynb`: "MODEL SELECTED BY 5-FOLD CV MEAN" and "test accuracy is reported
only, never used for selection" are present; `EMB_FULL`, `propagate(`, `n_splits=3` and
`3-FOLD` are all absent (36 cells, 0 markdown). No test peeking in selection.
Qualification (F5-8): cells 34–35 still print the 90% check and the final demo on the graph
model's test accuracy (`acc_g`, 0.9259) and cell 35 prints "final model: graph-augmented
HGB" — the presentation still anchors to the non-selected model. Selection is fixed;
presentation is not.

### Check 2 — Split integrity: PASS

Overlap between train and test index sets: **0**. n_train 26,717 / n_test 6,680 exact.
Stratification holds: max |train − test fuel share| is **0.011 percentage points** across
the 14 fuels. Test-only countries LBR/SLE/TGO (4 plants) map to country code −1, as designed.
Qualification carried (not a fail, F5-10): the split is random stratified, **not grouped** —
1,136 owners straddle train/test (train-only 7,006, test-only 1,543, shared 1,136) and
157/138 countries likewise. No plant appears twice (Phase 2: 0 exact duplicate rows), but
geographic / owner-grouped generalisation is untested; a grouped split would be a stricter
test and is recommended for Phase 10.

### Check 3 — Leakage: qualified PASS (F3-1 fully fixed)

- **Empirical probe (strongest evidence):** perturbing one test plant's standardised
  features by +5.0 changes train embeddings by max **0.0 exactly** and test embeddings by
  5.0 — test rows cannot influence train embeddings in the refit, and the corrected
  notebook builds aggregates the same way (`fit_propagator` on train positions only;
  per-fold refits in CV; `standardize_for` on fold-train rows).
- **country_codes:** train-only, 157 codes vs 160 subset countries (F3-6 fixed; 3 test
  countries unseen, 4 plants → −1).
- **Remaining leakage: none found in the split sense.** The qualification is F5-5: cf2017
  is a fuel proxy built mostly from WRI-modelled generation (F2-1) — a per-plant feature,
  so it is not cross-row leakage, but it is a modelled-output-as-input and the dominant
  feature (cf2017 alone: 0.7530; without it: 0.7229). The LP pipeline keeps its original
  transductive scope (aggregates over all plants with train-owner edges; node features are
  legitimate inputs there, edges are the target) — disclosed in Phase 3, not re-litigated
  here, but it should be stated in the report.

### Check 4 — CV honesty: PASS

5-fold everywhere in the refit and the corrected notebook (StratifiedKFold for
classification, KFold for regression); per-fold medians/standardisation refit each fold;
sample std (ddof=1) stated in every case. All five fold scores per model reproduce the
notebook's stored outputs exactly (§2). No 3-fold remnants.

### Check 5 — Metric correctness: PASS

Every headline metric was recomputed from the saved raw predictions
(`phase5_6_predictions.npz`) by a second script: accuracies 0.9316 / 0.9259 / 0.7058 /
0.9820, CF R² 0.5362 / MAE 0.0694, LP Hits@10 0.1449 / 0.2434, MRR 0.0801 / 0.1343,
median ranks 521 / 66, degenerate n=1,633 — all match the CSV/notebook at 4 dp. The two
surprising baselines (country-degree LP, fuel-mean CF) were each derived by two independent
code paths with identical results (LP ranks identical for all 4,036 edges).

### Check 6 — Headline reproducibility: PASS

All 7 rows of `results_summary_corrected.csv` reproduce with delta **0.0000 at 4 dp**
(test, CV mean and CV std); all CV fold sets identical to the notebook's stored outputs;
LP numbers identical including the evaluable/degenerate split. Phase 3's correction is
independently confirmed end to end.

### Check 7 — Robustness: PASS

Seed sensitivity (seeds 0, 1, 123 plus 42): tabular test 0.9316–0.9341, graph 0.9238–0.9259,
graph−tabular −0.0057 to −0.0094; LP evaluable Hits@10 0.2434–0.2530, all-edges 0.1449–0.1529.
Bootstrap 95% CIs (10,000 resamples, seed 20261209): tabular [0.9256, 0.9376], graph
[0.9196, 0.9320], LR [0.6946, 0.7168], binary [0.9787, 0.9852], CF R² [0.5124, 0.5589],
LP Hits@10 all [0.1343, 0.1558], evaluable [0.2268, 0.2605], LP MRR evaluable [0.1235, 0.1455];
paired test diff [−0.0114, −0.0001]. CV-mean t 95% CIs (df=4): tabular [0.9245, 0.9424],
graph [0.9185, 0.9321], LR [0.7022, 0.7176], binary [0.9811, 0.9863], regression [0.5261, 0.5593].
Caveat carried: the graph-vs-tabular gap is borderline significant (§3.1) — the kept-model
decision is by the CV-mean rule and consistent direction, not by a decisive test.

### Check 8 — Demo reproduction: qualified PASS

Fuel demo reproduces exactly: (1) Nokh – GGEL Solar Power Plant, India, 50 MW, cf 0.215 →
Solar, CORRECT; (2) Citizens Agawam Landfill Solar, USA, 1.8 MW, cf 0.186 → Solar, CORRECT;
(3) Candelaria, Guatemala, 4.6 MW, cf 0.352 → Hydro, CORRECT — 3/3 with the graph model,
and also 3/3 with the CV-selected tabular model (Solar / Solar / Hydro). LP demo ranks
reproduce: 3392 / 1 / 37. Qualification: the demo uses the graph model (`hgb_g`) although
cell 34 selects tabular by CV (F5-8) — the demo should be re-run on the kept tabular model
in the final notebook.

## 5. Findings register (Phases 5+6)

| # | Severity | Finding | Evidence |
|---|---|---|---|
| F5-1 | Major | Graph augmentation does not help fuel classification once leakage is removed: below tabular on test (−0.0057), CV (−0.0082), all 3 extra seeds, weighted F1; DROP as fuel classifier | §3.1, §3.3; refit + seeds |
| F5-2 | Major | Link-prediction model beaten by a trivial country-degree counting baseline: evaluable Hits@10 0.3387 vs 0.2434, all-edges 0.2017 vs 0.1449, MRR evaluable 0.1942 vs 0.1343, median 37 vs 66 (train edges only; two independent code paths, identical ranks) | §3.5 |
| F5-3 | Major | CF regression beaten by a one-line fuel-mean baseline: R² 0.6750 / MAE 0.0603 vs model 0.5362 / 0.0694 (Δ −0.1388 R²) | §3.6 |
| F5-4 | Major | Graph binary model unnecessary: never-tried tabular binary HGB scores test 0.9918 / CV 0.9892 vs graph 0.9820 / 0.9837, and beats even the original contaminated graph binary (0.9912) | §3.7 |
| F5-5 | Major | cf2017 is the dominant fuel feature and a fuel proxy: alone 0.7530 (with logcap 0.8087); dropping it collapses tabular accuracy 0.9316 → 0.7229 (CV 0.9335 → 0.7340). The 0.93 headline is largely a CF→fuel mapping; CF is built mostly from WRI-modelled generation (F2-1). Not split leakage (probe 0.0) — a scientific-thinness qualification | §3.8; check 3 |
| F5-6 | Minor | "R-GCN" is a misnomer: no learned parameters, no training step — 2-hop mean propagation + cosine ranking. Rename in the report | §3.5 |
| F5-7 | Minor | Macro-F1 nuance: graph macro-F1 0.6283 slightly beats tabular 0.6196, driven by Storage (0.625 vs 0.182, n=11) and Nuclear (0.700 vs 0.657); graph worse on Biomass (0.156 vs 0.282) and Cogeneration (0.069 vs 0.182). Does not overturn the accuracy/CV verdict | §3.3 |
| F5-8 | Minor | Corrected notebook cells 34–35 still anchor the 90% check and the final demo to the graph model (acc_g) although cell 34 selects tabular by CV; cell 35 prints "final model: graph-augmented HGB" | Checks 1, 8 |
| F5-9 | Minor | Arithmetic slip carried from Phase 3: graph-vs-tabular test gap is −0.0057 (0.9259−0.9316), not −0.0067; −0.0067 is original-graph minus corrected-graph (0.9326−0.9259). CV gap −0.0082 is correct | §3.2 |
| F5-10 | Info | Split is random stratified, not grouped by owner/country: 1,136 owners straddle train/test. Geographic/owner-grouped generalisation untested | Check 2 |
| F5-11 | Info | Logistic regression (graph) is only a weak linear baseline (test 0.7058, CV 0.7099); no reason to keep it as a candidate | §3 |
| F5-12 | Minor | Binary renewable task is near-saturated (majority baseline 0.7030, tabular model 0.9918) with limited headroom and, per the report, published prior work — keep at most as a secondary check | §3.7 |

**Counts: Critical 0, Major 5, Minor 5, Info 2. Total 12 findings.**

## 6. What the final report must say (handoff to Phases 8/12/22)

1. **Kept model is tabular HGB** (test 0.9316, CV 0.9335 ± 0.0072) — selected by CV, not by
   test. The "graph adds accuracy" claim is dead: corrected graph is −0.0057 test / −0.0082 CV
   vs tabular, and worse at every other seed.
2. **The graph's value is not fuel classification.** Its only defensible task is link
   prediction — and even there the current model loses to a country-degree counting baseline
   (evaluable Hits@10 0.2434 vs 0.3387), so the LP claim must be reframed as a baseline
   comparison with a real learned model as future work, and "R-GCN" must be renamed.
3. **The CF regression must not be headlined** — a fuel-mean baseline (R² 0.6750) beats it
   (0.5362). Report it as a secondary result with the baseline, or drop it.
4. **The binary task's honest model is tabular** (0.9918 / 0.9892), not graph (0.9820 / 0.9837).
5. **cf2017 dominance must be disclosed as a central limitation:** the fuel classifier is
   largely a CF→fuel mapping (cf2017 alone: 0.7530; without it: 0.7229), and CF is mostly
   WRI-modelled generation, not observed generation.
6. **Fix the corrected notebook's presentation** (F5-8): the 90% check and the final demo
   should use the CV-selected tabular model, not the graph model; and correct the −0.0067
   slip to −0.0057 (F5-9).
7. **Phase 6 verdict stands on the corrected numbers:** selection is now CV-based, the split
   is clean, F3-1 is fully fixed (leak probe exactly 0.0), CV is 5-fold everywhere with
   sample std, every headline reproduces from an independent refit, and the demo reproduces
   exactly. The remaining work is presentation and model-portfolio honesty, not computation.

## 7. Phase 5+6 verdict

**Phase 5: the model portfolio is cut to one kept fuel model (tabular HGB), one kept binary
model (tabular HGB, new), and no kept graph or regression headline model.** The corrected
numbers are trustworthy — that is the good news — but they support a smaller, more honest
paper than the original: a strong tabular fuel classifier whose headline is carried by a
fuel-proxy feature, a link-prediction task whose current model loses to counting, and a
regression that loses to a one-line baseline. **Phase 6: 5 PASS, 3 qualified PASS, 0 PARTIAL,
0 FAIL.** No FAIL was expected and none was found; the three qualifications are all
presentation / scope items (F5-8 demo anchoring, F5-5 cf2017 proxy, F5-10 ungrouped split),
not computational failures.
