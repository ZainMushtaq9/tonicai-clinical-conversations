# Verification Checklist — Project 71: TonicAI Synthetic Clinical Conversations

- **Project:** 71 — A Classical-Machine-Learning Benchmark on Synthetic Clinical Conversations: Renderer Collapse, Evidence-Grounded Extraction, and Counterfactual Instability (`TonicAI/synthetic_clinical_conversations`)
- **Phase:** 14 — Final Quality Control (Phases 13/14/15 worker, 9 December 2026)
- **Delivery folder:** `~/workspace/master-research-audit/Project_71_TonicAI_Clinical_Conversations/Alg/`
- **Sources verified against:** `~/workspace/master-research-audit/working/71/final/` (executed final notebooks, Phase 22 DOCX/PDF, REPORT-corrected.md, CSVs, JSONs, `phase12_verification_log.md`, `phase22_crosscheck.md`, figures) and `~/workspace/master-research-audit/working/71/` (phase audit docs, `pre_run_md5_canonical.txt`, `pre_run_md5_duplicate.txt`, `phase12_reexec_final_log.txt`, `phase12_reexec_alt_final_log.txt`); live project folders `~/workspace/kaggle-original/71-tonic-clinical-conversations/` and `~/workspace/kaggle-original/71-tonicai-clinical-conversations/` for the originals check.
- **Method:** every check below was run programmatically against the Alg/ copies on 9 December 2026 (nbformat + Python `tokenize`/`ast` for the notebooks; PIL for the PNGs; python-docx and `pdftotext`/`pdfinfo`/`pdfimages` for DOCX/PDF; md5/sha256 for byte-identity; CSV parser for row counts). No check result below is asserted from memory.

## 1. Per-deliverable QC results

### Deliverable 1 — Final notebook (canonical): `71-final.ipynb` — PASS

| Check | Result |
|---|---|
| Opens (JSON parse) | PASS — parses cleanly, nbformat 4.5 |
| Cell count / types | PASS — **46 cells, all code; 0 markdown cells** |
| Comments (programmatic count) | PASS — **0 comment tokens** (Python `tokenize`, all 46 cells); **0 source lines containing `#`** |
| Docstrings | PASS — **0 docstring-expression statements** (AST check) |
| Execution counts | PASS — **1–46 sequential, 0 error outputs**. This is the **executed** copy (the 66/68/69 precedent). |
| Inline images | PASS — **13 inline images**, all the 300-dpi saved PNGs (injected by `inject_final_figures.py` from the headless run, which stored none; see §4 reconciliation 12) |
| Byte-identical to the Phase 12 executed notebook | PASS — md5 `1905a3746e26cbb964b568b17d29bcac`, identical to `working/71/final/71-final-executed.ipynb`; size 2,777,836 bytes |
| Execution evidence | Phase 12 delivered run (attempt 3): `phase12_reexec_final_log.txt` — "status: SUCCESS / runtime_seconds: 513.1 / execution_counts: [1..46] / errors: [] / inline_png_outputs: 0". Attempt 1 failed at cell 41 on a removed sklearn `cv="prefit"` option and a group-counted split size (fixed with manual Platt/isotonic calibration and a 90-scenario calibration split, rebuilt, re-run from scratch); attempt 2 SUCCESS 486.9 s, discarded after figure titles were wrapped to two lines and re-run from scratch as attempt 3 — no stitching. See `phase12_verification_log.md`. |
| Stderr outputs | PASS — **0 stderr outputs** in the notebook. |
| Re-execution in this phase | **NOT performed, by design** — the notebook already passed its full clean-kernel delivered run in Phase 12 (513.1 s, 0 errors). A re-execution is not required by the Phase 13/14/15 task and was not repeated here. The unexecuted source (`71-final.ipynb` in `working/71/final/`, 96,700 B, md5 `0dd6e3953813335eb8b6834eb5bb25e0`) was deliberately **not** shipped. |
| Run-notebook comparison | The headless run notebook `working/71/final_run/71-final-run.ipynb` (attempt 3, 513.1 s, 0 inline PNGs) has identical cell sources and identical stream text in every cell; the shipped copy differs only by the 13 injected 300-dpi figure outputs (10 cells gain exactly one image output each). |

### Deliverable 2 — Final notebook (duplicate arm): `71-alt-final.ipynb` — PASS

| Check | Result |
|---|---|
| Opens (JSON parse) | PASS — parses cleanly, nbformat 4.5 |
| Cell count / types | PASS — **36 cells, all code; 0 markdown cells** |
| Comments (programmatic count) | PASS — **0 comment tokens** (Python `tokenize`, all 36 cells); **0 source lines containing `#`** |
| Docstrings | PASS — **0 docstring-expression statements** (AST check) |
| Execution counts | PASS — **1–36 sequential, 0 error outputs**. This is the **executed** copy. |
| Inline images | PASS — **10 inline images**, all the 300-dpi saved PNGs (injected; the headless run stored none) |
| Byte-identical to the Phase 12 executed notebook | PASS — md5 `061bf0b2d3d3a21603e58b58994f896f`, identical to `working/71/final/71-alt-final-executed.ipynb`; size 2,603,827 bytes |
| Execution evidence | Phase 12 delivered run (attempt 2): `phase12_reexec_alt_final_log.txt` — "status: SUCCESS / runtime_seconds: 283.9 / execution_counts: [1..36] / errors: [] / inline_png_outputs: 0". Attempt 1 SUCCESS 261.1 s, discarded after the same figure-title fix and re-run from scratch as attempt 2. |
| Stderr outputs | PASS — **0 stderr outputs** in the notebook. |
| Re-execution in this phase | **NOT performed, by design** — same reason as Deliverable 1. The unexecuted source (`71-alt-final.ipynb` in `working/71/`, 69,475 B, md5 `f97288f400d0982bc371bcb441540b7e`) was deliberately **not** shipped. |
| Source-location note | The task brief placed the duplicate executed copy at `working/71/71-alt-final-executed.ipynb`; the file actually lives in `working/71/final/71-alt-final-executed.ipynb` — that is the copy shipped here. The unexecuted source lives in `working/71/` root. Recorded in the README. |
| Cosmetic residual (carried, not fixed) | Executed cell 29 prints a stale figure path (the file is saved correctly) — Phase 12 cosmetic residual, unchanged. |

### Deliverable 3 — `Project_Final_Report.docx` — PASS

| Check | Result |
|---|---|
| Opens (python-docx) | PASS — 249 paragraphs, 12 tables, 23 inline shapes |
| Sections | PASS — **14/14** present: Title block + 13 Heading 1s (Abstract, Keywords, 1. Introduction, 2. Related Work, 3. Research Gap and Contributions, 4. Materials and Methodology, 5. Experimental Setup, 6. Results, 7. Discussion, 8. Limitations and Threats to Validity, 9. Ethical Considerations, 10. Conclusion and Future Work, References). |
| Figures embedded | PASS — **23** inline shapes |
| Figure captions | PASS — Figure 1.–Figure 13. and Figure D1.–Figure D10. each once (Phase 22 record; spot-verified here: Figure 1., Figure 13., Figure D1., Figure D10. each ×1) |
| Table captions | PASS — Table 1.–Table 12. each once (Phase 22 record; spot-verified here: Table 1., Table 12. each ×1) |
| References | PASS — **22** reference-entry paragraphs ([1]–[22]) |
| Key numbers | PASS — 65-number DOCX↔PDF spot-check, 0 mismatches (see §2). Headline counts in the DOCX (paragraphs + tables): 0.5267 ×13, 0.165 ×19, 0.6915 ×16, 0.9556 ×22, 0.9403 ×10, 0.818 ×8, 0.9203 ×8, 0.404 ×9. |
| Licence + status | PASS — "Apache-2.0" ×7 (6 in the full qualified form "Apache-2.0 per the dataset card shipped with the files, not confirmed from the fetched Hugging Face page text", 1 in a reference-entry paraphrase); "NOT SUBMITTED" ×4 in body text |
| Banned-claim sweep | PASS — see §3 (all non-zero occurrences negated, retracted, or in a disclosed-correction context) |
| Byte-identical to Phase 22 DOCX | PASS — md5 `af5c780030e91205e79f3a8becce1d2d`; size 3,131,731 bytes |

**Note on word counts:** the Phase 22 record is 14,214 words (content model). This phase's python-docx count is 14,236 words (paragraphs + tables, Python `split()`) — a 22-word counting-method difference (table-cell splitting), not a content difference; the key-number counts above match the Phase 22 record exactly (see §2 for the DOCX↔PDF agreement).

### Deliverable 4 — `Project_Final_Report.pdf` — PASS

| Check | Result |
|---|---|
| Pages | PASS — **44 pages** A4 (WeasyPrint 70.0; `pdfinfo` Page size 595.276 × 841.89 pts) |
| Embedded images | PASS — **23 unique embedded images** (`pdfimages -list`: 23 rows of type `image`, 23 distinct object IDs; the 23 additional `smask` entries are the images' alpha masks, not figures; rendered at 400–750 ppi) |
| Sections | PASS — **14/14** present in the extracted text (title text, Abstract, Keywords, "1. Introduction" … "10. Conclusion", References) |
| Figure / table captions | PASS — all 23 figure captions and all 12 table captions present in the extracted text (Phase 22 record) |
| Key numbers | PASS — 65-number DOCX↔PDF spot-check, 0 mismatches (see §2); every one of the 65 numbers occurs the same number of times in both outputs |
| Licence + status | PASS — "Apache-2.0" ×7; qualified licence form ×6 after whitespace normalisation (the other occurrences split across line breaks in the raw extraction — see §2 artefact note); "NOT SUBMITTED" ×48 in whitespace-normalised extraction (4 body + 44 running footers) |
| Banned-claim sweep | PASS — see §3 |
| Byte-identical to Phase 22 PDF | PASS — md5 `dac05f79d4316d51268a4598e45f1c05`; size 3,734,198 bytes |

**Note on word counts:** `pdftotext` on the PDF repeats the running header/footer on every page, so a raw PDF word count exceeds the DOCX count. Counting/extraction artefact only; key-number counts are identical in both outputs. Not a QC failure.

### Deliverable 5 — `graphs/` (23 PNGs) — PASS

| Check | Result |
|---|---|
| Count | PASS — **23 PNGs** (fig01–fig13 canonical + dup_fig01–dup_fig10 duplicate arm) |
| Resolution | PASS — **all 300 dpi** (PIL reports 299.9994 dpi for every file; pixel sizes 4,500×1,500 down to 2,400×1,200) |
| Byte-identity | PASS — **all 23 md5-identical** to the Phase 12 verified figures in `working/71/final/figures/` |
| Figure list | fig01 domain; fig02 encounter; fig03 utterances; fig04 length; fig05 noise; fig06 clean/noisy; fig07 model bars; fig08 learning curve; fig09 collapse; fig10 KG per type; fig11 seed range; fig12 calibration; fig13 stability; dup_fig01 domain distribution; dup_fig02 encounter distribution; dup_fig03 utterance counts; dup_fig04 transcript word counts; dup_fig05 symptom frequency; dup_fig06 condition frequency; dup_fig07 medication frequency; dup_fig08 noise features; dup_fig09 CV comparison; dup_fig10 confusion matrix. |
| Cosmetic residual (carried, not fixed) | fig05 legend slightly overlaps one rotated x-tick label (no bar hidden) — Phase 12 cosmetic residual, unchanged. |

### Deliverable 6 — `REPORT-corrected.md` — PASS

| Check | Result |
|---|---|
| Size / lines | PASS — 63,655 B; 374 lines (matches the Phase 12 record exactly) |
| Byte-identical to source | PASS — md5 `e51773f8ae4c3d3d699edca44a650989`, identical to `working/71/final/REPORT-corrected.md` |
| Placeholders | PASS — 0 placeholders (Phase 12 record; file byte-identical) |
| References | PASS — 22 references (Phase 12 record); "NOT SUBMITTED" present; target Journal of Biomedical Informatics, fallback JAMIA, stretch npj Digital Medicine (only after S2 and S4) |

### Deliverables 7–9 — CSVs — PASS

| File | Result |
|---|---|
| `results_summary.csv` | PASS — 1,214 B, **12 data rows + header** (7 classifier rows + 2 fix-arm rows + 3 KG rows), provenance column present on every row (`phase12_final_run_2026-12-09`); md5 `fbfbc524114935f5f100674402cdd720`, byte-identical to source |
| `results_summary_duplicate.csv` | PASS — 733 B, **5 data rows + header** (LogReg, LinearSVC, ComplementNB, RandomForest, tuned LogReg C=10; tuned test 0.9556 tied exactly with LinearSVC), provenance column present on every row (`phase12_alt_final_run_2026-12-09`); md5 `baab02d26918429d448a57af83982c8c`, byte-identical |
| `extraction_results_duplicate.csv` | PASS — 1,470 B, **15 data rows + header** (3 evaluation sets × 5 fact types; precision, recall, F1, TP, FP, FN), provenance column present on every row (`phase12_alt_final_run_2026-12-09`); md5 `de69195091338feb3e0faa00e02ca41d`, byte-identical |

### Deliverables 10–19 — Arm JSONs + CSVs — PASS

| File | Result |
|---|---|
| `phase12_s1_canonical.csv` | PASS — 526 B, **10 data rows + header** (10 fold-seeds; winner column: LogReg 6, LinearSVC 3, ComplementNB 1, MNB 0); md5 `586fd1dff46cff63da5d31a55ef34089`, byte-identical |
| `phase12_s1_duplicate.csv` | PASS — 383 B, **10 data rows + header** (10 split-seeds; tuned LogReg C=10 and LinearSVC C=1 test accuracy per seed); md5 `d1326a7fa2132772df8cf80ca3000894`, byte-identical |
| `phase12_s1_canonical.json` | PASS — 2,673 B, valid JSON; keys `method`, `seeds`, `rows`, `wins`, `means`, `sample_stds`; md5 `65d89b99d920ec25ebece2c7af8ec1e2`, byte-identical |
| `phase12_s1_duplicate.json` | PASS — 2,482 B, valid JSON; keys `method`, `seeds`, `rows`, `LogisticRegression_C10_mean` (0.9489), `LogisticRegression_C10_sample_std`, `LinearSVC_C1_mean`; md5 `a4d4386e6e1937eacb92da8dea2af794`, byte-identical |
| `phase12_bootstrap.json` | PASS — 2,021 B, valid JSON; keys `method`, `results`; md5 `3e386e8a87909f204f88d06e5c8eaf37`, byte-identical |
| `phase12_s3.json` | PASS — 1,258 B, valid JSON; keys `method`, `results` (delex + gold-concept ceiling); md5 `a9a036003919edb4b53851b0935ece19`, byte-identical |
| `phase12_s5.json` | PASS — 12,083 B, valid JSON; keys `method`, `results` (calibration: uncalibrated / Platt / isotonic Brier); md5 `b6d4e1298fb6dad6ee39809414e436fe`, byte-identical |
| `phase12_s6.json` | PASS — 2,689 B, valid JSON; keys `method`, `pairs`, `holm`; md5 `d652c2f73033302a58a0786c9671682a`, byte-identical |
| `phase12_s9.json` | PASS — 3,347 B, valid JSON; keys `method`, `per_class`, `by_domain`, `by_difficulty`; md5 `3459d490fd78589bb39933db562bcd4f`, byte-identical |
| `phase12_arms_summary.json` | PASS — 23,358 B, valid JSON; keys `s1_canonical`, `bootstrap`, `s6_pairs`, `s6_holm`, `s9_per_class`, `s9_by_domain` (+ S3/S5 arms); md5 `72e2e22ffbc7912335427c796ec8baf4`, byte-identical |

### Deliverables 20–28 — Phase audit docs — PASS (all byte-identical to sources)

| File | Size (B) | md5 | Result |
|---|---|---|---|
| `phase2_dataset_audit.md` | 26,606 | `870d28e160933818ca7fbf15d072b617` | PASS |
| `phase3_code_audit.md` | 32,976 | `d7890684778d4617a3693843a7d5335d` | PASS |
| `phase4_novelty.md` | 96,692 | `46314fea953fd6464b19f02c9b41f96a` | PASS |
| `phase5_6_model_validation.md` | 61,043 | `55a3b1384c350f617fe5d37ed7ac6b9e` | PASS |
| `phase7_8_graphs_consistency.md` | 45,323 | `6f693a0e1ed2ed6bb3a607b8aea795f2` | PASS |
| `phase9_10_domain_robustness.md` | 52,443 | `060d383b415eb615b9acb1368963367b` | PASS |
| `phase11_reviewer_simulation.md` | 123,984 | `0d78a7b6d1ef3c36816e264ab5e1b011` | PASS |
| `phase12_verification_log.md` | 26,334 | `75a1901b0c9f7f8fb7a4a9aa87fb9b88` | PASS |
| `phase22_crosscheck.md` | 21,952 | `94682d08396cc3d9e2932ff9cb0fe71b` | PASS |

### Deliverable 29 — `README.md` — PASS

Delivery index: what each file is, headline results with their qualifications (LinearSVC CV 0.5267 ± 0.0226 / val 0.165 [0.115, 0.220] vs 0.12 majority, difference CI includes zero; KG 0.6915 [0.6643, 0.7183], medications 0.9203 vs symptoms 0.404; duplicate tuned LogReg 0.9403 / 0.9556 tied exactly with LinearSVC, val-clean 0.30 [0.21, 0.39], drop 0.6556; S1 10-seed means 0.5355/0.5308/0.5250/0.4527, wins 6/3/1/0; S3 delex + ceiling both collapse; S5 calibration does not transfer; S6 statistically tied; S9 routine_followup F1 0.0), the 12 Phase 12 reconciliations, licence as "Apache-2.0 per the dataset card, not confirmed from the fetched HF page text" ONLY, target venue Journal of Biomedical Informatics, NOT SUBMITTED, Phase 11 MAJOR REVISION verdict, how to reproduce, how to verify checksums (`sha256sum -c SHA256SUMS.txt`), the deliverable-filename decision, the figures-folder name (`graphs/` per the 66/68/69 precedent), the duplicate-notebook source-location correction, the not-shipped files, and the residuals. Headline numbers in the README were checked against the notebook/paper and the audit log. PASS.

### Deliverable 30 — `SHA256SUMS.txt` — PASS

SHA-256 checksums computed after all files were final (including this checklist and the README), covering every file in `Alg/` except `SHA256SUMS.txt` itself (a file cannot contain its own hash — standard practice, stated in the README). Verification: `cd Alg && sha256sum -c SHA256SUMS.txt` — **all files report OK** (see §5).

## 2. Headline numbers DOCX↔PDF (65 numbers, 0 real mismatches)

Counts are occurrences in the DOCX text (paragraphs + tables) vs the PDF extracted text (`pdftotext -layout`). Minus signs were normalised (U+2212 → hyphen) before counting.

| Number | DOCX | PDF | Verdict |
|---|---|---|---|
| 0.5267 | 13 | 13 | OK |
| 0.0226 | 9 | 9 | OK |
| 0.165 | 19 | 19 | OK |
| 0.5211 | 4 | 4 | OK |
| 0.0313 | 1 | 1 | OK |
| 0.1950 | 2 | 2 | OK |
| 0.5189 | 5 | 5 | OK |
| 0.6915 | 16 | 16 | OK |
| 0.6643 | 5 | 5 | OK |
| 0.6573 | 1 | 1 | OK |
| 0.9203 | 8 | 8 | OK |
| 0.404 | 9 | 9 | OK |
| 0.265 | 3 | 3 | OK |
| 0.42 | 1 | 1 | OK |
| 0.45 | 2 | 2 | OK |
| 0.88 | 3 | 3 | OK |
| 0.40 | 3 | 3 | OK |
| 0.9403 | 10 | 10 | OK |
| 0.9556 | 22 | 22 | OK |
| 0.9319 | 3 | 3 | OK |
| 0.9389 | 1 | 1 | OK |
| 0.30 | 13 | 13 | OK |
| 0.6556 | 2 | 2 | OK |
| 0.6803 | 1 | 1 | OK |
| 0.6507 | 2 | 2 | OK |
| 0.6431 | 1 | 1 | OK |
| 0.818 | 8 | 8 | OK |
| 0.724 | 1 | 1 | OK |
| 0.468 | 1 | 1 | OK |
| 0.5355 | 1 | 1 | OK |
| 0.5308 | 1 | 1 | OK |
| 0.5250 | 1 | 1 | OK |
| 0.4527 | 1 | 1 | OK |
| 0.9489 | 1 | 1 | OK |
| 0.0183 | 1 | 1 | OK |
| 0.9111 | 3 | 3 | OK |
| 0.9722 | 5 | 5 | OK |
| 0.7856 | 2 | 2 | OK |
| 0.285 | 2 | 2 | OK |
| 0.4867 | 1 | 1 | OK |
| 0.9533 | 2 | 2 | OK |
| 0.14 | 3 | 3 | OK |
| 0.3733 | 1 | 1 | OK |
| 0.812 | 2 | 2 | OK |
| 0.827 | 2 | 2 | OK |
| 0.8324 | 1 | 1 | OK |
| 0.8911 | 0 | 0 | OK (not in the paper — Phase 9+10 audit value only) |
| 0.2365 | 1 | 1 | OK |
| 0.6746 | 0 | 0 | OK (not in the paper — Phase 9+10 audit value only) |
| 0.9561 | 1 | 1 | OK |
| 0.9562 | 2 | 2 | OK |
| 0.9652 | 3 | 3 | OK |
| 0.6769 | 3 | 3 | OK |
| 0.2867 | 4 | 4 | OK |
| 0.2733 | 3 | 3 | OK |
| 0.2844 | 1 | 1 | OK (correction context only — see §3) |
| 0.115 | 5 | 5 | OK |
| 0.220 | 5 | 5 | OK |
| 0.6642 | 2 | 2 | OK |
| 0.7180 | 2 | 2 | OK |
| 0.7183 | 4 | 4 | OK |
| 0.49 | 3 | 3 | OK |
| 0.33 | 3 | 3 | OK |
| 513.1 | 1 | 1 | OK |
| 283.9 | 1 | 1 | OK |

**65 numbers checked, 0 mismatches.** String-count deltas in the raw (non-normalised) PDF extraction, all proven `pdftotext` line-break artefacts, NOT content drift (same artefact class the Phase 22 record documents): 'NOT SUBMITTED' raw 3 vs whitespace-normalised 48 (44 footers + 4 body — the footer splits as "NOT" at the end of one line and "SUBMITTED - Page N of 44" at the start of the next, verified at lines 48, 97, 148, 195, 242 of the extraction); 'within the train generator family' raw 3 vs normalised 6; 'tied exactly with LinearSVC' raw 5 vs normalised 6; 'not a clinical tool' raw 3 vs normalised 5; the qualified licence form raw 0 vs normalised 6; 'under a different slot-level scoring rule' raw 1 vs normalised 2; 'no ranking is made between them' raw 0 vs normalised 1; 'first classical-ML' raw 5 vs normalised 6; 'first ML benchmark' raw 0 vs normalised 1 ("first ML" at the end of line 137, "benchmark\"" at the start of line 138); "the vendor's cookbook uses a different dataset" raw 0 vs normalised 1 (split across lines 225–226). 'Page N of 44' occurs 44 times in the normalised PDF text (once per page 1–44). The phrases are present in full in the PDF; only the extraction breaks them.

## 3. Banned-claim sweep (both paper outputs) — PASS

25 banned claims (Phase 4 §6) + the task's extra bans ("2/6 each" seed tally, "state-of-the-art", "SOTA", BioCOMPS / counterfactual-fragility citation) checked in their banned forms against the DOCX text and the PDF extracted text (whitespace-normalised counts shown; raw-extraction deltas are the §2 line-break artefacts). Result: no banned form appears as a claim. Counts that are non-zero are all in the disclosed, negated, retracted or corrected context, verified by reading each occurrence (matching the Phase 22 record):

- "first classical-ML approach on this dataset": 0/0. "first classical-ML" occurs 6/6, always as the scoped project-level claim ("first classical-ML (no-LLM, no paid API, CPU-only) benchmark on this exact dataset", "as far as search can establish", with the "first" credited to the duplicate build of 6 December 2026 (05:48)) — the Phase 11 §6 approved wording.
- "first ML benchmark": 1/1, negated ("no unqualified \"first ML benchmark\" claim is made anywhere in this paper"). "first ML model": 0/0. "first model on this dataset": 0/0.
- "first evidence-grounded clinical knowledge graph" / "first clinical KG from dialogue": 0/0. The paper says "first evidence-grounded clinical knowledge-graph construction on this dataset" (scoped) throughout.
- "first independent audit": 0/0. The paper says "an independent audit" (and notes the duplicate report audited first).
- "first clinical-domain classification": 0/0. The claim is split: encounter-type / difficulty / escalation first for the canonical build; clinical-domain first done by the duplicate build.
- "the vendor's cookbook uses a different dataset": 1/1, in the retraction sentence ("the claim that the vendor's cookbook uses a different dataset is false and is retracted here"). "no notebooks on this exact dataset": 0/0.
- "first published measurements": 0/0. The paper says "first measurements" with the Code-tab check pending.
- "Apache-2.0" as an established licence: 0 unqualified. The full qualified form ("Apache-2.0 per the dataset card shipped with the files, not confirmed from the fetched Hugging Face page text") occurs 6/6; every "Apache-2.0" in the paper carries that qualifier (7/7 total occurrences).
- "best model by test" / "best by test" / "selected on the test set": 0/0. "best model" is always qualified by its metric and, for the duplicate arm, by the exact tie (0.9556 = 172/180 each with LinearSVC).
- ComplementNB as kept model / validation-based selection as the method: 0 except in the disclosed C-01 correction ("the staged kept model ComplementNB (CV 0.5211 +/- 0.0313, val 0.1950) is superseded").
- "0.6915 vs vendor 0.818" as a like-for-like ranking: 0. The vendor's 0.818 is always accompanied by "under a different slot-level scoring rule" (2/2) and "no ranking is made between them" (1/1).
- Flip counts without the definition: 0. Every flip count carries its definition (attribute-level 23/25, present-fact names 6/25, all-names 0/25).
- "Evidence per clean record: train mean 6.03": 0/0. The paper states all-record means 6.03/5.02/4.16 and per-clean means 12.06/10.04/8.32 correctly.
- "18 distinct escalation combinations": 0/0. The paper says 17.
- "Seven distractor names are also real gold": 0/0. The paper says nine.
- "96.55%": 1/1, correction context only ("The staged report's 96.55% / 67.7% had no computation anywhere on disk; the computed values 0.9652 / 0.6769 are used here"). "0.2844": 1/1, correction context only ("The staged reverse-check logistic-regression value 0.2844 reproduces under none of 15 recipes tried; the closest is 0.2867, one record in 450").
- "All numbers are taken from the executed notebook outputs": 0/0. The provenance sentence used is the corrected one (numbers from the executed corrected notebooks and the two CSVs; coverage and reverse check now computed in-notebook).
- "90% bar is met": 0/0. The paper says "The 90% bar is therefore met honestly by three models within the train generator family" (scope in the same sentence).
- "No model reached 90%": 2/2, BOTH with the scope in the same sentence ("No model reached 90% on the cross-generator validation split", Abstract and §7).
- "validated": 3/3, ALL "no clinician validated any extracted fact". "generalises": 0/0 (two sentences reworded in the model before the Phase 22 rebuild). "clinically applicable": 0/0. "clinical documentation tool": 1/1, negated ("Presenting any of these numbers as a working clinical documentation tool would mislead a clinician").
- "counterfactually sensitive": 0/0. "counterfactually stable": 8/8, ALL negated ("is not counterfactually stable" ×7, "not a counterfactually stable extractor" ×1).
- "minimal-pair challenge is passed" / "flips are detected" (as a pass claim): 0/0. The paper reports flip detection 2/6 and exact match 1/6, and states the name-level test is vacuous under the all-names definition (0 of 0).
- Any ranking against R-SAT (0.34/0.45), HealthBench, or Arumugam et al.: 0/0. R-SAT, HealthBench and Arumugam et al. are described without scores and with an explicit no-ranking statement.
- "2/6 each" (wrong seed tally): 0/0. Correct tallies used throughout: 3/2/1 over the first six seeds, 6/3/1/0 over ten seeds.
- "state-of-the-art": 1/1, negated ("claims no state-of-the-art result"). "SOTA": 0/0.
- "BioCOMPS" / "counterfactual-fragility": 1/1 each, in the §10.1 future-work instruction to verify both before citing either — both stay uncited; neither appears in the References.
- "within the train generator family": 6/6. "tied exactly with LinearSVC": 6/6. "on the cross-generator validation split": 5/5 (Phase 22 record). "statistically tied": 2/2 (Phase 22 record). "not a clinical tool": 5/5. "not counterfactually stable": 7/7 (Phase 22 record).
- "Kaggle Code-tab live check still pending": 1/1 (the paper's other phrasings: "Kaggle Code-tab live check (S8) is still not done" ×1, "Kaggle Code-tab check is pending" ×1, "Complete the Kaggle Code-tab live check (S8)" ×1; the pending status is stated 6 times — Phase 22 record).

## 4. Residuals carried (disclosed in the paper's Section 8, not hidden)

- **S8 Kaggle Code-tab live check NOT done** — no live browser for this subagent; no web search is claimed as a substitute. "First" stays qualified as "as far as search can establish (Code-tab check pending)".
- **P2-1 licence live check NOT done** — same reason. The paper states the licence only as "Apache-2.0 per the dataset card shipped with the files, not confirmed from the fetched Hugging Face page text".
- **User's canonical ruling still pending** — the paper follows the audit's evidence-based recommendation (canonical build, duplicate as same-generator arm) and states that the ruling is pending.
- **S2 third renderer family NOT executed** — no third renderer family on disk; needs a rendering pipeline.
- **S4 attribute-level KG design only** — the KG claim is dropped to a diagnostic finding; design + pre-stated success criterion in the paper §8.
- **S7 real-dialogue spot check NOT executed** — no real-dialogue data on disk.
- **Test set spent on selection — CANNOT-FIX, disclosed.** The original notebooks selected by validation/test accuracy; the procedure cannot be retroactively un-spent, and no new held-out data exists.
- **N1–N6 future work** (listed in the paper §10.1).
- **Two cosmetic residuals from Phase 12, carried forward unchanged:** fig05 legend slightly overlaps one rotated x-tick label (no bar hidden); the duplicate executed notebook's cell 29 prints a stale figure path (the file is saved correctly).
- **Inline images injected, not raw:** the headless runs stored no inline renders; the shipped notebooks' 13 + 10 inline images are the 300-dpi saved PNGs (see §1 reconciliation 12).
- **The 12 Phase 12 reconciliations** (6 from Phase 11 §0.1 + 6 new in Phase 12) are recorded in the README, not silently repaired — notably the "2/6 each" tally correction (3/2/1), the seed-0 0.9722 correction, the paired-bootstrap audit-vs-in-notebook CIs ([−0.0133, +0.0244] vs [−0.0144, +0.0256]), the KG/domain/per-type CI pairs that differ at the 3rd–4th decimal (Monte Carlo noise), the attempt-1 canonical failure and fix, and the reference-list count (22 items; Phase 11 M6's "25 sources" counts two internal artefacts).

## 5. Originals integrity — PASS

`md5sum -c working/71/pre_run_md5_canonical.txt` run from `working/71/` (snapshot paths are absolute under `~/workspace/kaggle-original/`): **41/41 OK, 0 FAILED.**
`md5sum -c working/71/pre_run_md5_duplicate.txt`: **28/28 OK, 0 FAILED.** No original file was modified, overwritten or deleted. Nothing was submitted, published or modified on Kaggle/GitHub.

## 6. Not shipped (recorded, not hidden)

- The unexecuted source notebooks `71-final.ipynb` from `working/71/final/` (96,700 B, md5 `0dd6e3953813335eb8b6834eb5bb25e0`) and `71-alt-final.ipynb` from `working/71/` (69,475 B, md5 `f97288f400d0982bc371bcb441540b7e`) — the executed copies are the deliverables.
- Working artefacts `build_paper71.py`, `crosscheck71.py`, `Project_Final_Report.html` and the Phase 12 execution logs (`phase12_reexec_final_log.txt`, `phase12_reexec_final_stdout.txt`, `phase12_run_final_console.txt`, `phase12_run_alt_final_console.txt`, `phase12_run_both_console.txt`) — all remain in `working/71/` and `working/71/final/`, unedited.
- The `final_run/` and `final_run_alt/` run notebooks (the same delivered runs before figure injection, 0 inline PNGs) — the shipped executed copies are those runs with the 300-dpi figures injected.
- The `__pycache__/` directory in `working/71/final/`.
- The `data` symlink in `final_run_alt/` (points outside the delivery tree to `~/workspace/kaggle-original/71-tonicai-clinical-conversations/data` — never shipped; the dataset is not part of the delivery).
- Nothing was excluded for carrying a wrong number.

## 7. Section 18 label — VERIFIED WITH LIMITATIONS (confirmed)

**VERIFIED WITH LIMITATIONS.** The notebooks execute clean (46/46 and 36/36, 0 errors, 513.1 s and 283.9 s), MUST-FIX 12/12 done, S1/S3/S5/S6/S9 executed with numbers, the paper cross-checks 0 mismatches over 724 tokens in Phase 22 and 0 mismatches over 65 numbers in this phase's spot-check, the banned-claim sweep is clean, and this phase's QC found 0 failures. NOT fully VERIFIED because (1) S8 Kaggle Code-tab live check not done (needs a live browser), (2) P2-1 licence live check not done (needs a live browser), (3) the user's canonical ruling is still pending, (4) S2/S4/S7 not executed (no third renderer family, no real-dialogue data; S4 design-only), (5) N1–N6 remain future work, (6) the test set was already spent on selection in the original notebooks (CANNOT-FIX, disclosed), and (7) two cosmetic residuals remain (fig05 legend overlap, alt cell-29 stale print path). Full justification in §4 above and in the README.
