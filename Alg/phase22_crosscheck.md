# Phase 22 cross-check record — Project 71 (TonicAI Synthetic Clinical Conversations)

- Worker: Phase 22 subagent (depth 2/2), parent orchestrator 0eb536b7
- Date: 9 Dec 2026
- Builder: `working/71/final/build_paper71.py` — ONE content model renders both outputs
  (python-docx for DOCX + WeasyPrint 70.0 at `~/workspace/.venv-weasyprint/bin/weasyprint`
  for PDF from the same HTML). No hand edits to either output after the build, except
  one content-model fix found by the banned-claim sweep (see below): the word
  "generalises" was removed from two sentences in the model and both outputs were
  rebuilt from the model, so DOCX and PDF still come from one source. The first build
  passed the numeric cross-check; the rebuild was required only by that wording fix.
  Title is the Phase 11 §4.7 proposed title verbatim:
  "A Classical-Machine-Learning Benchmark on Synthetic Clinical Conversations:
  Renderer Collapse, Evidence-Grounded Extraction, and Counterfactual Instability".
  Framing is the Phase 11 §6 contribution sentence (first classical-ML benchmark on
  this exact synthetic dataset — a diagnostic benchmark of failure modes, not a
  clinical tool), used as the Abstract's scope sentence and restated in §10.

## Deliverables (working/71/final/)

| File | Size (bytes) | Pages |
|---|---|---|
| `Project_Final_Report.docx` | 3,131,731 | — (Word pagination, viewer-dependent) |
| `Project_Final_Report.pdf` | 3,734,198 | 44 (A4, pdfinfo; 595.276 x 841.89 pts) |
| `Project_Final_Report.html` | — | intermediate, same model |
| `build_paper71.py` | — | builder (single content model) |
| `crosscheck71.py` | — | cross-check script (this record's method) |
| `phase22_crosscheck.md` (in `working/71/`) | — | this file |

- Word count (content model): 14,214 words.
- Sections: 14 exactly — Title, Abstract, Keywords, 1 Introduction, 2 Related Work,
  3 Research Gap and Contributions, 4 Materials and Methodology, 5 Experimental Setup,
  6 Results, 7 Discussion, 8 Limitations and Threats to Validity, 9 Ethical Considerations,
  10 Conclusion and Future Work, References. (13 H1 headings + the Title block;
  14 H2 subsections, 3 H3 subsections.)
- Tables: 12 (all 12 captions present once in each output).
- Figures: 23 (Figures 1–13 canonical + Figures D1–D10 duplicate arm; all 23 captions
  present once in each output; all 23 verified 300-dpi PNGs from `final/figures/`
  embedded in both outputs — DOCX 23 inline shapes; PDF 23 image objects + 23
  transparency masks via pdfimages).
- References: 22 (approved set only, from REPORT-corrected.md; Tran et al. 2019 cited
  WITHOUT a DOI/URL — none verified, none constructed; the 2026 clinical
  counterfactual-fragility study and BioCOMPS are NOT cited).

## Number verification before writing (Phase 22)

Every number was checked against `REPORT-corrected.md` (374 lines, zero placeholders,
22 references, §1–§9 + Submission status), the final CSVs
(`results_summary.csv` 12 rows, `results_summary_duplicate.csv` 5 rows,
`extraction_results_duplicate.csv` 15 rows, all with a `provenance` column), and the
Phase 12 arm JSONs (`phase12_s1_canonical.json`, `phase12_s1_duplicate.json`,
`phase12_bootstrap.json`, `phase12_s6.json`, `phase12_s9.json`, `phase12_s5.json`,
`phase12_s3.json`, `phase12_arms_summary.json`) plus the audit result JSONs
(`phase9_10_results.json`, `phase5_6_results.json`, `phase5_6_refit_results.json`)
before the paper was written. Headline, model tables, CV folds, per-class table,
calibration, delexicalised/ceiling arms, paired comparisons, duplicate-arm tables,
demos, and all five executed validation arms (S1, S3, S5, S6, S9) reproduce exactly
from the corrected report and the arm files. Final notebooks re-verified in Phase 22:
`final/71-final.ipynb` 46 code cells / 0 md, executed copy `final/71-final-executed.ipynb`
46 cells, counts 1–46 sequential, 0 errors, 13 inline PNGs; `71-alt-final.ipynb`
36 code cells / 0 md, executed copy `final/71-alt-final-executed.ipynb` 36 cells,
counts 1–36 sequential, 0 errors, 10 inline PNGs; run notebooks
`final_run/71-final-run.ipynb` (46 cells, counts 1–46, 0 errors) and
`final_run_alt/71-alt-final-run.ipynb` (36 cells, counts 1–36, 0 errors) confirmed.
All 23 figures re-verified 300 dpi (299.9994 dpi in file metadata, PIL).

A systematic sweep in Phase 22 compared all 716 distinct numeric tokens in the paper
against REPORT-corrected.md + the CSVs + the arm JSONs + the audit JSONs. 40 tokens
were not found verbatim, all resolved below. No token was invented: every result
number traces to REPORT-corrected.md, to a Phase 12 arm file, or to the audit record,
labelled as such where audit-computed.

### Resolutions of the 40 non-verbatim tokens

**A. Section cross-references (24 tokens).** `10.1`, `2.1`, `2.2`, `2.3`, `2.4`, `2.6`,
`4.8`, `4.9`, `4.10`, `5.1`, `5.2`, `5.3`, `5.4`, `5.5`, `5.6`, `6.1`, `6.2`, `6.3`,
`6.4`, `6.5`, `6.6`, `6.7`, `6.8`, `6.9` — "Section x.y" pointers to this paper's own
numbering (REPORT uses different section numbers), not results.

**B. Tokenizer artefacts of the sweep itself (8 tokens).**
- `2025,` (x2) — the sweep regex's greedy `[\d,]*` swallows a following comma, so
  in-text citation years tokenize with it attached ("Arora et al., 2025", "Yoon et
  al., JAMIA 2025"); the bare years are all in REPORT-corrected.md.
- `102`, `212`, `239`, `420`, `52`, `75`, `83` — CSV comma-joined values: the regex
  swallows the commas, so `extraction_results_duplicate.csv` rows tokenize as one
  token ("420,212,239", "200,102,120") and `results_summary.csv` / REPORT prose
  carry the same numbers with different punctuation. Values verified: duplicate KG
  val-noisy TP/FP/FN 420/212/239 and challenge-clean 200/102/120 (CSV); canonical
  per-type TP/FP/FN 75/29/61 (conditions) and 83/52/17 (measurements) in REPORT §4.2
  prose ("TP 75, FP 29, FN 61"; "TP 83, FP 52, FN 17").

**C. Audit-record / Phase 12-log values (6 tokens).**
- `513.1`, `283.9` — final executed runtimes: canonical attempt 3, 513.1 s; duplicate
  attempt 2, 283.9 s (`phase12_verification_log.md` §2.1/§2.2; attempt-2 canonical
  486.9 s and attempt-1 duplicate 261.1 s are in REPORT §9).
- `0.92` — calibration-bin confidence upper bound, "mean confidence is 0.65–0.92"
  (Phase 9+10 report, §calibration; the full sentence is quoted in §7).
- `207` — ACI-BENCH, 207 role-played doctor-patient encounters (Phase 4 §2 row 8).
- `287` — DOI suffix of the LCD clinical-document benchmark, Yoon et al. 2025,
  DOI 10.1093/jamia/ocae287 (Phase 11 §5.2, second JAMIA venue precedent).
- `5439` — author's email local part (zainmushtaq5439@gmail.com).

**D. Staged values in disclosed-correction context (2 tokens).**
- `96.55%`, `67.7%` — the staged duplicate coverage numbers, used once in §6.8 in
  the correction sentence ("The staged report's 96.55% / 67.7% had no computation
  anywhere on disk; the computed values 0.9652 / 0.6769 are used here"). Source:
  Phase 4 §6 item 16 / Phase 7+8 audit (the staged report's numbers, not the
  project's). Never used as the project's numbers.

**E. Fixed before building (1 token, no longer non-verbatim).** `0.330` was changed to
`0.33` in the model before the build (REPORT §6 verbatim: "best domain upper bound
0.33"; the audit CI is [0.205, 0.33]).

## DOCX-vs-PDF cross-check (method)

Text extracted from DOCX (python-docx: paragraphs + all table cells) and from PDF
(pdftotext -layout), whitespace/unicode normalised, then the occurrence count of
every distinct numeric token (724 tokens) compared between the two outputs.

- Result: 0 numeric mismatches in content. All 45 flagged deltas are the PDF footer
  ("Project 71 - TonicAI Synthetic Clinical Conversations: Classical-ML Benchmark |
  Muhammad Zain Mushtaq | NOT SUBMITTED - Page N of 44", repeated on all 44 pages),
  proven: `44` DOCX=3 PDF=48 (44 x "of 44" + 1 x "Page 44" + 3 body); `71` DOCX=10
  PDF=54 (44 footers + 10 body); every integer 1–43 is +1 in the PDF ("Page N"), and
  `26`, `27`, `31`, `33`, `35`, `37`, `39` occur in the PDF only as page numbers.
  "Page N of 44" occurs 44 times in the PDF text (once per page 1–44, verified by
  listing all 44). No content number differs.
- 1 flagged string-count delta, investigated and proven a pdftotext line-break
  artefact, NOT content drift (no rebuild needed):
  1. '10.1016/j.jbi.2023.104286' (DOCX 2, PDF 1): the 2nd PDF occurrence is split
     across a line break as "DOI 10.1016/j.jbi." at the end of one line and
     "2023.104286" at the start of the next (raw extraction, meta paragraph). The
     DOI is present in full in the PDF; only the extraction breaks it.
- 'NOT SUBMITTED': DOCX 4, PDF 48 — expected: the PDF footer repeats on all 44 pages
  (44) + 4 body occurrences. (DOCX paragraph extraction does not include the footer
  text, which also carries NOT SUBMITTED.)
- 'Table 1.'–'Table 12.': 1 occurrence each in both outputs. 'Figure 1.'–'Figure 13.'
  and 'Figure D1.'–'Figure D10.': 1 occurrence each in both outputs.
- All 13 section headings: 1 occurrence each in both outputs ('References' 2 in both:
  heading + 1 in-text mention in §10).

## Banned-claim sweep (both outputs)

25 banned claims (Phase 4 §6) + the task's extra bans ("2/6 each" seed tally,
"state-of-the-art", "SOTA", BioCOMPS / counterfactual-fragility citation) checked in
their banned forms. Result: no banned form appears as a claim. Counts that are
non-zero are all in the disclosed, negated, retracted or corrected context, verified
by reading each occurrence:
- "first classical-ML approach on this dataset": 0 in both outputs. "first
  classical-ML" occurs 6 times in both outputs, always as the scoped project-level
  claim ("first classical-ML (no-LLM, no paid API, CPU-only) benchmark on this exact
  dataset", "as far as search can establish", with the "first" credited to the
  duplicate build of 6 December 2026 (05:48)) — the Phase 11 §6 approved wording.
- "first ML benchmark": 1 in both outputs, negated ("no unqualified \"first ML
  benchmark\" claim is made anywhere in this paper"). "first ML model": 0. "first
  model on this dataset in any form": 0. "first model on this dataset": 0.
- "first evidence-grounded clinical knowledge graph" / "first clinical KG from
  dialogue": 0. The paper says "first evidence-grounded clinical knowledge-graph
  construction on this dataset" (scoped) throughout.
- "first independent audit": 0. The paper says "an independent audit" (and notes the
  duplicate report audited first).
- "first clinical-domain classification": 0. The claim is split: encounter-type /
  difficulty / escalation first for the canonical build; clinical-domain first done
  by the duplicate build.
- "the vendor's cookbook uses a different dataset": 1 in both outputs, in the
  retraction sentence ("the claim that the vendor's cookbook uses a different dataset
  is false and is retracted here"). "no notebooks on this exact dataset": 0.
- "first published measurements": 0. The paper says "first measurements" with the
  Code-tab check pending.
- "Apache-2.0" as an established licence: 0 unqualified. The full qualified form
  ("Apache-2.0 per the dataset card shipped with the files, not confirmed from the
  fetched Hugging Face page text") occurs 6 times in both outputs; every "Apache-2.0"
  in the paper carries that qualifier.
- "best model by test" / "best by test" / "selected on the test set": 0. "best model"
  is always qualified by its metric and, for the duplicate arm, by the exact tie
  (0.9556 = 172/180 each with LinearSVC).
- ComplementNB as kept model / validation-based selection as the method: 0 except in
  the disclosed C-01 correction ("the staged kept model ComplementNB (CV 0.5211 +/-
  0.0313, val 0.1950) is superseded").
- "0.6915 vs vendor 0.818" as a like-for-like ranking: 0. The vendor's 0.818 is always
  accompanied by "under a different slot-level scoring rule" (2 occurrences in both
  outputs) and "no ranking is made between them".
- Flip counts without the definition: 0. Every flip count carries its definition
  (attribute-level 23/25, present-fact names 6/25, all-names 0/25).
- "Evidence per clean record: train mean 6.03": 0. The paper states all-record means
  6.03/5.02/4.16 and per-clean means 12.06/10.04/8.32 correctly.
- "18 distinct escalation combinations": 0. The paper says 17.
- "Seven distractor names are also real gold": 0. The paper says nine.
- "96.55%": 1 in both outputs, correction context only (see §D above). "0.2844": 1 in
  both outputs, correction context only ("The staged reverse-check logistic-regression
  value 0.2844 reproduces under none of 15 recipes tried; the closest is 0.2867, one
  record in 450").
- "All numbers are taken from the executed notebook outputs": 0. The provenance
  sentence used is the corrected one (numbers from the executed corrected notebooks
  and the two CSVs; coverage and reverse check now computed in-notebook).
- "90% bar is met": 0. The paper says "The 90% bar is therefore met honestly by three
  models within the train generator family" (scope in the same sentence).
- "No model reached 90%": 2 in both outputs, BOTH with the scope in the same sentence
  ("No model reached 90% on the cross-generator validation split", Abstract and §7).
- "validated": 3 in both outputs, ALL "no clinician validated any extracted fact".
  "generalises": 0 in both outputs (two sentences reworded in the model before the
  rebuild: "the number measured on a new renderer family"; "Whether the collapse
  holds for a third renderer family is unknown"). "clinically applicable": 0.
  "clinical documentation tool": 1 in both outputs, negated ("Presenting any of these
  numbers as a working clinical documentation tool would mislead a clinician").
- "counterfactually sensitive": 0. "counterfactually stable": 8 in both outputs, ALL
  negated ("is not counterfactually stable" x7, "not a counterfactually stable
  extractor" x1).
- "minimal-pair challenge is passed" / "flips are detected" (as a pass claim): 0. The
  paper reports flip detection 2/6 and exact match 1/6, and states the name-level
  test is vacuous under the all-names definition (0 of 0).
- Any ranking against R-SAT (0.34/0.45), HealthBench, or Arumugam et al.: 0. R-SAT,
  HealthBench and Arumugam et al. are described without scores and with an explicit
  no-ranking statement.
- "2/6 each" (wrong seed tally): 0 in both outputs. Correct tallies used throughout:
  3/2/1 over the first six seeds, 6/3/1/0 over ten seeds.
- "state-of-the-art": 1 in both outputs, negated ("claims no state-of-the-art
  result"). "SOTA": 0.
- "BioCOMPS" / "counterfactual-fragility": 1 each in both outputs, in the §10.1
  future-work instruction to verify both before citing either — both stay uncited;
  neither appears in the References.
- "first classical-ML": 6 in both outputs (see above). "6 December 2026 (05:48)": 1
  in both outputs. "as far as search can establish": 4 in both outputs.
  "Kaggle Code-tab live check pending" (exact string): 0 — the paper's phrasing is
  "Kaggle Code-tab live check still pending" (3 occurrences), "Kaggle Code-tab live
  check (S8) is still not done" (1), "Kaggle Code-tab check is pending" (1), and
  "Complete the Kaggle Code-tab live check (S8)" (1); the pending status is stated
  6 times.
- "within the train generator family": 6 in both outputs. "tied exactly with
  LinearSVC": 6 in both outputs. "on the cross-generator validation split": 5 in both
  outputs. "statistically tied": 2 in both outputs. "not a clinical tool": 5 in both
  outputs. "not counterfactually stable": 7 in both outputs.

## Required statements (Abstract, Limitations, Conclusion)

Present in the Abstract AND in Section 8 (Limitations), and in Section 10
(Conclusion) where the task requires it:
- The collapse beside every headline: kept LinearSVC CV 0.5267 +/- 0.0226 (population
  std, stated), val 0.165 [0.115, 0.220] vs 0.12 majority (difference CI includes
  zero); ComplementNB CV 0.5211, val 0.195 [0.140, 0.250]; LogReg CV 0.5189; KG
  val-clean 0.6915 [0.6643, 0.7183], val-noisy 0.6643, challenge-clean 0.6573;
  medications 0.9203 vs symptoms 0.404; domain val 0.265; difficulty 0.42 below the
  0.45 majority; escalation 0.88, F1 0.40.
- Duplicate arm with its three companions in the same sentence at every citation:
  tuned LogReg C=10 CV 0.9403, test 0.9556 = 172/180 tied exactly with LinearSVC,
  val-clean 0.30 [0.21, 0.39], drop 0.6556; duplicate KG 0.6803/0.6507/0.6431.
- Repeated seeds: S1 10-seed canonical means LogReg 0.5355 +/- 0.0102 (wins 6),
  LinearSVC 0.5308 +/- 0.0050 (wins 3), ComplementNB 0.5250 +/- 0.0109 (wins 1),
  MNB 0.4527 (wins 0); duplicate 10 split-seeds tuned 0.9489 +/- 0.0183 (range
  0.9111–0.9722); first-six-seed tally 3/2/1.
- Challenge instability 22/25 (canonical def.) / 23/25 (duplicate def.), flip
  detection 2/6, exact match 1/6; flip counts 23/25 attribute-level, 6/25
  present-name, 0/25 all-names.
- 90% NOT reached cross-generator (best multi-class bootstrap upper bound 0.49) —
  scoped to "these models as configured"; vendor Qwen3-4B lenient F1 0.818 under a
  DIFFERENT slot-level scoring rule (never ranked like-for-like); "first" credited to
  the duplicate build (6 Dec 2026 05:48); train accuracy 1.0; demos canonical 1/3,
  duplicate 2/3 (n=3, labelled as convenience samples / illustrative only).
- Venue: target Journal of Biomedical Informatics (precedent DR.BENCH, Gao et al.
  2023, DOI 10.1016/j.jbi.2023.104286); fallback JAMIA (precedent Li et al. 2021, DOI
  10.1093/jamia/ocab112; LCD benchmark, Yoon et al. 2025, DOI 10.1093/jamia/ocae287);
  stretch npj Digital Medicine (precedent AgentClinic, Schmidgall et al. 2026, DOI
  10.1038/s41746-026-02674-7) — only after S2 and S4 exist.
- Residuals disclosed in §8 and the front-matter note: Kaggle Code-tab live check
  (S8), licence live check (P2-1), canonical ruling pending, S2/S4/S7 not executed,
  test set spent on selection.
- Licence: "Apache-2.0 per the dataset card shipped with the files, not confirmed
  from the fetched Hugging Face page text" (6 occurrences in both outputs).

## Citations that could not be fully verified

- Tran et al. (2019): pages not verified; cited without pages and without a DOI/URL,
  as in the corrected report; flagged inside the reference.
- MTS-Dialog (Ben Abacha et al. 2023): paper DOI not verified; cited via the ACL
  Anthology ID, as in the corrected report; flagged inside the reference.
- R-SAT (Du et al. 2019): ACL DOI not verified; cited via the verified arXiv ID,
  as in the corrected report; flagged inside the reference.
- gpt-oss (OpenAI 2025): model card not fetched (secondary write-ups only); cited for
  the release date (5 Aug 2025) and the vendor anchor's model identity only, as in
  the corrected report; flagged inside the reference.
- The 2026 clinical counterfactual-fragility study and BioCOMPS: not verified to
  citable standard; NOT cited (Phase 4 §7 item 12).
- All other reference DOIs/URLs are as verified in REPORT-corrected.md / Phase 4.
  No DOI was constructed or invented.
- Venue-precedent papers (DR.BENCH, Li et al. 2021, LCD benchmark, AgentClinic) are
  cited inline as venue evidence only, NOT in the numbered References list (the
  list is drawn only from the Phase 4 approved set).
- The bootstrap CIs, paired bootstrap differences, Holm-adjusted p-values, McNemar
  tests, winner's-curse bound, seed ranges and the S1/S3/S5/S6/S9 arm values are
  audit-computed (Phases 5+6 / 9+10 / 12) and are labelled audit-computed wherever
  they appear.
- Two KG val-clean CIs are both carried, with their provenance stated: the audit
  [0.6643, 0.7183] (headline, per the Phase 22 task) and the in-notebook recomputation
  [0.6642, 0.7180] (noted beside it in §4.9, Table 6 note and §6.2) — the same
  interval to the third decimal, Monte Carlo noise from different RNG draws. The
  same for the domain validation CI ([0.205, 0.325] in-notebook vs [0.205, 0.33]
  audit-computed) and the paired SVC–CNB CI ([−0.0144, +0.0256] in-notebook vs
  [−0.0133, +0.0244] audit-computed), and for the per-type medication/symptom CIs
  ([0.8942, 0.9437] / [0.3399, 0.4677] in-notebook vs [0.8942, 0.9435] /
  [0.3368, 0.4684] audit-computed).

## Originals integrity (Phase 22 re-run)

`md5sum -c pre_run_md5_canonical.txt` run from `working/71/` (snapshot paths are
absolute under `~/workspace/kaggle-original/`): **41/41 OK, 0 FAILED.**
`md5sum -c pre_run_md5_duplicate.txt`: **28/28 OK, 0 FAILED.** No original file was
modified, overwritten or deleted. Nothing was submitted, published or modified on
Kaggle/GitHub.

## Residuals for Phases 13/14/15

- Kaggle Code-tab live check (S8) — still pending; "first" stays qualified as "as
  far as search can establish (Code-tab check pending)". Needs a live browser.
- Licence live check (P2-1) — still pending; licence stated as "Apache-2.0 per the
  dataset card shipped with the files, not confirmed from the fetched HF page text".
- User ruling on which 71 folder is canonical — still pending; this paper follows
  the audit's evidence-based recommendation (canonical build, duplicate as
  same-generator arm), stated as such in the paper.
- S2 third renderer family — not executed (no third family on disk; needs a rendering
  pipeline).
- S4 attribute-level KG — design only (paper §8, with pre-stated success criterion);
  KG claim dropped to a diagnostic finding.
- S7 real-dialogue spot check — not executed (no real-dialogue data on disk).
- Test set spent on selection (CANNOT-FIX) — headline test numbers reuse the same
  split; no new held-out data exists.
- N1–N6 — listed as future work (§10.1).
- Cosmetic residuals from Phase 12, carried forward unchanged: fig05 legend slightly
  overlaps one rotated x-tick label (no bar hidden); alt executed cell 29 prints a
  stale figure path (file saved correctly).
