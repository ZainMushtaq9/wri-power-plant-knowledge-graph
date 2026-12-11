# Verification Checklist — Project 72: WRI Power Plant Knowledge Graph (Global Power Plant Inventory)

- **Project:** 72 — A Plant–Country–Owner Knowledge Graph over the WRI Global Power Plant Inventory: A Leakage-Audited Tabular-vs-Graph Benchmark (`samyakrajbayar/global-power-plant-inventory`)
- **Phase:** 14 — Final Quality Control (Phases 13/14/15 worker, 9 December 2026)
- **Delivery folder:** `~/workspace/master-research-audit/Project_72_WRI_Power_Plant_KG/Alg/`
- **Sources verified against:** `~/workspace/master-research-audit/working/72/final/` (executed final notebook, Phase 22 DOCX/PDF, REPORT-corrected.md, CSVs, JSONs, `phase12_verification_log.md`, `phase22_crosscheck.md`, `phase22_verification.md`, figures) and `~/workspace/master-research-audit/working/72/` (phase audit docs, `pre_run_md5.txt`, `post_run_md5.txt`, `phase12_run_final_log.txt`); live project folder `~/workspace/kaggle-original/72-wri-power-plant-kg/` for the originals check.
- **Method:** every check below was run programmatically against the Alg/ copies on 9 December 2026 (nbformat + Python `tokenize`/`ast` for the notebook; PIL for the PNGs; python-docx and `pdftotext`/`pdfinfo`/`pdfimages`/pypdf for DOCX/PDF; md5/sha256 for byte-identity; CSV/JSON parsers for row counts and validity). No check result below is asserted from memory. The QC script is `/tmp/qc72.py` (scratch, not shipped).

## 1. Per-deliverable QC results

### Deliverable 1 — Final notebook: `72-final.ipynb` — PASS

| Check | Result |
|---|---|
| Opens (JSON parse) | PASS — parses cleanly, nbformat 4.5 |
| Cell count / types | PASS — **38 cells, all code; 0 markdown cells** |
| Comments (programmatic count) | PASS — **0 comment tokens** (Python `tokenize`, all 38 cells); **0 source lines containing `#`** |
| Docstrings | PASS — **0 docstring-expression statements** (AST check) |
| Execution counts | PASS — **1–38 sequential, 0 error outputs**. This is the **executed** copy (the 66/68/69/71 precedent). |
| Inline images | PASS — **15 inline images**, all the 300-dpi saved PNGs (injected by `inject_final_figures.py` from the headless run, which stored none; see §4 reconciliation) |
| Byte-identical to the Phase 12 executed notebook | PASS — md5 `9794bbdefc280563b151141b71b2ab10`, identical to `working/72/final/72-final-executed.ipynb`; size 2,667,515 bytes |
| Execution evidence | Phase 12 delivered run (attempt 2): `phase12_run_final_log.txt` — EXIT 0, 90.8 s, execution_counts 1–38, 0 errors. Attempt 1 FAILED at cell 5 on a missing figures directory (`FileNotFoundError`, matplotlib `savefig` does not create directories) — fixed by making the runner create the directory, rebuilt, re-run from scratch. See `phase12_verification_log.md`. |
| Stderr outputs | **1 stderr output** (cell index 27, exec count 28): the pre-existing sklearn `UndefinedMetricWarning` from the classification report (Precision ill-defined for a class with no predicted samples). A warning, NOT an error; same as the corrected notebook; recorded in Phase 12. Not a QC failure. |
| Re-execution in this phase | **NOT performed, by design** — the notebook already passed its full clean-kernel delivered run in Phase 12 (90.8 s, 0 errors). A re-execution is not required by the Phase 13/14/15 task and was not repeated here. The unexecuted source (`72-final.ipynb` in `working/72/final/`, 103,227 B, md5 `9981e24008de10c7b7c84a93f84f4649`) was deliberately **not** shipped. |
| Run-notebook comparison | The headless run notebook `working/72/final/run/72-final.ipynb` (attempt 2, 90.8 s, 0 inline PNGs) has identical cell sources and identical stream text in every cell; the shipped copy differs only by the 15 injected 300-dpi figure outputs. |

### Deliverable 2 — `Project_Final_Report.docx` — PASS

| Check | Result |
|---|---|
| Opens (python-docx) | PASS — 162 paragraphs, 7 tables, 15 inline shapes |
| Sections | PASS — **14/14** present: Title block + 13 Heading 1s (Abstract, Keywords, 1. Introduction, 2. Data, 3. Methods, 4. Results, 5. Discussion, 6. Limitations, 7. Reproducibility, 8. Conclusion, 9. Data and Code Availability, 10. Acknowledgements, References) |
| Figures embedded | PASS — **15** inline shapes |
| Figure captions | PASS — Figure 1.–Figure 14. + Figure 13b, each once, as standalone caption paragraphs ("Figure N — … (n = …)"), all with n |
| Table captions | PASS — Table 1.–Table 7., each once ("Table N — …") |
| References | PASS — **23** reference-entry paragraphs ([1]–[23]) |
| Key numbers | PASS — 71-number DOCX↔PDF spot-check, 0 mismatches (see §2). Headline counts in the DOCX (paragraphs + tables): 0.9316 ×23, 0.9335 ×11, 0.9259 ×10, 0.2434 ×8, 0.7229 ×12, 0.7340 ×13, 0.3387 ×9, 0.7045 ×7, 0.4198 ×7, 0.9213 ×6. |
| Licence + status | PASS — "CC BY 4.0" ×6; "NOT SUBMITTED" ×1 in body text (title note) + running footer on every page (footer XML text verified: "… | Muhammad Zain Mushtaq | NOT SUBMITTED") |
| Banned-claim sweep | PASS — see §3 (all non-zero occurrences negated, retracted, or in a disclosed-correction context) |
| Byte-identical to Phase 22 DOCX | PASS — md5 `0f11a49ebf3b010619fc43362070d04e`; size 1,632,784 bytes |

**Note on word counts:** the Phase 22 record is 10,403 words (content model). This phase's python-docx count is 10,426 words (paragraphs + tables, Python `split()`) — a 23-word counting-method difference (table-cell splitting), not a content difference; the key-number counts above match the Phase 22 record exactly (see §2 for the DOCX↔PDF agreement).

### Deliverable 3 — `Project_Final_Report.pdf` — PASS

| Check | Result |
|---|---|
| Pages | PASS — **31 pages** A4 (WeasyPrint 70.0; `pdfinfo` Page size 595.276 × 841.89 pts) |
| Embedded images | PASS — **15 unique embedded images** (`pdfimages -list`: 15 rows of type `image`, 15 distinct object IDs; the 15 additional `smask` entries are the images' alpha masks, not figures; rendered at 339–435 ppi) |
| Sections | PASS — **14/14** present in the extracted text (title text, Abstract, Keywords, "1. Introduction" … "10. Acknowledgements", References; §9 heading "9. Data and Code Availability" present in both outputs — an earlier QC-script string "9. Data/Code Availability" was the script's own error, not a missing section) |
| Figure / table captions | PASS — all 15 figure captions and all 7 table captions present in the extracted text (spot-verified: Figure 1, Figure 13b, Figure 14, Table 1, Table 7; Phase 22 record) |
| Key numbers | PASS — 71-number DOCX↔PDF spot-check, 0 mismatches (see §2); every one of the 71 numbers occurs the same number of times in both outputs |
| Licence + status | PASS — "CC BY 4.0" ×6; "NOT SUBMITTED" ×32 in the extracted text (title note + running footer on all 31 pages) |
| Banned-claim sweep | PASS — see §3 |
| Byte-identical to Phase 22 PDF | PASS — md5 `8ef2d2b0c3b349e0e35746df671f44d8`; size 1,927,651 bytes |

**Note on word counts:** `pdftotext` on the PDF repeats the running header/footer on every page, so a raw PDF word count exceeds the DOCX count. Counting/extraction artefact only; key-number counts are identical in both outputs. Not a QC failure.

### Deliverable 4 — `graphs/` (15 PNGs) — PASS

| Check | Result |
|---|---|
| Count | PASS — **15 PNGs** (fig01–fig14 incl. fig13b) |
| Resolution | PASS — **all 300 dpi** (PIL reports 299.9994 dpi for every file; pixel sizes 2,700×1,800 down to 2,100×1,200) |
| Byte-identity | PASS — **all 15 md5-identical** to the Phase 12 verified figures in `working/72/final/figures/` |
| Figure list | fig01 capacity histogram (2,400×1,200); fig02 fuel counts (2,700×1,200); fig03 country counts (2,700×1,200); fig04 capacity by fuel (2,700×1,200); fig05 capacity by country (2,700×1,200); fig06 commissioning year (2,400×1,200); fig07 CF histogram (2,400×1,200); fig08 CF by fuel (2,700×1,500); fig09 plant locations (2,700×1,200); fig10 renewable split (2,100×1,200); fig11 capacity vs age (2,400×1,200); fig12 generation trend (2,400×1,200); fig13 tabular learning curve, kept model (2,100×1,200); fig13b graph learning curve, dropped model (2,100×1,200); fig14 per-class F1 (2,700×1,800). |

### Deliverable 5 — `REPORT-corrected.md` — PASS

| Check | Result |
|---|---|
| Size / lines | PASS — 44,642 B; 133 lines (matches the Phase 12 record exactly) |
| Byte-identical to source | PASS — md5 `90e926320dc8487e5df747aaff8e7b76`, identical to `working/72/final/REPORT-corrected.md` |
| Placeholders | PASS — 0 placeholders (Phase 12 record; file byte-identical) |
| References | PASS — 23 references (Phase 12 record); "NOT SUBMITTED" present; target Frontiers in Energy Research, fallback JASE Tamkang, stretch NeurIPS 2024 D&B (only after S1/S2/S3), second fallback Energies; licence CC BY 4.0 |

### Deliverable 6 — `results_summary.csv` — PASS

| Check | Result |
|---|---|
| Size / rows | PASS — 1,411 B, **7 data rows + header** (LR, tabular HGB, graph HGB, graph binary, CF regression, LP all-edges, LP evaluable), provenance column present on every row (`Phase 12 final run (final/72-final.ipynb, executed 9 Dec 2026; values identical to the corrected run)`) |
| Byte-identical to source | PASS — md5 `423d35307c037d816e425f2659b309ec`, identical to `working/72/final/results_summary.csv` |
| Values | PASS — test scores 0.7058, 0.9316, 0.9259, 0.9820, 0.5362, 0.1449, 0.2434; CV means/stds 0.7099 ± 0.0062, 0.9335 ± 0.0072, 0.9253 ± 0.0055, 0.9837 ± 0.0021, 0.5427 ± 0.0134 — identical to the paper's Table 1 (Phase 22 record; CSV stores the binary test as 0.982, the paper prints 0.9820 — same value, 4 dp) |

### Deliverables 7–9 — Arm JSONs — PASS

| File | Result |
|---|---|
| `phase5_6_results.json` | PASS — 20,064 B, valid JSON (top-level dict); md5 `08e34cab46b00cb4ed6052609ac31329`, byte-identical |
| `phase9_10_results.json` | PASS — 16,985 B, valid JSON (top-level dict); md5 `78a783992d061b7205baaa37f3e0d814`, byte-identical |
| `phase12_s1_grouped.json` | PASS — 3,193 B, valid JSON (top-level dict); md5 `e7a7102185ce262a7378fc3798faaed4`, byte-identical; country-grouped 0.4198 / 0.5477 ± 0.0832, owner-grouped 0.9213 / 0.9243 ± 0.0126 |

### Deliverables 10–19 — Phase audit docs — PASS (all byte-identical to sources)

| File | Size (B) | md5 | Result |
|---|---|---|---|
| `phase2_dataset_audit.md` | 22,604 | `e2c3fc6c161108e2127f323e48dabc9c` | PASS |
| `phase3_code_audit.md` | 29,040 | `b8be1d371afd0bb5ddc646f26edc279e` | PASS |
| `phase4_novelty.md` | 104,925 | `1a369f5d29e0b7a2fa3b554d6c365635` | PASS |
| `phase5_6_model_validation.md` | 26,077 | `154001d0bb5ded98688de523dcdc0640` | PASS |
| `phase7_8_graphs_consistency.md` | 42,200 | `43c89cc2104af335ead99a0aeb666d08` | PASS |
| `phase9_10_domain_robustness.md` | 32,170 | `6b4bfd9f24452f94b9ba6a61d9906f93` | PASS |
| `phase11_reviewer_simulation.md` | 131,679 | `1e193b974f5a910fe4e8641d7f441b66` | PASS |
| `phase12_verification_log.md` | 16,640 | `8cc212fac23bdc119a637783cc0d4d47` | PASS |
| `phase22_crosscheck.md` | 7,625 | `ac436ef19175f9ed7ed3c37d42ed0134` | PASS |
| `phase22_verification.md` | 5,719 | `86ca6a965f88d3e8dc38955c9d7e1a88` | PASS |

### Deliverable 20 — `README.md` — PASS

Delivery index: what each file is, headline results with their qualifications (tabular HGB 0.9316/0.9335 ± 0.0072 kept; graph 0.9259/0.9253 −0.0057/−0.0082, McNemar p = 0.053, seed-2026 flip; binary tabular 0.9918 vs graph 0.9820; CF R² 0.5362 vs fuel-mean 0.6750; LP 0.1449/0.2434/0.0000 vs country-degree 0.3387; inventory-only 0.7229/0.7340 ± 0.0058; S1 country 0.4198 / owner 0.9213; R-GCN 0.7045), the 6 Phase 11 §0.1 reconciliations + 6 new Phase 12 reconciliations, licence as CC BY 4.0 verified from on-disk Kaggle metadata (with the S4 Code-tab caveat), target venue Frontiers in Energy Research, NOT SUBMITTED, Phase 11 MAJOR REVISION verdict, how to reproduce, how to verify checksums (`sha256sum -c SHA256SUMS.txt`), the deliverable-filename decision, the figures-folder name (`graphs/` per the 66/68/69/71 precedent), the Phase 22 verification-doc difference from the 71 precedent, the not-shipped files, and the residuals with owners. Headline numbers in the README were checked against the notebook/paper and the audit log. PASS.

### Deliverable 21 — `SHA256SUMS.txt` — PASS

SHA-256 checksums computed after all files were final (including this checklist and the README), covering every file in `Alg/` except `SHA256SUMS.txt` itself (a file cannot contain its own hash — standard practice, stated in the README). Verification: `cd Alg && sha256sum -c SHA256SUMS.txt` — **all files report OK** (see §5).

## 2. Headline numbers DOCX↔PDF (71 numbers, 0 real mismatches)

Counts are occurrences in the DOCX text (paragraphs + tables) vs the PDF extracted text (pypdf, whitespace-normalised; minus signs normalised U+2212 → hyphen).

| Number | DOCX | PDF | Verdict |
|---|---|---|---|
| 0.9316 | 23 | 23 | OK |
| 0.9335 | 11 | 11 | OK |
| 0.0072 | 7 | 7 | OK |
| 0.9259 | 10 | 10 | OK |
| 0.9253 | 6 | 6 | OK |
| 0.0055 | 9 | 9 | OK |
| −0.0057 | 6 | 6 | OK |
| −0.0082 | 5 | 5 | OK |
| 0.053 | 7 | 7 | OK |
| 0.0009 | 5 | 5 | OK |
| 0.7058 | 3 | 3 | OK |
| 0.7099 | 2 | 2 | OK |
| 0.9820 | 4 | 4 | OK |
| 0.9837 | 4 | 4 | OK |
| 0.9918 | 7 | 7 | OK |
| 0.9892 | 3 | 3 | OK |
| 0.0015 | 3 | 3 | OK |
| 0.5362 | 9 | 9 | OK |
| 0.5427 | 4 | 4 | OK |
| 0.6750 | 7 | 7 | OK |
| 0.1449 | 6 | 6 | OK |
| 0.2434 | 8 | 8 | OK |
| 0.0000 | 9 | 9 | OK |
| 0.1343 | 6 | 6 | OK |
| 0.3387 | 9 | 9 | OK |
| 0.00103 | 4 | 4 | OK |
| 0.7229 | 12 | 12 | OK |
| 0.7340 | 13 | 13 | OK |
| 0.0058 | 4 | 4 | OK |
| 0.7530 | 7 | 7 | OK |
| 0.6196 | 4 | 4 | OK |
| 0.6283 | 2 | 2 | OK |
| 0.7045 | 7 | 7 | OK |
| 0.4198 | 7 | 7 | OK |
| 0.5477 | 2 | 2 | OK |
| 0.0832 | 2 | 2 | OK |
| 0.9213 | 6 | 6 | OK |
| 0.9243 | 3 | 3 | OK |
| 0.0126 | 2 | 2 | OK |
| 0.9571 | 2 | 2 | OK |
| 0.9140 | 2 | 2 | OK |
| 0.7453 | 4 | 4 | OK |
| 34,936 | 13 | 13 | OK |
| 33,397 | 10 | 10 | OK |
| 43,242 | 6 | 6 | OK |
| 53,578 | 4 | 4 | OK |
| 26,717 | 7 | 7 | OK |
| 6,680 | 10 | 10 | OK |
| 4,036 | 5 | 5 | OK |
| 2,403 | 5 | 5 | OK |
| 1,633 | 3 | 3 | OK |
| 13641491 | 3 | 3 | OK |
| 0.9326 | 0 | 0 | OK (contaminated headline — absent from the paper, correct) |
| 0.9329 | 0 | 0 | OK (contaminated CV — absent, correct) |
| 0.9912 | 0 | 0 | OK (staged binary — absent, correct) |
| 0.0067 | 0 | 0 | OK (wrong gap magnitude — absent, correct) |
| 0.960 | 1 | 1 | OK (Darmanto AUC, never-compare negation — see §3) |
| 0.9235 | 3 | 3 | OK |
| 0.9359 | 3 | 3 | OK |
| 0.9430 | 4 | 4 | OK |
| 0.9302 | 1 | 1 | OK |
| 0.9349 | 2 | 2 | OK |
| 0.9284 | 1 | 1 | OK |
| 0.9169 | 1 | 1 | OK |
| 0.9254 | 1 | 1 | OK |
| 0.0062 | 1 | 1 | OK |
| 0.0021 | 1 | 1 | OK |
| 0.0134 | 2 | 2 | OK |
| 0.3819 | 3 | 3 | OK |

**71 numbers checked, 0 mismatches.** No string-count delta needed resolution by editing in this phase (the Phase 22 record already documents the one known pypdf line-break artefact, "LLM-" / "enriched" — see §3).

## 3. Banned-claim sweep (both paper outputs) — PASS

19 banned claims (Phase 4 §6) + task extras ("6/6 negative", "worse at every seed", "−0.0067", "exactly one kernel", "generalises") checked in their banned forms against the DOCX text and the PDF extracted text (whitespace-normalised counts shown). Result: no banned form appears as a claim. Counts that are non-zero are all in the disclosed, negated, retracted or corrected context, verified by reading each occurrence (matching the Phase 22 record):

- "graph improves fuel classification" / "a real but small gain" / "graph adds +0.0010": 0/0.
- "0.9326" / "0.9329" / "0.0030" (contaminated headline/CV): 0/0/0.
- "plant–country–fuel–owner": 1/1, explicitly labelled FALSE wording ("what makes any 'plant–country–fuel–owner' wording false: the graph is plant–country–owner, and this paper never calls it anything else"). Not a claim.
- "first knowledge graph": 0/0. "first ML on this dataset" / "first machine learning on the WRI": 0/0. The paper's "first" forms are the scoped ones only (first 14-class fuel benchmark from tabular inventory attributes; first plant–country–owner graph construction over the full inventory; first plant–owner link-prediction measurement), each with the Code-tab caveat stated.
- "graph-neural": 0/0. "R-GCN-style": 0/0. "R-GCN" appears only as the learned baseline actually tried (test 0.7045), never as a description of the propagation method.
- "145 times" / "145×": 0/0. The paper uses the precise ~140× / ~236× ratios.
- "split happens before any fitting" / "all statistics fitted on train rows only": 0/0 (as claims about the original notebook; the corrected notebook's train-only/per-fold aggregates are stated as such).
- "LLM-enriched": 1/0 — DOCX 1 is the §6.1(9) deletion record ("no 'LLM-enriched Kaggle copy' (no such source exists)"). PDF count 0 is the pypdf line-break artefact Phase 22 documented: the PDF text has "LLM-" at a line end and "enriched" at the next line start; raw-text search confirms both halves are present in the PDF ("LLM-" present, "enriched" ×1). Not a content difference.
- "stopped maintaining": 2/2 — both deletion/staged-wording records (§2.1: the staged wording "was not verified against a WRI source and is not used here"; §6.1(9) deletion record). Not a claim.
- "(2019/2021)" / "2019/2021": 0/0. Byers is dated 2018 with a March 2021 update throughout.
- "graph helps a little": 0/0.
- "validated" / "externally validated": 0/0.
- "operational": 1/1, negated ("not a graph method and not an operational tool"). Not a claim.
- "plant-classification system" / "ownership-discovery tool": 0/0. "capacity-factor forecaster": 1/1, negated ("it is not a capacity-factor forecaster, and this paper never presents it as one"). Not a claim.
- "90.0%": 0/0. "R² ~0.99" / "~0.99": 0/0. No ranking against Mommert, Darmanto, Hu et al., PowerGraph or weather-driven CF models.
- "0.960 AUC" (Darmanto): 1/1, explicit never-compare negation ("the 0.9918 accuracy must never be compared with Darmanto's 0.960 AUC (different metrics, different class-0 definitions)"). Not a ranking.
- "6/6 negative": 0/0. "worse at every seed": 0/0. Correct: 5/6 negative, seed 2026 flips (+0.0009).
- "−0.0067" / "0.0067": 0/0. Correct gap −0.0057 used throughout.
- "exactly one kernel": 0/0. No kernel count is claimed anywhere.
- "generalises": 3/3 — ALL three are the scoped S1 conclusion with the negative arm in the same sentence ("that benchmark generalises to unseen owners, not to unseen countries" ×2; "owner identity generalises, country identity does not, on these features"). Not an unqualified claim.
- "No duplicates": 0/0 (unqualified form absent; the paper states the exact-duplicates-only scope).
- "90%" appears only scoped ("the 90% target was reached by the tabular model on 14-class fuel (test 0.9316)"). Blended LP 0.1449 is never quoted without the evaluable/degenerate split in the same paragraph.

## 4. Residuals carried (disclosed in the paper's Section 6, not hidden)

- **S4 Kaggle Code-tab live check NOT done** — owner: parent/main agent (needs a live browser). No kernel count claimed anywhere.
- **S2 tuned learned-graph attempt NOT executed** — owner: future work.
- **S3 DistMult LP scorer NOT executed** — owner: future work.
- **S5 10-seed headline NOT computed** — owner: future work (PARTIAL: 6 seeds reported).
- **S6 Holm multiplicity comparison NOT computed** — owner: future work.
- **S7 leave-one-region-out NOT run** — owner: future work.
- **S8 per-class F1 bootstrap CIs NOT computed** — owner: future work (PARTIAL: F1s with n reported).
- **S9 hop/feature ablation NOT run** — owner: future work.
- **Second-inventory external validation NOT done** — owner: future work.
- **Test set spent on selection — CANNOT-FIX, disclosed.** The original notebook selected its kept model on test accuracy; the procedure cannot be retroactively un-spent, and no new held-out data exists.
- **One stderr warning in the delivered notebook (carried, not fixed):** cell 28's sklearn `UndefinedMetricWarning` — pre-existing in the corrected notebook, a warning, not an error.
- **M8 exception (carried, documented):** the CSV identifier `rgcn_message_passing` is kept in the notebook and `results_summary.csv` for value-identity; the SGC-style rename is applied in the report and paper only.
- **The 6 Phase 11 §0.1 reconciliations + 6 new Phase 12 reconciliations** are recorded in the README, not silently repaired — notably the −0.0067 → −0.0057 gap correction, the seed-2026 flip, the inventory-only CV std ±0.0058 vs ±0.0055 (HGB refit jitter), the attempt-1 figures-directory failure, and the N3 lr=0.05 diagnostic dropped.

## 5. Originals integrity — PASS

`md5sum -c working/72/pre_run_md5.txt` run from `~/workspace/kaggle-original/72-wri-power-plant-kg/` (snapshot paths are relative to that directory): **27/27 OK, 0 FAILED.**
`md5sum -c working/72/post_run_md5.txt`: **28/28 OK, 0 FAILED.** No original file was modified, overwritten or deleted. Nothing was submitted, published or modified on Kaggle/GitHub.

## 6. Not shipped (recorded, not hidden)

- The unexecuted source notebook `72-final.ipynb` from `working/72/final/` (103,227 B, md5 `9981e24008de10c7b7c84a93f84f4649`) and the Phase 3 corrected notebook `72-corrected.ipynb` from `working/72/` (111,801 B, md5 `7be715a8a237764e8e12dbe547ac4ac8`) — the executed copy is the deliverable.
- Working artefacts `build_paper72.py`, `crosscheck72.py`, `build_final.py`, `run_final.py`, `inject_final_figures.py`, `phase12_s1_grouped.py`, `build_corrected.py` and `Project_Final_Report.html` (the WeasyPrint intermediate) — all remain in `working/72/` and `working/72/final/`, unedited.
- The Phase 12 execution logs (`phase12_run_final_log.txt`, `phase12_s1_grouped_log.txt`) and the `final/run/` directory (run notebook, `data` symlink, run figures, run CSV) — all remain in `working/72/final/`, unedited.
- The `__pycache__/` directory in `working/72/`.
- The `data` symlink in `final/run/` (points outside the delivery tree to `~/workspace/kaggle-original/72-wri-power-plant-kg/data` — never shipped; the dataset is not part of the delivery).
- The raw dataset files (`power_plants.csv`, `data_raw_wri.csv`) — never shipped; the delivery carries results and audit evidence only.
- Nothing was excluded for carrying a wrong number.

## 7. Section 18 label — VERIFIED WITH LIMITATIONS (confirmed)

**VERIFIED WITH LIMITATIONS.** The notebook executes clean (38/38, 0 errors, 90.8 s), MUST-FIX 12/12 done + M8 DONE-with-documented-exception, S1 executed with numbers (country-grouped 0.4198, owner-grouped 0.9213), the paper cross-checks 0 mismatches over 116 tokens in Phase 22 and 0 mismatches over 71 numbers in this phase's spot-check, the banned-claim sweep is clean, the licence is verified from on-disk Kaggle metadata + README + 3 web sources, all headline numbers reproduce exactly (delta 0.0000 at 4 dp across three independent runs), and this phase's QC found 0 failures. NOT fully VERIFIED because (1) S4 Kaggle Code-tab live check not done (needs a live browser), (2) S2/S3/S5/S6/S7/S8/S9 not executed (S5/S8 partial only), (3) no second-inventory external validation, (4) the test set was already spent on selection in the original notebook (CANNOT-FIX, disclosed), (5) the Phase 11 consolidated verdict remains MAJOR REVISION and the paper is unsubmitted, and (6) the two carried minor items (cell-28 stderr warning; M8 CSV identifier exception). Full justification in §4 above and in the README.
