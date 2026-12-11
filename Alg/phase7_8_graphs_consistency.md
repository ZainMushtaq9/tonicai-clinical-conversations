# Phases 7+8 — Project 71: Graphs & Figures Audit and Report Consistency Audit

- **Date:** 9 Dec 2026 (Phase 7+8 worker)
- **Builds audited:** BOTH — canonical `kaggle-original/71-tonic-clinical-conversations/` (8 figures, 37-cell notebook) and duplicate `kaggle-original/71-tonicai-clinical-conversations/` (10 figures, 36-cell notebook). Same dataset, byte-identical parquet files; different task/split.
- **Corrected runs used as ground truth:** `working/71/71-corrected.ipynb` (kept model LinearSVC, encounter CV 0.5267 ± 0.0226, val 0.165; KG F1s 0.6915/0.6643/0.6573) and `working/71/71-alt-corrected.ipynb` (tuned LogReg C=10, CV 0.9403, test 0.9556, val-clean 0.30; KG 0.6803/0.6507/0.6431), plus Phase 2 (`phase2_audit_results.json`, 181 keys), Phase 4 (`phase4_novelty.md`, banned-claims §6), Phase 5+6 (`phase5_6_results.json`, `phase5_6_refit_results.json`).
- **This phase's artefacts:** `phase7_8_audit.py` (independent recomputation from the Parquet files), `phase7_8_audit_results.json`, `phase7_8_graphs_consistency.md` (this file).
- **Method:** every plotted value recomputed from disk with an independent script (counts, histogram bin counts under the code's own binning, shares, bar values, learning-curve refit, CV means/stds, confusion-matrix refit, KG trap re-implementation, minimal-pair re-implementation, Table 2 F1 arithmetic). DPI read with PIL from the PNG headers. All 18 PNGs visually inspected. Report numbers traced token-by-token against the corrected runs and Phases 2/3/5+6 evidence. md/docx/pdf/html compared by key-number occurrence counts; docx embedded images compared by md5 to staged PNGs; PDF image inventory via `pdfimages -list`.

## 0. Headline verdicts

- **Phase 7 (figures): 16 PASS / 2 FAIL out of 18.** No figure plots a numerically wrong value: every count, rate, F1, CV bar, confusion-matrix cell and learning-curve point recomputes exactly from disk (see §1). The two FAILs are presentation failures, not value errors: canonical fig05 (legend hides the punctuation-loss bar group) and duplicate fig09 (y-axis truncated at 0.5, kept/tuned model absent, error bars unlabeled). No figure plots a Phase 3/5+6-corrected number: canonical fig07's values are unchanged by the correction (the 7 validation accuracies are the same in the corrected CSV), duplicate fig09 plots CV (unchanged), and the corrected re-execution figures are md5-identical to the originals (all 18, verified). The staged reverse-check 0.2844 and staged val-clean 0.28 are plotted in no figure.
- **Phase 8 (reports): neither report is consistent with the corrected runs.** Canonical: 13 mismatch clusters (kept-model numbers stale in Abstract/§4.1/§5/§6/§7; §2 numbers P2-2/P2-3/P2-5 false; §1 "first" claims false). Duplicate: 14 mismatch clusters (staged 0.28/0.6756/per-domain numbers in 5 sections; §5 prior-work claim false; "nearly flat 44–48" false — new finding; provenance sentence false). **Neither report has a reference list** (grep "Reference" = 0 hits in both `report.md` files) — confirmed. md/docx/pdf/html are numerically identical within each build (all checked keys match across all four formats), so one fix to the md plus re-rendering fixes all formats; docx/pdf embedded images are md5-identical to the staged PNGs, so figure fixes require re-rendering docx/pdf too.
- **Issue register (Phases 7+8 only): 0 Critical / 12 Major / 18 Minor / 3 Info = 33 issues.** Must-fix list for Phase 12 in §5.

## 1. Phase 7 — Graphs & figures audit

### 1.1 Global figure facts (both builds)

| Check | Canonical (8 figs) | Duplicate (10 figs) |
|---|---|---|
| DPI (PIL, PNG header) | **150 dpi, all 8** — `dpi=150` in code (`savefig(..., dpi=150)`), unstated in the report | **150 dpi, all 10** — same |
| Pixel sizes | fig01–fig06 1350×600; fig02/fig07 1500×600; fig08 1200×600 | fig01/02/05/06/08/09 1500×900; fig03/04 2250×750; fig07 1500×1050; fig10 1350×1200 |
| Figure numbers ("Figure N") | None on any figure | None on any figure |
| Captions on the figure | Title only; no caption text | Title only; no caption text |
| n stated on the figure | None states n | None states n |
| Embedded in report.md | All 8 | Only 3 of 10 (fig01, fig09, fig10); fig02–fig08 never shown |
| Embedded in report.docx / report.pdf | All 8 (docx media md5 = staged PNGs, 8/8) | Only the same 3 (docx media md5 = staged PNGs, 3/3; PDF `pdfimages` lists 3 images) |
| Corrected re-exec figures vs originals | md5-identical, 8/8 | md5-identical, 10/10 |

### 1.2 Per-figure verdicts — canonical

| Figure | Title (as rendered) | Recomputed values (this phase, from disk) | Verdict |
|---|---|---|---|
| fig01_domain.png | Clinical domain counts by split | train 156/156/156/144/144/144; validation 34/34/34/34/32/32; challenge 20/16/16/16/16/16 — exact | **PASS** (legend touches the last train bar's top corner — cosmetic, Info C-12) |
| fig02_encounter.png | Encounter type counts by split | train 108×4 / 96×4 / 84; validation 24 + 22×8; challenge 12×7 / 8×2 — exact; labels legible, no collision | **PASS** |
| fig03_utterances.png | Conversation length in utterances by split | Fixed bins 10–48 step 2, shared across splits. Train counts [0,0,0,0,20,98,104,94,132,138,144,96,50,12,8,2,0,0,2] total 900; validation [0,0,18,24,16,26,40,68,6,2,0,…] total 200; challenge [0,0,8,20,16,6,28,22,0,…] total 100 — exact | **PASS** |
| fig04_length.png | Transcript length in words by split | bins=25 per split, totals 900/200/100 — exact per group. BUT each split's 25 bins span its own range (train 391–1539, validation 532–1350, challenge 437–1033), so overlaid bin edges do not align across splits; cross-split visual comparison is not apples-to-apples | **PASS** with Minor note (C-08) |
| fig05_noise.png | ASR noise features by split | Shares of noisy rows — train filler 1.0, homophone 0.9867, lowercased 1.0, med_misspelling 0.52, punctuation_loss 1.0, repeated_phrase 0.8089, speaker_label_swap 0.2822, word_deletion 1.0; validation 1.0/0.94/1.0/0.53/1.0/0.76/0.23/0.98; challenge 1.0/0.86/1.0/0.46/1.0/0.76/0.26/1.0 — exact | **FAIL** (presentation): the legend box sits on top of the punctuation-loss group and hides the tops of its three 1.0 bars (C-07) |
| fig06_cleannoisy.png | Clean versus ASR-noisy transcript length | bins=20 per split×variant; means train clean 765.0 / noisy 770.5; validation 838.6 / 844.2; challenge 679.6 / 686.8 — exact. BUT 6 overlaid histograms with per-group bin edges, raw counts (train n=450/variant dwarfs validation n=100, challenge n=50); the small-n groups are visually buried | **PASS** with Minor note (C-08) |
| fig07_model_bars.png | Classifier validation accuracy by model and task | Bars (with value labels, verified on the image): LogReg encounter 0.175, LinearSVC 0.165, ComplementNB 0.195, MultinomialNB 0.125, LogReg domain 0.265, LogReg escalation 0.88, LogReg difficulty 0.42 — exact vs corrected CSV. BUT plots only 7 rows: the two C1-min_df3 fix-arm rows (encounter 0.165, domain 0.270) are absent because cell 31 plots RESULTS before they are appended. The figure labels no kept model, so it is not itself stale — but the report's reading of it (§4.1/§5, ComplementNB as kept model) is | **PASS** with Minor note (C-09) |
| fig08_learning_curve.png | Learning curve, LogisticRegression encounter_type | Independent refit (same protocol: TF-IDF 8000 1–2-gram sublinear, LogReg C=10, RandomState(42) permutation): train [1.0, 1.0, 1.0, 1.0], validation [0.16, 0.185, 0.18, 0.175] at 225/450/675/900 records — exact | **PASS** |

### 1.3 Per-figure verdicts — duplicate

| Figure | Title (as rendered) | Recomputed values (this phase, from disk) | Verdict |
|---|---|---|---|
| fig01_domain_distribution.png | Clinical domain distribution in train split | Train only: 156/156/156/144/144/144 — exact; labels legible | **PASS** |
| fig02_encounter_distribution.png | Encounter type distribution in train split | Train only: 108×4 / 96×4 / 84 — exact; labels legible | **PASS** |
| fig03_utterance_counts.png | (panels: train / validation / challenge) | bins=15 per panel, totals 900/200/100 — exact. Train counts [20,98,104,94,132,138,144,82,48,26,8,4,0,0,2]. BUT each panel's 15 bins span its own range (train 18–46, validation 14–29, challenge 14–25), so bin widths differ across panels (~1.87 vs ~1.0 vs ~0.73); no n per panel | **PASS** with Minor note (D-11) |
| fig04_transcript_word_counts.png | (panels: train / validation / challenge) | bins=20 per panel, totals 900/200/100 — exact. Same per-panel binning issue as fig03 (train 391–1539, validation 532–1350, challenge 437–1033); no n per panel | **PASS** with Minor note (D-11) |
| fig05_symptom_frequency.png | Most frequent present symptoms in train split | Top 12: fatigue 356, shortness of breath 224, dizziness 190, leg swelling 144, poor appetite 130, difficulty sleeping 126, muscle aches 118, numbness in the feet 110, nausea 104, cough 98, chest tightness 90, chest pain 84 — exact. BUT tie at the cutoff: increased thirst is also 84 and is excluded by `most_common` encounter order — the 12th bar is arbitrary between two tied names | **PASS** with Minor note (D-12) |
| fig06_condition_frequency.png | Most frequent present patient conditions in train split | Top 12: hypertension 128, type 2 diabetes 106, hyperlipidemia 104, obstructive sleep apnea 90, gout 78, CKD stage 3 76, GERD 70, HFrEF 68, hypothyroidism 66, anemia 64, osteoarthritis 62, community-acquired pneumonia 58 — exact; 13th is 56, no tie at the cutoff | **PASS** |
| fig07_medication_frequency.png | Most frequent medications in train split | Top 15: insulin glargine 48, dulaglutide/semaglutide/torsemide 46, then 44×11 (aspirin, albuterol, sertraline, montelukast, sitagliptin, tiotropium, metformin, ibuprofen, allopurinol, naproxen, pioglitazone) — exact. BUT 18 medications tie at 44 and only 11 of them are shown; the tail is arbitrary (16th–20th are escitalopram, duloxetine, atorvastatin, levothyroxine, losartan, all 44) | **PASS** with Minor note (D-12) |
| fig08_noise_features.png | ASR-style noise features in production_like train rows | Filler 450, lowercased 450, punctuation_loss 450, word_deletion 450, homophone 444, repeated_phrase 364, med_misspelling 234, speaker_label_swap 127 — exact; n=450 inferable only from bar heights | **PASS** |
| fig09_cv_comparison.png | Five-fold grouped cross-validation accuracy by model | Bars = CV means, error bars = ±std (population, verified: LogReg 0.9319 ± 0.0142, LinearSVC 0.9306 ± 0.0181, ComplementNB 0.9167 ± 0.0181, RandomForest 0.8958 ± 0.0260; sample stds would be 0.0158/0.0202/0.0202/0.0291). Values exact. BUT: (a) y-axis is truncated at 0.5, so the 0.8958–0.9319 range looks like a large difference; (b) the kept/best tuned model (C=10, CV 0.9403 ± 0.0113) is not plotted — only the 4 untuned base models; (c) error bars are unlabeled (std vs SEM, population vs sample unstated); (d) no n, no value labels | **FAIL** (presentation): truncated axis + missing kept model (D-06) |
| fig10_confusion_matrix.png | Confusion matrix on held-out test set | Independent refit (GroupShuffleSplit seed 42, tuned LogReg C=10 on 720 rows) reproduces the matrix exactly, cell for cell, labels in sorted order: rows true [cardiometabolic, cardiovascular, chronic, medication, post-discharge, respiratory] = [[26,0,0,2,0,0],[0,30,0,0,0,0],[0,0,20,0,0,0],[0,0,2,40,0,0],[0,2,0,0,32,2],[0,0,0,0,0,24]]; row sums 28/30/20/42/36/24; total 172/180 = 0.9556. No n=180 stated on the figure; no colour bar | **PASS** |

### 1.4 Phase 7 cross-checks (figures vs corrected numbers)

- **Corrected numbers plotted anywhere? NO.** Canonical fig07 plots validation accuracies, which the Phase 3 correction did not change (the 7 rows are identical in the original and corrected CSVs). Duplicate fig09 plots CV means/stds, unchanged by the correction. The corrected re-execution figures are md5-identical to the originals (canonical 8/8, duplicate 10/10), so no figure needs regeneration for value reasons — only for DPI/presentation (§5).
- **Staged numbers plotted anywhere? NO.** The staged duplicate val-clean 0.28 and reverse-check 0.2844 appear in no figure; the staged canonical ComplementNB-as-kept-model appears in no figure (fig07 labels no kept model). The figures are numerically clean; the staleness lives in the report text (§2).
- **Missing figures (gap, Info S-05):** neither build has a figure for its headline finding — the cross-generator collapse (duplicate 0.9556 → 0.30; canonical CV 0.5267 → val 0.165) or the KG per-type F1s (canonical symptoms 0.404 vs medications 0.9203; duplicate symptoms 0.3812 vs medications 0.9220). The reports' central claims are text/tables only.
- **Rounding note (Info D-16):** duplicate Table 1 / fig09 LinearSVC CV mean is 0.9306 in the CSV but 0.9305 from the rounded folds (0.9236+0.9167+0.9444+0.9097+0.9583 = 4.6527/5 = 0.93054). The CSV mean comes from unrounded scores; the 0.0001 gap is a rounding artefact, not an error. All other means reproduce from rounded folds.
- **CV "± std" convention (shared Minor S-04):** both builds use population std (numpy `.std()`, ddof=0) — verified: canonical LinearSVC pop 0.0226 vs sample 0.0253, ComplementNB pop 0.0313 vs sample 0.0350; duplicate tuned pop 0.0113 vs sample 0.0126. Neither report states this.

## 2. Phase 8 — Report consistency audit

### 2.1 Format agreement (both builds)

- **md vs docx vs pdf vs html: numerically identical.** Occurrence counts of 28 checked keys (0.6915, 0.5211, 0.1950, 0.5267, 0.165, 6.03, 12.06, 0.9403, 0.9556, 0.28, 0.2844, 0.2867, 96.55, 0.9652, 0.6756, 0.6556, ComplementNB, LinearSVC, "first classical", 0.818, 0.6803, 0.6507, 0.6431, 0.6643, 0.6573, …) match across all four formats in each build. One trivial exception: the substring "17" occurs 3× in duplicate `report.html` vs 2× in md (a rendering artefact; all substantive keys match). Consequence: fixing `report.md` and re-rendering fixes every format; no format has drifted.
- **Reference list: NONE in either report** (grep "Reference" = 0 hits in both `report.md` files; no "References"/"Bibliography" section). Named works carry no citations: canonical §1 names MedPI, HealthBench, MedDialogRubrics, MediLongChat, Thousand Voices of Trauma; duplicate §5 names NoteChat. No DOI/author/year/venue appears in either report. (Phase 4 open item 13.)
- **Reports state the corrected kept models? NO, in either build.** Canonical still names ComplementNB as the kept model (§4.1, §5) and never names LinearSVC except once, in the §4.1 table row. Duplicate still calls tuned LogReg "the best model" (Abstract, §4.1, §7) without the LinearSVC test tie in the lead sentence (the tie is disclosed mid-§4.1: "LinearSVC matches the test accuracy (0.9556…)").
- **"Best model" wording qualified? NO.** Canonical: the ranking is a rule outcome (Phase 5+6: CV gap +0.0056, paired-bootstrap OOF 95% CI [−0.0133, +0.0244]; LogReg wins CV at fold-seeds 7/123; validation picks ComplementNB 0.195 over LinearSVC 0.165). Duplicate: exact test tie 172/180 each, paired difference 0.0, CI [−0.0222, +0.0222].

### 2.2 Number trace — canonical report (`report.md`, 16,541 B)

Verified correct (spot list — every value below was recomputed from disk or from the Phase 2/3/5+6 evidence named): §2 split sizes 900/450, 200/100, 100/50; domain/encounter/difficulty counts; utterance ranges/means 18–46/27.3, 14–29/21.45, 14–25/20.56; word means 767.7/841.4/683.2 and ranges 391–1539/532–1350/437–1033; speaker roles 15,064/4,214/3,998/3,758/3,384/416/82; fact means train 2.14/3.29/2.76/0.95/2.49/0.16, validation 1.37/1.96/2.96/1.00/1.89/0.16, challenge 1.52/2.00/2.00/1.00/1.00/0.32; vocab 32/24/63/10 = 129; assertion/temporality/experiencer/severity/trend/status/adherence counts (all sum correctly, e.g. conditions 1,640+216+70 = 1,926 = 2.14×900); follow-up actions 414/402/390/312/318/408, committed 1,680 vs 564; escalation 144/900, 32/200, 32/100; evidence 6,847/6,847 exact substrings (5,427/1,004/416); noise counts all three splits; §4.1 classifier table all 9 rows vs `results_summary.csv`; chance levels 0.111/0.167/0.333/0.84; escalation P 1.00 / R 0.25 / F1 0.40, macro-F1 0.67 (verified: (0.40+0.9333)/2 = 0.6667); fix arm 0.1650 vs 0.1750, 0.2700 vs 0.2650; learning curve 1.0 flat, validation 0.16/0.185/0.18/0.175 (independently refit this phase); §4.2 KG table all TP/FP/FN and per-type F1s (conditions 0.625, symptoms 0.404, medications 0.9203, measurements 0.7064; challenge medications P 1.00, F1 0.9011, TP 82/FP 0/FN 18); distractor trap 14/70 (0.20) and 0/24 (0.00) — re-implemented this phase; §4.3 23 attribute-level flips, w0008/w0024 identical, 22/25 spurious KG change (0.88), 3/25 stable; §4.4 demo 1/3; §1 vendor scores verbatim (Phase 4 verified: zero-shot 0.44/0.468/0.356/0.04; +300 0.99/0.765/0.513/0.71; +600 1.00/0.791/0.461/0.75; +900 0.99/0.818/0.473/0.68; anchor 0.95/0.724/0.499/0.64; tier-900 noisy 0.99/0.804/0.455/0.643); "no reason wording shared across splits" verified true (exact reason strings differ across splits).

Mismatches (stated → correct; source):

| # | Location | Stated | Correct | Note |
|---|---|---|---|---|
| C-M1 | Abstract; §4.1 CV paragraph; §5; §6; §7 | Kept model ComplementNB; CV 0.5211 ± 0.0313; validation 0.1950; "0.33-point collapse" | Kept model **LinearSVC**; CV **0.5267 ± 0.0226**; validation **0.165**; collapse **0.36-point** (0.5267 − 0.165 = 0.3617) | Superseded by Phase 3 C-01 correction; §4.1's "best validation accuracy among encounter models" describes the superseded selection rule. Major C-01 |
| C-M2 | §2, evidence paragraph | "Evidence per clean record: train mean 6.03 (max 17), validation 5.02 (max 12), challenge 4.16 (max 9)" | Per-clean means **12.06 / 10.04 / 8.32** (ranges 6–17 / 7–12 / 8–9); 6.03/5.02/4.16 are all-record means | P2-2, banned #13. Maxima happen to be right (noisy rows have 0 evidence). Minor C-04 |
| C-M3 | §2, escalation paragraph | "18 distinct combinations in train" | **17** (the 17 keys sum to exactly 144) | P2-3, banned #14. Validation 5 and challenge 8 are correct. Minor C-04 |
| C-M4 | §2, distractor paragraph | "Seven distractor names are also real gold condition names" | **9**: breast cancer, cellulitis, colon cancer, gallstones, kidney stones, migraine, psoriasis, shingles, stroke | P2-5, banned #15. Minor C-04 |
| C-M5 | §1, item (1) | "the first classical-ML (no LLM, no paid API, CPU-only) approach on this dataset" | FALSE — the duplicate build is classical ML on the same dataset and predates the canonical by ~1 hour | C-04, banned #1. Major C-02 |
| C-M6 | §1, item (4) | "the first encounter-type, clinical-domain, difficulty-tier and escalation classification on this dataset" | Clinical-domain part FALSE — the duplicate did clinical-domain classification first; encounter/difficulty/escalation parts stand as far as search establishes | Banned #5. Major C-02 |
| C-M7 | §1, item (5) | "the first independent audit of the generator's design claims" | FALSE as "first" — the duplicate report §2 audits the generator first, same day, earlier | Banned #4. Major C-02 |
| C-M8 | §1, item (2) | "the first evidence-grounded clinical KG construction, scored on machine-verified exact-substring quotes" | VERIFIED only scoped to this dataset; as written it lacks the "on this dataset" qualifier | Banned #3. Minor C-05 |
| C-M9 | Abstract; §4.2 | "reaches lenient F1 0.6915 … against a fine-tuned Qwen3-4B's lenient F1 0.818 on the same split"; "Our no-LLM extractor reaches 0.6915 — below both" | The two lenient F1s use different scoring rules (project name-only substring vs vendor slot-level lenient); ranking them like-for-like is invalid — state both scoring rules beside the numbers, never rank without them | Banned #11/#24. Major C-03 |
| C-M10 | Abstract; §4.3 | "flip facts at attribute level, never at fact-name level"; "0 flip at fact-name level" | Definitional, unstated: attribute-level 23/25; **present-fact NAME flips 6/25** (w0003, w0005, w0011, w0013, w0019, w0021); all-names flips 0/25. The definition must be stated beside the number every time | Banned #12. Minor C-06 |
| C-M11 | §7 | "`results_summary.csv` holds all 12 tried-model rows with CV columns for the kept model" | True of the staged CSV only; the CV columns sit on the ComplementNB row. In the corrected CSV they sit on the **LinearSVC** row | Minor C-10 |
| C-M12 | §6 | "train accuracy 1.0, within-train CV 0.52, validation 0.20 for the same encounter-type task" | Kept-model CV **0.5267 (≈0.53)**, validation **0.165 (≈0.17)** | Part of C-01 staleness; folded into Major C-01, listed here for trace completeness |
| C-M13 | Abstract | "best multi-class accuracy 0.4200 for difficulty, 0.1950 for encounter type" | Literally true as maxima (ComplementNB still has the highest encounter validation accuracy), but 0.1950 is no longer the kept model's accuracy — stale-adjacent wording, not a false number | Not counted as a mismatch; flagged so Phase 12 rewords it |

### 2.3 Number trace — duplicate report (`report.md`, 24,653 B)

Verified correct (spot list): §2 split sizes, utterance/word means and ranges, 30,916 utterances, speaker percentages 48.73/13.63/12.93/12.16/10.95/1.35 (clinician 0.27% omitted — see D-M13), fact means, 144/900 escalation, vocab 24/32/63/10 = 129, fatigue 356, hypertension 128, insulin glargine 48, measurements 108 each, escalation reasons 50/44, ED 50, follow-up 2,244 items / 74.87% committed (1,680/2,244), evidence 6,847/6,847 rate 1.0, per-clean evidence 6–17/12.06, 7–12/10.04, 8–9/8.32, distractor exposure 168/168 = 1.0; §3.1 cleaned mean 740.4 words (recomputed this phase); §3.2 split 720/180, 90 scenarios; §4.1 per-class F1 0.9412–0.9677, post-discharge recall 0.8889; §4.2 C sweep 0.7736/0.9222/0.9319/0.9361/0.9403, ngram 0.9403 vs 0.9292, train 1.0/1.0/1.0/0.9972, tuned train-to-CV gap 0.0597 ("about 0.06"); §4.4 noise robustness 0.9556/0.9556, 0 disagreements over 90 pairs (refit this phase); §4.5 KG numbers and Table 2 — all 15 rows, F1 arithmetic max abs delta 0.0 (this phase); trap 5/70 = 0.0714, 0/24; quotes 664/664, 632/632, 302/302 (total 1,598/1,598); §4.6 minimal pair 2/6, 1/6, spillover mean 0.67 (4 spillover facts over 6 families), 0/19 — re-implemented this phase; §4.7 demo 2/3, cardiometabolic→medication-management error; Table 1 folds/means/stds/test/kept (except the 0.0001 LinearSVC rounding artefact, D-16); Table 3.

Mismatches (stated → correct; source):

| # | Location | Stated | Correct | Note |
|---|---|---|---|---|
| D-M1 | Abstract; §4.3; §4.4; §5; §6(2); §7 | Validation clean 0.28, noisy 0.29; "a drop of 0.6756" | Validation clean **0.30** (720-fit models, both LogReg rows), noisy 0.29; drop **0.6556** (0.9556 − 0.30) | D-01, corrected CSV. Major D-01 |
| D-M2 | §4.3 | Per-domain validation-clean: post-discharge 0.5294, respiratory 0.4118, cardiometabolic 0.25, cardiovascular 0.25, medication 0.1765, chronic care 0.0588 | Post-discharge **0.4706**, respiratory **0.5294**, cardiometabolic 0.25, cardiovascular **0.3125**, medication **0.1176**, chronic care **0.1176** (refit this phase; matches Phase 3 corrected values) | 5 of 6 entries wrong. Major D-01 |
| D-M3 | §4.3; §5 | "96.55% of validation tokens are covered by the training vocabulary (67.7% of word types)" | **0.9652** of 164,040 tokens / **0.6769** of 6,381 types (computed in-notebook in the corrected notebook) | P2-4/D-02, banned #16. The conclusion ("not a vocabulary problem") still stands at 0.9652. Minor D-08 |
| D-M4 | §4.3 | Reverse check "0.2733 (ComplementNB) and 0.2844 (logistic regression, C=1.0)"; Abstract "(0.27–0.28)" | LogReg **0.2867** (CNB 0.2733 exact); range **0.27–0.29** | D-02, banned #17. Minor D-09 |
| D-M5 | §5 | "the vendor's own cookbook uses a different dataset (synthetic clinical notes)"; "no notebooks, papers, or benchmarks on this exact dataset were found in web search" | FALSE — `fabricate_transcripts_fireworks_sft.ipynb` exists in `TonicAI/cookbooks` and uses this exact dataset (Phase 4 fetched the raw notebook; C-05 resolved) | Banned #6. Major D-02 |
| D-M6 | §5 | "The closest related work is NoteChat" | NARROWED — the vendor cookbook is closer than NoteChat | Major D-02 (same §5 prior-work correction) |
| D-M7 | §5 | "the minimal-pair and cross-generator evaluations reported here are, to our knowledge, the first published measurements on this dataset" | NARROWED — "published" is false (no Kaggle notebook page for either build was found; both exist only as local files); "first measurements" only, Code-tab check pending | Banned #7. Major D-02 (same §5 correction) |
| D-M8 | Abstract; §4.1; §7 | "the best model, a TF-IDF logistic regression"; "The tuned logistic regression … is the best model" | Best only by grouped CV (0.9403 vs LinearSVC 0.9306); on the held-out test it **ties LinearSVC exactly, 0.9556 = 172/180 each** (macro-F1 0.9561 vs 0.9562; paired diff 0.0, CI [−0.0222, +0.0222]). State the metric and the tie every time | D-03, banned #9, Phase 5+6 M2. Major D-05 |
| D-M9 | §4.1; §7 | "The 90% bar is therefore met honestly by three models" (§4.1); §7 headline without scope | The 90% bar is met only **within the train generator family**; the same models score 0.30 cross-generator. Attach the scope in every sentence | Banned #19. Minor D-10 |
| D-M10 | Abstract (last sentence); §8 | "All numbers are taken from the executed notebook that accompanies this report" / "All numbers in this report are taken from the executed notebook outputs and the two CSV files" | FALSE for the coverage numbers (D-M3) and the reverse-check LogReg number (D-M4), which appear in no executed-notebook output or CSV on disk | Banned #18. Major D-04 |
| D-M11 | §2 | "insulin glargine the most frequent medication (48; medication frequencies are nearly flat at 44–48)" | FALSE as a general claim — full distribution over 63 medications is **18–48** (48×1, 46×3, 44×18, 42×10, 40×9, 38×7, 36×4, 34×1, 32×6, 26×2, 20×1, 18×1); **41 of 63 are below 44**. Only the top 22 are in 44–48 | NEW finding this phase. Major D-03 |
| D-M12 | §3.3 | Negation guard markers listed as "(no, not, denies, denied, without, never, no signs of, do not have, does not have, did not have)" | The code uses **"don't have", "doesn't have", "didn't have"** (contractions), not the expanded forms. ("do not have" would still be caught in practice because "not " is itself a marker, so this is a description error, not a behaviour error) | NEW finding. Minor D-13 |
| D-M13 | §4.7 | "the most confusable pair is cardiometabolic follow-up against medication management" | NOT unique — the confusion matrix (refit this phase) has **four** off-diagonal pairs tied at 2 errors: cardiometabolic→medication 2, medication→chronic 2, post-discharge→cardiovascular 2, post-discharge→respiratory 2 (8 errors total) | NEW finding. Minor D-14 |
| D-M14 | §2 | Speaker percentages list six roles (patient 48.73% … family caregiver 1.35%) | The seventh role **clinician (82 utterances, 0.27%)** is omitted from the list (it is disclosed as defect (2) in the same section) | Minor D-15 |
| D-M15 | §6, limitation 2 | "cross-generator accuracy is 0.28" | **0.30** (720-fit; D-M1) | Part of Major D-01, listed for trace completeness |

### 2.4 Banned claims (Phase 4 §6) — presence check in each report

Verbatim quotes where present; "absent" means the wording does not occur.

| # | Banned claim | Canonical | Duplicate |
|---|---|---|---|
| 1 | "First classical-ML" for the canonical | **PRESENT** §1(1): "the first classical-ML (no LLM, no paid API, CPU-only) approach on this dataset" | n/a (the "first" belongs to the duplicate) |
| 2 | Unqualified "first ML benchmark/model" | Absent (claims are scoped "classical-ML") | Absent |
| 3 | Unqualified "first evidence-grounded clinical KG" | **PRESENT** §1(2): "the first evidence-grounded clinical KG construction, scored on machine-verified exact-substring quotes" (no "on this dataset" qualifier in the sentence) | Absent |
| 4 | "First independent audit" | **PRESENT** §1(5): "the first independent audit of the generator's design claims" | Absent |
| 5 | "First clinical-domain classification" for the canonical | **PRESENT** §1(4): "the first encounter-type, clinical-domain, difficulty-tier and escalation classification on this dataset" (domain part false) | n/a |
| 6 | "Vendor's cookbook uses a different dataset" / "no notebooks on this exact dataset" | Absent (canonical §1 corrects this) | **PRESENT** §5: "the vendor's own cookbook uses a different dataset (synthetic clinical notes)"; "no notebooks, papers, or benchmarks on this exact dataset were found in web search" |
| 7 | "First published measurements" | Absent | **PRESENT** §5: "the first published measurements on this dataset" |
| 8 | "Apache-2.0" as established licence | **PRESENT** (header): "TonicAI/synthetic_clinical_conversations (Hugging Face, Apache-2.0, released 2026-07-30)" — stated without qualifier; licence not confirmed from the fetched HF page text (P2-1) | Absent (duplicate states no licence at all) |
| 9 | "Best model" (duplicate) without metric/tie | n/a | **PRESENT** Abstract: "the best model, a TF-IDF logistic regression, reaches 0.9403 ± 0.0113…"; §4.1: "The tuned logistic regression (C=10.0, word 1–2 grams) is the best model" |
| 10 | "Best model" canonical as ComplementNB / 0.5211 / 0.1950 | **PRESENT** §4.1: "Cross-validation on the kept model (ComplementNB encounter_type, best validation accuracy among encounter models)"; §5: "The kept model is ComplementNB for encounter type (validation 0.1950, 5-fold grouped CV 0.5211 ± 0.0313)" | n/a |
| 11 | "0.6915 vs vendor 0.818" like-for-like | **PRESENT** Abstract: "reaches lenient F1 0.6915 … against a fine-tuned Qwen3-4B's lenient F1 0.818 on the same split"; §4.2: "Our no-LLM extractor reaches 0.6915 — below both" | Absent |
| 12 | Flip counts without the definition | **PRESENT** Abstract: "flip facts at attribute level, never at fact-name level"; §4.3: "23 flip the gold target at attribute level … and 0 flip at fact-name level" (no definition stated) | Absent as a violation — §3.4 defines the ground-truth change as the symmetric difference of present-fact name sets beside the numbers |
| 13 | Evidence means 6.03/5.02/4.16 as per-clean | **PRESENT** §2: "Evidence per clean record: train mean 6.03 (max 17), validation 5.02 (max 12), challenge 4.16 (max 9)" | Absent (duplicate §2 has the correct 12.06/10.04/8.32) |
| 14 | "18 distinct escalation combinations in train" | **PRESENT** §2 | Absent |
| 15 | "Seven distractor names are also real gold condition names" | **PRESENT** §2 | Absent |
| 16 | "96.55% / 67.7%" as a computed number | Absent | **PRESENT** §4.3 and §5: "96.55% of validation tokens are covered by the training vocabulary (67.7% of word types)" |
| 17 | "Reverse check LogReg 0.2844" | Absent | **PRESENT** §4.3: "0.2844 (logistic regression, C=1.0)" |
| 18 | "All numbers are taken from the executed notebook…" (duplicate §8) | n/a | **PRESENT** §8 and Abstract (last sentence) |
| 19 | "The 90% bar is met" without generator-family scope | n/a | **PRESENT** §4.1: "The 90% bar is therefore met honestly by three models" (no scope in the sentence); §7 headline likewise |
| 20 | "No model reached 90%" without cross-generator scope | Absent as a violation — Abstract and §5 both carry the scope ("on the cross-generator validation split") | n/a |
| 21 | "Validated / generalises / clinically applicable" | Absent (report is careful: §6 "this work audits the generator's design instead of assuming realism") | Absent (§6: "Nothing here certifies performance on real consultations") |
| 22 | "KG extractor is counterfactually sensitive/stable" | Absent (report says the test is vacuous and the KG "moves spuriously") | Absent (report: "the extracted knowledge graph is not counterfactually stable") |
| 23 | "Minimal-pair challenge passed / flips detected" | Absent (report: "the test as designed is vacuous") | Absent (report: "the minimal-pair challenge as a name-level test is not passed") |
| 24 | Ranking vs R-SAT / vendor 0.818 / HealthBench / Arumugam | **PRESENT** via #11 (vendor 0.818 ranking); no R-SAT/HealthBench/Arumugam ranking found | Absent |
| 25 | DOI/author/year/venue not in the approved set | No DOI/author/year/venue appears anywhere in either report (no reference list at all) — nothing to check against the set; the named works (MedPI, HealthBench, NoteChat, …) are uncited | Same as canonical |

Banned-claim tally: canonical contains 11 of the 25 (##1, 3, 4, 5, 8, 10, 11, 12, 13, 14, 15); duplicate contains 7 (##6, 7, 9, 16, 17, 18, 19). Items 2, 20, 21, 22, 23, 25 are absent from both reports as violations; item 24 is present only via #11 in the canonical.

## 3. Issue register (Phases 7+8 only)

Severity: Critical = wrong headline/conclusion; Major = wrong number or claim that changes interpretation, or a publication-blocking defect; Minor = wrong/small number, misleading wording, or presentation defect that does not change the headline; Info = cosmetic or gap note.

| ID | Sev | Build | Location | Issue (correct value in §1/§2) |
|---|---|---|---|---|
| S-01 | Major | Both | All 18 figures | 150 dpi everywhere (PIL-verified), 300 dpi standard unstated in either report; re-render all at 300 dpi |
| S-02 | Minor | Both | All 18 figures | No figure number, no caption, no n stated on any figure |
| S-03 | Major | Both | Both reports | No reference list in either report; named works uncited (Phase 4 open item 13) |
| S-04 | Minor | Both | Both reports, every "± std" | Std convention unstated; verified population std (ddof=0) in both builds |
| S-05 | Info | Both | Both reports | No figure visualises the cross-generator collapse or the KG per-type F1s — the headline findings have no figure |
| C-01 | Major | Canonical | Abstract; §4.1; §5; §6; §7 | Kept-model numbers stale: ComplementNB 0.5211 ± 0.0313 / val 0.1950 → LinearSVC 0.5267 ± 0.0226 / val 0.165; collapse 0.33 → 0.36 |
| C-02 | Major | Canonical | §1 items (1), (4), (5) | "First" claims false: first classical-ML, clinical-domain part of (4), first independent audit (banned #1/#4/#5) |
| C-03 | Major | Canonical | Abstract; §4.2 | Vendor-0.818 comparison presented like-for-like ("below both"; banned #11/#24) |
| C-04 | Minor | Canonical | §2 | False numbers P2-2 (evidence means), P2-3 (18→17 combos), P2-5 (7→9 distractor-gold names); banned #13/#14/#15 |
| C-05 | Minor | Canonical | §1 item (2) | "First evidence-grounded clinical KG" unqualified — needs "on this dataset" (banned #3) |
| C-06 | Minor | Canonical | Abstract; §4.3 | Flip counts without the definition label (banned #12) |
| C-07 | Minor | Canonical | fig05 | Legend hides the punctuation-loss bar group (figure FAIL, presentation) |
| C-08 | Minor | Canonical | fig04, fig06 | Overlaid histograms use different per-group bin edges (bins=25 / bins=20 over each group's own range) |
| C-09 | Minor | Canonical | fig07 | Shows 7 of 9 classifier rows (fix-arm rows absent) |
| C-10 | Minor | Canonical | §7 | "CV columns for the kept model" describes the staged CSV (CV on ComplementNB row) |
| C-11 | Minor | Canonical | §4.1; §5 | "Best model"/ranking wording unqualified — CV gap +0.0056, CI [−0.0133, +0.0244] (Phase 5+6 M1) |
| C-12 | Info | Canonical | fig01 | Legend touches the last train bar's top corner (cosmetic) |
| D-01 | Major | Duplicate | Abstract; §4.3; §4.4; §5; §6(2); §7 | Staged val-clean 0.28 / drop 0.6756 / per-domain list (5 of 6 wrong) → 0.30 / 0.6556 / corrected per-domain |
| D-02 | Major | Duplicate | §5 | Prior-work claims false: vendor cookbook "uses a different dataset", "no notebooks… on this exact dataset", "closest related work is NoteChat", "first published measurements" (banned #6/#7) |
| D-03 | Major | Duplicate | §2 | "Medication frequencies are nearly flat at 44–48" FALSE — range 18–48, 41/63 below 44 (NEW) |
| D-04 | Major | Duplicate | Abstract; §8 | Provenance sentence "All numbers are taken from the executed notebook…" FALSE for coverage + reverse-check numbers (banned #18) |
| D-05 | Major | Duplicate | Abstract; §4.1; §7 | "Best model" unqualified — exact test tie with LinearSVC 0.9556 = 172/180 each (banned #9; Phase 5+6 M2) |
| D-06 | Major | Duplicate | fig09 | Y-axis truncated at 0.5; kept/tuned model (CV 0.9403) absent; error bars unlabeled (figure FAIL) |
| D-07 | Major | Duplicate | report.md/docx/pdf | Only 3 of 10 figures embedded (fig02–fig08 never shown) |
| D-08 | Minor | Duplicate | §4.3; §5 | Coverage 96.55%/67.7% → 0.9652/0.6769 (banned #16) |
| D-09 | Minor | Duplicate | §4.3 | Reverse-check LogReg 0.2844 → 0.2867; range "0.27–0.28" → "0.27–0.29" (banned #17) |
| D-10 | Minor | Duplicate | §4.1; §7 | "90% bar met" without generator-family scope in the sentence (banned #19) |
| D-11 | Minor | Duplicate | fig03, fig04 | Per-panel bin edges differ across panels (bins=15 / bins=20 over each panel's own range) |
| D-12 | Minor | Duplicate | fig05, fig07 | Arbitrary top-N tails: fig05 tie at 84 (chest pain shown, increased thirst excluded); fig07 18-way tie at 44 (11 of 18 shown) |
| D-13 | Minor | Duplicate | §3.3 | Negation markers misstated ("do not have…" vs code "don't have…") |
| D-14 | Minor | Duplicate | §4.7 | "Most confusable pair" not unique — four pairs tie at 2 errors |
| D-15 | Minor | Duplicate | §2 | Speaker percentages omit clinician (82 utterances, 0.27%) |
| D-16 | Info | Duplicate | Table 1; fig09 | LinearSVC CV mean 0.9306 vs 0.9305 from rounded folds (0.0001 rounding artefact; CSV mean from unrounded scores) |

**Counts: 0 Critical / 12 Major / 18 Minor / 3 Info = 33 issues.**
Major (12): S-01, S-03, C-01, C-02, C-03, D-01, D-02, D-03, D-04, D-05, D-06, D-07.
Minor (18): S-02, S-04, C-04, C-05, C-06, C-07, C-08, C-09, C-10, C-11, D-08, D-09, D-10, D-11, D-12, D-13, D-14, D-15.
Info (3): S-05, C-12, D-16.

## 4. What passed (for the record)

- **Every plotted value in all 18 figures recomputes exactly** from the Parquet files / corrected CSVs (counts, histogram bin totals, shares, bar values, learning curve by independent refit, CV means/stds, confusion matrix by independent refit). No figure contains a fabricated or wrong number.
- **KG numbers in both reports are correct:** canonical per-type and micro F1s (0.6915/0.6643/0.6573) and duplicate Table 2 (all 15 rows, F1 arithmetic max abs delta 0.0); distractor traps (canonical 14/70 and 0/24; duplicate 5/70 = 0.0714 and 0/24) and minimal-pair rates (2/6, 1/6, spillover 0.67, 0/19) all re-implemented and reproduced this phase.
- **Duplicate §4.4 noise robustness verified:** 0.9556/0.9556, 0 disagreements over 90 paired test scenarios (refit this phase).
- **Canonical §4.1 classifier table, §4.2 KG table, §1 vendor scores, and both reports' dataset-description numbers** (§2, except the items in §2.2/§2.3) all verify exactly.
- **Both reports are honest about the negative results** (cross-generator collapse, counterfactual instability, vacuous name-level test, no 90% cross-generator) and contain none of the banned "validated/generalises/clinically applicable", "counterfactually stable", or "challenge passed" claims (banned ##21–23 absent from both).
- **Formats agree:** md/docx/pdf/html numerically identical in each build; docx/pdf embedded images md5-identical to staged PNGs.

## 5. Must-fix list for Phase 12

### Canonical (in priority order)
1. **Kept-model numbers everywhere** (C-01): Abstract, §4.1 CV paragraph, §5, §6, §7 — LinearSVC, CV 0.5267 ± 0.0226, validation 0.165, collapse 0.36-point; §4.1 must describe CV-based selection, not validation-based; §7's "CV columns for the kept model" follows the corrected CSV.
2. **§2 numbers** (C-04): per-clean evidence means 12.06/10.04/8.32 (ranges 6–17/7–12/8–9); escalation combos 17; distractor-gold names 9.
3. **§1 novelty claims** (C-02, C-05): drop "first classical-ML", "first clinical-domain classification", "first independent audit" as "first" for this build; scope the KG claim with "on this dataset".
4. **Vendor comparison** (C-03): state both lenient-F1 scoring rules beside 0.6915 vs 0.818; delete "below both" ranking.
5. **Flip-definition labels** (C-06): state the definition beside every flip count (attribute-level 23/25; present-fact names 6/25; all-names 0/25).
6. **Reference list** (S-03): add, from the Phase 4 §8 approved set only.
7. **Std convention** (S-04): state population std (ddof=0) wherever "± std" appears; qualify the ranking with the Phase 5+6 CI (C-11).
8. **Figures** (S-01, S-02, C-07, C-08, C-09): re-render all 8 at 300 dpi with figure numbers, captions and n; move the fig05 legend off the data; use shared bin edges in fig04/fig06 (or separate panels); add the two fix-arm rows to fig07 (or state the omission). Re-render docx/pdf afterwards (their embedded images are the staged PNGs).

### Duplicate (in priority order)
1. **Cross-generator numbers everywhere** (D-01): val-clean 0.30, drop 0.6556, corrected per-domain list (post-discharge 0.4706, respiratory 0.5294, cardiovascular 0.3125, chronic 0.1176, medication 0.1176, cardiometabolic 0.25) — Abstract, §4.3, §4.4, §5, §6(2), §7.
2. **§5 prior-work retraction** (D-02): vendor cookbook exists and uses this exact dataset; NoteChat is not the closest work; "first published measurements" → "first measurements" with the Code-tab check pending.
3. **Medication-frequency sentence** (D-03): replace "nearly flat at 44–48" with the true distribution (range 18–48; 41/63 below 44).
4. **Provenance sentence** (D-04): restrict "all numbers from the executed notebook" to truth — coverage and reverse-check numbers now come from the corrected notebook (0.9652/0.6769, 0.2867).
5. **Best-model + 90% wording** (D-05, D-10): name the metric and the LinearSVC test tie every time; attach "within the train generator family" to every "90% bar met" sentence.
6. **Coverage / reverse-check numbers** (D-08, D-09): 0.9652/0.6769; 0.2867; range 0.27–0.29.
7. **Small corrections** (D-13, D-14, D-15): negation markers as coded ("don't have" etc.); "most confusable pair" → four-way tie at 2 errors; add clinician 0.27% to the speaker percentages.
8. **Reference list** (S-03): add, from the Phase 4 §8 approved set only.
9. **Std convention** (S-04): state population std wherever "± std" appears.
10. **Figures** (S-01, S-02, D-06, D-07, D-11, D-12): re-render all 10 at 300 dpi with figure numbers, captions and n; fix fig09 (y-axis from 0, add the tuned C=10 bar, label the error bars as ± population std); embed fig02–fig08 in the report (or state why they are appendix-only); use shared bin edges in fig03/fig04 (or note the per-panel binning); note the tie-breaks in fig05/fig07. Re-render docx/pdf afterwards.

### Shared / both builds
- Re-render **all 18 figures at 300 dpi** (S-01); add figure numbers, captions and n (S-02); add a reference list to both reports from the Phase 4 approved set only (S-03); state the population-std convention (S-04). Consider adding one figure per build for the cross-generator collapse and one for KG per-type F1s (S-05) — the headline findings currently have no figure.
- **Not required by this phase:** no figure needs regeneration for value reasons — every plotted value is exact, and the corrected re-execution figures are md5-identical to the originals. Do not renumber or relabel figures silently; keep the existing fig01–fig10 file names.
- **Open items carried forward (not Phase 7+8 findings):** Kaggle Code-tab live-browser check (Phase 4 item 1); licence live check P2-1 (Apache-2.0 badge); user's pending canonical ruling; challenge-flip definitional labelling is partly done here (C-06) but the canonical report still needs the labels in place.

## 6. Method & reproducibility note

- Script: `working/71/phase7_8_audit.py`, run with `~/workspace/venv_nb/bin/python` (9 Dec 2026); outputs `phase7_8_audit_results.json`. It reads only the original Parquet files (`kaggle-original/71-tonic-clinical-conversations/data/hf/data/`) and the corrected-run CSVs in `working/71/reexec_corr_*/`; it writes nothing outside `working/71/`. The learning-curve refit, confusion-matrix refit, per-domain val refit and noise-robustness refit are fresh fits (LogReg C=10, TF-IDF 8000 1–2-gram sublinear, GroupShuffleSplit seed 42); the KG trap and minimal-pair evaluations are fresh re-implementations of the notebook cells' logic (canonical cell 34, duplicate cell 34). Histogram bin counts use each figure's own binning from the notebook source (`canonical_cells.txt` / `duplicate_cells.txt`).
- Originals were not modified: all reads were read-only; md5 spot-checks confirm the corrected re-execution figures match the originals, and Phase 3's pre/post md5 snapshots (41/41 canonical, 28/28 duplicate) stand.
- No live-browser check was performed or claimed in this phase (Kaggle Code-tab and licence checks remain open).
