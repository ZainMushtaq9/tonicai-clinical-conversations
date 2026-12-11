# Phase 12 Verification Log — Project 71 (TonicAI Synthetic Clinical Conversations)

Date: 9 Dec 2026. Worker: Phase 12 (final notebook + corrected report). Parent: master-research-audit orchestrator.

## 1. Outcome

**PASS.** The final canonical notebook (`final/71-final.ipynb`, 46 code cells) and the duplicate-arm notebook (`71-alt-final.ipynb`, 36 code cells) both execute from scratch with 0 errors, all headline numbers reproduce the corrected runs exactly, all 23 figures are re-rendered at 300 dpi with figure numbers, captions and n, both presentation FAILs are fixed, the two missing figure kinds are added, and the corrected report (`final/REPORT-corrected.md`, 374 lines) is written with a 22-item reference list drawn only from the Phase 4 §8 approved set, zero placeholders, and the licence stated in Phase 4's own wording. **MUST-FIX 12/12 done. SHOULD-FIX 5/9 executed (S1, S3, S5, S6, S9); S4 recorded as design-only with the KG claim dropped to a diagnostic finding; S2, S7, S8 not done with reasons.** Nothing was submitted or published anywhere. Originals verified unchanged before and after (canonical 41/41, duplicate 28/28 md5).

## 2. Execution evidence

### 2.1 Final canonical notebook — `final/71-final.ipynb`

Built from `71-corrected.ipynb` (37 cells) by `build_final.py`: 9 cells appended (S1, bootstrap, S6, S9, S5, S3, figures fig09–fig11, figures fig12–fig13, provenance CSV rewrite) = **46 code cells, 0 markdown cells, 0 comments, 0 docstrings** (verified programmatically with `tokenize` + `ast` on all four notebook files; see §2.4). Outputs redirected to `final/`; data still read read-only from the canonical original folder. All `dpi=150` → `dpi=300`. fig05 legend moved below the axes. Cell 36's stale "first classical ML approach" print replaced with the corrected wording (this build is the cross-generator arm; the parallel duplicate build of 6 Dec 2026 05:48 was first). Demo print labelled "illustrative only, n = 3".

Run script `run_final.py` (nbclient, kernel python3, per-cell timeout 7200 s, `on_cell_execute` checkpoint write to `final_run/71-final-run.ipynb`).

| Attempt | Result | Runtime | Notes |
|---|---|---|---|
| 1 | FAILED at cell 41 (S5) | 423.8 s (cells 0–40 done) | Two bugs in the S5 cell: (a) `CalibratedClassifierCV(cv="prefit")` raises `InvalidParameterError` in sklearn 1.9 ("cv must be int/splitter/iterable/None, got 'prefit'"); (b) `GroupShuffleSplit(test_size=180)` splits by scenario groups, giving 540 fit / 360 calibration rows instead of 720/180. Fixed in `build_final.py`: `test_size=90` (90 scenarios = 180 rows); manual calibration — Platt = LogisticRegression fitted on calibration predicted probabilities; isotonic = per-class IsotonicRegression on calibration probabilities, clipped and renormalised to sum to 1. Notebook rebuilt and re-run from scratch (no stitching). |
| 2 | SUCCESS | 486.9 s | Execution counts 1–46 sequential, 0 errors, inline PNG outputs 0 (Agg backend — figures exist as files; injected later, §2.3). All arm JSONs/CSV written and verified (values in §3–§4). |
| 3 | SUCCESS | 513.1 s | Re-run from scratch after all figure titles were wrapped to two lines (attempt-2 visual check of fig09 showed the long one-line titles clipped at the figure edges). Execution counts 1–46 sequential, 0 errors, inline PNG 0. **All arm JSONs reproduce attempt-2 values exactly** (deterministic seeds; S1 means/wins, bootstrap CIs, S3, S5 re-checked from the new run — identical). |

### 2.2 Duplicate-arm notebook — `71-alt-final.ipynb`

Built from `71-alt-corrected.ipynb` (36 cells) by `build_alt_final.py`; runner `run_alt_final.py`; run dir `final_run_alt/` with `data/` symlinked to the duplicate original's data dir (as in Phase 3 `reexec_corr_duplicate/`). Patches: `FIG_ALT = final/figures`, all savefig paths → `dup_figXX_...png` at dpi=300; titles with figure numbers + n; fig09 fixed in-cell (ylim 0→1.0, tuned LogReg C=10 bar computed in-cell: folds [0.9375, 0.9375, 0.9444, 0.9236, 0.9583], mean 0.9403, std 0.0113 pop; error bars labelled population std).

| Attempt | Result | Runtime | Notes |
|---|---|---|---|
| 1 | SUCCESS | 261.1 s | Counts 1–36, 0 errors, inline PNG 0. `final_run_alt/results_summary.csv` and `extraction_results.csv` **byte-identical** to the corrected duplicate run (`reexec_corr_duplicate/`). All 10 dup figures written. |
| 2 | SUCCESS | 283.9 s | Re-run from scratch after the same title-wrap fix. Counts 1–36, 0 errors. |

### 2.3 Executed copies with inline figures

`inject_final_figures.py` injects the saved 300-dpi PNGs as inline `image/png` outputs into copies of the executed notebooks, following the original `inject_figures.py` pattern (match by figure filename in the cell source).

- `final/71-final-executed.ipynb`: 46 cells, **13 inline PNGs** (fig01–fig13), 0 error outputs, counts sequential 1–46.
- `final/71-alt-final-executed.ipynb`: 36 cells, **10 inline PNGs** (dup_fig01–dup_fig10), 0 error outputs, counts sequential 1–36.
- Injection bug found and fixed in this phase: the first version of the script skipped a second figure in a multi-figure cell once the cell already had a PNG output (cells 43/44 hold 3/2 figures). Fixed by tracking injected figures per cell; re-run from the pristine run notebooks gave 13/13 and 10/10.

### 2.4 Format verification (all four notebook files)

| File | Cells | Markdown | Comments | Docstrings |
|---|---|---|---|---|
| `final/71-final.ipynb` | 46 | 0 | 0 | 0 |
| `final/71-final-executed.ipynb` | 46 | 0 | 0 | 0 |
| `71-alt-final.ipynb` | 36 | 0 | 0 | 0 |
| `final/71-alt-final-executed.ipynb` | 36 | 0 | 0 | 0 |

md5: `final/71-final.ipynb` 0dd6e3953813335eb8b6834eb5bb25e0; `final/71-final-executed.ipynb` 1905a3746e26cbb964b568b17d29bcac; `71-alt-final.ipynb` f97288f400d0982bc371bcb441540b7e; `final/71-alt-final-executed.ipynb` 061bf0b2d3d3a21603e58b58994f896f.

### 2.5 S1 duplicate-arm scratch script

`phase12_s1_duplicate.py` (10 split seeds 42, 7, 123, 0, 2026, 999, 1, 2, 3, 4; GroupShuffleSplit test_size 0.2, 720/180). First run failed with `KeyError: "['model_text'] not in index"` because `model_text` is created by the alt notebook's cell 22 `clean_text` (lowercase, strip speaker-role prefixes, collapse whitespace); fixed by adding that cleaning step verbatim, relaunched, completed. Outputs `final/phase12_s1_duplicate.json` + `.csv`. Tuned LogReg C=10 mean **0.9489, sample SD 0.0183, range 0.9111–0.9722**; LinearSVC mean **0.9467, sample SD 0.0153, range 0.9167–0.9667**. Seed 42 reproduces 0.9556 for both.

## 3. Headline reproduction table (final run vs corrected run)

| Quantity | Corrected run | Final run (attempt 3) | Match |
|---|---|---|---|
| Canonical LinearSVC encounter CV (seed 42) | 0.5267 ± 0.0226 | 0.5267 ± 0.0226 | exact |
| Canonical LinearSVC encounter val | 0.165 | 0.165 | exact |
| Canonical KG val-clean / val-noisy / challenge-clean | 0.6915 / 0.6643 / 0.6573 | 0.6915 / 0.6643 / 0.6573 | exact |
| Canonical challenge accuracy | 0.12 | 0.12 | exact |
| Canonical demo | 1/3 | 1/3 | exact |
| `final/results_summary.csv` numeric values | (corrected run) | identical; only difference is the added `provenance` column (`phase12_final_run_2026-12-09`, 12 rows) | exact |
| Duplicate tuned LogReg C=10 CV | 0.9403 ± 0.0113 pop | 0.9403 ± 0.0113 pop | exact |
| Duplicate tuned LogReg test | 0.9556 (172/180) | 0.9556 (172/180) | exact |
| Duplicate LinearSVC test (tie) | 0.9556 (172/180) | 0.9556 (172/180) | exact |
| Duplicate val-clean | 0.30 | 0.30 | exact |
| Duplicate KG val-clean / val-noisy / challenge-clean | 0.6803 / 0.6507 / 0.6431 | 0.6803 / 0.6507 / 0.6431 | exact |
| Duplicate demo | 2/3 | 2/3 | exact |
| `final_run_alt/results_summary.csv`, `extraction_results.csv` | (corrected duplicate run) | byte-identical | exact |

## 4. SHOULD-FIX arms — results (in-notebook unless stated)

### S1 — Repeated-seed headline estimation — EXECUTED

Canonical, 10 fold-seeds × 4 models in-notebook (`final/phase12_s1_canonical.json/.csv`):

| Model | Mean CV | Sample SD | Range | Wins /10 |
|---|---|---|---|---|
| LogisticRegression | 0.5355 | 0.0102 | 0.5189–0.5544 | 6 |
| LinearSVC | 0.5308 | 0.0050 | 0.5211–0.5378 | 3 |
| ComplementNB | 0.5250 | 0.0109 | 0.5111–0.5476 | 1 |
| MultinomialNB | 0.4527 | 0.0116 | 0.4333–0.4700 | 0 |

**10-seed tally 6/3/1/0.** First six seeds reproduce the corrected 3/2/1 tally exactly (42→SVC 0.5267; 7→LogReg 0.5356; 123→LogReg 0.5411; 0→LogReg 0.5544; 2026→ComplementNB 0.5476; 999→SVC 0.5344). The wrong "2/6 each" tally appears nowhere in the final notebook or the report (grep: 0 hits). Duplicate 10 split-seeds: §2.5.

### Bootstrap CIs — EXECUTED in-notebook (`final/phase12_bootstrap.json`; 10,000 resamples, seed 42)

Encounter val: LinearSVC 0.165 [0.115, 0.220] (exact match to Phase 9+10); ComplementNB 0.195 [0.140, 0.250] (exact); LogReg 0.175 [0.125, 0.230]. Domain 0.265 [0.205, 0.325] (audit [0.205, 0.330]); difficulty 0.42 [0.355, 0.490] (exact); escalation 0.88 [0.835, 0.925] (exact). KG micro: val-clean 0.6915 [0.6642, 0.7180] (audit [0.6643, 0.7183]); val-noisy 0.6643 [0.6355, 0.6921]; challenge-clean 0.6573 [0.6108, 0.7035]. Per-type val-clean: medications 0.9203 [0.8942, 0.9437]; symptoms 0.4040 [0.3399, 0.4677]; conditions 0.6250 [0.5614, 0.6848]; measurements 0.7064 [0.6389, 0.7679]. Small 4th-decimal differences vs the audit are Monte Carlo noise; the report uses the in-notebook values.

### S6 — Paired multiplicity-aware comparison — EXECUTED in-notebook (`final/phase12_s6.json`)

OOF predictions, 5-fold StratifiedGroupKFold seed 42, n = 900; paired bootstrap 10,000 resamples seed 42; Holm over 6 pairs; McNemar exact binomial two-sided on validation n = 200. SVC−CNB +0.0056, CI [−0.0144, +0.0256], bootstrap p 0.6084, Holm 1.0; McNemar b=6/c=12, p 0.2379. LR−SVC −0.0078 [−0.0222, +0.0056], p 0.3016, Holm 0.9048. LR−CNB −0.0022, p 0.8832, Holm 1.0. Only the three pairs vs MultinomialNB survive Holm (diffs +0.0744/+0.0822/+0.0767, p 0.0). "Statistically tied" verdict confirmed. Note: the audit's independent paired-bootstrap CI for SVC−CNB was [−0.0133, +0.0244]; the in-notebook value agrees within Monte Carlo noise and is the one used in the report (the audit value is noted beside it in §4.1.1).

### S9 — Per-class / subgroup error analysis — EXECUTED in-notebook (`final/phase12_s9.json`)

Kept SVC on validation (n=200): routine_followup F1 0.0 [0.0, 0.0] (n_true 22, tp 0); escalation 0.40 [0.1739, 0.5946]; results_review 0.2927; medication_question_or_refill 0.2182; post_discharge_checkin 0.1613; symptom_report 0.1404; medication_reconciliation 0.129; medication_adherence 0.0784; followup_scheduling 0.0488. By domain encounter accuracy 0.0882 (medication_management) to 0.2353 (chronic_care_coordination, respiratory_followup). By difficulty: hard 0.10 (n=40), moderate 0.1667 (n=90), routine 0.20 (n=70).

### S5 — Calibration — EXECUTED in-notebook (`final/phase12_s5.json`; 720-fit base model, grouped fit/calibration split 720/180)

Domain: uncalibrated Brier 0.812, ECE 0.1052; Platt sigmoid 0.827/0.1239 (worse); isotonic 1.3086/0.5840 (fails badly — 180 calibration rows cannot support per-class isotonic fits). Encounter: uncal 0.8938/0.0759; sigmoid 0.8898/0.0443; isotonic 1.0097/0.2436. Audit full-fit values for comparison: domain Brier 0.2365 same-generator OOF → 0.8324 cross-generator; ECE 0.1309. Conclusion: calibration does not transfer; probabilities must not be used as confidences cross-generator; kept LinearSVC has no probabilities at all.

### S3 — Delexicalised / concept arm — EXECUTED in-notebook (`final/phase12_s3.json`)

Delexicalised domain CV 0.7856 ± 0.0452, val 0.285; delex encounter CV 0.4867 ± 0.0245, val 0.165. Gold-concept ceiling: domain CV 0.9533 ± 0.0178, val 0.14 (below 0.17 majority); encounter CV 0.3733 ± 0.0413, val 0.14. Interpretation: even gold-concept features collapse cross-generator — the gap is in the rendering/target distribution, not the representation.

### S2 — Third renderer family — NOT DONE

No third renderer family exists on disk (only train/validation/challenge parquet). Requires a rendering pipeline not available in this audit. Recorded as NOT DONE with this reason in the report (§7, X1) and here; no third family was faked.

### S4 — Attribute-level KG — DESIGN ONLY, NOT EXECUTED

The KG claim is dropped to a diagnostic finding (report §8 + §7). The S4 design is recorded in report §8 with its pre-stated success criterion: stability ≥ 20/25 no-change on attribute-flip families AND flip detection ≥ 0.5. The gold attribute sets needed for scoring already exist in the final notebook's challenge cell (`gold_attr_set`).

### S7 — Real-dialogue spot check — NOT DONE

No consented real-dialogue sample and no ACI-Bench / MTS-Dialog data on disk; no download attempted. Recorded in report §7 (X2).

### S8 — Kaggle Code-tab live check — NOT DONE

No live browser available to this subagent. "First" stays qualified as "as far as search can establish (Code-tab check pending)" in the report. Residual for Phase 22.

## 5. MUST-FIX 12/12 — status

| # | Item | Status / evidence |
|---|---|---|
| M1 | Canonical kept-model numbers → LinearSVC 0.5267 ± 0.0226 / val 0.165; delete validation-based selection language | DONE — report Abstract, §4.1, §6 use the corrected numbers and the CV-mean selection rule; the staged 0.5211/0.1950 appear only beside the C-01 correction. |
| M2 | Scope duplicate 0.9556 at the point of claim (generator family + 0.30 companion + exact tie) | DONE — report §5 carries all three companions in the same sentence at every citation, plus the 6-seed range 0.9111–0.9722, seed 0 at 0.9722, and the borderline tuning gain +0.0167 CI [0.0000, +0.0389]. "Best model" deleted wherever unqualified. |
| M3 | Disclose ranking as rule outcome / seed draw; corrected 3/2/1 tally; never a winner without its CI | DONE — report §4.1.1 (10-seed 6/3/1/0; first six reproduce 3/2/1; S6 CIs; selection-criterion disagreement). Wrong "2/6 each" tally: 0 occurrences in report and notebooks. |
| M4 | Cut clinical-usability / counterfactual-stability claims; per-type table + stability numbers beside every KG headline | DONE — report Abstract, §4.5, §6: extractor "not counterfactually stable and not clinically usable as built"; per-type table (medications 0.9203 vs symptoms 0.404, CIs non-overlapping under either definition); stability 22/25 and 23/25, flip detection 2/6, exact 1/6, 0/19; evidence-quote check qualified. |
| M5 | Vendor-0.818 scoring-rule difference at the point of comparison; never rank across scoring rules | DONE — report §1 + §4.5: vendor lenient F1 0.818 at +900 (zero-shot 0.468; +300 0.765; +600 0.791; gpt-oss-120B anchor 0.724; tier-900 noisy 0.804) under a slot-level lenient-F1 rule, not comparable to the name-only F1 0.6915; vendor fine-tuning not re-run (no Fireworks account) stated. |
| M6 | Reference list from Phase 4 approved set only; novelty scope with "first" credited to the duplicate; licence as unconfirmed; canonical-vs-duplicate choice stated | DONE — report References: 22 items, numbered 1–22, drawn only from Phase 4 §8 (entries 1, 2, 3, 6–24; #4–#5 are internal artefacts, not literature — see §9 reconciliation). Novelty: "first classical-ML benchmark … as far as search can establish", credit to the duplicate build (6 Dec 2026 05:48). Licence: "Apache-2.0 per the dataset card shipped with the files, not confirmed from the fetched HF page text". Build choice stated in §1 with the pending user ruling noted. |
| M7 | CIs everywhere; population-std convention stated | DONE — bootstrap CIs on every headline (in-notebook values, §4 above); "± is the population standard deviation (NumPy ddof=0)" stated in §3; duplicate tuned CV pop 0.0113 vs sample 0.0126 stated. Seed ranges beside headlines. |
| M8 | Figures: 300 dpi, numbered captions with n, fix 2 FAILs, embed all duplicate figures, add missing figures | DONE — 23/23 figures at 300 dpi (PIL-verified 299.9994), figure numbers + captions + n in the titles; fig05 legend fixed (visually verified — all bar groups incl. punctuation-loss visible); duplicate fig09 fixed (ylim 0→1.0, tuned C=10 bar 0.9403 present, error bars labelled pop. std — visually verified); all 10 duplicate figures embedded in the report (§5); collapse (fig09), KG per-type (fig10), seed-range (fig11), calibration (fig12), stability (fig13) figures added. Per-figure binning/tie-break notes stated in §2/§5. |
| M9 | Fix every false/inexact staged number | DONE — §2: 12.06/10.04/8.32, 17 combos, 9 names; duplicate: 0.30/0.6556, corrected per-domain, medication range 18–48 (41/63 below 44), negation markers "don't have", four confusable pairs tie at 2, clinician 0.27%, coverage 0.9652/0.6769, reverse LogReg 0.2867, range 0.27–0.29, flip definitions labelled (23/25 attribute-level, 6/25 present-name w0003/w0005/w0011/w0013/w0019/w0021, 0/25 all-names), KG cross-build gap never ranked, unstratified skew + stratified arm stated. |
| M10 | Scope the 90% gate; report every headline against its majority baseline | DONE — report §6: 90% NOT reached cross-generator (best multi-class upper bound 0.49, difficulty tier; best domain upper bound 0.33); reached same-generator only; escalation CI crossing 0.90 stated as a majority-baseline artefact; baseline table (encounter 0.165 vs 0.12, diff CI includes zero; ComplementNB 0.195 above baseline; domain 0.265 the one clearly-above-baseline signal; difficulty 0.42 below 0.45; escalation 0.88 vs 0.84 with F1 0.40). |
| M11 | Disclose calibration failure + tuning limits; complete §6 Limitations | DONE — report §4.4 (S5 results + audit full-fit values) and §7 (all five omissions listed: seed-fragile ranking, exact tie, kept model not above majority, uncalibrated probabilities + kept model's lack of them, KG instability governing the abstract; tuning limits: canonical fixed/untuned, duplicate tunes only LogReg). |
| M12 | Rewrite the 21 overreaching sentences; label the demos | DONE — the corrected report is written fresh from the corrected runs using the Phase 9+10 §12 corrected wordings (with the 3/2/1 tally); no staged sentence survives. Demos labelled "illustrative only, n = 3" in the notebook and the report; demo section titled "Illustrative predictions". |

## 6. NICE-TO-HAVE (6) — status

N1 neural comparator: NOT DONE — no neural model trained in either build; listed as future work in report §8; no neural-comparison sentence written. N2 tuning sweep for canonical models: NOT DONE — listed as a limitation. N3 stratified grouped split as duplicate primary: NOT DONE — skew stays disclosed beside the headline. N4 clinician reader study: NOT DONE — symptom mechanism stays a statistical inference from TP/FP/FN counts. N5 noise-robustness figure: NOT DONE — reported but unplotted (duplicate 0 disagreements/90 pairs; canonical val-noisy KG F1s). N6 verify counterfactual-fragility study + BioCOMPS: NOT DONE — both stay uncited; not in the approved reference set.

## 7. CANNOT-FIX (6) — disclosed

X1 two renderer families only (report §7); X2 synthetic-only, no clinical use claimed (report §7); X3 name-only extraction cannot detect attribute flips (report §7); X4 90% not reachable cross-generator as configured (report §6/§7); X5 kept model not significantly above majority baseline (report §6/§7); X6 w0008/w0024 byte-identical gold targets, minimal-pair power bounded (report §7).

## 8. Figure list (all 300 dpi, PIL-verified 299.9994)

Canonical (`final/figures/fig01`–`fig13`): fig01 domain distribution; fig02 encounter distribution; fig03 utterance counts; fig04 transcript length; fig05 ASR noise features by split (**FAIL fixed** — legend below axes; all bar groups visible, visually verified); fig06 clean/noisy comparison; fig07 model bars; fig08 learning curve; fig09 cross-generator collapse (**new**); fig10 KG per-type F1s (**new**); fig11 seed range (**new**); fig12 calibration (**new**); fig13 stability (**new**). Duplicate (`final/figures/dup_fig01`–`dup_fig10`): D1 domain; D2 encounter; D3 utterance counts; D4 transcript word counts; D5 symptom frequency; D6 condition frequency; D7 medication frequency; D8 noise features; D9 grouped CV comparison (**FAIL fixed** — ylim 0→1.0, tuned LogReg C=10 bar 0.9403 present, error bars labelled pop. std, visually verified); D10 confusion matrix. All 23 figures are embedded in `final/REPORT-corrected.md` with numbered captions (23 `figures/` links; 13 canonical + 10 duplicate).

Cosmetic residual: in fig05 the legend box slightly overlaps the rotated "speaker label swap" x-tick label. No bar is hidden (the Phase 7+8 FAIL criterion is met); recorded here rather than re-running the notebook for a cosmetic fix.

## 9. Deliverables (all under `~/workspace/master-research-audit/working/71/`)

- `final/71-final.ipynb` (46 cells, 0 md / 0 comments / 0 docstrings) — final canonical notebook.
- `final/71-final-executed.ipynb` (46 cells, 13 inline PNGs, 0 errors) — executed copy.
- `71-alt-final.ipynb` (36 cells, 0 md / 0 comments / 0 docstrings) — final duplicate-arm notebook (kept at working/71 root, alongside `71-alt-corrected.ipynb`, because the duplicate arm lives in its own notebook rather than inside the canonical one).
- `final/71-alt-final-executed.ipynb` (36 cells, 10 inline PNGs, 0 errors) — executed copy.
- `final/REPORT-corrected.md` (374 lines, 63,518 B) — corrected report; Abstract, §1–§9, References (22), Submission status. Zero placeholders (grep TODO/FIXME/placeholder/Lorem: 0 hits). "NOT SUBMITTED". Target Journal of Biomedical Informatics (precedent DR.BENCH, Gao et al. 2023, DOI 10.1016/j.jbi.2023.104286); fallback JAMIA; stretch npj Digital Medicine. Venue-precedent papers are cited inline in the Submission status section as venue evidence only, NOT in the numbered References list (69 precedent).
- `final/figures/` — 23 PNGs at 300 dpi.
- `final/results_summary.csv` (12 rows + `provenance` = `phase12_final_run_2026-12-09`); `final/results_summary_duplicate.csv` (5 rows + `provenance` = `phase12_alt_final_run_2026-12-09`); `final/extraction_results_duplicate.csv` (15 rows + provenance).
- `final/phase12_s1_canonical.json/.csv`, `final/phase12_s1_duplicate.json/.csv`, `final/phase12_bootstrap.json`, `final/phase12_s6.json`, `final/phase12_s9.json`, `final/phase12_s5.json`, `final/phase12_s3.json`, `final/phase12_arms_summary.json`.
- Scripts/logs: `build_final.py`, `build_alt_final.py`, `run_final.py`, `run_alt_final.py`, `inject_final_figures.py`, `phase12_s1_duplicate.py`; logs `phase12_reexec_final_log.txt`, `phase12_reexec_final_stdout.txt`, `phase12_reexec_alt_final_log.txt`, `phase12_reexec_alt_final_stdout.txt`, `phase12_s1_duplicate_log.txt`, `phase12_run_final_console.txt`, `phase12_run_alt_final_console.txt`, `phase12_run_both_console.txt`. Run dirs: `final_run/`, `final_run_alt/`.

## 10. Originals integrity

Pre-run (before any Phase 12 run): canonical 41/41 OK, duplicate 28/28 OK (`md5sum -c` against Phase 3 snapshots, run from each original folder). Post-run (after both final runs + injection + CSV writes): canonical **41/41 OK**, duplicate **28/28 OK**, 0 FAILED. Originals were never modified, overwritten or deleted; all writes went to `working/71/` or `final/`.

## 11. Reconciliations

1. **Reference count 22 vs Phase 11 M6's "25 sources".** Phase 4 §8's approved set is 22 literature sources (entries numbered 1, 2, 3, 6–24); entries #4–#5 are internal artefacts, not literature. The report's 22 matches Phase 4 §8 and the Phase 12 task instruction. Phase 11's "25" counts the two internal artefacts plus one duplicate entry; no literature source was dropped.
2. **Paired-bootstrap CI, SVC−CNB.** Audit (Phase 5+6): [−0.0133, +0.0244]. In-notebook S6: [−0.0144, +0.0256]. Same OOF predictions, different bootstrap RNG streams — Monte Carlo noise; both include zero, verdict identical. Report uses the in-notebook value and notes the audit value beside it.
3. **Bootstrap CIs vs audit, 4th decimal.** Domain val [0.205, 0.325] vs audit [0.205, 0.330]; KG val-clean [0.6642, 0.7180] vs [0.6643, 0.7183]. Monte Carlo noise; report uses in-notebook values.
4. **OOF CIs [0.4933, 0.5589] (LinearSVC CV) and the M7 audit CI list** were not recomputed in-notebook (the bootstrap cell resamples validation records only); they are audit-computed values, used as such and labelled audit-computed in the report's method note.
5. **Alt executed cell 29 stale print path.** The executed duplicate notebook still prints "saved figures/fig09_cv_comparison.png" (original print text); the file was actually saved to `final/figures/dup_fig09_cv_comparison.png` (verified on disk). Cosmetic only; recorded here.
6. **fig05 legend cosmetic overlap** with one rotated x-tick label (§8). No bar hidden.
7. **S1 duplicate scratch script** needed the alt notebook's cell-22 `clean_text` step added verbatim (§2.5); the canonical S1 ran in-notebook.

## 12. Residuals for Phase 22

- Kaggle Code-tab live check (S8) — still pending; "first" stays qualified as "as far as search can establish (Code-tab check pending)".
- Licence live check (P2-1) — still pending; licence stated as "Apache-2.0 per the dataset card shipped with the files, not confirmed from the fetched HF page text".
- User ruling on which 71 folder is canonical — still pending; this paper follows the audit's evidence-based recommendation (canonical build, duplicate as same-generator arm), stated as such in the report.
- S2 third renderer family — not executed (no third family on disk; needs a rendering pipeline).
- S4 attribute-level KG — design only (report §8, with pre-stated success criterion); KG claim dropped to a diagnostic finding.
- S7 real-dialogue spot check — not executed (no real-dialogue data on disk).
- Test set spent on selection (CANNOT-FIX) — headline test numbers reuse the same split; no new held-out data exists.
- N1–N6 — listed as future work / limitations (report §8, §7).
- fig05 legend cosmetic overlap with one x-tick label; alt cell-29 stale print path (both cosmetic, §8/§11).
