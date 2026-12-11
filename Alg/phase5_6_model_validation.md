# Phases 5 + 6 — Model & Technology Audit and Training & Validation Verification — Project 71: TonicAI Synthetic Clinical Conversations (BOTH builds)

- **Project:** 71-tonic-clinical-conversations (canonical) + 71-tonicai-clinical-conversations (duplicate, same-generator arm)
- **Auditor:** Phases 5+6 worker (subagent), 9 Dec 2026
- **Inputs read:** `audit_logs/audit_log_71.md`, `working/71/phase2_dataset_audit.md`, `working/71/phase3_code_audit.md`, `working/71/71-corrected.ipynb` and `working/71/71-alt-corrected.ipynb` (corrected notebooks), `working/71/reexec_corr_canonical/results_summary.csv` and `working/71/reexec_corr_duplicate/results_summary.csv` + `extraction_results.csv` (the Phase 3 corrected runs), the executed corrected notebooks, and the staged `report.md` files (used only as comparison targets, never as the source of a claimed number)
- **Environment:** `~/workspace/venv_nb/bin/python` — Python 3.12.3, NumPy 2.5.5, pandas 3.1.1, scikit-learn 1.9.1 (same environment as the Phase 3 re-execution). Hardware: shared vCPUs, no GPU.
- **Method:** neither full notebook was re-executed (Phase 3 already did that twice per build). Instead: (A) a light-retraining script (`phase5_6_refit.py`, 564.3 s) replayed the splits from the Parquet files and independently refit **every model in both builds** — canonical: 4 encounter-type models + domain / escalation / difficulty LogReg arms + the C1/min_df3 regularisation-fix arm; duplicate: all 5 `results_summary.csv` rows + the C sweep + the ngram comparison — plus 5-fold CV for the canonical encounter models at 3 fold-seeds, out-of-fold predictions for paired bootstrap, duplicate seed sensitivity (split seeds 7/123, CV-fold seeds 7/123), a stratified grouped-split arm for the duplicate, the reverse-direction check, token coverage, and a fresh independent re-implementation of **both** KG extractors; (B) a small patch script (`phase5_6_patch.py`, 40.6 s) fixed the token-coverage tokenisation to the duplicate's own clean-text whitespace definition, and measured majority baselines, canonical per-class encounter metrics, duplicate balanced accuracy, and the stratified arm. No project file was written and no original was modified.
- **Headline under audit (corrected runs):** canonical — kept model **LinearSVC**, encounter-type CV **0.5267 ± 0.0226**, kept-model validation accuracy **0.165** (original kept ComplementNB: CV 0.5211 ± 0.0313, val 0.1950); KG F1s 0.6915 / 0.6643 / 0.6573. Duplicate — tuned LogReg C=10, CV **0.9403 ± 0.0113**, test **0.9556**, macro-F1 0.9561; validation-clean (720-fit) **0.30**; KG micro-F1s 0.6803 / 0.6507 / 0.6431. 90% NOT reached cross-generator (canonical); reached only same-generator (duplicate).

## 0. What this phase verified, in one paragraph

The corrected runs are arithmetically honest and independently reproducible to the last printed digit: refits of every model in both builds reproduce the corrected runs **exactly at 4 dp** (every refit-vs-CSV delta is 0, not merely < 0.0001), the CV folds reproduce exactly, both KG extractors reproduce exactly (every TP/FP/FN and every F1), both demos reproduce exactly, and the decisive target-difficulty cross-check reproduces exactly (clinical_domain CV 0.9300, difficulty_tier 0.7022, encounter_type 0.5189). But **neither headline ranking survives a statistical test**. Canonical: LinearSVC beats ComplementNB on CV by **0.0056** with a paired-bootstrap 95% CI on out-of-fold accuracy of **[−0.0133, +0.0244]** (30.5% of resamples ≤ 0), and the winner **flips by fold seed** — LogisticRegression wins the CV at seeds 7 (0.5356) and 123 (0.5411) while LinearSVC wins only at seed 42. The ComplementNB → LinearSVC change is therefore a **rule outcome, not a demonstrated superiority** — and the two selection criteria in the build actually disagree, since ComplementNB is better than LinearSVC on the held-out validation set (0.195 vs 0.165) and on validation macro-F1 (0.1889 vs 0.1632). Duplicate: tuned LogReg and LinearSVC tie on test accuracy at **0.9556 exactly** (paired-bootstrap difference 0.0, 95% CI [−0.0222, +0.0222]; the two models disagree on only 4 of 180 test rows and split them 2–2; macro-F1 difference −0.0001, CI [−0.0247, +0.0232]). The tie is real and exact, not a rounding artefact — D-03 is confirmed and quantified, and the only arm that breaks it (a like-for-like stratified grouped split, tuned 0.9556 vs LinearSVC 0.9444) is a single fold-0 arm, not a decisive test. The duplicate's unstratified split (D-04) costs ~0 on the tuned headline (stratified arm: 0.9556, identical) but 0.011 on LinearSVC. The 90% gate is scope-conditional: reached same-generator, not reached cross-generator.

---

# PHASE 5 — Model & Technology Audit

## 5.1 Is LinearSVC justified as the canonical kept model? — the kept-model decision

**Verdict: LinearSVC is the correct kept model under the corrected selection rule (best by CV mean over all four models) — but the win is not statistically established, it is seed-fragile, and the paper must qualify it. ComplementNB must be reported beside it as a co-equal alternate, because the two selection criteria disagree.**

Evidence (corrected run + this phase's refits, encounter_type, train n = 900, validation n = 200):

| Model | CV mean ± std (pop) | CV folds (seed 42) | Val acc | Val macro-F1 | Chall acc |
|---|---|---|---|---|---|
| **LinearSVC C=1.0 — KEPT (CV rule)** | **0.5267 ± 0.0226** | 0.5278 / 0.5278 / 0.5000 / 0.5111 / 0.5667 | 0.165 | 0.1632 | 0.12 |
| ComplementNB (original kept) | 0.5211 ± 0.0313 | 0.5222 / 0.5167 / 0.5056 / 0.4833 / 0.5778 | **0.195** | **0.1889** | **0.16** |
| LogisticRegression C=10 | 0.5189 ± 0.0295 | 0.5333 / 0.5444 / 0.4833 / 0.4833 / 0.5500 | 0.175 | 0.1703 | 0.16 |
| MultinomialNB | 0.4444 ± 0.0320 | 0.4222 / 0.5056 / 0.4333 / 0.4167 / 0.4444 | 0.125 | 0.0815 | 0.14 |

1. **The CV gap is inside the noise.** Paired bootstrap on out-of-fold predictions (§5.5): LinearSVC − ComplementNB = +0.0056, 95% CI [−0.0133, +0.0244], 30.5% of resamples ≤ 0. LogisticRegression − LinearSVC = −0.0078, CI [−0.0222, +0.0067], 88.0% ≤ 0 — LogisticRegression is not significantly worse than the kept model either. Only MultinomialNB is significantly below LinearSVC (+0.0822, CI [0.0522, +0.1122], 0% ≤ 0).
2. **The winner flips by fold seed (§5.7).** CV means at fold-seeds 42 / 7 / 123: LinearSVC 0.5267 / 0.5333 / 0.5344; ComplementNB 0.5211 / 0.5111 / 0.5200; LogisticRegression 0.5189 / **0.5356** / **0.5411**. At seeds 7 and 123 LogisticRegression — third at seed 42 — wins outright. The seed-42 ranking that selects LinearSVC is one draw from a fold assignment whose own spread (CV stds 0.05–0.07 at seeds 7/123, vs 0.02–0.03 at seed 42) dwarfs the 0.0056–0.0078 gaps between the top three.
3. **The two selection criteria disagree.** The corrected rule selects by CV mean (LinearSVC). The held-out validation set — the set the original build selected on — selects ComplementNB (0.195 vs 0.165, +0.030, i.e. 6 records in 200; macro-F1 0.1889 vs 0.1632). The paired bootstrap on validation gives LinearSVC − ComplementNB = −0.030, CI [−0.07, +0.01], 94.2% ≤ 0: on validation, ComplementNB is better by a margin that is itself only just inside significance. Neither criterion can claim the other is wrong; they measure different things (within-train CV vs cross-generator validation), and the honest paper reports both numbers with both rankings.
4. **The correction itself is verified, not just the rule.** The corrected notebook's cell-32 prints exactly this caveat ("top three CV means are within 0.008 of each other, so the selection is a rule outcome, not a demonstrated superiority"), and this phase's independent CV reproduces its folds, means and stds exactly (§5.3). The C-01 fix is real and correctly implemented; what it does not do — and cannot do at n = 900 with 5 folds — is establish that LinearSVC is the better model.

**Required wording (Phase 12):** headline the canonical encounter-type model as "LinearSVC, CV 0.5267 ± 0.0226 (validation 0.165) — selected by CV mean; ComplementNB (CV 0.5211, validation 0.195) and LogisticRegression (CV 0.5189) are statistically indistinguishable from it, the ranking flips with the CV fold seed, and ComplementNB is better on the held-out validation set." Do not present LinearSVC as demonstrated-best, and do not drop ComplementNB from the comparison table. **The canonical kept-model decision is SETTLED by this section: LinearSVC stays the kept model under the CV rule, qualified as a rule outcome.**

## 5.2 Model comparison tables

### 5.2a Canonical build — encounter_type (headline task) + the other arms

CV is the corrected notebook's 5-fold StratifiedGroupKFold on train only (seed 42); train/val/challenge are this phase's independent refits, delta 0 vs the corrected run (§5.3). Ranks are by the corrected selection metric (CV mean).

| Model | Reason for selection | Performance | Limitations | Final decision |
|---|---|---|---|---|
| **LinearSVC C=1.0 — KEPT (encounter_type)** | Best CV mean (0.5267) under the corrected rule | **CV 0.5267 ± 0.0226; val 0.165 / macro-F1 0.1632; chall 0.12**; bootstrap OOF CI vs CNB [−0.0133, +0.0244] | Win over CNB/LogReg not significant (M1); winner flips by fold seed (§5.7); val accuracy is the *lowest* of the top three; per-class val F1 is 0.0 on routine_followup (m2); train acc 1.0 | **KEEP as the reported model, qualified as "best by the pre-stated CV rule among statistically tied models".** State the CNB/LogReg tie and the validation disagreement beside it. |
| ComplementNB (original kept) | Best validation accuracy (0.195) and best validation macro-F1 (0.1889) | CV 0.5211 ± 0.0313; **val 0.195 / macro-F1 0.1889; chall 0.16** | CV 0.0056 below LinearSVC (not significant either way); train acc 0.9889 | **KEEP as co-equal alternate, not dropped.** The paper must present it as tied-first on CV and first on validation, not as runner-up. |
| LogisticRegression C=10 | Canonical linear baseline; the other-tasks workhorse | CV 0.5189 ± 0.0295; val 0.175 / macro-F1 0.1703; chall 0.16 | Wins the CV at fold-seeds 7 and 123 — the seed-42 third place is a fold draw; val between SVC and CNB | **KEEP as co-equal alternate.** Retain for the domain/escalation/difficulty arms, where it is the only model tried. |
| MultinomialNB | The second NB baseline | CV 0.4444 ± 0.0320; val 0.125 / macro-F1 0.0815; chall 0.14 | Significantly below LinearSVC (bootstrap CI excludes 0); worst on every split | **DROP as a headline candidate.** Retain in the comparison table as the floor. |
| LogisticRegression C=10 — clinical_domain | Only model tried for this task in the canonical build | Train 1.0; **val 0.265 / macro-F1 0.246**; chall 0.16; CV 0.9300 ± 0.0325 (this phase, §5.6) | Val majority baseline is 0.17, so the margin is +0.095; cross-generator collapse vs CV is the dataset's central result, not a model defect | **KEEP.** The canonical cross-generator domain number (0.265). |
| LogisticRegression C=10, class_weight=balanced — escalation | Only model tried for this task | Train 1.0; **val 0.88 (P 1.00 / R 0.25 / F1 0.40)**; chall 0.80; val macro-F1 0.6667 | Only **+0.04 above the 0.84 validation majority baseline**; recall 0.25 (8/32 positives found) — the 0.88 is nearly a majority vote (i1) | **KEEP with the caveat attached.** Never quote 0.88 without the 0.84 baseline and the 0.25 recall. |
| LogisticRegression C=10 — difficulty_tier | Only model tried for this task | Train 1.0; **val 0.42 / macro-F1 0.337**; chall 0.55; CV 0.7022 ± 0.0327 (this phase, §5.6) | **Val 0.42 is BELOW the validation majority baseline (0.45, moderate)** — the model adds nothing cross-generator on this task (m1); chall 0.55 beats its 0.40 majority | **KEEP as the reported arm, with the below-majority validation result stated.** It is a negative result, not a win. |
| LogisticRegression C=1, min_df3, max_features 5000 (regularisation fix, cell 33) | Tests whether stronger regularisation fixes the cross-generator collapse | Encounter train 0.9944 / **val 0.165** / chall 0.11; domain train 1.0 / **val 0.27** / chall 0.16 | No improvement anywhere (encounter val identical to kept SVC's 0.165; domain +0.005) | **DROP as an improvement.** Retain as ablation evidence that regularisation does not fix the collapse. |

**Per-class encounter performance on validation (this phase's refit; n = 200, 22–24 per class):**

| Class (support) | LinearSVC P / R / F1 | ComplementNB P / R / F1 | LogReg P / R / F1 |
|---|---|---|---|
| escalation (22) | 0.54 / 0.32 / **0.40** | 0.35 / 0.36 / **0.36** | 0.50 / 0.18 / **0.27** |
| followup_scheduling (22) | 0.05 / 0.05 / **0.05** | 0.23 / 0.14 / **0.17** | 0.07 / 0.09 / **0.08** |
| medication_adherence (22) | 0.07 / 0.09 / **0.08** | 0.04 / 0.05 / **0.04** | 0.13 / 0.23 / **0.17** |
| medication_question_or_refill (22) | 0.18 / 0.27 / **0.22** | 0.28 / 0.36 / **0.31** | 0.18 / 0.27 / **0.21** |
| medication_reconciliation (22) | 0.22 / 0.09 / **0.13** | 0.40 / 0.09 / **0.15** | 0.25 / 0.09 / **0.13** |
| post_discharge_checkin (22) | 0.13 / 0.23 / **0.16** | 0.12 / 0.14 / **0.13** | 0.12 / 0.18 / **0.15** |
| results_review (22) | 0.32 / 0.27 / **0.29** | 0.38 / 0.27 / **0.32** | 0.38 / 0.36 / **0.37** |
| routine_followup (22) | 0.00 / 0.00 / **0.00** | 0.00 / 0.00 / **0.00** | 0.00 / 0.00 / **0.00** |
| symptom_report (24) | 0.12 / 0.17 / **0.14** | 0.17 / 0.33 / **0.23** | 0.14 / 0.17 / **0.15** |
| Macro avg | 0.18 / 0.17 / **0.16** | 0.22 / 0.19 / **0.19** | 0.20 / 0.18 / **0.17** |

No model predicts routine_followup correctly even once on validation (recall 0.0 for all three), and the kept LinearSVC's best class F1 is 0.40 (escalation). The encounter-type task cross-generator is close to chance in per-class terms: the kept model's validation macro-F1 (0.1632) is only just above the 1/9 ≈ 0.111 chance level for a balanced 9-class problem, and its accuracy (0.165) is only 0.045 above the 0.12 majority baseline. This is the honest scale of the canonical headline, and it is why the CV-vs-validation gap (§6.2 check 4) matters more than the ranking among the three tied models.

### 5.2b Duplicate build — clinical_domain (headline task)

CV is 5-fold StratifiedGroupKFold on the 720-row model_train (seed 42); test is the 180-row grouped held-out set; validation accuracies are the corrected 720-fit values. All numbers are this phase's independent refits, delta 0 vs the corrected run (§5.3).

| Model | Reason for selection | Performance | Limitations | Final decision |
|---|---|---|---|---|
| **LogisticRegression tuned C=10 — KEPT (headline)** | Best CV mean (0.9403) in the C sweep; best test accuracy (tied) | **CV 0.9403 ± 0.0113; test 0.9556 / macro-F1 0.9561**; val-clean 0.30 / val-noisy 0.29 (720-fit); balanced test accuracy 0.9616 | Test accuracy **ties LinearSVC exactly** (M2); tuning gain over C=1 is +0.0167 on test and barely significant (m3); cross-generator val 0.30 — the 0.9556 does not survive a renderer change | **KEEP as the reported headline model, qualified as "tied-first with LinearSVC on test".** State the tie beside the headline. |
| LinearSVC C=1.0 | Canonical linear baseline | CV 0.9306 ± 0.0181; **test 0.9556 / macro-F1 0.9562**; val-clean 0.29 / val-noisy 0.28 | CV 0.0097 below tuned LogReg (within stds); never tuned (M3); loses the tie-break only in the single stratified arm (0.9444 vs 0.9556) | **KEEP as co-equal alternate, not dropped.** The paper must present it as tied-first, not as runner-up. |
| LogisticRegression C=1.0 (untuned) | The pre-tuning baseline | CV 0.9319 ± 0.0142; test 0.9389 / macro-F1 0.9402; val-clean 0.30 / val-noisy 0.28 | 3 test rows below the tuned model; C-sweep gain is small | **KEEP as the baseline.** The tuning comparison (C=1 → C=10) is the evidence that tuning buys +0.0084 CV / +0.0167 test. |
| ComplementNB alpha=0.1 | The NB baseline | CV 0.9167 ± 0.0181; test 0.9278 / macro-F1 0.9234; val-clean 0.23 / val-noisy 0.24 | Clearly below the top two on CV and test; val-clean 0.23 is the worst of the linear models | **DROP as a headline candidate.** Retain in the comparison table. |
| RandomForest (100 trees) | The only non-linear model; kept=False is correct | CV 0.8958 ± 0.0260; test 0.8722 / macro-F1 0.8717; val-clean 0.26 / val-noisy 0.26 (this phase) | Below the 0.90 kept threshold on CV; worst test accuracy by 0.056; train acc 1.0 (gap to CV 0.1042) | **DROP.** The kept=False verdict (D-06) is verified correct. |

**Per-class test performance, tuned LogReg (this phase's refit; matches the corrected notebook's cell-31 report exactly):** cardiometabolic_followup P 1.0000 / R 0.9286 / F1 0.9630 (28); cardiovascular_symptom 0.9375 / 1.0000 / 0.9677 (30); chronic_care_coordination 0.9091 / 1.0000 / 0.9524 (20); medication_management 0.9524 / 0.9524 / 0.9524 (42); post_discharge_checkin 1.0000 / 0.8889 / 0.9412 (36); respiratory_followup 0.9231 / 1.0000 / 0.9600 (24); macro avg 0.9537 / 0.9616 / 0.9561. Per-class test accuracy (recall) runs 0.8889–1.0000 — the test set is uniformly easy for the tuned model, which is why the unstratified split's skew (§5.6) costs it almost nothing: the class the split over-represents (medication_management, 42) is not the easiest (0.9524) and the class it under-represents (chronic_care_coordination, 20) is among the easiest (1.0000).

## 5.3 Independent refit of every model (script A)

Cleaning and splits were replayed from the Parquet files (train 900 / validation 200 / challenge 100; 0 missing cells; 0 scenario overlap in every pair — §6.2 check 2). **Every model reproduces the Phase 3 corrected run exactly at 4 dp** — every refit-vs-CSV delta is 0 (not merely rounding-level):

| Build / model | Corrected run | Refit (unrounded) | Delta |
|---|---|---|---|
| Canonical LogReg encounter val / chall | 0.175 / 0.16 | 0.175 / 0.16 | 0 |
| Canonical LinearSVC encounter val / chall | 0.165 / 0.12 | 0.165 / 0.12 | 0 |
| Canonical ComplementNB encounter val / chall | 0.195 / 0.16 | 0.195 / 0.16 | 0 |
| Canonical MultinomialNB encounter val / chall | 0.125 / 0.14 | 0.125 / 0.14 | 0 |
| Canonical LogReg domain val / chall | 0.265 / 0.16 | 0.265 / 0.16 | 0 |
| Canonical LogReg escalation val / chall | 0.88 / 0.8 | 0.88 / 0.8 | 0 |
| Canonical LogReg difficulty val / chall | 0.42 / 0.55 | 0.42 / 0.55 | 0 |
| Canonical fix C1/min_df3 encounter val / domain val | 0.165 / 0.27 | 0.165 / 0.27 | 0 |
| Canonical CV means (4 encounter models) | 0.5189 / 0.5267 / 0.5211 / 0.4444 | same folds, same means | 0 |
| Duplicate LogReg C1 CV / test / val-clean | 0.9319 / 0.9389 / 0.30 | same | 0 |
| Duplicate LinearSVC CV / test | 0.9306 / 0.9556 | same | 0 |
| Duplicate ComplementNB CV / test | 0.9167 / 0.9278 | same | 0 |
| Duplicate RandomForest CV / test | 0.8958 / 0.8722 | same | 0 |
| Duplicate tuned C10 CV / test / macro-F1 | 0.9403 / 0.9556 / 0.9561 | same | 0 |
| Duplicate C sweep (0.1/0.5/1/5/10) | 0.7736 / 0.9222 / 0.9319 / 0.9361 / 0.9403 | same | 0 |
| Duplicate ngram (1,1)/(1,2) at C=10 | 0.9292 / 0.9403 | same | 0 |
| Duplicate 900-row refit val clean/noisy | 0.28 / 0.29 | same | 0 |
| KG canonical F1s (val-clean/noisy, chall-clean) | 0.6915 / 0.6643 / 0.6573 | same TP/FP/FN (§5.4) | 0 |
| KG duplicate micro-F1s | 0.6803 / 0.6507 / 0.6431 | same TP/FP/FN (§5.4) | 0 |

Train accuracies reproduce exactly too (canonical LogReg/SVC 1.0, CNB 0.9889, MNB 0.9633; duplicate LogReg/SVC/RF 1.0, CNB 0.9972). The corrected `results_summary.csv` files are therefore exact transcriptions of the corrected runs, and the corrected runs are exact reproductions of the models as specified. No refit in this phase disagreed with a corrected-run number by any amount.

## 5.4 Baselines — are the majority baselines fair? Is the KG comparison fair?

**Majority baselines (this phase, computed from the splits):** canonical encounter validation majority is symptom_report at **0.12** (24/200) — the kept LinearSVC's 0.165 beats it by only 0.045, ComplementNB's 0.195 by 0.075; challenge majority is also 0.12. Canonical domain validation majority is respiratory_followup at **0.17** — LogReg's 0.265 beats it by 0.095. Canonical difficulty validation majority is moderate at **0.45** — LogReg's 0.42 is **below** it (m1). Canonical escalation validation majority is 0.84 (no-escalation) — the model's 0.88 beats it by 0.04 with precision 1.00 / recall 0.25 / F1 0.40 (i1). Duplicate test majority is medication_management at **0.2333** (42/180) — the tuned model's 0.9556 beats it by 0.7223; its balanced test accuracy is **0.9616**, slightly above the plain accuracy, so the unstratified skew flatters nothing (the skew costs the headline ~0, §5.6). The test-set baseline is the one that belongs beside a test-set accuracy; the report's canonical numbers have no test-set baseline stated beside them, because the canonical build has no test set — its "test" is the validation split, and its baselines above are validation-split baselines.

**KG comparison: not fair head-to-head, and both builds' numbers are right under their own definitions.** This phase re-implemented both extractors independently from the Parquet files and reproduced every TP/FP/FN exactly (canonical val-clean 492/203/236, val-noisy 462/201/266, challenge-clean 210/103/116; duplicate val-clean 450/214/209, val-noisy 420/212/239, challenge-clean 200/102/120 — including every per-type cell, e.g. canonical medications val-clean 254/2/42, duplicate medications 254/1/42). The F1s follow arithmetically from those counts: recomputing F1 = 2PR/(P+R) from the saved duplicate `extraction_results.csv` TP/FP/FN gives a maximum absolute delta of **0.0000** across all 15 rows. The canonical extractor (name-only substring match; gold = ALL names in target) counts negated/suspected/family-attributed mentions as true positives; the duplicate's (substring + negation/family guards; gold = PRESENT facts only) excludes them. The 0.0112 val-clean F1 gap (0.6915 vs 0.6803) is a definition gap, not a quality gap — any comparison must name the definition (i2). The per-type spread inside each extractor is the informative part: canonical val-clean medications F1 0.9203 vs symptoms 0.4040; duplicate medications 0.9220 vs symptoms 0.3812. Both extractors are medication-strong and symptom-weak, and the symptom weakness is where the vocabulary-shift recall cap bites (45.3% of validation condition facts and 57.7% of validation symptom facts use names absent from the train vocabulary — Phase 2, P2-9).

## 5.5 Is the kept-model win real? (paired bootstrap)

Per-row predictions from this phase's refits; percentile bootstrap, 10,000 resamples (macro-F1: 2,000 resamples), seed 42, resampling rows paired (the same resample index is applied to both models, so the difference CIs are paired).

| Quantity | Point estimate | 95% CI | Reading |
|---|---|---|---|
| Canonical OOF acc, LinearSVC | 0.5267 (n=900) | — | OOF = cross_val_predict, seed-42 folds |
| Canonical OOF acc, ComplementNB | 0.5211 | — | — |
| **LinearSVC − ComplementNB, OOF acc** | **+0.0056** | **[−0.0133, +0.0244]** | **30.5% of resamples ≤ 0 — not significant** |
| LogReg − LinearSVC, OOF acc | −0.0078 | [−0.0222, +0.0067] | 88.0% ≤ 0 — LogReg not significantly worse |
| LinearSVC − MultinomialNB, OOF acc | +0.0822 | [+0.0522, +0.1122] | 0% ≤ 0 — **significant**; MNB is genuinely worse |
| LinearSVC − ComplementNB, validation acc (n=200) | −0.030 | [−0.07, +0.01] | 94.2% ≤ 0 — on validation, CNB is better, borderline-significant |
| LogReg − LinearSVC, validation acc | +0.010 | [−0.025, +0.045] | 34.9% ≤ 0 — not significant |
| Duplicate test acc, tuned LogReg | 0.9556 (n=180) | — | 172/180 correct |
| Duplicate test acc, LinearSVC | 0.9556 | — | 172/180 correct |
| **Tuned LogReg − LinearSVC, test acc** | **0.0** | **[−0.0222, +0.0222]** | **60.7% ≤ 0 — an exact tie** |
| Tuned LogReg − LinearSVC, test macro-F1 | −0.0001 | [−0.0247, +0.0232] | 48.7% ≤ 0 — tie on macro-F1 too |
| Tuned LogReg − LogReg C1, test acc | +0.0167 | [0.0000, +0.0389] | 4.9% ≤ 0 — borderline; the lower bound is 0.0000 at 4 dp |
| LinearSVC − LogReg C1, test acc | +0.0167 | [−0.0056, +0.0444] | 12.2% ≤ 0 — not significant |
| Duplicate CV, tuned − LinearSVC | +0.0097 | — | Within both models' CV stds (0.0113 / 0.0181) |

**Reading:** neither headline ranking is real in the statistical sense. The canonical kept-model gap (+0.0056) is a third of its CI half-width; the duplicate headline gap is literally zero — the two models make the same number of errors (8 each) and disagree on only 4 of 180 test rows, splitting them 2–2. The CV evidence does not rescue either ranking: the canonical top-three CV means span 0.0078 against stds of 0.02–0.03, and the duplicate's tuned-vs-SVC CV gap (0.0097) is smaller than either model's CV std. What the CIs *do* establish firmly is the absolute level: the canonical encounter task cross-generator is 0.165–0.195 on validation (macro-F1 0.16–0.19), far below any 0.90 bar, and the duplicate's same-generator 0.9556 collapses to 0.28–0.30 on the same validation set. The negative cross-generator result is robust; the rankings are not.

## 5.6 Ablations and sensitivity (new measurements in this phase)

**The 0.52-vs-0.93 gap is target difficulty — reproduced exactly.** Canonical-protocol 5-fold StratifiedGroupKFold CV (TF-IDF 1–2 grams, max_features 8000, sublinear, seed 42) for all three canonical targets on the identical train data, LogReg C=10: clinical_domain **0.9300 ± 0.0325** (folds 0.9444/0.9111/0.9722/0.8778/0.9444), difficulty_tier **0.7022 ± 0.0327** (0.7111/0.6889/0.6500/0.7500/0.7111), encounter_type 0.5189 ± 0.0295. This phase's refit reproduces Phase 3's probe-5 numbers exactly, fold for fold. The ordering encounter_type (0.52) < difficulty_tier (0.70) < clinical_domain (0.93) is a property of the targets, not of the builds.

**The duplicate's unstratified split (D-04) — quantified.** The seed-42 test set is skewed 42/36/30/28/24/20 across the six domains vs 30 each in a stratified split (max deviation +12/−10). What it costs, measured three ways: (1) a like-for-like stratified grouped arm (StratifiedGroupKFold 5-fold, fold 0 as test: 720 train / 180 test, 0 scenario overlap, test classes 28/30/30/32/30/30) gives tuned LogReg test **0.9556 — identical** to the unstratified headline, macro-F1 0.9547 vs 0.9561; LinearSVC 0.9444 (vs 0.9556, −0.0111); LogReg C1 0.9500 (vs 0.9389, +0.0111). So the skew costs the tuned headline ~0 and costs LinearSVC 0.011 — it does not inflate the headline, and under stratification the tie breaks *for* the tuned model. (2) Balanced test accuracy of the tuned model on the seed-42 test set is 0.9616, *above* the plain 0.9556 — the skew does not flatter the headline. (3) Per-class test recalls are 0.8889–1.0000 (§5.2b), so no class is weak enough for its weight to move the headline. D-04 is therefore a disclosure defect, not a results defect — but it must be disclosed (m4), because the next split seed could cost more.

**The reverse-direction check (D-02 remainder).** Recomputed under the corrected notebook's documented recipe (cleaned text, TF-IDF max_features 4000, word 1–2 grams, sublinear; train on validation, test on train-clean): LogReg C1 **0.2867**, ComplementNB alpha=0.1 **0.2733**. The CNB staged value (0.2733) reproduces exactly; the LogReg staged value (0.2844) is off by **1 record in 450** (0.2867 − 0.2844 = 0.0023 ≈ 1/450) and reproduces under none of the 15 recipes Phase 3 tried. The corrected notebook now prints 0.2867; the staged 0.2844 remains unverified-not-disproved and the report must use 0.2867 or document the recipe (m9).

**Token coverage (D-02 remainder, corrected definition).** Under the duplicate's own clean-text whitespace tokenisation: **0.9652 of 164,040 validation tokens, 0.6769 of 6,381 types** (train vocab 12,819 types) — exactly the corrected notebook's in-notebook computation. The report's literal 96.55% / 67.7% is within 0.03 pp but not exact; the corrected numbers are the ones to cite. (Note: a TF-IDF-vocabulary tokenisation of the same texts gives 0.7410 tokens / 0.3349 types — a different tokenisation, not a contradiction; the definition must travel with the number.)

## 5.7 Seed stability (new measurements)

**Canonical — CV fold seeds 42 / 7 / 123** (StratifiedGroupKFold shuffle seed; the split and the models are otherwise fixed):

| Model | CV mean seed 42 | CV mean seed 7 | CV mean seed 123 | Mean ± sample sd across seeds |
|---|---|---|---|---|
| LinearSVC C=1.0 | **0.5267** | 0.5333 | 0.5344 | 0.5315 ± 0.0042 |
| ComplementNB | 0.5211 | 0.5111 | 0.5200 | 0.5174 ± 0.0055 |
| LogisticRegression C=10 | 0.5189 | **0.5356** | **0.5411** | 0.5319 ± 0.0116 |
| MultinomialNB | 0.4444 | 0.4700 | 0.4589 | 0.4578 ± 0.0128 |

The published seed 42 is the *only* seed at which LinearSVC wins, and it is the seed with the smallest CV stds (0.0226–0.0320, vs 0.0482–0.0580 at seed 7 and 0.0572–0.0735 at seed 123 — the fold composition at seeds 7/123 is much more uneven). Across seeds, LinearSVC (mean 0.5315) and LogisticRegression (mean 0.5319) are tied to 0.0004, and ComplementNB (0.5174) trails by 0.014. Seed noise is not a small perturbation here: the seed-to-seed range for LogisticRegression (0.0222) is ~3× the seed-42 gap that selects the winner (0.0078). The headline CV 0.5267 is therefore a seed-42 number, not a seed-stable property of the model — the paper must not present it without the seed and the fold-seed sensitivity. (Model-internal seeds are not a factor: LogReg/LinearSVC/NB are deterministic given the data and folds; the sensitivity measured here is fold-assignment sensitivity, which is the only seed in the canonical CV protocol.)

**Duplicate — split seeds and CV-fold seeds:**

| Arm | Seed 42 (published) | Seed 7 | Seed 123 |
|---|---|---|---|
| Tuned LogReg test acc (split seed) | **0.9556** | 0.9444 | 0.9111 |
| LinearSVC test acc (split seed) | **0.9556** | 0.9333 | 0.9167 |
| Tuned LogReg CV mean (fold seed) | **0.9403** | 0.9250 | 0.9250 |
| LinearSVC CV mean (fold seed) | 0.9306 | 0.9236 | 0.9208 |
| Split-seed test class counts | 42/36/30/28/24/20 | 36/26/30/30/26/32 | 34/28/34/44/20/20 |

Two findings: (1) the published split seed 42 gives the *best* test accuracy of the three seeds tried for both top models (tuned range 0.9111–0.9556, span 0.0445; LinearSVC 0.9167–0.9556) — the headline 0.9556 is the top of its own seed range, and a different split seed would report 0.91–0.94. The headline is split-composition sensitive (m7). (2) The tuned-vs-SVC ordering flips by split seed (tuned wins at 42 and 7, SVC wins at 123 by 0.0056) but tuned wins the CV at all three fold seeds (0.9403 / 0.9250 / 0.9250 vs 0.9306 / 0.9236 / 0.9208) — the CV ranking is the stabler of the two, and it favours the tuned model, which is the only (weak) evidence breaking the test tie in the tuned model's favour, alongside the stratified arm (§5.6).

## 5.8 Missing experiments (recorded, not run)

| Missing experiment | Why it matters | Status |
|---|---|---|
| Hyperparameter search for any canonical model (C for SVC/LogReg, alpha for NB, ngram/min_df grid) | All canonical models use fixed settings; "best model" means best of four fixed configurations (M3). The duplicate sweeps only LogReg C + ngram. | **Not run.** No tuning protocol exists in either project; tuning here would need a CV-based protocol and would re-open the selection question this phase settles as a rule outcome. Recorded as a limitation. |
| A tuned LinearSVC / ComplementNB in the duplicate (C sweep for SVC, alpha sweep for CNB) | The duplicate tunes only LogReg; the test tie is between an untuned SVC and a tuned LogReg — an unfair comparison that could break either way | **Not run.** Would be new analysis, not an audit; the stratified arm (§5.6) is the tie evidence available without new tuning. Phase 10/12 follow-up. |
| A cross-generator CV (folds split by renderer family) for the canonical build | Within-train CV (0.5267) vs validation (0.165) differ by 0.36 — a renderer-held-out CV would estimate the generalisation the paper actually claims | **Not run.** Only two renderer families exist (train vs validation), so a renderer-held-out CV is a single split, i.e. the validation number itself. Recorded as a design note. |
| A no-speaker-label / cleaned-text canonical arm | The duplicate strips speaker labels (clean_text) and scores 0.30 cross-generator vs the canonical's 0.265–0.27 — the 0.015–0.035 gap is attributed to cleaning + refit but never isolated in one build | **Not run.** Phase 3 probe 4 already bounds it (canonical raw-text LogReg domain val 0.27 clean / 0.26 noisy). |
| Calibration / per-class CIs on the canonical validation set | Validation n=200 with 22–24 per encounter class; per-class recalls rest on ~22 records (Wilson 95% CI on a 0.09 recall is roughly [0.02, 0.25]) | **Not run.** The per-class table (§5.2a) is reported with supports attached; no per-class claim should be made without the n. |
| External validation on another clinical-dialogue dataset | Single dataset, single vendor split per build; no generalisation beyond TonicAI synthetic conversations is demonstrated | **Not run / not possible.** No comparable labelled dataset is on disk. |

---

# PHASE 6 — Training & Validation Verification

## 6.1 The procedures as built (corrected notebooks)

**Canonical (`71-corrected.ipynb`, 37 cells):** (1) Load 3 Parquet files (train 900 / validation 200 / challenge 100; 0 rows dropped, 0 labels changed). (2) TF-IDF (lowercase, 1–2 grams, max_features 8000, sublinear) fit on train transcripts only; validation/challenge transformed. (3) Fit 4 encounter-type models + domain / escalation / difficulty LogReg arms on train only; score on validation + challenge. (4) **Selection (corrected cells 23–27, 32):** store each fitted model + its validation accuracy for reporting; select by 5-fold StratifiedGroupKFold CV mean over all four encounter models (seed 42, groups = scenario_id, Pipeline refit per fold) → LinearSVC 0.5267. (5) Learning curve (cell 32, LogReg on train subsets evaluated on validation — unchanged by the correction). (6) Regularisation-fix arm (cell 33, C=1/min_df3/max_features 5000). (7) KG extraction (cell 34, train-only vocabulary, name-only substring match) + counterfactual minimal-pair evaluation (cell 35). (8) Demo (cell 36, 3 held-out validation records) + `results_summary.csv` (12 rows).

**Duplicate (`71-alt-corrected.ipynb`, 36 cells):** (1) Load 3 Parquet files; `clean_text` strips speaker labels + lowercases. (2) Grouped split inside train — GroupShuffleSplit (test_size 0.2, seed 42) → model_train 720 rows / 360 scenarios, model_test 180 / 90, 0 scenario overlap. (3) 5-fold StratifiedGroupKFold CV (seed 42, Pipeline refit per fold) for 4 models; C sweep for LogReg (0.1/0.5/1/5/10) + ngram comparison at best C → C=10, CV 0.9403. (4) Fit all models on model_train; test accuracy on model_test; **validation accuracies in the CSV now come from the same 720-row-fit models** (corrected cell 32; the 900-row refit is a separate printed robustness line). (5) KG extraction (cell 34, guarded, present-only gold) + minimal-pair evaluation. (6) Demo (cell 35, first 3 test rows) + `results_summary.csv` (5 rows) + `extraction_results.csv` (15 rows).

## 6.2 The 8 checks — strictly verified

| # | Check | Canonical | Duplicate | Evidence |
|---|---|---|---|---|
| 1 | Selection procedure | **PASS** | **qualified PASS** | Canonical: corrected notebook selects by CV mean over all four models (cells 23–27, 32, verified by reading the corrected source + independent CV reproduction §5.3); the original's validation-based selection (Phase 3, C-01) is fixed here, not re-litigated. Duplicate: the tuned model is selected honestly by CV (C sweep + ngram comparison, cell 30, reproduced exactly §5.3) — but the headline implies LogReg is uniquely best while LinearSVC ties it on test (D-03, M2), and no tuned comparison between the two models was ever run (SVC is untuned, M3). The procedure is honest; the headline claim overstates it. |
| 2 | Split integrity (scenario grouping, 0 overlap) | **PASS** | **qualified PASS** | Replayed exactly from disk in this phase: vendor splits train 450 / validation 100 / challenge 50 scenarios, overlaps 0/0/0; duplicate grouped split 720/360 vs 180/90, overlap 0. Qualification (duplicate only): GroupShuffleSplit is unstratified (ignores `y`) — test classes 42/36/30/28/24/20 vs 30 each stratified (D-04). Cost quantified in §5.6: ~0 on the tuned headline (stratified arm 0.9556, identical), 0.011 on LinearSVC. |
| 3 | Leakage (fit-on-train-only; shared text/scenarios) | **PASS** | **PASS** | TF-IDF fit on train only in both builds — canonical: single vectoriser fit on train transcripts (cell 22), CV via Pipeline clones refit per fold (cell 32); duplicate: vectorisers inside sklearn Pipelines, refit per fold/fit. Verified by full code read (Phase 3) + this phase's refits, which rebuild the vectoriser from train only and reproduce every number. 0 duplicate transcripts within/across splits, 0 shared scenario_ids, 0 scenario overlap in every split pair (Phase 2, re-verified from disk in this phase). No model was evaluated on data it trained on. |
| 4 | CV honesty (folds, convention, CV vs test) | **qualified PASS** | **qualified PASS** | Both: 5-fold grouped CV on train only, Pipeline refit per fold, folds reproduced exactly (§5.3). Qualifications — canonical: the "± std" is the population std (ddof=0), unstated in the report (sample stds: SVC 0.0253 vs 0.0226, CNB 0.0350 vs 0.0313 — m5); CV (0.5267) vs validation (0.165) differ by 0.36 because CV is within-train and validation is cross-generator — CV must never be quoted as expected validation performance (m6). Duplicate: same population-std convention (tuned sample std 0.0126 vs 0.0113); CV is on the 720-row model_train, not the full 900, so it is a procedure check, not a second test estimate; CV 0.9403 vs test 0.9556 is consistent (test above CV, as expected for a same-generator split). |
| 5 | Metric correctness (independent recomputation) | **PASS** | **PASS** | Every metric in both corrected CSVs recomputed from this phase's own refits: all models × train/val/challenge (canonical) and train/val/test (duplicate) × accuracy/macro-F1 agree **exactly at 4 dp** (delta 0, §5.3). KG F1s recomputed from fresh independent extractor implementations: every TP/FP/FN exact (§5.4); F1 arithmetic from the saved duplicate `extraction_results.csv` TP/FP/FN gives max abs delta 0.0000 across all 15 rows. Metric definitions are standard sklearn (accuracy, macro-F1, precision/recall/F1); no custom metric code exists to be wrong, except the KG F1s, which are verified by re-implementation. |
| 6 | Headline reproducibility (independent refit deltas) | **PASS** | **PASS** | Independent refits reproduce the corrected runs exactly at 4 dp for every model in both builds (§5.3); CV folds exact; C sweep + ngram comparison exact; 900-row refit arm exact; reverse check exact under the documented recipe (0.2867/0.2733); token coverage exact (0.9652/0.6769); demos exact (§6.5). The corrected `results_summary.csv` files are exact transcriptions of the corrected runs. |
| 7 | Robustness (seed sensitivity, bootstrap CIs, target-difficulty cross-check) | **PARTIAL** | **PARTIAL** | Seed sensitivity and bootstrap CIs were run in this phase and are sound — but they show the headline *rankings* are not robust. Canonical: SVC−CNB OOF CI includes 0 (§5.5); the CV winner flips by fold seed (LogReg wins at seeds 7/123, §5.7). Duplicate: tuned−SVC test difference is exactly 0 with CI [−0.0222, +0.0222]; the tuned test headline is the best of three split seeds tried (0.9556/0.9444/0.9111). The headline *numbers* reproduce exactly; the *winner claims* do not survive a statistical test. The partial verdict is about the claims, not the arithmetic. The target-difficulty cross-check reproduces exactly (domain 0.9300 / difficulty 0.7022 / encounter 0.5189, §5.6) and is robust. |
| 8 | Demo / final-cell correctness | **qualified PASS** | **qualified PASS** | Both demos reproduce exactly under independent refit (§6.5). Qualification (both): n=3 convenience samples, never evidence — canonical: first clean record per wanted encounter class (v0001/v0009/v0006), 1/3 correct, and both kept models agree on all three records; duplicate: first 3 test rows, all clean (t0651/t0660/t0662), 2/3 correct. Label them as such (m8). |

**Check tally — canonical: 5 PASS (1, 2, 3, 5, 6), 2 qualified PASS (4, 8), 1 PARTIAL (7), 0 FAIL. Duplicate: 3 PASS (3, 5, 6), 4 qualified PASS (1, 2, 4, 8), 1 PARTIAL (7), 0 FAIL. Combined (16 build-checks): 8 PASS, 6 qualified PASS, 2 PARTIAL, 0 FAIL.**

## 6.3 Recomputed headline numbers + confidence intervals

All from the corrected runs' CSVs, the executed corrected notebooks, and this phase's refits. Paired bootstrap: 10,000 resamples (macro-F1: 2,000), seed 42. CV stds are population (ddof=0) unless stated.

| Quantity | Point estimate | 95% interval | Method |
|---|---|---|---|
| Canonical LinearSVC encounter CV (n=900, 5 folds) | **0.5267 ± 0.0226** (pop; sample 0.0253) | folds [0.5278, 0.5278, 0.5000, 0.5111, 0.5667] | 5-fold StratifiedGroupKFold, train only |
| Canonical ComplementNB CV | 0.5211 ± 0.0313 (pop; sample 0.0350) | folds [0.5222, 0.5167, 0.5056, 0.4833, 0.5778] | Same |
| Canonical LogReg CV | 0.5189 ± 0.0295 (pop; sample 0.0330) | folds [0.5333, 0.5444, 0.4833, 0.4833, 0.5500] | Same |
| LinearSVC − ComplementNB, OOF acc | +0.0056 | [−0.0133, +0.0244] | Paired bootstrap; 30.5% ≤ 0 |
| LinearSVC − MultinomialNB, OOF acc | +0.0822 | [+0.0522, +0.1122] | Paired bootstrap; 0% ≤ 0 |
| Canonical kept-model val acc / macro-F1 | 0.165 / 0.1632 | — | Refit; majority baseline 0.12 |
| Canonical ComplementNB val acc / macro-F1 | 0.195 / 0.1889 | — | Refit |
| Canonical domain CV / val | 0.9300 ± 0.0325 / 0.265 | — | CV refit; val refit |
| Canonical difficulty CV / val | 0.7022 ± 0.0327 / 0.42 | — | CV refit; val refit; val majority 0.45 |
| Canonical escalation val (P/R/F1) | 0.88 (1.00 / 0.25 / 0.40) | — | Refit; majority baseline 0.84 |
| Duplicate tuned LogReg CV | **0.9403 ± 0.0113** (pop; sample 0.0126) | folds [0.9375, 0.9375, 0.9444, 0.9236, 0.9583] | 5-fold StratifiedGroupKFold, 720-row model_train |
| Duplicate LinearSVC CV | 0.9306 ± 0.0181 | folds [0.9236, 0.9167, 0.9444, 0.9097, 0.9583] | Same |
| Duplicate tuned test acc / macro-F1 | **0.9556 / 0.9561** | — | Refit; balanced acc 0.9616; majority 0.2333 |
| Duplicate LinearSVC test acc / macro-F1 | 0.9556 / 0.9562 | — | Refit |
| Tuned LogReg − LinearSVC, test acc | 0.0 | [−0.0222, +0.0222] | Paired bootstrap; 60.7% ≤ 0 |
| Tuned LogReg − LinearSVC, test macro-F1 | −0.0001 | [−0.0247, +0.0232] | Paired bootstrap; 48.7% ≤ 0 |
| Tuned LogReg − LogReg C1, test acc | +0.0167 | [0.0000, +0.0389] | Paired bootstrap; 4.9% ≤ 0 |
| Duplicate tuned test acc, split seeds 42/7/123 | 0.9556 / 0.9444 / 0.9111 | — | §5.7 |
| Duplicate stratified-arm tuned / SVC test acc | 0.9556 / 0.9444 | — | §5.6 |
| Duplicate val-clean (720-fit tuned) / 900-refit | 0.30 / 0.28 | — | Refit; cross-generator drop 0.6556 (720-fit) / 0.6756 (900-fit) |
| KG canonical F1 val-clean / val-noisy / chall-clean | 0.6915 / 0.6643 / 0.6573 | — | Fresh re-implementation; TP/FP/FN exact |
| KG duplicate micro-F1 val-clean / val-noisy / chall-clean | 0.6803 / 0.6507 / 0.6431 | — | Fresh re-implementation; TP/FP/FN exact |

**The 90% gate (confirmed scope-conditional):** canonical — best cross-generator validation accuracy 0.195 (encounter) / 0.265 (domain) / 0.88 (escalation, vs 0.84 majority); best CV mean 0.5267; no model reaches 0.90 on validation, challenge or CV at any fold seed tried. Duplicate — 0.9556 on the same-generator test set (above 0.90), but 0.28–0.30 on the cross-generator validation set. The 90% bar is reached only inside the train renderer family; the honest headline for the dataset as designed (a cross-generator validation split) is the canonical one: **not reached**.

## 6.4 What the robustness failures do and do not undermine

- **They do not undermine the corrected runs as measurements.** Every number reproduces exactly under independent refit; the splits are scenario-disjoint; TF-IDF is fit on train only; the KG extractors reproduce TP-for-TP. The 0.5267 (canonical CV) and 0.9556 (duplicate test) are real measurements of the stated procedures on the stated splits.
- **They bound what the headlines mean.** The canonical headline is a statement about a CV-selected model on within-train folds, not about a model that is better than its rivals — the rivals are tied, the winner flips by fold seed, and a different selection criterion (validation accuracy) picks a different model. The duplicate headline is a statement about a same-generator test set on one split seed — the rival ties it exactly, and a different split seed reports 0.91–0.94. Any "best model" sentence in the final paper must carry these bounds, or it overclaims.
- **The cross-generator collapse is the robust finding, and it survives every check in this phase.** Domain CV 0.9300 vs domain validation 0.265–0.30; encounter CV 0.5267 vs validation 0.165–0.195; reverse-direction 0.27–0.29 in both builds; the 900-row refit and the 720-row fit agree (0.28 vs 0.30); cleaning moves the domain validation number by only 0.015–0.035. No seed, split, or refit in this phase moves the cross-generator numbers out of the 0.16–0.30 band. That is the result the paper should lead with, with the ranking demoted to a procedure note.

## 6.5 Demo, overfit verdict, per-class notes

**Canonical demo (cell 36, corrected run — verified by refit, §6.2 check 8):** 1/3 correct. v0001-clean (symptom_report, respiratory_followup) true symptom_report / predicted symptom_report, **CORRECT** — LinearSVC and ComplementNB agree. v0009-clean (escalation, medication_management, esc=1) true escalation / predicted symptom_report, **INCORRECT** — both models agree. v0006-clean (medication_reconciliation, cardiometabolic_followup) true medication_reconciliation / predicted medication_adherence, **INCORRECT** — both models agree. The demo is the first clean record per wanted encounter class — a convenience sample, not a random sample (m8); it must be labelled as such and never quoted as evidence. The fact that the kept and original-kept models agree on all three demo records is why the C-01 correction changed no demo verdict (Phase 3 §6.1).

**Duplicate demo (cell 35, corrected run — verified by refit):** 2/3 correct. t0651-clean (chronic_care_coordination) predicted chronic_care_coordination, **CORRECT**. t0660-clean (cardiometabolic_followup) predicted medication_management, **INCORRECT**. t0662-clean (cardiovascular_symptom) predicted cardiovascular_symptom, **CORRECT**. The demo is the first 3 test rows, all clean — a convenience sample (m8); the tuned model is the model demoed, and the two incorrect/correct verdicts match the corrected run exactly.

**Overfit verdict:** no formal overfit rule exists in either notebook, so this phase states the gaps plainly instead of applying one. Canonical encounter train−val gaps: LogReg 1.0 → 0.175 (gap 0.825), LinearSVC 1.0 → 0.165 (0.835), ComplementNB 0.9889 → 0.195 (0.794), MultinomialNB 0.9633 → 0.125 (0.838). Duplicate train−test gaps: LogReg C1 1.0 → 0.9389 (0.061), tuned 1.0 → 0.9556 (0.044), LinearSVC 1.0 → 0.9556 (0.044), ComplementNB 0.9972 → 0.9278 (0.069), RandomForest 1.0 → 0.8722 (0.128). The canonical gaps are an order of magnitude larger than the duplicate's — not because the canonical models memorise more (train accuracies are 1.0 in both builds), but because the canonical evaluation is cross-generator while the duplicate's is same-generator. The train−test gap therefore measures the renderer shift, not model quality, and comparing the two builds' gaps as if they measured the same thing would be a category error. The val−test agreement inside the duplicate (CV 0.9403 vs test 0.9556) and the val−chall agreement inside the canonical (encounter val 0.165 vs chall 0.12 for the kept model) are the stronger evidence that neither build's held-out numbers are a split artefact.

**Subgroup note for Phase 10:** canonical per-class validation metrics rest on n≈22 per class (routine_followup recall 0.0 has a Wilson 95% CI of roughly [0.00, 0.15] on n=22 — the zero could be a small-sample artefact as well as a real failure); duplicate per-class test metrics rest on n=20–42 per class (post_discharge recall 0.8889 on n=36). No per-class claim should be made without the n attached.

## 6.6 Overfitting / underfitting / generalisation verdict

- **Canonical models are overfit by train−validation gap and underfit in absolute terms — both at once.** Train accuracy 1.0 vs validation 0.165–0.195 says they memorise training conversations; validation 0.165–0.195 against any useful bar says they have not learned transferable encounter-type structure across renderer families. The two statements are compatible: the models fit the train renderer family's templated text and transfer only marginally to a new renderer family.
- **Duplicate models are mildly overfit same-generator and catastrophically underfit cross-generator.** Train 1.0 vs test 0.9556 (gap 0.044) looks healthy; the same models score 0.28–0.30 on validation. The 0.9556 is a within-family number, and the paper must never present it without the cross-generator number beside it.
- **Generalisation beyond this dataset: none demonstrated.** Single dataset (TonicAI synthetic conversations), single vendor split per build, one grouped split seed published per build (duplicate) / one CV fold seed (canonical). The cross-generator validation set is the substitute evidence, and it is negative for every model tried. No generalisation claim beyond this dataset is defensible, and none should be made in the final paper beyond the dataset as designed.

## 6.7 Reproducibility verdict

- **Corrected runs: REPRODUCIBLE, exact at 4 dp where re-run.** Every model in both builds refit from the Parquet files reproduces to delta 0; CV folds exact; C sweep exact; KG extractors exact TP-for-TP; demos exact; splits/leakage replays exact. Seeds are used consistently (42 everywhere in both notebooks; the only seed sensitivity is the fold/split assignment itself, §5.7).
- **Determinism caveat:** LogReg/LinearSVC/NB/RF with fixed seeds are deterministic in practice on this environment (Phase 3's re-executions and this phase's refits all agree to 4 dp, indeed exactly); the only known non-determinism is wall-clock `elapsed seconds` lines in the duplicate's cells 25–28 (Phase 3 §2.3), which change no number.
- **What cannot be reproduced from the saved artefacts alone:** per-row predictions were not saved by either notebook (no model files exist), so the bootstraps in §5.5 required the refits in this phase — the refit script and its JSON (`phase5_6_refit_results.json`) now record the predictions' basis (OOF/test accuracy tables) for future phases. The learning curve, counterfactual minimal-pair evaluation and per-domain validation-clean accuracies were not refit here and rest on the Phase 3 corrected runs, which reproduced them exactly — recorded as a scope limit, not a gap in the corrected runs' evidence (§6.2, check 7).

---

# ISSUE LIST (Phases 5 + 6)

## Critical (0)

None. No reported headline number is wrong; no result is fabricated; no model was evaluated on data it trained on; the test-set model selection of the original canonical notebook is already fixed by the Phase 3 corrected notebook, and the duplicate's mixed-fit CSV rows are already fixed by its corrected notebook.

## Major (3)

| # | Issue | Evidence | Required action (Phase 12 / final paper) |
|---|---|---|---|
| M1 | **The canonical kept-model win is not statistically significant and is seed-fragile.** LinearSVC − ComplementNB on CV is +0.0056, paired 95% CI [−0.0133, +0.0244] (30.5% ≤ 0); LogisticRegression wins the CV outright at fold-seeds 7 (0.5356) and 123 (0.5411) while LinearSVC wins only at seed 42; across seeds LinearSVC (0.5315) and LogReg (0.5319) tie to 0.0004. "Best model" is a selection-rule outcome, not a demonstrated superiority — and validation accuracy picks a different model (CNB 0.195 vs SVC 0.165). | §5.1, §5.5, §5.7 | State the tie beside the headline; qualify "best" as "best by the pre-stated CV rule"; report ComplementNB (and LogReg) as co-equal alternates with their validation numbers; never present LinearSVC as demonstrated-best. |
| M2 | **The duplicate headline is an exact tie (D-03, confirmed and quantified).** Tuned LogReg and LinearSVC both score test 0.9556 (172/180) and macro-F1 0.9561 vs 0.9562; paired difference 0.0, 95% CI [−0.0222, +0.0222]; the models disagree on only 4/180 test rows and split them 2–2; CV gap 0.0097 is within both stds. The abstract/report headline implies LogReg is uniquely best. | §5.2b, §5.5, §5.6 | Headline the tuned LogReg as "tied-first with LinearSVC (both 0.9556)"; state the tie and the 4-row disagreement beside it. The stratified arm (tuned 0.9556 vs SVC 0.9444) may be cited as weak tie-break evidence only, labelled as a single fold-0 arm. No code change needed. |
| M3 | **No hyperparameter tuning was performed for the canonical build, and only LogReg was tuned in the duplicate.** Canonical: all four models use fixed settings (C=10 / C=1.0 / defaults). Duplicate: C sweep + ngram comparison for LogReg only; LinearSVC (C=1.0), ComplementNB (alpha=0.1) and RandomForest are untuned — so the test tie is between a tuned LogReg and an untuned SVC. "Best model" means best of the fixed configurations tried. | Corrected cells (fixed constants); §5.8 | Disclose as a limitation; do not claim the comparison identifies the best SVC/NB/RF model, only the best of the configurations tried. A tuned-SVC comparison is a Phase 10/12 follow-up. |

## Minor (9)

| # | Issue | Evidence |
|---|---|---|
| m1 | Canonical difficulty_tier validation accuracy **0.42 is below the validation majority baseline (0.45, moderate)** — the model adds nothing cross-generator on this task (challenge 0.55 beats its 0.40 majority, so the failure is validation-specific). New finding in this phase. | §5.2a, §5.4 |
| m2 | Canonical encounter per-class validation: routine_followup F1 **0.0 for all three top models** (recall 0.0 on n=24); kept LinearSVC's best class F1 is 0.40 (escalation); followup_scheduling and medication_adherence F1 < 0.09 for the kept model. The kept model nearly fails on 3 of 9 classes. | §5.2a |
| m3 | Duplicate tuning gain is borderline: tuned LogReg beats untuned LogReg C=1 by +0.0167 on test (3 rows), paired 95% CI [0.0000, +0.0389], 4.9% of resamples ≤ 0 — the lower bound is 0.0000 at 4 dp. The C-sweep win (CV 0.9403 vs 0.9319) is the stabler evidence for tuning. | §5.5 |
| m4 | D-04 quantified (duplicate unstratified split): test skew 42/36/30/28/24/20 vs 30 each stratified (max deviation +12/−10). Cost measured: ~0 on the tuned headline (stratified arm 0.9556, identical), 0.011 on LinearSVC (0.9556 → 0.9444), balanced accuracy 0.9616 > plain 0.9556. A disclosure defect, not a results defect — but it must be disclosed. | §5.6, §6.2 check 2 |
| m5 | CV "± std" convention is the population std (ddof=0), unstated in either report: canonical SVC 0.0226 (sample 0.0253), CNB 0.0313 (sample 0.0350); duplicate tuned 0.0113 (sample 0.0126). State the convention wherever "± std" appears (Phase 12). | §6.2 check 4, §6.3 |
| m6 | Canonical CV (0.5267) vs validation (0.165) differ by 0.36 — CV is within-train only and must never be quoted as expected validation performance. Disclosed in the corrected notebook's cell-36 text; keep the disclosure in the paper. | §6.2 check 4 |
| m7 | Duplicate headline is split-seed sensitive: tuned test accuracy 0.9556 / 0.9444 / 0.9111 across split seeds 42/7/123 (range 0.0445); seed 42 is the best of the three tried for both top models. Report the seed and the range, not just the headline. | §5.7 |
| m8 | Both demos are n=3 convenience samples (canonical: first clean record per wanted class; duplicate: first 3 test rows, all clean), 1/3 and 2/3 correct. Label them as such; never quote as evidence. | §6.2 check 8, §6.5 |
| m9 | Reverse-check LogReg staged value 0.2844 remains unverified-not-disproved: recomputed 0.2867 under the documented recipe (1 record in 450); CNB 0.2733 reproduces exactly. The report must use 0.2867 or document the recipe (D-02 remainder, Phase 12). | §5.6 |

## Info (4)

| # | Issue | Evidence |
|---|---|---|
| i1 | Canonical escalation "0.88" is only +0.04 above the 0.84 majority baseline, with precision 1.00 / recall 0.25 / F1 0.40 (8/32 positives found). The caveat is already in the corrected notebook's cell 36; keep it attached to the number in the paper. | §5.2a, §5.4 |
| i2 | KG F1s are not comparable across builds (different definitions: name-only/all-names vs guarded/present-only). Both reproduce exactly; the informative spread is within each extractor (medications ~0.92 vs symptoms ~0.38–0.40). Any comparison must name the definition. | §5.4 |
| i3 | Train accuracy 1.0 in both builds (canonical LogReg/SVC encounter; duplicate LogReg/SVC/RF) — memorisation gap to held-out is 0.83 canonical / 0.04–0.13 duplicate. Grouped splits rule out scenario leakage; the gap measures the renderer shift, not model quality. | §6.5 |
| i4 | Carried open items, updated by Phase 4 (completed concurrently with this phase): C-05 is **RESOLVED** — the vendor cookbook notebook was verified verbatim from the raw notebook text (Phase 4); the canonical's correction is correct and the duplicate's contrary §5 claim is FALSE. C-04 is **FALSE** per Phase 4's spot-check — the canonical's "first classical-ML approach" claim fails because the duplicate build (6 Dec 2026 05:48) predates it; the "first" belongs to the duplicate. Kaggle Code-tab live check still pending (Phase 4 open item 1); P2-1 licence live check still pending. | Phase 4 §7; Phase 3 §8; Phase 2 §8 |

**Issue count: 0 critical, 3 major, 9 minor, 4 info — 16 total (Phases 5+6 only).**
Phase 3's C-01 is confirmed fixed (check 1, canonical PASS); D-01/D-02 are confirmed fixed in code (check 6, duplicate PASS) with the D-02 LogReg remainder carried as m9; D-03 is confirmed and quantified (M2); D-04 is quantified (m4). Carried open items for Phase 12: M1–M3 wording/disclosure, m1/m2/m5–m9, the tuned-SVC comparison (§5.8), and the demo labelling (m8); plus Phase 4's items — C-04 wording fix (the claim is FALSE, the "first" belongs to the duplicate), the duplicate §5 prior-work correction, and the Kaggle Code-tab live check (Phase 4 open item 1).

---

# Evidence index

All files under `~/workspace/master-research-audit/working/71/` (originals untouched; nothing in either project folder was written):

| File | Contents |
|---|---|
| `phase5_6_model_validation.md` (this file) | Phases 5 + 6 report |
| `phase5_6_refit.py` + `phase5_6_refit_log.txt` + `phase5_6_refit_results.json` | Light retraining from the Parquet files: split replay, every model in both builds (seed 42), canonical CV at fold-seeds 42/7/123, OOF predictions + paired bootstrap (10,000 resamples; macro-F1 2,000), duplicate C sweep + ngram comparison, duplicate seed sensitivity (split/CV seeds 7/123), stratified grouped-split arm, reverse check, token coverage, fresh re-implementation of both KG extractors; runtime 564.3 s |
| `phase5_6_patch.py` | Token-coverage fix (duplicate's clean-text whitespace definition), majority baselines, canonical per-class encounter (validation), duplicate balanced accuracy, stratified arm; runtime 40.6 s |
| `phase5_6_results.json` | Key numbers computed in this phase (model tables, bootstrap CIs, seed sensitivity, CV, stratified arm, KG, demo, Phase 6 tally) in machine-readable form |

---
*Phases 5+6 complete. Every number above was computed in this phase from the Parquet files or quoted from the Phase 3 corrected runs with its source named; neither full notebook was re-executed. The corrected runs' headlines reproduce exactly under independent refit, but the canonical kept-model win is a rule outcome that flips by fold seed, the duplicate headline is an exact tie with LinearSVC, and the 90% gate is reached only same-generator — the robust finding is the cross-generator collapse (0.16–0.30), not the ranking.*
