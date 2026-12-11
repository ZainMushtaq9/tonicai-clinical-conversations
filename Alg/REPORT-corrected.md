# A Classical-Machine-Learning Benchmark on Synthetic Clinical Conversations: Renderer Collapse, Evidence-Grounded Extraction, and Counterfactual Instability

## Project 71 — TonicAI Synthetic Clinical Conversations (corrected report)

**Status: NOT SUBMITTED.** **Target venue:** *Journal of Biomedical Informatics* (Elsevier). **Fallback:** *JAMIA* — Journal of the American Medical Informatics Association. **Stretch:** *npj Digital Medicine* — only after a third renderer family (S2) and an attribute-level KG extractor (S4) exist; not attempted here.

**Build:** canonical build `71-tonic-clinical-conversations`, with the duplicate build `71-tonicai-clinical-conversations` (first-in-time, 6 Dec 2026 05:48) cited as the same-generator arm inside this paper. **Final notebook:** `71-final.ipynb` (46 code cells, 0 markdown cells, 0 comments, 0 docstrings; executed from scratch, 486.9 s, execution counts 1–46, 0 errors). **Duplicate-arm notebook:** `71-alt-final.ipynb` (36 code cells, executed from scratch, 261.1 s, counts 1–36, 0 errors). **Dataset:** `TonicAI/synthetic_clinical_conversations` (Hugging Face, released 2026-07-30), 1,200 records / 600 scenarios. **Licence:** Apache-2.0 per the dataset card shipped with the files, not confirmed from the fetched Hugging Face page text. **Environment:** Python 3.12, pandas, numpy, scikit-learn 1.9.1, matplotlib. **Method:** classical machine learning only (scikit-learn TF-IDF classifiers; rule-based KG extraction from a train-only controlled vocabulary). No LLM, no paid API, no torch.

## Abstract

On the TonicAI synthetic clinical conversations dataset (1,200 records / 600 scenarios, released 30 July 2026; licence Apache-2.0 per the dataset card shipped with the files, not confirmed from the fetched Hugging Face page text), the first classical-ML (no-LLM, no paid API, CPU-only) benchmark on this exact dataset — TF-IDF classifiers for encounter type (9 classes), clinical domain (6 classes), difficulty tier and escalation with scenario-grouped cross-validation, a rule-based knowledge-graph extractor scored on machine-verified exact-substring evidence quotes (6,847/6,847), and the first counterfactual minimal-pair evaluation of the challenge split — measured against the vendor's own fine-tuned Qwen3-4B (lenient F1 0.818 on the same 100 clean validation conversations, under a different slot-level scoring rule) — finds the classifiers memorise the train renderer (train accuracy 1.0) and collapse across generator families (clinical domain 0.9403 grouped CV / 0.9556 same-generator test, tied exactly with LinearSVC at 172/180 each, to 0.30, 95% CI [0.21, 0.39], cross-generator; encounter type corrected CV 0.5267 ± 0.0226, validation 0.165, 95% CI [0.115, 0.220], not significantly above the 0.12 majority baseline), while the extractor reaches F1 0.6915 on clean validation dialogue (medications 0.9203, symptoms 0.404) but is blind to the attribute-level flips that make up 23 of 25 challenge families and changes spuriously in 22 of 25 families under re-rendering (flip detection 2/6) — so this is a diagnostic benchmark of failure modes on synthetic dialogue, not a clinical tool, and the "first" belongs to the duplicate build of 6 December 2026 (05:48), with the Kaggle Code-tab live check still pending.

This is a diagnostic benchmark of failure modes on synthetic dialogue, not a clinical tool, not a basis for clinical decisions, and not evidence about real consultations: no real dialogue was evaluated, no clinician validated any extracted fact, and the extractor changes spuriously in 22 of 25 re-rendered families. No model reached 90% on the cross-generator validation split; 90% is reached same-generator only (duplicate-arm test 95% CI [0.9222, 0.9833]).

## 1. Prior work — a correction to the novelty claim

The round-2 hunt recorded this dataset as having "no documented use yet". That is wrong, and this report corrects it. The vendor's own cookbook notebook, `fabricate_transcripts_fireworks_sft.ipynb` in `TonicAI/cookbooks` (created 2026-07-29, run 2026-07-30), fine-tunes Qwen3-4B with LoRA on Fireworks at 300 / 600 / 900 conversations for transcript-to-JSON extraction, against Qwen3-4B zero-shot and a gpt-oss-120B zero-shot anchor. Its published results on 100 clean validation conversations are: gpt-oss-120B anchor schema-valid 0.95, lenient F1 0.724, strict F1 0.499, negation 0.64; Qwen3-4B zero-shot 0.44 / 0.468 / 0.356 / 0.04; +300 pairs 0.99 / 0.765 / 0.513 / 0.71; +600 pairs 1.00 / 0.791 / 0.461 / 0.75; +900 pairs 0.99 / 0.818 / 0.473 / 0.68; tier-900 on the 100 ASR-noisy validation conversations 0.99 / 0.804 / 0.455 / 0.643. The vendor's fine-tuning itself was not re-run in this work (no Fireworks account); the vendor numbers are quoted, not reproduced. The vendor work never evaluates the challenge split (`ds["challenge"]` does not appear in it), never builds a KG, never scores evidence grounding, never trains a classical model, and never classifies the four label sets. The vendor's cookbook is the closest prior work; the claim in the duplicate build's staged report that the vendor's cookbook uses a different dataset is false and is retracted here.

What is genuinely new in this work, scoped to this dataset: (1) a classical-ML (no LLM, no paid API, CPU-only) approach on this dataset — the first such build in this programme was the parallel duplicate build, earlier the same day (6 Dec 2026 05:48); this build is the cross-generator arm of that approach; (2) the first evidence-grounded clinical KG construction on this dataset, scored on machine-verified exact-substring quotes; (3) the first counterfactual minimal-pair evaluation on the challenge split; (4) the first encounter-type, difficulty-tier and escalation classification on this dataset; clinical-domain classification was first done by the parallel duplicate build; (5) an independent audit of the generator's design claims. No paper, preprint, or third-party benchmark on this dataset was found by search; the Kaggle Code-tab live check is still pending, so "first" is stated as far as search can establish. Related work on other datasets (NoteChat dialogue generation; R-SAT extraction from clinical conversations; MedGraph dialogue KG; HealthBench, MedPI, MedDialogRubrics, MediLongChat, Thousand Voices of Trauma benchmarks) does not use this dataset.

**Build choice.** This paper is built on the canonical build (`71-tonic-clinical-conversations`), which covers the full evaluation surface — encounter type, clinical domain, escalation, difficulty, KG extraction with machine-verified quotes, challenge minimal-pair evaluation — where the duplicate build covers clinical domain and KG only. The duplicate build is cited as the same-generator arm (§5). The user's ruling on which folder is canonical is still pending; this choice is the audit's evidence-based recommendation.

## 2. Data

Three public Parquet files (11 MB): train 900 records / 450 scenarios (450 clean + 450 `production_like` ASR-noisy), validation 200 / 100 (100 + 100), challenge 100 / 50 (50 + 50). Splits are scenario-disjoint (0 overlap in every pair). Six clinical domains, nine encounter types, three difficulty tiers, 13 columns, 0 missing cells, 0 duplicate example IDs, 0 empty transcripts, 1 empty utterance.

![Figure 1. Clinical domain counts by split (n = 1,200 records: train 900, validation 200, challenge 100)](figures/fig01_domain.png)

**Figure 1.** Clinical domain counts by split. n = 1,200 records (train 900, validation 200, challenge 100). Domain counts per split are 156/156/156/144/144/144 in train.

![Figure 2. Encounter type counts by split (n = 1,200 records: train 900, validation 200, challenge 100)](figures/fig02_encounter.png)

**Figure 2.** Encounter type counts by split. n = 1,200 records. Train encounter counts are 108 × 4, 96 × 3, 84.

Utterances per conversation: train 18–46 (mean 27.3, median 28.0); validation 14–29 (mean 21.45); challenge 14–25 (mean 20.56). The dataset card's "18–46 utterances" range describes train only; validation and challenge go down to 14. Transcript length in words: train mean 767.7 (391–1,539); validation mean 841.4 (532–1,350); challenge mean 683.2 (437–1,033). Validation transcripts are longer than train despite fewer utterances.

![Figure 3. Conversation length in utterances by split (n = 1,200 records. Bins are 2 utterances wide over 10–50.)](figures/fig03_utterances.png)

**Figure 3.** Conversation length in utterances by split. n = 1,200 records. Bins are 2 utterances wide over 10–50; the three splits share the same bin edges.

![Figure 4. Transcript length in words by split (n = 1,200 records. Histograms use 25 bins per split.)](figures/fig04_length.png)

**Figure 4.** Transcript length in words by split. n = 1,200 records. Histograms use 25 bins per split, so bin edges differ between splits.

Speaker roles across all splits: patient 15,064 (48.73%), nurse 4,214 (13.63%), care_coordinator 3,998 (12.93%), physician 3,758 (12.16%), advanced_practice_clinician 3,384 (10.95%), family_caregiver 416 (1.35%), clinician 82 (0.27%). The `clinician` role (82 utterances) appears only outside train — a seventh role the card's six-role list does not mention.

Target fact counts (train means): conditions 2.14 (0–5), symptoms 3.29 (1–5), medications 2.76 (1–4), measurements 0.95 (0–2), follow-up 2.49 (1–3), escalation flags 0.16. Validation is fact-sparser: conditions 1.37, symptoms 1.96, medications 2.96, measurements 1.00, follow-up 1.89, escalation 0.16. Challenge: 1.52 / 2.00 / 2.00 / 1.00 / 1.00 / 0.32.

The train-only controlled vocabulary holds 129 distinct clinical names: 32 conditions, 24 symptoms, 63 medications, 10 measurements. Condition assertions in train: present 1,640, suspected 216, resolved 70; temporality current 1,520, historical 406; experiencer patient 1,734, family_member 192. Symptom assertions: present 2,472, absent 492; severity mild 646, severe 490, moderate 448, unstated 1,380; trend worsening 534, stable 526, improving 576, unstated 1,328. Medication status: current 1,954, stopped 74, unknown 140, held 90, planned 84, historical 142; adherence adherent 1,040, not_taking 564, unknown 452, missed_doses 428. Follow-up actions: referral 414, monitoring 402, lab_order 390, appointment 312, lifestyle 318, medication_change 408; committed 1,680 true vs 564 false. Escalation prevalence: train 144/900 (0.16), validation 32/200 (0.16), challenge 32/100 (0.32). Escalation flags are dicts of reason and destination: 17 distinct combinations in train, 5 in validation, 8 in challenge (the 17 train keys sum to exactly 144), with no reason wording shared across splits.

Evidence: 6,847 quotes checked across splits, 6,847 exact substrings of the referenced utterance (train 5,427/5,427; validation 1,004/1,004; challenge 416/416) — the vendor's machine-verified guarantee holds exactly. Evidence exists only on clean records; the 450 + 100 + 50 zero-evidence rows are exactly the noisy rows. Evidence per record (all records): train mean 6.03 (max 17), validation 5.02 (max 12), challenge 4.16 (max 9); per clean record the means are 12.06 / 10.04 / 8.32.

ASR noise is a designed factor in 600 of 1,200 records (8 types). Train noisy rows: filler 450, homophone 444, lowercased 450, med_misspelling 234, punctuation_loss 450, repeated_phrase 364, word_deletion 450, speaker_label_swap 127. Validation: 100 / 94 / 100 / 53 / 100 / 76 / 98 / 23. Challenge: 50 / 43 / 50 / 23 / 50 / 38 / 50 / 13.

![Figure 5. ASR noise features by split (share of noisy rows; noisy rows: train 450, validation 100, challenge 50)](figures/fig05_noise.png)

**Figure 5.** ASR noise features by split. Share of noisy rows; noisy rows: train 450, validation 100, challenge 50. The legend is placed below the bars so no bar group is hidden (the staged figure's legend hid the punctuation-loss bars; fixed here).

![Figure 6. Clean versus ASR-noisy transcript length (n = 1,200 records; 6 histograms, 20 bins per group)](figures/fig06_cleannoisy.png)

**Figure 6.** Clean versus ASR-noisy transcript length. n = 1,200 records; 6 overlaid histograms, 20 bins per group, so bin edges differ between groups and small-n groups are partly buried.

Distractor and omitted traps: records carrying distractor names — train 168/900, validation 128/200, challenge 48/100; carrying omitted names — train 166/900, validation 32/200, challenge 0/100. Train has 168 distractor entries across 12 distinct names (kidney stones 22, gallstones 22, carpal tunnel syndrome 22). Nine distractor names are also real gold condition names in other records (breast cancer, cellulitis, colon cancer, gallstones, kidney stones, migraine, psoriasis, shingles, stroke), so the trap is live.

Cleaning: 0 rows dropped, 0 labels changed, 1,200 rows kept. Normalisation is lowercase plus the TF-IDF token pattern only; ASR noise is preserved for the robustness arm. Speaker-label-swap rows: train 127, validation 23, challenge 13.

## 3. Method

TF-IDF word 1–2 grams, max_features 8,000, sublinear TF, fitted on train only; train/validation vocabulary overlap 0.181. Four tasks: encounter-type classification (9 classes), clinical-domain classification (6 classes), difficulty-tier classification (3 classes), escalation detection (binary, balanced class weight). Cross-validation uses StratifiedGroupKFold grouped by scenario_id, so both variants of one scenario stay in one fold. The KG extractor matches train-vocabulary clinical names as exact substrings of the transcript; every extracted fact therefore carries a machine-verified exact-substring quote by construction, and the independent gold-evidence check (§2) is reported separately. The challenge evaluation compares extracted KGs across the 25 minimal-pair families against attribute-aware gold facts.

**Model selection rule (corrected).** The kept encounter-type model is selected by CV mean over all four models, not by validation accuracy: the staged build selected on validation accuracy, which is test-set selection and changed the kept model. The corrected kept model is LinearSVC (CV 0.5267 ± 0.0226); the staged kept model ComplementNB (CV 0.5211 ± 0.0313, val 0.1950) is superseded and appears in this report only beside the correction. The top three CV means are within 0.008 of each other, so the selection is a rule outcome, not a demonstrated superiority (§4.1).

**Uncertainty convention.** "±" is the population standard deviation (NumPy ddof=0) of the five CV folds, unless stated otherwise; the duplicate arm's tuned CV population std is 0.0113 vs sample std 0.0126. Bootstrap 95% CIs are nonparametric percentile intervals from 10,000 resamples (seed 42): accuracy CIs resample per-record correctness; KG F1 CIs resample per-record TP/FP/FN sums; per-class F1 CIs resample the 200 validation records. Repeated-seed summaries report the sample standard deviation (ddof=1) across seed means, labelled as such.

**KG definitions.** Two extractor definitions are used, and their F1s are not comparable head-to-head. Canonical definition: name-only substring matching against the train vocabulary; gold is all fact names in the target. Duplicate definition (§5): substring matching with a negation guard (45-character window) and a family-attribution guard for conditions; gold is present facts only (conditions additionally restricted to experiencer patient). The micro-F1 gap between builds (0.6915 vs 0.6803, difference 0.0112) is inside the bootstrap CIs; no cross-build KG ranking is supported.

**Flip definitions.** Every flip count in this report carries its definition. Attribute-level flips: 23/25 families. Present-fact NAME flips: 6/25 (w0003, w0005, w0011, w0013, w0019, w0021). All-names flips (no family changes the full set of fact names): 0/25.

## 4. Results

### 4.1 Classifiers

| Model | Task | Train | Validation | Challenge | CV mean ± std (pop) |
|---|---|---|---|---|---|
| LogisticRegression | encounter_type | 1.0000 | 0.1750 | 0.1600 | — |
| LinearSVC (kept) | encounter_type | 1.0000 | 0.1650 | 0.1200 | 0.5267 ± 0.0226 |
| ComplementNB | encounter_type | 0.9889 | 0.1950 | 0.1600 | — |
| MultinomialNB | encounter_type | 0.9633 | 0.1250 | 0.1400 | — |
| LogisticRegression | clinical_domain | 1.0000 | 0.2650 | 0.1600 | — |
| LogisticRegression | escalation | 1.0000 | 0.8800 | 0.8000 | — |
| LogisticRegression | difficulty_tier | 1.0000 | 0.4200 | 0.5500 | — |
| LogisticRegression C1 min_df3 | encounter_type | 0.9944 | 0.1650 | 0.1100 | — |
| LogisticRegression C1 min_df3 | clinical_domain | 1.0000 | 0.2700 | 0.1600 | — |

Cross-validation on the corrected kept model (LinearSVC encounter_type, selected by CV mean): folds 0.5278, 0.5278, 0.5000, 0.5111, 0.5667; mean 0.5267, std 0.0226 (OOF 95% CI [0.4933, 0.5589]); the top three models are statistically tied and the winner changes with fold seed (§4.1.1). Within-train CV 0.5267 versus cross-generator validation 0.165 is a 0.36-point collapse (0.5267 − 0.165 = 0.3617). The learning curve is flat: LogisticRegression encounter-type train accuracy 1.0 at 225 / 450 / 675 / 900 records while validation stays 0.16 / 0.185 / 0.18 / 0.175 — more data does not help.

The regularisation fix (min_df 3, max_features 5,000, C 1) did not help: encounter type 0.1650 vs 0.1750, domain 0.2700 vs 0.2650. The gap is a renderer gap, not a regularisation gap.

![Figure 7. Classifier validation accuracy by model and task (n = 200 validation records; kept encounter model LinearSVC, 0.165)](figures/fig07_model_bars.png)

**Figure 7.** Classifier validation accuracy by model and task. n = 200 validation records. Values are the corrected runs; the kept encounter-type model is LinearSVC (0.165). The 7 plotted rows are the 7 classifier rows of the results table; the two fix-arm rows are absent.

![Figure 8. Learning curve, LogisticRegression encounter_type (train n = 900, validation n = 200)](figures/fig08_learning_curve.png)

**Figure 8.** Learning curve, LogisticRegression encounter_type. Train n = 900, validation n = 200. Validation accuracy is 0.16–0.185 as train grows from 225 to 900 records.

**Validation accuracy with 95% bootstrap CIs (n = 200, 10,000 resamples, seed 42) and majority baselines:**

| Task / model | Validation accuracy | 95% CI | Majority baseline | Above baseline? |
|---|---|---|---|---|
| Encounter, kept LinearSVC | 0.165 | [0.115, 0.220] | 0.12 | No — difference CI [−0.005, +0.100] includes zero |
| Encounter, ComplementNB (discarded) | 0.195 | [0.140, 0.250] | 0.12 | Yes — difference CI [+0.020, +0.130] |
| Encounter, LogisticRegression | 0.175 | [0.125, 0.230] | 0.12 | — |
| Clinical domain, LogisticRegression | 0.265 | [0.205, 0.325] | 0.17 | Yes (+0.095) — the one clearly-above-baseline cross-generator signal |
| Difficulty tier, LogisticRegression | 0.420 | [0.355, 0.490] | 0.45 | No — BELOW baseline (only 17.7% of resamples beat it) |
| Escalation, LogisticRegression | 0.880 | [0.835, 0.925] | 0.84 | No — difference CI [−0.005, +0.085]; binary F1 0.40 (P 1.00 / R 0.25) |

Escalation accuracy must never be quoted without the F1 and the baseline: the model finds 8 of 32 escalations with no false positives; macro-average F1 0.67. Routine_followup per-class F1 is 0.0 for all three top canonical models on validation (§4.7).

#### 4.1.1 Repeated-seed headline estimation (S1 — executed in the final notebook)

The canonical encounter-type CV was re-run at 10 fold-seeds (42, 7, 123, 0, 2026, 999, 1, 2, 3, 4) for all four models:

| Model | 10-seed mean CV | Sample SD across seeds | Range | Wins of 10 |
|---|---|---|---|---|
| LogisticRegression | 0.5355 | 0.0102 | 0.5189–0.5544 | 6 |
| LinearSVC | 0.5308 | 0.0050 | 0.5211–0.5378 | 3 |
| ComplementNB | 0.5250 | 0.0109 | 0.5111–0.5476 | 1 |
| MultinomialNB | 0.4527 | 0.0116 | 0.4333–0.4700 | 0 |

The 10-seed tally is LogReg 6, LinearSVC 3, ComplementNB 1, MultinomialNB 0. The first six seeds reproduce the audit tally exactly: LogReg wins 3 (seeds 7, 123, 0), LinearSVC 2 (seeds 42, 999), ComplementNB 1 (seed 2026). The seed range (0.036 for LogReg) is 4–6× the seed-42 gap (0.0078) separating the top three. The kept model is LinearSVC by the CV-mean rule (CV gap over ComplementNB +0.0056, paired-bootstrap OOF 95% CI [−0.0144, +0.0256], paired bootstrap p = 0.6084, Holm-adjusted p = 1.0; the audit's independent paired-bootstrap CI [−0.0133, +0.0244] agrees within Monte Carlo noise). Across seeds the winner changes: no model is a stable winner; the ranking is a rule outcome, not a demonstrated superiority. Only MultinomialNB is significantly worse (CI [+0.0522, +0.1122]). The two selection criteria disagree: validation accuracy picks ComplementNB (0.195, macro-F1 0.1889) over LinearSVC (0.165, macro-F1 0.1632).

![Figure 11. Encounter-type CV mean by fold seed (10 seeds, n = 900 train records, 450 scenarios)](figures/fig11_seed_range.png)

**Figure 11.** Encounter-type CV mean by fold seed. 10 seeds, n = 900 train records, 450 scenarios. The winner changes with fold seed; 10-seed wins: LogisticRegression 6, LinearSVC 3, ComplementNB 1, MultinomialNB 0.

#### 4.1.2 Paired, multiplicity-aware model comparison (S6 — executed in the final notebook)

Paired bootstrap on OOF predictions (5-fold StratifiedGroupKFold, seed 42, n = 900; 10,000 resamples, seed 42) for all six model pairs, with a Holm correction, plus McNemar on validation (n = 200):

| Pair (A − B) | OOF difference | 95% CI | Bootstrap p | Holm-adjusted p | McNemar b/c | McNemar p |
|---|---|---|---|---|---|---|
| LogisticRegression − LinearSVC | −0.0078 | [−0.0222, +0.0056] | 0.3016 | 0.9048 | 8 / 6 | 0.7905 |
| LogisticRegression − ComplementNB | −0.0022 | [−0.0222, +0.0178] | 0.8832 | 1.0000 | 10 / 14 | 0.5413 |
| LinearSVC − ComplementNB | +0.0056 | [−0.0144, +0.0256] | 0.6084 | 1.0000 | 6 / 12 | 0.2379 |
| LogisticRegression − MultinomialNB | +0.0744 | [+0.0456, +0.1022] | 0.0000 | 0.0000 | 16 / 6 | 0.0525 |
| LinearSVC − MultinomialNB | +0.0822 | [+0.0533, +0.1111] | 0.0000 | 0.0000 | 19 / 11 | 0.2005 |
| ComplementNB − MultinomialNB | +0.0767 | [+0.0489, +0.1044] | 0.0000 | 0.0000 | 22 / 8 | 0.0161 |

The "statistically tied" verdict is confirmed: no top-three pair survives the Holm correction; only the three pairs against MultinomialNB do. The ranking question is closed as a negative result.

#### 4.1.3 Delexicalised / concept-level classifier arm (S3 — executed in the final notebook)

| Arm | Task | Grouped CV mean ± pop std | Validation accuracy |
|---|---|---|---|
| TF-IDF over delexicalised text (clinical names replaced by type tokens, speaker roles kept) | clinical_domain | 0.7856 ± 0.0452 | 0.285 |
| Delexicalised | encounter_type | 0.4867 ± 0.0245 | 0.165 |
| TF-IDF over gold target-derived concept sets (ceiling probe) | clinical_domain | 0.9533 ± 0.0178 | 0.140 |
| Gold-concept ceiling | encounter_type | 0.3733 ± 0.0413 | 0.140 |

Delexicalisation costs 0.14 CV points on domain (0.9300 → 0.7856) and buys nothing cross-generator (0.285 vs 0.265 raw; encounter 0.165, identical to the kept model). The ceiling probe is decisive in the other direction: even classifiers fed only the gold fact names score 0.9533 CV and collapse to 0.14 on validation — below the 0.17 majority baseline. The gap is therefore in the rendering and the target distribution itself, not in the representation: the gold concepts of the validation renderer do not predict its labels the way the train renderer's do. The "90% not reachable with these models as configured" verdict is confirmed, and the gold-concept arm shows it is not a TF-IDF artefact.

![Figure 9. Cross-generator collapse (same-generator CV/test vs cross-generator validation; 95% CIs)](figures/fig09_collapse.png)

**Figure 9.** Cross-generator collapse: same-generator grouped CV and test accuracy versus cross-generator validation accuracy (clinical domain n = 180 test, n = 100 validation-clean; encounter type n = 900 CV, n = 200 validation). Error bars are 95% bootstrap CIs, audit-computed in Phases 9+10; duplicate-arm values are from the corrected duplicate notebook. This figure is new in Phase 12; neither staged build plotted the collapse.

### 4.2 Evidence-grounded KG extraction

| Split | TP | FP | FN | Precision | Recall | F1 | 95% CI |
|---|---|---|---|---|---|---|---|
| Validation clean | 492 | 203 | 236 | 0.7079 | 0.6758 | 0.6915 | [0.6642, 0.7180] |
| Validation noisy | 462 | 201 | 266 | 0.6968 | 0.6346 | 0.6643 | [0.6355, 0.6921] |
| Challenge clean | 210 | 103 | 116 | 0.6709 | 0.6442 | 0.6573 | [0.6108, 0.7035] |

Per-type F1 on validation clean: conditions 0.625 (TP 75, FP 29, FN 61), symptoms 0.404 (TP 80, FP 120, FN 116), medications 0.9203 (TP 254, FP 2, FN 42), measurements 0.7064 (TP 83, FP 52, FN 17). On validation noisy, medication recall falls 0.8581 to 0.7601 (medication misspellings) while conditions, symptoms and measurements are nearly unchanged. On challenge clean, medications reach precision 1.00 and F1 0.9011 (TP 82, FP 0, FN 18). Evidence grounding is 1.0 by construction (492/492 extracted facts on validation clean carry an exact-substring quote). The distractor trap fires on 14 of 70 distractor names on validation (rate 0.20) and 0 of 24 on challenge (0.00).

Our no-LLM extractor reaches name-only F1 0.6915 (95% CI [0.6642, 0.7180]) at zero API cost, with every extracted fact carrying an exact-substring quote by construction; this grounds the extraction, it does not verify that the extracted fact is true. For reference only, the vendor's fine-tuned Qwen3-4B reaches slot-level lenient F1 0.818 on the same 100 clean validation conversations under a different scoring rule; the two numbers are not comparable.

**Per-type table (beside every KG headline).** Medications F1 0.9203 [0.8942, 0.9437] (TP 254 / FP 2 / FN 42) vs symptoms 0.4040 [0.3399, 0.4677] (TP 80 / FP 120 / FN 116); conditions 0.6250 [0.5614, 0.6848]; measurements 0.7064 [0.6389, 0.7679]. The medication and symptom CIs do not overlap under either extractor definition. The duplicate's guards do not fix symptoms (0.3812 [0.3136, 0.4475]). The mechanism is plain: medications are verbatim distinctive strings; symptoms are paraphrased, negated, hypothetical, family-attributed. The extractor is a verbatim drug-name matcher with a symptom problem, not a general clinical fact extractor — and the micro-F1 headline (0.6915) averages those two very different performances into a single number that describes neither.

![Figure 10. KG extractor per-type F1, clean validation (n = 100 records; name-only definition; 95% bootstrap CIs)](figures/fig10_kg_per_type.png)

**Figure 10.** KG extractor per-type F1 on clean validation dialogue. n = 100 records; canonical name-only definition. Error bars are 95% bootstrap CIs from the final notebook (10,000 resamples, seed 42). The dashed line is the micro-F1 0.6915. This figure is new in Phase 12; neither staged build plotted per-type F1s.

The extractor's recall is capped by the cross-renderer vocabulary shift: 45.3% of validation condition facts and 57.7% of validation symptom facts use names absent from the entire train vocabulary (medications 14.2%, measurements 0.0%). Symptom extraction is the weakest arm (F1 0.404): symptoms are paraphrased in dialogue ("more tired than usual" for fatigue) while medication names are spoken verbatim.

**The extractor is not counterfactually stable and not clinically usable as built.** Extracted KG changes in 22/25 families (canonical definition, gold names change 0/25) and 23/25 (duplicate definition, gold present-names change 6/25); flip detection 2/6, exact match 1/6; attribute-flip families with no extractor change 0/19. The 23/25 attribute flips are invisible in principle to name-only extraction. The 6,847/6,847 exact-substring check verifies that each quote appears in the transcript; it does not verify that an extracted fact is true, asserted, or correctly attributed.

### 4.3 Counterfactual minimal-pair evaluation

Of the 25 challenge families, 23 flip the gold target at attribute level (symptom trend, medication status/action/adherence) and 0 flip at fact-name level under the all-names definition (no family changes the full set of fact names); under the present-fact-names definition, 6 of 25 families change a fact name (w0003, w0005, w0011, w0013, w0019, w0021). 2 families (w0008, w0024) have byte-identical gold targets although their transcripts differ materially. Because there is no name-level flip to detect under the all-names definition, name-level flip detection is 0 of 0 and exact localisation is 0 of 0 under that definition — the test as designed is vacuous, and the honest finding is that the flips are attribute-level, which a name-only extractor cannot see. Under the present-fact-names definition, flip detection is 2 of 6 and exact localisation 1 of 6. The extracted KG changes while the gold name-level KG is unchanged in 22 of 25 families (rate 0.88); it is stable across the pair in only 3 of 25. Two re-renderings of the same scenario mention different clinical names, so a substring extractor's KG moves spuriously. Any future extractor claiming counterfactual sensitivity on this split must extract attributes, not names, and must first survive the 22/25 re-rendering instability.

![Figure 13. Challenge minimal-pair stability (n = 25 families; flip detection 2/6)](figures/fig13_stability.png)

**Figure 13.** Challenge minimal-pair stability. n = 25 families. The extracted KG changes in 22/25 families while gold names change in 0/25 (canonical definition) and in 23/25 while gold present-names change in 6/25 (duplicate definition). Flip detection is 2/6; attribute-flip families with no extractor change are 0/19. Duplicate-definition values are from the corrected duplicate run. This figure is new in Phase 12.

### 4.4 Final predictions (illustrative only)

Best encounter-type model under the corrected CV rule (LinearSVC) on 3 held-out validation records: v0001-clean, true symptom_report, predicted symptom_report, CORRECT; v0009-clean, true escalation, predicted symptom_report, INCORRECT; v0006-clean, true medication_reconciliation, predicted medication_adherence, INCORRECT. 1 of 3 correct (the original kept model, ComplementNB, agrees on all three). Illustrative only — 3 hand-picked records, never quoted as evidence; the two canonical models agree on all three demo records, so the demo cannot distinguish the kept-model change.

### 4.5 Calibration (S5 — executed in the final notebook)

A grouped fit/calibration split of train (720 fit rows, 360 scenarios; 180 calibration rows, 90 scenarios; seed 42, 0 scenario overlap) was used to fit LogReg (C=10, TF-IDF) and calibrate it by Platt sigmoid scaling (a logistic regression fitted on the calibration predicted probabilities) and per-class isotonic regression (renormalised to sum to 1), evaluated on validation (n = 200). Brier is the mean squared error of the probability vector; ECE uses 10 equal-width max-probability bins.

| Task | Method | Validation Brier | Validation ECE |
|---|---|---|---|
| Clinical domain | Uncalibrated | 0.812 | 0.1052 |
| Clinical domain | Platt (sigmoid) | 0.827 | 0.1239 |
| Clinical domain | Isotonic | 1.3086 | 0.5840 |
| Encounter type | Uncalibrated | 0.8938 | 0.0759 |
| Encounter type | Platt (sigmoid) | 0.8898 | 0.0443 |
| Encounter type | Isotonic | 1.0097 | 0.2436 |

Calibration does not transfer. Domain Brier 0.2365 same-generator (OOF, audit-computed) → 0.8324 cross-generator validation for the full-fit model; the 720-fit model used here scores 0.812 uncalibrated. Platt scaling makes domain calibration worse (Brier 0.827, ECE 0.1239); isotonic regression fails badly (Brier 1.3086, ECE 0.584) because 180 calibration rows cannot support per-class isotonic fits. Probabilities must not be used as confidences or triage scores cross-generator. The kept canonical model (LinearSVC) has no probabilities at all; no calibration was performed in either staged build.

![Figure 12. Calibration of domain LogReg probabilities (10 max-probability bins; OOF n = 900, validation n = 200)](figures/fig12_calibration.png)

**Figure 12.** Calibration of the domain LogReg probabilities. 10 equal-width max-probability bins. Same-generator the model is under-confident; cross-generator it is over-confident where it matters (audit-computed: domain validation 0.5–0.6 bin, confidence 0.5337, accuracy 0.2273; challenge 0.5–0.6 bin, confidence 0.5315, accuracy 0.0000, n = 7). No record in validation/challenge reaches max-probability 0.9 or above. This figure is new in Phase 12.

### 4.6 Tuning limits

All canonical models use fixed, untuned settings, and no tuned-SVC comparison exists; the duplicate tunes only LogReg (C sweep 0.7736 / 0.9222 / 0.9319 / 0.9361 / 0.9403). "Best model" means best of the fixed configurations as run only. A C sweep for LinearSVC is listed as future work (§8).

### 4.7 Per-class and subgroup error analysis (S9 — executed in the final notebook)

Per-class precision/recall/F1 with bootstrap CIs on validation (n = 200; per-class n = 22–24, so the CIs are wide and are reported rather than the point estimates), kept model LinearSVC:

| Encounter type | n (true) | Precision | Recall | F1 | F1 95% CI |
|---|---|---|---|---|---|
| escalation | 22 | 0.5385 | 0.3182 | 0.4000 | [0.1739, 0.5946] |
| followup_scheduling | 22 | 0.0526 | 0.0455 | 0.0488 | [0.0000, 0.1579] |
| medication_adherence | 22 | 0.0690 | 0.0909 | 0.0784 | [0.0000, 0.1887] |
| medication_question_or_refill | 22 | 0.1818 | 0.2727 | 0.2182 | [0.0769, 0.3662] |
| medication_reconciliation | 22 | 0.2222 | 0.0909 | 0.1290 | [0.0000, 0.3000] |
| post_discharge_checkin | 22 | 0.1250 | 0.2273 | 0.1613 | [0.0370, 0.2857] |
| results_review | 22 | 0.3158 | 0.2727 | 0.2927 | [0.1081, 0.4681] |
| routine_followup | 22 | 0.0000 | 0.0000 | 0.0000 | [0.0000, 0.0000] |
| symptom_report | 24 | 0.1212 | 0.1667 | 0.1404 | [0.0339, 0.2667] |

The collapse is uniform, not concentrated: routine_followup F1 0.0 for all three top canonical models, and no class exceeds F1 0.40. Encounter accuracy by domain ranges 0.0882 (medication_management) to 0.2353 (chronic_care_coordination, respiratory_followup); by difficulty tier, hard 0.10 (n = 40), moderate 0.1667 (n = 90), routine 0.20 (n = 70).

## 5. The duplicate build as the same-generator arm

The duplicate build (`71-tonicai-clinical-conversations`, first-in-time, 6 Dec 2026 05:48) is the same-generator arm of this paper: it trains and tests inside the train renderer family (grouped 720/180 split inside train) on clinical domain (6 classes) plus the same KG extraction under the guarded definition (§3). Its headline numbers are honest inside that family and meaningless outside it, and every citation of them in this report carries the three companions in the same sentence: the generator-family scope, the cross-generator number, and the exact tie.

**Classification.** A TF-IDF logistic regression (tied exactly with LinearSVC on the held-out test at 0.9556) reaches 0.9403 ± 0.0113 five-fold grouped cross-validation accuracy and 0.9556 accuracy on a held-out test set of 180 conversations from 90 unseen scenarios within the train generator family; the same model scores 0.30 (95% CI [0.21, 0.39]) on validation dialogue rendered by a different model family. Tuned exactly with LinearSVC at 0.9556 (172/180 each; macro-F1 0.9561 vs 0.9562; paired difference 0.0, 95% CI [−0.0222, +0.0222]; the models disagree on only 4/180 test rows and split them 2–2). Tuned test accuracy ranges 0.9111–0.9722 over six split seeds; seed 42 (0.9556) is not the best (seed 0: 0.9722). A 10-seed repeated-split estimation run in Phase 12 gives a tuned-LogReg mean of 0.9489 (sample SD 0.0183, range 0.9111–0.9722) and a LinearSVC mean of 0.9467 (sample SD 0.0153, range 0.9167–0.9667): the headline is one draw from a 6-point seed range, and the two models are tied across seeds as well as at seed 42. The tuning gain over C=1 is +0.0167 (3 rows), bootstrap CI [0.0000, +0.0389] — borderline, lower bound touching zero. The 90% bar is therefore met honestly by three models within the train generator family, with cross-validation and held-out test in agreement; the same models score 0.28–0.30 on cross-generator validation, where the bar is not met.

| Model | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | CV mean | CV std (pop) | Test acc. | Kept |
|---|---|---|---|---|---|---|---|---|---|
| LogisticRegression | 0.9236 | 0.9375 | 0.9375 | 0.9097 | 0.9514 | 0.9319 | 0.0142 | 0.9389 | Yes |
| LinearSVC | 0.9236 | 0.9167 | 0.9444 | 0.9097 | 0.9583 | 0.9306 | 0.0181 | 0.9556 | Yes |
| ComplementNB | 0.8889 | 0.9236 | 0.9444 | 0.9097 | 0.9167 | 0.9167 | 0.0181 | 0.9278 | Yes |
| RandomForest | 0.9097 | 0.8611 | 0.9375 | 0.8889 | 0.8819 | 0.8958 | 0.0260 | 0.8722 | No |
| LogisticRegression, tuned C=10.0 | 0.9375 | 0.9375 | 0.9444 | 0.9236 | 0.9583 | 0.9403 | 0.0113 | 0.9556 | Yes |

The tuned logistic regression (C=10.0, word 1–2 grams) is tied for best with LinearSVC (test 0.9556, macro-F1 0.9562) and is best only by grouped CV (0.9403 vs 0.9306); all numbers are within the train generator family. Per-class test F1 ranges from 0.9412 (post-discharge check-in, recall 0.8889, the weakest class) to 0.9677 (cardiovascular symptom). Training accuracy is 1.0 for logistic regression, LinearSVC, and random forest, and 0.9972 for ComplementNB, against cross-validation means of 0.89–0.94: the TF-IDF models memorise training text.

**Cross-generator collapse (duplicate arm, corrected values).** The tuned 720-row-fit model scores 0.30 on validation clean (n = 100) and 0.29 on validation noisy (n = 100) — a drop of 0.6556 from the held-out test accuracy of 0.9556. (The staged report's 0.28 / 0.6756 came from a mixed-fit CSV: CV/test from 720-row fits, validation from the 900-row refit. The corrected values use the same 720-row-fit models for every column; the 900-row refit scores 0.28 / 0.29 as a separate robustness line.) Per-domain validation-clean accuracy (tuned 720-row-fit model): post-discharge check-in 0.4706, respiratory follow-up 0.5294, cardiovascular symptom 0.3125, cardiometabolic follow-up 0.25, chronic care coordination 0.1176, medication management 0.1176. Token coverage is high (0.9652 of validation tokens, 0.6769 of word types, computed in-notebook), but this does not rule out a vocabulary problem: 45.3% of validation condition facts and 57.7% of symptom facts use names absent from the entire train vocabulary, and the TF-IDF vocabulary overlap is 0.181 — the collapse is at the fact-name and phrasing level, not the token level. The failure is symmetric: training on validation and testing on train clean gives 0.2733 (ComplementNB) and 0.2867 (logistic regression, C=1.0). The range across the two directions is 0.27–0.29.

**Split disclosure.** The duplicate's GroupShuffleSplit is unstratified (it ignores the label): the test set is skewed 42/36/30/28/24/20 vs 30 each stratified. A like-for-like stratified grouped arm gives tuned LogReg test 0.9556 (identical — the skew costs ~0 on the headline), LinearSVC 0.9444 (−0.0111), LogReg C=1 0.9500; balanced test accuracy 0.9616 > plain 0.9556. A disclosure defect, not a results defect.

**Noise robustness.** ASR-style noise has no measurable effect on the domain classifier: held-out test accuracy is 0.9556 on clean and 0.9556 on production-like transcripts (n = 90 each), with zero prediction disagreements across the 90 paired scenarios. The validation clean-versus-noisy gap is likewise negligible (0.30 versus 0.29).

**KG extraction (duplicate definition).** On validation clean, micro precision 0.6777, recall 0.6829, F1 0.6803 (450 true positives, 214 false positives, 209 false negatives); 95% CI [0.6506, 0.7090] (audit-computed). Medications are extracted almost perfectly (precision 0.9961, recall 0.8581, F1 0.9220), measurements respectably (F1 0.7039), conditions poorly (F1 0.5085), and symptoms worst (precision 0.3557, recall 0.4107, F1 0.3812, with 125 false positives). On validation noisy, micro F1 falls to 0.6507 [0.6199, 0.6806], driven by medication recall dropping from 0.8581 to 0.7601 as misspellings break exact matching. On challenge clean, micro F1 is 0.6431 [0.5900, 0.6923], with medications again strongest (F1 0.9011, precision 1.0000). The distractor trap rate is 0.0714 on validation (5 of 70 distractor facts wrongly extracted) and 0.0 on challenge (0 of 24). Every extracted fact carries an evidence quote verified as an exact substring: 664 of 664 on validation clean, 632 of 632 on validation noisy, and 302 of 302 on challenge clean (1,598 of 1,598). The negation guard uses the markers "no ", "not ", "denies ", "denied ", "without ", "never ", "no signs of ", "don't have ", "doesn't have ", "didn't have " (as written in the code), with a family-mention guard for conditions.

**Minimal-pair challenge (duplicate definition).** Only 6 of the 25 families change a fact name (present-fact-names definition); the other 19 flip only an attribute (trend, status, severity, or adherence) of an existing fact — under the attribute-level definition, 23 of 25 families flip an attribute; under the all-names definition, 0 of 25 change a fact name. On the 6 name-changing families, the extractor detects every flipped name in 2 (rate 0.3333), matches the exact change in 1 (rate 0.1667), and adds a mean of 0.67 spillover facts per family. On the 19 attribute-flip families, where the correct name-set change is none, the extractor shows no change in 0 of 19. Its output therefore changes under re-rendering even where the ground truth does not: the extracted knowledge graph is not counterfactually stable, and the minimal-pair challenge as a name-level test is not passed. The extractor changes in 23/25 families overall under the duplicate definition.

**Data notes (duplicate arm, corrected).** Medication frequencies range 18–48 across the 63 medications (41/63 below 44), not "nearly flat at 44–48"; insulin glargine is the most frequent (48). Fatigue is the most frequent present symptom (356 of 900 train records), hypertension the most frequent present patient condition (128). The most frequent measurements are peak flow, haemoglobin A1c, and blood pressure (108 each). Speaker percentages include the clinician role (0.27%, 82 utterances). The "most confusable pair" is not unique: four pairs tie at 2 errors. The duplicate demo (2 of 3 correct on held-out test samples) is illustrative only, n = 3. All numbers in this section are taken from the executed corrected duplicate notebook outputs and the two CSV files (`results_summary_duplicate.csv`, `extraction_results_duplicate.csv`); token coverage (0.9652 / 0.6769) and the reverse check (0.2867 / 0.2733) are now computed in-notebook. The minimal-pair and cross-generator evaluations reported here are, to our knowledge, the first measurements of this kind on this dataset; neither build has been published on Kaggle (Code-tab check pending).

**Duplicate-arm figures.** All 10 duplicate figures are embedded below at 300 dpi with figure numbers, captions and n.

![Duplicate arm, Figure D1. Clinical domain distribution (train split, n = 900 records)](figures/dup_fig01_domain_distribution.png)

**Figure D1.** Clinical domain distribution in the train split. n = 900 train records.

![Duplicate arm, Figure D2. Encounter type distribution (train split, n = 900 records)](figures/dup_fig02_encounter_distribution.png)

**Figure D2.** Encounter type distribution in the train split. n = 900 train records.

![Duplicate arm, Figure D3. Utterance counts (15 bins per panel; n = 900 train, 200 validation, 100 challenge)](figures/dup_fig03_utterance_counts.png)

**Figure D3.** Utterance counts per conversation by split. n = 1,200 records. Each panel uses 15 bins, so bin edges differ between panels.

![Duplicate arm, Figure D4. Transcript word counts (20 bins per panel; n = 900 train, 200 validation, 100 challenge)](figures/dup_fig04_transcript_word_counts.png)

**Figure D4.** Transcript word counts by split. n = 1,200 records. Each panel uses 20 bins, so bin edges differ between panels.

![Duplicate arm, Figure D5. Most frequent present symptoms (train split, n = 900; top 12 shown)](figures/dup_fig05_symptom_frequency.png)

**Figure D5.** Most frequent present symptoms in the train split. n = 900 train records. Top 12 shown; the cut-off is arbitrary where counts tie (chest pain 84 shown, increased thirst 84 excluded).

![Duplicate arm, Figure D6. Most frequent present conditions (train split, n = 900; top 12 shown)](figures/dup_fig06_condition_frequency.png)

**Figure D6.** Most frequent present patient conditions in the train split. n = 900 train records. Top 12 shown.

![Duplicate arm, Figure D7. Most frequent medications (train split, n = 900; top 15 shown)](figures/dup_fig07_medication_frequency.png)

**Figure D7.** Most frequent medications in the train split. n = 900 train records. Top 15 shown; an 18-way tie at 44 means 11 of 18 tied names are shown.

![Duplicate arm, Figure D8. ASR-style noise features (production_like train rows, n = 450)](figures/dup_fig08_noise_features.png)

**Figure D8.** ASR-style noise features in production_like train rows. n = 450 production_like train rows.

![Duplicate arm, Figure D9. Grouped CV accuracy by model (n = 720 rows; tuned LogReg C=10 bar included; error bars: pop. std)](figures/dup_fig09_cv_comparison.png)

**Figure D9.** Five-fold grouped cross-validation accuracy by model. n = 720 modelling-train rows, 360 scenarios. The staged figure's y-axis was truncated at 0.5, the tuned model CV 0.9403 was absent, and the error bars were unlabeled; all three are fixed here. The tuned LogReg bar (C=10, CV 0.9403 ± 0.0113) is computed in the same cell; error bars are the population standard deviation (NumPy ddof=0).

![Duplicate arm, Figure D10. Confusion matrix, held-out test (n = 180; tuned LogReg C=10, 172/180 correct)](figures/dup_fig10_confusion_matrix.png)

**Figure D10.** Confusion matrix on the held-out test set. n = 180 conversations, 90 unseen scenarios; tuned LogReg C=10, 172/180 correct, tied exactly with LinearSVC. Cell counts (verified by refit): [[26,0,0,2,0,0],[0,30,0,0,0,0],[0,0,20,0,0,0],[0,0,2,40,0,0],[0,2,0,0,32,2],[0,0,0,0,0,24]].

## 6. The 90% verdict

90% is NOT reached cross-generator with these models as configured (best multi-class bootstrap upper bound 0.49, difficulty tier; best domain upper bound 0.33); it IS reached same-generator only (duplicate test CI [0.9222, 0.9833]). Reaching 0.90 cross-generator would require a different approach (renderer-invariant features, training data from more than one renderer family, attribute-level KG extraction with a stability criterion first). The sole accuracy whose CI crosses 0.90 is binary escalation (0.88, CI [0.835, 0.925]), an artefact of the 0.84 majority baseline; it does not meet 90% as a useful classifier. Best classifier validation accuracy 0.88 is the escalation model, only 0.04 above its 0.84 majority baseline, with F1 0.40. Best multi-class validation accuracy 0.42 (difficulty tier) — below its 0.45 majority baseline. Best KG extraction F1 0.6915 (validation clean). The kept model is LinearSVC for encounter type (validation 0.165, 95% CI [0.115, 0.220]; 5-fold grouped CV 0.5267 ± 0.0226, OOF 95% CI [0.4933, 0.5589]) alongside the KG extractor; all 12 tried-model rows are kept in `results_summary.csv`. Nothing was forced: the numbers are what the cross-generator split gives.

## 7. Limitations

- Small and fully synthetic: 600 scenarios, no real patients, no real consultations. A clinical reviewer will rightly ask whether the dialogue patterns resemble real encounters; this work audits the generator's design instead of assuming realism. Fully synthetic dialogue. Performance on real clinical dialogue is unknown and no clinical use is claimed.
- The KG framing is constructed (flat transcript plus JSON target), not a native graph; there are no gold edges beyond the target's flat fact lists.
- The cross-generator gap dominates everything: train accuracy 1.0, within-train CV 0.52, validation 0.20 for the same encounter-type task. TF-IDF features are renderer-bound; the controlled-vocabulary extractor transfers better but still loses recall to the vocabulary shift (57.7% of validation symptom names unseen in train).
- The challenge split's "one clinical fact flipped" guarantee fails for 2 of 25 families (identical gold targets) and the flips are attribute-level, so the counterfactual test in its name-level form is vacuous.
- The dataset card's utterance range (18–46) and six-role list do not match the files (validation/challenge go to 14 utterances; a seventh `clinician` role appears outside train).
- The vendor cookbook already publishes LLM extraction scores on this exact dataset (§1); this work's novelty is the classical-ML method, the KG-plus-grounding evaluation, the counterfactual evaluation, and the generator audit — not the dataset itself.
- Download count is not asserted: the round-2 hunt recorded 249 downloads while a later Hub listing showed 190; the discrepancy is unresolved and the count is not used anywhere in the analysis.
- Only two renderer families exist in this data — no third family can be conjured from disk, so the collapse cannot be proven a renderer-family property (only an A→B pair effect) without S2. Two renderer families only. Whether the collapse generalises to a third renderer family is unknown.
- Attribute flips are invisible in principle to name-only extraction — the 23/25 attribute flips cannot be detected by any threshold tuning of the current extractor; only a new extractor (S4) fixes this. Name-only extraction cannot detect attribute-level flips (23/25 families); flip detection 2/6 is a property of the method, not a tuning failure.
- 90% is not reachable cross-generator with these models as configured — the gaps to 0.90 are 0.41–0.65 points (best multi-class upper bound 0.49), not a matter of a better seed or a wider CI.
- The kept canonical model cannot be made significantly above the majority baseline by rewording — LinearSVC 0.165 vs 0.12 majority, difference CI [−0.005, +0.100] includes zero; the discarded ComplementNB is the one above baseline. The ranking is a CV-rule outcome.
- Challenge gold targets w0008 and w0024 are byte-identical although their transcripts differ materially, and 0/19 attribute-flip families show no extractor change — dataset properties, not fixable defects; the minimal-pair test's power is bounded by them.
- The seed-fragile ranking (10-seed wins 6/3/1/0; 6-seed wins 3/2/1; every paired CI includes zero); the exact tie (172/180 each); the kept model not beating the majority baseline; the uncalibrated probabilities and the kept model's lack of them; the KG instability as a limitation governing the abstract.
- No neural comparator: no neural model was trained in either build — no fine-tuned transformer, no LLM extraction arm under the same scoring rule. The paper can say classical models collapse cross-generator, but it cannot say whether the collapse is a classical-model property or a dataset property, and it cannot place its 0.6915 KG F1 against any neural extractor scored the same way (the vendor's 0.818 is under a different rule).
- Single fixed split per build for the headline numbers (mitigated, not removed, by the 10-seed estimations in §4.1.1 and §5); demos are n = 3 convenience samples, labelled illustrative only.
- The test set was already spent on selection in the staged builds (the C-01/D-01 corrections change the selection rule and the CSV provenance, but the headline test numbers reuse the same split); no new held-out data exists.

## 8. Attribute-level KG design (S4 — design only, not executed) and future work

The KG claim in this paper is dropped to a diagnostic finding: the extractor as built is a name-only matcher whose headline F1 averages a 0.9203 drug-name matcher with a 0.404 symptom extractor, and it is not counterfactually stable. The attribute-level extractor (S4) was not executed in this phase; its design is recorded here so a later phase can run it without re-designing.

**S4 design.** Extend the extractor to attributes (symptom trend/severity, medication status/action/adherence, condition assertion/temporality) with the same substring-plus-guard mechanism plus attribute-value matching: for each extracted fact name, search the surrounding utterance window for the attribute's value tokens (e.g. trend words worsening/stable/improving; medication status words current/stopped/held/planned; adherence words adherent/not_taking/missed_doses) and attach the matched value, or "unstated" when no value token appears. Evaluate (i) attribute-level F1 on validation-clean, (ii) flip detection on the 23 attribute-flip families, (iii) re-rendering stability (extracted KG change rate) *before* flip detection — a flip-detection rate is only interpretable conditional on stability. Success criterion stated in advance: stability ≥ 20/25 no-change on attribute-flip families *and* flip detection ≥ 0.5. The gold attribute sets needed for scoring already exist in the final notebook's challenge cell (`gold_attr_set`: conditions by name/assertion/temporality/experiencer; symptoms by name/assertion/severity/onset/duration/trend/location; medications by name/dose/unit/route/frequency/status/action/adherence; measurements by name/value/unit).

**Other future work.** S2 third renderer family evaluation (render or obtain the same 600 scenarios with a third model family; train on A, test on B and C; train on B, test on A and C — the single most decisive experiment for the collapse claim; not executable in this audit, no third renderer family exists on disk). S7 real-dialogue spot check (a small consented de-identified real-dialogue sample, or ACI-Bench / MTS-Dialog scored with the same extractor and classifiers, to bound transfer, not to claim it; no real-dialogue data is on disk). N1 neural comparator arm (fine-tuned transformer classifier + LLM extraction arm under the same scoring rules). N2 tuning sweep for LinearSVC and the other canonical models. N3 stratified grouped split as the duplicate's primary split. N4 clinician reader study on KG errors. N5 noise-robustness figure (the duplicate's 0 disagreements/90 pairs and the canonical val-noisy KG F1s are reported but unplotted). N6 verify the 2026 clinical counterfactual-fragility study and BioCOMPS before citing — both were not verified to citable standard and are not in the approved reference set, so they stay uncited.

## 9. Reproducibility

Final notebook `71-final.ipynb`: 46 code cells, 0 markdown cells, 0 comments, 0 docstrings, executed from scratch in a clean kernel (execution counts 1–46 sequential, 0 errors, 486.9 s; attempt 1 failed in the calibration cell on a removed scikit-learn `cv="prefit"` option and a group-counted split size — fixed by manual Platt/isotonic calibration and a 90-scenario calibration split — attempt 2 succeeded; attempt 3 re-ran from scratch after the figure titles were wrapped to two lines so no title is clipped). The executed copy `71-final-executed.ipynb` carries the 13 saved 300-dpi figures as inline images. Duplicate-arm notebook `71-alt-final.ipynb`: 36 code cells, 0 markdown, 0 comments, 0 docstrings, executed from scratch (counts 1–36, 0 errors, 261.1 s; attempt 2 re-ran from scratch after the same title fix). Data: the 3 downloaded Parquet files under `data/hf/` (canonical) and `data/` (duplicate, byte-identical files). All models fit on train only; validation and challenge are never trained on. `results_summary.csv` holds all 12 tried-model rows with CV columns for the kept model plus a `provenance` column; `results_summary_duplicate.csv` holds the 5 duplicate-arm rows plus a `provenance` column. Note: the KG rows in `results_summary.csv` carry name-only F1 in the `validation_accuracy` / `challenge_accuracy` columns (accuracy is undefined for an extraction task). The original notebooks, reports, figures and CSVs were verified unchanged by md5 before and after the runs (canonical 41/41, duplicate 28/28). Nothing has been submitted or published anywhere.

## References

1. Tonic.ai (publisher). Hugging Face dataset `TonicAI/synthetic_clinical_conversations` — "Synthetic Clinical Conversations" — no paper (page text fetched in the audit, crawled 23 Nov 2026; on-disk card read from disk; licence "Apache-2.0" in the card only — not confirmed from the fetched page text). https://huggingface.co/datasets/TonicAI/synthetic_clinical_conversations
2. Tonic.ai (vendor cookbook). GitHub `TonicAI/cookbooks`, `fabricate_transcripts_fireworks_sft.ipynb` — "Zero-label fine-tuning with synthetic conversations" (repo page + raw notebook text fetched in the audit; repo created 2026-07-29; notebook run 2026-07-30; results table read from the raw file). https://github.com/TonicAI/cookbooks (notebook: fabricate_transcripts_fireworks_sft.ipynb)
3. Tonic.ai (vendor cookbook). GitHub `TonicAI/cookbooks`, `textual_deid_fireworks_sft.ipynb` — "Safely fine-tuning with sensitive data" (tonic.ai cookbook page text retrieved; uses `TonicAI/synthetic_clinical_notes`). https://www.tonic.ai/cookbooks/llm-fine-tuning-on-sensitive-data
4. Wang, Junda; Yao, Zonghai; Yang, Zhichao; Zhou, Huixue; Li, Rumeng; Wang, Xun; Xu, Yucheng; Yu, Hong. 2024. Findings of ACL 2024, pp. 15183–15201 — "NoteChat: A Dataset of Synthetic Patient-Physician Conversations Conditioned on Clinical Notes". https://doi.org/10.18653/v1/2024.findings-acl.901
5. Ben Abacha, Asma; et al. 2023. EACL 2023 — "An Empirical Study of Clinical Note Generation from Doctor-Patient Encounters" (MTS-Dialog dataset, 1,700 dialogues). https://aclanthology.org/2023.eacl-main.168/ (proceedings volume; paper DOI not verified — cited via Anthology ID)
6. Yim, Wen-wai; Fu, Yujuan; Ben Abacha, Asma; Snider, Neal; Lin, Thomas; Yetisgen, Meliha. 2023. Scientific Data 10, 586 — "ACI-BENCH: a Novel Ambient Clinical Intelligence Dataset for Benchmarking Automatic Visit Note Generation". https://doi.org/10.1038/s41597-023-02487-3
7. Ben Abacha, Asma; Yim, Wen-wai. 2023. Proc. 5th Clinical NLP Workshop — "Overview of the MEDIQA-Chat 2023 Shared Tasks on the Summarization & Generation of Doctor-Patient Conversations". https://aclanthology.org/2023.clinicalnlp-1.52.pdf
8. Du, Nan; Wang, Mingqiu; Tran, Linh; Li, Gang; Shafran, Izhak. 2019. Proc. EMNLP-IJCNLP 2019 — "Learning to Infer Entities, Properties and their Relations from Clinical Conversations" (R-SAT). https://arxiv.org/abs/1908.11536 (arXiv ID verified; ACL DOI not verified — cited via arXiv ID)
9. Tran, Linh; et al. 2019. Proc. ACL 2019 — "Extracting Symptoms and their Status from Clinical Conversations" (abstract read; pages not verified — cited without them). (No DOI/URL verified)
10. Arora, Rahul K.; Wei, Jason; Soskin Hicks, Rebecca; Bowman, Preston; Quiñonero-Candela, Joaquin; Tsimpourlas, Foivos; Sharman, Michael; Shah, Meghan; Vallone, Andrea; Beutel, Alex; Heidecke, Johannes; Singhal, Karan. 2025. arXiv — "HealthBench: Evaluating Large Language Models Towards Improved Human Health". https://arxiv.org/abs/2505.08775
11. Fajardo V., Diego; Proniakin, Oleksii; Gruber, Victoria-Elisabeth; Marinescu, Razvan. 2025. arXiv — "MedPI: Evaluating AI Systems in Medical Patient-facing Interactions". https://arxiv.org/abs/2601.04195
12. Gong, Lecheng; Fang, Weimin; Yang, Ting; Tao, Dongjie; Guo, Chunxiao; Wei, Peng; Xie, Bo; Guan, Jinqun; Chen, Zixiao; Shi, Fang; Gu, Jinjie; Liu, Junwei. 2026. arXiv — "MedDialogRubrics: A Comprehensive Benchmark and Evaluation Framework for Multi-turn Medical Consultations in Large Language Models". https://arxiv.org/abs/2601.03023
13. Hu, Hebin; Dai, Renke; Tan, Ah-Hwee; Kang, Yilin. 2026. Proc. AAMAS 2026 — "Synthesis and Evaluation of Long-term History-aware Medical Dialogue" (MediLongChat). https://arxiv.org/abs/2605.19766
14. BN, Suhas; Sherrill, Andrew; Arriaga, Rosa I.; Wiese, Christopher; Abdullah, Saeed. 2025. NeurIPS 2025 Datasets & Benchmarks — "Thousand Voices of Trauma: A Large-Scale Synthetic Dataset for Modeling Prolonged Exposure Therapy Conversations". https://arxiv.org/abs/2504.13955
15. Zhang, Donghua; Wang, Zizheng; Dong, Ze; Feng, Yiding; Qian, Siyu. 2026. arXiv — "MedGraph: Maintaining Patient State with Graph Memory for Long-Term Medical Dialogue". https://arxiv.org/abs/2611.08433
16. Chapman, Wendy W.; Bridewell, Will; Hanbury, Paul; Cooper, Gregory F.; Buchanan, Bruce G. 2001. Journal of Biomedical Informatics 34(5), 301–310 — "A simple algorithm for identifying negated findings and diseases in discharge summaries" (NegEx). https://doi.org/10.1006/jbin.2001.1029
17. Yang, An; et al. (Qwen Team). 2025. arXiv — "Qwen3 Technical Report". https://arxiv.org/abs/2505.09388
18. OpenAI. 2025. gpt-oss-120b / gpt-oss-20b open-weight release, 5 Aug 2025 (secondary write-ups only — model card not fetched; cited for the release date and the vendor anchor's model identity only). https://simonwillison.net/2025/Aug/5/gpt-oss/
19. Hu, Edward J.; Shen, Yelong; Wallis, Phillip; Allen-Zhu, Zeyuan; Li, Yuanzhi; Wang, Shean; Wang, Lu; Chen, Weizhu. 2021. arXiv — "LoRA: Low-Rank Adaptation of Large Language Models". https://arxiv.org/abs/2106.09685
20. Shumailov, Ilia; Shumaylov, Zakhar; Zhao, Yiren; Papernot, Nicolas; Anderson, Ross; Gal, Yarin. 2024. Nature 631, 755–759 — "AI models collapse when trained on recursively generated data". https://doi.org/10.1038/s41586-024-07566-y
21. Arumugam, Vishalakshi; Schumacher, Dan; Rammouz, Veronica; Nourbakhsh, Erfan; Gonzalez Guerrero, Enrique; Davis, Jeremy; Rios, Anthony. 2026. arXiv — "Understanding Clinical Cognitive Dialogues Using Large Language Models". https://arxiv.org/abs/2609.34125
22. Tonic.ai (publisher). Hugging Face dataset `TonicAI/synthetic_clinical_notes` — no paper (cookbook page text only; the dataset behind the vendor's clinical-notes cookbook, reference 3). https://huggingface.co/datasets/TonicAI/synthetic_clinical_notes

## Submission status

**NOT SUBMITTED.** Target venue: *Journal of Biomedical Informatics* (Elsevier, ISSN 1532-0464) — precedent for this kind of work published there: "DR.BENCH: Diagnostic Reasoning Benchmark for Clinical Natural Language Processing" (Gao et al., *J. Biomed. Inform.* 2023, 138, 104286, DOI 10.1016/j.jbi.2023.104286). Fallback: *JAMIA* (Oxford, ISSN 1067-5027) — precedent: "Are synthetic clinical notes useful for real natural language processing tasks" (Li et al., *JAMIA* 2021, DOI 10.1093/jamia/ocab112). Stretch: *npj Digital Medicine* (Nature Portfolio, ISSN 2398-6352) — precedent: "AgentClinic: a multimodal benchmark for tool-using clinical AI agents" (Schmidgall et al., *npj Digit. Med.* 2026, 9, 499, DOI 10.1038/s41746-026-02674-7) — only after S2 and S4 exist. (These venue-fit papers are cited inline here as venue evidence only; they are not in the numbered References list, which is drawn only from the Phase 4 approved set.) No manuscript has been submitted anywhere. The user's ruling on which 71 folder is canonical is still pending; this paper follows the audit's evidence-based recommendation (canonical build, duplicate as the same-generator arm). The Kaggle Code-tab live check and the licence live check (P2-1) are still pending and are residuals for Phase 22.
