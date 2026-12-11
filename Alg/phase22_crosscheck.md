# Phase 22 cross-check — Project 72 (DOCX ↔ PDF numeric cross-check)

Date: 9 Dec 2026. Worker: Phase 22. Script: `final/crosscheck72.py`
(extracts DOCX text with python-docx, PDF text with pypdf, normalises
unicode dashes/minus/±/×/≤/→/² and whitespace, then compares).

Outputs checked:
- `final/Project_Final_Report.docx` — 1,632,784 B, md5 `0f11a49ebf3b010619fc43362070d04e`
- `final/Project_Final_Report.pdf` — 1,927,651 B, 31 pages, A4,
  md5 `8ef2d2b0c3b349e0e35746df671f44d8`
- DOCX chars 68,571; PDF chars 73,132 (difference is the running footer
  on all 31 PDF pages plus PDF text-extraction spacing, not content).

## 1. Required-token check — 0 missing, 0 count deltas

Every required numeric token (116 checks in the script, covering the full
task list) is present in BOTH outputs with IDENTICAL occurrence counts.
Headline tokens (docx = pdf counts): 0.9316 (23), 0.9335 (11), 0.0072 (7),
0.9259 (10), 0.9253 (6), 0.0055 (9), −0.0057 (6), −0.0082 (5), McNemar
0.053 (7), seed-2026 +0.0009 (5), 5 of 6 (5), LR 0.7058/0.7099,
binary graph 0.9820/0.9837, tabular binary 0.9918/0.9892 ± 0.0015,
CF R² 0.5362/0.5427, fuel-mean 0.6750, LP 0.1449/0.2434/0.0000
(n = 4,036/2,403/1,633; MRR 0.1343; country-degree 0.3387; random
0.00103), inventory-only 0.7229/0.7340 ± 0.0058 (Phase 9 ± 0.0055 also
stated), cf2017 alone 0.7530, macro-F1 0.6196/0.6283, R-GCN 0.7045,
S1 country-grouped 0.4198/0.5477 ± 0.0832, owner-grouped 0.9213/0.9243
± 0.0126, USA+China 0.9571 vs rest 0.9140, Africa 0.7453, all 14
per-class F1s with n, all CV fold values, all bootstrap CIs, both
learning curves, dataset/graph counts (34,936 / 33,397 / 43,242 /
53,578 / 26,717 / 6,680), datasetId 13641491.

**Mismatches: 0. Every flagged delta: none — no token differed in count
between DOCX and PDF, so nothing had to be resolved by editing.**

## 2. Table 1 vs final/results_summary.csv — exact

DOCX Table 1 (7 rows + header) checked cell-by-cell against
`final/results_summary.csv`: test scores identical for all 7 rows
(0.7058, 0.9316, 0.9259, 0.9820, 0.5362, 0.1449, 0.2434); CV means/stds
identical for the 5 CV'd rows (0.7099 ± 0.0062, 0.9335 ± 0.0072,
0.9253 ± 0.0055, 0.9837 ± 0.0021, 0.5427 ± 0.0134). (CSV stores the
binary test as 0.982; the paper prints 0.9820 — same value, 4 dp.)

## 3. References verbatim — 0 mismatches (after one fix)

DOCX references [1]–[23] compared string-by-string with
REPORT-corrected.md §12. First pass: 22 apparent mismatches, all one
cause — straight double quotes (") in REPORT-corrected.md vs curly
quotes (“ ”) in the build script. No author, title, year, venue, DOI or
URL differed. Fix: REFS entries in `build_paper72.py` changed to
straight quotes; paper rebuilt; re-check: **23/23 identical, 0
mismatches**. No reference outside the Phase 4 §8 approved set of 23
is cited; no author initials were invented.

## 4. Banned-claim sweep — 6 hits, all reviewed and resolved as negations / deletion records

Sweep patterns: Phase 4 §6 list of 19 + task extras. Clean (0 hits):
0.9326, 0.9329, 0.9912 (staged binary), −0.0067 / 0.0067, "6/6 negative",
"worse at every seed", "145 times" / "145×", "R-GCN-style",
"graph-neural", "90.0%", "R² ~0.99" / "~0.99", "exactly one kernel",
"(2019/2021)", "validated", "externally validated".
Hits found and resolved (each appears in BOTH outputs unless noted):

| # | Hit | Count docx/pdf | Resolution |
|---|---|---|---|
| 1 | "0.960 AUC" (Darmanto) | 1 / 1 | §4.4 explicit never-compare negation: "the 0.9918 accuracy must never be compared with Darmanto's 0.960 AUC (different metrics, different class-0 definitions)". Not a ranking. Same construction as Phase 12's report. RESOLVED. |
| 2 | "plant–country–fuel–owner" | 1 / 1 | §3.1, explicitly labelled FALSE wording: "what makes any 'plant–country–fuel–owner' wording false: the graph is plant–country–owner". Not a claim. RESOLVED. (The hyphenated pattern is the same single occurrence after normalisation.) |
| 3 | "LLM-enriched" | 1 / 0* | §6.1(9) deletion record: "no 'LLM-enriched Kaggle copy' (no such source exists)". Not a claim. *PDF count 0 is a pypdf line-break artefact: the PDF text has "LLM-" at a line end and "enriched" at the next line start, so the normalised string is "LLM- enriched". The phrase IS in the PDF (verified by raw-text search). RESOLVED. |
| 4 | "stopped maintaining" | 2 / 2 | §2.1 staged-wording record ("was not verified against a WRI source and is not used here") and §6.1(9) deletion record. Not a claim. RESOLVED. |
| 5 | "operational" | 1 / 1 | Abstract negation: "not a graph method and not an operational tool". Not a claim. RESOLVED. |

"90%" appears only scoped ("the 90% target was reached by the tabular
model on 14-class fuel (test 0.9316)"). Blended LP 0.1449 is never
quoted without the evaluable/degenerate split in the same paragraph.
"R-GCN" appears only as the learned baseline actually tried (test
0.7045), never as a description of the propagation method. "generalises"
appears once, in the scoped S1 conclusion ("generalises to unseen
owners, not to unseen countries") with both arms and deltas in the same
sentence. "first" appears only in the scoped forms (first 14-class fuel
benchmark from tabular inventory attributes; first plant–country–owner
graph construction over the full inventory; first plant–owner
link-prediction measurement), each with the Code-tab caveat stated.

## 5. Structure checks

- 14 sections present in both outputs: Title, Abstract, Keywords,
  §1 Introduction, §2 Data, §3 Methods, §4 Results, §5 Discussion,
  §6 Limitations, §7 Reproducibility, §8 Conclusion, §9 Data/Code
  Availability, §10 Acknowledgements, References (13 H1 headings in
  the DOCX: Abstract, Keywords, §1–§10, References; Title is the
  title block).
- "NOT SUBMITTED": DOCX title note + DOCX footer (verified in the
  footer XML text); PDF 32 occurrences (title note + running footer on
  all 31 pages).
- Figures: 15 figure blocks in the build; DOCX inline shapes = 15;
  captions "Figure 1"–"Figure 14" (14) + "Figure 13b" present in both
  outputs. All 15 source PNGs PIL-verified 300 dpi (299.9994).
  (pypdf lists the document's 15 image XObjects on every page — a
  pypdf reporting quirk — so PDF image counts were not used as the
  figure count; the count rests on the build + DOCX shapes + captions.)
- Tables: 7 in both outputs. References: 23 in both outputs.
- Placeholder sweep: TODO 0, FIXME 0, "placeholder" 0, TBD 0 in both
  outputs.
- Page 1 of the PDF rendered to PNG and visually inspected: title,
  author, venue line, NOT SUBMITTED box, Abstract and footer all
  render correctly; no clipping.

## 6. Pre-write numeric sweep (before building)

Every task-listed number was traced to its source before writing:
REPORT-corrected.md (§1, §3, §7, §8, §10), final/results_summary.csv,
final/phase12_s1_grouped.json, phase5_6_results.json (baselines,
paired tests, bootstrap CIs, per-class F1s), phase9_10_results.json
(inventory-only, CF per-fuel, seeds, slices, sensitivity, R-GCN),
phase12_verification_log.md. No non-verbatim token remained
unresolved at build time. One deliberate non-verbatim choice, stated
in the paper (§4.5, Table 5 note): inventory-only CV std uses the
final notebook's own ±0.0058, with Phase 9's ±0.0055 noted as
HistGradientBoosting refit jitter. The M8 exception is stated in
§3.1 and Table 1: the CSV identifier `rgcn_message_passing` is kept
in the notebook/CSV for value-identity; the paper calls the method
SGC-style and states the identifier's true meaning wherever mentioned.
