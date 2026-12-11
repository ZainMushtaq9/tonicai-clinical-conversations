# Phase 2 — Dataset Authenticity & Quality Audit — Project 71: TonicAI Synthetic Clinical Conversations (BOTH builds)

- **Date:** 9 Dec 2026 (audit run 9 Dec 2026, ~01:25–01:40 PKT)
- **Auditor:** Phase 2+3 worker (parent coordinator 0eb536b7)
- **Project folders:**
  - Canonical: `~/workspace/kaggle-original/71-tonic-clinical-conversations/` (37-cell notebook, delivered build)
  - Duplicate: `~/workspace/kaggle-original/71-tonicai-clinical-conversations/` (36-cell notebook, earlier parallel build)
- **Dataset:** Hugging Face `TonicAI/synthetic_clinical_conversations` ("Synthetic Clinical Conversations"), 1,200 records / 600 scenarios, synthetic multi-party clinical dialogue with structured encounter records
- **Method:** independent recomputation from disk with `working/71/phase2_audit.py` (pandas + NumPy + scikit-learn, ~12 s; no download — the Parquet files were already on disk in both folders). Full numeric output: `working/71/phase2_audit_results.json` (181 keys), log `working/71/phase2_audit_log.txt`. The two builds' Parquet files were compared by md5 before any counting. The Hugging Face dataset page text was fetched 9 Dec 2026 (page crawled 23 Nov 2026) and compared with the on-disk dataset card. No live browser was available to this worker, so the page's licence badge could not be viewed directly (see P2-1).
- **Verdict — CANONICAL: PASS WITH QUALIFICATIONS. Verdict — DUPLICATE: PASS WITH QUALIFICATIONS.** The two builds use byte-identical dataset files, and every dataset count in both reports reproduces exactly from disk — with two exceptions, both in the canonical build's report text (P2-2, P2-3), and one shared provenance gap (P2-4: the duplicate's 96.55% token-coverage number and reverse-check numbers have no in-notebook computation). No fabrication was found in any dataset count in either build.

## 1. The two builds use the SAME dataset files — verified by md5

| File | Canonical (data/hf/data/) | Duplicate (data/) | md5 |
|---|---|---|---|
| train parquet | `train-00000-of-00001.parquet` 7,599,387 B | `train.parquet` 7,599,387 B | `d1103feb2ca4879e03889b8ccf14ff93` — identical |
| validation parquet | `validation-00000-of-00001.parquet` 2,081,669 B | `validation.parquet` 2,081,669 B | `a34805281b38fe7457cd3c3262b3a70e` — identical |
| challenge parquet | `challenge-00000-of-00001.parquet` 849,939 B | `challenge.parquet` 849,939 B | `bc99e5b372e84aed4454006dd385f59e` — identical |

Only the file names differ (the canonical keeps the Hub file names; the duplicate renamed them). The duplicate's `data/README.md` is byte-identical in content to the canonical's `data/hf/README.md` (the Hub dataset card, front matter `license: apache-2.0`). The canonical folder additionally carries the Hub cache metadata (`data/hf/.cache/`, `.gitattributes`, `trees/*.json` commit `c25341c4…`). **There is no dataset difference between the builds. The 0.52-vs-0.93 headline gap is not a data difference** — it is a task/split difference, investigated in Phase 3 §6.

## 2. Reproduction summary — every published count verified exactly (both builds)

Both notebooks compute the same EDA numbers from the same files, so one recomputation covers both. Every row below was recomputed independently in `phase2_audit.py`; "Match" means the recomputation equals the number as stated in **both** reports/notebooks (where the two state the same number) — divergences are flagged in §3/§8.

| Claim (report / notebook) | Independent recomputation | Match |
|---|---|---|
| 1,200 records / 600 scenarios; train 900/450, validation 200/100, challenge 100/50 | Same | ✅ exact |
| 13 columns: example_id, scenario_id, variant, transcript, utterances, target, evidence, clinical_domain, encounter_type, difficulty_tier, distractor_names, omitted_names, noise_features | Same, all three splits | ✅ exact |
| 0 missing cells in every split; 0 duplicate example_ids; 0 duplicate scenario+variant; 0 empty transcripts | Same | ✅ exact |
| 0 duplicate transcripts within each split AND across all splits (exact and whitespace-normalised); 0 shared transcript heads (first 200 chars) between train and validation/challenge | Same (0 / 0 / 0 / 0) | ✅ exact |
| Scenario overlap 0 in all three pairs; 2 records per scenario in every split | Same | ✅ exact |
| Variants train 450 clean / 450 production_like; validation 100/100; challenge 50/50 | Same | ✅ exact |
| Clinical domains train 156/156/156/144/144/144; validation 34×4 + 32×2; challenge 20 + 16×5 | Same | ✅ exact |
| Encounter types train 108×4, 96×3, 84; validation 24 + 22×8; challenge 12×6, 8×2 | Same | ✅ exact |
| Difficulty train 360/360/180; validation 90/70/40; challenge 40/40/20 | Same | ✅ exact |
| Utterances per conversation train 18–46 mean 27.3 median 28.0; validation 14–29 mean 21.45 median 23.0; challenge 14–25 mean 20.56 median 21.5 | Same | ✅ exact |
| Transcript chars train 2,429–8,509 mean 4,420.2; validation 3,111–7,793 mean 4,848.8; challenge 2,681–6,286 mean 3,965.6 | Same | ✅ exact |
| Transcript words train 391–1,539 mean 767.7; validation 532–1,350 mean 841.4; challenge 437–1,033 mean 683.2 | Same | ✅ exact |
| Per-variant words: train clean 765.0 / noisy 770.5; validation clean 838.6 / noisy 844.2; challenge clean 679.6 / noisy 686.8 | Same | ✅ exact |
| Speaker roles all splits: patient 15,064, nurse 4,214, care_coordinator 3,998, physician 3,758, advanced_practice_clinician 3,384, family_caregiver 416, clinician 82; total 30,916 utterances | Same | ✅ exact |
| `clinician` role 82 utterances, 0 in train (48 validation + 34 challenge) | Same | ✅ exact |
| 1 empty utterance of 30,916 (duplicate only) | Same | ✅ exact |
| Target fact means train 2.14 / 3.29 / 2.76 / 0.95 / 2.49 / 0.16; validation 1.37 / 1.96 / 2.96 / 1.00 / 1.89 / 0.16; challenge 1.52 / 2.00 / 2.00 / 1.00 / 1.00 / 0.32 | Same | ✅ exact |
| Fact ranges train: conditions 0–5, symptoms 1–5, medications 1–4, measurements 0–2, follow_up 1–3, escalation 0–1 | Same | ✅ exact |
| Train-only vocabulary 129 names: conditions 32, symptoms 24, medications 63, measurements 10 | Same (identical name lists) | ✅ exact |
| Condition assertions train present 1,640 / suspected 216 / resolved 70; temporality current 1,520 / historical 406; experiencer patient 1,734 / family_member 192 | Same | ✅ exact |
| Symptom assertions train present 2,472 / absent 492; severity mild 646 / severe 490 / moderate 448 / unstated 1,380; trend worsening 534 / stable 526 / improving 576 / unstated 1,328 | Same | ✅ exact |
| Medication status current 1,954 / stopped 74 / unknown 140 / held 90 / planned 84 / historical 142; action none 754 / decrease 438 / refill 422 / continue 326 / increase 296 / hold 90 / start 84 / stop 74; adherence adherent 1,040 / not_taking 564 / unknown 452 / missed_doses 428; route oral 2,144 / inhaled 162 / injection 178; frequency once daily 1,500 / twice daily 450 / as needed 154 / at bedtime 178 / once weekly 92 / three times daily 72 / with meals 38 | Same | ✅ exact |
| Follow-up actions referral 414 / monitoring 402 / lab_order 390 / appointment 312 / lifestyle 318 / medication_change 408; committed 1,680 true vs 564 false (74.87%); responsible_party null 432 of 2,244 | Same | ✅ exact |
| Escalation prevalence train 144/900 (0.16), validation 32/200 (0.16), challenge 32/100 (0.32); distinct flag combos validation 5, challenge 8 | Same (train combos: see P2-3) | ✅ except P2-3 |
| Evidence quotes 5,427/5,427 train + 1,004/1,004 validation + 416/416 challenge = 6,847/6,847 exact substrings (rate 1.0) | Same | ✅ exact |
| Evidence per record (all records): train mean 6.03 max 17, validation 5.02 max 12, challenge 4.16 max 9; zero-evidence rows 450 / 100 / 50 = exactly the noisy rows | Same | ✅ exact (but see P2-2 — the canonical report mislabels these as "per clean record") |
| Evidence per CLEAN record: train mean 12.06 (6–17), validation 10.04 (7–12), challenge 8.32 (8–9); 0 zero-evidence clean rows | Same — matches the DUPLICATE's report §2 exactly | ✅ exact |
| Noise features train filler 450 / homophone 444 / lowercased 450 / med_misspelling 234 / punctuation_loss 450 / repeated_phrase 364 / word_deletion 450 / speaker_label_swap 127; validation 100/94/100/53/100/76/98/23; challenge 50/43/50/23/50/38/50/13; noisy rows 600 total | Same | ✅ exact |
| Noisy train transcripts fully lowercased 0 of 450 (all 450 contain uppercase — speaker labels and proper nouns stay capitalised; first noisy transcript has 216 uppercase chars) | Same | ✅ exact |
| Distractor records train 168/900, validation 128/200, challenge 48/100; omitted train 166/900, validation 32/200, challenge 0/100; train distractor entries 168 across 12 distinct names (kidney stones 22, gallstones 22, carpal tunnel syndrome 22, plantar fasciitis 16, sciatica 16, shingles 14, psoriasis 14, colon cancer 12, cellulitis 10, migraine 8, +2) | Same | ✅ exact |
| Distractor trap exposure (train): all 168 distractor facts mentioned in their transcripts (rate 1.0) | Same (168/168) | ✅ exact |
| Fatigue most frequent present symptom: 356 items in 356 train records | Same (items = records — no record lists fatigue twice) | ✅ exact |
| Hypertension most frequent present patient condition 128; insulin glargine most frequent medication 48 | Same | ✅ exact |
| Challenge families 25; differing-section histogram (symps,meds) 4, (meds) 2, (symps) 6, (conds) 3, (symps,meas) 4, (fu) 2, () 2, (symps,fu) 1, (symps,meds,meas) 1 | Same | ✅ exact |
| Identical gold targets w0008, w0024 (full JSON identical, transcripts differ) | Same | ✅ exact |
| Unseen-in-train vocab: validation conditions 124/274 = 0.453, symptoms 226/392 = 0.577, medications 84/592 = 0.142, measurements 0/200 = 0.0; challenge 72/152 = 0.474, 104/200 = 0.52, 36/200 = 0.18, 0/100 = 0.0 | Same | ✅ exact |
| TF-IDF vocabulary: train 8,000 features; train/validation overlap 0.181 | Same | ✅ exact |
| Duplicate's grouped split replay (GroupShuffleSplit 0.2, seed 42): train 720 rows / 360 scenarios, test 180 rows / 90 scenarios, 0 scenario overlap; test class counts medication_management 42, post_discharge 36, cardiovascular 30, cardiometabolic 28, respiratory 24, chronic 20 | Same | ✅ exact |
| Domain × difficulty crosstab (duplicate cell 7) and domain × encounter crosstab (duplicate cell 23) | Same (e.g. cardiometabolic 108/144 hard; respiratory 134/156 routine; medication_management usually results_review 74; respiratory usually symptom_report 72) | ✅ exact |

## 3. Source, organisation, and provenance

- **Source:** Hugging Face dataset `TonicAI/synthetic_clinical_conversations`, "Synthetic Clinical Conversations". The publisher is **Tonic.ai** — a San Francisco synthetic-data vendor (a company), which satisfies the user's source rule (company / government body / NGO). The dataset was generated structure-first with **Tonic Fabricate**: structured facts authored as relational data with controlled vocabularies, conversations rendered from those facts, extraction targets a deterministic projection — no model ever writes a label.
- **Files on disk:** 3 Parquet files, 10,531,995 B total, identical in both builds (§1). The dataset card (`data/README.md` / `data/hf/README.md`) is the same file in both builds.
- **Construction (per the card):** one row = one conversation; each scenario has exactly 2 records (clean + `production_like` ASR-noisy variant); train rendered by one model family, validation by a different model family; challenge = 25 counterfactual minimal-pair families (one clinical fact flipped per pair). Evidence quotes are per-fact `{fact_id, utterance_id, quote}` on clean-variant records only, each guaranteed an exact substring of the referenced utterance — verified here independently as 6,847/6,847 (§2).
- **Coverage / sampling:** no sampling — both notebooks use the full release; 0 rows dropped, 0 labels changed in either build. All patients, clinicians, conversations and identifiers are fictional and machine-generated; no real patient data or PHI anywhere (card statement, consistent with the fully-synthetic construction).
- **Fetched HF page (9 Dec 2026; page crawled 23 Nov 2026):** the viewer schema matches the on-disk files exactly (13 columns; utterances 18–46; evidence 0–17; distractor_names 13 string values; omitted_names 57 string values; example rows t0651–t0661 identical to on-disk records, including the `{"conditions": ["kidney stones"]}` distractor on t0654). Note the viewer's "utterances 18–46" range is the train split's range; validation/challenge run 14–29 / 14–25 on disk (P2-7).
- **Release date:** card and both reports state 2026-07-30. Download counts differ between builds' records (249 vs 190) and are asserted in neither report's analysis (canonical verification_log H1 discloses the discrepancy as unresolved).

## 4. Licence — Apache-2.0 stated in the dataset card on disk (P2-1)

- **What the reports claim:** canonical report header and §2 state the dataset is "Apache-2.0"; the duplicate's build log (§Prior-work survey) records the files as "verified as Apache Parquet" but its report does not state a licence anywhere (the duplicate's report, verification log and build log contain no licence statement at all).
- **What the on-disk dataset card states:** the card's YAML front matter reads `license: apache-2.0` (both builds' copies). The card is the file the Hub ships with the dataset (the canonical folder's `data/hf/.cache/` trees file pins commit `c25341c4…`).
- **What the fetched HF page text shows (9 Dec 2026, crawled 23 Nov 2026):** the fetched page text contains **no licence field** — a text search for "Apache" over the fetched page returns nothing (the licence badge is not exposed in the fetched text). The schema, viewer rows and commit history are visible; the licence is not.
- **Finding:** the "Apache-2.0" licence is **stated in the shipped dataset card on disk**, which is direct evidence from the publisher's own file — stronger than the 69 case (where no on-disk source stated the licence). It is **not independently confirmed from the fetched page text**, because the fetch does not expose the licence badge. A live-browser check of the HF page's licence badge (or the Hub API metadata) would close this fully. Until then the licence should be cited as "Apache-2.0 (per the dataset card shipped with the files)".
- **What this permits/forbids (on the evidence available):** Apache-2.0, if the card is accurate, permits research use and redistribution with attribution and a licence copy. No data are redistributed by this audit; the audit works on the local copy only. **No licence conflict with this audit.**

## 5. Split integrity — scenario-disjoint by construction, leakage-free by design (both builds)

- **Vendor splits:** train 450 scenarios, validation 100, challenge 50 — 0 scenario overlap in every pair (recomputed §2). Each scenario contributes exactly 2 records (clean + noisy) to exactly one split.
- **Canonical's use:** models fit on train only; validation and challenge are held out and never trained on (verified from the notebook code, Phase 3). TF-IDF fitted on train only; KG vocabulary built from train targets only.
- **Duplicate's use:** an additional grouped split *inside* train — GroupShuffleSplit (test_size 0.2, seed 42) → 720 modelling-train rows / 360 scenarios, 180 held-out test rows / 90 scenarios, 0 scenario overlap (replayed exactly, §2). CV is StratifiedGroupKFold (5 folds, seed 42) grouped by scenario_id on the 720 modelling rows. TF-IDF vectorisers sit inside sklearn Pipelines, fitted on training folds only.
- **Cross-split leakage checks (independent, this audit):** 0 duplicate transcripts within or across splits (exact and whitespace-normalised); 0 shared transcript heads (first 200 chars) between train and validation/challenge; 0 duplicate example_ids; 0 duplicate scenario+variant pairs. The two variants of a scenario never straddle any split boundary in either build. **No leakage in the split construction of either build.**
- **Composition notes (Info):** (a) the vendor splits are NOT matched on fact density — validation is fact-sparser than train (conditions 1.37 vs 2.14, symptoms 1.96 vs 3.29) and challenge is fact-fixed (exactly 2.00 conditions/symptoms/medications, 1.00 measurements/follow-up per record); (b) the duplicate's GroupShuffleSplit is not stratified (GroupShuffleSplit ignores the `y` argument) — its test set is skewed (medication_management 42 vs chronic_care_coordination 20 of 180) — the report does not disclose the non-stratification (P2-8); (c) the cross-generator gap is compounded by vocabulary shift: 45.3% of validation condition facts and 57.7% of validation symptom facts use names absent from the entire train vocabulary, so a train-only KG vocabulary cannot recall them (canonical discloses this; the duplicate does not quantify it — P2-9).

## 6. The challenge families — both builds' counts are right under their own definitions

The two builds report apparently contradictory minimal-pair numbers. Both are correct — they count different things, and the audit recomputed all three definitions:

| Definition | Families |
|---|---|
| Attribute-level flip (canonical cell 16/35: any attribute of any fact differs — assertion, temporality, experiencer, severity, onset, duration, trend, dose, status, action, adherence, value, follow-up, escalation) | **23 of 25** flip; 2 identical (w0008, w0024) |
| Present-fact NAME flip (duplicate cell 21: symmetric difference of present-fact name sets — conditions present + patient-experiencer only, symptoms present only, all medications/measurements) | **6 of 25** flip (w0003, w0005, w0011, w0013, w0019, w0021); 19 unchanged |
| All-name flip (canonical cell 35: symmetric difference of ALL fact names regardless of assertion/experiencer) | **0 of 25** flip |

- The canonical report's "0 flip at fact-name level" is true only under the all-names definition (an assertion flip present→suspected does not change the name set). The duplicate's "6 change a fact name" is true under the present-fact definition (the clinically meaningful one — a fact that stops being present *is* a changed fact). **As plain sentences the two reports contradict each other** ("0 flip at fact-name level" vs "6 of the 25 families change a fact name"); the contradiction is definitional, not arithmetic, but neither report states its definition in the sentence that makes the claim. Phase 12 must state the definition beside the number in whichever build is carried forward.
- The 6 present-name-flip families are a subset of the 23 attribute-flip families (assertion flips). The 2 identical families (w0008, w0024) have byte-identical gold JSON while their transcripts differ — the card's "one clinical fact flipped per pair" guarantee fails for 8% of families as far as the gold target is concerned (both builds disclose this).

## 7. KG extraction under both definitions — both notebooks' numbers reproduce exactly

The two extractors differ in both matching rules and ground-truth definition, so their F1s are not comparable head-to-head. This audit re-implemented both extractors independently from the files and reproduced every number exactly:

| Evaluation set | Canonical definition (name-only substring match; gold = ALL names in target) | Duplicate definition (substring + negation/family guards; gold = PRESENT facts only) |
|---|---|---|
| Validation clean | TP 492 FP 203 FN 236, P 0.7079 R 0.6758 **F1 0.6915** | TP 450 FP 214 FN 209, P 0.6777 R 0.6829 **F1 0.6803** |
| Validation noisy | TP 462 FP 201 FN 266, P 0.6968 R 0.6346 **F1 0.6643** | TP 420 FP 212 FN 239, P 0.6646 R 0.6373 **F1 0.6507** |
| Challenge clean | TP 210 FP 103 FN 116, P 0.6709 R 0.6442 **F1 0.6573** | TP 200 FP 102 FN 120, P 0.6623 R 0.6250 **F1 0.6431** |

Per-type validation-clean TP/FP/FN also reproduce exactly under both definitions (e.g. canonical medications 254/2/42, symptoms 80/120/116; duplicate medications 254/1/42, symptoms 69/125/99). The canonical extractor counts negated / suspected / family-attributed mentions as true positives whenever the name appears in the gold target; the duplicate's guards exclude them and its ground truth excludes non-present facts. **Neither F1 is wrong; they measure different extraction tasks.** Any comparison must name the definition.

## 8. Findings register (Phase 2)

| # | Severity | Build | Finding | Evidence |
|---|---|---|---|---|
| P2-1 | **Minor** | Both (licence statement only in canonical) | "Apache-2.0" is stated in the dataset card shipped on disk, but **not confirmed from the fetched HF page text** (no licence field in the fetch, crawled 23 Nov 2026). Needs a live-browser/API check of the licence badge to close fully. The duplicate states no licence at all. | §4 |
| P2-2 | **Minor** | Canonical | Report §2 mislabels the evidence means: "Evidence per clean record: train mean 6.03 (max 17), validation 5.02 (max 12), challenge 4.16 (max 9)". **6.03 / 5.02 / 4.16 are the means over ALL records** (including the noisy rows, which carry 0 evidence). The per-clean-record means are **12.06 / 10.04 / 8.32** (duplicate report §2 states these correctly). The notebook itself prints the correct "per record" numbers (cell 13); the report re-labelled them. | §2 |
| P2-3 | **Minor** | Canonical | Train escalation flag combinations: report §2, build log §2 and verification log C5 all say **18** distinct combinations. Recomputed: **17** (the 17 dict keys sum to exactly 144 flagged records). Validation 5 and challenge 8 are correct. | §2 |
| P2-4 | **Minor** | Duplicate | Two report numbers have **no computation anywhere on disk**: "96.55% of validation tokens covered by the training vocabulary (67.7% of word types)" and the reverse-direction check (0.2733 / 0.2844 in `reverse_check_out.txt`). Both appear only as string literals in `make_report.py` (lines 204–205, 73) and in the report. No notebook cell, build script or probe script computes them; no script that produced them is on disk. Independent recomputation under the duplicate's own clean-text tokenisation gives **0.9652 tokens / 0.6769 types** — within 0.03 pp of the claim, so the numbers are *plausible*, but the exact 96.55% is not re-derivable from any artefact, and the reverse-check numbers are unverified from any artefact (Phase 3 reproduces them independently — see phase3 §6). Report §8's "All numbers are taken from the executed notebook outputs and the two CSV files" is therefore false for these numbers. | §5, Phase 3 §6 |
| P2-5 | **Minor** | Canonical | "Seven distractor names are also real gold condition names elsewhere" (build log §2). Recomputed: **9** of the 12 distinct distractor names are gold condition names in train (breast cancer, cellulitis, colon cancer, gallstones, kidney stones, migraine, psoriasis, shingles, stroke) — including under the "in a different record" reading (also 9). | §2 |
| P2-6 | **Info** | Both | The dataset card's "18–46 utterances" range describes train only; validation runs 14–29 and challenge 14–25. Both reports disclose this. The fetched HF viewer shows the same 18–46 range (train split). | §2–§3 |
| P2-7 | **Info** | Both | `clinician` is a 7th speaker role (82 utterances, 0 in train) that the card's 6-role list does not mention — a cross-renderer fingerprint. Both reports disclose it. | §2 |
| P2-8 | **Info** | Duplicate | The GroupShuffleSplit test set is not stratified (GroupShuffleSplit ignores `y`): test class counts run 42 → 20 across the 6 domains. The report does not disclose the non-stratification. | §5 |
| P2-9 | **Info** | Duplicate (gap vs canonical) | The duplicate does not quantify the cross-renderer vocabulary shift that caps its own extractor's recall (validation conditions 45.3% / symptoms 57.7% of gold facts use names absent from train). The canonical discloses and quantifies it. | §5 |
| P2-10 | **Info** | Both | Vendor splits are not matched on fact density (validation fact-sparser; challenge fact-fixed at exactly 2/2/2/1/1 per record). Relevant to any cross-split comparison. | §5 |
| P2-11 | **Info** | Both | All headline dataset counts reproduce exactly (shapes, dtypes, missing values, duplicates, target statistics, evidence verification, noise features, distractor/omitted traps, challenge-family structure, split replay). No fabrication or arithmetic error in any dataset count in either build, except the three report-text errors P2-2, P2-3, P2-5. | §2 |

**Findings tally (Phase 2):** Canonical — 0 Critical, 0 Major, 3 Minor (P2-2, P2-3, P2-5), plus shared P2-1 (Minor); Duplicate — 0 Critical, 0 Major, 1 Minor (P2-4), plus shared P2-1 (Minor). Info items P2-6–P2-11 (6).

## 9. Open items for later phases

1. Phase 12/22: resolve P2-1 — check the HF page licence badge in a live browser (or the Hub API) and cite the licence as "Apache-2.0 (dataset card)" until then; add a licence statement to the duplicate's report (currently none).
2. Phase 12: fix the canonical report §2 evidence-means label (12.06 / 10.04 / 8.32 per clean record), the "18" → 17 escalation-combination count, and the "seven" → 9 distractor-gold overlap (P2-2, P2-3, P2-5); state the minimal-pair flip definition beside the number (P2-§6); disclose the duplicate's non-stratified test split (P2-8).
3. Phase 12: the duplicate's 96.55%/67.7% and reverse-check numbers must either be computed in-notebook (see Phase 3 corrected notebook) or removed from the report — report §8's provenance claim must be made true.
4. Phase 4: the vendor-cookbook prior-work contradiction between the builds (canonical §1 vs duplicate §5) needs a live GitHub check — see Phase 3 §6.4; this audit's web searches could not confirm the canonical's notebook (see audit_log_71.md).
5. Phase 6: carry the split-composition notes (fact-density mismatch, non-stratified duplicate test split, vocabulary-shift recall cap) into the validation discussion.

---
*Phase 2 complete. All numbers above are recomputed from disk in this audit (`phase2_audit.py`, `phase2_audit_results.json`, `phase2_audit_log.txt`); stored CSVs, the reports and the publisher's page were used only as comparison targets, never as the source of a claimed number. The HF dataset page text was fetched 9 Dec 2026 (crawled 23 Nov 2026); its schema and viewer rows match the on-disk files exactly, and its licence field is not exposed in the fetched text.*
