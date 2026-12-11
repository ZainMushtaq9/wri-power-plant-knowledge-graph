# Phases 9+10 — Domain Validation & Robustness / Stress Testing — Project 72

**Project:** WRI Power Plant Knowledge Graph — Global Power Plant Inventory
**Date:** 9 Dec 2026 (audit run; times PKT)
**Auditor:** Phases 9+10 worker (Master Research Audit program)
**Inputs:** `~/workspace/master-research-audit/audit_logs/audit_log_72.md` (Phases 2–6),
`working/72/phase4_novelty.md`, `working/72/phase5_6_model_validation.md` +
`phase5_6_results.json`, corrected notebook `working/72/72-corrected.ipynb`
**Scripts (this phase):** `working/72/phase9_10_main.py` (log `phase9_10_main_log.txt`),
`working/72/phase9_10_verify.py` (log `phase9_10_verify_log.txt`, second code path),
`working/72/phase9_10_calibration.py` (log `phase9_10_calibration_log.txt`),
`working/72/phase9_10_rgcn.py` (log `phase9_10_rgcn_log.txt`)
**Numbers file:** `working/72/phase9_10_results.json` (every number with n, method, seed)
**Raw predictions:** `working/72/phase9_10_predictions.npz`, `working/72/phase9_10_rgcn_predictions.npz`
**Environment:** `~/workspace/venv_nb/bin/python` (Python 3.12.3, pandas 3.1.1, numpy 2.5.5,
scikit-learn 1.9.1, scipy 1.18.1, torch 2.15.0+cpu — same base as Phases 3/5); OMP/OPENBLAS threads = 2.
**Verdict in one line: the 14-class fuel task as built is largely a cf2017-proxy task
(inventory-only accuracy 0.7229, not 0.9316); the learned-graph baseline (R-GCN) loses
decisively (0.7045); the tabular-vs-graph gap does NOT hold its sign at every seed
(it flips at seed 2026, +0.0009); and the CF and LP headline models both lose to
one-line baselines, confirmed again from the corrected split.**

## 0. Settled facts (baseline — not re-derived, used as given)

- Corrected numbers (Phases 3/5, reproduced exactly again here as baseline checks:
  tabular HGB seed 42 test 0.9316, graph HGB 0.9259 — both reproduced to 4 dp in this
  phase's main script): tabular HGB fuel test **0.9316**, CV **0.9335 ± 0.0072** (sample
  std, ddof=1); graph HGB **0.9259** / **0.9253 ± 0.0055**; LR graph 0.7058 / 0.7099;
  binary renewable (graph) 0.9820 / 0.9837, tabular binary 0.9918; CF R² 0.5362 / 0.5427;
  LP all-edges Hits@10 0.1449 (n=4,036), evaluable 0.2434 (n=2,403, MRR 0.1343, median
  rank 66), degenerate 0.0000 (n=1,633).
- Phase 4 verdict **WEAK-TO-MODERATE**; Phase 4 §6 banned-claims list (19 items) and §5
  scope sentence are authoritative for wording. Phase 5 verdict: KEEP tabular HGB fuel
  only; graph fuel, graph binary, LR, LP "R-GCN" and CF regression DROPPED as headline
  models. Phase 6 tally: 5 PASS, 3 qualified PASS, 0 PARTIAL, 0 FAIL; 12 findings
  F5-1–F5-12.
- Key known weaknesses (carried in): cf2017 is the dominant fuel feature and a fuel proxy
  (alone 0.7530; without it tabular falls to 0.7229); fuel-mean CF baseline R² 0.675 BEATS
  the CF regression (0.5362); country-degree LP baseline BEATS the LP model (evaluable
  Hits@10 0.3387 vs 0.2434); 40.5% of held-out LP edges are degenerate; 50.06% missing
  commissioning year; 40.27% missing owner; 969.5:1 class imbalance (Solar 10,665 vs
  Petcoke 11); USA+China 40.27% of plants; only 11,400/34,936 plants report any generation
  (CF target mostly modelled).
- Modelling subset throughout this phase: 33,397 rows / 14 fuels / 160 countries
  (dropna cf2017); seed-42 split n_train 26,717 / n_test 6,680 unless stated otherwise.

## 1. Domain validation — is the 14-class fuel task a sensible energy-domain task?

### 1.1 The inventory-only benchmark (the honest number)

The corrected notebook's tabular pipeline uses exactly five numeric features
(logcap, age, cf2017, latitude, longitude) plus country_code. That was verified
in this phase by grepping the notebook source dump: **no** `generation_gwh_*`,
`estimated_generation_gwh_*`, `mean_capacity_factor_pct`, `latest_generation_gwh`
or any other generation-derived column enters any model except through cf2017
itself (cf2017 = estimated-or-reported 2017 generation / (capacity × 8760),
clipped to [0, 1]). The file contains `generation_gwh_2013`–`2019` (7 columns) and
`estimated_generation_gwh_2013`–`2017` (5 columns), plus `mean_capacity_factor_pct`,
`latest_generation_gwh`, `latest_generation_year`, `has_generation_data` — none of
them is a model feature. So "inventory-only" (no generation-derived columns at all)
is exactly the pipeline with cf2017 dropped: features logcap, age, latitude,
longitude, country_code. It was refit here from the raw CSV (own script, seed 42,
same split, same HGB settings, 5-fold CV with per-fold medians):

| Model / feature set | Test acc (n=6,680) | 5-fold CV mean ± std (ddof=1) | CV folds |
|---|---|---|---|
| Tabular HGB, full (with cf2017) | 0.9316 | 0.9335 ± 0.0072 | [0.9235, 0.9359, 0.9430, 0.9302, 0.9349] (Phase 5) |
| **Tabular HGB, inventory-only (no cf2017, no generation cols)** | **0.7229** | **0.7340 ± 0.0055** | [0.7304, 0.7353, 0.7416, 0.7272, 0.7356] |
| Graph HGB, inventory-only | 0.6957 | 0.6933 ± 0.0152 | [0.6865, 0.7076, 0.6703, 0.6979, 0.7043] |
| cf2017 alone (single-feature HGB) | 0.7530 | — | — |
| Country-majority baseline (same split) | 0.4317 | — | — |
| Global-majority (Solar) baseline | 0.3193 | — | — |

Bootstrap 95% CI for the inventory-only test accuracy (10,000 resamples,
seed 20261209): **[0.7121, 0.7338]** (tabular full-model CI for comparison:
[0.9254, 0.9376]). The inventory-only numbers reproduce Phase 5's no-cf ablation
(test 0.7229 exact; CV mean 0.7340 exact; fold scores within 0.0013 of Phase 5's
[0.7317, 0.7356, 0.7425, 0.7266, 0.7336] — HGB refit jitter, see §6.4).

**Answer to the task question: as built, the 14-class fuel task is largely a
cf2017-proxy task.** The single strongest piece of evidence is that cf2017 *alone*
(0.7530) beats the *entire* inventory-attributes model (0.7229): one
generation-derived number carries more fuel signal than capacity, age, location
and country combined. Removing cf2017 costs −0.2087 test / −0.1995 CV. And cf2017
is itself mostly WRI-modelled generation, not observed generation (F2-1: only
11,400/34,936 plants report any generation) — so the headline 0.9316 is, in large
part, a mapping from one model output (WRI's generation estimate, via capacity
factor) onto fuel, a label WRI's own per-fuel estimation models already condition
on. That is not split leakage (Phase 6 check 3, probe exactly 0.0) — it is a
scientific-thinness qualification, and it is the central one.

**But the task is not vacuous.** The inventory-only benchmark (0.7229 test /
0.7340 CV) is still far above the country-majority baseline (0.4317) and the
global-majority baseline (0.3193): capacity, age, geography and country do carry
real, learnable fuel signal — a plant's size, age and location genuinely
constrain what fuel it can be (Solar plants are small and recent; Hydro plants
are old and sited on rivers; Nuclear plants are huge). So the defensible framing,
consistent with the Phase 4 §5 scope sentence, is: **the inventory-attributes-only
benchmark is 0.7229 / 0.7340; adding the (mostly-modelled) capacity factor lifts
it to 0.9316 / 0.9335.** The report must carry both numbers, and the 0.9316 must
never be presented as "what inventory attributes predict". The graph, notably,
does *worse* than tabular on the inventory-only footing too (−0.0272 test,
−0.0407 CV) — the graph's deficit is larger without cf2017, not smaller.

## 2. LP / CF baseline rankings (recomputed from the corrected split, seed 42)

### 2.1 Capacity-factor regression: the fuel-mean win is not an artefact

Recomputed from the corrected split (same seed-42 train/test, same HGB settings):
model R² **0.5362** / MAE 0.0694; fuel-mean baseline (train mean CF within primary
fuel) R² **0.6750** / MAE 0.0603; model-minus-baseline ΔR² **−0.1387** (Phase 5's
−0.1388 is the same difference computed from 4-dp rounded values). The win is not
a train/test mean-shift artefact: a (diagnostic-only, illegitimate) fuel-mean
baseline built from *test* fuel means scores R² 0.6816 — barely above the
train-mean version (0.6750) — so the baseline's advantage does not depend on
which split's means are used. Decomposition: fuel-mean explains 67.5% of test CF
variance vs the model's 53.6% (test SS_tot 165.4; SS fuel-mean 53.76; SS model 76.7).

**Per-fuel breakdown** (test set, seed 42) — the question was whether the regression
beats fuel-mean within any fuel class. It does, in 4 of 14 fuels on MAE:

| Fuel | n_test | Model MAE | Fuel-mean MAE | Model R² (within fuel) | Fuel-mean R² (within fuel) | Model wins MAE? |
|---|---|---|---|---|---|---|
| Biomass | 31 | 0.2478 | 0.2485 | 0.0438 | −0.0610 | Yes (by 0.0007) |
| Coal | 461 | 0.1025 | 0.0590 | −0.8865 | −0.0002 | No |
| Cogeneration | 6 | 0.2823 | 0.2691 | −0.0905 | −0.0348 | No |
| Gas | 790 | 0.0900 | 0.0831 | −0.1536 | −0.0046 | No |
| Geothermal | 32 | 0.2369 | 0.1010 | −2.3740 | −0.0192 | No |
| Hydro | 1,431 | 0.0792 | 0.0750 | −0.1704 | −0.0007 | No |
| Nuclear | 39 | 0.2747 | 0.0934 | −7.1138 | −0.0025 | No |
| Oil | 453 | 0.1298 | 0.1138 | −0.3429 | −0.0047 | No |
| Other | 9 | 0.3118 | 0.4157 | −0.2947 | −0.7319 | Yes |
| Petcoke | 2 | 0.1730 | 0.1931 | 0.0125 | −0.0249 | Yes |
| Solar | 2,133 | 0.0285 | 0.0262 | −0.8930 | −0.0001 | No |
| Storage | 11 | 0.2095 | 0.0154 | −924.6942 | −4.0150 | No |
| Waste | 213 | 0.1619 | 0.0594 | −4.7935 | −0.0092 | No |
| Wind | 1,069 | 0.0422 | 0.0579 | 0.2546 | −0.0009 | Yes |
| **All fuels** | **6,680** | **0.0694** | **0.0603** | **0.5362** | **0.6750** | **No (overall)** |

Reading: the model's only convincing within-fuel win is **Wind** (MAE 0.0422 vs
0.0579, n=1,069 — the one large class where capacity/age/location genuinely
refine the fuel average). Biomass wins by 0.0007 on n=31 (noise); Other and
Petcoke win on n=9 and n=2 (noise). Everywhere else the fuel-mean is better, often
by a lot (Nuclear 0.0934 vs 0.2747; Waste 0.0594 vs 0.1619; Geothermal 0.1010 vs
0.2369). The within-fuel R² column is even starker: the model's within-fuel R² is
**negative in 11 of 14 fuels** — i.e. within most fuels, the regression predicts CF
worse than the fuel's own test mean would. (Fuel-mean R² within its own fuel is
≈0 by construction — a constant cannot explain within-fuel variance — so the
comparison that matters within a fuel is MAE, not R².) The Storage R² of −924.7
is an artefact of a near-zero denominator: Storage CF is nearly constant (≈0.013)
in the test set, so any error looks enormous relative to the fuel's own variance;
it is reported for completeness and should not be quoted without that caveat.
Overall: the regression's R² of 0.5362 is *entirely* a between-fuel effect — it
learns that fuels differ in average CF, which the fuel-mean baseline encodes
directly and better. **Phase 5's DROP verdict for the CF regression as a headline
predictor is confirmed and strengthened: it loses overall and within 10 of 14 fuels.**

### 2.2 Link prediction: honest ranking of model vs baselines

Recomputed from the corrected split (seed 42, same edge sample, n=4,036 held-out
`owned_by` edges; identical to Phase 5 to 4 dp on every metric):

| Ranker (train edges only) | Hits@10 all (n=4,036) | Hits@10 evaluable (n=2,403) | MRR evaluable | Median rank evaluable |
|---|---|---|---|---|
| Random (10/9,685) | 0.0010 | 0.0010 | — | — |
| Global degree (popularity) | 0.0431 | 0.0724 | 0.0386 | 280 |
| **"R-GCN" message passing (project model)** | **0.1449** | **0.2434** | **0.1343** | **66** |
| **Country-degree (counting)** | **0.2017** | **0.3387** | **0.1942** | **37** |

**Honest ranking: country-degree > model > global-degree > random.** The model
does beat simple baselines — it beats random by ~140× (all-edges) / ~236×
(evaluable) and the global-degree baseline by ~3.4× on evaluable Hits@10 — so it
is not a null model. But it loses to the country-degree counting baseline by
+0.0567 all-edges and **+0.0953 evaluable** on Hits@10, with MRR 0.1942 vs 0.1343
and median rank 37 vs 66. The counting baseline uses only train edges and the
plant's (known) country — rank owners by (# train plants in the plant's country,
then global train degree, then owner id) — and it is the *right* baseline for this
task, because owner identity is strongly country-concentrated (most owners operate
in one country). Any link-prediction claim must be stated against it, not against
random: "Hits@10 0.2434 evaluable, below the 0.3387 of a country-degree counting
baseline". The degenerate share (1,633/4,036 = 40.5% of held-out edges, Hits@10
0.0000 by construction, median rank 5,175) is unchanged.

## 3. Per-class diagnostics and geographic / temporal slices

### 3.1 Per-class F1 — do they make energy sense?

Tabular HGB, seed-42 test (graph HGB in the last column for comparison; supports
are test n; train n in brackets):

| Fuel | Test n (train n) | Tabular F1 (P / R) | Graph F1 |
|---|---|---|---|
| Solar | 2,133 (8,532) | **0.976** (0.966 / 0.985) | 0.974 |
| Hydro | 1,431 (5,725) | **0.917** (0.927 / 0.908) | 0.917 |
| Wind | 1,069 (4,274) | **0.931** (0.937 / 0.925) | 0.925 |
| Gas | 790 (3,161) | **0.935** (0.936 / 0.933) | 0.935 |
| Coal | 461 (1,845) | **0.940** (0.939 / 0.941) | 0.923 |
| Oil | 453 (1,810) | **0.937** (0.972 / 0.905) | 0.932 |
| Waste | 213 (852) | **0.919** (0.969 / 0.873) | 0.897 |
| Geothermal | 32 (126) | 0.761 (0.692 / 0.844) | 0.704 |
| Nuclear | 39 (154) | 0.657 (0.786 / 0.564) | 0.700 |
| Biomass | 31 (125) | 0.282 (0.234 / 0.355) | 0.156 |
| Storage | 11 (45) | 0.182 (0.182 / 0.182) | 0.625 |
| Other | 9 (33) | 0.057 (0.038 / 0.111) | 0.038 |
| Cogeneration | 6 (26) | 0.182 (0.125 / 0.333) | 0.069 |
| Petcoke | 2 (9) | **0.000** (0.000 / 0.000) | 0.000 |

Macro-F1 tabular 0.6196 vs weighted-F1 0.9347 (graph macro 0.6283, weighted 0.9310).
The big-4 fuels (Solar/Hydro/Wind/Gas) are 81.2% of the test set and score 94.6%
accuracy; the other 10 fuels score 87.1% — but that 87.1% is itself carried by
Coal/Oil/Waste (n=461/453/213, F1 ≈ 0.92–0.94). The five rarest fuels
(Biomass, Storage, Other, Cogeneration, Petcoke — test n=2–31, train n=9–125)
have F1 ≤ 0.282 and are effectively unpredictable from these features.

**Why the rare classes fail, in one paragraph:** the rare fuels fail because
there is almost nothing to learn them from and nothing to distinguish them with:
Petcoke has 9 training plants and 2 test plants (both misclassified — one as
Storage, one as Hydro), Cogeneration has 26 training plants, Other 33, Storage
45, Biomass 125 — against 8,532 Solar training plants — and their capacity-factor,
capacity and age distributions sit *inside* the big classes' distributions
(Biomass plants look like small Hydro/Coal/Wind plants: of 31 test Biomass plants,
11 were called Biomass, 5 Hydro, 3 Storage, 3 Coal, 2 Wind, 2 Gas, 2 Cogeneration,
2 Solar, 1 Waste; Other's 9 test plants were scattered across 6 different
predicted labels), so a classifier that has seen a fuel only a few dozen times,
with no feature that separates it, defaults to the majority classes that share
its profile. The one exception proves the rule: Storage's graph F1 of 0.625
(n=11) is the only rare-class success, and it comes from the graph features, not
the tabular ones (tabular Storage F1 is 0.182) — but on 11 test plants that is a
±0.15 sampling wobble, not evidence the graph "helps rare fuels" in general
(graph is *worse* on Biomass 0.156 vs 0.282 and Cogeneration 0.069 vs 0.182).

**What this means for the "90% reached" claim:** the claim is arithmetically true
(tabular 0.9316 ≥ 0.90) and substantively narrow. It is a claim about the *bulk*
of the inventory — the seven fuels with test n ≥ 213, which the model identifies
at F1 0.92–0.98 — and it says nothing about the other seven fuels, five of which
the model cannot identify at all. Any honest statement of the result must pair
accuracy with macro-F1 (0.6196): "93% accuracy, 62% macro-F1 — the classifier
masters the common fuels and fails the rare ones". The 90% target was a
bulk-accuracy target; it was reached, but only by the tabular model, and only on
the cf2017-carried task (§1.1).

### 3.2 Geographic slices (tabular HGB, seed-42 test)

| Slice | n_test | Accuracy |
|---|---|---|
| USA | 1,913 | 0.9456 |
| China (CHN) | 813 | 0.9840 |
| **USA+China** | **2,726** | **0.9571** |
| **Rest of world** | **3,954** | **0.9140** |
| Africa (continent) | 106 | 0.7453 |
| Americas | 2,715 | 0.9278 |
| Asia | 1,599 | 0.9512 |
| Europe | 2,149 | 0.9330 |
| Oceania | 111 | 0.8919 |

Top countries by test n (n ≥ 100): GBR 0.9899 (n=495), IND 0.9821 (n=279), CHN
0.9840 (n=813), FRA 0.9583 (n=432), USA 0.9456 (n=1,913), RUS 0.9381 (n=113),
DEU 0.9355 (n=279), BRA 0.9272 (n=371), CAN 0.8990 (n=198), ESP 0.8688 (n=160).

**Reading:** the model generalises best where the data is densest — USA+China
outperform the rest of the world by **+0.0431** (0.9571 vs 0.9140) — and worst
where it is thinnest: Africa 0.7453 (n=106), Spain 0.8688, Canada 0.8990,
Oceania 0.8919. That pattern is expected for a country-code + capacity-factor
model (dense countries have stable country codes and many same-fuel neighbours),
but it means the headline accuracy is flattered by the USA+China concentration
(40.27% of plants, 40.8% of the test set). These are *within-distribution*
slices of a random split, not out-of-distribution tests — the split is random
stratified, not grouped by country/owner (F5-10) — so the true
leave-a-country-out generalisation is likely worse than the 0.9140 "rest of
world" figure, which still contains many plants from countries well represented
in training.

### 3.3 Commissioning-year era slices (tabular HGB, seed-42 test)

| Era (commissioning year) | n_test | Accuracy | Solar share in slice |
|---|---|---|---|
| ≤1979 | 631 | 0.9445 | 0.000 |
| 1980–1989 | 286 | 0.8986 | 0.000 |
| 1990–1999 | 292 | 0.8870 | 0.003 |
| 2000–2009 | 738 | 0.9417 | 0.014 |
| 2010–2015 | 784 | 0.8954 | 0.328 |
| 2016–2021 | 594 | 0.9579 | 0.673 |
| **Missing year** | **3,355** | **0.9374** | — |

Missing-year share of test: 50.22% (full subset 49.39%). The era pattern is
confounded by fuel mix: the newest era is 67% Solar (the easiest class, F1 0.976)
while the 1980s/1990s slices are ~0% Solar and ~25–40% Hydro. Era accuracy
therefore mostly re-measures *which fuels were being built when*, not whether the
model understands age — age is a weak feature once cf2017 is present. The one
clean temporal finding is that **missing commissioning year does not hurt**:
plants with no year (median-imputed age) score 0.9374, above the overall 0.9316 —
the model does not depend on age being observed. (Whether that is reassuring or
damning depends on the claim: it confirms age carries little signal beyond cf2017
and capacity.)

## 4. Repeated-seed stability

Five fresh split seeds (0, 1, 7, 123, 2026; split seed = model seed; same 80/20
ratio, same pipeline as the corrected notebook), plus seed 42 as reference.
Seeds 0/1/123 reproduce Phase 5 exactly (tabular 0.9332/0.9341/0.9335; graph
0.9238/0.9257/0.9244); seeds 7 and 2026 are new in this phase and were
re-confirmed by an independent minimal second-path script
(`phase9_10_verify.py`: seed 7 tabular 0.9407 / graph 0.9286; seed 2026 tabular
0.9350 / graph 0.9359 — identical to the main script to 4 dp).

| Seed | Tabular test | Graph test | Gap (graph − tabular) |
|---|---|---|---|
| 42 (reference) | 0.9316 | 0.9259 | −0.0057 |
| 0 | 0.9332 | 0.9238 | −0.0094 |
| 1 | 0.9341 | 0.9257 | −0.0084 |
| 7 | 0.9407 | 0.9286 | −0.0121 |
| 123 | 0.9335 | 0.9244 | −0.0091 |
| 2026 | 0.9350 | **0.9359** | **+0.0009** |

- Tabular (5 new seeds): mean **0.9353**, std (ddof=1) **0.0031**, range 0.9332–0.9407.
- Graph (5 new seeds): mean **0.9277**, std (ddof=1) **0.0050**, range 0.9238–0.9359.
- Gap (5 new seeds): mean **−0.0076**, std (ddof=1) **0.0050**, range −0.0121 to +0.0009;
  negative at **4/5** seeds; with seed 42, **5/6** negative.

**Answer to the task question: no — the tabular-vs-graph gap does NOT hold its
sign across seeds. It flips at seed 2026 (+0.0009, i.e. 6 net plants out of
6,680).** The flip is small and well within noise — it does not overturn the
kept-model decision, which rests on the gap's *mean* direction (−0.0076 over five
seeds, −0.0082 on CV) plus the paired bootstrap CI and the CV-mean selection
rule, not on any single seed. But it does retire the stronger claim that "the
graph is worse at every seed" (Phase 5's wording, based on three seeds): with six
seeds the record is 5–1, and seed 7 shows the test-set composition alone can move
tabular accuracy by +0.009 (0.9407 vs 0.9316 at seed 42). Two corrections recorded
here: (1) the main script's log line claiming "6/6 negative including seed 42"
is wrong and is corrected in the log file itself (appended correction note) and
here — the correct count is 5/6; (2) the graph's seed-2026 value (0.9359) is the
highest graph score observed anywhere, and it is what produces the flip — it is
real (second-path confirmed), not a coding slip.

## 5. Learned-graph baseline attempt (Phase 4 §7 item 6 — the key follow-up)

**Attempted, completed, and it loses decisively.** One learned graph baseline was
built and run: a small **2-layer R-GCN** fuel classifier in plain torch
(2.15.0+cpu, no torch-geometric installed — implemented with `torch.sparse`
adjacencies), hidden dim 32, relations `located_in` / `owned_by` in both
directions + self-loop, per-relation weight matrices, ReLU, dropout 0.5, plant-node
linear head → 14 fuels. Node inputs are the same 5 standardised tabular features
(plants); country/owner nodes get zero input features. Protocol: seed-42 split,
with an internal 10% stratified validation slice of train for early stopping /
best-checkpoint selection; test evaluated once at the end. The adjacency is
**inductive by construction** (mirroring the corrected notebook's protocol):
plant→country and plant→owner edges exist only for fit plants, so no
validation/test plant ever contributes to a country/owner aggregate; country→plant
and owner→plant edges exist for all plants, so every plant reads aggregates built
from fit plants only, plus its own features. 43,242 nodes; fit edges
pc/po 24,045/14,579; all-plant edges cp/op 33,397/20,181. Adam lr 0.01, weight
decay 5e-4, 150 epochs, full-batch, ~0.6 min runtime. No OOM, no crash, no blocker.

| Model | Test acc (n=6,680) | Gap vs tabular | Gap vs graph HGB |
|---|---|---|---|
| Tabular HGB (kept) | 0.9316 | — | +0.0057 |
| Graph mean-prop HGB | 0.9259 | −0.0057 | — |
| **R-GCN (learned, this phase)** | **0.7045** | **−0.2271** | **−0.2214** |
| LR graph (reference) | 0.7058 | −0.2258 | −0.2201 |

Training trace (best validation 0.6980 at epoch 110; final epoch 149 val 0.6901):
train-fit accuracy rises only to ~0.73–0.74 and validation plateaus at ~0.69–0.70
— the model **underfits** (loss 4.11 → 0.89 over 150 epochs, still falling slowly
at the end). It lands essentially exactly at the linear LR-graph level (0.7058),
far below both HGB variants. Interpretation, stated carefully: this *one*
configuration (hidden 32, dropout 0.5, lr 0.01, 150 epochs, no tuning, no
hyperparameter search) does not rescue the graph story — the first *learned*
graph model tried is dramatically worse than the *unlearned* mean-propagation
features fed to HGB. It does not prove that no learned graph model could help
(a larger/tuned R-GCN, a TabGNN-style learned aggregation, or a learned link
scorer such as DistMult remain untested — see §8), and the underfitting trace
suggests capacity/training, not the graph itself, is the immediate bottleneck.
But it does close the cheapest version of the Phase 4 §7 item 6 follow-up with a
negative result, honestly measured: **learned ≠ better, on this task, at this
scale, with this configuration.** The DistMult link scorer for LP (the other half
of the item-6 suggestion) was not attempted — one baseline was attempted, as
tasked; the LP learned scorer stays open (§8).

## 6. Sensitivity deltas (tabular HGB, seed 42)

Method (fixed-split, the clean design — see §6.4 for why the resplit design was
withdrawn): keep the seed-42 train/test split exactly; drop the named rows from
train and test *in place*; refit medians/country codes on the retained train;
evaluate on the retained original test plants; compare against the baseline
model's accuracy on those same retained plants. Deltas below are that
like-for-like comparison.

| # | Change | Rows dropped (train / test) | Subset n | Retained test n | New acc | Baseline on same plants | Δ |
|---|---|---|---|---|---|---|---|
| (i) | Remove 7 near-duplicate pairs | 12 rows in subset (11 / 1) | 33,385 | 6,679 | 0.9350 | 0.9316 | **+0.0034** |
| (ii) | Drop owner-name mojibake rows | 9 rows in subset (7 / 2) | 33,388 | 6,678 | 0.9250 | 0.9316 | **−0.0066** |
| (iii) | Drop plants with missing commissioning year | 16,494 rows (13,139 / 3,355) | 16,903 | 3,325 | 0.9380 | 0.9257 | **+0.0123** |

Notes on (i): only **12** of the 14 full-file near-duplicate rows are in the
modelling subset (2 lack cf2017); the "7 pairs" label is a full-file count
(Phase 2 §7). Notes on (ii): only **9** mojibake-owner rows are in the subset
(Phase 2 §8 counts 10 owner strings / 7 owners in the full file); the owner
column is not a tabular feature, so dropping these rows can only act through the
7 fewer training rows.

### 6.4 Calibration — what counts as a real delta?

Because (i) and (ii) move accuracy by amounts that look large for the handful of
rows involved, HGB refit instability was calibrated directly: same seed-42
train/test rows, only the model `random_state` varied (42/0/1/7/123/2026):
test accuracies 0.9316 / 0.9325 / 0.9374 / 0.9322 / 0.9311 / 0.9307 — mean
0.9326, std (ddof=1) **0.0025**, range **0.9307–0.9374** (width 0.0067), with
early stopping halting at n_iter=11/150 in every refit. **Reading: single-refit
deltas smaller than ~0.005–0.007 cannot be attributed to a data change on this
split — they are within HGB refit noise.** On that yardstick: (i) +0.0034 and
(ii) −0.0066 are *within noise* and cannot be attributed to the dropped rows
(the (ii) drop is especially implausible as a causal effect — 7 training rows
cannot move 44 net test plants except through refit instability); (iii) +0.0123
*exceeds* the noise range and is a real compositional effect: training only on
known-year plants (16,903 rows) and testing on known-year plants (3,325) scores
0.9380 where the full-data model scores 0.9257 on those same plants — age becomes
a clean feature instead of a median-imputed one for half the rows, and the
train/test distributions match. The headline consequence is nil for (i)/(ii) —
the "no duplicates" and mojibake defects are immaterial to the headline, as
Phase 2 already judged — and material-but-narrow for (iii): the headline 0.9316
mixes a 0.9374 missing-year subpopulation with a 0.9257 known-year one, and a
known-year-only model does better on known-year plants.

**Withdrawn numbers (honest correction):** the main script's first sensitivity
pass re-split seed 42 on each reduced frame, which reshuffles train/test
membership — its like-for-like deltas (+0.0057 / +0.0028 / +0.0322) conflate row
removal with reshuffle and are **withdrawn**, replaced by the fixed-split table
above (verified by the second-path script, which reproduces the fixed-split
deltas exactly: +0.0034 / −0.0066 / +0.0123).

## 7. Failed experiments (recorded honestly)

1. **Verify-script crash, first run (my bug, fixed, no result affected):**
   `phase9_10_verify.py` crashed at the first seed with `ValueError: too many
   values to unpack` — the local `gmean` helper returns a single array, but
   `prop_fit` unpacked it as a tuple (copied from Phase 5's `group_mean`, which
   returns two values). Fixed by unpacking correctly, reran clean; the rerun
   reproduced the main script's seeds 7/2026/42 to 4 dp.
2. **Main-script §F summary line error (reporting bug, corrected):** the log
   printed "6/6 negative including seed 42" for the gap sign; the correct count
   is 5/6 (seed 2026 flips). A correction note was appended to
   `phase9_10_main_log.txt` and the correct count is used in §4 above and in
   `phase9_10_results.json`. No computed number was wrong — only the summary
   sentence.
3. **Main-script sensitivity design flaw (method bug, superseded):** the first
   sensitivity pass re-split after dropping rows (see §6.4). The design was
   caught on review of the implausibly large like-for-like deltas, the pass was
   withdrawn, and the fixed-split design was run as the second-path verification.
   The withdrawn numbers are listed in §6.4 so the error is auditable.
4. **R-GCN: not a failure.** The learned-graph attempt ran to completion
   (EXIT 0, 0.6 min, no OOM on 43,242 nodes / 2 CPUs / ~1 GB available RAM) and
   produced a decisive negative result (test 0.7045, §5). No torch/geometric
   blocker existed — torch 2.15.0+cpu was already installed.
5. **Nothing else failed.** No model run crashed, no dataset read failed, no
   result is missing. The DistMult LP scorer was not attempted (out of the
   "attempt ONE learned graph baseline" scope), not failed.

## 8. Open items for Phase 12

1. **Grouped-split generalisation (F5-10, still untested):** repeat the tabular
   fuel fit under a country-grouped and an owner-grouped split. §3.2's slices are
   within-distribution; the honest out-of-distribution number is still unknown,
   and Africa (0.7453) suggests it will be materially lower.
2. **Learned graph, second attempt (tuned):** the R-GCN in §5 underfits at
   hidden 32 / dropout 0.5. A tuned variant (larger hidden dim, less/no dropout,
   more epochs, or a TabGNN-style learned aggregation) and/or a DistMult learned
   LP scorer vs the country-degree baseline (0.3387) remain the two untested
   follow-ups to Phase 4 §7 item 6. Neither may be claimed until run.
3. **Headline framing (Phases 8/12/22 report rewrite):** carry *both* fuel
   numbers — inventory-only 0.7229 / 0.7340 and cf2017-carried 0.9316 / 0.9335 —
   with the §1.1 proxy disclosure; pair accuracy with macro-F1 (0.6196); state LP
   against the country-degree baseline (0.2434 vs 0.3387), not random; drop the CF
   regression as a headline predictor (loses overall and in 10/14 fuels); record
   the seed-2026 gap flip (5/6 negative, not 6/6).
4. **Rare fuels:** no modelling fix is proposed — with train n=9–125 the five
   rarest fuels cannot be learned from these features; the report should state
   that as a data limitation, not a modelling gap to be tuned away.
5. **Carried open items (not re-litigated here):** Kaggle dataset Code-tab live
   read (Phase 4 §7 item 1, highest priority); corrected-notebook cells 34–35
   still anchor the 90% check/demo to the graph model (F5-8); report
   `.md`/`.docx`/`.pdf`/`.html` still carry pre-correction numbers (rewrite
   pending Phases 8/12/22).

## Appendix — run record

| Run | Script | Runtime | Exit | Key result |
|---|---|---|---|---|
| Main (A–H, resplit H) | `phase9_10_main.py` | 0.8 min | 0 | Inventory-only 0.7229/0.7340; CF per-fuel; LP ranking; slices; 5 seeds; H (resplit — withdrawn, §6.4) |
| Verification (2nd path) | `phase9_10_verify.py` | 0.2 min | 0 (after 1 crash, §7.1) | Seeds 7/2026/42 confirmed; fixed-split H +0.0034/−0.0066/+0.0123; npz checks |
| Calibration | `phase9_10_calibration.py` | 0.3 min | 0 | Refit noise std 0.0025, range 0.9307–0.9374 |
| Learned graph | `phase9_10_rgcn.py` | 0.6 min | 0 | R-GCN test 0.7045, best val 0.6980 @ epoch 110 |
| Exact-number check | inline (npz recompute) | <1 min | 0 | Bootstrap CIs; CF ΔR² −0.1387; USA+China gap +0.0431 |

All runs sequenced one at a time; no heavy notebook re-execution was run.
Originals untouched (no original file was modified, overwritten or deleted in
this phase). No result, dataset, citation or DOI was fabricated; no failed
experiment was hidden (§7).
