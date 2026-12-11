# Phase 22 verification record — Project 72

Date: 9 Dec 2026. Worker: Phase 22 (journal paper, DOCX + PDF).
Working directory: `~/workspace/master-research-audit/working/72/`.
Deliverables in `final/`.

## 1. Deliverables

| File | Size (B) | md5 | sha256 |
|---|---|---|---|
| `final/Project_Final_Report.docx` | 1,632,784 | `0f11a49ebf3b010619fc43362070d04e` | `23416351f9aeb5b4976e3f4f0c891d58e05068b7fb25d53798c233d5eb681d6b` |
| `final/Project_Final_Report.pdf` | 1,927,651 | `8ef2d2b0c3b349e0e35746df671f44d8` | `6a2a3b592cc3c151f1199adb1fb7eb89d805626cd4c89293b55d06dd26127bb7` |
| `final/build_paper72.py` | 86,397 | `312afd8a2c82f895678566ca7c49d5c1` | — |
| `final/crosscheck72.py` | 6,430 | `5d86ffc49819871f2f1d62e3d4cd6b0c` | — |
| `final/phase22_crosscheck.md` | (this record's companion) | — | — |
| `final/Project_Final_Report.html` | intermediate (WeasyPrint input) | — | — |

Build: `python3 build_paper72.py` — single content model (one CONTENT
list) renders DOCX (python-docx) and PDF (HTML + WeasyPrint 70.0 at
`~/workspace/.venv-weasyprint/bin/weasyprint`) from the same source.
Pattern follows `working/71/final/build_paper71.py` (same styles,
margins, table shading, footer; A4 in both outputs).

## 2. Paper facts

- Title used: the Phase 11 §4.7 proposed title (identical to the
  REPORT-corrected.md title): "A Plant–Country–Owner Knowledge Graph
  over the WRI Global Power Plant Inventory: A Leakage-Audited
  Tabular-vs-Graph Benchmark".
- Framing: the Phase 11 §6 contribution sentence, used verbatim in the
  Abstract (with the −0.0057 correction, inventory-only number, seed
  flip, baselines and R-GCN result).
- Target venue: Frontiers in Energy Research (Smart Grids). Fallback:
  Journal of Applied Science and Engineering (Tamkang). Stretch:
  NeurIPS 2024 Datasets & Benchmarks (only after S1/S2/S3). Second
  fallback: Energies (MDPI). Licence: CC BY 4.0 (datasetId 13641491,
  owner samyakrajbayar).
- Status: NOT SUBMITTED (title note in both outputs; running footer in
  both outputs).
- Word count: 10,403 (build-script count incl. tables, captions, refs).
- Sections: 14 (Title, Abstract, Keywords, §1 Introduction, §2 Data,
  §3 Methods, §4 Results, §5 Discussion, §6 Limitations,
  §7 Reproducibility, §8 Conclusion, §9 Data/Code Availability,
  §10 Acknowledgements, References).
- Tables: 7. Figures: 15 (fig01–fig14 incl. fig13b), all at 300 dpi,
  each with figure number, caption and n. References: 23 (Phase 4 §8
  approved set ONLY, verified verbatim against REPORT-corrected.md
  §12 — 0 mismatches after the quote fix, §4).
- PDF: 31 pages, A4. Page 1 visually inspected (rendered PNG): title,
  author, venue line, NOT SUBMITTED box, Abstract, footer all correct.

## 3. Verification performed

- Pre-write numeric sweep against REPORT-corrected.md, final CSVs,
  Phase 12 arm JSONs and audit JSONs; every task-listed number traced;
  no non-verbatim token unresolved at build time (see
  phase22_crosscheck.md §6).
- DOCX↔PDF cross-check (`crosscheck72.py`, exit 0): 116 required-token
  checks, all present in both outputs with identical counts; 0 missing;
  0 count deltas. Table 1 verified cell-by-cell against
  final/results_summary.csv. References verified string-by-string
  against REPORT-corrected.md §12. Placeholder sweep 0.
- Banned-claim sweep (Phase 4 §6 list of 19 + task extras): 6 hits,
  each reviewed and resolved as an explicit negation or deletion
  record (see phase22_crosscheck.md §4). Clean for 0.9326, 0.9329,
  0.9912 (staged), −0.0067, "6/6 negative", "worse at every seed",
  "145×", "R-GCN-style", "graph-neural", "90.0%", weather-driven
  R² ~0.99, "exactly one kernel", "(2019/2021)", "validated",
  "externally validated".
- M8 exception stated (§3.1, Table 1 note): CSV identifier
  `rgcn_message_passing` kept for value-identity; paper calls the
  method SGC-style and states the identifier's true meaning.

## 4. Deviations and fixes during this phase (recorded, not hidden)

1. Build-script path bug (twice): FIGDIR/DOCX_OUT/PDF_OUT/HTML were
   joined under `final/` although the script lives in `final/`
   (BASE); fixed to join under BASE; rebuilt clean.
2. Reference quote style: first verbatim check showed 22 apparent
   mismatches — straight quotes in REPORT-corrected.md vs curly quotes
   in the build script; no author/title/year/venue/DOI/URL differed.
   Fixed REFS to straight quotes; rebuilt; re-check 0 mismatches.
3. Cross-check "LLM-enriched" PDF count 0 is a pypdf line-break
   artefact ("LLM-" / "enriched" across a line break); the phrase is
   present in the PDF (verified by raw-text search). Not a content
   difference.

## 5. What was NOT done (residuals for Phases 13/14/15)

- Phase 13 (final structure): the Alg/ folder, README,
  SHA256SUMS.txt and ZIP packaging were NOT built — this phase
  delivered the paper + build/cross-check artefacts in `final/` only.
  SHA-256 hashes above are recorded here for the Phase 13 packager.
- Phase 14 (quality control): no independent QC pass beyond this
  phase's own cross-check; the coordinator's spot-check is still open.
- Phase 15 (delivery): no delivery step taken.
- Open audit items carried forward (unchanged from Phase 12): S4
  Kaggle Code-tab live check (needs a live browser — stated in the
  paper, §3/§5/§6/§8); S2 tuned learned-graph attempt; S3 DistMult
  LP scorer; S5 10-seed headline; S6 Holm multiplicity comparison;
  S7 leave-one-region-out; S8 per-class F1 bootstrap CIs; S9
  hop/feature ablation; second-inventory external validation.
- No notebook was executed in this phase; no original file was
  modified; nothing was submitted, published or publicly modified.
