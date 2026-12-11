# Phase 3 — Code Audit + Re-execution: Project 71 (TonicAI clinical conversations)

- **Project:** 71 — TonicAI synthetic clinical conversations (`TonicAI/synthetic_clinical_conversations`)
- **Date:** 9 Dec 2026
- **Auditor:** Phase 2 + Phase 3 subagent (parent coordinator `0eb536b7-5afc-4200-ad00-f796434a3557`)
- **Scope:** BOTH builds on disk, in full, in one pass. The canonical build and the earlier duplicate build are audited separately and then compared in the discrepancy investigation (§5).
- **Environment:** `~/workspace/venv_nb/bin/python` — Python 3.12.3, nbclient 0.11.0, scikit-learn 1.9.1, pandas 3.1.1, numpy 2.5.5. All re-executions used a clean kernel, one build at a time (canonical first, then duplicate), never in parallel.
- **Companion document:** `phase2_dataset_audit.md` (Phase 2 — dataset audit, both builds PASS WITH QUALIFICATIONS).

## Builds under audit

| | Canonical (coordinator's delivered build) | Duplicate (earlier parallel build) |
|---|---|---|
| Folder | `~/workspace/kaggle-original/71-tonic-clinical-conversations/` | `~/workspace/kaggle-original/71-tonicai-clinical-conversations/` |
| Notebook | `71-tonic-clinical-conversations-original.ipynb` | `notebook.ipynb` |
| Notebook built | 6 Dec 2026 06:35 (approx) | 6 Dec 2026 05:48 (approx) |
| Report | `report.md` / `.docx` / `.pdf` / `.html` | `report.md` / `.docx` / `.pdf` / `.html` |
| Headline CSV | `results_summary.csv` (12 rows) | `results_summary.csv` (5 rows) + `extraction_results.csv` (15 rows) |
| Figures | `figures/` fig01–fig08 | `figures/` fig01–fig10 |

## 1. Original notebooks as found

### 1.1 Structure (read from the files, not from the build logs)

| | Canonical | Duplicate |
|---|---|---|
| Code cells | 37 | 36 |
| Markdown cells | 0 | 0 |
| Comments (tokenize) | 0 | 0 |
| Docstrings (ast, counted separately) | 0 | 0 |
| Cell ids | unique | unique |
| Stored execution counts | 1–37 sequential | 1–36 sequential |
| Stored error outputs | 0 | 0 |
| Stored inline PNGs (`display_data` image/png) | 8 | 0 |
| Hard-coded headline literals in code | none (numbers appear only in stored outputs) | none (numbers appear only in stored outputs) |

Format verification was programmatic (Python `tokenize` + `ast` over every code cell). Cell-by-cell source dumps: `canonical_cells.txt` (1,085 lines), `duplicate_cells.txt` (1,213 lines).

### 1.2 md5 snapshots (taken before any run)

- `pre_run_md5_canonical.txt` — 41 files.
- `pre_run_md5_duplicate.txt` — 28 files.
- Post-run verification (§7): **41/41 canonical and 28/28 duplicate files hash-identical** — neither original folder was modified by any audit step.

### 1.3 Canonical inline images are injected post-hoc (C-02)

The canonical notebook's 8 stored inline PNGs are **not** execution outputs. The notebook runs under the Agg backend, which stores no inline images; `inject_figures.py` appends the 8 staged PNGs as `display_data` outputs afterwards. Verified: each stored inline PNG is md5-identical to its staged file in `figures/` (fig01–fig08, §2.3). Consequence for this audit: a clean re-execution is expected to produce **0 inline PNGs**; reproduction is judged on stdout + saved PNG files, not on inline images. This is a provenance note, not a results defect — the numbers in the stored outputs are genuine execution outputs.

## 2. Re-execution of the originals

### 2.1 Method

Each original notebook was copied into `working/71/reexec_canonical/` or `working/71/reexec_duplicate/` and re-executed there with a clean kernel via `NotebookClient` (nbclient 0.11.0, kernel `python3`, timeout 3600 s). The only patch to the canonical copy was a path-only redirect of the cell-0 `BASE` line from the original folder to the reexec dir (verified by `run_reexec_canonical.py`, which asserts every other cell source is byte-identical to the original); data was reached through a symlink to the original `data/hf/data/`. The duplicate copy was byte-identical in cell sources (verified by `run_reexec_duplicate.py`); its `data/*.parquet` files were symlinked and its relative paths used as-is. Nothing in either original folder was written to. Runners: `run_reexec_canonical.py`, `run_reexec_duplicate.py`; logs: `reexec_canonical/phase3_reexec_log.txt`, `reexec_duplicate/phase3_reexec_log.txt`.

### 2.2 Results

| | Canonical original | Duplicate original |
|---|---|---|
| Runtime | 38.8 s | 253.5 s |
| Cells executed | 37/37, counts 1–37 sequential | 36/36, counts 1–36 sequential |
| Errors | 0 | 0 |

### 2.3 Cell-by-cell comparison (stored outputs vs re-executed outputs)

Comparison script: `phase3_compare.py` → `phase3_compare.json`, `phase3_compare.txt`.

- **Canonical: stdout identical in 37/37 cells.** `results_summary.csv` byte-identical to the staged file. All 8 re-run figures md5-identical to staged figures. All 8 stored inline PNGs md5-identical to staged figures.
- **Duplicate: stdout identical in 32/36 cells.** The 4 differing cells (25–28) differ **only** in their `elapsed seconds` line — a wall-clock timing, not a result:
  - cell 25: `elapsed seconds 63.9` → `19.6`
  - cell 26: `elapsed seconds 27.8` → `5.9`
  - cell 27: `elapsed seconds 27.2` → `5.2`
  - cell 28: `elapsed seconds 46.7` → `9.4`
  - All fold accuracies, means and standard deviations in those cells are identical. The original run happened under heavy parallel load; the re-run was unloaded.
  - `results_summary.csv` byte-identical to the staged file. `extraction_results.csv` byte-identical to the staged file. All 10 re-run figures md5-identical to staged figures.

## 3. Headline reproduction

### 3.1 Canonical — every headline number reproduces exactly (delta 0)

| Headline (as stored) | Re-executed | Delta |
|---|---|---|
| ComplementNB encounter-type CV 0.5211 ± 0.0313 (folds 0.5222/0.5167/0.5056/0.4833/0.5778) | 0.5211 ± 0.0313, same folds | 0 |
| ComplementNB encounter-type validation accuracy 0.1950 | 0.1950 | 0 |
| LogReg encounter val 0.175 / LinearSVC 0.165 / MultinomialNB 0.125 | same | 0 |
| LogReg clinical_domain val 0.265 | 0.265 | 0 |
| LogReg escalation val 0.88 (majority 0.84, P 1.00 / R 0.25 / F1 0.40) | 0.88, same | 0 |
| LogReg difficulty val 0.42 | 0.42 | 0 |
| KG extractor val-clean F1 0.6915, val-noisy 0.6643, challenge-clean 0.6573 | same | 0 |

### 3.2 Duplicate — every headline number reproduces exactly (delta 0)

| Headline (as stored) | Re-executed | Delta |
|---|---|---|
| LogReg clinical_domain CV 0.9319 ± 0.0142, test 0.9389 | same | 0 |
| LinearSVC CV 0.9306, test 0.9556 | same | 0 |
| ComplementNB CV 0.9167, test 0.9278 | same | 0 |
| RandomForest CV 0.8958, test 0.8722 (kept=False) | same | 0 |
| Tuned LogReg C=10 CV 0.9403 ± 0.0113, test 0.9556, macro-F1 0.9561 | same | 0 |
| Validation clean 0.28 / noisy 0.29 (final model refit on all 900 train rows) | same | 0 |
| KG micro-F1 val-clean 0.6803, val-noisy 0.6507, challenge-clean 0.6431 | same | 0 |

No version effects were observed: both notebooks reproduce byte-identically (modulo wall-clock timings) under the audit environment (sklearn 1.9.1, pandas 3.1.1, numpy 2.5.5).

## 4. Model-selection logic

### 4.1 Canonical — selection on validation accuracy (C-01, Major)

Cells 24–27 fit the four encounter-type models (LogisticRegression C=10, LinearSVC C=1.0, ComplementNB, MultinomialNB) on the 900-row train set, score each on the 200-row validation set, and keep the model with the **highest validation accuracy**:

- Cell 24: `MODELS["encounter_type"] = (model, acc_va)` — LogisticRegression, val 0.175.
- Cells 25–27: `if acc_va > MODELS["encounter_type"][1]: MODELS["encounter_type"] = (model, acc_va)` — LinearSVC 0.165 (no), ComplementNB 0.195 (yes), MultinomialNB 0.125 (no).
- Cell 32 then runs 5-fold StratifiedGroupKFold **only on the validation-selected ComplementNB** (CV 0.5211 ± 0.0313) and cell 36 demos it.

The validation set (n=200) is simultaneously the selection set and the headline set, and there is no separate test set. The within-train CV is honest (StratifiedGroupKFold, seed 42, TF-IDF refit per fold via `Pipeline` clone), but the *choice of which model gets CV'd* was made on validation. This is the same test-set-selection pattern as Project 69's C-01 (Major there; zero numeric effect there). Here it does have a numeric effect — see the probe below.

**Probe (independent, `phase3_probes.txt`):** 5-fold StratifiedGroupKFold CV for ALL FOUR encounter-type models under the identical protocol (TF-IDF 1–2 grams, max_features 8000, sublinear, seed 42, groups = scenario_id):

| Model | CV folds | CV mean ± std | Validation accuracy |
|---|---|---|---|
| LogisticRegression C=10 | 0.5333/0.5444/0.4833/0.4833/0.5500 | 0.5189 ± 0.0295 | 0.175 |
| **LinearSVC C=1.0** | 0.5278/0.5278/0.5000/0.5111/0.5667 | **0.5267 ± 0.0226** | 0.165 |
| ComplementNB | 0.5222/0.5167/0.5056/0.4833/0.5778 | 0.5211 ± 0.0313 | 0.195 |
| MultinomialNB | 0.4222/0.5056/0.4333/0.4167/0.4444 | 0.4444 ± 0.0320 | 0.125 |

CV-selection picks **LinearSVC (0.5267)**, not ComplementNB (0.5211). The top three CV means lie within 0.008 of each other — well inside their standard deviations (0.02–0.03) — so the selection is a rule outcome, not a demonstrated superiority; the corrected notebook prints exactly that caveat. The kept model's validation accuracy is then 0.165 rather than 0.195, and the headline CV becomes 0.5267 ± 0.0226. The learning curve (cell 32, LogisticRegression on train subsets evaluated on validation) is unaffected.

### 4.2 Duplicate — C sweep is honest; the CSV row is mixed-fit (D-01, Major)

- **C sweep (cell 30, honest):** LogisticRegression C is selected by 5-fold grouped CV on the 720-row model_train (C=10 wins, CV 0.9403). The ngram comparison at C=10 is also CV-based. No validation or test data is used for selection.
- **CV is honest (cells 28–29):** `GroupShuffleSplit` grouped by scenario_id (0 overlap — verified in Phase 2), `Pipeline` clones refit TF-IDF per fold, so the vectoriser never sees held-out text.
- **The defect is in cell 32's deliverable CSV.** The `results_summary.csv` rows mix three different fits:
  - CV columns: from the 720-row model_train fits.
  - Test accuracy: from `final_model` (720-row fit, C=10 for the tuned row; `fitted_pipelines` 720-row fits for the untuned rows).
  - Validation accuracies: from `final_full_model` — LogisticRegression C=10 **refit on all 900 train rows, including the 180 test rows** — and the *same* 0.28/0.29 pair is written into **both** the untuned LogisticRegression row and the tuned row, even though the untuned row's model is C=1.0.
  - So the untuned LogReg row reports a *tuned, 900-row-refit* model's validation accuracy, and the tuned row reports a 900-row refit's validation accuracy next to a 720-row fit's CV and test columns. Same class of defect as Project 61's P56-2 (mixed-fit deliverable row).
  - The 900-row refit itself is legitimate as a robustness arm (its test rows are train-file rows, not validation rows) — the defect is the mixing, not leakage.
- **Probe (independent, `phase3_probes.txt`):** validation accuracy of the same 720-row-fit models the CV/test columns come from:

| Model (720-row fit) | Validation clean | Validation noisy | Staged CSV said |
|---|---|---|---|
| LogReg C=1.0 (untuned) | **0.30** | 0.28 | 0.28 / 0.29 |
| LogReg C=10 (tuned, `final_model`) | **0.30** | 0.29 | 0.28 / 0.29 |
| LinearSVC C=1.0 | 0.29 | 0.28 | (blank) |
| ComplementNB alpha=0.1 | 0.23 | 0.24 | (blank) |

  The corrected CSV rows therefore change by +0.02 on validation-clean for both LogReg rows (2 records in 100); noisy is unchanged. The staged 0.28/0.29 numbers are real numbers of a real model — they are simply the wrong model's numbers for those rows.
- **LinearSVC ties the headline (D-03, Minor):** LinearSVC test accuracy is 0.9556, identical to tuned LogReg's 0.9556, but the abstract and report headline imply LogReg is uniquely best ("the best model, a TF-IDF logistic regression, reaches 0.9403 CV and 0.9556 test"). Report wording only; no code change.
- **GroupShuffleSplit is unstratified (D-04, Minor):** the split ignores `y`; the 180-row test set is skewed (42/36/30/28/24/20 across the six domains vs 30 each in a stratified split). Undisclosed in the report. The skew does not invalidate the numbers — it is a disclosed-or-not design choice — but it should be stated.
- **RandomForest kept=False is correct** (CV 0.8958 < 0.90 threshold) — verified, no issue.
- **Train accuracy 1.0** for LogReg, LinearSVC and RandomForest (gap to CV 0.068–0.104) — memorisation of the 720-row train fit, same pattern as the canonical build's train 1.0. It is the expected behaviour of TF-IDF linear models on templated synthetic text, not evidence of leakage (see §5.3).

### 4.3 Off-notebook numbers (D-02, Major) — resolved by probe, corrected in-notebook

Two numbers in the duplicate's report have no computation anywhere on disk (Phase 2 finding P2-4):

1. **"96.55% of validation tokens covered (67.7% of word types)"** (`make_report.py` line 73, literal). Independent recomputation under the duplicate's own clean-text tokenisation (`phase3_probes.txt`, and now computed in-notebook in the corrected notebook): **0.9652 of 164,040 tokens, 0.6769 of 6,381 types** — within 0.03 pp of the report's figures, so the report numbers are plausible but the exact 96.55% is not re-derivable from any code on disk.
2. **Reverse-direction check** (`reverse_check_out.txt`: ComplementNB 0.2733, LogisticRegression_C1 0.2844; train on validation, test on train-clean, "reduced feature set (4,000 features)"). Independent reproduction (`phase3_probes.txt`, `phase3_probes2.txt`, 15 recipes tried):
   - **ComplementNB 0.2733 reproduces exactly** under the most plausible recipe — cleaned text, TF-IDF max_features 4000, word 1–2 grams, sublinear, ComplementNB alpha=0.1 (the notebook's own CNB config).
   - **LogisticRegression 0.2844 does not reproduce under any of the 15 recipes tried** (cleaned/raw text × (1,1)/(1,2) grams × max_features 4000/8000 × sublinear on/off × min_df 1/2 × max_iter 500/1000 × vectoriser fit on all-validation vs validation-clean-only). The closest is **0.2867** — one record in 450 — under the same recipe that reproduces the CNB number exactly. The exact recipe that produced 0.2844 is undocumented, so that number remains **unverified, not disproved** (a one-record difference).
   - The corrected notebook now computes this check in-notebook with the documented recipe and prints 0.2867 / 0.2733.

## 5. Discrepancy investigation

**Question:** the two builds report wildly different headline numbers on what appears to be the same dataset — canonical ComplementNB encounter-type CV 0.5211 (validation 0.195) vs duplicate LogReg clinical-domain CV 0.9319 / test 0.9389 / tuned 0.9556. Is one build's number an artefact (leakage, split bug, memorisation, different task definition), or do the two builds genuinely measure different things?

### 5.1 Same dataset? — YES, byte-identical

From Phase 2 (verified from disk, md5): train `d1103feb2ca4879e03889b8ccf14ff93` (7,599,387 B), validation `a34805281b38fe7457cd3c3262b3a70e` (2,081,669 B), challenge `bc99e5b372e84aed4454006dd385f59e` (849,939 B) — identical in both folders; only file names differ. 1,200 records / 600 scenarios, same 13 columns, 0 missing cells, 0 duplicate example_ids / transcripts, 0 scenario overlap between splits. Both builds read the same three parquet files.

### 5.2 Same task / target? — NO. Same split? — NO. That is the whole discrepancy.

| | Canonical | Duplicate |
|---|---|---|
| Headlined target | **encounter_type** (9 classes) | **clinical_domain** (6 classes) |
| Headlined evaluation | cross-generator: train (900) → validation (200), a different renderer family | same-generator: grouped 720/180 split **inside train** (GroupShuffleSplit, seed 42) |
| Headlined numbers | CV 0.5211 (within-train), val 0.195 | CV 0.9319, test 0.9389, tuned test 0.9556 |

The two builds headline **different tasks evaluated on different splits**. The 0.52-vs-0.93 gap is a scope difference, not a defect.

### 5.3 Leakage checks (both builds clean)

- **No near-duplicate texts across splits:** Phase 2 verified 0 duplicate transcripts (exact and whitespace-normalised) within and across splits, 0 shared scenario_ids, 0 scenario overlap in the duplicate's grouped split replay (720/360 vs 180/90, exact).
- **TF-IDF vocabulary fit on train only:** both builds use `Pipeline` clones refit per fold / per fit; the vectoriser never sees held-out text. Verified by full code read of both notebooks.
- **No memorisation artefact:** both builds' linear models reach train accuracy 1.0 (canonical LogReg 1.0; duplicate LogReg/LinearSVC/RandomForest 1.0), but their held-out numbers are honest: canonical within-train CV 0.52, duplicate same-generator CV 0.93 — the gap to train accuracy is the normal generalisation gap on templated synthetic text, and the grouped splits prevent scenario-level leakage.
- **The cross-generator collapse is real and measured by BOTH builds:** canonical LogReg clinical_domain validation 0.265; duplicate tuned LogReg validation clean 0.28 / noisy 0.29 (900-fit) and 0.30 / 0.29 (720-fit, corrected). The 0.015 gap between the builds is explained by text cleaning (duplicate strips speaker labels; canonical uses the raw transcript) plus the refit — confirmed by Probe 4 (`phase3_probes.txt`): canonical raw-text LogReg C=10 clinical_domain scores 0.27 clean / 0.26 noisy on validation, i.e. 0.265 combined, exactly as reported. The reverse direction is also consistent: train on validation → test on train-clean gives 0.27–0.29 in both builds' checks.

### 5.4 The decisive cross-check: the gap is target difficulty, not protocol

**Probe 5 (`phase3_probes2.txt`):** canonical-protocol 5-fold StratifiedGroupKFold CV (TF-IDF 1–2 grams, max_features 8000, sublinear, seed 42) for all three canonical targets, same train data:

| Target | LogReg C=10 CV mean ± std | Duplicate's equivalent |
|---|---|---|
| encounter_type | 0.5189 ± 0.0295 | — (duplicate never CVs it) |
| difficulty_tier | 0.7022 ± 0.0327 | — |
| **clinical_domain** | **0.9300 ± 0.0325** (folds 0.9444/0.9111/0.9722/0.8778/0.9444) | **0.9319 / 0.9403** (LogReg C=1 / C=10) |

Under the **identical protocol on the identical data**, clinical_domain CV is 0.93 and encounter_type CV is 0.52. The task difficulty ordering is encounter_type (0.52) < difficulty_tier (0.70) < clinical_domain (0.93). The two builds' headline numbers therefore differ because they headline different ends of that ordering on different evaluation splits — not because either build leaks, mis-splits, or memorises.

### 5.5 Discrepancy verdict

- **Same dataset: yes (byte-identical). Same task: no. Same split: no.**
- **Neither build's numbers are an artefact.** Every headline number in both builds reproduces exactly on clean re-execution (§3), and the cross-checks in §5.3–5.4 show the two builds agree wherever they measure the same thing (clinical_domain cross-generator ≈ 0.27–0.30; clinical_domain same-generator CV ≈ 0.93–0.94; reverse-direction ≈ 0.27–0.29).
- **Which build is trustworthy, and why:** both are trustworthy **within their stated scope**. The canonical build is the honest cross-generator measurement (its headline 0.195 is the number that generalises to a new renderer family); the duplicate is the honest same-generator measurement (its headline 0.9556 is the number that holds only inside the train renderer family). The canonical's scope is the scientifically stronger one for this dataset — the dataset's own design (a validation split from a different renderer family, a challenge split of minimal pairs) exists precisely to test cross-generator generalisation — but the duplicate's numbers are not wrong, only narrower in scope.
- **Canonical recommendation (evidence-based, for the coordinator; the user ruling is still pending):** the **canonical build** (`71-tonic-clinical-conversations`) should be canonical. Reasons: (1) it measures the cross-generator task the dataset was designed for (encounter-type val 0.195, clinical_domain val 0.265 — the numbers that survive a renderer change), while the duplicate's headline (0.9556) collapses to 0.28–0.30 on the same validation set; (2) its design covers the full evaluation surface the dataset provides — encounter type, clinical domain, escalation, difficulty, KG extraction with machine-verified quotes, and the challenge minimal-pair evaluation — where the duplicate covers clinical domain + KG only; (3) after the C-01 correction in this phase, its model selection is CV-based and its headline CV (0.5267) is the CV-selected model's; (4) its Phase 2 findings are the same severity class as the duplicate's (0 Critical / 0 Major in Phase 2 for both; Phase 3 Majors: 1 canonical, 2 duplicate — both corrected here). The duplicate remains valuable as a same-generator reference and its grouped-split / C-sweep methodology is sound; its results should be cited as the same-generator arm, not discarded.

## 6. Corrected notebooks

Both corrected notebooks were built by `build_corrected.py` from the originals (asserted: only the listed cells differ; all other cell sources byte-identical), verified programmatically as **0 markdown cells, 0 comments, 0 docstrings**, outputs stripped before execution, and re-executed cleanly in fresh directories (`run_reexec_corr_canonical.py`, `run_reexec_corr_duplicate.py`), canonical first, then duplicate.

### 6.1 `71-corrected.ipynb` (canonical) — fixes C-01

**Cells changed: 23, 24, 25, 26, 27, 32** (of 37). Cell 36 needed no change — it uses the model cell 32 sets.

- Cell 23: initialise `VAL_ACC = {}` alongside `RESULTS`/`MODELS`.
- Cells 24–27: store each fitted model by name (`MODELS["LogisticRegression"]` etc.) and its validation accuracy (`VAL_ACC[...]`); delete the `if acc_va > MODELS["encounter_type"][1]` validation-based selection. Cell 27's print now lists all four validation accuracies and states selection happens by CV in cell 32.
- Cell 32: compute 5-fold StratifiedGroupKFold CV for **all four** encounter-type models (same protocol, seed 42), print every model's folds/mean/std, select the best by CV mean, attach `cv_mean`/`cv_std` to that model's `results_summary.csv` row (matched by model name, not by validation accuracy), and print the train-minus-validation gap for the CV-selected model. The learning-curve block is unchanged.

**Re-execution:** 65.4 s, 37/37 cells, exec counts 1–37, **0 errors** (`reexec_corr_canonical/phase3_reexec_log.txt`).

**Deltas (corrected vs original):**

| Item | Original | Corrected | Delta |
|---|---|---|---|
| Kept encounter-type model | ComplementNB | **LinearSVC** | selection rule changed |
| Headline CV | 0.5211 ± 0.0313 (ComplementNB) | **0.5267 ± 0.0226** (LinearSVC) | +0.0056 / −0.0087 |
| `results_summary.csv` cv columns | on ComplementNB row | on LinearSVC row | moved, all other cells byte-identical |
| Kept model's validation accuracy | 0.195 | 0.165 | −0.030 |
| Train-minus-validation gap (kept model) | 0.7939 | 0.835 | +0.0411 |
| Cell 36 demo (3 records) | v0001 CORRECT, v0009 INCORRECT, v0006 INCORRECT | identical predictions | **0** — LinearSVC and ComplementNB agree on all three demo records |
| All other numbers (all tasks, KG F1s, learning curve) | — | identical | 0 |
| All 8 figures | — | md5-identical to staged | 0 |

### 6.2 `71-alt-corrected.ipynb` (duplicate) — fixes D-01 and D-02

**Cells changed: 32 only** (of 36).

- Validation accuracies in the CSV rows now come from the **same 720-row-fit models** as the CV/test columns: untuned LogReg row from `fitted_pipelines["LogisticRegression"]`, tuned row from `final_model` (720-row fit, C=10).
- The 900-row refit's validation numbers stay as a separate printed robustness line, not in the CSV rows.
- The per-domain validation-clean accuracies are now scored with the tuned 720-row-fit model (`final_model`) instead of the 900-row refit, for one-model consistency.
- Token coverage is computed in-notebook (clean-text definition) and printed: 0.9652 of 164,040 tokens, 0.6769 of 6,381 types.
- The reverse-direction check is computed in-notebook (cleaned text, TF-IDF max_features 4000, word 1–2 grams, sublinear; train on validation, test on train-clean) and printed: LogReg C1 0.2867, ComplementNB 0.2733.
- `val_clean_accuracy` / `val_noisy_accuracy` are aliased to the tuned 720-row-fit numbers so the downstream cell 33 gap print keeps working (the first corrected build raised `NameError` in cell 33 because the original cell 32 had defined those names from the 900-row refit; this was caught on re-execution, fixed in `build_corrected.py`, and the corrected notebook was rebuilt and re-executed cleanly).

**Re-execution:** 219.3 s, 36/36 cells, exec counts 1–36, **0 errors** (`reexec_corr_duplicate/phase3_reexec_log.txt`).

**Deltas (corrected vs original):**

| Item | Original | Corrected | Delta |
|---|---|---|---|
| LogReg row validation clean | 0.28 | **0.30** | +0.02 |
| LogReg row validation noisy | 0.28 | 0.28 | 0 |
| Tuned row validation clean | 0.28 | **0.30** | +0.02 |
| Tuned row validation noisy | 0.29 | 0.29 | 0 |
| Cross-generator drop (tuned) | 0.6756 | 0.6556 | −0.02 |
| Per-domain val-clean: cardiovascular_symptom | 0.25 | 0.3125 | +0.0625 |
| Per-domain val-clean: chronic_care_coordination | 0.0588 | 0.1176 | +0.0588 |
| Per-domain val-clean: medication_management | 0.1765 | 0.1176 | −0.0588 |
| Per-domain val-clean: post_discharge_checkin | 0.5294 | 0.4706 | −0.0588 |
| Per-domain val-clean: respiratory_followup | 0.4118 | 0.5294 | +0.1176 |
| Per-domain val-clean: cardiometabolic_followup | 0.25 | 0.25 | 0 |
| Cell 33 validation clean-vs-noisy gap | −0.01 | +0.01 | +0.02 |
| Token coverage (new, in-notebook) | report literal 96.55% / 67.7% | **0.9652 / 0.6769** computed | report figures within 0.03 pp, not exact |
| Reverse check (new, in-notebook) | staged file 0.2844 / 0.2733 | **0.2867 / 0.2733** computed | LogReg +0.0023 (1 record in 450); CNB exact |
| All CV folds, test accuracies, KG F1s | — | identical | 0 |
| All 10 figures | — | md5-identical to staged | 0 |

## 7. Originals unchanged

Post-run md5 re-snapshot (`post_run_md5_canonical.txt`, `post_run_md5_duplicate.txt`, 9 Dec 2026) compared hash-by-hash against the pre-run snapshots:

- **Canonical: 41/41 files hash-identical — originals unchanged.**
- **Duplicate: 28/28 files hash-identical — originals unchanged.**

(The raw `diff` of the two snapshot files shows only a path-format difference — absolute paths in the pre-run files vs `./`-relative paths in the post-run files; every md5 value matches.)

## 8. Issue register

### Canonical build

| ID | Severity | Issue | Status |
|---|---|---|---|
| C-01 | **Major** | Best encounter-type model selected on validation accuracy (cells 24–27, 32, 36); validation is simultaneously the selection set and the headline set. CV-selection changes the kept model ComplementNB → LinearSVC (CV 0.5211 → 0.5267). | **Corrected** in `71-corrected.ipynb` (cells 23–27, 32), re-executed cleanly, deltas in §6.1. |
| C-02 | Minor | Stored inline PNGs are injected post-hoc by `inject_figures.py`, not execution outputs (Agg backend stores none). | Noted; no code change — reproduction judged on stdout + saved files. |
| C-03 | Minor | Cell 32 learning curve evaluates train subsets on validation — the same held-out set formerly used for selection (compounds C-01). | Moot after the C-01 correction (selection is now CV-based); learning curve unchanged. |
| C-04 | Info | Report claims "(1) the first classical-ML approach on this dataset" while the duplicate build (earlier the same day, 6 Dec 2026) is also classical ML on the same dataset. At most one "first" can hold. | Report wording — Phase 12. |
| C-05 | Info | Vendor-cookbook prior-work claim (notebook `fabricate_transcripts_fireworks_sft.ipynb`, Qwen3-4B fine-tune, lenient F1 0.818) is quoted, not reproduced; two web searches found no hit for that filename, and the only Tonic cookbook surfaced is the clinical-notes one — which supports the duplicate's contrary claim. **Unverified-not-disproved**; do not assert the canonical is wrong. | Needs a live-browser GitHub check (Phase 4). |
| C-06 | Info | Cell 35 counterfactual "name-level flip detected 0 of 0" — vacuous denominator (no name-level flips exist under the attribute-level definition); honestly disclosed in the report. | No change. |

### Duplicate build

| ID | Severity | Issue | Status |
|---|---|---|---|
| D-01 | **Major** | `results_summary.csv` rows mix three fits: CV from 720-row fits, test from 720-row fits, validation from the 900-row refit — and both LogReg rows carry the tuned 900-fit model's 0.28/0.29. | **Corrected** in `71-alt-corrected.ipynb` (cell 32), re-executed cleanly, deltas in §6.2. |
| D-02 | **Major** | Two report numbers have no computation anywhere on disk: "96.55% of validation tokens covered (67.7% of word types)" (literal in `make_report.py`) and the reverse-check values 0.2733/0.2844 (`reverse_check_out.txt`). | **Corrected** in-notebook (cell 32): coverage 0.9652/0.6769 computed; reverse check 0.2867/0.2733 computed. CNB reproduces exactly; LogReg staged value 0.2844 is off by 1 record under every recipe tried (15) — report should use 0.2867 or document the recipe (Phase 12). |
| D-03 | Minor | LinearSVC ties tuned LogReg test accuracy (0.9556) but the abstract/report headline implies LogReg is uniquely best. | Report wording — Phase 12. |
| D-04 | Minor | `GroupShuffleSplit` is unstratified (ignores `y`); test split skewed 42/36/30/28/24/20 across domains. Undisclosed in the report. | Report wording — Phase 12. |
| D-05 | Info | Train accuracy 1.0 for LogReg/LinearSVC/RandomForest (memorisation gap to CV 0.068–0.104) — expected on templated synthetic text; grouped split rules out scenario leakage. | No change. |
| D-06 | Info | RandomForest kept=False (CV 0.8958 < 0.90) — verified correct. | No change. |

### Shared

| ID | Severity | Issue | Status |
|---|---|---|---|
| S-01 | Info | TF-IDF vocabulary fit on train only in both builds (Pipeline clones refit per fold/fit) — no leakage. Verified by full code read + grouped-split replay in Phase 2. | No change. |

**Tallies:** Canonical — 0 Critical / 1 Major / 2 Minor / 3 Info. Duplicate — 0 Critical / 2 Major / 2 Minor / 2 Info. Shared — 0 Critical / 0 Major / 0 Minor / 1 Info.

## 9. Verdicts

- **Canonical build — NEEDS CORRECTION.** One Major (C-01, test-set model selection). The correction is built, re-executed cleanly (65.4 s, 37/37, 0 errors), and its deltas are small and fully recorded (§6.1): kept model ComplementNB → LinearSVC, headline CV 0.5211 → 0.5267, kept-model validation accuracy 0.195 → 0.165, demo predictions unchanged. All other headline numbers reproduce exactly. After the correction, the build is clean on code; the remaining items are report wording (C-04) and a live-browser check (C-05).
- **Duplicate build — NEEDS CORRECTION.** Two Majors (D-01 mixed-fit CSV rows; D-02 off-notebook numbers). Both are corrected in `71-alt-corrected.ipynb`, re-executed cleanly (219.3 s, 36/36, 0 errors), deltas fully recorded (§6.2): CSV validation-clean 0.28 → 0.30 on both LogReg rows, per-domain shifts up to 0.1176, token coverage and reverse check now computed in-notebook. All CV/test/KG numbers reproduce exactly. After the correction, the build is clean on code; the remaining items are report wording (D-03, D-04) and the one-record reverse-check LogReg value (D-02, Phase 12).

## Closing note

Phase 3 is complete for both builds. Both original notebooks re-execute cleanly with zero errors and reproduce every headline number exactly (canonical 37/37 cells stdout-identical; duplicate 32/36, the 4 diffs being wall-clock timings only; both CSVs byte-identical; all 18 figures md5-identical). The headline discrepancy (0.52 vs 0.93) is resolved: same dataset, different tasks on different splits, with a decisive cross-check (canonical-protocol clinical-domain CV 0.9300 vs encounter-type CV 0.5189) proving the gap is target difficulty, not leakage or a split bug. Both builds needed correction — one Major in the canonical, two in the duplicate — and both corrected notebooks are built, format-verified (0 markdown, 0 comments, 0 docstrings), re-executed cleanly, and their deltas recorded cell by cell. Originals are verified unchanged (41/41 and 28/28 md5). Nothing remains outstanding for Phase 3; the open items for later phases are report wording (C-04, D-03, D-04, D-02's 0.2844), the vendor-cookbook live check (C-05, Phase 4), and the user's pending canonical ruling — for which §5.5 gives the evidence-based recommendation (canonical build).
